# Proposal 0005: Local plugins

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §7, with a note in §5.3,
  a line in §9 and two lines in Appendix A.
- Depends on: [Proposal 0006](0006-plugin-sources-join-by-name.md),
  which defines a local source, the order sources are read in, what
  happens when two share a name, and how a replaced plugin is reported.
- Scope: Lets a launcher add plugins from outside the stack, for one
  launch, so someone can write and try a plugin without building and
  installing it first.

## Summary

Today a plugin reaches an agent client only through the stack. It is
built, installed under `share/agent-plugins/`, and read by the
launcher (§7). That is right for what a stack ships, and slow for what
someone is still writing.

This proposal lets the consumer name a directory at launch, a
**local source** (Proposal 0006). The launcher reads it as one plugin
and stages it the same way as the stack's. Proposal 0006 decides where
it goes in the order and what it replaces.

## Motivation

### Use cases

**Writing a skill.** Someone edits a `SKILL.md` and wants to see what
the agent client does with it. Today each edit means a build and an
install. With a local source, they edit and relaunch.

**A skill kept beside its code.** A team keeps a skill in the
repository it describes, such as a guide to a service's secrets in
that service's repository. They want it to work from a checkout,
before or without a published package.

**Trying an upstream plugin.** Someone wants to see what an upstream
repository's plugin does in their agent client before importing it.
Today that takes an import and a build first. A local source can be a
checkout of it, when it is laid out as Agent Plugins defines.

### Why §7 already allows it

§7 makes the layout an interchange form, never what an agent client
reads, and has the launcher stage a fresh tree outside the stack on
every launch. A source outside the stack can be staged the same way,
and an edit to it reaches the agent client on the next launch with
nothing else changing.

## Out of scope

- Publishing a local plugin, or turning one into a package.
- A stack declaring a local source, for example in Proposal 0007's
  `stack.json`. §6.3's plugin fields stay as they are.
- Whether a launcher audits a local plugin. That is a launcher's
  policy, not part of the layout.
- The order of sources, a name shared between sources, and reporting
  replaced plugins. Proposal 0006 covers all three.

## Proposal

### 1. A local source is one directory

§7 step 1 gains:

> A local source is one directory, laid out as Agent Plugins
> defines. A local plugin is the plugin a launcher reads from it.
> When a local source has no `plugin.json`, a launcher generates one
> for it. That `plugin.json` holds only the `$schema` and the name that
> Agent Plugins requires. A local plugin's name is always the last
> part of the local source's path, made absolute and clean, without
> following links (ADR 0074). A launcher SHOULD stage a local plugin
> under that name, even when its `plugin.json` names it otherwise.
>
> How a consumer names a local source is up to the launcher. A launcher
> SHOULD take more than one, and SHOULD NOT replace the stack's own
> layout when one is named.

Appendix A gains: "stages each local plugin under its directory's
name".

The reference implementation stages a copy of the source's
`plugin.json` with the directory's name in `name`, and in the `name` of its
`com.openai` extension, which Codex reads first (ADR 0074).

### 2. A local source that does not load

§7 step 1 gains:

> A launcher SHOULD NOT load a local source whose path is not a
> directory. It SHOULD NOT load one whose `plugin.json` it cannot
> read. It SHOULD NOT load one whose name is not a plugin name as
> Agent Plugins §5.5 defines it. It SHOULD NOT load one that has no
> `plugin.json` and nothing the launcher stages. Such a source has
> nothing in `skills/`, `agents/`, `commands/` or `hooks/`, no MCP
> server, and nothing in `bin/` or an agent client's namespace. It
> SHOULD say why.
> A launcher does not read a `SKILL.md` at a local source's root as a
> skill. For a local source without a `plugin.json`, a launcher SHOULD
> say to move it to `skills/<skill>/SKILL.md`.

This keeps §7's boundary. A source this rule skips disables that
source, not the launch. Two local sources of one name are Proposal
0006's case.

### 3. §5.3, what a stack is not

§5.3 gains one line. A local source named at launch is not part of the
stack.

### 4. §9, local plugins are marked

§9 gains item 6, after Proposal 0006's item 5:

> 6. An agent stack client SHOULD mark each local plugin with its
>    source wherever it reports what a launch would do.

Appendix A gains: "marks each local plugin with its source, wherever
it reports a launch".

Proposal 0006 reports only a replaced plugin. A local plugin with a
new name needs the mark too, or it passes for a published one. The
reference implementation's `list` marks each one `local <path>` (ADR 0074).

## Open questions

- Should a stack be able to declare a local source, for the skill kept
  beside its code? That would be a key in Proposal 0007's
  `stack.json`, and is left for a later proposal. Its first schema has
  no such key (ADR 0075).
- How does a local plugin become a published package?
