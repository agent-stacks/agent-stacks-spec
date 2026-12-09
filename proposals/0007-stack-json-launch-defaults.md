# Proposal 0007: stack.json, a stack's launch defaults

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §7, with notes in §5.4, §6,
  §6.5, §11.1 and the design decision "Why a stack has no manifest
  yet", and in Proposals 0001, 0002 and 0006.
- Scope: A file the author writes beside an environment, holding the
  default arguments for a launch. Launch defaults only.

## Summary

Today a stack's launch settings live on a long command line or in
scattered environment variables, and nothing checks them before
launch. This proposal adds `stack.json`, an optional hand-written file
in an environment's project folder. It holds launch defaults under
`launch`, with keys named after the launch flags, so a bare launch
starts the stack the way its author meant. The command line still
wins.

[Proposal 0004](https://github.com/agent-stacks/agent-stacks-spec/pull/9)'s
record is what the builder writes about a built stack. `stack.json` is
what the author writes about how to launch it, and it never sits inside
a built stack. A builder could later copy `launch` into the record
(0004's open question 6).

## Out of scope

Layering several stacks, locked values and organization policy, a
stack record (Proposal 0004), signing, an author field, a parent stack,
a bill of materials, and generating the file.

## Terms

- **Reader**: an agent stack client (§3) that reads `stack.json`.
- **Project folder**: the folder an environment belongs to, which
  holds its definition.
- **Share folder**: a folder laid out like a stack's `share/` (§5.1).
- **Invocation**: a launch's flags and the variables in the table in
  [The keys](#3-the-keys).
- **Active environment**: an environment the consumer has entered; the
  innermost is the one entered last.
- **Reference launcher**: the reference implementation's agent stack
  client, as Proposal 0002 calls it; not a stack's own launcher.

## Proposal

Every rule in sections 1 to 6 is a recommendation in §2's sense, and
a reader SHOULD follow all of them, so one file means the same thing
to each. The reference launcher follows them once it reads the file.

### 1. The file

```json
{
  "$schema": "https://agent-stacks.org/schemas/stack-file/1.0.0/stack-file.schema.json",
  "launch": {
    "agent": "claude",
    "sandbox": "nono",
    "sandbox-options": { "allowedDomains": ["github.com"] }
  }
}
```

1. `$schema` is required, `launch` is optional, and text values are
   non-empty strings.
2. The file has its own version, starting at 1.0.0, and its schema is
   `https://agent-stacks.org/schemas/stack-file/<version>/stack-file.schema.json`.
3. A reader reads the file with the newest schema it knows of the same
   major version, so keys from a newer minor version are unknown keys.

### 2. Finding the file

1. A reader reads `stack.json` only from the project folder of the
   innermost active environment, and never from the working
   directory.
2. Whether or not an environment is active, `AGENT_STACKS_STACK_FILE`
   overrides that: an absolute path names another file, `none` means
   no file, and an empty value means unset.
3. A stack's own launcher (`bin/<stack-name>`) SHOULD set
   `AGENT_STACKS_STACK_FILE=none`, so a built stack, and every launch
   started inside it, reads no file.
4. The file gets the same trust as the innermost active environment's
   own definition; a file the variable names gets the trust of whatever
   set the variable.

### 3. The keys

| Key | Holds | Flag | Variable |
| --- | --- | --- | --- |
| `agent` | an agent name | the agent argument (`launch claude`) | none |
| `sandbox` | a sandbox's name (`nono` runs `agent-sandbox-nono`) | `--sandbox` | none |
| `sandbox-options` | an object | `--sandbox-options` | `AGENT_STACKS_SANDBOX_OPTIONS` |
| `model-url` | a URL | `--model-url` | `AGENT_STACKS_MODEL_URL` |
| `model-api` | one protocol name | `--model-api` | `AGENT_STACKS_MODEL_PROTOCOLS` (a comma-separated list) |
| `default-model` | a model id | `--default-model` | `AGENT_STACKS_DEFAULT_MODEL` |
| `dir` | a list of paths, used with Proposal 0006 | `--dir` | `AGENT_STACKS_PLUGIN_DIR` |

Flags, variables and agent names are the reference launcher's; keys
inside `sandbox-options` are the sandbox's own, and the model keys
follow Proposal 0002. `--config-dir`, arguments after `--`,
variable-only inputs such as `AGENT_STACKS_GATEWAY`, and a `name` key
are left out.

### 4. Combining with the invocation

1. Values combine in layers, `stack.json` first and the invocation
   last, so later proposals can add layers between them.
2. Flags and variables together are one layer, and combine as they do
   today.
3. With no file, a launch does exactly what it does today.
4. A scalar comes from the last layer that sets it, and lists append,
   except where a rule below says otherwise.
5. When the file names an agent, the first positional word before any
   `--` names another agent, which gets the words after it less one
   leading `--`, while a launch with no such word, or
   `launch -- <words>`, starts the file's agent with those words; with
   no agent in the file, the first positional word, after `--` or not,
   names the agent, as today.
6. `sandbox-options`: the file's, then the variable's, then the flag's,
   laid over each other: objects key by key, a later list adding the
   items an earlier one lacks, anything else from the later source,
   and a key repeated within one object keeping its last value; a
   flag's or variable's options alone, with no model gateway, reach
   the sandbox as written.
7. `model-url` and `model-api` each come from the flag, else the
   variable; when no flag or variable sets either key, both come from
   the file; and anything still unset is found as Proposal 0002 finds
   it: with no URL, from the stack's declared endpoint, then its
   gateway package, and for a URL with no protocol, from the models
   the stack declares at that URL, else as 0002 says for an endpoint
   named without one.
8. `default-model` comes from the flag, else the variable, else the
   file, else as Proposal 0002 finds it without a file.
9. The file's `default-model` is dropped when the file names an agent
    and the launch uses a different one; with no `agent` in the file,
    it applies to whatever agent launches, at whatever endpoint.
10. The file's `sandbox-options` are dropped when the sandbox in use is
    not the file's, including when the file names no sandbox.
11. When the sandbox comes from the file, the variable's and the flag's
    options go to it.
12. With no sandbox from any layer, `--sandbox-options` is an error and
    the variable's options are ignored.
13. Apart from rules 4.7, 4.9, 4.10 and 6.2, and `--dir` or its
    variable replacing `dir`, a later layer cannot clear a value the
    file sets.

### 5. `dir` and paths

1. With Proposal 0006, plugins are read from every active
   environment's share folder, then each `dir` entry, then each local
   source (Proposal 0005), and on a shared name the later one wins.
2. Without Proposal 0006, a reader checks `dir` as rule 6.1 says,
   warns once per launch that it does not use it, and reads plugins as
   today, from the innermost active environment's share folder.
3. Each entry is a share folder, as `--dir` takes, and supplies only
   its `agent-plugins/<name>`.
4. Models come from one share folder: `--dir`, else its variable, else
   the innermost active environment's.
5. `--dir` or its variable replaces the environment share folders that
   rules 1 and 2 read and, with Proposal 0006, the `dir` entries.
6. A relative path is joined to the directory of the file's path, and
   each path is cleaned as text, removing `.` and `..` without
   resolving links.
7. `~` and `$VARS` are not expanded.

### 6. Errors

1. A broken file stops the launch: a path that is not a readable
   regular file, bad JSON, a schema violation, an unsupported or
   missing version, a known key given twice, a key that differs from a
   known key only in ASCII case, a file too large for the reader, a
   project folder that cannot be inspected, or an
   `AGENT_STACKS_STACK_FILE` that is relative or names a missing file.
2. A reader MAY refuse, or set aside with a warning, a value it cannot
   use, such as an unknown agent name or a sandbox for an agent client
   that cannot run in one; either way it names the value.
3. An unknown key warns once per launch.

### 7. Changes to the spec and other proposals

- §7 step 1, **Read the layout**, gains a first paragraph: "First read
  the `stack.json` of the consumer's innermost active environment, or
  the file the consumer names instead, if any; a launch through a
  stack's own launcher (§5.1), and any launch started inside it,
  SHOULD read none. A broken `stack.json` stops the launch, unlike an
  invalid component. Its values sit under the launch's flags and the
  variables that stand for them."
- Proposal 0006's order sentence gains "then each `dir` entry in
  `stack.json`," after "the one activated first first,", and then: "A
  share folder the consumer names for this launch replaces the active
  environments' share folders and the `dir` entries."
- Proposal 0002's "Finding the endpoint" counts the file's model keys,
  once rule 4.9 has applied, as naming a model. As rule 4.7 says, the
  file's `model-url` and `model-api` are read only when no flag or
  variable sets a URL or a protocol; then a file `model-url` comes
  between **Environment** and **The stack's models**, and a file
  `model-api` applies to whatever URL is found. A URL with no protocol
  takes the protocols of the models the stack declares at that URL, as
  the reference launcher already does.
- Proposal 0001's considered alternative "A field in a stack manifest"
  notes that this file's `sandbox` key is a launch default, not that
  manifest.
- §5.4 gains, after its first paragraph: "A default agent client for a
  launch, overridden on the command line, does not widen a stack: a
  stack assembled for one launch has one agent client, the one named
  at launch, else the one its `stack.json` names."
- §6's "There is deliberately no file here" becomes "There is
  deliberately no file for a declaration here". §6.4 stays, since the
  file's `sandbox` is a launch default, not part of a declaration, and
  §11.3 stays open, since a default beside the stack does not say
  where a stack's own sandbox belongs.
- §6.5's command-line binding gains "and the defaults in the active
  environment's `stack.json`", and after the environment-manifest
  binding it gains: "Such an environment can keep a `stack.json` of
  launch defaults in its project folder. It is not a declaration."
- Unless open question 2 gives the name to 0004's record, §11.1 drops
  "a `stack.json`" from its sketch, "Why a stack has no manifest yet"
  says "a stack-level manifest" instead of "a `stack.json`", and both
  gain: "The name `stack.json` is used for an author's launch
  defaults." If 0004 rewrites §11.1 first, the note goes with its text.

### 8. Bindings

This subsection is non-normative. It describes the reference launcher
once it reads the file.

- In Flox, the project folder is `$FLOX_ENV_PROJECT`, read only when
  `$FLOX_ENV_PROJECT/.flox` is a folder and `$FLOX_ENV` is inside it.
  So `flox activate -r` and plain Nix read no file unless
  `AGENT_STACKS_STACK_FILE` names one.
- A home environment activated from a shell's startup file makes its
  `stack.json` apply to every launch in that shell, unless another
  environment is activated inside it or `AGENT_STACKS_STACK_FILE` is
  set and not empty.
- `agent-stacks check-stack <path>` checks a file with the reader
  launch uses; `doctor` will show where each value came from.
- `mkAgentStack` launchers set `AGENT_STACKS_STACK_FILE=none` once the
  reference packages ship that change.
- A launch started by a launched agent, such as each agent-deck
  session, reads the file again unless it runs inside a built stack;
  a built agent-deck stack's sessions still read it when they share
  an agent-deck server that a plain launch started.
- Such a launch gets the outer launch's `--config-dir` but none of its
  other flags, so it can start the file's sandbox inside the outer
  one, take the file's `model-url` over the outer `--model-url`, and
  drop the file's `default-model` when its agent is not the file's.
- `flox push` does not carry `stack.json`; share it through Git.

## Rationale

- The file has its own version so that a change elsewhere in the spec
  breaks no file, and its schema is named `stack-file` so it is not
  confused with 0004's `stack.schema.json`.
- Unknown keys warn so a newer minor version still reads, and a broken
  file stops the launch because skipping it could pick the wrong
  sandbox.
- The invocation sits above the file so the consumer can change the
  author's default, and the file sits above the stack's own model
  sources because it is the author's explicit choice.
- `sandbox-options` are dropped with another sandbox because options
  always belong to one sandbox.
- With Proposal 0006, `dir` adds and `--dir` replaces, which keeps
  `--dir` as it is.

## Open questions

1. Should the file carry its own version, as here, or the
   specification's?
2. A review of 0004 wants its record named `stack.json`; which file
   keeps the name?
3. An outer environment's variable beats a project's `stack.json`;
   should it, once stacks layer?
4. Should the schema URL use agent-stacks.org, which 0004's open
   question 8 leaves open?
5. How does `sandbox` meet 0001's carried sandbox and disable switch?
   Only rule 6.2 or `AGENT_STACKS_STACK_FILE` drops the file's today.
