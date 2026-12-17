# Proposal 0002: Local models

- Status: Draft
- Targets: [spec 0.1.0](../spec/0.1.0.md) §11.3 and related sections
  (§5.1, §6.1, §6.2, §6.4, §7, §8, §9, §10). Its sandbox rule fits
  [Proposal 0001](https://github.com/agent-stacks/agent-stacks-spec/pull/4)
  if that is adopted, and stands without it.
- Scope: A stack can have any number of models. Some models are
  carried by the stack and others are hosted elsewhere and referenced
  by the stack.

## Summary

Today, a stack is limited to whatever models are provided by an agent
client. This proposal makes models a feature of a stack,
either carried by the stack or hosted elsewhere and referenced by
the stack. The words it uses for these, such as carried, borrowed and
model gateway, are defined in [Terms](#terms).

Defining a model in a stack has four considerations:

1. **Layout.** A stack MAY define models under
   `<stack root>/share/agent-models/`, one directory per model, each
   with a `model.json` that describes it. A carried model
   has its model files beside it, in `files/`. A model hosted
   elsewhere has no files, and its `model.json` says where the model
   is hosted.
2. **Build.** For carried models, the builder fetches each
   model file when it builds the stack, and pins it by digest for
   reproducibility. The
   builder resolves the gateway package that serves them, and links it
   similar to how spec §8 resolves a plugin's runtimes. The build SHOULD
   fail if either of these steps fails.
3. **Declaration.** The vocabulary in spec §6.1 defines `models`, either
   carried, borrowed, or externally-hosted; `gateway`, the gateway
   package that serves the carried ones; and `modelRoles`, the model
   the agent client uses for each of its roles.
4. **Launch.** A model gateway serves the models, and the launcher never
   starts one. A stack that carries models and names a gateway package
   ships `bin/<stack>-gateway` to serve them, which the consumer or a
   service manager runs beside the launcher. When a stack launches,
   the launcher finds the endpoint and gives the agent client access to
   the models; when the model gateway is not up, it says so and names the
   command. Launch does not offer a declared model it cannot serve or
   reach, and stops when a role names one.

Underneath all four, a model is reached through a model gateway that
speaks one of a few named protocols.
[§1](#1-model-gateways-and-protocols) names them and says what a
gateway does for a launcher to use it.

## Motivation

The choice of model has the biggest impact on how an agent
stack behaves. By making models part of the definition of a stack, we
can make stacks more self-contained and reproducible.

### Use cases

This proposal is informed by two use cases:

**Data privacy.** A person or a team wants an agent to have access to
data without sending it to a third party. This could be medical or
financial records, a private codebase, or company IP.

**Compliance.** An organization may be required to comply with
regulations that restrict where data may be processed. If so, it may
need the ability to host a model on its own hardware, in some cases with no
network access at all (e.g. in air-gapped environments).

### Architectural implications

1. **The stack names the model.** The agent stack is explicit about
   what model is used. If the stack carries the model, it
   is pinned by digest and downloaded at build time, so that it can be
   launched on a machine with no network access (spec §5.1). If the
   model is hosted elsewhere, the stack says where that model is
   hosted. This allows a third party to
   understand how the models in a stack are configured prior to
   launching the stack.
2. **The stack carries what serves its models.** If the stack carries a
   model, it needs nothing outside the stack at runtime, other than
   hardware and drivers. The stack carries its model gateway, when it
   names one, and the command that runs it; the consumer or a service
   manager decides when it runs.
3. **A declared model is available, or it is not offered.** A model that
   can't be served (a local model) or accessed (in the externally-hosted
   case) is not offered to the agent client, and a launch that needs it,
   because a role names it, stops.
4. **Models are not responsible for enforcing the behavior of the agent
   client.** If a stack declares a local model, and the agent client
   uses a cloud model instead, the only way to prevent this behavior is
   by restricting the agent client's network access. This is
   the only way to guarantee that data is not being leaked to a third
   party.

### Externally-hosted models

Open models are also run somewhere other than the consumer's own
machine:

1. A virtual machine running in the cloud.
2. A GPU server in an organization's on-prem datacenter.
3. A third-party provider that hosts open models (e.g. OpenRouter).

An agent stack works with these externally-hosted models too. These
models are represented in the stack by a `model.json` whose `endpoint`
says where the model is hosted. See
[Deployment patterns](#5-deployment-patterns) for more.

### Carried models

A carried model consists of:

1. The model files (e.g. GGUF, MLX).
2. The inference server (e.g. llama.cpp, Ollama, oMLX, vLLM) and its
   dependencies (e.g. CUDA), wrapped in a gateway package
   ([Appendix A](#appendix-a-gateway-contract)).
3. A `bin/<stack>-gateway` executable that serves them.

NOTE: A carried model can have specific hardware requirements
that limit what machines it can run on.

## Out of scope

- **Model routing.** A stack can give its agent client several models.
  However, a stack only ever defines a single default; automatically
  routing a request to the best model is not supported. A router that
  does so is a model gateway like any other
  ([§1](#1-model-gateways-and-protocols)), and its rules are its own
  configuration.
- **Egress enforcement.** This proposal does nothing to limit an agent
  client's network access, beyond letting a sandbox reach the model
  endpoint ([§6](#with-a-sandbox)). Proposal 0001 is where that limit
  is set.
- **Management of externally-hosted models.** Externally-hosted models
  may be accessed by the agent client in an agent stack, but an agent
  stack does not otherwise manage those models or the model gateways
  that serve them.
- **Model distribution.** This proposal asks only that a carried
  model's files can be pinned. Model registries and download
  processes are out of scope.
- **Context management.** How an agent client manages its context is
  out of scope for this proposal.

## Terms

This proposal uses the terms of spec §3, and these:

- **Model** — what an agent client selects: an ID that a model gateway
  lists, with a context window and the protocols it is reached by. An
  ID can be an alias the gateway resolves to another model; a stack
  and its launcher treat it as opaque.
- **Model files** — what is on disk for a model that runs locally, in
  a format such as GGUF or MLX. An externally-hosted model has no
  model files.
- **Local** and **externally-hosted** — whether a stack's model runs
  on the consumer's machine from model files, or is served elsewhere
  and only referenced ([Motivation](#motivation)). A local model is
  carried or borrowed.
- **Carried** and **borrowed** — where a local model's files come
  from: the stack's dependency set, or the consumer's own Hugging Face
  cache ([§4](#a-model-is-carried-or-it-is-borrowed)). A borrowed
  model runs locally but is not part of the stack.
- **Gateway package** — a package that carries an inference server and
  the one command that describes, checks, serves and asks it
  ([Appendix A](#appendix-a-gateway-contract)).
- **Weights** — the tensor files among a model's files. The word is
  used only where their size, quantization, or digest matters.
- **Model gateway** — whatever serves models at an endpoint. Launch
  and the agent client only ever talk to a model gateway, and cannot
  tell its two kinds apart:
  - **Inference server** — a model gateway that runs models from model
    files: llama.cpp's `llama-server`, oMLX, Ollama, vLLM.
  - **Router** — a model gateway that forwards requests to other model
    gateways, and may translate between protocols or choose a backend
    per request. It runs no model itself: LiteLLM, claude-code-router.
- **Endpoint** — the base URL a model gateway is reached at, and the
  protocols it speaks there.
- **Protocol** — the API an endpoint speaks, by one of the names in
  [§1](#1-model-gateways-and-protocols).

"LLM gateway" is avoided on purpose. In the industry it names a proxy
in front of cloud providers that handles keys, budgets, and logging,
which is a narrower thing than a model gateway.

## Proposal

### 1. Model gateways and protocols

#### Protocol names

A stack, an endpoint, and an agent client name protocols, never
products. These are the names:

| Name | API |
| --- | --- |
| `anthropic-messages` | [Anthropic Messages API](https://docs.claude.com/en/api/messages), `POST /v1/messages` |
| `openai-chat-completions` | [OpenAI Chat Completions API](https://platform.openai.com/docs/api-reference/chat), `POST /v1/chat/completions` |
| `open-responses` | [Open Responses](https://openresponses.org/), the open specification of OpenAI's Responses API, `POST /v1/responses` |

An endpoint's URL includes the version prefix (e.g. `/v1`), and the
rest of the protocol's path is appended to it. These names are used by
a gateway package's `describe` ([Appendix A](#appendix-a-gateway-contract)),
`AGENT_STACKS_MODEL_PROTOCOLS`, and the `protocols` field of a
`model.json`'s `endpoint` ([§2](#2-layout)). The list grows with each
agent client and model gateway tested; a name that is not in it
SHOULD NOT be used until it is added.

No neutral standard covers all three. Model gateways copy vendor APIs,
and "compatible" means "mostly": tool calls, streaming events, and
reasoning output are where they drift. Only `open-responses` has an
open specification with acceptance tests.

#### What a model gateway does for launch

For a launcher to use it, a model gateway SHOULD:

1. **Serve every model at one endpoint.** One base URL for all the
   models it offers, whichever protocol a request uses.
2. **List every model at `GET /v1/models`**, in the
   [OpenAI list shape][openai-list]
   (`{"object": "list", "data": [{"id": …}, …]}`), including models it
   has not loaded yet. An entry's `id` is the name a request uses.
3. **Load a model when a request names it.** A request whose `model`
   is a listed ID is served without a separate load call. The gateway
   MAY unload other models to make room.
4. **Speak at least one protocol** from the table above, at that
   protocol's path under the endpoint.

This is what lets one model gateway serve every model a stack has, and
launch hand the agent client one URL. Nothing else is assumed. A gateway
that also follows the gateway contract
([Appendix A](#appendix-a-gateway-contract)) lets a builder and launch
ask it what it loads, what it serves and where it listens, but launch
does not depend on it. How a gateway reports a model's context window,
its health, or what it has loaded differs between gateways and is not
part of what a model gateway does for launch (see
[the context window](#the-context-window)). Appendix B records three
inference servers that do what a model gateway does for launch.

A router does what a model gateway does for launch the same way. Its
routing rules are its own configuration, as an inference server's flags
are its own.

#### Matching protocols

An endpoint speaks one or more protocols, and so does an agent client.
Launch matches them; the agent client never works out the protocol
itself.

1. The launcher SHOULD take the protocols both sides speak, and prefer the
   agent client's native one.
2. When there are none, the launcher SHOULD refuse to launch, naming the
   agent client, the endpoint, and what each speaks. It MAY suggest a
   router in front of the endpoint.
3. Launch then configures the agent client in the agent client's own
   terms (an environment variable, a flag, a staged file), which
   already imply the protocol.

What each agent client speaks is a fact about the agent client, and
lives in the launcher beside the rest of its per-agent code.

Some agent clients are desktop apps, and a launcher cannot always point
one at a model gateway. A launcher that cannot SHOULD refuse the model
flags (`--model-url`, `--model-api`, `--default-model`) for that agent
client with an error. It SHOULD NOT ignore them and run the app against
whatever model it uses on its own. A model named by the environment or
the stack (a model variable
([Finding the endpoint](#finding-the-endpoint)),
`AGENT_STACKS_GATEWAY`, a declared model) holds for every launch
there. Refusing it would leave the app unable to open at all, so the
launcher SHOULD warn instead. The warning SHOULD say which agent
client to use for the local model.

### 2. Layout

1. A stack MAY store models at
   `<stack root>/share/agent-models/<model-name>/`, one directory per
   model. Model names SHOULD be unique within a stack.
2. Every model's directory SHOULD contain a `model.json`
   ([below](#modeljson)) that describes the model.
3. A carried model's directory SHOULD also contain `files/`,
   holding the model files exactly as the model's `layout` arranges
   them. What serves them is the stack's gateway package, not the
   model ([Appendix A](#appendix-a-gateway-contract)).
4. An externally-hosted model's directory SHOULD contain only its
   `model.json`, with an `endpoint` and no `files/`.
5. The model files SHOULD be links into the stack's dependency set,
   similar to how plugin runtimes work (spec §8.3).
6. `<model-name>` is how the stack refers to the model.
7. A stack that carries a model SHOULD also provide
   `<stack root>/bin/<stack-name>-gateway`, the stack's own model
   gateway ([§6](#6-launch)).

```text
caveman-stack/
├── bin/
│   ├── caveman-stack
│   └── caveman-stack-gateway           the gateway package's serve
└── share/
    ├── agent-plugins/
    │   └── caveman/...
    └── agent-models/
        ├── qwen-qwen3-8b-gguf-q4-k-m/  carried
        │   ├── model.json
        │   └── files/
        │       ├── Qwen3-8B-Q4_K_M.gguf    link to the model file
        │       └── LICENSE
        └── team-coder/                 externally-hosted
            └── model.json              with an endpoint, no files/
```

The `agent-models/` directory shows every model in the stack. If a
stack does not have an `agent-models/` directory, it runs exactly the
same as it does today.

A borrowed model ([§4](#4-declaration)) has no directory here and no
`model.json`. It stays in the consumer's Hugging Face cache, which
the model gateway reads directly, as it does today. Launch knows it
only by the ID the gateway lists.

#### `model.json`

`model.json` says what a model is and, for a model with files, how they
are stored. A gateway package reads it to feed its inference server with
links alone ([Appendix A](#appendix-a-gateway-contract)), and launch
reads it to match the model to the agent client. The same schema
describes a local and an externally-hosted model.

Where CNCF [ModelPack](https://github.com/modelpack/model-spec) has a
name for a fact, `model.json` uses it, under ModelPack's `descriptor`
and `config`. Where ModelPack has no field, or its shape is too loose
to check against, the field is ours.

| Field | Meaning | From |
| --- | --- | --- |
| `schemaVersion` | `1` | ours |
| `id` | how the stack names the model; for a model with files, the ID every model gateway serves it as | ours |
| `layout` | how `files/` is arranged | ours |
| `format` | what the model files are | ModelPack's name, at the top level |
| `entry` | what an inference server loads, relative to the model's directory | ours |
| `source` | where the files came from: `hub`, `repo`, `revision` | ours |
| `descriptor` | `family`, `licenses`, and ModelPack's other descriptor fields | ModelPack |
| `config.architecture`, `config.paramSize` | the architecture and the counted parameter size | ModelPack |
| `config.quantization` | the quantization, as an object | ModelPack's name, our shape |
| `config.contextLength` | the context window the model was trained for | ours |
| `config.capabilities` | what the model can do, such as `tool-use` and `vision` | ours (open question 2) |
| `config.sampling` | the sampling settings the model recommends, from its `generation_config.json`: `temperature`, `topP`, `topK`, `minP` | ours |
| `files[]` | each model file: `path`, `role`, `sha256`, `size` | ours, OpenSSF Model Signing digests |
| `endpoint` | where an externally-hosted model is served: `url`, `model`, `protocols` | ours |

Field names are camelCase throughout.

##### Files or endpoint, never both

A `model.json` has either the file fields (`layout`, `format`,
`entry`, `files`) or `endpoint`, never both. `schemaVersion`, `id`,
`descriptor` and `config` are common to both, so launch knows the
context window and capabilities of a remote model as it does of a
local one.

A local model never names an endpoint. Its URL is not known when the
stack is built: which model gateway serves it, and on which port, is
decided when it runs, by the gateway package and by
[Finding the endpoint](#finding-the-endpoint).

##### `id`

For a model with files, `id` is the model's API ID: the `id` that
`GET /v1/models` lists and a request's `model` names, on every model
gateway that serves it ([Appendix A](#appendix-a-gateway-contract)).
For an externally-hosted model, the API ID is `endpoint.model`
([below](#examples)). So:

1. It SHOULD be unique among the models an environment serves, and
   SHOULD equal `<model-name>`, the model's directory name. A gateway
   package's `check` and `serve` name a model by its `id`
   ([Appendix A](#appendix-a-gateway-contract)), so when the two differ,
   the name in their output is not the directory a consumer looks for.
2. It SHOULD NOT contain `/` or `:`. Gateways turn it into a file name
   or a section name, and some give both characters a meaning of
   their own.
3. A `model.json` with no `id` is named by its directory.

The reference implementation's importer (Appendix B) names a model after
the repository it comes from, lower-cased, `<org>-<repo>`, with the
quantization for one file of a GGUF repository: `Qwen/Qwen3-8B-GGUF`'s
`Q4_K_M` file is `qwen-qwen3-8b-gguf-q4-k-m`. The examples use its
names.

These rules are for a model with a `model.json`. A borrowed model has
none, and its ID is whatever its gateway lists
([§4](#a-model-is-carried-or-it-is-borrowed)).

##### `layout`, `format` and `entry`

`layout` says how `files/` is arranged. It is an open list; a new
store is a new value, not a change to this schema:

- `plain` — the repository snapshot as published.
- `hf-cache` — a
  [Hugging Face cache][hf-cache]
  tree,
  `models--<org>--<repo>/{refs,blobs,snapshots}`, with `refs/main`.
- `ollama` — Ollama's manifests and blobs.

`format` says what the files are: `gguf`, `mlx`, `safetensors`,
`onnx`, and so on. It is independent of the layout, and it decides
which inference servers can load the model. A gateway bridges any
layout with links; nothing bridges a format its server cannot read.

`entry` is what an inference server loads, relative to the model's
directory, so it includes `files/` and any layout prefix: the
directory for MLX, and for GGUF the file, or the first shard of a
split file.

##### `files[]`

Every model file has an entry:

- `path` — relative to the directory of `entry` (the directory
  itself when `entry` is one), whatever the layout. For `hf-cache`
  that is the snapshot directory.
- `role` — one of the file roles below.
- `sha256` — the file's digest, which pins it.
- `size` — its size in bytes.

The `path` and `sha256` pairs are the digest list an OpenSSF
[Model Signing](https://github.com/sigstore/model-transparency)
manifest holds, so a model directory is one step from a signed one.
Signing itself is out of scope.

| File role | The file |
| --- | --- |
| `weights` | tensors: a GGUF file or shard, a safetensors file |
| `config` | the model's configuration, such as `config.json` |
| `tokenizer` | the tokenizer and its configuration |
| `index` | the index of a sharded checkpoint |
| `licence` | the licence |
| `chat-template` | a chat template outside the weights or tokenizer |
| `mmproj` | a vision projector, which llama.cpp loads beside the GGUF |
| `draft` | a draft model for speculative decoding |
| `other` | anything else |

A gateway finds the files its server needs by file role. llama.cpp, for
one, needs `mmproj` beside the GGUF it loads.

##### `config.quantization` and `config.capabilities`

`quantization` is an object, so that it can be checked:

- GGUF: `{ "type": "Q4_K_M" }`, from the header's `general.file_type`.
- MLX and safetensors: `{ "bits": 4, "groupSize": 64 }`, from
  `config.json`.

`capabilities` is a list of names: `tool-use` when the chat template
supports tool calls, `vision` when the model has a vision projector or
a vision configuration, `reasoning` when it reasons. A list without
`tool-use` says the model does not call tools. With no list, launch
does not know. Launch uses it, with `contextLength`, to check
a model against what the agent client needs, and to hide one that
cannot serve it.

##### Facts come from the files

A builder SHOULD write `model.json` from the model files when it
builds the model, never by hand and never from the Hugging Face Hub API:

- [GGUF](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md):
  from the header (`general.architecture`, `general.file_type`,
  `<arch>.context_length`, `general.size_label`).
- MLX and safetensors: from `config.json`.

The Hub API can disagree with the files. For Qwen2.5-0.5B-Instruct's
GGUF it gives a context length of 8192, where the header says 32768,
and 32768 is what llama.cpp serves. `paramSize` is the counted size,
which can differ from the name a model is sold under.

##### Examples

A GGUF model, `plain` layout:

```json
{
  "schemaVersion": 1,
  "id": "qwen-qwen3-8b-gguf-q4-k-m",
  "layout": "plain",
  "format": "gguf",
  "entry": "files/Qwen3-8B-Q4_K_M.gguf",
  "source": {
    "hub": "huggingface",
    "repo": "Qwen/Qwen3-8B-GGUF",
    "revision": "<commit>"
  },
  "descriptor": {
    "family": "qwen3",
    "licenses": ["Apache-2.0"]
  },
  "config": {
    "architecture": "qwen3",
    "paramSize": "8b",
    "quantization": { "type": "Q4_K_M" },
    "contextLength": 32768,
    "capabilities": ["tool-use"]
  },
  "files": [
    { "path": "Qwen3-8B-Q4_K_M.gguf", "role": "weights",
      "sha256": "<sha256>", "size": 5027783488 },
    { "path": "LICENSE", "role": "licence",
      "sha256": "<sha256>", "size": 11343 }
  ]
}
```

An MLX model, `plain` layout:

```json
{
  "schemaVersion": 1,
  "id": "mlx-community-qwen3-coder-30b-a3b-instruct-4bit",
  "layout": "plain",
  "format": "mlx",
  "entry": "files/",
  "source": {
    "hub": "huggingface",
    "repo": "mlx-community/Qwen3-Coder-30B-A3B-Instruct-4bit",
    "revision": "<commit>"
  },
  "descriptor": {
    "family": "qwen3",
    "licenses": ["Apache-2.0"]
  },
  "config": {
    "architecture": "qwen3_moe",
    "paramSize": "30b",
    "quantization": { "bits": 4, "groupSize": 64 },
    "contextLength": 262144,
    "capabilities": ["tool-use"]
  },
  "files": [
    { "path": "config.json", "role": "config",
      "sha256": "<sha256>", "size": 1102 },
    { "path": "tokenizer.json", "role": "tokenizer",
      "sha256": "<sha256>", "size": 11422654 },
    { "path": "tokenizer_config.json", "role": "tokenizer",
      "sha256": "<sha256>", "size": 9711 },
    { "path": "chat_template.jinja", "role": "chat-template",
      "sha256": "<sha256>", "size": 6116 },
    { "path": "model.safetensors.index.json", "role": "index",
      "sha256": "<sha256>", "size": 98412 },
    { "path": "model-00001-of-00004.safetensors", "role": "weights",
      "sha256": "<sha256>", "size": 5363922944 },
    { "path": "model-00002-of-00004.safetensors", "role": "weights",
      "sha256": "<sha256>", "size": 5366734592 },
    { "path": "model-00003-of-00004.safetensors", "role": "weights",
      "sha256": "<sha256>", "size": 5366734664 },
    { "path": "model-00004-of-00004.safetensors", "role": "weights",
      "sha256": "<sha256>", "size": 1086327552 },
    { "path": "LICENSE", "role": "licence",
      "sha256": "<sha256>", "size": 11343 }
  ]
}
```

An externally-hosted model, with no `files/`:

```json
{
  "schemaVersion": 1,
  "id": "team-coder",
  "config": {
    "contextLength": 131072,
    "capabilities": ["tool-use"]
  },
  "endpoint": {
    "url": "https://models.example.com/v1",
    "model": "qwen3-coder-30b-a3b",
    "protocols": ["anthropic-messages", "openai-chat-completions"]
  }
}
```

`endpoint` has three fields:

- `url` — the base URL the model is served at.
- `model` — the name of the model to request.
- `protocols` — the protocols the endpoint speaks (see
  [§1](#1-model-gateways-and-protocols)).

`id` is how the stack names the model; `model` is what the remote
gateway lists, and what the agent client is handed. `endpoint`
SHOULD NOT hold a credential. Secrets are not yet part of the spec;
this remains open question 1.

### 3. Build

A builder SHOULD pin a carried model's files (a source, spec
§10.1) by digest. To minimize the cost of adding
a large carried model to a stack:

- A stack SHOULD NOT download a carried model at runtime. A borrowed
  model ([§4](#4-declaration)) is the exception: the consumer downloads
  it into their own cache, and a model gateway MAY fetch it there, so
  launch announces it instead.
- A builder SHOULD store each model file once per digest, so that
  every stack with the same carried model links to the same
  file.
- A builder SHOULD write each carried model's `model.json` when it
  builds the model, reading its facts from the files, and record each
  file's digest in its `files[]` ([§2](#modeljson)).
- A launcher SHOULD NOT copy model files at launch (e.g. from the
  dependency set into a cache).

A stack's declaration names the gateway package that serves its
carried models. For example, a GGUF file runs on llama.cpp or Ollama,
and an MLX model on oMLX or mlx-lm.

1. A builder SHOULD resolve the named gateway package and link it into
   the stack's dependency set, so that the stack is self-contained.
   It SHOULD write `bin/<stack-name>-gateway` to run its `serve` over
   the stack's own `share/agent-models/`.
2. A builder that cannot resolve the named gateway package SHOULD fail
   the build, naming the stack and the gateway.
3. A builder SHOULD check every carried model against the model file
   formats and the platforms the gateway package says it loads. It
   SHOULD fail on a model it cannot serve, naming the stack, the model,
   the gateway and the mismatch. It SHOULD check from what the packages
   declare, before anything is built. It SHOULD read a model's
   `model.json` at build time only when its format is not known before
   then: safetensors weights are MLX or plain safetensors by their
   `config.json`.
4. A builder SHOULD NOT fix serving parameters (the context length,
   offload, concurrency) in `bin/<stack-name>-gateway`. The script
   passes every other argument to `serve`, which hands what follows
   `--` to the server, so the
   consumer or the service that runs it sets them on the machine they
   apply to (open question 4).
5. For an externally-hosted model, a builder SHOULD write a
   `model.json` with an `endpoint` from the declaration.

A builder does not run the gateway's `check`
([Appendix A](#check)). What `check` adds over the declared formats
and platforms, the layout, the files and the host's memory, is a fact
about the machine that serves the model, not the one that builds the
stack.

### 4. Declaration

Spec §6.1 gains three optional fields:

- `models` — the models the agent client can use.
- `gateway` — the gateway package
  ([Appendix A](#appendix-a-gateway-contract)) that serves the stack's
  carried models. A stack MAY carry models and name no gateway, for an
  environment that runs a gateway of its own over them; it then ships
  no `bin/<stack-name>-gateway`.
- `modelRoles` — the model the agent client uses for each of its
  model roles (see [Model roles](#model-roles)). Every agent client has the
  role `default`, the model it starts with. When nothing names the
  model to start with and the model gateway offers one, launch starts the
  agent client on it. With several, the launcher MAY ask on a terminal
  which one, for this launch only. Otherwise it SHOULD stop and say
  how to choose one (ADR 0077).

Each model has a `name`, which is its directory under
`share/agent-models/`. A declaration SHOULD be explicit about whether a
model is carried or externally-hosted:

- **Carried.** The model is part of the stack's dependency set,
  and the stack's gateway serves it, with no network access required. A
  carried model is declared by:
  - `source` — where the model files come from, pinned by revision and
    content digest. The builder writes the revision to `model.json`'s
    `source`, and each file's digest to its `files[]`.

  The server is not part of a model's declaration. The stack's
  `gateway` serves every carried model.
- **Externally-hosted.** The model is not part of the stack's
  dependency set; it is hosted at the defined endpoint. An
  externally-hosted model is declared by `url`, `model`, and
  `protocols`, which the builder writes to `model.json`'s `endpoint`.

#### A model is carried or it is borrowed

A model that runs locally comes from somewhere, as the agent client
does in spec §6.2, and a declaration SHOULD make that explicit:

- **Carried.** The model files are part of the stack's dependency set.
  The stack runs the same model on every machine it reaches.
- **Borrowed.** The model files are resolved from the consumer's
  Hugging Face cache (`HF_HUB_CACHE`, by default
  `~/.cache/huggingface/hub`) when the stack runs: whatever has been
  downloaded there, for example with `hf download`, at whatever
  revision. A borrowed model has no directory under
  `share/agent-models/` and no `model.json`. The model gateway serves
  it from the cache, and launch finds it by the ID the gateway lists.
  It is declared by the repository it comes from, with no digest.

A borrowed model's ID is whatever its model gateway lists, and launch
hands it to the agent client verbatim. Gateways derive it differently:
llama.cpp lists each GGUF file in a cached repository as
`<owner>/<repo>:<QUANT>`, such as
`Qwen/Qwen2.5-0.5B-Instruct-GGUF:Q4_K_M`, and oMLX lists an MLX
repository as `<owner>--<repo>`, such as
`mlx-community--Qwen3-0.6B-4bit`. Neither is a valid `model.json`
`id`, and neither needs to be: the rules for `id` ([§2](#id)) apply
to models with a `model.json`. Launch tells a borrowed model from a
carried one by that ID: a model a gateway on this machine lists, that
no `model.json` the stack carries names, is borrowed. A `model.json`
names a listed ID by the match that [Model roles](#model-roles) gives,
`:latest` included.

Both are legitimate. Borrowing is how a consumer tries a model before
anyone packages it. A launcher SHOULD announce every borrowed model it
offers, on every launch, as spec §9.3 asks for an agent client resolved
from the consumer's environment, and SHOULD name where it was found
when the gateway package's `status` reports it ([Appendix A](#status));
otherwise it names the gateway, whose `serve` logs the cache it reads
([Appendix A](#serve)). An
externally-hosted model is neither carried nor borrowed: it has no
model files.

#### Model roles

Some agent clients use more than one model in a session. Claude Code,
for one, picks a model by task: its `fable`, `opus`, `sonnet`, and
`haiku` aliases, and a model for subagents. `modelRoles` maps each
role to a model, in the agent client's own words:

| Agent client | Roles | Set at launch through |
| --- | --- | --- |
| Claude Code | `default`, `fable`, `opus`, `sonnet`, `haiku`, `subagent` | `--model`, `ANTHROPIC_DEFAULT_FABLE_MODEL`, `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, `ANTHROPIC_DEFAULT_HAIKU_MODEL`, `CLAUDE_CODE_SUBAGENT_MODEL` |
| Any other | `default` | the agent client's own model setting |

1. In a stack that declares models, a role names one of the carried
   or externally-hosted models it declares. A builder SHOULD fail when
   a role names one that is not there, naming the role and the model.
   A stack that carries none MAY name a borrowed
   model by the ID its gateway lists.
2. An agent client with no roles takes only `default`. A launcher
   SHOULD warn about a role the stack's agent client does not have,
   and otherwise ignore it.
3. A launcher SHOULD set every role the declaration leaves out to the
   default model, so that no role falls back to a model the stack does
   not name. For a stack declared for privacy, that fallback is
   usually a cloud model.
4. A launcher SHOULD NOT fall back when a role names a model the model
   gateway does not list, or one the agent client cannot use, such as
   one with too small a context window. It stops the launch and names
   the role, the model and the reason. Running that role on the
   default instead would run a model the stack did not choose.

The spec keeps no serialized declaration, so the roles reach launch
in the environment, as `AGENT_STACKS_MODEL_ROLES`: `<role>=<model>`
pairs separated by commas, with no whitespace.

```sh
AGENT_STACKS_MODEL_ROLES=default=qwen-qwen3-8b-gguf-q8-0,\
haiku=qwen-qwen3-8b-gguf-q4-k-m
```

1. A stack's launcher exports it from the declaration's `modelRoles`.
   A stack bound as an environment manifest (spec §6.5) sets it
   beside its packages
   ([§7](#7-bindings)). A stack that declares no roles sets nothing.
2. Role and model names SHOULD NOT contain `,`, `=` or whitespace,
   and SHOULD NOT be empty. A builder SHOULD fail on one that does.
3. A model is named by its directory under `share/agent-models/`, and
   launch uses the `id` in its `model.json`, or `endpoint.model` for
   an externally-hosted one. A name with no directory there is taken
   as the ID the model gateway lists.
   A name matches the ID listed as itself, else with `:latest`
   appended. An exact match wins. Launch hands the agent client the ID
   listed (ADR 0048).
4. A value that is not `<role>=<model>` pairs, or that names a role
   twice, stops the launch.
5. Launch reads it only when it has found a model gateway
   ([Finding the endpoint](#finding-the-endpoint)). On its own, it
   starts nothing.

No flag sets a role: the roles are the stack's declaration, not an
option of one launch. `--default-model` and
`AGENT_STACKS_DEFAULT_MODEL` choose the model to start with, and win
over the declared `default`. The declared `default` wins over the
`endpoint.model` of the first externally-hosted model the stack
declares at the gateway's URL.

This amends spec §6.4, which says a declaration does not name per-agent
configuration. A stack names one agent client (spec §5.4), so its
declaration MAY say which model that agent uses for each of its roles.
The role names are the agent client's; the flags and variables that
set them stay with the launch (spec §7), as spec §6.4 intends.

A stack MAY set sampling settings of its own over a model's
`config.sampling`, as `AGENT_STACKS_MODEL_SAMPLING` (ADR 0076). It is
a JSON object from a model, named as a role names it, to settings. A
setting there replaces the model's, and `null` removes one.

### 5. Deployment patterns

A model can be served in one of the following ways:

| Where the model is served | Gateway run by | Type |
| --- | --- | --- |
| On the host, by the stack's own gateway | The consumer or a service manager, with `bin/<stack>-gateway` ([Launch](#6-launch)) | Carried |
| On the host, by a gateway the consumer already runs | The consumer (an app, a service in its environment) | Borrowed, or externally-hosted with a loopback `url` |
| On another machine | Someone else | Externally-hosted |
| On a third-party platform | Vendor | Externally-hosted |

In every pattern the launcher connects to a model gateway that is
already running. It never starts one, so the gateway's lifetime is not
tied to any one launch of the agent client.

One stack can declare models with different deployment patterns, such
as a carried model and an externally-hosted one on a team
server, but one launch reaches one endpoint
([Finding the endpoint](#finding-the-endpoint)). To offer both to one
agent client, put a router in front of them.

### 6. Launch

A stack that carries models has two executables, one for each side:

- `bin/<stack-name>-gateway` serves the carried models at one endpoint
  and stays in the foreground until it receives `SIGTERM`. The consumer
  runs it, or a service manager does: a service in the consumer's
  environment, launchd, systemd.
- `bin/<stack-name>`, the launcher, runs the agent client against that
  endpoint.

The launcher never starts a model gateway, the stack's own or any
other. It connects to one that is running, or says that none is. A
launcher whose stack names a gateway package SHOULD record which one
(for example in `AGENT_STACKS_GATEWAY`), so that launch and other
tools can call its `describe` and `status`. That alone is enough for
launch to look for the model gateway
([Finding the endpoint](#finding-the-endpoint)): a stack that names a
gateway package does not launch while its model gateway is down,
unless an earlier place names an endpoint.

The stack's own gateway SHOULD have the following properties:

1. **No manual setup.** It SHOULD need nothing from the host beyond
   hardware and drivers.
2. **No manual cleanup.** When the gateway is stopped or killed, every
   process it started, including inference servers, stops too.
3. **Every launch shares it.** One gateway serves every launch of the
   stack, concurrent or not. Sharing saves memory and keeps caches
   warm, and a launch that exits leaves the gateway running.
4. **It listens where the launcher looks.** It takes `--listen <addr>`
   and otherwise listens on loopback at its gateway package's
   `defaultPort` ([Appendix A](#describe)), where the stack's launcher looks.
   A server that runs each model in a process of its own SHOULD give
   those processes dynamically-assigned ports, to avoid port
   conflicts.
5. **Server state is per-stack.** Some servers default to writing
   models, cache, and configuration to the consumer's home directory.
   The gateway SHOULD write this data to a per-stack state directory
   outside the stack instead, since the stack is read-only. This state
   SHOULD NOT persist between runs of the gateway; what stays warm is
   what the running gateway holds, shared by every launch.

When launch looks for a model gateway
([Finding the endpoint](#finding-the-endpoint)), a launcher SHOULD
follow these steps. Step 1 comes before spec §7's **Read the layout**,
so a launch whose model gateway is not up stops before anything is
staged (ADR 0048). Step 2 happens in **Stage** and **Exec**.

1. **Find and check the endpoint**, as described in
   [Finding the endpoint](#finding-the-endpoint). Confirm that it is accepting
   requests, lists the models, and speaks a protocol the agent client
   speaks ([§1](#1-model-gateways-and-protocols)). When a remote
   endpoint does not answer the list, for example because it wants a
   credential, the agent client is offered the models the stack declares
   at its URL. A model gateway that lists no model stops the launch.
   When nothing answers, the launcher SHOULD refuse to launch, say that
   the model gateway is not up, and name the command that starts it,
   e.g. "the model gateway isn't up yet: run caveman-stack-gateway". If
   any other step fails, the launcher SHOULD refuse to launch and show
   the error to the consumer.
2. **Give the models to the agent client**, using the agent client's
   configuration (an environment variable, a generated file in the
   per-launch staging directory) to set the model. When there are
   multiple models in a stack, the `default` role is the one to start
   with, and every other role is set as [Model roles](#model-roles)
   says.

Because the gateway outlives any one launch, the launcher needs no
wrapper or watcher: the launcher of spec §7 still hands over to the
agent client and gets out of the way.

#### With a sandbox

When the agent client runs inside a sandbox:

1. The model gateway stays outside the sandbox. It is not the agent
   client or one of its children, and an inference server needs the
   accelerator, the memory, and the model files that a sandbox around
   the agent client has no reason to grant.
2. However the launcher hands a sandbox its options, it SHOULD add one
   key, `modelGateway`, saying where the gateway listens. It SHOULD add
   nothing more for the model: not the loopback interface as a whole,
   and not the gateway's other ports. The key names the host, the port,
   and whether the host is this machine's loopback
   ([Finding the endpoint](#finding-the-endpoint)):

   ```json
   {"modelGateway": {"host": "127.0.0.1", "loopback": true, "port": 9931}}
   ```

3. A sandbox SHOULD open what it can of that, and say on standard
   error what it cannot. Sandboxes differ: one can open a single
   loopback port, another only the whole loopback interface, and one
   that runs the agent client in a virtual machine cannot reach the
   host's loopback at all. For an externally-hosted endpoint, it is a
   host name and port, the kind of rule a proxying sandbox enforces.
4. The key is the launcher's. The launcher SHOULD refuse to launch
   when options it was given for the sandbox already set
   `modelGateway`, since they would point the sandbox somewhere other
   than where the agent client is pointed.

If
[Proposal 0001](https://github.com/agent-stacks/agent-stacks-spec/pull/4)
is adopted, `modelGateway` is one more key in what the stack implies,
the second input of its effective configuration. Nothing here depends on
it.

#### Finding the endpoint

Launch looks for a model gateway only when something names a model: a
model flag, a model variable (`AGENT_STACKS_MODEL_URL`,
`AGENT_STACKS_MODEL_PROTOCOLS`, `AGENT_STACKS_DEFAULT_MODEL`), the
stack's gateway package
(`AGENT_STACKS_GATEWAY`), or a `model.json` under
`share/agent-models/`. Otherwise it makes no request and the agent
client runs as it does today. `AGENT_STACKS_MODEL_ROLES` alone names
no model ([Model roles](#model-roles)).

It looks in these places, in this order. The first place that names an
endpoint wins; a later place is not merged into it:

1. **Flags.** `--model-url <url>` names the endpoint,
   `--model-api <protocol>` the protocol to use, and
   `--default-model <id>` the model to start with. For one-off runs
   and scripts.
2. **Environment.** An environment that runs a model gateway as a
   service sets these beside it, which makes this the main path:
   - `AGENT_STACKS_MODEL_URL` — the endpoint.
   - `AGENT_STACKS_MODEL_PROTOCOLS` — the protocols it speaks, as a
     comma-separated list, like `protocols` in a `model.json`'s
     `endpoint`.
   - `AGENT_STACKS_DEFAULT_MODEL` — the model to start with.
3. **The stack's models.** The `endpoint` of the first
   externally-hosted model under `share/agent-models/`, by directory
   name. A launch reaches one endpoint, so a model the stack declares
   at another URL, and every model the stack carries, is not offered,
   with a warning. Models served at
   different URLs reach one agent client through a router in front of
   them ([§1](#1-model-gateways-and-protocols)).
4. **The stack's gateway package**, named by `AGENT_STACKS_GATEWAY`.
   Launch runs its `describe` and uses loopback at its `defaultPort`
   ([Appendix A](#describe)). It never runs `bin/<stack>-gateway` to
   ask: that starts the gateway.

If Proposal 0007 is adopted, the model keys of the `stack.json` a launch
reads also name a model. Its `model-url`, `model-api` and
`default-model` sit between **Environment** and **The stack's models**,
as its §7 says (ADR 0075).

When none of these names an endpoint, launch stops and says how to
name one: `--model-url`, `AGENT_STACKS_MODEL_URL`, or, for a stack
that ships a gateway, the command that starts it.

Launch never scans local ports for a model gateway. A server that
answers on a well-known port may be the wrong one: another stack's
gateway, another version, an app the consumer forgot was running. The
gateway the stack ships, or the URL the consumer names, is the source of
truth.

A gateway is on this machine when its host is loopback: `localhost`
or a name under it, with or without a trailing dot, an address in
`127.0.0.0/8`, `::1`, or an IPv4-mapped address in `127.0.0.0/8`. An
unspecified address, as a server bound to every address prints it
(`0.0.0.0`, `::ffff:0.0.0.0`, `::`), is not loopback. The launcher SHOULD
NOT hand it on. It SHOULD rewrite the first two to `127.0.0.1` and `::` to
`::1` (ADR 0063) before it lists models, tests protocols, points
the agent client, or tells a sandbox. A sandbox told `0.0.0.0` would
take it for a remote host and open it on every port.

Every place can name several models, which a single model variable
could not. Every model the endpoint lists is offered to the agent
client; `--default-model`, `AGENT_STACKS_DEFAULT_MODEL` and a
`stack.json`'s `default-model` (Proposal 0007) choose the one to start
with, and win over the declared `default`. The declared `default` wins
over the `endpoint.model` of the first externally-hosted model the
stack declares at that URL (ADR 0077). With none
chosen and one model offered, launch starts the agent client on it.
With several, the launcher MAY ask on a terminal which one to start
with, for this launch only. Otherwise it SHOULD stop, naming how to
choose one (ADR 0077). The agent client's own picker offers the rest.

`--model-api` is singular on purpose. It means "use this one", where
the lists in the environment and in `model.json` say what the
endpoint can do and leave the choice to the matching in
[§1](#matching-protocols).

When a place names an endpoint but not its protocols, launch uses the
`endpoint.protocols` of the models the stack declares at that URL. Else
it uses the gateway package's `describe` when the endpoint came from it
(ADR 0048). Otherwise
launch does not know what the endpoint speaks: no model gateway
reports it, and `GET /v1/models` lists models, not APIs. When nothing
declares the protocols (no `--model-api`, no
`AGENT_STACKS_MODEL_PROTOCOLS`, no `endpoint.protocols`, no
`describe`):

1. For a loopback endpoint, the launcher MAY send a test request to the
   path of each protocol the agent client speaks ([§1](#protocol-names))
   and use the protocols that answer. The reference implementation sends
   `POST` with the body `{}`, which names no model, so nothing loads or
   runs; a `404` or `405` means the path is not served, and any other
   answer that it is.
2. For any other host, the launcher SHOULD NOT send test requests. It
   SHOULD stop and ask for the protocol, naming `--model-api` and
   `AGENT_STACKS_MODEL_PROTOCOLS`. A test request to a remote endpoint
   can be logged as an error or billed.

#### The context window

An agent client that does not know a model's context window guesses,
and a guess that is too large lets a conversation outgrow what the
server holds before the agent client compacts it. The launcher SHOULD hand
the agent client each model's window, from the first source that
knows it:

1. `config.contextLength` in the model's `model.json`, so a stack can
   pin it;
2. what the gateway reports, through its package's `status`
   ([Appendix A](#status)) or the fields of its `/v1/models` entry;
3. with neither, a default, with a warning naming the model. The
   reference implementation uses 32,768 tokens, what the small open-weight
   models agents run locally are trained for: too small a guess only
   compacts early.

The launcher SHOULD check each window it knows against what the agent
client needs to hold its own instructions and tools. A model below
that is not offered. A launcher MAY offer a model in a band above that
floor with a warning (ADR 0048). A default is not checked, since it is
a guess.

#### A gateway the user already runs

A gateway package's `describe`, `check`, and `status`
([Appendix A](#appendix-a-gateway-contract)) start nothing, so they work
against a server the consumer already runs, such as Ollama's app, as well as
against the stack's own gateway. Only `serve` starts a server.

### 7. Bindings

This section is informative. It shows how the declaration in
[§4](#4-declaration) is written in each binding, and how the
reference implementation points each agent client at the endpoint; it adds
no requirements.

As a Nix function argument:

```nix
mkAgentStack {
  name = "caveman-stack";
  harness = claude-code;
  plugins = [ agent-plugin-caveman ];
  models = [ agent-model-qwen-qwen3-8b-gguf-q4-k-m ];
  gateway = agent-gateway-llama-cpp;
}
```

The model's source lives in the model's package and the server in the
gateway package, and the stack expression only names them. With one
model, that model is also the default. With several, `modelRoles`
says which is which:

```nix
mkAgentStack {
  name = "caveman-stack";
  harness = claude-code;
  plugins = [ agent-plugin-caveman ];
  models = [
    agent-model-qwen-qwen3-8b-gguf-q8-0
    agent-model-qwen-qwen3-8b-gguf-q4-k-m
  ];
  gateway = agent-gateway-llama-cpp;
  modelRoles = {
    default = "qwen-qwen3-8b-gguf-q8-0";
    haiku = "qwen-qwen3-8b-gguf-q4-k-m";
  };
}
```

As an environment manifest, where a service runs the gateway:

```toml
[install]
claude-code.pkg-path = "claude-code"
caveman.pkg-path     = "agent-stacks/agent-plugin-caveman"
qwen3-8b.pkg-path    = "agent-stacks/agent-model-qwen-qwen3-8b-gguf-q4-k-m"
llama-cpp.pkg-path   = "agent-stacks/agent-gateway-llama-cpp"

[vars]
AGENT_STACKS_GATEWAY     = "agent-gateway-llama-cpp"
AGENT_STACKS_MODEL_ROLES = "default=qwen-qwen3-8b-gguf-q4-k-m"

[services.gateway]
command = "agent-gateway-llama-cpp serve"
```

`mkAgentStack`'s launcher exports `AGENT_STACKS_MODEL_ROLES` from
`modelRoles`; a manifest sets it in `[vars]`
([Model roles](#model-roles)).

An externally-hosted model is installed the same way, from a package
holding only its `model.json`. That is how an organization can
publish the endpoints its stacks use.

#### Agent clients in the reference implementation

Non-normative. How the reference implementation hands each agent client the
gateway, in the agent client's own terms
([§1](#matching-protocols)):

| Agent client | Protocol launch uses | How it is pointed at the gateway |
| --- | --- | --- |
| Claude Code | `anthropic-messages` | `ANTHROPIC_BASE_URL` and a placeholder token, in its environment and its `--settings` file; every role variable set ([Model roles](#model-roles)); the context window, an output limit of a quarter of the smallest role's window, at most 32,000 and at least 4,096, and auto-compaction on |
| opencode | `openai-chat-completions` or `anthropic-messages` | a provider in its inline configuration, listing every model with its window |
| opencode 2.x | `openai-chat-completions`, `anthropic-messages` or `open-responses` | `providers` and `model` in its inline configuration, with `--standalone` |
| Codex | `open-responses` | `-c` overrides naming a provider, and a catalog of the models offered |
| Codex desktop app | `open-responses` | its own `config.toml` |
| pi | `openai-chat-completions` | a provider an extension registers |
| Claude desktop app | — | cannot be pointed; refused or warned ([§1](#matching-protocols)) |

A session manager that starts Claude Code sessions of its own, such as
agent-deck, is handed the same values in a file each session sources.
The file sets `AGENT_STACKS_DEFAULT_MODEL` to the model the manager
starts with, so no session asks again. When the gateway cannot be used,
the reference implementation warns and starts the manager without it, since
the manager talks to no gateway itself (ADR 0062, ADR 0077).

### 8. Other changes to the specification

- §5.1 gains the layout in [§2](#2-layout): `share/agent-models/`,
  one directory per model, and `bin/<stack-name>-gateway`.
- §6.1 gains the fields `models`, `gateway` and `modelRoles`
  ([§4](#4-declaration)).
- §6.4 gains the amendment in [Model roles](#model-roles): a
  declaration MAY say which model the agent client uses for each of
  its roles.
- §11.3's first sentence becomes "A stack today carries plugins,
  runtimes and models." Its **Secrets** item stays open
  (open question 1).
- Appendix A gains these lines: "installs models at
  `share/agent-models/<model-name>/`, each with a `model.json`",
  "pins every carried model's files by digest", and "never starts a
  model gateway at launch".

## Considered alternatives

- **A model as one more kind of plugin.** A plugin is something the
  agent client loads; a model is served by a separate process the
  agent client reaches over HTTP, and brings its own build concerns:
  size, digests, formats, the hardware it runs on. Models get their own
  directory, `share/agent-models/`, beside `share/agent-plugins/`.
- **The launcher starts and stops the gateway.** An earlier draft had
  the launcher start, share and stop the inference servers itself. It
  is more convenient for one person on one machine, but it needs a
  watcher that outlives the agent client, which amends spec §7, and it
  ties a gateway that holds gigabytes of model in memory to one launch.
  The consumer or a service manager runs it instead
  ([§5](#5-deployment-patterns)).
- **The gateway runs inside the sandbox.** An earlier draft ran the
  inference servers under the stack's sandbox. An inference server
  needs the accelerator, the memory and the model files, which a
  sandbox around the agent client has no reason to grant, and one
  gateway is shared by every launch. The gateway stays outside, and
  the sandbox is told where it listens
  ([With a sandbox](#with-a-sandbox), ADR 0061).
- **Probing well-known local ports.** Launch could look for a gateway
  on the ports inference servers default to. A server that answers
  there may be the wrong one, so launch never scans
  ([Finding the endpoint](#finding-the-endpoint)).
- **Choosing the gateway by format.** A builder could pick the
  inference server from a model's format. Several servers load one
  format (GGUF runs on llama.cpp and Ollama), and the right one depends
  on the platform, so the stack names its gateway.
- **The builder runs the gateway's `check`.** An earlier draft had the
  builder run `check` on every carried model. The format and platform
  are known from what the packages declare, before anything is built,
  which fails sooner; what else `check` sees, such as the host's
  memory, belongs to the machine that serves the model
  ([§3](#3-build)).
- **`serve` and `check` per model.** An earlier draft gave each model
  its own commands. A gateway serves every model at one endpoint
  ([§1](#1-model-gateways-and-protocols)), so the commands belong to
  the gateway package, one per inference server, as the reference
  implementation wraps each sandbox in a package of its own.
- **A separate `endpoint.json`.** An externally-hosted model was first
  described by its own file. Folding it into `model.json` as `endpoint`
  gives local and remote models one schema, and lets a remote model
  carry its context window and capabilities.

## Rollout

The reference implementation (Appendix B) is the first slice:

1. macOS on Apple Silicon, with a llama.cpp gateway for GGUF and an
   oMLX gateway for MLX.
2. Claude Code first, then opencode, Codex and pi.
3. Models carried, packaged from Hugging Face by an importer, and
   borrowed from the consumer's Hugging Face cache.
4. Sandboxes told where the gateway listens.

A carried model of several gigabytes needs a package store that takes
files that large; until one does, borrowing is how most models are
tried. After the first slice: Linux with NVIDIA accelerators, an
Ollama gateway, secrets for externally-hosted
endpoints (Proposal 0009), and a router a stack can name.

## Open questions

1. **Secrets.** A `model.json`'s `endpoint` holds no credential, so an
   externally-hosted endpoint that requires one has no way to receive
   it. The reference implementation hands the agent client a placeholder
   token. Proposal 0009, secrets in agent stacks, is where this belongs;
   how a model's endpoint names its secret follows from it.
2. **`model.json` and the efforts it borrows from.** [§2](#modeljson)
   specifies `model.json`, and the reference gateway packages feed
   their servers from it with links alone. What stays open is how it
   tracks three efforts it borrows from:
   - CNCF ModelPack
     [PR #202](https://github.com/modelpack/model-spec/pull/202), a
     typed `config`, which may give `quantization` and `capabilities`
     shapes of their own.
   - CNCF ModelPack
     [PR #240](https://github.com/modelpack/model-spec/pull/240), state
     artifacts.
   - Ollama's per-runner manifest list, which records which of its
     runners loads which files: prior art for the `ollama` layout and
     for choosing a gateway by format.

   When these land, should `model.json` follow them under a new
   `schemaVersion`, or keep its own shapes and map between them?
3. **Naming a borrowed model.** A borrowed model's ID is whatever its
   model gateway lists, and launch takes it verbatim
   ([§4](#a-model-is-carried-or-it-is-borrowed)). Gateways list them
   differently: llama.cpp as `<owner>/<repo>:<QUANT>`, oMLX as
   `<owner>--<repo>`. A `modelRoles` entry that names a borrowed model
   so works on one gateway and not the other, and a declaration by
   repository does not say which ID to expect. Should gateways list
   borrowed models in one form, or should the declaration carry the ID
   per gateway?
4. **Serving parameters per model.** `serve` takes one set of server
   arguments for all the models it serves, but a context length or an
   offload setting is often per model, and the hardware decides it as
   much as the model does. Does that belong in `model.json`, in the
   gateway's own per-model configuration (such as a llama.cpp preset
   file), or in the stack?
5. **A model per platform.** A stack meant to run everywhere can
   carry a different model and gateway on each platform: MLX on oMLX
   on a Mac, GGUF on llama.cpp elsewhere. The reference stack does this
   in its build expression. Should the declaration say so, so that
   `modelRoles` can name the model by role rather than by platform?

## Appendix A: Gateway contract

This appendix is non-normative. It is the reference contract for
gateway packages: what the reference packages implement, so that a
builder, a launcher and other tools can drive any inference server
the same way. Reaching a gateway needs only what
[§1](#what-a-model-gateway-does-for-launch) lists. The `gateway`
field ([§4](#4-declaration)), `bin/<stack-name>-gateway`
([§3](#3-build)) and the fourth place of
[Finding the endpoint](#finding-the-endpoint) assume a package with
this appendix's `describe` and `serve`.

A model gateway is wrapped for agent stacks by a package named
`agent-gateway-<name>`, one per inference server:
`agent-gateway-llama-cpp`, `agent-gateway-omlx`,
`agent-gateway-ollama`. The server itself is untouched; the package
gives a builder, a launcher, and other tools one small interface
instead of each server's own endpoints and flags. A new inference
server is a new package, not a new launcher.

One package per inference server, behind one contract, follows the
reference implementation's `agent-sandbox-*` packages, one per
sandbox.

1. A gateway package SHOULD provide one executable,
   `bin/agent-gateway-<name>`, with the four commands below.
2. It SHOULD pin the version of the server it wraps and carry the
   server in its dependency set.
3. It SHOULD run a contract test in its own build that exercises every
   command against the server it pins, as the `agent-sandbox-*`
   packages do.
4. It SHOULD stay thin. Anything the contract does not name is the
   server's own configuration, and `serve` passes it through.

Each command writes its result to standard output and everything else,
including the server's logs, to standard error.

### `describe`

```sh
agent-gateway-<name> describe
```

Writes one JSON object, the gateway's profile, and starts nothing:

```json
{
  "formats": ["gguf"],
  "platforms": ["aarch64-darwin", "x86_64-linux", "aarch64-linux"],
  "version": "<pinned server version>",
  "protocols": ["anthropic-messages", "openai-chat-completions",
                "open-responses"],
  "defaultPort": 9931
}
```

- `formats` — the model file formats its inference server loads.
- `platforms` — the platforms the server runs on.
- `version` — the version of the server the package pins.
- `protocols` — the protocols
  ([§1](#1-model-gateways-and-protocols)) the server speaks. This is
  how launch learns what a gateway it knows speaks.
- `defaultPort` — where `serve` listens when not told otherwise. It is
  the server's own default, so it differs between gateways:
  `agent-gateway-llama-cpp` uses llama.cpp's 9931, and
  `agent-gateway-omlx` oMLX's 8000. Nothing in this proposal assumes
  one port for every gateway.

A gateway package MAY add fields of its own to the profile, such as
`agent-gateway-omlx`'s `minimumMacOS`, the oldest macOS its server
runs on. A launcher or builder ignores fields it does not know, so that a
field added later does not break an older launcher or builder.

### `check`

```sh
agent-gateway-<name> check <model.json>…
```

Each argument is a model's `model.json` ([§2](#modeljson)), or the
model's directory. For each model, `check` writes one line, without
loading anything:

- `<id> ok` when this gateway can serve the model on this host.
- `<id> skip <code> <message>` when it cannot.

`<id>` is the model's `id` ([§2](#id)), the name `serve` lists it by.
When the `model.json` cannot be read or its `id` is unusable, the line
names the model's directory instead, with the code `model-json`.

`check` exits 0 once it has written a line for every argument, whether
those lines say `ok` or `skip`. A skip is an answer, not a failure:
what it means is the caller's to decide; `serve` only warns. `check` exits
non-zero only when it cannot check at all, such as when it is called
with no arguments.

It checks what can be known before a load: that the model has files
or an endpoint and not both, the model files' format and platform
against `describe`, whether the gateway can hand the files to its
server as they are laid out, that `entry` and every file in `files[]`
exist, and their size against the host's memory. Whether the server
supports the model's architecture or quantization only shows when it
loads the model. A model with an endpoint is always skipped: it never
reaches a local server.

For the size check, `check` SHOULD compare the sum of the `size` of
the model's `weights` files with the memory the machine's accelerator
can use, not with a flat share of its RAM. On macOS that is Metal's
recommended working set (`recommendedMaxWorkingSetSize`), about 80 %
of memory on a 64 GiB Mac. A model that does not fit is skipped with
the code `memory`.

### `serve`

```sh
agent-gateway-<name> serve [--listen <addr>] [<models dir>…] \
  [-- <server args>]
```

`serve`:

- prepares what its server takes from the models in each
  `<models dir>`, using links only and never copying model files, and
  skips with a warning every model `check` would skip. When two
  directories hold a model with the same `id`, the first one named
  wins and the other is skipped with a warning. Borrowed models in the
  Hugging Face cache are served as the server serves them today, under
  the IDs it gives them. `serve` SHOULD log which cache it reads.
- with no `<models dir>`, serves the directories in
  `AGENT_STACKS_MODELS_DIR`, a colon-separated list like `PATH`, and
  without that the `share/agent-models/` of the environment it runs
  in. A service in an environment can then run `serve` with no arguments.
- starts the server, listening at `<addr>` or at
  `127.0.0.1:<defaultPort>`, and passes `<server args>` to it
  unchanged.
- serves every model it kept at that one endpoint, as
  [§1](#1-model-gateways-and-protocols) asks, and stays in the
  foreground until it receives `SIGTERM`, which it passes on to the
  server. Each model is listed and requested by its `model.json`'s
  `id`.
- writes exactly one line to standard output: `ready` once the server
  is accepting requests, or `error <code> <message>` if it cannot
  serve at all, after which it exits non-zero.
- on `SIGHUP`, once ready, SHOULD read its model directories again and
  have the running server pick up the models added and drop the ones
  removed, without a restart. When the reload fails, it warns and
  keeps serving what it served before.

Reloading is a SHOULD because the gateway is shared
([§6](#6-launch)): installing a model package into an environment
changes the directory a long-running `serve` reads, and a restart to
see it would drop every launch's loaded models and requests in flight.
Both llama.cpp's router mode and oMLX can re-read their models without
restarting, so the first two packages do it; a server that cannot
gets a restart from its service manager instead.

A stack's `bin/<stack-name>-gateway` is its gateway's `serve`, pointed
at the stack's own `share/agent-models/`, passing every other argument
to `serve` ([§3](#3-build)). In an environment, a service
runs `serve` instead.

For llama.cpp, the core of `serve` might look like this: a directory
of links to each GGUF file, and `llama-server` in router mode over it.

```sh
for m in "$@"; do link_gguf "$m" "$state/models"; done
llama-server --models-dir "$state/models" \
  --host "$host" --port "$port" "${server_args[@]}" >&2 &
```

### `status`

```sh
agent-gateway-<name> status --url <url>
```

Asks a running gateway at `<url>` what it serves, and writes one JSON
object in the same shape for every server:

```json
{
  "models": [
    { "id": "qwen-qwen3-8b-gguf-q4-k-m", "loaded": true,
      "contextLength": 32768 }
  ]
}
```

Each server reports a model's context window in a different place
(the last row of the table in
[Appendix B](#appendix-b-reference-implementation)). Each gateway
package knows where its own server reports it, so a caller of
`status` does not need to.

`contextLength` SHOULD be:

- for a loaded model, the window the server actually runs it with,
  which a server argument such as llama.cpp's `-c` can make smaller
  than the model was trained for;
- for a model not loaded, the context the model was trained for, or
  the window the server will enforce when it loads the model, when the
  server already knows it;
- `null` when the server reports neither.

So the value can change when a model loads, and a caller that needs
the window a request will get asks again after loading it.

For a borrowed model ([§4](#4-declaration)), `status` MAY add `path`,
where the server found it, such as its directory in the Hugging Face
cache. It is the one place launch can learn that from: the ID a
gateway lists does not always name the repository, and never the
cache.

### Codes

`check` and `serve` share one set of codes:

| Code | Meaning |
| --- | --- |
| `address` | the address cannot be listened on |
| `model-json` | the `model.json` is missing, cannot be read, or breaks [§2](#modeljson): an unusable `id`, or both files and an endpoint |
| `format` | the server does not load the model files' format |
| `platform` | the server does not run on this platform |
| `layout` | the gateway cannot hand files in the model's `layout` to its server |
| `weights` | the model files are missing, do not match `files[]`, or are not what `entry` and `format` say |
| `memory` | the host does not have enough memory |
| `host` | the host doesn't meet some other requirement: an accelerator, a driver, an operating system version |
| `endpoint` | the model has an endpoint, and is not served locally |
| `other` | catch-all for errors no other code names |

`layout` is about the gateway, not the model: the same files may be
served by a gateway that takes that layout, and a gateway that learns
it needs no new model. `weights` is about the files themselves. A
gateway SHOULD use the most specific code that applies and keep
`other` for what none of them names, so that a caller can act on the code
alone.

## Appendix B: Reference implementation

This appendix is non-normative. It records what was built to check
this proposal, and what running it showed.

- **The launcher** (the `agent-stacks` command-line tool, not yet
  public) finds the endpoint as [§6](#6-launch) says, matches
  protocols, hands each agent client the gateway as
  [§7](#agent-clients-in-the-reference-implementation) lists, runs model
  roles, tells a sandbox where the gateway listens, and checks model
  directories and gateway packages. Its importer writes a model package
  from a Hugging Face repository, pinned to a commit and every file's
  digest.
- **The packages**, in
  [agent-stacks/agent-pkgs][agent-pkgs-228]:
  a model builder that writes `model.json` from the files at build
  time, gateway packages for llama.cpp and oMLX following Appendix A,
  a stack builder that links models and wraps its gateway's `serve`,
  sandbox packages that read `modelGateway`, and a demo stack, Claude
  Code on Qwen3 8B, that runs with one command.

What it showed:

- llama.cpp and oMLX serve every model at one endpoint and
  load a model when a request names it, so one gateway serves a whole
  stack.
- An agent client that is not handed a model's context window assumes
  the window of its vendor's own models, many times larger, and lets a
  conversation outgrow what a local server holds. Handing the window
  over ([§6](#the-context-window)) keeps it within bounds.
- Sandboxes differ in what they can open for a gateway on loopback:

| Sandbox | Gateway on loopback | Remote gateway |
| --- | --- | --- |
| none | nothing to open | nothing to open |
| nono | that one port | the host |
| srt on macOS | all of loopback, said | the host |
| srt on Linux | out of reach, said | the host |
| a virtual machine (Apple's `container`) | out of reach, said | the host name |
| Kubernetes | out of reach, said | nothing to open |

### Model gateways that do what launch needs

This table grows with each model gateway tested.
llama.cpp and oMLX are run by the reference gateway packages; Ollama
was read from its source at the commit named, in November 2026.

| | llama.cpp `llama-server` | oMLX | Ollama |
| --- | --- | --- | --- |
| Source read | ggml-org/llama.cpp `6d54465e` | jundot/omlx `633d6cf6` | ollama/ollama `8ae8acb8` |
| `anthropic-messages` | yes | yes | yes |
| `openai-chat-completions` | yes | yes | yes |
| `open-responses` | yes | yes | yes |
| Every model at one endpoint | in router mode, started without `-m` | yes | yes |
| `GET /v1/models` lists models not loaded | yes | yes | yes |
| Loads the model a request names | yes, unless `--no-models-autoload` | yes, evicting the least recently used | yes |
| Default port | 9931 | 8000 | 11434 |
| Reports context window at | `/props` | `/v1/models/status` | `/api/ps` |

The last row is why a gateway package's `status` exists
([Appendix A](#status)): each server reports the window somewhere
else.

On the agent client side, Claude Code speaks `anthropic-messages`.
Codex speaks only `open-responses`. opencode and pi speak
`openai-chat-completions` and `anthropic-messages`. A
gateway that speaks only `openai-chat-completions`, such as
`mlx_lm.server`, needs a router in front for Claude Code or Codex.

[openai-list]: https://platform.openai.com/docs/api-reference/models/list
[hf-cache]: https://huggingface.co/docs/huggingface_hub/guides/manage-cache
[agent-pkgs-228]: https://github.com/agent-stacks/agent-pkgs/pull/228
