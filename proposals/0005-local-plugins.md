# Proposal 0005: Local plugins

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §7, with a note in §5.3.
- Scope: A launcher may add plugins from outside the stack, for one
  launch, so someone can write and try a plugin without building and
  installing it first.

## Summary

Today a plugin reaches an agent only through the stack: it is built,
installed under `share/agent-plugins/`, and read by the launcher
(§7). That is right for what a stack ships, and slow for what someone
is still writing.

This proposal lets the consumer name **local sources** at launch. The
launcher reads them after the stack's own layout and stages them the
same way. It never writes to them, and they never become part of the
stack.

## Motivation

### Use cases

**Writing a skill.** Someone edits a `SKILL.md` and wants to see what
the agent does with it. Today each edit means a build and an install.
With a local source, they edit and relaunch.

**A skill kept beside its code.** A team keeps a skill in the
repository it describes, such as a guide to a service's secrets in
that service's repository. It should work from a checkout, before or
without a published package.

**Trying an upstream plugin.** Someone wants to see what an upstream
repository's plugin does in their agent before importing it. Today
that takes an import and a build first.

### Why §7 already allows it

§7 makes the layout an interchange form, never what an agent reads,
and has the launcher stage a fresh tree outside the stack on every
launch. A source outside the stack can be staged the same way, and an
edit to it reaches the agent on the next launch with nothing else
changing.

## Out of scope

- Publishing a local plugin, or turning one into a package.
- A stack declaring a local source. §6.3's plugin fields stay as they
  are.
- Whether a launcher audits a local plugin. That is a launcher's
  policy, not part of the layout.

## Terms

- **Local source**: a path the consumer names when launching, outside
  the stack's `share/agent-plugins/`.

## Proposal

### 1. The launcher reads local sources after the layout

§7 step 1, "Read the layout", gains a second sentence:

> Then read each local source the consumer names, in order. A local
> source is never written to and never becomes part of the stack.

How a consumer names a local source is up to the launcher. A launcher
SHOULD take more than one, and SHOULD NOT replace the stack's own
layout when one is named.

### 2. What a local source may hold

A launcher recognises a local source by what it holds:

| The path holds | It is read as |
| ---------------------------------------------- | ------------------------------------------------------ |
| `plugin.json` | one plugin, as Agent Plugins defines it |
| `SKILL.md` | one plugin with one skill, both named after the folder |
| `skills/<skill>/SKILL.md` and no `plugin.json` | one plugin with those skills, named after the folder |

A path that holds none of these is reported and skipped, the way §7
treats an invalid component: it disables that source, not the launch.

### 3. A name shared with a stack plugin

When a local plugin has the same name as a plugin in the stack, the
local plugin replaces it for that launch, and the launcher SHOULD say
so, naming both. Overriding an installed plugin is the main reason to
name a local source.

### 4. Reporting

A launcher SHOULD show local sources wherever it reports what a launch
would do, marked as local, so a local override is never mistaken for
the plugin the stack ships.

### 5. §5.3, what a stack is not

§5.3 gains one line: a local source named at launch is not part of the
stack, and nothing about the stack records it.

## Open questions

- Should a stack be able to declare a local source, for the skill kept
  beside its code? That would touch §6.3, and is left for a later
  proposal.
- How does a local plugin become a published package?
