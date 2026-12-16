# Proposal 0007: stack.json, a stack's launch defaults

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §7, with changes to §5.4,
  §6, §6.5, §11.1, §11.3 and "Why a stack has no manifest yet". See
  [Changes to the spec and other proposals](#7-changes-to-the-spec-and-other-proposals).
- Amends: [Proposal 0001](https://github.com/agent-stacks/agent-stacks-spec/pull/4),
  [Proposal 0002](https://github.com/agent-stacks/agent-stacks-spec/pull/7),
  [Proposal 0004](https://github.com/agent-stacks/agent-stacks-spec/pull/9)
  and [Proposal 0006](https://github.com/agent-stacks/agent-stacks-spec/pull/16),
  as the same section says.
- Scope: A file the author writes beside an environment, holding the
  default arguments for a launch. Launch defaults only.

## Summary

This proposal adds `stack.json`, an optional hand-written file in an
environment's project folder. It holds launch defaults under `launch`,
with keys named after the launch flags, so a bare launch starts the
stack the way its author meant. The command line layers last. Its
schema is [`stack-file.schema.json`](0007/stack-file.schema.json).

[Proposal 0004](https://github.com/agent-stacks/agent-stacks-spec/pull/9)'s
record is what the builder writes about a built stack. `stack.json` is
what the author writes about how to launch it, and it never sits inside
a built stack.

## Motivation

Today a stack's launch settings live on a long command line, such as
`launch --sandbox nono --sandbox-options '{…}' --default-model <id>
claude`, or in scattered environment variables. The sandbox and the
agent client have no variable at all.

## Out of scope

- Layering several stacks, where a merge across files keeps the
  move-together rules (rules 4.6, 4.7 and 4.8) rather than folding key
  by key.
- Locked values and organization policy.
- A stack record (Proposal 0004).
- Signing, an author field, a parent stack and a bill of materials.
- Generating the file.
- A start-fresh option that leaves out plugins synced from the cloud.
- Migrating a file across major versions.

## Terms

- **Reader**: an agent stack client (§3) that reads `stack.json`.
- **Project folder**: the folder an environment belongs to, which
  holds its definition.
- **Share folder**: a folder laid out like a stack's `share/` (§5.1).
- **Invocation**: a launch's flags and the variables in the table in
  [The keys](#3-the-keys).
- **Active environment**: an environment the consumer has entered; the
  innermost is the one entered last.
- **Reference implementation**: agent-stacks-cli, the agent stack
  client that Proposals 0001 to 0006 also cite; not a stack's own
  launcher.

## Proposal

Every rule in sections 1 to 6 is a recommendation in §2's sense. A
reader SHOULD follow all of them, so one file means the same thing to
each.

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

1. The schema gives the types: the schema requires `$schema`, `launch`
   is an object, text values are non-empty strings, and no key it names
   takes `null`.
2. The file has its own version, starting at 1.0.0. A version is three
   numbers without leading zeros. Once the maintainers accept this proposal,
   agent-stacks.org serves the schema at
   `https://agent-stacks.org/schemas/stack-file/<version>/stack-file.schema.json`.
3. A reader reads the file with the newest schema it knows of the same
   major version. So keys from a newer minor version are unknown keys.
   A reader SHOULD NOT fetch the `$schema` URL; it reads the file with
   a schema it already has.
4. A minor version only adds keys that a reader can set aside safely.
   Setting such a key aside does not change which agent client,
   sandbox or endpoint runs, and does not loosen the sandbox. Any other change
   takes a new major version.

### 2. Finding the file

1. A reader reads a file named exactly `stack.json`, only from the
   project folder of the innermost active environment, and never from
   the working directory.
2. `AGENT_STACKS_STACK_FILE` overrides that, whether or not an
   environment is active. An absolute path names another file, `none`
   means no file, and an empty value means unset.
3. A stack's own launcher (`bin/<stack-name>`) MAY set
   `AGENT_STACKS_STACK_FILE=none` when that variable is unset. Then a
   built stack reads no file unless the caller names one. So does
   every launch that inherits its environment, even from a project
   activated inside it.
4. A reader trusts the file as it trusts the innermost active
   environment's own manifest, whose hooks already run. A file the
   variable names gets the trust of whatever set the variable.
5. A reader SHOULD let the consumer see which values it took from the
   file, and the file's path. It SHOULD also note each of the file's
   values it set aside under rules 4.6 to 4.8, and why.
6. A reader MAY set `AGENT_STACKS_STACK_FILE=none` for the agent
   clients it starts, so a launch inside one does not start the file's
   sandbox again.
7. A consumer can activate the innermost active environment from a
   project folder that is not its own, as with `flox activate -r`.
   When that folder has a `stack.json`, a reader SHOULD note that it
   does not read the file, and name its path. This does not apply when
   `AGENT_STACKS_STACK_FILE` is `none`, which already asks for no file.
   When `AGENT_STACKS_STACK_FILE` is `none`, a reader SHOULD note the
   `stack.json` it would read otherwise, and name its path (ADR 0075).

### 3. The keys

| Key | Holds | Flag | Variable |
| --- | --- | --- | --- |
| `agent` | an agent client's name | the agent argument (`launch claude`) | none |
| `sandbox` | a sandbox's name (`nono` runs `agent-sandbox-nono`) | `--sandbox` | none |
| `sandbox-options` | an object | `--sandbox-options` | `AGENT_STACKS_SANDBOX_OPTIONS` |
| `model-url` | an `http` or `https` URL | `--model-url` | `AGENT_STACKS_MODEL_URL` |
| `model-api` | one protocol name | `--model-api` | `AGENT_STACKS_MODEL_PROTOCOLS` (a comma-separated list) |
| `default-model` | a model id | `--default-model` | `AGENT_STACKS_DEFAULT_MODEL` |
| `dir` | a list of paths | `--dir` | `AGENT_STACKS_PLUGIN_DIR` |

Flags, variables, agent client names and sandbox names are the reference
implementation's until a shared vocabulary exists. Other readers refuse or
set aside an unknown one under rule 6.2. `agent` and `sandbox` are
single names, never paths. Keys inside `sandbox-options` are the
sandbox's own, except `modelGateway`, which the reference implementation
sets itself for the model gateway it hands the agent client. A
`plugin` key
for local plugins can follow
[Proposal 0005](https://github.com/agent-stacks/agent-stacks-spec/pull/15).
The file has no key for `--config-dir`, for arguments after `--`, or
for variable-only inputs such as `AGENT_STACKS_GATEWAY`, and no `name`
key.

### 4. Combining with the invocation

1. Values combine in layers, `stack.json` first and the invocation
   last, so later proposals can add layers between them.
2. Flags and variables together are one layer. An empty option value
   or variable is unset. Flags and variables combine as rules 4.5,
   4.6, 4.9, 5.4 and 5.5 say. Otherwise a flag beats its variable.
3. A value comes from the last layer that sets it, except where a rule
   below says otherwise.
4. When the file names an agent client, an agent argument names
   another agent client. The agent argument is the first positional
   word before the `--` that ends launch's options. A `--` given as an
   option's value does not end them. The other agent client gets the
   words after the agent argument, less one leading `--`. A launch with
   no agent argument, or `launch -- <words>`, starts the file's agent
   client with those words. With no agent client in the file, the first
   positional word names the agent client, after `--` or not, as today.
   A reader SHOULD note when the first word handed to the file's agent
   client names another agent client.
5. `sandbox-options`: a reader lays the file's, then the variable's,
   then the flag's over each other. It lays objects key by key. A later
   list adds the items an earlier one lacks, compared by value (`1` and
   `1.0` are one item). Any other value comes from the later source. A
   key repeated within one object keeps its last value. A flag's or
   variable's options alone reach the sandbox as written. The exception
   is a launch that hands the agent client a model gateway (Proposal
   0002). Options from the variable or the flag that set a top-level
   `modelGateway` stop the launch (ADR 0061).
6. `model-url` and `model-api` each come from the flag, else the
   variable. A protocols variable that names no protocol, only commas
   and white space, is unset. When no flag or variable sets either key,
   both come from the file. A reader finds anything still unset as
   Proposal 0002 finds it. With no URL, the URL comes from the stack's
   declared endpoint, then its gateway package. For a URL with no
   protocol, the protocol comes from the models the stack declares at
   that URL. Else 0002's rule for an endpoint named without a protocol
   applies.
7. A reader sets the file's `default-model` aside when the file names
   an agent client and the launch uses a different one. It also sets
   it aside when rule 4.6 sets aside the file's `model-url`. A file
   with no `agent` ties `default-model` to no agent client. A file with
   no `model-url` ties it to no endpoint. The file's `model-url` and
   `model-api` stay with another agent client.
8. A reader sets the file's `sandbox-options` aside when the file
   names no sandbox. It also sets them aside when the sandbox in use
   is not the file's. It does the same when `--sandbox` names the
   sandbox, even the file's own. So the file's options never widen a
   sandbox chosen at launch.
9. With no sandbox from any layer, the file's included,
   `--sandbox-options` is an error. A reader then sets the variable's
   options aside.
10. A later layer cannot clear a value the file sets. The exceptions
    are rules 4.6, 4.7, 4.8 and 6.2, and `--dir` or its variable
    replacing `dir`. In `sandbox-options`, a later layer can replace a
    key's value, including with `null` or `false`. The sandbox then
    receives that value. But a list laid over a list only gains items.
    And a later layer cannot delete a top-level key.

| File | Launch | Result |
| --- | --- | --- |
| `agent: codex` | `launch -- -p x` | codex with `-p x` |
| `agent: claude` | `launch -- codex` | claude with `codex` |
| `model-url: A`, `default-model: X` | `--model-api P` only | P with the stack's declared endpoint or gateway package, else an error; without X |
| `model-url: A`, `default-model: X` | `--model-url A` | A from the flag, without X |
| `default-model: X`, no `model-url` | `--model-url B` | B with X |

### 5. `dir` and paths

1. Once a reader reads `dir` as plugin sources of
   [Proposal 0006](https://github.com/agent-stacks/agent-stacks-spec/pull/16),
   it reads the `dir` entries in a set order. The change to 0006 in
   [Changes to the spec and other proposals](#7-changes-to-the-spec-and-other-proposals)
   gives that order. The reference implementation does not read them
   yet.
2. Until then, a reader checks `dir` as rule 6.1 says. When the file
   sets a non-empty `dir`, the reader warns once per launch that it
   does not use it. It reads plugins as today, from the innermost
   active environment's share folder.
3. Once a reader reads `dir`, each entry is a share folder, as `--dir`
   takes, and supplies only its `agent-plugins/<name>`. A reader sets
   aside, with a warning, an entry that is missing or not a folder.
   Such an entry does not stop the launch.
4. Models come from the last share folder that holds an
   `agent-models/` folder. A reader looks among the `--dir` folders
   when there are any. Else it looks among those the variable names.
   Else it looks among the environment share folders of rule 5.5, in
   the order rule 5.1 gives. A `dir` entry never supplies models
   (rule 5.3).
5. `--dir`, else its variable, replaces the environment share folders
   that plugins come from. These are the innermost environment's
   share folder, and later every active environment's. Once a reader
   reads `dir` (rule 5.1), `--dir` or its variable also replaces the
   `dir` entries. `--dir` and its variable both mean "read exactly
   these share folders". A reader finds the active environments' share
   folders itself, or gets them from the program that starts it. That
   program hands them over as the environment share folders, never as
   `--dir` or its variable. So, once a reader reads `dir`, a launch
   with no `--dir` and no variable reads the `dir` entries after those
   folders. It reads them in the order rule 5.1 gives.
6. A reader joins a relative path to the folder of the file's path. It
   cleans each path as text: it removes `.` and `..` and does not
   resolve links.
7. A reader does not expand `~` and `$VARS`.

### 6. Errors

1. A broken file stops the launch. A file is broken in each of these
   cases:

   - A path whose folder entry exists but is not a readable regular
     file. A dangling link is such an entry.
   - Bad JSON.
   - A schema violation.
   - A `$schema` that is not a stack-file schema URL. A reader accepts
     one trailing `#`.
   - An unsupported or missing version.
   - A known key given twice.
   - A key that differs from a known key only in ASCII case.
   - A top-level `modelGateway` key in the file's `sandbox-options`,
     when those options reach the sandbox.
   - A file too large for the reader. A reader SHOULD accept a file of
     1 MiB.
   - A project folder that the reader cannot inspect.
   - An `AGENT_STACKS_STACK_FILE` that is relative or names a missing
     file.

2. A reader MAY refuse a value it cannot use, or set it aside with a
   warning. An unknown agent client name is such a value. So is a sandbox for
   an agent client that cannot run in one. Either way, the reader names
   the value.
3. An unknown key warns once per launch.

### 7. Changes to the spec and other proposals

- §7 step 1, **Read the layout**, gains a first paragraph: "When an
  agent stack client assembles a stack for one launch (§6.5), it first
  reads a `stack.json`. It reads the file of the consumer's innermost
  active environment, the one entered last, or the file the consumer
  names instead, if any. A launch through a stack's own launcher
  (§5.1) MAY read none unless the caller names one. Any launch that
  inherits that launcher's environment then reads none too. A broken
  `stack.json` stops the launch, unlike an invalid component. Its
  values sit under the launch's flags and the variables that stand for
  them."
- Proposal 0006's order, in its rule 1, gains a sentence after the
  other stacks and before the local sources: "Then each `dir` entry in
  the `stack.json` the launch reads, in the file's order." The quoted
  §7 text gains, after its first paragraph: "Share folders named in
  place of the environments' own replace the active environments'
  share folders and the `dir` entries. A local source still adds."
- Proposal 0006's Out of scope item on which agent client runs when
  the sources are two stacks gains: "For a stack assembled at launch,
  Proposal 0007 answers it: the agent client named at launch, else the
  one its `stack.json` names (§5.4). For built stacks it stays with
  §11.2."
- Proposal 0002's "Finding the endpoint" changes in three places. Its
  "a later place is not merged into it" gains "except a file
  `model-api` (Proposal 0007), which applies to the URL a later place
  names". Its list of what declares the protocols gains "no file
  `model-api`". Its "the model keys of the `stack.json` a launch reads
  also name a model" gains "once rules 4.6 and 4.7 of Proposal 0007
  have applied".
- Proposal 0004's open question 5, on launch defaults, points here.
- [Proposal 0001](https://github.com/agent-stacks/agent-stacks-spec/pull/4)'s
  considered alternative "A field in a stack manifest" notes that this
  file's `sandbox` key is a launch default, not that manifest.
- §5.4's first paragraph becomes: "A stack names one agent client.
  Not a list, and not a set to choose from at launch." It then gains:
  "A default agent client for a launch, overridden on the command
  line, does not widen a stack. A stack assembled for one launch has
  one agent client: the one named at launch, else the one its
  `stack.json` names."
- §6's "There is deliberately no file here" becomes "There is
  deliberately no file for a declaration here"; §6.4 stays.
- §11.3's **Sandboxing** item gains: "A `stack.json` (Proposal 0007)
  can name a sandbox as a launch default. That does not settle where
  the sandbox belongs."
- §6.5's command-line binding gains "and the defaults in the
  `stack.json` the launch reads", after "the active environment's
  `share/agent-plugins/`".
- After the environment-manifest binding, §6.5 gains: "Such an
  environment can keep a `stack.json` of launch defaults in its project
  folder. It is not a declaration."
- If Proposal 0004 is adopted, its text for §11.1 and for "Why a stack
  has no manifest yet" already carries the note, and this item does
  nothing. Otherwise §11.1's "It would be a `stack.json` that names"
  becomes "It would be a file that names". "Why a stack has no
  manifest yet" says "a stack-level manifest" instead of "a
  `stack.json`". Both gain: "The name `stack.json` is used for an
  author's launch defaults."
- Appendix A stays: its list is for built stacks, which read no file
  unless the caller names one (rule 2.3).

### 8. Bindings

This subsection is non-normative. It describes the reference implementation
(ADR 0075).

- In Flox, the project folder is `$FLOX_ENV_PROJECT`, read only when
  `$FLOX_ENV_PROJECT/.flox` is a folder and `$FLOX_ENV` is inside it.
  So `flox activate -r` and plain Nix read no file unless
  `AGENT_STACKS_STACK_FILE` names one.
- `agent-stacks check-stack <path>` checks a file with the reader
  launch uses.
- `flox push` does not carry `stack.json`; share it through Git.

## Rationale

- The file has its own version so that a change elsewhere in the spec
  breaks no file, and its schema is named `stack-file` so it is not
  confused with 0004's `stack.schema.json`.
- Unknown keys warn so a newer minor version still reads, and a broken
  file stops the launch because skipping it could pick the wrong
  sandbox.
- The file is read at each launch, so a checked-out branch can change
  the sandbox and the model endpoint the agent client talks to. The
  reference implementation writes none of the consumer's own
  credentials for that endpoint, at most a placeholder. But the agent
  client still inherits the consumer's environment, and agent clients
  differ. One can send credentials to whatever endpoint it is given,
  the file's included. It can take them from that environment, such as
  custom headers, or from its own settings (Claude's `apiKeyHelper`,
  for one). That is why rule 2.4 trusts the file like the environment's
  manifest, and rule 2.5 lets the consumer see the values.
- The invocation sits above the file so the consumer can change the
  author's default, and the file sits above the stack's own model
  sources because it is the author's explicit choice.
- `--dir` and its variable replace the `dir` entries because they
  mean "read exactly these share folders", as they do today. That
  sets `dir` aside only when one of them is set. A reader finds the
  active environments' share folders itself, as `flox agent` finds
  `$FLOX_ENV/share`. Or the program that starts it hands them over,
  never as `--dir` or its variable.
- `sandbox-options` are set aside with another sandbox because options
  always belong to one sandbox. They are also set aside with a sandbox
  that `--sandbox` names, even the file's own. The consumer chose that
  sandbox at launch, and the file's options never widen it. The file's
  `default-model` is set aside with its `model-url` because the id named
  a model at that URL.

## Rollout

1. The reference implementation reads the file and warns about an
   unused `dir` (rule 5.2). It reads `launch --dir -- codex` as rule
   4.4 says. Its `doctor` shows the values it took from the file, and
   the file's path (rule 2.5).
2. The reference packages' stack launchers set
   `AGENT_STACKS_STACK_FILE=none` when it is unset (rule 2.3). This is
   agent-pkgs PR #236, not yet merged.
3. The reference implementation says when the project folder a
   `flox activate -r` was started in has a `stack.json` it does not
   read (rule 2.7). Saying so for an outer environment's file, such as
   a home `stack.json` under a project activated on top, waits for
   layered `stack.json` files.
4. The schema is published, and the proposal goes into the
   specification.

## Open questions

1. Should the file carry its own version, as here, or the
   specification's?
2. An outer environment's variable beats a project's `stack.json`;
   should it, once stacks layer?
3. Should the schema URL use agent-stacks.org, and `schemas/<name>/`
   where 0004 uses `schemas/<version>/`?
4. How do the file's `sandbox` and options meet 0001's carried sandbox,
   disable switch and sandbox names, when a later layer can replace an
   option's value but not delete the key (rule 4.10)?
5. Should `--dir` and its variable add their folders after the file's
   `dir` entries, as lists append elsewhere, or replace them, as here
   (rule 5.5), so they keep meaning "read exactly these share
   folders"?
6. Should a built stack's own launcher find and apply the project's
   file, or read none unless the caller names one, as here (rule 2.3)?
