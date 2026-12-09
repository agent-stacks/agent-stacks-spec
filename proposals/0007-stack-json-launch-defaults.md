# Proposal 0007: stack.json, a stack's launch defaults

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §7, with notes in §5.4,
  §6.5, §11.1 and the design decision "Why a stack has no manifest
  yet".
- Scope: A file the author writes beside an environment, holding the
  default arguments for a launch, so that every agent stack client
  reads it the same way. Launch defaults only.

## Summary

Today a stack's launch settings live on a long command line:

```sh
flox agent launch --sandbox nono \
  --sandbox-options '{"allowedDomains":["github.com"]}' \
  --default-model <id> claude
```

or are scattered across environment variables. The sandbox and the
agent client have no variable at all, and nothing checks any of these
values before a launch tries them.

This proposal adds `stack.json`: an optional, hand-written file in the
project folder of an environment. It holds default values for a launch
under `launch`, with keys named after the launch flags. With it, a
bare launch starts the stack the way its author meant. The command
line still wins.

The file has its own version, starting at 1.0.0, and its own schema,
`stack-file.schema.json`.

## Motivation

### Use cases

**A project's sandbox.** A team wants every launch in a repository to
run in `nono` and reach only GitHub. Today each person types the
flags, or the team sets variables, and the sandbox itself has no
variable.

**A bare launch.** Someone activates a project and launches with no
arguments. Today that is refused, because no agent client is named.
With `stack.json`, it starts the agent client the author chose.

**Checking before launch.** An author wants to know that what they
wrote is right before anyone launches it. A file with a schema can be
checked; a set of variables cannot.

### Why a file now

The spec has no file on purpose: a declaration is not a file (§6), and
a stack manifest waits for a reader (§11.1). `stack.json` is neither.
It does not say what a stack is, only how to launch it by default, and
a launcher reads it today.

### Why the author's file and not the record

[Proposal 0004](https://github.com/agent-stacks/agent-stacks-spec/pull/9)
adds a stack record at `share/agent-stacks/<stack-name>.json`. The two
files are written by different hands and answer different questions:

| | 0004's record | stack.json |
| --- | --- | --- |
| Written by | the builder, not by hand | the author, by hand |
| Says | what a built stack is | how to launch the stack by default |
| Lives in | the built stack, under `share/` | the project folder |
| Schema | `stack.schema.json` | `stack-file.schema.json` |

0004 rejected a fixed `stack.json` at the root of a built stack,
because the second stack merged into a profile collides with the
first. This `stack.json` is never inside a built stack, so it does not
collide.

0004's open question 6 asks whether the record should carry launch
defaults. That stays with 0004, but this proposal gives the answer a
shape: a builder could later copy `launch` into the record.

## Out of scope

- Layering several stacks, such as one from each active environment.
- Locked values, which a later layer cannot change, and organization
  policy.
- A stack record. That is Proposal 0004.
- Signing, an author field, a parent stack, and a bill of materials.
- Generating the file. No tool writes it.

## Terms

- **Project folder**: the folder that holds an environment's
  definition, when the environment is kept in a project. An environment
  not kept in one has none.
- **Invocation**: the flags and environment variables a launch is
  given.
- **Layer**: one source of launch values. In this version there are
  two, `stack.json` and then the invocation.

## Proposal

Each rule below is a recommendation in §2's sense. An agent stack
client (a *client* below) that reads `stack.json` SHOULD follow them
all, so that one file means the same thing to each.

### 1. The file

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
   it, the file's version.
2. `launch` is optional, and holds the defaults. A file with only
   `$schema` sets none.
3. Text values are non-empty strings.

### 2. Version

The file is versioned on its own, starting at 1.0.0, and not with this
specification. Tying it to the specification's version would break
every `stack.json` whenever an unrelated part of the specification
changes.

Its schema is published at
`https://agent-stacks.org/schemas/stack-file/<version>/stack-file.schema.json`.
The name `stack-file` keeps it apart from Proposal 0004's
`stack.schema.json`.

1. A client reads a file with the newest schema it knows of the same
   major version. Keys from a newer minor version are unknown keys,
   which warn ([Errors](#7-errors)).
2. A different major version, or no `$schema`, is an error.

### 3. Finding the file

1. A client reads `stack.json` from the project folder of the
   environment the consumer activated, and from nowhere else. Where
   there is no such folder, there is no file. A client never falls
   back to the working directory.
2. In any environment, `AGENT_STACKS_STACK_FILE` overrides that. It
   names another file by its absolute path, or is `none` for no file.
   An empty value means unset. A relative path is an error.
3. A stack's own launcher (`bin/<stack-name>`) does not read the file.
   A built stack already says what it runs, and should not pick up a
   project's sandbox or model.

**Trust.** The file can choose the sandbox, the model endpoint and
where plugins come from. It is read only from the environment the
consumer activated, or from a path that environment's variables name
in `AGENT_STACKS_STACK_FILE`, so it gets the same trust as that
environment's own definition, whose hooks already run.

### 4. The keys

| Key | Flag | Variable | What it holds |
| --- | --- | --- | --- |
| `agent` | the agent word (`launch claude`) | none | the agent client to launch |
| `sandbox` | `--sandbox` | none | the sandbox to run it in |
| `sandbox-options` | `--sandbox-options` | `AGENT_STACKS_SANDBOX_OPTIONS` | an object, in the sandbox's own keys |
| `model-url` | `--model-url` | `AGENT_STACKS_MODEL_URL` | the model gateway's URL |
| `model-api` | `--model-api` | `AGENT_STACKS_MODEL_PROTOCOLS` | the protocol to speak to it; the variable takes a comma-separated list |
| `default-model` | `--default-model` | `AGENT_STACKS_DEFAULT_MODEL` | the model the agent client starts with |
| `dir` | `--dir` | `AGENT_STACKS_PLUGIN_DIR` | a list of share folders, for their plugins ([dir and paths](#6-dir-and-paths)) |

The flags and variables are the reference implementation's. Keys use
the exact flag names, `sandbox-options` and not `sandboxOptions`. Keys
inside `sandbox-options` keep the sandbox's own spelling. The sandbox
keys follow
[Proposal 0001](https://github.com/agent-stacks/agent-stacks-spec/pull/4)
and the model keys
[Proposal 0002](https://github.com/agent-stacks/agent-stacks-spec/pull/7).

A `plugin` key waits for `launch --plugin` (agent-stacks-cli
[#401](https://github.com/agent-stacks/agent-stacks-cli/pull/401),
with [Proposal 0005](https://github.com/agent-stacks/agent-stacks-spec/pull/15)).
This proposal does not specify it; see open question 2.

Left out on purpose:

- `--config-dir`, because it is the machine's state, not the stack's.
- Arguments after `--`.
- Inputs that are only variables, such as `AGENT_STACKS_GATEWAY`.
- `name`. Proposal 0004's record carries a stack's identity.

### 5. Combining with the invocation

Combining is a fold over layers: `stack.json` first, the invocation
last. A later proposal can add layers between them. With no file, a
launch does exactly what it does today.

Flags and their variables combine with each other as they do without a
file, and together they sit above it. A scalar comes from the last
layer that sets it. Lists append; `--dir` and its variable replace
([dir and paths](#6-dir-and-paths), rule 3).

| Key | Rule |
| --- | --- |
| `agent` | The agent named at launch wins. With none named, a bare launch starts the file's agent, and `launch -- <args>` passes the arguments to it. Without `--`, the first word is still the agent. |
| `sandbox` | The flag, else the file. |
| `sandbox-options` | The file's, then the variable's, then the flag's, laid over each other: objects key by key, lists joined without repeats, anything else from the later layer. |
| `model-url`, `model-api` | The flag, else the variable, else the file, as a pair (rule 2 below). Then what the client finds without one: in the reference implementation, a declared model's endpoint, then `AGENT_STACKS_GATEWAY`. |
| `default-model` | The flag, else the variable, else the file (rule 1 below), else the stack's declared default model. |

The file sits above the client's own fallbacks because it is the
author's explicit choice.

Some values only make sense together, so they move together:

1. The file's `default-model` is used only with the file's `agent`. An
   agent named at launch that is not the file's, or a file with no
   `agent`, drops it. Otherwise `launch codex` would start with a
   Claude model.
2. `model-url` and `model-api` come as a pair, from the last layer that
   sets either. Flags and variables together are one layer. A half that layer leaves unset is found as it would be
   with no file, never from an earlier layer.
3. The file's `sandbox-options` are used only with the file's
   `sandbox`. A sandbox named at launch that is not the file's, or a
   file with no `sandbox`, drops them. Otherwise one sandbox's options
   would reach another.

When the sandbox comes from the file, the variable's and the flag's
`sandbox-options` go to it, as they would with `--sandbox`. With no
sandbox from any layer, `--sandbox-options` is an error, as it is
today, and the variable's options are ignored.

Apart from these rules, a later layer cannot clear a value the file
sets. `AGENT_STACKS_STACK_FILE=none` skips the whole file.

### 6. `dir` and paths

1. A launch reads plugins from the environment's own plugin folder,
   then from each `dir` entry in order, then from any local source the
   consumer names (Proposal 0005). When two plugins share a name, the
   one in the later folder wins, as
   [Proposal 0006](https://github.com/agent-stacks/agent-stacks-spec/pull/16)
   describes. `dir` entries are one more source in 0006's order, after
   the environments and before local sources.
2. Each entry is what `--dir` takes: a share folder, with plugins under
   `agent-plugins/<name>`. An entry supplies plugins only. Models still
   come from the one share folder the launch picks: `--dir`, else its
   variable, else the environment's.
3. `--dir` or its variable replaces the environment's folder and the
   `dir` entries, as `--dir` replaces the default today. This keeps
   `--dir` unchanged.
4. A relative path is joined to the folder of the file as it was named.
   Each path is then cleaned as text, removing `.` and `..` without
   resolving links. `~` and `$VARS` are not expanded.

### 7. Errors

1. A broken file stops the launch. That covers bad JSON, a schema
   violation, an unsupported or missing version, a key that differs
   from a known key only in case, and an `AGENT_STACKS_STACK_FILE` that
   names a missing file or a relative path. Skipping a broken file
   could launch with the wrong sandbox.
2. A client MAY also refuse a value it cannot use, such as an agent
   client it does not know, and says which.
3. An unknown key warns once per launch, so a typo such as `sandox` is
   noticed. Refusing it would break every file written for a newer
   minor version.

### 8. §7, Read the layout

§7 step 1, **Read the layout**, gains a first sentence. It comes
before the sentences Proposals 0005 and 0006 add:

> When a launch assembles a stack from the consumer's environment
> (§6.5), first read that environment's `stack.json`, if it has one,
> and stop if it is broken. Its values sit under the command line's
> and the environment variables', and its `dir` adds share folders,
> whose plugins are read after the environment's, unless the consumer
> names a share folder for this launch.

### 9. Notes in the spec

§5.4 gains, after its first paragraph:

> A default agent client for a launch, overridden on the command line,
> does not widen a stack. A stack assembled for one launch (§6.5) still
> has one agent client: the one named at launch, else the one its
> `stack.json` names.

§6.5 gains, after the environment-manifest binding:

> Such an environment can keep a `stack.json` in its project folder,
> holding defaults for launching the stack. It is not a declaration.

§11.1 and the design decision "Why a stack has no manifest yet" each
gain:

> The name `stack.json` is used for an author's launch defaults in a
> project folder. That file does not describe a built stack.

### 10. Bindings

This subsection is non-normative.

In a Flox environment, the project folder is `$FLOX_ENV_PROJECT`. The
reference implementation reads `$FLOX_ENV_PROJECT/stack.json` only when
`$FLOX_ENV_PROJECT/.flox` exists and `$FLOX_ENV` is inside it. So
`flox activate -r` and plain Nix read no file.

`agent-stacks check` validates a `stack.json` with the same reader
launch uses, and `doctor` shows which file it read and where each
value came from.

`mkAgentStack` launchers run
`agent-stacks --dir "$out/share" launch <adapter> -- "$@"`. Once launch
reads the file, they will set `AGENT_STACKS_STACK_FILE=none` to follow
[Finding the file](#3-finding-the-file) rule 3.

`flox push` sends only an environment's manifest and lock, so an
environment on FloxHub has no `stack.json`. Share it through Git for
now.

## Considered alternatives

**An amendment to Proposal 0004.** The record and `stack.json` are
written by different hands, live in different places and have
different readers. Keeping them apart keeps the record free of
hand-written values.

**`dir` replacing the default folder.** It would make `dir` and
`--dir` behave the same, but a project that adds its own share folder
would lose the installed plugins. Replacing can come with the removal
rules for layered stacks.

**Variables below `stack.json`.** The usual order is file, then
environment, then flags. The file is the author's default, which a
consumer's invocation should be able to change.

**`harness` instead of `agent`.** Keys follow the command line, and
the command line says `agent`.

**A `--no-stack-file` flag.** `AGENT_STACKS_STACK_FILE=none` is enough
for now. A flag can be added later without breaking anything.

## Open questions

1. **Its own version.** The design meeting said the file carries "the
   spec version". This proposal reads that as the file's own version,
   starting at 1.0.0 ([Version](#2-version)). Rok, Daniel and James to
   confirm.
2. **`plugin`.** Added once `launch --plugin` settles. Its rule is
   expected to be: the file's, then `AGENT_STACKS_LOCAL_PLUGINS`, then
   each flag, adding single plugin folders and never replacing
   anything.
3. **The name.** A review of Proposal 0004 asks for its record to be a
   `stack.json` at the top of a built stack, so that it is easy to
   find. Both files cannot have the name. Which keeps it?
4. **Outside an activated project.** Plain Nix and `flox activate -r`
   read no file, except through `AGENT_STACKS_STACK_FILE`. Should a
   client look elsewhere, such as up the folder tree to a repository's
   root?
5. **Several environments.** Variables are flattened across activated
   environments, so an outer environment's variable would beat a
   project's `stack.json`. The proposal that layers stacks decides.
