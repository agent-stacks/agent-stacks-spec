# Proposal 0010: Layered stack.json

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §7, with changes to
  [Proposal 0007](0007-stack-json-launch-defaults.md) rules 2.1, 2.4,
  2.5, 2.7, 4.7 and 5.1 to 5.4. See
  [Changes to the spec and other proposals](#4-changes-to-the-spec-and-other-proposals).
- Amends: [Proposal 0006](0006-plugin-sources-join-by-name.md), as the
  same section says.
- Scope: How a launch reads the `stack.json` of every active
  environment, not only the innermost. Launch defaults only.

## Summary

Proposal 0007 reads one `stack.json`, from the innermost active
environment. This proposal reads one from each active environment, from
the most general to the most specific, and folds them into one set of
launch defaults. The invocation still layers last.

It extends 0007. It does not restate it. A rule of 0007 that this
proposal does not name stays as written.

## Motivation

A consumer's default environment sets `agent: claude` and
`sandbox: nono`. A project environment, activated on top, sets
`sandbox: srt`. The consumer expects claude in `srt`. Under 0007, the
launch reads only the project's file, so it starts no agent client by
default and loses the default's choices.

[Proposal 0006](0006-plugin-sources-join-by-name.md) already joins the
plugins of every active environment. The launch defaults need the same
treatment.

## Out of scope

- Locked values and organization policy, where a layer sets a value
  that a later layer cannot replace.
- Naming a parent stack in the file.
- Migrating a file across major versions.
- Carrying `stack.json` with `flox push`.

## Terms

This proposal uses the terms of 0007.

- **Layer**: an active environment, or the invocation. Layers run from
  the most general to the most specific. The invocation is last.
- **Layer file**: the `stack.json` that a layer's environment gives
  (rule 1.2).

## Proposal

Every rule in sections 1 to 3 is a recommendation in §2's sense. A
reader SHOULD follow all of them.

### 1. One file for each layer

1. The layers are the active environments, general first, then the
   invocation.
2. An environment inside a project's `.flox` folder gives the layer
   file `<project>/stack.json`, as 0007 rule 2.1 finds it for one
   environment.
3. Any other environment, such as one a consumer activates from
   FloxHub with `flox activate -r`, gives no layer file. Its plugins
   still load (rule 3.1).
4. A reader trusts each layer file as it trusts its own environment's
   manifest. This extends 0007 rule 2.4 from the innermost environment
   to every layer.
5. `AGENT_STACKS_STACK_FILE` names one file in place of all layer
   files. `none` reads no file. Both work as 0007 rule 2.2 says.
6. Rule 2.7 of 0007 stays for the innermost environment. A reader also
   SHOULD note each active environment that was activated from a
   project folder that is not its own, when that folder has a
   `stack.json` the reader does not read.

### 2. Folding the files

A reader folds the layer files from the most general to the most
specific. The result is one set of values, which meets the invocation
under 0007 section 4.

1. A single value comes from the last file that sets it. Rule 2.6 is the
   exception.
2. `dir` entries from all files form one list, in file order. A reader
   resolves each entry against the folder of its own file (0007
   rule 5.6).
3. `sandbox-options` are laid over each other, file by file, key by
   key. Lists inside them join as 0007 rule 4.5 says.
4. A value stays with its own file when the values belong together
   (ADR 0075). Rules 2.5 to 2.8 say which.
5. A file's `sandbox-options` join the others only when the sandbox in
   use is that file's own sandbox. This applies 0007 rule 4.8 to each
   file in turn.
6. `model-url` and `model-api` fold as a pair. A later file that sets
   either one replaces both. So a URL never pairs with the protocol of
   another file.
7. A file's `default-model` applies only when two things hold. The
   agent client that launches is that file's agent client, or the file
   names none. The `model-url` in use is that file's, or the file names
   none. Otherwise a reader sets it aside (0007 rule 4.7).
8. When more than one file's `default-model` applies, the last one
   wins. When the last file's `default-model` is set aside, an earlier
   file's `default-model` that applies comes back.
9. A reader SHOULD let the consumer see, for each value, the file it
   came from (0007 rule 2.5). It SHOULD name each value of a file that
   a later file or rule 2.7 set aside.

| Default file | Project file | Launch | Model |
| --- | --- | --- | --- |
| `default-model: my-fav` | `agent: codex`, `default-model: gpt-x` | `launch claude` | `my-fav` |
| `default-model: my-fav` | `agent: codex`, `default-model: gpt-x` | `launch codex` | `gpt-x` |
| `agent: claude`, `default-model: my-fav` | `default-model: other` | `launch` | `other` |

### 3. Plugins and models

1. A reader reads plugins in this order. First the environments'
   share folders, general first. Then the `dir` entries of all layer
   files (rule 2.2). Then the local sources the consumer names, such
   as `--plugin` folders. All sources join by name under
   [Proposal 0006](0006-plugin-sources-join-by-name.md).
2. Models come from the last environment share folder that holds an
   `agent-models/` folder. A `dir` entry never supplies models (0007
   rule 5.4).
3. `--dir` and `AGENT_STACKS_PLUGIN_DIR` keep the meaning that 0007
   rule 5.5 gives. They replace the environment share folders and
   every file's `dir` entries. Open question 2 asks whether they
   should.

### 4. Changes to the spec and other proposals

- 0007 rule 2.1 reads "from the project folder of the innermost active
  environment". It becomes "from the project folder of each active
  environment".
- 0007 rule 2.4 reads "the innermost active environment's own
  manifest". It becomes "its own environment's manifest".
- 0007 rule 2.5 gains: "and, for each value, the file it came from".
- 0007 rule 2.7, and its Rollout step 3, now cover an outer
  environment's file, as rule 1.6 here says.
- 0007 rule 4.7 gains: "When several files set `default-model`, rule
  2.7 of Proposal 0010 says which one applies."
- 0007 rules 5.1 and 5.4 read "the `stack.json` the launch reads". They
  become "each `stack.json` the launch reads".
- 0007's "Out of scope" item on layering several stacks points here.
- The text 0007 adds to §7 step 1 reads "the file of the consumer's
  innermost active environment". It becomes "the file of each of the
  consumer's active environments, general first". It gains: "A
  `stack.json` on a different major version from another stops the
  launch."
- Proposal 0006's rule 1 gains, from 0007, "Then each `dir` entry in
  the `stack.json` the launch reads". It becomes "Then each `dir`
  entry in each `stack.json` the launch reads, general file first".
- Proposal 0006's Out of scope item on the sandbox and secrets when
  stacks combine stays. This proposal answers it for launch defaults
  only.

### 5. Errors

1. Layer files on different major versions stop the launch. The
   message names both files and both versions.
2. Every error in 0007 section 6 applies to each layer file. The
   message names the file.
3. A layer file in a reader's supported major version can differ in
   minor version from another. A reader reads each with the newest
   schema it knows of that major version (0007 rule 1.3).

## Rationale

- Files fold left to right so that the project's choice beats the
  default's, as the consumer expects, and the invocation beats both.
- `dir` entries append because each file names folders it needs. A
  later file adds to them, and does not hide the earlier file's.
- A file's values that belong together stay with that file because a
  model id names a model at one URL, for one agent client. Taking a
  later file's `agent` with an earlier file's `default-model` starts
  an agent client with a model it cannot run. Rule 2.8 gives the
  earlier model back when the later file's does not apply, so a
  `launch claude` under a project that names codex keeps the default's
  model.
- `model-url` and `model-api` fold as a pair because a protocol names how
  to talk to one endpoint (ADR 0075). A file that sets only a protocol
  replaces the URL too. The reader then finds the URL as 0007 rule 4.6
  says. Otherwise an earlier file's URL would be spoken to in a
  protocol its author never chose.
- Different major versions stop the launch because the reader has no
  rule to fold a file it cannot read. It names both files so the
  consumer can see which to change.
- An environment with no project folder gives no file because there is
  nowhere to read one from. A consumer who wants its plugins gets
  them, as 0006 gives.

## Rollout

1. The reference implementation combines several files. Launch hands
   it a list of one file until step 2.
2. The reference implementation finds each active environment's file,
   and notes an unread file under rule 1.6.
3. Its `doctor` names the file each value came from. The plugin order
   of rule 3.1 and the model rule of 3.2 follow Alan's layering work
   (agent-stacks-cli#397), which reads every active environment today
   with the first copy of a plugin winning. That work needs to change
   to 0006's order, and to take models from one folder.
4. The proposal goes into the specification.

## Open questions

The recommendations are the design's (AI-1463). The maintainers have
not decided them.

1. **Built launchers (0007 open question 6).** The meeting expected a
   built stack's launcher, which calls the CLI, to find and apply a
   `stack.json`. 0007 rule 2.3 has the launcher read none unless the
   caller names one. Recommendation: keep 0007's choice. A built stack
   already says what it runs, and the project's file would change its
   sandbox and model.
2. **`--dir` and the files' `dir` entries (0007 open question 5).** The
   meeting decided the invocation is one more layer with the same
   rules. So `--dir` adds its folders after the files' `dir` entries.
   This differs from 0007 rule 5.5 as merged, which has `--dir` and its
   variable replace them. Rule 3.3 keeps 0007's rule. Recommendation:
   follow the meeting, and change rule 5.5. A consumer who wants to
   read exactly some folders sets `AGENT_STACKS_STACK_FILE=none` and
   passes `--dir`.
3. **Variables against files (0007 open question 2).** Today
   `AGENT_STACKS_MODEL_URL`, `AGENT_STACKS_MODEL_API` and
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
   says when a variable set a file's value aside, but not which
   environment set the variable.
