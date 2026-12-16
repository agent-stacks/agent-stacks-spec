# Proposal 0006: Plugin sources join by name

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §7, with changes to §3,
  §5.1(4), §6.1, §6.5, §9(2), a new §9(5) and Appendix A. Also amends
  Proposal 0004's launch differences. Defers two questions to §11.2,
  with §5.4 unchanged (see Out of scope).
- Amends: [Proposal 0005](0005-local-plugins.md), taking over its rules for
  more than one source. See "Relation to Proposal 0005".
- Scope: How a launcher joins plugins when they come from more than
  one source. Plugins only.

## Summary

Today a launch reads one source of plugins, the stack's
`share/agent-plugins/` (§7). Two cases need more than one. A consumer
activates a project environment over their default one and expects the
default's plugins to stay. And a consumer names a local folder to try a
plugin they are writing (Proposal 0005).

This proposal gives a launcher one rule for both. It reads the sources
in order, from the most general to the most specific, and joins their
plugins by name. When two share a name, the later source's plugin is
used, whole, and the launcher says so.

## Motivation

### Use cases

**Layered environments.** A consumer has a stack in their default
environment and activates a project environment with its own stack on
top. Today the project's stack replaces the default's, so its plugins
disappear. With this proposal, both load.

**The same plugin in two environments.** The default environment and
the project environment both carry a `secrets` plugin. The project's
copy wins, because the project environment is the more specific
one.

**A local folder.** A consumer passes a folder holding their own copy of
`secrets`. Their copy wins over both stacks, for that launch.

### Why one rule

Each case is the same question. Two sources hold one name. Answering it
once keeps layered environments and local plugins from growing two
rules that disagree.

## Out of scope

- Locks, where a source stops a later one from replacing a plugin. That
  belongs with the rules for combining stacks (§11.2).
- Which agent client runs when the sources are two stacks, for example a
  default environment's stack with Claude Code under a project's with
  Codex. §7 step 3 still needs one answer, and §5.4 still holds. This
  proposal leaves that answer to §11.2.
- The sandbox and secrets when stacks combine.
- Which record a launch from several sources reports. Proposal 0004
  answers it: the last source that holds one (ADR 0073).
- How a consumer names a source. That is up to the launcher.

## Terms

- **Plugin source**: one place a launcher reads plugins from, such as a
  stack's `share/agent-plugins/` or a local source.
- **Local source**: a plugin directory the consumer names when launching,
  outside any stack.
- **Plugin name**: for a stack plugin, its directory name (§6.1). For a
  local source, the directory's name.

## Proposal

### 1. Sources are read in order

§7 step 1, "Read the layout", gains:

> When a launch has more than one plugin source, read them from the
> most general to the most specific. A launcher's own stack, if it
> has one, comes first.
> Then come any other stacks the launcher reads, general before
> specific (for example a default environment's stack before a
> project's). Then each local source, in the order the consumer names
> them.
>
> A launcher reads a source named more than once only at its first
> place.
> Two paths name one source when they match once made absolute and
> clean. A launcher MAY also resolve links when it compares them.
>
> Several stacks merged into one environment share one
> `share/agent-plugins/` and count as one source. That environment's
> builder decides their collisions, under §6.1, not this rule.
>
> Whether a launcher reads stacks other than its own is up to the
> launcher. A built stack's launcher (`bin/<stack-name>`) SHOULD read
> only its own stack and the local sources the consumer names. That way,
> running it inside an environment does not quietly pick up that
> environment's plugins. An agent stack client that assembles a stack
> at launch (§6.5) MAY read the stacks it finds.

The path comparison follows agent-stacks-cli ADR 0073 and ADR 0074.

### 2. Plugins are joined by name

§7 step 1 gains:

> Plugins with different names all load. When two sources hold a plugin
> with the same name, a launcher SHOULD use the later source's plugin.
> It SHOULD say so, naming both directories.
>
> Except when both are local sources: then a launcher SHOULD refuse the
> launch, naming both directories. This is the one case that stops a
> launch.
>
> A launcher SHOULD hand the joined plugins to the agent client in name
> order, as it hands one source's.
>
> When a launch has several sources and one is missing, a launcher
> SHOULD name it and load the others.
>
> A plugin that does not load replaces nothing. It does not count
> toward the refusal above.
>
> A launcher MAY leave out the problems of a plugin that a later
> source replaces.
>
> A launcher MAY warn when a local source's directory name differs from
> the `name` in its `plugin.json`.

The name order follows agent-stacks-cli ADR 0073: what the agent
client gets does not depend on which source replaced which. ADR 0073
also names a missing source and loads the others.

### 3. Whole plugins, never parts

§7 step 1 gains:

> A launcher SHOULD use one whole plugin for each name. It SHOULD NOT
> combine the components of two plugins that share a name.

A plugin's skills, `mcp.json`, hooks, agents and commands refer to each
other. A plugin made from two plugins' components is one nobody wrote.

### 4. Sources are never written to

§7 step 1 gains:

> A launch writes to no plugin source. It copies no plugin into another
> source.

### 5. Replaced plugins are reported

§9 gains item 5:

> 5. An agent stack client SHOULD show each replaced plugin, and what
>    replaced it, wherever it reports what a launch would do.

Appendix A gains: "shows each plugin another source replaced, wherever
it reports a launch".

### 6. Sections that assume one source

- **§3** defines a launcher as starting its agent client "with the
  stack's plugins available". It gains: "and the plugins of any other
  sources §7 reads".
- **§5.1(4)** reads "with the stack's plugins available to it". It gains:
  "and the plugins of any other sources §7 reads".
- **§6.1** says two plugins in one stack SHOULD NOT share a name. That
  stays. It gains: "Two sources sharing a name is not a collision; §7
  says which one a launch uses."
- **§6.5** describes `agent-stacks launch` taking plugins from "the
  active environment's `share/agent-plugins/`". It gains: "It reads
  each `--dir`, or each entry of `AGENT_STACKS_PLUGIN_DIR`, as a
  source, in the order given (ADR 0073)." Reading the stack of each
  of several active environments waits until `flox agent` passes
  those stacks; the reference implementation reads one
  `$FLOX_ENV/share` today.
- **§7 step 1** reads "Scan `share/agent-plugins/` once". It becomes
  "Scan each plugin source once".
- **§9(2)** reads "scan a stack's plugins once per launch". It becomes
  "scan each plugin source once per launch".
- **§9(2)** also gains: "Two local sources of one name are the
  exception; §7 step 1 refuses that launch."
- **Proposal 0004**'s list of what can differ at launch gains a fourth
  item: "A plugin that another source adds or replaces." "Three things"
  becomes "Four things".

## Relation to Proposal 0005

Both proposals amend the same §7 step 1 sentence. This one covers what
0005 used to say about more than one source:

- **The order of local sources.** Rule 1 here gives the whole order.
- **A local plugin replacing a stack plugin of the same name.** Rule 2
  here covers it as one case of the general rule.
- **Reporting a local plugin that replaces another.** Rule 5 here
  covers it. 0005 marks the other local plugins.
- **The definition of a local source.** It is defined here.

0005 keeps what is only about local sources: how a local source is
laid out, and that its `plugin.json` is optional.

## Example

The consumer names both stacks, default first:

```sh
agent-stacks --dir <default>/share --dir <project>/share \
  launch --plugin ~/src/myproj/plugins/secrets claude
```

| Source, in order | Plugins |
| --- | --- |
| Default environment's stack, first `--dir` | `secrets`, `review` |
| Project environment's stack, second `--dir` | `secrets`, `deploy` |
| Local source `~/src/myproj/plugins/secrets` | `secrets` |

The agent client gets `review`, `deploy` and the local `secrets`. The launcher
says twice that a `secrets` was replaced, and its report shows both
replaced copies.

## Resolved questions

1. **Whole plugins.** Yes. Rule 3 uses one whole plugin for each name,
   as a SHOULD NOT, since §2 allows only SHOULD and MAY.
2. **More layers.** Later and narrower wins, which extends to global,
   org, user, environment, local. A layer that must not be overridden
   is the locks case, out of scope here.
3. **Showing replaced plugins.** Yes, as a SHOULD (rule 5).
