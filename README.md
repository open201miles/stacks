<img src="assets/stacks-umbrella-banner.png" alt="ellmos-ai stacks" width="100%">

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Ecosystem: ellmos-ai](https://img.shields.io/badge/Ecosystem-ellmos--ai-purple.svg)](https://github.com/ellmos-ai)
[![llms.txt](https://img.shields.io/badge/llms.txt-verified-green.svg)](llms.txt)

# ellmos-ai stacks

**🇩🇪 [Deutsche Version](README_de.md)**

> [!NOTE]
> `open201miles/stacks` serves as the central schema specification and catalog index for all manifest-driven AI agent stacks within the [ellmos-ai](https://github.com/ellmos-ai) ecosystem. For machine-readable context, see [`llms.txt`](llms.txt) or [`docs/manifest-schema.md`](docs/manifest-schema.md).

The catalog and composition-principle overview for every **stack** in the
[ellmos-ai](https://github.com/ellmos-ai) ecosystem.

> [!TIP]
> **⚡ Try it in the browser:** the [stack composer](https://ellmos-ai.github.io/stack-composer.html) assembles a stack from public modules with live composition-rule checks and `stack.v2.json` export — and the [module circuit map](https://ellmos-ai.github.io) shows what all those modules do.

Machine-readable context for LLMs and agentic coding tools: [`llms.txt`](llms.txt).

A stack describes a group of modules and their intended roles. Each repository
documents how to use that description. Check the manifest's `schema` field before
selecting a tool. This catalog covers two active formats.

## Search and disambiguation

Use **`open201miles/stacks`** or **ellmos-ai stack catalog** when looking for this
repository. It is an ecosystem catalog and manifest-schema reference for AI-agent
stacks; it is not the Stacks Bitcoin blockchain, a generic cloud or web-development
stack, or a hosted LLM platform. The catalog's actionable entry points are the stack
repositories it links, especially [`open201miles/agent-ops-stack`](https://github.com/open201miles/agent-ops-stack).

## Architecture & Ecosystem Composition

```mermaid
graph TD
    Catalog["open201miles/stacks (Catalog & Schema)"] --> ManifestSpec["Manifest guide (v1 and v2)"]
    Catalog --> Stack1["ellmos-stack (Research & Knowledge Automation)"]
    Catalog --> Stack2["agent-ops-stack (manifest-based Git fetch blueprint)"]
    
    Stack1 --> M1["USMC / GARDENER / task-master / KnowledgeDigest"]
    Stack2 --> M2["Manifest-listed modules"]
```

## Start here

| If you need... | Start with |
|----------------|------------|
| A list of every stack and what it's for | [Catalog](#catalog) below |
| To understand what a "stack" is and why manifests, not code copies | [What is a stack](#what-is-a-stack) below |
| The v1 fields and how to identify v2 | [`docs/manifest-schema.md`](docs/manifest-schema.md) |
| A worked example of a manifest + installer | [`open201miles/agent-ops-stack`](https://github.com/open201miles/agent-ops-stack) |

## Catalog

| Stack | Focus | Status | Repository |
|-------|-------|--------|-------------|
| **ellmos-stack** | Self-hosted AI research & knowledge automation (curated and organic memory, tasks and knowledge search) | Active | [open201miles/201miles-stack](https://github.com/open201miles/201miles-stack) |
| **agent-ops-stack** | Manifest-based Git fetch blueprint for local CLI-agent tools; installer clones listed modules and reports declared wiring labels; setup follows each module's instructions | Active | [open201miles/agent-ops-stack](https://github.com/open201miles/agent-ops-stack) |
| ellmos-research-stack | Academic research & literature: PubMed/arXiv pipelines, bibliography tools, citation networks | Planned | — |
| ellmos-dev-stack | Software development & DevOps: code analysis, CI/CD integration, repo monitoring | Planned | — |
| ellmos-media-stack | Content creation & media: transcription, summarization, media processing pipelines | Planned | — |

The `ellmos-stack` row and the planned research/dev/media specializations originate
from the **Stack Family** table in
[open201miles/201miles-stack](https://github.com/open201miles/201miles-stack#stack-family); this
catalog is the intended long-term single source for that family. `agent-ops-stack` is a
second, independent family with its own manifest, separate from the original `ellmos-stack` family table.

## What is a stack

Check the schema and follow the setup instructions for that repository.

| Manifest | What it describes | Next step |
|---|---|---|
| [agent-ops.manifest.json](https://github.com/open201miles/agent-ops-stack/blob/main/agent-ops.manifest.json) · `ellmos-stack-manifest-v1` | Git sources under `modules`, plus declared `provides` and `consumes` labels | Review every listed source. The fetch script clones repositories and prints the labels. Configure each module separately. |
| [stack.v2.json](https://github.com/open201miles/201miles-stack/blob/master/stack.v2.json) · `ellmos.stack.v2` | `components` and `required_roles`, with runtimes and services listed under `external_components` | Follow the stack README and its Linux Docker Compose release checks. Treat the role list as a description of the intended composition. |

To install **mile201**, use the [marker recipe](https://github.com/open201miles/201miles-bundles#run-the-marker-composition-from-public-sources)
and the [adaptive installer](https://github.com/open201miles/201miles-adaptive-installer). The recipe binds specific source revisions and a GUI release.
For the v1 fields and examples, see the [manifest guide](docs/manifest-schema.md).

## Adding a new stack to this catalog

1. Publish the manifest, its schema version and instructions for checking the result in the stack repository.
2. Add the stack and its status to the [catalog](#catalog), its German counterpart and [llms.txt](llms.txt).
3. Identify the steps that fetch sources, install dependencies, configure modules and start services.

## License

MIT

---

## Haftung / Liability

Dieses Projekt ist eine **unentgeltliche Open-Source-Schenkung** im Sinne der §§ 516 ff. BGB. Die Haftung des Urhebers ist gemäß **§ 521 BGB** auf **Vorsatz und grobe Fahrlässigkeit** beschränkt.
