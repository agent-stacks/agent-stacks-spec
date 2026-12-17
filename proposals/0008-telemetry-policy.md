# Proposal 0008: Telemetry policy

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §3, §7, §9 and Appendix A
- Scope: This proposal describes how an operator can require telemetry
  from every stack on a machine.
- Depends on: [Proposal 0004](0004-stack-identity.md) (runtime
  identity, the OpenTelemetry resource attributes), and
  Proposal 0009, still open as
  [#8](https://github.com/agent-stacks/agent-stacks-spec/pull/8)
  (secrets for headers). It amends
  [Proposal 0001](0001-host-sandbox.md): the sandbox lets the
  endpoint through.
- Origin: Split out of Proposal 0004 (#9) by the spec owner's
  decision; the text is djsauble's, from that proposal.

## Summary

An operator, the person or organization that administers a machine,
MAY require telemetry from every stack on it. The launcher translates
that policy into each agent client's own settings, and refuses to
launch an agent client it cannot configure. Proposal 0004 says which
stack a trace comes from. This proposal says where the trace goes.

## Motivation

### Why the operator owns telemetry

Requiring telemetry is an organization's decision. A stack's author
cannot know where a given organization sends its telemetry, or whether
it allows prompt text to leave the machine. Agent clients expose
telemetry in different ways (environment variables, a config file, a
vendor's admin console), and they disagree on defaults: one logs
prompts unless told not to. The launcher already adapts the neutral
layout to each agent client at launch (§7), so it is the place
to adapt one policy to each agent client as well.

## Out of scope

- **Span conventions.** Which span attributes an agent client emits
  (OTel GenAI semantic conventions, OpenInference, its own names) is
  the agent client's business. Collectors translate between them.
- **Identity in telemetry.** The resource attributes that name a
  stack are Proposal 0004's
  ([Runtime identity](0004-stack-identity.md#3-runtime-identity)).

## Proposal

### 1. Telemetry policy

#### Where it lives

1. A launcher SHOULD read a telemetry policy from one of two
   locations:

   - The system location is `/etc/agent-stacks/policy.json` on Linux,
     and `/Library/Application Support/agent-stacks/policy.json` on
     macOS.
   - The user location is `$XDG_CONFIG_HOME/agent-stacks/policy.json`,
     or `~/.config/agent-stacks/policy.json` when `XDG_CONFIG_HOME` is
     unset or relative.

   When the system file exists, the launcher SHOULD use it alone and
   ignore the user file. When the system file exists but cannot be
   read or parsed, the launcher SHOULD refuse to launch, naming the
   file. An operator deploys the system file, for example through
   device management.
2. A launcher SHOULD read a policy only from these locations.

#### What it says

```json
{
  "telemetry": {
    "required": true,
    "endpoint": "https://otel.example.com",
    "protocol": "http/protobuf",
    "signals": ["traces", "metrics", "logs"],
    "headers": { "Authorization": { "secret": "OTEL_AUTHORIZATION" } },
    "capture": { "prompts": false, "toolDetails": false }
  }
}
```

- `required`: whether a stack can run without exporting telemetry.
- `endpoint`, `protocol`: an OTLP endpoint and protocol (`grpc` or
  `http/protobuf`).
- `signals`: which of traces, metrics, and logs to export.
- `headers`: each header's value, given as the name of a secret. The
  secret holds the whole value, such as `Bearer <token>`. The launcher
  percent-encodes each value, as W3C Baggage requires. A policy SHOULD
  NOT hold a header value.
- `capture`: whether prompt text and tool arguments can be exported.
  Each `capture` key defaults to `false`.

#### Launch

§7 gains a step after **Identify**, the step that Proposal 0004
adds ([Runtime identity](0004-stack-identity.md#3-runtime-identity)).

**Configure telemetry.** When a policy exists:

1. Translate it into the agent client's own settings for this launch
   only, through its environment or a config file in the staging
   directory. Never edit the consumer's agent configuration (§9(1)).
2. Set each capture setting of the agent client explicitly. Set it to
   off where the policy says off, rather than relying on its defaults.
3. When `required` is `true` and the launcher cannot configure the
   agent client to export, refuse to launch. Name the agent client and
   the policy file. The launcher cannot configure an agent client that
   it does not know, or one whose export is set only in its vendor's
   admin console. It also cannot give `headers` to an agent client that
   reads them only from a config file, because proposal 0003 writes no
   value to disk.
4. When the policy has `headers`, declare each secret it names in the
   launch file of proposal 0003. Do this when no plugin carries a
   `secretspec.toml` as well.
5. Put the header values in `OTEL_EXPORTER_OTLP_HEADERS` when Resolve
   secrets adds the values to the environment (proposal 0003, step 3).

This proposal amends proposal 0003's **Resolve secrets**: it also runs
when a telemetry policy has `headers`, and its launch file declares
those secrets.

When the agent client runs in a sandbox (proposal 0001), it has to
reach the policy's endpoint. This proposal amends proposal 0001's
**Wrap** step 2: what the stack implies also includes the host of the
policy's `endpoint`.

When no policy exists, change nothing.

The per-agent-client work belongs in an adapter, as it does for
sandboxes in proposal 0001. Appendix A lists what the adapters for
common agent clients set today.

### 2. Conformance

The specification's Appendix A gains one line:

- applies the operator's telemetry policy, refusing to launch when it
  is required and cannot be applied

### 3. Other changes to the specification

- §3 gains *operator*, with the meaning this proposal gives it.
- §7 gains the **Configure telemetry** step, after Proposal 0004's
  **Identify** step.
- Proposal 0009's **Resolve secrets** also runs when a telemetry policy
  has `headers` ([Launch](#launch)).
- §9 gains the launcher recommendations in
  [Where it lives](#where-it-lives).
- Appendix A gains the line in [Conformance](#2-conformance).
- This proposal's Appendix A stays here, because it belongs to
  adapters.

## Considered alternatives

**Requiring a span convention**, such as OpenInference or the OTel GenAI
conventions. This specification cannot make an agent client emit one.
It can configure where telemetry goes and which resource attributes it
carries, and backends already convert between conventions.

**Telemetry declared by the stack.** It puts the destination in the
hands of an author who cannot know it, and a stack that exports
prompts somewhere is something a consumer would have to inspect the
stack to find out.

## Rollout

1. **Telemetry policy for two agent clients.** Claude Code and Codex,
   which configure export in different ways (environment and config
   file), as a test of whether the adapter boundary is in the right
   place.
2. **Into the specification.** The policy in 0.2.0, after the record
   and runtime identity of Proposal 0004, with the open questions below
   answered or restated.

## Open questions

1. **Failed registrations.** Can an operator's policy make a failed
   registration refuse the launch, as `telemetry.required` does for
   telemetry? Proposal 0004 has a launcher warn and launch anyway
   ([Registering a launch](0004-stack-identity.md#registering-a-launch)).
2. **Author and operator.** Can an author mark a stack as requiring
   telemetry, for a platform team's stack, or is that only ever the
   operator's call?
3. **Agent clients' own managed settings.** Some agent clients read an
   organization's settings file of their own (Claude Code's managed
   settings, for one). When both set telemetry, which wins?

## Appendix A: Agent client telemetry settings

This appendix is non-normative. It records what an adapter would set
for each agent client as of October 2026, from each agent client's own
documentation. It belongs to adapters, not to this specification, and
will go stale.

| Agent client | How export is turned on | Prompt text by default | Launcher can configure it |
| --- | --- | --- | --- |
| Claude Code | `CLAUDE_CODE_ENABLE_TELEMETRY=1` and the standard `OTEL_*` variables; traces are in beta | Off | Yes, through the environment |
| Codex CLI | The `[otel]` table in its config file | Off | Yes, through a staged config file |
| Gemini CLI | `telemetry.*` settings or `GEMINI_TELEMETRY_*` variables | On | Yes; the adapter has to turn prompt logging off |
| Cursor | Configured by an administrator in Cursor's own console | Off | No |

Sources:

- Claude Code: <https://code.claude.com/docs/en/monitoring-usage>
- Codex CLI: <https://learn.chatgpt.com/docs/config-file/config-advanced>
- Gemini CLI: <https://geminicli.com/docs/cli/telemetry/>
- Cursor: <https://cursor.com/docs/enterprise/opentelemetry-export>
