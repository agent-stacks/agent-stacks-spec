# Proposal 0007: stack.json, a stack's launch defaults

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §7, with notes in §5.4,
  §6.5, §11.1 and the design decision "Why a stack has no manifest
  yet".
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

- **Client**: an agent stack client (§3) that reads `stack.json`.
- **Project folder**: the folder that holds an environment's
  definition, when the environment is kept in a project.
- **Invocation**: the flags and environment variables a launch is
  given.

## Proposal

Each rule is a recommendation in §2's sense: a client SHOULD follow
them all, so one file means the same thing to each.

### 1. The file

```json
{
  "$schema": "https://agent-stacks.org/schemas/stack-file/1.0.0/stack-file.schema.json",
  "launch": {
    "agent": "claude",
    "sandbox": "nono",
    "sandbox-options": { "allowedDomains": ["github.com"] },
    "dir": ["./share"]
  }
}
```

1. `$schema` is required; `launch` is optional; text values are
   non-empty strings.
2. The file has its own version, starting at 1.0.0. Its schema is
   `https://agent-stacks.org/schemas/stack-file/<version>/stack-file.schema.json`.
3. A client reads the file with the newest schema it knows of the same
   major version; keys from a newer minor version are unknown keys. A
   different major version, or no `$schema`, is an error.

### 2. Finding the file

1. A client reads `stack.json` only from the project folder of the
   environment the consumer activated, and never falls back to the
   working directory.
2. `AGENT_STACKS_STACK_FILE` overrides that: an absolute path names
   another file, `none` means no file, an empty value means unset, and
   a relative path is an error.
3. A stack's own launcher (`bin/<stack-name>`) does not read the file.
4. The file gets the same trust as the activated environment's own
   definition.

### 3. The keys

| Key | Flag | Variable |
| --- | --- | --- |
| `agent` | the agent word (`launch claude`) | none |
| `sandbox` | `--sandbox` | none |
| `sandbox-options` | `--sandbox-options` | `AGENT_STACKS_SANDBOX_OPTIONS` |
| `model-url` | `--model-url` | `AGENT_STACKS_MODEL_URL` |
| `model-api` | `--model-api` | `AGENT_STACKS_MODEL_PROTOCOLS` (a comma-separated list) |
| `default-model` | `--default-model` | `AGENT_STACKS_DEFAULT_MODEL` |
| `dir` | `--dir` | `AGENT_STACKS_PLUGIN_DIR` |

Flags and variables are the reference implementation's. Keys are the
exact flag names; keys inside `sandbox-options` are the sandbox's own.
The sandbox keys follow
[Proposal 0001](https://github.com/agent-stacks/agent-stacks-spec/pull/4)
and the model keys
[Proposal 0002](https://github.com/agent-stacks/agent-stacks-spec/pull/7).
A `plugin` key waits for `launch --plugin`
([agent-stacks-cli #401](https://github.com/agent-stacks/agent-stacks-cli/pull/401),
[Proposal 0005](https://github.com/agent-stacks/agent-stacks-spec/pull/15)).
`--config-dir`, arguments after `--`, variable-only inputs such as
`AGENT_STACKS_GATEWAY`, and `name` are left out.

### 4. Combining with the invocation

1. Combining is a fold over layers, `stack.json` first and the
   invocation last; flags and variables together are one layer and
   combine as they do today.
2. With no file, a launch does exactly what it does today.
3. `agent`: the agent named at launch, else the file's. A bare launch
   starts the file's agent, and `launch -- <args>` passes the
   arguments to it; without `--`, the first word is still the agent.
4. `sandbox`: the flag, else the file.
5. `sandbox-options`: the file's, then the variable's, then the flag's,
   laid over each other: objects key by key, lists joined without
   repeats, anything else from the later layer.
6. `model-url`, `model-api` and `default-model`: the flag, else the
   variable, else the file, else what the client finds without a file.
7. `model-url` and `model-api` come as a pair from the last layer that
   sets either; a half that layer leaves unset is found as with no
   file.
8. The file's `default-model` is dropped when the file names an agent
   and the launch uses a different one. With no `agent` in the file,
   it applies to whatever agent launches.
9. The file's `sandbox-options` are dropped when the sandbox in use is
   not the file's, including when the file names no sandbox, because
   options belong to one sandbox.
10. When the sandbox comes from the file, the variable's and the flag's
    options go to it. With no sandbox from any layer,
    `--sandbox-options` is an error and the variable's options are
    ignored.
11. A later layer cannot clear a value the file sets, except as rules 7
    to 9 say. `AGENT_STACKS_STACK_FILE=none` skips the file.

### 5. `dir` and paths

1. Plugins are read from the environment's own folder, then each `dir`
   entry, then any local source (Proposal 0005); on a shared name the
   later one wins, as in
   [Proposal 0006](https://github.com/agent-stacks/agent-stacks-spec/pull/16).
2. Each entry is a share folder, as `--dir` takes, and supplies only
   its `agent-plugins/<name>`; models come from the one share folder
   the launch picks.
3. `--dir` or its variable replaces the environment's folder and the
   `dir` entries.
4. A relative path is joined to the folder of the file as named, and
   each path is cleaned as text without resolving links; `~` and
   `$VARS` are not expanded.

### 6. Errors

1. A broken file stops the launch: bad JSON, a schema violation, an
   unsupported or missing version, a key that differs from a known key
   only in case, or an `AGENT_STACKS_STACK_FILE` that names a missing
   file or a relative path.
2. A client MAY refuse a value it cannot use, such as an unknown agent
   client, and says which.
3. An unknown key warns once per launch.

### 7. Changes to the spec

- §7 step 1, **Read the layout**, gains a first sentence, before those
  Proposals 0005 and 0006 add: "When a launch assembles a stack from
  the consumer's environment (§6.5), first read that environment's
  `stack.json`, if it has one, and stop if it is broken."
- §5.4 gains: "A default agent client for a launch, overridden on the
  command line, does not widen a stack: a stack assembled for one
  launch still has one agent client."
- §6.5 gains: "Such an environment can keep a `stack.json` of launch
  defaults in its project folder. It is not a declaration."
- §11.1 and "Why a stack has no manifest yet" gain: "The name
  `stack.json` is used for an author's launch defaults, not for a
  description of a built stack."

### 8. Bindings

This subsection is non-normative.

- In Flox, the project folder is `$FLOX_ENV_PROJECT`, read only when
  `$FLOX_ENV_PROJECT/.flox` exists and `$FLOX_ENV` is inside it, so
  `flox activate -r` and plain Nix read no file.
- `agent-stacks check` validates the file with launch's reader, and
  `doctor` shows where each value came from.
- `mkAgentStack` launchers will set `AGENT_STACKS_STACK_FILE=none`.
- `flox push` does not carry `stack.json`; share it through Git.

## Rationale

- **Its own version**, so that a change elsewhere in the spec breaks no
  file; `stack-file` keeps its schema apart from 0004's
  `stack.schema.json`.
- **Unknown keys warn** rather than fail, so a file for a newer minor
  version still reads; a broken file stops the launch, because
  skipping it could pick the wrong sandbox.
- **Variables sit above the file**: file, then environment, then
  flags, so the consumer can change the author's default.
- **The file sits above a client's own fallbacks**, because it is the
  author's explicit choice.
- **`dir` adds and `--dir` replaces**, which keeps `--dir` as it is
  and keeps installed plugins when a project adds its own.
- **`agent`, not `harness`**: keys follow the command line.
- **No `--no-stack-file` flag** yet; `none` is enough, and a flag can
  be added later.
- **A separate proposal from 0004**: the two files have different
  authors, places and readers.

## Open questions

1. The design meeting said the file carries "the spec version"; this
   reads it as the file's own version. Rok, Daniel and James to
   confirm.
2. `plugin`: expected to be the file's, then `AGENT_STACKS_LOCAL_PLUGINS`,
   then each flag, never replacing anything.
3. A review of 0004 wants its record named `stack.json`; which file
   keeps the name?
4. Outside an activated project, should a client look up the folder
   tree to a repository's root?
5. An outer environment's variable beats a project's `stack.json`; the
   proposal that layers stacks decides whether it should.
