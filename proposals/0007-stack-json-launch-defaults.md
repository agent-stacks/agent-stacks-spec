# Proposal 0007: stack.json, a stack's launch defaults

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §7, with notes in §6.5 and
  §11.1.
- Scope: A file the author writes beside an environment, holding the
  default arguments for a launch, so that a launcher reads them the
  same way whoever wrote it. Launch defaults only.

## Summary

Today a stack's launch settings live on a long command line:

```sh
flox agent launch --sandbox nono \
  --sandbox-options '{"allowedDomains":["github.com"]}' \
  --default-model <id> claude
```

or are scattered across environment variables. Some settings, such as
the sandbox and the agent client, have no variable at all, and nothing
checks any of them before a launch tries them.

This proposal adds `stack.json`: an optional, hand-written file at the
root of an environment's project. It holds default values for a
launch, under `launch`, with keys named after the launcher's flags.
With it, a bare launch starts the stack the way its author meant. The
command line still wins.

The file has its own version, starting at 1.0.0, and its own schema,
`stack-file.schema.json`.

## Motivation

### Use cases

**A project's sandbox.** A team wants every launch in a repository to
run in `nono` and reach only GitHub. Today each person has to type the
flags, or the team sets variables in the environment, and the sandbox
itself has no variable.

**A bare launch.** Someone activates a project and types the launch
command with no arguments. Today it is refused, because no agent client
is named. With `stack.json`, it starts the agent client the author
chose.

**Checking before launch.** An author wants to know that what they
wrote is right before anyone launches it. A file with a schema can be
checked; a set of variables cannot.

### Why the author's file and not the record

[Proposal 0004](https://github.com/agent-stacks/agent-stacks-spec/pull/9)
adds a stack record at `share/agent-stacks/<stack-name>.json`. The two
files answer different questions, and are written by different hands:

| | 0004's record | stack.json |
| --- | --- | --- |
| Written by | the builder, never by hand | the author, by hand |
| Says | what a built stack is | how to launch the stack by default |
| Lives in | the built stack, under `share/` | the project folder, next to `.flox` |
| Schema | `stack.schema.json` | `stack-file.schema.json` |

0004 rejected a fixed `stack.json` at the root of a built stack,
because the second stack merged into a profile collides with the
first. `stack.json` here is never inside a built stack, so it does not
collide.

0004's open question 6 asks whether the record should carry launch
defaults. This proposal does not answer it, but it gives the answer a
shape: a builder could later copy `launch` into the record.

## Out of scope

- Layering several stacks, such as one from each active environment.
  Each environment would bring its own `stack.json`; how they combine
  is left for a later proposal.
- Locked values, which a later layer cannot change, and organization
  policy.
- A stack record. That is Proposal 0004.
- Signing, an author field, a parent stack, and a bill of materials.
- Generating the file. A launcher never writes it.

## Terms

- **Launcher**: in this proposal, whatever runs a launch (§7), whether
  a stack's own launcher or an agent stack client's launch command.
- **Invocation**: the flags and environment variables a launch is
  given.
- **Layer**: one source of launch values. In this version there are
  two: `stack.json`, then the invocation.

## Proposal

### 1. The file

A `stack.json` is a JSON object:

```json
{
  "$schema": "https://agent-stacks.org/schemas/stack-file/1.0.0/stack-file.schema.json",
  "launch": {
    "agent": "claude",
    "sandbox": "nono",
    "sandbox-options": { "allowedDomains": ["github.com", "api.github.com"] },
    "dir": ["./share"]
  }
}
```

1. `$schema` is required. It names the stack-file schema and, through
   it, the file's version ([§2](#2-version)).
2. `launch` is optional. It holds the launch defaults, each under a key
   named after the flag that takes the same value. A file with only
   `$schema` sets no defaults.
3. Text values are non-empty strings.
4. A launcher never writes the file.

### 2. Version

The file is versioned on its own, starting at 1.0.0, and not with this
specification. A change elsewhere in the specification then breaks no
existing file.

Its schema is published at
`https://agent-stacks.org/schemas/stack-file/<version>/stack-file.schema.json`.
The name `stack-file` keeps it apart from Proposal 0004's
`stack.schema.json`.

1. A launcher reads a file with the newest schema it knows of the same
   major version. Keys from a newer minor version are unknown keys,
   which warn ([§7](#7-errors)).
2. A file with a different major version, or with no `$schema`, is an
   error. The launcher refuses to launch and says why.

### 3. Finding the file

In a Flox environment:

1. The launcher reads `$FLOX_ENV_PROJECT/stack.json`, and only from an
   activated project environment: `$FLOX_ENV_PROJECT/.flox` exists and
   `$FLOX_ENV` is inside it.
2. So `flox activate -r` and plain Nix read no file. A launcher never
   falls back to the working directory.
3. `AGENT_STACKS_STACK_FILE` names another file by its absolute path.
   Its value `none` means no file. An empty value means unset.

**Trust.** The file can choose the sandbox, the model endpoint and
where plugins come from. It is read only from the environment the
consumer activated, so it gets the same trust as that environment's
manifest, whose hooks already run.

### 4. The keys

| Key | Flag | Variable | What it holds |
| --- | --- | --- | --- |
| `agent` | the agent word (`launch claude`) | none | the agent client to launch |
| `sandbox` | `--sandbox` | none | the sandbox to run it in |
| `sandbox-options` | `--sandbox-options` | `AGENT_STACKS_SANDBOX_OPTIONS` | an object, in the sandbox's own keys |
| `model-url` | `--model-url` | `AGENT_STACKS_MODEL_URL` | the model gateway's URL |
| `model-api` | `--model-api` | `AGENT_STACKS_MODEL_PROTOCOLS` | the protocol to speak to it |
| `default-model` | `--default-model` | `AGENT_STACKS_DEFAULT_MODEL` | the model the agent client starts with |
| `dir` | `--dir` | `AGENT_STACKS_PLUGIN_DIR` | a list of share folders, for their plugins ([§6](#6-dir-and-paths)) |

The flags and variables are the reference implementation's. Keys use
the exact flag names, `sandbox-options` and not `sandboxOptions`; keys
inside `sandbox-options` keep the sandbox's own spelling.

A `plugin` key, for single plugin folders, waits for
[Proposal 0005](https://github.com/agent-stacks/agent-stacks-spec/pull/15)
and the `--plugin` flag in agent-stacks-cli
[#401](https://github.com/agent-stacks/agent-stacks-cli/pull/401). This
proposal does not specify it. The keys are named after flags, so no
name is fixed for a flag that does not exist yet.

Left out on purpose:

- `--config-dir`, because it is the machine's state, not the stack's.
- Arguments after `--`.
- Inputs that are only variables, such as `AGENT_STACKS_GATEWAY`.
- `name`. Proposal 0004's record carries a stack's identity.

### 5. Combining with the invocation

`stack.json` is the first layer and the invocation the last. Flags and
their variables combine with each other exactly as they do without a
file; `stack.json` sits underneath them. With no file, a launch does
exactly what it does today.

The general rule is: a scalar from the last layer that sets it wins,
and lists append. Each key:

| Key | Rule |
| --- | --- |
| `agent` | The agent named at launch wins. With none named, a bare launch starts the file's agent, and `launch -- <args>` passes the arguments to it. Without `--`, the first word is still the agent. |
| `sandbox` | The flag, else the file. |
| `sandbox-options` | The file's, then the variable's, then the flag's, laid over each other: objects key by key, lists joined without repeats, anything else from the later layer. |
| `model-url`, `model-api`, `default-model` | The flag, else the variable, else the file, else what the launcher finds without one (in the reference implementation, a declared model's endpoint, then `AGENT_STACKS_GATEWAY`). The file sits above those fallbacks because it is the author's explicit choice. |
| `dir` | See [§6](#6-dir-and-paths). |

Some values only make sense together, so they move together:

1. An agent named at launch that is not the file's drops the file's
   `default-model`. Otherwise `launch codex` would start with a Claude
   model.
2. `model-url` and `model-api` come as a pair, from the last layer that
   sets either.
3. A sandbox named at launch that is not the file's drops the file's
   `sandbox-options`. Otherwise one sandbox's options would reach
   another.

`sandbox-options` with no sandbox from any layer:

- from the flag, is an error, as it is today;
- from the file or the variable, is ignored.

A later layer cannot clear a value the file sets.
`AGENT_STACKS_STACK_FILE=none` skips the whole file.

### 6. `dir` and paths

1. A launch reads plugins from the environment's default plugin
   folders, then from each `dir` entry in order. When two plugins share
   a name, the one in the later folder wins, as
   [Proposal 0006](https://github.com/agent-stacks/agent-stacks-spec/pull/16)
   describes.
2. Each `dir` entry is what `--dir` takes: a share folder, with plugins
   under `agent-plugins/<name>`. An entry supplies plugins only. Models
   still come from the environment's own share folder.
3. `--dir` or its variable replaces all of that, as `--dir` replaces
   the default today. This is the one exception to "lists append", and
   it keeps `--dir` unchanged.
4. A relative path is relative to the file's folder. An absolute path
   is used as written. `~` and `$VARS` are not expanded.

### 7. Errors

1. A broken file stops the launch: bad JSON, a schema violation, an
   unsupported or missing version, or an `AGENT_STACKS_STACK_FILE` that
   names a missing file. Skipping a broken file could launch with the
   wrong sandbox.
2. An unknown key warns once per launch, so a typo such as `sandox` is
   noticed. Refusing it would break every file written for a newer
   minor version.
3. A launcher SHOULD offer a way to check the file without launching,
   with the same reader and the same messages as launch.
4. A launcher SHOULD say which `stack.json` it read, and where each
   value came from, wherever it reports what a launch would do.

### 8. §7, a new first step

§7 lists four steps. This proposal adds one before **Read the
layout**:

> **Read the defaults.** When the consumer's environment has a
> `stack.json`, read it, and refuse to launch if it is broken. Its
> values sit under the invocation's, and its `dir` adds to the plugin
> folders that **Read the layout** reads.

### 9. §6.5 and §11.1

§6.5 gains one sentence after the environment-manifest binding:

> Such an environment can keep a `stack.json` beside it (Proposal
> 0007), holding the defaults for a launch in it. It is not a
> declaration; it says how to launch, not what the stack is.

§11.1 sketches a `stack.json` at the stack root that names the
specification version, agent client, plugins and launcher. This
proposal does not close §11.1. It gains one sentence:

> Proposal 0007 uses the name `stack.json` for an author's launch
> defaults in a project folder. It does not describe a built stack;
> Proposal 0004's record does.

### 10. Bindings

This subsection is non-normative.

A built stack already says what it runs. In the reference
implementation, `mkAgentStack` launchers run
`agent-stacks --dir "$out/share" launch <adapter> -- "$@"` and set
`AGENT_STACKS_STACK_FILE=none`, so a built stack does not pick up a
project's sandbox or model.

`flox push` sends only an environment's manifest and lock, so an
environment on FloxHub has no `stack.json`. Share it through Git for
now.

## Considered alternatives

**An amendment to Proposal 0004.** The record and `stack.json` are
written by different hands, live in different places and have
different readers. Keeping them apart keeps the record free of
hand-written values.

**The specification's version in `$schema`.** Tying the file to this
specification's version would break every `stack.json` whenever an
unrelated part of the specification changes.

**`dir` replacing the default folders.** It would make `dir` and
`--dir` behave the same, but a project that adds its own share folder
would lose the installed plugins. Replacing can come with the removal
rules for layered stacks.

**Variables below `stack.json`.** The usual order is file, then
environment, then flags, and the file is the author's default, which a
consumer's invocation should be able to change.

**`harness` instead of `agent`.** Keys follow the command line, and
the command line says `agent`.

**A `--no-stack-file` flag.** `AGENT_STACKS_STACK_FILE=none` is enough
for now. A flag can be added later without breaking anything.

## Rollout

1. **The reader, the schema and a check.** The reference
   implementation reads and checks the file, with launch unchanged.
2. **Launch reads it.** Built launchers skip it in the same release.
3. **The schema is published** at its `$schema` URL, and shipped with
   the reference implementation.
4. **Into the specification.** In 0.2.0, with the open questions below
   answered.

## Open questions

1. **Its own version.** The design meeting said the file carries "the
   spec version". This proposal reads that as the file's own version,
   starting at 1.0.0, for the reason in
   [Considered alternatives](#considered-alternatives). Rok, Daniel and
   James to confirm.
2. **`plugin`.** Added once Proposal 0005 and agent-stacks-cli #401
   settle the flag. Its rule is expected to be: the file's, then the
   variable's, then each flag's, adding single plugin folders and never
   replacing anything.
3. **Outside a Flox environment.** Plain Nix and `flox activate -r`
   read no file, except through `AGENT_STACKS_STACK_FILE`. Should a
   launcher look elsewhere, such as up the folder tree to a
   repository's root?
4. **Several environments.** Variables are flattened across activated
   environments, so an outer environment's variable would beat a
   project's `stack.json`. The layering proposal decides.
5. **Launch defaults in the record.** Proposal 0004's open question 6.
   A builder could copy `launch` into the record; whether it should is
   left to 0004.
