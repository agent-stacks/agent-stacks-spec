# Proposal 0010: Layered stack.json

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §7.
- Amends: [Proposal 0007](0007-stack-json-launch-defaults.md) (rules
  2.1, 2.4, 2.5, 2.7, 4.7, 4.8, 5.1, 5.2 and 5.5, every rule of its section
  4 that says "the file", its Out of scope item, and its section 7
  text on §5.4, §6.5 and §7 step 1),
  [Proposal 0006](0006-plugin-sources-join-by-name.md) and
  [Proposal 0002](0002-local-models.md). See
  [Changes to the spec and other proposals](#4-changes-to-the-spec-and-other-proposals).
- Scope: How a launch reads the `stack.json` of every active
  environment, not only the innermost. Launch defaults only.

## Summary

Proposal 0007 reads one `stack.json`, from the innermost active
environment. This proposal reads the one that each active environment
gives, from the outermost to the innermost, and folds them into one
set of launch defaults. The invocation still layers last.

It extends 0007. It does not restate it. A rule of 0007 that this
proposal does not name stays as written.

## Motivation

A consumer's home environment, a project environment in their home
folder, sets `agent: claude` and `sandbox: nono`. A project
environment, activated on top, sets `sandbox: srt`. The consumer
expects claude in `srt`. Under 0007, the launch reads only the
project's file, so it starts no agent client by default and loses the
home environment's choices.

[Proposal 0006](0006-plugin-sources-join-by-name.md) already lets a launcher
join the plugins of every active environment. The launch defaults need
the same treatment.

## Out of scope

- Locked values and organization policy, where a layer sets a value
  that a later layer cannot replace.
- An inner file clearing a value that an outer file sets.
- Naming a parent stack in the file.
- Migrating a file across major versions.
- Carrying `stack.json` with `flox push`.

## Terms

This proposal uses the terms of 0007.

- **Outer, inner**: the outermost active environment is the one the
  consumer entered first. The innermost is the one entered last.
- **Layer**: an active environment, or the invocation, in the order of
  rule 1.1. The invocation is the last layer. An environment with no
  layer file is a layer with no file.
- **Layer file**: the `stack.json` that a layer's environment gives
  (rule 1.2).

## Proposal

Every rule in sections 1 to 3 and 5 is a recommendation in §2's sense.
A reader SHOULD follow all of them.

### 1. One file for each layer

1. The layers are the active environments, outer first, then the
   invocation.
2. A project environment is one whose definition lives in a project
   folder. It gives the layer file `<project>/stack.json`. This is the
   file 0007 rule 2.1 finds. A reader gives a layer file only for an
   environment whose project folder it can find (section 6).
3. Any other environment gives no layer file. Its definition lives
   elsewhere, as with an environment that a consumer activates from
   FloxHub with `flox activate -r` or `flox activate -D`. So does an
   environment whose project folder the reader cannot find. Its share
   folder still loads (rule 3.1).
4. A reader trusts each layer file as it trusts its own environment's
   manifest. This extends 0007 rule 2.4 from the innermost environment
   to every layer.
5. `AGENT_STACKS_STACK_FILE` names one file in place of all layer
   files. `none` reads no file. Both work as 0007 rule 2.2 says.
6. 0007 rule 2.7 stays for the innermost environment only. A reader
   SHOULD give its note only when that folder's file is not a layer
   file it reads. With `none`, the note names the innermost
   environment's file, if it gives one. A reader cannot tell which
   folder started an outer environment that a consumer activated with
   `-r`, so it gives no note for one. With `none`, a reader skips the
   files of outer environments with no note.

### 2. Folding the files

A reader folds the layer files from the outermost to the innermost.
The result is one set of values, which meets the invocation under 0007
section 4.

Rules 2.5 to 2.8 take three inputs from the invocation: the agent
client that launches, the sandbox in use and the `model-url` in use
(0007 section 4). So the folded values are the result for one
invocation, not for the files alone. With layer files, rules 2.5 to
2.8 take the place of 0007 rules 4.7 and 4.8. A reader does not run
those two rules again on the folded values.

A file that two layers reach folds at each of its places. Its `dir`
entries keep the place of the first (rule 3.1).

1. A single value comes from the last file that sets it. Rules 2.2, 2.3 and
   2.5 to 2.8 give the exceptions.
2. Each file keeps its `dir` entries with its layer, in its own
   order. A reader does not join the lists of different files. Rule 3.1
   says where each list goes. A reader resolves each entry against the
   folder of its own file (0007 rule 5.6).
3. A reader lays the `sandbox-options` over each other, file by file,
   key by key. Only the files that rule 2.5 keeps take part. A later
   list adds the items an earlier one lacks (0007 rule 4.5).
4. A value stays with its own file when the values belong together
   (ADR 0075). Rules 2.5 to 2.8 say which.
5. A file's `sandbox-options` take part only when the sandbox in use
   is that file's own sandbox, and `--sandbox` does not name it. A
   file that names no sandbox has none of its own. A reader sets its
   `sandbox-options` aside, even when an earlier file names the
   sandbox in use. This applies 0007 rule 4.8 to each file in turn.
6. `model-url` and `model-api` fold as a pair. A later file that sets
   either one replaces both. So a URL never pairs with the protocol of
   another file.
7. A file's `default-model` applies only when two things hold. The
   agent client that launches is that file's agent client, or the file
   names none. The file set the `model-url` in use, and not another
   source that gives the same URL, or the file names none. Otherwise a
   reader sets it aside (0007 rule 4.7).
8. When more than one file's `default-model` applies, the last one
   wins. When the last file's `default-model` is set aside, an earlier
   file's `default-model` that applies comes back.
9. A reader SHOULD let the consumer see, for each value, the file it
   came from (0007 rule 2.5). For a value that rule 2.3 lays
   together, and for a `dir` entry, it SHOULD name each file that gave
   a key or an item. It SHOULD name each value that a later file
   replaced, and each value that rules 2.5 to 2.8 set aside. With no
   invocation, as in `doctor`, a reader assumes a launch with no flag,
   variable or
   agent argument. The inputs of rules 2.5 to 2.8 are then the last
   `agent` and `sandbox` that the files set, and the URL they give.

| Outer file | Inner file | Launch | Result |
| --- | --- | --- | --- |
| `default-model: my-fav` | `agent: codex`, `default-model: gpt-x` | `launch claude` | claude with `my-fav` |
| `default-model: my-fav` | `agent: codex`, `default-model: gpt-x` | `launch codex` | codex with `gpt-x` |
| `agent: claude`, `default-model: my-fav` | `default-model: other` | `launch` | claude with `other` |
| `agent: claude`, `default-model: m` | `agent: codex` | `launch` | codex with no model; `m` is claude's |
| `default-model: m` | `agent: codex` | `launch` | codex with `m`; the file names no agent |
| `model-url: U1`, `default-model: m1` | `agent: codex`, `model-url: U2`, `default-model: m2` | `launch claude` | claude with `U2` and no model; `m1` stays with `U1`, and `m2` with codex |
| `sandbox: nono` | `sandbox-options: {…}` | `launch` | `nono` without the project's options |
| `default-model: m` | `agent: codex` | `launch claude` | claude with `m`; the outer file names no agent |
| `model-url: U1`, `default-model: m` | `model-url: U2` | `launch` | `U2` with no model; `m` stays with `U1` |
| `model-url: U1`, `default-model: m` | none | `launch --model-url B` | `B` with no model; `m` stays with `U1` |
| `model-url: U1`, `model-api: P1` | `model-url: U2` | `launch` | `U2`; the protocol is found as 0002 says, and is not `P1` |
| `sandbox: nono`, `sandbox-options: {"a": 1}` | `sandbox: nono`, `sandbox-options: {"b": 2}` | `launch` | `nono` with `a` and `b` |
| `dir: [x]` | `dir: [y]` | `launch` | the outer share folder, `x`, the inner share folder, then `y`; each against its own file |
| `dir: [x]`, and `x` holds `secrets` | none, and the inner share folder holds `secrets` | `launch` | the inner `secrets` wins; `x` is read before it |

### 3. Plugins and models

1. A reader reads plugins layer by layer, outer first. For each
   environment, it reads the share folder first. Then it reads the
   `dir` entries of that environment's layer file (rule 2.2). Last
   come the local sources the consumer names, such as `--plugin`
   folders. All sources join by name under
   [Proposal 0006](0006-plugin-sources-join-by-name.md). So the more
   specific layer wins, as 0006 says.

   - A file that `AGENT_STACKS_STACK_FILE` names takes the place of
     the innermost environment's layer file. Its `dir` entries follow
     that environment's share folder. With no environment active,
     they come before the local sources.
   - An environment with no layer file gives its share folder only.
   - A folder that two layers name is read at its first place only
     (Proposal 0006).
2. Models come from the last share folder that holds an
   `agent-models/` folder, as 0007 rule 5.4 says. Without `--dir` and
   its variable, that is the last environment share folder that holds
   one, counting outer first. A `dir` entry never supplies models.
3. `--dir` and `AGENT_STACKS_PLUGIN_DIR` keep the meaning that 0007
   rule 5.5 gives. They replace the environment share folders and
   every file's `dir` entries. Open question 2 asks to change this.

### 4. Changes to the spec and other proposals

- Where 0007 section 4 says "the file", it means the values that
  section 2 here folds for the invocation. Rules 2.5 to 2.8 here say
  where a rule holds for each file. 0007 rules 4.1 and 4.10 count the
  folded files as the one file layer.
- Where 0007 section 7 names "the `stack.json` the launch reads" or
  "its `stack.json`" (§5.4, §6.5 and the item in Proposal 0006's Out
  of scope), it means the values that section 2 folds for the
  invocation.
- Where 0007 section 7 changes Proposal 0002's "Finding the
  endpoint", "the `stack.json` a launch reads" means the values that
  section 2 folds for the invocation.
  Its "rules 4.6 and 4.7 of Proposal 0007" also means rules 2.6 to 2.8
  here.
- 0007 rule 2.1 reads "from the project folder of the innermost active
  environment". It becomes "from the project folder of each active
  environment".
- 0007 rule 2.4 reads "the innermost active environment's own
  manifest". It becomes "the manifest of that file's environment".
- 0007 rule 2.5 reads "which values it took from the file, and the
  file's path". It becomes "which values it took from each file, and
  each file's path".
- 0007 rule 2.7 gains the limit of rule 1.6 here. Its Rollout step 3
  stays open for an outer environment started from another folder.
- 0007 rules 4.7 and 4.8 gain: "With layer files, rules 2.5 to 2.8 of
  Proposal 0010 take the place of this rule."
- 0007 rule 5.1 reads "it reads the `dir` entries in a set order". It
  becomes "it reads the `dir` entries of each file in a set order".
- 0007 rule 5.2 reads "When the file sets a non-empty `dir`". It
  becomes "When a file it reads sets a non-empty `dir`".
- 0007 rule 5.5 reads "reads the `dir` entries after those folders".
  It becomes "reads each file's `dir` entries after the share folder
  of its environment (rule 3.1 of Proposal 0010)".
- 0007's "Out of scope" item on layering several stacks points here.
- The text 0007 adds to §7 step 1 names the consumer's innermost
  active environment. It now names each active environment, outer
  first. It gains: "A `stack.json` on a different major version from
  another stops the launch."
- Proposal 0006's rule 1, as 0007 changes it, reads "Then each `dir`
  entry in the `stack.json` the launch reads, in the file's order."
  It becomes "After that stack's own share folder, each `dir` entry in
  the `stack.json` of its environment, in the file's order."
- Proposal 0006's §6.5 amendment says that reading each active
  environment's stack "waits until `flox agent` passes them". That
  sentence goes. A launcher finds the active environments itself, or
  gets them from the program that starts it (0007 rule 5.5).
- Proposal 0006's Out of scope item on the sandbox and secrets when
  stacks combine stays. This proposal answers it for launch defaults
  only.

### 5. Errors

1. Layer files on different major versions stop the launch. The
   message names the files and their versions.
2. Every rule of 0007 section 6 applies to each layer file. A message
   about a file names it.

### 6. Bindings

This section is non-normative. It describes the reference
implementation.

- In Flox, the reference implementation finds the active environments
  from `FLOX_ENV_DIRS`. It lists the environment activated last first,
  unless the list already held that environment. Rule 1.1 puts the
  outer layer first, so a launcher reads the list in reverse, last
  entry first. The default environment then comes before the project.
  An open pull request, agent-stacks-cli#397, reads the list in its own
  order and lets the first copy of a plugin win. That gives the winner
  that Proposal 0006 gives. It does not place `dir` entries yet
  (Rollout 3).
- `_FLOX_ACTIVE_ENVIRONMENTS` holds a JSON array with one object for
  each active environment, innermost first. Each object holds an
  `environment` object, which gives a type and a path. A `dot-flox`
  environment gives its `.flox` folder, and
  its project folder is the parent of that folder. Flox calls the
  contents of this variable an implementation detail that may change.
  So there is no stable variable for the project folder of an outer
  environment.
- The path of an environment from `-r` is a cache folder. It does not
  say which folder the consumer activated from. So a reader cannot
  give the note of 0007 rule 2.7 for an outer `-r` environment.

## Rationale

- Files fold from outer to inner so that the project's choice beats the
  home environment's, as the consumer expects, and the invocation beats both.
- `dir` entries stay with their file because each file names folders it
  needs. A later file adds its own, and does not hide the earlier file's.
- `dir` entries sit with their layer, after that environment's share
  folder, because Proposal 0006 lets the more specific source win. So
  the project's copy of a plugin beats the home environment's, whether
  the home copy came from its share folder or from its `dir` entry. A
  home file's `dir` entry does not beat the project's own stack.
- A file's values that belong together stay with that file because a
  model id names a model at one URL, for one agent client. Taking a
  later file's `agent` with an earlier file's `default-model` made
  for another agent client starts an agent client with a model it
  cannot run. Rule 2.8 gives the
  earlier model back when the later file's does not apply, so a
  `launch claude` under a project that names codex keeps the home environment's
  model.
- `model-url` and `model-api` fold as a pair because a protocol names
  how to talk to one endpoint. ADR 0075 keeps this pair together
  between a flag and a file, and asks that its rules hold between
  files too. A file that sets only a
  protocol replaces the URL too. The reader then finds the URL as 0007
  rule 4.6 says. Otherwise an earlier file's URL would be spoken to in
  a protocol its author never chose.
- A layer file that cannot be read stops the launch, as a broken file
  does in 0007, because skipping it could pick the wrong sandbox.
- Rule 1.6 stays narrow. This proposal keeps the note for the innermost
  environment only, and the path of an outer `-r` environment does not
  say which folder started it (section 6).
- Each layer file has the trust of its environment's manifest (rule
  1.4). One result is that a `stack.json` in a home environment's
  project folder applies under every project. ADR 0075 accepts a
  home file only outside a nested activation, so this widens it.
- Different major versions stop the launch because there is no rule to
  fold across majors. A file with a major that a reader cannot read is
  already broken under 0007 rule 6.1. This rule matters for a reader
  that reads both. It names the files so the consumer can see which
  to change.
- An environment with no project folder gives no file because there is
  nowhere to read one from. A consumer who wants its plugins gets
  them, as 0006 gives.

## Rollout

1. The reference implementation folds several files. Launch hands it
   a list of one file until step 2.
2. The reference implementation finds each active environment's file.
   Section 6 says what is known of finding an outer project folder.
3. Its `doctor` names the file each value came from. The plugin order
   of rule 3.1 and the model rule of 3.2 follow the layering work in
   agent-stacks-cli#397, an open pull request. It reads every active
   environment, and the most recently activated copy of a plugin wins,
   as in 0006. It needs to place each environment's `dir` entries
   after its share folder, and the local sources after all layers, as
   rule 3.1 says. It also needs to take
   models from the last folder that holds `agent-models/`, as rule 3.2
   says.
4. The proposal goes into the specification.

## Open questions

The recommendations are the author's, from discussion with the
maintainers. The maintainers have not settled them in the
specification.

1. **Built launchers (0007 open question 6).** The maintainers
   expected a built stack's launcher, which calls the CLI, to find and
   apply a `stack.json`. 0007 rule 2.3 lets the launcher read none
   unless the caller names one. Recommendation: keep 0007's choice. A
   built stack already says what it runs, and the project's file would
   change its sandbox and model.
2. **`--dir` and the files' `dir` entries (0007 open question 5).** The
   maintainers agreed that the invocation is one more layer with the
   same rules. So `--dir` adds its folders after the files' `dir`
   entries. This differs from 0007 rule 5.5 as merged, which has
   `--dir` and its variable replace them. Rule 3.3 keeps 0007's rule.
   Recommendation: follow the maintainers, and change rule 5.5 and
   the `--dir` exception in 0007 rule 4.10. Change with them the
   `--dir` sentence that 0007 section 7 adds to Proposal 0006's rule 1,
   and the 0007 Rationale that says the same. `--dir` would still
   replace the environment share folders. A consumer who wants to
   read exactly some folders sets `AGENT_STACKS_STACK_FILE=none` and
   passes `--dir`.
3. **Variables against files (0007 open question 2).** Today
   `AGENT_STACKS_MODEL_URL`, `AGENT_STACKS_MODEL_PROTOCOLS` and
   `AGENT_STACKS_DEFAULT_MODEL` beat the file's values.
   `AGENT_STACKS_SANDBOX_OPTIONS` is laid over the file's options.
   `agent` and `sandbox` have no variable. Flox merges the variables of
   every active environment, so a reader cannot tell which environment
   set one. With layered files, three things follow:

   - A model URL set in a home environment's manifest beats a
     project's file and drops its `default-model`.
   - A home environment's options for `nono` land on the project's
     `srt`.
   - An outer `AGENT_STACKS_STACK_FILE` replaces every layer file.

   Recommendation: keep variables as the consumer's own choice for a
   shell, above every file. A stack carries its launch defaults in
   `stack.json`, not in manifest `[vars]`. So a stack's sandbox options
   move from `[vars]` (ADR 0036) to its `stack.json`. A reader already
   notes a file value that a variable set aside (0007 rule 2.5), but
   not which environment set the variable.
