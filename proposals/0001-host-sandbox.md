# Proposal 0001: Running a stack's agent client in a host sandbox

- Status: Draft, for discussion. Experimental; like everything before
  1.0.0, anything here may change or be withdrawn.
- Targets: [spec 0.1.0](../spec/0.1.0.md) §11.3, and the sections it
  would touch: §5.1, §5.3, §6.1, §6.4, §7, §9, Appendix A
- Scope: one kind of sandbox, on one host. Everything else is listed
  under [Non-goals](#non-goals).

## Summary

A stack bounds what its agent client brings with it. It does not bound
what that agent client can reach once it runs (§5.3, §11.3). This proposal
adds the smallest thing that changes that for the common case: running
the agent client inside a sandbox on the machine where the stack runs.

Three parts, each small enough to change later:

1. **Layout.** A stack can hold one sandbox configuration at
   `<stack root>/share/agent-sandboxes/<sandbox-name>/`, in that
   sandbox's own format.
2. **Declaration.** The vocabulary in §6.1 gains an optional `sandbox`
   field. A builder satisfies it by placing the configuration above, in
   whatever form the builder uses for everything else.
3. **Launch.** When a stack holds a sandbox configuration, the
   launcher runs the agent client inside that sandbox. It execs
   `agent-sandbox-<sandbox-name> [--options '<json>'] -- <agent client>`.
   The sandbox package writes the configuration that the sandbox
   enforces: the stack's base, what the stack implies, and the
   consumer's overrides.

This proposal adds no new configuration format. Each sandbox keeps
its own.

## Motivation

### The agent client is the thing to sandbox

An agent client starts its plugins' MCP servers and hooks as its own
child processes, and runs its tools (read, edit, shell) in-process or
as children. A sandbox applied to the agent client's process therefore
covers all of them. A sandbox applied to anything narrower does not.

The built-in sandboxes some agent clients ship show why this matters.
Claude Code's `/sandbox` fences the shell commands it runs; its MCP
servers and hooks run outside it. A stack's plugins are mostly MCP servers,
hooks, and skills that run scripts. A sandbox around the whole process
is the one that reaches them.

### Why on the host first

Sandboxes come in many shapes: OS process profiles, containers,
microVMs, full VMs, hosted APIs, egress proxies, and vendor-hosted
agents that run their own agent client. Most of them cannot see the
consumer's machine, which means they need the stack delivered in a
different form, usually a Linux build or an image. That is real work,
and none of it is needed to answer the first question a consumer asks:
can I run this stack so that the agent client cannot read my SSH keys or call
arbitrary hosts?

A host sandbox answers that with the stack exactly as it is. It sees
the same files, so the stack's plugins and runtimes in the
content-addressed store are already where the agent client expects
them. Two
sandboxes of this kind run on both macOS and Linux and accept the
handoff this proposal needs:

- [sandbox-runtime](https://github.com/anthropic-experimental/sandbox-runtime)
  (`srt`): Seatbelt on macOS, bubblewrap and seccomp on Linux, with a
  domain-filtering proxy.
- [nono](https://nono.sh): Seatbelt on macOS, Landlock on Linux, with
  a domain-filtering proxy.

Appendix A reports what they did when tested against a real stack.

## Non-goals

- Containers, microVMs, full VMs, remote and hosted sandboxes. They
  need the stack delivered as an image or a Linux build, which §11.1's
  open question about a self-describing stack bears on.
- Egress gates as a separate layer. Both sandboxes above filter by
  hostname already.
- A common, sandbox-neutral policy format. See
  [Considered alternatives](#considered-alternatives).
- Combining two sandboxes by nesting one inside the other. On macOS
  only one Seatbelt profile applies to a process, so it fails there.
- Agents that run inside a vendor's own runtime, where the stack never
  launches the agent client.

## Proposal

### 1. Layout

1. A stack MAY hold a sandbox configuration at
   `<stack root>/share/agent-sandboxes/<sandbox-name>/`.
2. A stack SHOULD hold at most one. A stack names one agent client
   (§5.4), and one sandbox around it. Two would ask the launcher to
   choose, which is the ambiguity §5.4 rules out.
3. The directory SHOULD hold that sandbox's configuration in the
   sandbox's own format. The file name SHOULD be the one the sandbox
   documents. Where it documents none, the file name SHOULD be the one
   Appendix B lists.
4. The configuration is a base, not the effective configuration. It
   SHOULD hold what the stack's author decided: which hosts beyond the
   stack's own needs to allow, which paths to deny. The launcher adds
   what the stack implies ([Launch](#3-launch)), so the author does not
   restate it.

```text
caveman-stack/
├── bin/
│   └── caveman-stack
└── share/
    ├── agent-plugins/
    │   └── caveman/...
    └── agent-sandboxes/
        └── nono/
            └── profile.json      nono's own profile format
```

This is the same move §5.1 makes for plugins: a directory under
`share/` per thing, discoverable by listing it, each describing
itself in its own format. A stack with no `agent-sandboxes/` directory
runs exactly as it does today.

### 2. Declaration

§6.1 gains one optional field:

- `sandbox` — the sandbox to run the agent client under, and its base
  configuration.

The carried and borrowed distinction of §6.2 applies to the sandbox
package as it does to the agent client. A stack that carries
`agent-sandbox-nono` in its dependency set runs the same sandbox
everywhere. A stack that borrows it from the host runs whatever is
installed there. The launcher SHOULD say so at every launch, as §9.3
asks for the agent client.

§6.4 currently says:

> **A sandbox, or what the agent client is allowed to read.** Both are
> configuration around the agent client. Neither is specified yet. See
> §11.3.

This proposal replaces it with:

> **Another sandbox, or what the agent client is allowed to read.** A
> declaration names at most one sandbox. It does not say what any other
> sandbox allows, and it does not choose between sandboxes at launch.
> What the agent client is allowed to read is not specified yet. See
> §11.3.

### 3. Launch

§7 lists four steps. This proposal adds one between resolving the
agent client and executing it.

**Wrap.** When `share/agent-sandboxes/` holds a sandbox
configuration, the launcher runs the agent client inside the sandbox
package of that name:

```text
agent-sandbox-<sandbox-name> [--options '<json>'] -- <agent client> [args]
```

1. **Find the sandbox package.** The stack carries
   `agent-sandbox-<sandbox-name>`, or the launcher finds it on the
   consumer's `PATH` ([Declaration](#2-declaration)).
2. **Pass the inputs.** The sandbox package reads the stack's base
   configuration from `share/agent-sandboxes/<sandbox-name>/`. The
   launcher passes the other inputs as options:
   - what the stack implies, which the launcher knows from the scan in
     step 1: read access to the dependency set, the hosts of the
     remote servers in the plugins' `mcp.json`, and where the model
     gateway listens when launch hands the agent client one (ADR 0061);
     a consumer cannot set this input;
   - the consumer's overrides ([Consumer overrides](#4-consumer-overrides)).
3. **Exec.** The launcher execs the sandbox package. The package runs
   the agent client with the staged plugins, as the launcher would
   without a sandbox.

The sandbox package does all the work that depends on one sandbox. It
writes the effective configuration in the sandbox's own format, outside
the stack. It adds what the agent client itself needs: its API and
authentication hosts, and its state directories. It adds its own
defaults, which SHOULD deny credentials such as `~/.ssh` whatever the
sandbox's own default is (Appendix A.3). The launcher knows
nothing of any one sandbox. This is how the reference implementation
divides the work (its ADR 0007). Appendix B lists what each of the two
tested sandboxes needs.

A launcher that wraps an agent client:

- SHOULD refuse to launch when the sandbox package is missing, cannot
  run on this system, or rejects its options. The message SHOULD name
  the reason.
- SHOULD NOT run the agent client without the sandbox, unless the
  consumer tells it to.

A sandbox package:

- SHOULD say on standard error, at every launch, which part of its
  inputs it cannot honor.
- SHOULD make the effective configuration inspectable before launch.
  For example, the reference packages print it when
  `AGENT_SANDBOX_<NAME>_DRY_RUN=1` is set.
- SHOULD prepare what the sandbox cannot grant later. Landlock, for
  one, cannot grant access to a path that does not exist when the
  sandbox starts. The package therefore creates an agent client's state
  directory first.

#### What runs today

No sandbox package reads a base configuration from
`share/agent-sandboxes/` yet, and none carries one (the reference
implementation's ADR 0053). That implementation calls its own answer a
stopgap (ADR 0036), so the design above stays. Meanwhile:

- A sandbox runs only when `--sandbox`, the `sandbox` key of a
  `stack.json` (Proposal 0007, ADR 0075), or a stack's own launcher
  names it. A configuration in the stack does not start one.
- The stack's options come from the `sandbox-options` key of a
  `stack.json` and from the `AGENT_STACKS_SANDBOX_OPTIONS` variable. A
  launch's `--sandbox-options` is laid over them. Objects are laid key
  by key, and lists are joined (ADR 0036, ADR 0075).
- Each sandbox package writes its whole configuration at each launch,
  including what the stack implies.

### 4. Consumer overrides

A consumer will want to adjust a stack's sandbox without rebuilding
the stack: allow one more host, read one more directory, or turn the
sandbox off to debug. The launcher MAY accept, in increasing
precedence:

1. a consumer overlay file in the sandbox's own format;
2. command-line flags or environment variables.

One flag or variable MAY turn the sandbox off for a launch. The
launcher SHOULD announce that on every launch where it applies.

The two sandboxes compose differently. nono profiles inherit through
`extends`, but only by name and not by path. sandbox-runtime reads
exactly one settings file and does not layer them. The sandbox package
therefore merges the layers and writes one resolved file per launch,
which works the same for both. Today the layers are options, not files
in the sandbox's format ([What runs today](#what-runs-today)).

Whether a stack author can set limits a consumer cannot loosen is left
open (see [Open questions](#open-questions)). In the reference
implementation a consumer can loosen every limit: the stack's options
are a variable, and a variable is no boundary (ADR 0036).

### 5. Other changes to the specification

- §5.1 gains the layout in [Layout](#1-layout).
- §5.3 keeps "Not a sandbox" and adds that a stack can hold the
  configuration of a sandbox that bounds what the agent client can
  reach.
- §9 gains the recommendations for a launcher that wraps an agent
  client ([Launch](#3-launch)).
- Appendix A gains a line: "runs the agent client inside the sandbox
  configuration it holds, and refuses to launch without it".

### 6. Bindings

This subsection is non-normative. It follows §6.5: the same field,
spelled the way each builder spells everything else. The first two
bindings are proposed: no builder or sandbox package supports them yet
(ADR 0053).

As a Nix function argument:

```nix
mkAgentStack {
  name = "caveman-stack";
  harness = claude-code;
  plugins = [ agent-plugin-caveman ];
  sandbox = agent-sandbox-nono;
}
```

As an environment manifest, where the environment is the declaration
and installing a package that provides `share/agent-sandboxes/nono/`
is how the field is set:

```toml
[install]
claude-code.pkg-path          = "claude-code"
agent-plugin-caveman.pkg-path = "agent-stacks/agent-plugin-caveman"
agent-sandbox-nono.pkg-path   = "agent-stacks/agent-sandbox-nono"
```

As a command line, for a stack assembled for the duration of one
launch:

```sh
agent-stacks launch --sandbox nono claude
```

The first two put the choice on disk, where a stack's author can
distribute it and a consumer can inspect it before running anything.
The third is the override and the debugging path.

## Considered alternatives

**A command-line flag only.** The quickest to build, and kept as the
override. On its own it fails the people the stack is for: an author
cannot ship a sandboxed stack, a consumer cannot tell before launch
whether one will be applied, and a consumer who starts the agent client
directly rather than through a launch command never passes the flag.

**A field in a stack manifest.** A `stack.json` naming the sandbox
would be one obvious place. §11.1 explains why there is no stack
manifest yet, and this proposal does not need one: listing
`share/agent-sandboxes/` answers the same question. If a manifest
arrives, it can name the directory that is already there. Since then,
a `stack.json` (Proposal 0007, ADR 0075) can name a sandbox and its
options as a launch default. That file is not the stack manifest of
§11.1.

**A common policy format.** One sandbox-neutral description of what an
agent client needs (files, hosts, credentials) that every sandbox
package translates. It is the right shape once several sandboxes of different
kinds are supported, and it is deferred until then, because a format
specified before two sandboxes have been driven from it would be
specified from imagination, the same reasoning §11.1 gives for the
stack manifest. Each sandbox's own format is inspectable today, and is
documented by the people who maintain the sandbox.

**The agent client's own sandbox.** Rejected for stacks, for the reason
in the Motivation: it covers less of what a stack carries, and it is
specific to one agent client, while a stack's sandbox does not change
when its agent client does.

**Nesting two sandboxes** (one for files, one for network). Rejected:
on macOS a process gets one Seatbelt profile, so a second Seatbelt
sandbox cannot nest inside the first. Both tested sandboxes filter
hosts themselves, so there is nothing left for a second one to do on
the host.

## Rollout

Each step is usable on its own, and each tells the next what to keep.

1. **One sandbox, end to end.** nono, on macOS and Linux: a stack
   carries `share/agent-sandboxes/nono/`, and starting the agent client
   runs it inside nono with the stack's plugins. nono first because it
   is the one tested sandbox that needs no administrator access on
   either OS (Appendix A). Built in the reference implementation as
   `launch --sandbox nono` and the `agent-sandbox-nono` package (ADR
   0007). The carried configuration is still to come.
2. **A second sandbox.** sandbox-runtime. It needs no administrator
   access on macOS, and on Ubuntu 24.04 and later one host change that
   an administrator or fleet tooling makes once (Appendix A). A second
   sandbox with a different configuration model is the test of whether
   the sandbox package boundary in [Launch](#3-launch) is in the right
   place. Built as `agent-sandbox-srt`.
3. **Overrides and inspection.** The overlay file, flags, the disable
   switch, and printing the effective configuration. Options and the
   dry-run print are built (ADR 0036, ADR 0075).
4. **Into the specification.** Fold what survives into a numbered
   version, with the open questions below answered or restated.

## Open questions

1. **Who wins, author or consumer?** Can a stack's author set limits a
   consumer cannot loosen, such as hosts that stay blocked? A platform
   team distributing a stack will want that; a developer debugging one
   will not. nono can partly express it; sandbox-runtime cannot without
   the launcher enforcing it. Today the consumer can loosen every limit
   (ADR 0036), and `--sandbox` sets aside the options of a `stack.json`
   (ADR 0075).
2. **What does an agent client need?** Its API and authentication hosts,
   state directories, and terminal access are facts about the agent
   client, not the stack, and change with its releases. Where should
   they be recorded so every sandbox package does not rediscover them?
3. **Two sandboxes in one stack.** This proposal says a stack SHOULD
   hold at most one. Is refusing to launch the right response when it
   happens anyway, or should an override pick one?

## Appendix A: What the two sandboxes did

This appendix is non-normative. sandbox-runtime 0.0.79 and nono 0.78.0,
both installed as packages, ran Claude Code 2.1.289 with the `caveman`
plugin from the store, on macOS (aarch64) and Ubuntu 26.04 (aarch64,
kernel 7.0), 8 October 2026. Every check below was run on both, in a
script, headless and in an interactive terminal session.

The environment, configurations, test scripts, and recorded output
are in [jbayer/agent-stacks-sandbox-lab][lab], whose README says how
to run them again.

[lab]: https://github.com/jbayer/agent-stacks-sandbox-lab

### A.1 Platform

| | nono, macOS | sandbox-runtime, macOS | nono, Linux | sandbox-runtime, Linux |
| --- | --- | --- | --- | --- |
| Mechanism | Seatbelt | Seatbelt | Landlock | bubblewrap + seccomp |
| Runs without administrator access | yes | yes | yes | **no, on Ubuntu 24.04+** |
| Agent client + store plugin, headless | yes | yes | yes | yes, after the host change |
| Interactive session (keys, resize, Ctrl-C, exit status) | yes | yes, with `allowPty` | yes | yes, after the host change |

Ubuntu 24.04 and later set `kernel.apparmor_restrict_unprivileged_userns=1`,
which sandbox-runtime's README documents. bubblewrap from the store then
fails with `bwrap: loopback: Failed RTM_NEWADDR: Operation not permitted`.
Either of two root-level changes fixes it, and both were tested:

- an AppArmor profile granting `userns` to the store path of the
  sandbox's `bwrap` (its seccomp helper inherits the profile), which
  has to be regenerated whenever that store path changes; or
- setting the sysctl to `0`, which relaxes the restriction for the
  whole host.

### A.2 Configuration

| | nono | sandbox-runtime |
| --- | --- | --- |
| Format | JSON profile with a schema and a validator | flat JSON, strict schema (empty lists required) |
| Loaded from a read-only store path | yes, `--profile <path>` | yes, `--settings <path>` |
| Invalid or missing configuration | refuses to run | refuses to run |
| Inheritance | `extends`, by name only; a store path is rejected | none; a second `--settings` replaces the first |
| Consumer's own file | `~/.config/nono/profiles/` | `~/.srt-settings.json`, ignored when `--settings` is given |
| Command-line additions | `--allow`, `--read`, `--allow-domain`, … | none |
| Narrowing an inherited grant | macOS yes; Linux refuses to start | n/a |

### A.3 Defaults

| | nono | sandbox-runtime |
| --- | --- | --- |
| Network with no rules | **open** | closed |
| Reads outside the project | denied unless granted | **allowed** unless denied |
| `~/.ssh` | denied by a built-in group | denied only if listed |
| Writes outside the project | denied | denied |
| Hostname allowlist | enforced through its proxy | enforced through its proxy |

The two disagree on exactly the defaults a stack author would assume,
which is an argument for the sandbox package writing the effective
configuration out in full ([Launch](#3-launch)) rather than relying on
either default.

### A.4 What an adapter had to add

Each of these was found by a failure, not by reading documentation:

- Read access to the content-addressed store. On Linux, nono's default
  profile does not grant it, and the stack's binaries cannot start.
- Claude Code needs `platform.claude.com` as well as
  `api.anthropic.com`: the first is where it refreshes its login. With
  only the API host, sessions fail with `401` once the token expires.
- Claude Code's state directories, created before the sandbox starts
  on Linux, where Landlock cannot grant a path that does not exist yet.
- sandbox-runtime on macOS needs `"allowPty": true` for an interactive
  session. Without it the terminal cannot be put into raw mode: input
  echoes escape sequences, keys are lost, and one Ctrl-C ends the
  session.
- `--` between the sandbox's options and the command for
  sandbox-runtime, which otherwise reads the agent client's flags as
  its own.
- nono's `--no-diagnostics`, or the session ends in an interactive
  review prompt after the agent client exits.

## Appendix B: Configuration files by sandbox

This appendix is non-normative, and grows with each sandbox a stack
can carry.

| Sandbox | Directory | File | Passed as |
| --- | --- | --- | --- |
| nono | `share/agent-sandboxes/nono/` | `profile.json` | `nono run --profile <file> -- …` |
| sandbox-runtime | `share/agent-sandboxes/srt/` | `settings.json` | `srt --settings <file> -- …` |
