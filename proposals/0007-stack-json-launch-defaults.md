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

- **Reader**: an agent stack client (§3) that reads `stack.json`.
- **Project folder**: the folder holding an environment's definition,
  when it is kept in a project.
- **Share folder**: a folder laid out like a stack's `share/` (§5.1).
- **Invocation**: a launch's flags and environment variables.
- **Active environment**: an environment the consumer has entered; the
  innermost is the one entered last.

## Proposal

Every rule below is a recommendation in §2's sense, and a reader
SHOULD follow all of them, so one file means the same thing to each.
The reference implementation's launch follows them once it reads the
file.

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
2. In any environment, `AGENT_STACKS_STACK_FILE` overrides that: an
   absolute path names another file, `none` means no file, and an
   empty value means unset.
3. A stack's own launcher (`bin/<stack-name>`) does not read the file.
4. The file gets the same trust as the innermost active environment's
   own definition.

### 3. The keys

| Key | Holds | Flag | Variable |
| --- | --- | --- | --- |
| `agent` | text | the agent argument (`launch claude`) | none |
| `sandbox` | text | `--sandbox` | none |
| `sandbox-options` | an object | `--sandbox-options` | `AGENT_STACKS_SANDBOX_OPTIONS` |
| `model-url` | text | `--model-url` | `AGENT_STACKS_MODEL_URL` |
| `model-api` | text | `--model-api` | `AGENT_STACKS_MODEL_PROTOCOLS` (a comma-separated list) |
| `default-model` | text | `--default-model` | `AGENT_STACKS_DEFAULT_MODEL` |
| `dir` | a list of paths | `--dir` | `AGENT_STACKS_PLUGIN_DIR` |

Flags and variables are the reference implementation's, and keys
inside `sandbox-options` are the sandbox's own. `sandbox` follows
Proposal 0001, and the model keys follow Proposal 0002. A `plugin` key
waits for `launch --plugin` (agent-stacks-cli #401; open question 2).
`--config-dir`, arguments after `--`, variable-only inputs such as
`AGENT_STACKS_GATEWAY`, and a `name` key are left out.

### 4. Combining with the invocation

1. Values combine in layers, `stack.json` first and the invocation
   last, so later proposals can add layers between them.
2. Flags and variables together are one layer, and combine as they do
   today.
3. With no file, a launch does exactly what it does today.
4. A scalar comes from the last layer that sets it, and lists append,
   except where a rule below says otherwise.
5. When the file names an agent, a bare launch starts it and
   `launch -- <args>` passes the arguments to it; otherwise the first
   word, after `--` or not, is the agent, as today.
6. `sandbox-options`: the file's, then the variable's, then the flag's,
   laid over each other: objects key by key, lists joined without
   repeats, anything else from the later layer.
7. `model-url`, `model-api` and `default-model` fall back to what the
   reader finds without a file, subject to rules 8 and 9.
8. `model-url` and `model-api` come as a pair from the last layer that
    sets either; if that layer sets only one, the other is found as if
    there were no file.
9. The file's `default-model` is dropped when the file names an agent
    and the launch uses a different one; with no `agent` in the file,
    it applies to whatever agent launches.
10. The file's `sandbox-options` are dropped when the sandbox in use is
    not the file's, including when the file names no sandbox.
11. When the sandbox comes from the file, the variable's and the flag's
    options go to it.
12. With no sandbox from any layer, `--sandbox-options` is an error and
    the variable's options are ignored.
13. Apart from rules 8 to 10 and rule 5.4, a later layer cannot clear
    a value the file sets.

### 5. `dir` and paths

1. Plugins are read from every active environment's share folder,
   then each `dir` entry, then any local source (Proposal 0005), and on
   a shared name the later one wins, as in
   [Proposal 0006](https://github.com/agent-stacks/agent-stacks-spec/pull/16).
2. Each entry is a share folder, as `--dir` takes, and supplies only
   its `agent-plugins/<name>`.
3. Models come from one share folder: `--dir`, else its variable, else
   the innermost active environment's.
4. `--dir` or its variable replaces every active environment's share
   folder and the `dir` entries.
5. A relative path is joined to the folder in the file's path as given,
   and each path is cleaned as text, removing `.` and `..` without
   resolving links.
6. `~` and `$VARS` are not expanded.

### 6. Errors

1. A broken file stops the launch: bad JSON, a schema violation, an
   unsupported or missing version, a known key given twice, a key that
   differs from a known key only in case, or an
   `AGENT_STACKS_STACK_FILE` that is relative or names a missing file.
2. A reader MAY refuse a value it cannot use, such as an unknown agent
   client, and says which.
3. An unknown key warns once per launch.

### 7. Changes to the spec

- §7 step 1, **Read the layout**, gains a first paragraph, before the
  sentences Proposals 0005 and 0006 add: "When a launch assembles a
  stack from the consumer's active environments, first read the
  innermost one's `stack.json`, if it has one. A broken `stack.json`
  stops the launch, unlike an invalid component. Its values sit under
  the command line's and the environment variables', and its `dir`
  adds share folders, read after every active environment's and before
  any local source, unless the consumer names a share folder for this
  launch."
- §5.4 gains, after its first paragraph: "A default agent client for a
  launch, overridden on the command line, does not widen a stack: a
  stack assembled for one launch has one agent client, the one named
  at launch, else the one its `stack.json` names."
- §6.5 gains, after the environment-manifest binding: "Such an
  environment can keep a `stack.json` of launch defaults in its
  project folder. It is not a declaration."
- Unless open question 3 gives the name to 0004's record, §11.1 drops
  "a `stack.json`" from its sketch, "Why a stack has no manifest yet"
  says "a stack-level manifest" instead of "a `stack.json`", and both
  gain: "The name `stack.json` is used for an author's launch
  defaults."

### 8. Bindings

This subsection is non-normative.

- In Flox, the project folder is `$FLOX_ENV_PROJECT`, read only when
  `$FLOX_ENV_PROJECT/.flox` is a folder and `$FLOX_ENV` is inside it,
  so `flox activate -r` and plain Nix read no file.
- `agent-stacks check` will validate the file once agent-stacks-cli
  #408 lands, with the reader launch will use, and `doctor` will show
  where each value came from.
- `mkAgentStack` launchers will set `AGENT_STACKS_STACK_FILE=none` to
  follow rule 2.3.
- `flox push` does not carry `stack.json`; share it through Git.

## Rationale

- The file has its own version so that a change elsewhere in the spec
  breaks no file, and its schema is named `stack-file` so it is not
  confused with 0004's `stack.schema.json`.
- Unknown keys warn so a newer minor version still reads, and a broken
  file stops the launch because skipping it could pick the wrong
  sandbox.
- The invocation sits above the file so the consumer can change the
  author's default, and the file sits above a reader's own fallbacks
  because it is the author's explicit choice.
- `sandbox-options` are dropped with another sandbox because options
  always belong to one sandbox.
- `dir` adds and `--dir` replaces, which keeps `--dir` as it is.

## Open questions

1. The design meeting said "the spec version"; this reads it as the
   file's own. Rok, Daniel and James to confirm.
2. Should a `plugin` key add to `AGENT_STACKS_LOCAL_PLUGINS` and each
   `--plugin` (agent-stacks-cli #401) rather than replace them?
3. A review of 0004 wants its record named `stack.json`; which file
   keeps the name?
4. Outside an activated project, should a reader look up the folder
   tree to a repository's root?
5. An outer environment's variable beats a project's `stack.json`;
   should it, once stacks layer?
