# Proposal 0010: Layered stack.json

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §7, with changes to
  [Proposal 0007](0007-stack-json-launch-defaults.md) rules 2.1, 2.4,
  2.5, 2.7, 4.7, 5.1 and 5.2, to every rule of its section 4 that
  says "the file", and to the text of its section 7 on §5.4 and §6.5.
  See
  [Changes to the spec and other proposals](#4-changes-to-the-spec-and-other-proposals).
- Amends: [Proposal 0006](0006-plugin-sources-join-by-name.md) and
  [Proposal 0002](0002-local-models.md), as the same section says.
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
folder, sets `agent: claude` and `sandbox: nono`. A project environment, activated on top, sets
`sandbox: srt`. The consumer expects claude in `srt`. Under 0007, the
launch reads only the project's file, so it starts no agent client by
default and loses the default environment's choices.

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
2. A project environment, one whose `.flox` folder sits in its
   project folder, gives the layer file `<project>/stack.json`. This
   is the file 0007 rule 2.1 finds.
3. Any other environment, such as one a consumer activates from
   FloxHub with `flox activate -r` or `flox activate -D`, gives no
   layer file. Its plugins still load (rule 3.1).
4. A reader trusts each layer file as it trusts its own environment's
   manifest. This extends 0007 rule 2.4 from the innermost environment
   to every layer.
5. `AGENT_STACKS_STACK_FILE` names one file in place of all layer
   files. `none` reads no file. Both work as 0007 rule 2.2 says.
6. 0007 rule 2.7 stays for the innermost environment only. A reader
   SHOULD give its note only when that folder's file is not a layer
   file it reads. With `none`, the note names the innermost
   environment's file. A reader cannot tell which project folder
   started an outer environment, so it gives no note for one. With
   `none`, a reader skips the files of outer environments with no
   note.
7. A project folder that has no `stack.json` gives no layer file and
   no message. A project folder that does not exist gives no layer
   file. A reader SHOULD note it. Any other failure to look at a
   layer file stops the launch. The message names the file, or the
   folder when the folder cannot be looked at.
   `AGENT_STACKS_STACK_FILE` bypasses this, and the note too.
8. A reader reads a layer file named more than once only at its first
   place. Two paths name one file when they match once cleaned as
   text (0007 rule 5.6). A link makes a second name for a file, so the
   reader reads both.

### 2. Folding the files

A reader folds the layer files from the outermost to the innermost.
The result is one set of values, which meets the invocation under 0007
section 4.

1. A single value comes from the last file that sets it. Rules 2.2, 2.3 and
   2.5 to 2.8 give the exceptions.
2. `dir` entries from all files form one list, in file order. A reader
   resolves each entry against the folder of its own file (0007
   rule 5.6).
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
   names none. The `model-url` in use came from that file, or the file
   names none. Otherwise a reader sets it aside (0007 rule 4.7).
8. When more than one file's `default-model` applies, the last one
   wins. When the last file's `default-model` is set aside, an earlier
   file's `default-model` that applies comes back.
9. A reader SHOULD let the consumer see, for each value, the file it
   came from (0007 rule 2.5). For a value that rules 2.2 and 2.3 lay
   together, it SHOULD name each file that gave a key or an item. It
   SHOULD name each value that a later file replaced, and each value
   that rules 2.5 to 2.8 set aside.

| Outer file | Inner file | Launch | Result |
| --- | --- | --- | --- |
| `default-model: my-fav` | `agent: codex`, `default-model: gpt-x` | `launch claude` | claude with `my-fav` |
| `default-model: my-fav` | `agent: codex`, `default-model: gpt-x` | `launch codex` | codex with `gpt-x` |
| `agent: claude`, `default-model: my-fav` | `default-model: other` | `launch` | claude with `other` |
| `agent: claude`, `default-model: m` | `agent: codex` | `launch` | codex with no model; `m` is claude's |
| `default-model: m` | `agent: codex` | `launch` | codex with `m`; the file names no agent |
| `model-url: U1`, `default-model: m1` | `agent: codex`, `model-url: U2`, `default-model: m2` | `launch claude` | claude with `U2` and no model; `m1` stays with `U1`, and `m2` with codex |
| `sandbox: nono` | `sandbox-options: {…}` | `launch` | `nono` without the project's options |

### 3. Plugins and models

1. A reader reads plugins in this order. First the environments'
   share folders, outer first. Then the `dir` entries of all layer
   files (rule 2.2). Then the local sources the consumer names, such
   as `--plugin` folders. All sources join by name under
   [Proposal 0006](0006-plugin-sources-join-by-name.md).
2. Models come from the last share folder that holds an
   `agent-models/` folder, as 0007 rule 5.4 says. Without `--dir` and
   its variable, that is the last environment share folder that holds
   one, counting outer first. A `dir` entry never supplies models.
3. `--dir` and `AGENT_STACKS_PLUGIN_DIR` keep the meaning that 0007
   rule 5.5 gives. They replace the environment share folders and
   every file's `dir` entries. Open question 2 asks to change this.

### 4. Changes to the spec and other proposals

- Where 0007 section 4 says "the file", it means the folded values of
  section 2 here. Rules 2.5 to 2.8 here say where a rule holds for
  each file. 0007 rules 4.1 and 4.10 count the folded files as the
  one file layer.
- Where 0007 section 7 names "the `stack.json` the launch reads" or
  "its `stack.json`" (§5.4, §6.5 and the item in Proposal 0006's Out
  of scope), it means the folded values of section 2.
- Where 0007 section 7 changes Proposal 0002's "Finding the
  endpoint", "the `stack.json` a launch reads" means the folded values.
  Its "rules 4.6 and 4.7 of Proposal 0007" also means rules 2.6 to 2.8
  here.
- 0007 rule 2.1 reads "from the project folder of the innermost active
  environment". It becomes "from the project folder of each active
  environment".
- 0007 rule 2.4 reads "the innermost active environment's own
  manifest". It becomes "its own environment's manifest".
- 0007 rule 2.5 gains: "and, for each value, the file it came from".
- 0007 rule 2.7 gains the limit of rule 1.6 here. Its Rollout step 3
  stays open for an outer environment started from another folder.
- 0007 rule 4.7 gains: "When several files set `default-model`, rules
  2.7 and 2.8 of Proposal 0010 say which one applies."
- 0007 rule 5.1 reads "it reads the `dir` entries in a set order". It
  becomes "it reads the `dir` entries of each file in a set order".
- 0007 rule 5.2 reads "When the file sets a non-empty `dir`". It
  becomes "When a file it reads sets a non-empty `dir`".
- 0007's "Out of scope" item on layering several stacks points here.
- The text 0007 adds to §7 step 1 names the consumer's innermost
  active environment. It now names each active environment, outer
  first. It gains: "A `stack.json` on a different major version from
  another stops the launch."
- Proposal 0006's rule 1, as 0007 changes it, reads "Then each `dir`
  entry in the `stack.json` the launch reads, in the file's order."
  It becomes "Then each `dir` entry in each `stack.json` the launch
  reads, outer file first, in each file's order."
- Proposal 0006's Out of scope item on the sandbox and secrets when
  stacks combine stays. This proposal answers it for launch defaults
  only.

### 5. Errors

1. Layer files on different major versions stop the launch. The
   message names the files and their versions.
2. Every error in 0007 rule 6.1 about a file applies to each layer file,
   and stops the launch. The message names the file.
   A reader judges a value under 0007 rule 6.2 only when it is the
   value in use after folding. A warning under 0007 rule 5.3 or 6.3
   names its file. "Once per launch" there means once for each file
   and each name.
3. A layer file in a reader's supported major version can differ in
   minor version from another. A reader reads each with the newest
   schema it knows of that major version (0007 rule 1.3).

### 6. Bindings

This section is non-normative. It describes the reference
implementation.

- In Flox, the reference implementation finds the active environments
  from `FLOX_ENV_DIRS`. An open pull request, agent-stacks-cli#397,
  does this. That list starts with the most recently activated
  environment. That work needs to move to the order of Proposal 0006.
- `FLOX_ENV_PROJECT` names the project folder of one environment. The
  reference implementation reads `$FLOX_ENV_PROJECT/stack.json` for
  that one, when `.flox` is a folder and `$FLOX_ENV` is inside it.
  It knows of no variable that names an outer environment's project
  folder, and it reads none today. `FLOX_ENV_PROJECT` belongs to the
  `FLOX_ENV` environment. That need not be the first entry of the
  lists below: Flox does not add an environment that is already
  active when a command activates it again without a shell.
- The path of an environment does not say whether it is a project's.
  Flox checks out an environment from `flox activate -r` under its
  cache, in `<cache>/remote/<owner>/<name>/.flox`. A path inside a
  `.flox` folder does not make a project.
- Flox also sets `_FLOX_ACTIVE_ENVIRONMENTS`, a JSON array with one
  object for each active environment. Like `FLOX_ENV_DIRS`, it lists
  the most recently activated environment first. So a reader reverses
  it to get the order of rule 1.1.
- Each object holds an `environment` object. Older Flox wrote that
  object as the environment itself, without the object around it.
  When its `type` is `dot-flox`, its
  `path` is the `.flox` folder, and the parent of that folder is the
  project folder. When its `type` is `remote`, the environment gives
  no layer file (rule 1.3). Any other `type` gives none too.
- Flox calls the variable an implementation detail that can change.
  The reference implementation does not use it yet.
- Neither source says which folder started an outer environment. So a
  reader cannot give the note of 0007 rule 2.7 for one.

## Rationale

- Files fold from outer to inner so that the project's choice beats the
  default's, as the consumer expects, and the invocation beats both.
- `dir` entries append because each file names folders it needs. A
  later file adds to them, and does not hide the earlier file's.
- `dir` entries come after every environment's share folder because
  they are the author's explicit additions. So a `dir` entry of an
  outer file replaces a plugin of the same name from an inner
  environment. This is the order of 0007.
- A file's values that belong together stay with that file because a
  model id names a model at one URL, for one agent client. Taking a
  later file's `agent` with an earlier file's `default-model` made
  for another agent client starts an agent client with a model it
  cannot run. Rule 2.8 gives the
  earlier model back when the later file's does not apply, so a
  `launch claude` under a project that names codex keeps the default's
  model.
- `model-url` and `model-api` fold as a pair because a protocol names
  how to talk to one endpoint. ADR 0075 keeps this pair together
  between a flag and a file, and asks that its rules hold between
  files too. A file that sets only a
  protocol replaces the URL too. The reader then finds the URL as 0007
  rule 4.6 says. Otherwise an earlier file's URL would be spoken to in
  a protocol its author never chose.
- A layer file that cannot be read stops the launch, as a broken file
  does in 0007, because skipping it could pick the wrong sandbox. A
  project folder with no `stack.json`, or that does not exist, is not a
  failure. Open question 4 asks about outer files.
- Rule 1.6 stays narrow. This proposal keeps the note for the innermost
  environment only, and an outer environment's path does not say which
  folder started it (section 6).
- Each layer file has the trust of its environment's manifest (rule
  1.4). One result is that a `stack.json` in a home environment's
  project folder applies under every project. ADR 0075 accepts a
  home file only outside a nested activation, so this widens it.
- Different major versions stop the launch because the reader has no
  rule to fold a file it cannot read. It names both files so the
  consumer can see which to change. Today a reader reads only major
  version 1, and 0007 rule 6.1 already stops on an unsupported
  version, so no test can reach this stop yet.
- An environment with no project folder gives no file because there is
  nowhere to read one from. A consumer who wants its plugins gets
  them, as 0006 gives.

## Rollout

1. The reference implementation folds several files. Launch hands it
   a list of one file until step 2.
2. The reference implementation finds each active environment's file.
   Section 6 says how it can find an outer project folder.
3. Its `doctor` names the file each value came from. The plugin order
   of rule 3.1 and the model rule of 3.2 follow the layering work in
   agent-stacks-cli#397, an open pull request. It reads every active
   environment, and the most recently activated copy of a plugin wins,
   as in 0006. It needs to place `dir` entries and local sources after
   all the share folders, as rule 3.1 says. It also needs to take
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

   - A home manifest's model URL beats a project's file and drops its
     `default-model`.
   - A home environment's options for `nono` land on the project's
     `srt`.
   - An outer `AGENT_STACKS_STACK_FILE` replaces every layer file.

   Recommendation: keep variables as the consumer's own choice for a
   shell, above every file. A stack carries its launch defaults in
   `stack.json`, not in manifest `[vars]`. So a stack's sandbox options
   move from `[vars]` (ADR 0036) to its `stack.json`. A reader already
   notes a file value that a variable set aside (0007 rule 2.5), but
   not which environment set the variable.
4. **Unreadable outer files.** Rule 1.7 stops the launch when any layer
   file cannot be read, and the consumer can only bypass that with
   `AGENT_STACKS_STACK_FILE`. Should a reader instead warn and skip an
   outer layer file it cannot read? This proposal
   gives no recommendation.
