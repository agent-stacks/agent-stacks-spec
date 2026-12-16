# Proposal 0003: Secrets

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §11.3, and the sections it
  would touch: §4, §5.1, §6.3, §6.4, §7, §9, §10, Appendix A and
  Appendix B
- Scope: the secrets a stack's plugins read, resolved when the stack
  launches.

## Summary

A stack names the secrets its plugins need and never holds their
values. This proposal composes [SecretSpec](https://secretspec.dev)
for both halves: a plugin declares its secrets in a
`secretspec.toml`, and the consumer keeps the values in whichever
SecretSpec provider they use.

1. **Layout.** A plugin MAY carry `org.agent-stacks/secretspec.toml`,
   naming the secrets it reads.
2. **Declaration.** §6.3 gains `secrets`, which the builder writes to
   that file.
3. **Launch.** Before it runs the agent client, the launcher resolves
   every declared secret from the consumer's provider, asks for any
   that are missing, and refuses to launch without a required one.
   Values reach the agent client's process tree through its
   environment. The launcher never puts one in the stack or on a
   command line.

## Motivation

A plugin's MCP server often needs a secret. The `firecrawl-skills`
plugin's server needs `FIRECRAWL_API_KEY`, and says so in Claude
Code's spelling:

```json
"env": { "FIRECRAWL_API_KEY": "${FIRECRAWL_API_KEY}" }
```

Claude Code fills that in from its own environment. Agent Plugins
does not allow it:

- An agent client expands only `${PLUGIN_ROOT}` and `${PLUGIN_DATA}`
  (Agent Plugins §9.2), so a conformant agent client hands the server
  the literal text.
- `env` and `headers` are package data. Agent Plugins §9.2 says:

  > Plugins MUST NOT embed credentials or other secrets in `env`.

  Agent Plugins §7.2.1 says the same of `headers`.
- There is no way for a plugin to declare a secret. Secret storage
  is left to the agent client (Agent Plugins §7.2.1).

A launcher prototype found a stack's secrets by scanning `mcp.json`
for `${NAME}`, asked for each one the first time the stack launched,
kept it in the macOS Keychain per stack, and exported it at launch.
This proposal keeps the asking: once, at launch, per stack. It
replaces the scan, which reads a form Agent Plugins forbids and
cannot see a variable a server reads without naming it, such as
`FIRECRAWL_API_URL`.

SecretSpec already keeps apart the two things a stack has to keep
apart. A `secretspec.toml` says what a project needs and is safe to
publish. A provider holds the values, and the person running the
project picks it: the system keyring, 1Password, Vault, OpenBao,
Infisical, a cloud secret manager, and others. A stack's author knows
the names. Only the consumer knows where the values are.

## Out of scope

- **Keeping secrets from the agent client.** The agent client, its
  MCP servers, and every command it runs can read every value. Keeping
  a value out of the agent client's reach needs something outside its
  process, such as a sandbox (Proposal 0001) with a proxy that puts
  the real value into outbound requests in place of a placeholder.
- **The agent client's own secrets.** Claude Code's login and
  `ANTHROPIC_API_KEY` are the agent client's to manage.
- **Authorization for remote MCP servers.** Agent Plugins leaves it
  to the agent client (§7.2.1). See open question 1.
- **Choosing a provider.** A stack does not say where values are kept.

## Proposal

### 1. Composed specification

§4 gains SecretSpec:

- Source: `cachix/secretspec`, release 0.21.1
- File format: `secretspec.toml` at `revision = "1.0"`
- Schema: `docs/public/schema/secretspec.schema.json` at the tag
  `v0.21.1`

It governs `secretspec.toml`, the providers, and how SecretSpec
resolves one against the other.

Build rule 5 ([§4](#4-build)) and Launch rule 7 ([§5](#5-launch))
recommend that a stack carry `secretspec` at this release and that
its launcher run it. A later release can change what a launch relies
on. Open question 2 would rely on `secretspec run`, which pipes its
command's output from 0.22.0.

### 2. Layout

1. A plugin MAY carry `<plugin root>/org.agent-stacks/secretspec.toml`,
   naming each environment variable the plugin's content reads a
   secret from.
2. `org.agent-stacks/` is an Agent Plugins extension directory
   (§8.2). Agent Plugins gives its contents no meaning, so the plugin
   stays conformant.
3. The file SHOULD hold only `[project]`, named for the plugin, and
   `[profiles.default]`. It SHOULD NOT name providers, because a
   plugin cannot know where a consumer keeps values.
4. Each secret SHOULD have a `description`, which the launcher shows
   when it asks for the value. A secret is required unless it says
   `required = false`. A secret SHOULD NOT set `as_path`, because
   SecretSpec then writes its value to a temporary file.

```text
research-stack/
├── bin/
│   └── research-stack
└── share/
    └── agent-plugins/
        └── firecrawl-skills/
            ├── plugin.json
            ├── mcp.json
            ├── skills/...
            └── org.agent-stacks/
                └── secretspec.toml
```

```toml
[project]
name = "firecrawl-skills"
revision = "1.0"

[profiles.default]
FIRECRAWL_API_KEY = { description = "Firecrawl API key" }
FIRECRAWL_API_URL = { description = "URL of a self-hosted Firecrawl", required = false }
```

The `secretspec.toml` lives in the plugin rather than in one file at the
stack root. The secrets belong to the plugin and go with it into
every stack that uses it. Also, a stack assembled from an environment
(§6.5) has no build step that could write a stack-level file, while
each plugin package can bring its own.

### 3. Declaration

§6.3 gains one field:

- `secrets`: the secrets the plugin's content reads, each with a
  name, a description, and whether it is required.

Like `requiredRuntimes`, it records what the plugin reads, not a wish
list. A declaration SHOULD NOT hold a secret's value or say where one
is kept.

§6.4 lists "what the agent client is allowed to read" among the
things a declaration does not say. This proposal narrows that line: a
declaration names secrets, and SHOULD NOT hold a value or name a
provider (see above).

### 4. Build

1. A builder SHOULD write `org.agent-stacks/secretspec.toml` from
   `secrets`.
2. An `mcp.json` `env` entry of the form `"NAME": "${NAME}"`, where
   `NAME` is a declared secret, asks the agent client to pass that
   variable to the server. A builder MAY remove it. That removes the
   placeholder Agent Plugins does not define. The server still depends
   on a variable from its environment, which Agent Plugins §9.1 does
   not allow either. This proposal's Appendix A proposes the
   amendment. Codex starts a
   stdio server with a cleared environment (ADR 0045). Launch rule 4
   gives the server the variable there.
3. A builder cannot remove any other `${NAME}` that names a declared
   secret. Examples are one in `args`, a renamed `env` entry, and a
   remote server's `url` or `headers`. A builder SHOULD leave it as
   written and report it, naming the file and the field.
4. A builder SHOULD report any other `${NAME}` in `mcp.json` that is
   neither a declared secret nor `${PLUGIN_ROOT}` or `${PLUGIN_DATA}`.
   This is the prototype's scan, moved to build time, where it checks
   the declaration rather than standing in for it.
5. When a stack's plugins carry a `secretspec.toml`, a builder SHOULD
   carry `secretspec` in the stack's dependency set (§8). It SHOULD
   carry the release that [§1](#1-composed-specification) names.

### 5. Launch

§7 lists four steps. This proposal adds one between resolving the
agent and executing it. When the stack carries a sandbox (Proposal
0001), this step runs before the sandbox starts, so that the sandbox
does not need to reach the consumer's provider.

**Resolve secrets.** When any plugin that §7 step 1 read carries
`org.agent-stacks/secretspec.toml`:

1. **Write a launch file**, a `secretspec.toml` for this launch, into
   the per-launch staging directory. Its project is the stack's `name`
   (§6.1). When the launch reads several stacks, the project is the
   name of the last stack, as `list` names it (ADR 0073). Adding or
   removing a later stack moves the values to another project. A stack
   assembled at launch (§6.5) has no `name`, so its project is the name
   of its agent client, such as `claude`. It `extends` the
   `org.agent-stacks/` directory of each plugin the launch uses, in the
   order of the plugins' names. The reference implementation joins
   several stacks and local folders by name, and uses one plugin of
   each name (ADR 0073, ADR 0074). When two files declare one secret,
   SecretSpec uses the later declaration whole. The launch file sets
   `require_reason = "agents"`. SecretSpec reads it last, so its value
   wins over one that a plugin sets:

   ```toml
   [project]
   name = "research-stack"
   revision = "1.0"
   require_reason = "agents"
   extends = [
     "<stack root>/share/agent-plugins/firecrawl-skills/org.agent-stacks",
   ]

   [profiles.default]
   ```

   Because the project is the stack, a provider that keys values by
   project keeps them per stack, as the prototype did. The keyring
   provider stores each value as `secretspec/<project>/<profile>/<name>`.
   Two stacks with one `name` share their values, and so do all
   stacks assembled for one agent client. A consumer who wants one
   value shared by every stack sets a keyring URI whose prefix leaves
   out `{project}`.
2. **Check.** Run `secretspec check -f <launch file> --profile default
   --reason "launch <stack>"`. In a terminal, SecretSpec asks for each
   missing required secret and stores it with the consumer's provider.
   A launcher with its own interface MAY ask there instead. It stores
   each answer with `secretspec set NAME -f <launch file> --profile
   default --reason "launch <stack>" --from-file -`, the value on
   standard input. When the launcher cannot ask, for example under
   `--no-prompt`, it SHOULD refuse to launch. It names each missing
   secret and the plugin that declares it.
3. **Run.** Read the values over a pipe from
   `secretspec export -f <launch file> --profile default --format json
   --reason "launch <stack>"`. Add them to the environment, and exec the
   agent client, or the sandbox that runs it (§7 step 4). No
   `secretspec` process stays between the launcher and the agent
   client, so the agent client gets its signals as ADR 0030 describes.

   Each command names the profile. Otherwise SecretSpec takes it from
   `SECRETSPEC_PROFILE` or the consumer's configuration, and the
   launch file defines only `default`. The launcher SHOULD remove
   `SECRETSPEC_SCOPE` from the environment of the `secretspec`
   processes it runs. The launch file defines no scopes, and SecretSpec
   refuses a scope it does not define.

The provider is the consumer's choice, read from SecretSpec's user
configuration (`secretspec config global init`) or
`SECRETSPEC_PROVIDER`. A launcher MAY default to `keyring://` when the
consumer has configured none.

**Launch rules.** An agent stack client that resolves secrets:

1. SHOULD NOT write a value to disk, including the staging directory,
   or pass one as a command-line argument.
2. SHOULD resolve values on every launch, so that a changed secret
   takes effect at the next one.
3. SHOULD give SecretSpec a reason (`--reason "launch <stack>"`).
   With `require_reason = "agents"`, the default, SecretSpec refuses
   access without a reason when an agent client runs it. A stack
   launched from inside an agent client session is such a case.
   SecretSpec records the reason in its audit log.
4. SHOULD name each declared secret in the staged configuration of
   an agent client that clears a server's environment.
5. SHOULD warn when two plugins declare one secret, naming both
   plugins.
6. SHOULD NOT extend a plugin's `secretspec.toml` that holds other
   keys. The allowed keys are `name` and `revision` in `[project]`,
   and each secret's `description` and `required` in
   `[profiles.default]`. It SHOULD report such a file, naming the
   plugin and each other key.
   SecretSpec merges `[providers]` and `[defaults]` from an extended
   file. A secret's `generate` can run a shell command, and its `ref`
   can read any value the provider holds. Its `default` can set a
   variable such as `NODE_OPTIONS`, and its `as_path` writes the value
   to a temporary file.
   It SHOULD NOT extend a file with a secret name that is not a letter
   or `_` followed by letters, digits and `_`. It SHOULD report such a
   file, naming the plugin. SecretSpec rejects the name, and one such
   file stops resolution for every plugin.
7. SHOULD run the `secretspec` that the stack carries, not one from
   the consumer's `PATH`.

### 6. Bindings

This subsection is non-normative.

In the reference implementation, a plugin's fields are recorded in
its package's `default.json` by the import step (ADR 0011). `secrets`
goes beside `requiredRuntimes`. `buildAgentPlugin` has to take
`secrets` before import records it, because the builder rejects a key
it does not declare (ADR 0011):

```json
"secrets": [
  { "name": "FIRECRAWL_API_KEY", "description": "Firecrawl API key" },
  { "name": "FIRECRAWL_API_URL", "description": "URL of a self-hosted Firecrawl", "required": false }
]
```

A stack expression and an environment manifest do not change. They
name the plugin, and the plugin brings its `secretspec.toml` with it.

For Codex, the reference implementation writes each name that Launch
rule 4 asks for to `env_vars` (ADR 0045).

### 7. Other changes to the specification

- §4 gains SecretSpec ([§1](#1-composed-specification)).
- §5.1 gains the plugin file in [§2](#2-layout):
  `<plugin root>/org.agent-stacks/secretspec.toml`.
- §6.3 gains the field `secrets`, and §6.4 narrows its line on what
  the agent client is allowed to read ([§3](#3-declaration)).
- §7 gains the launch step in [§5](#5-launch).
- §9 gains the recommendations for an agent stack client that
  resolves secrets ([§5](#5-launch)).
- §10 gains the builder recommendations in [§4](#4-build).
- §11.3's **Secrets** item closes "how a stack refers to it without
  containing it". "What an agent is allowed to read" stays open
  ([Out of scope](#out-of-scope)).
- Appendix A gains these lines: "names the secrets its plugins read,
  and holds none of their values" and "resolves secrets at launch,
  and hands values to the agent client only through its environment".
- Appendix B gains this proposal's
  [Appendix A](#appendix-a-proposed-upstream) as a new item.

## Open questions

1. **Tokens in headers.** A remote MCP server that authenticates with
   a fixed header (`Authorization: Bearer ${TOKEN}`) has no conformant
   form, because Agent Plugins forbids expansion in `headers` and
   leaves authorization to the agent client. Should a launcher pass the
   header through for an agent client that expands it, as Claude Code
   does, with a warning? Or is OAuth the only answer? For Codex, the
   reference implementation turns this header into
   `bearer_token_env_var`, which Codex reads from its own environment
   (ADR 0045). A form that Agent Plugins allows stays open.
2. **Per-plugin delivery.** Every plugin's servers see every secret.
   A launch file with a SecretSpec scope per plugin
   (`[scopes.<plugin>]`), and each staged server wrapped in
   `secretspec run --scope <plugin>`, would give each server only its
   own secrets and keep values out of the agent client's environment.
   But then each server reads the provider itself, from inside any
   sandbox.
3. **Agent clients that filter the environment.** Claude Code passes
   its whole environment to stdio MCP servers (checked with 2.1.310).
   An agent client that passes only an allow-list needs the launcher
   to name the secrets in that client's configuration when it stages.
   Launch rule 4 recommends it. For Codex, which starts a stdio server
   with a cleared environment, the reference implementation writes
   `env_vars` (ADR 0045). A form that Agent Plugins defines stays
   open.
4. **Secrets no plugin declares.** These include the token for an
   externally hosted model (Proposal 0002, open question 1), or a
   value the consumer adds. A model directory could carry its own
   `secretspec.toml` beside `model.json`, and the launch file could
   extend that as well.
5. **Launcher or activation.** In the Flox binding, a `[plugins]`
   secrets plugin could resolve secrets at activation instead of at
   launch. Today activation keeps fetched values in environment
   snapshots on disk, which Launch rule 1 ([§5](#5-launch)) rules out.
6. **Provider policy.** Can an organization require a provider, such
   as its own Vault, for the stacks it publishes?
7. **Namespace.** `org.agent-stacks` assumes the project's domain,
   agent-stacks.org.

## Appendix A: Proposed upstream

Target: Agent Plugins §7.2.1 and §9.1.

What: Let a plugin declare the secrets its content reads, and let an
agent client supply each one, as an environment variable of that name,
to the plugin's subprocesses. Amend §9.1 so that a plugin MAY depend on a
base-environment variable it declares as a secret.

Why: §7.2.1 makes secret storage the agent client's job, but gives a
plugin no way to say it needs a secret. So plugins that need one
use Claude Code's placeholders instead. Until Agent Plugins has a
declaration, `org.agent-stacks/` keeps this one conformant as a client
extension. The server still reads a variable that §9.1 forbids it to
depend on.

Cost: A new file or field, and a decision on whether Agent Plugins
names SecretSpec or defines a list of its own.

Where it belongs: The next minor version of Agent Plugins.
