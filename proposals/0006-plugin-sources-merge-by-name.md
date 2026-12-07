# Proposal 0006: Plugin sources merge by name

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §7, with a change to §6.1.
- Scope: How a launcher combines plugins when they come from more than
  one source. Plugins only.

## Summary

Today a launch reads one source of plugins, the stack's
`share/agent-plugins/` (§7). Two cases need more than one. A consumer
activates a project environment over their default one and expects the
default's plugins to stay. And a consumer names a local folder to try a
plugin they are writing (Proposal 0005).

This proposal gives a launcher one rule for both. It reads the sources
in order, joins their plugins by name, and when two share a name the
later source wins and the launcher says so.

## Motivation

### Use cases

**Layered environments.** A consumer has a stack in their default
environment and activates a project environment with its own stack on
top. Today the project's stack replaces the default's, so its plugins
disappear. They should both load.

**A newer copy of the same plugin.** The project's stack carries a newer
`secrets` plugin than the default's. The project's copy should win.

**A local folder.** A consumer passes a folder holding their own copy of
`secrets`. Their copy should win over both stacks, for that launch.

### Why one rule

Each case is the same question: two sources, one name. Answering it
once keeps layered environments and local plugins from growing two
rules that disagree.

## Out of scope

- Locks, where a source stops a later one from replacing a plugin. That
  belongs with the rules for combining stacks (§11.2).
- The agent client, sandbox and secrets when stacks combine. A stack
  still has one agent client (§5.4).
- How a consumer names a source. That is up to the launcher.

## Terms

- **Plugin source**: one place a launcher reads plugins from, such as a
  stack's `share/agent-plugins/` or a local folder.

## Proposal

### 1. Sources are read in order

§7 step 1, "Read the layout", gains:

> When a launch has more than one plugin source, read them in this
> order: the stack of each active environment, the one activated first
> first, then each local source in the order the consumer names them.

### 2. Plugins are joined by name

> Plugins with different names all load. When two sources hold a plugin
> with the same name, the plugin from the later source is used and the
> other is not. A launcher SHOULD say so, naming both sources.

### 3. Whole plugins, never parts

> A launcher picks one whole plugin for each name. It MUST NOT combine
> the skills, commands or servers of two plugins that share a name.

### 4. Sources are never written to

> No plugin source is written to by a launch, and none becomes part of
> another.

### 5. §6.1, a name shared within one stack

§6.1 says two plugins in one stack SHOULD NOT share a name. That stays.
It gains one sentence:

> Two sources sharing a name is not a collision. Proposal 0006 decides
> which one a launch uses.

## Example

| Source, in order | Plugins |
| --- | --- |
| Default environment's stack | `secrets`, `review` |
| Project environment's stack | `secrets` (newer), `deploy` |
| Local folder `~/src/deltaops/skills/secrets` | `secrets` |

The agent gets `review`, `deploy` and the local `secrets`. The launcher
says twice that a `secrets` was replaced.

## Open questions

1. Rule 3 reads "merged by name" as whole plugins. Is that the intent?
2. Rule 1 has the environment activated last win. Does that fit an
   order with more layers, such as global, org, user, environment?
3. Should a launcher's report show a plugin that was replaced, marked as
   replaced?
