# The `ellmos-stack-manifest-v1` schema

Read the top-level `schema` value first. This field reference covers
[`agent-ops.manifest.json`](https://github.com/open201miles/agent-ops-stack/blob/main/agent-ops.manifest.json).
Its `ellmos-stack-manifest-v1` records Git sources under `modules`. The current
agent-ops fetch script clones the listed repositories and prints the declared
labels. Each module has its own setup instructions.

[`stack.v2.json`](https://github.com/open201miles/201miles-stack/blob/master/stack.v2.json)
uses `ellmos.stack.v2`. It lists `components`, `required_roles` and
`external_components`. Follow that project's README and release gate for the
deployment steps. A v1 reader must stop if it does not recognize the schema.

## Shape

```json
{
  "schema": "ellmos-stack-manifest-v1",
  "name": "example-stack",
  "description": "One sentence describing what this stack is for.",
  "modules": [
    {
      "name": "module-name",
      "source": { "type": "github", "repo": "org/repo", "ref": "main" },
      "kind": "coordination",
      "enabled": true,
      "boundaries": {
        "net": "none",
        "paths": ["./"],
        "tools": []
      },
      "wiring": {
        "provides": ["capability-name"],
        "consumes": ["capability-name"]
      }
    }
  ]
}
```

## Field reference

| Field | Meaning |
|---|---|
| `schema` | Version tag for the manifest shape itself, so tooling can detect breaking changes. |
| `name` | Short stack identifier, matches the repo name by convention. |
| `description` | One sentence, human-readable. |
| `modules[].name` | Short module identifier, used in `wiring` references. |
| `modules[].source` | Where to fetch the module from. Currently `type: "github"` (repo + ref); other source types (`local`, `ollama`, package registries) are used by private/derived manifests but not required here. For a third-party module, an installation lock must resolve `ref` to an immutable commit SHA; a moving branch alone is not an admissible installed state. |
| `modules[].kind` | Category for grouping. The agent-ops manifest uses `coordination`, `sync`, `decision`, `skills`, `mcp` and `routing`. Other examples include `core`, `infra`, `installer`, `comm` and `deploy`. |
| `modules[].enabled` | Optional description of intent. The current agent-ops fetch script enumerates all listed modules and ignores this field. Omit a source from its input if it must remain unfetched. |
| `modules[].boundaries` | Declares what the module is allowed to touch: network reach (`net`), filesystem paths it needs, and any tool-name prefixes it exposes (e.g. an MCP server's tool namespace). Documentation, not sandboxing — the installer does not enforce it. |
| `modules[].wiring.provides` | Capability names this module offers to the rest of the stack. |
| `modules[].wiring.consumes` | Capability names this module expects another module in the same stack to provide. |

## Why `provides` / `consumes` instead of hard dependencies

Capabilities are named abstractly (`"memory"`, `"ticket-routing"`, `"control-plane"`, …)
rather than pointing at a specific module by name. That lets a stack swap one module for
another that offers the same capability (e.g. two different memory backends) without
touching every module that consumes it. Check the actual configuration and exercise
the connection after setup. Matching labels alone only show the intended relationship.

## Using this schema for your own stack

1. Pick a `name` and write one `description` sentence.
2. List every module as a `source` reference (a real, publicly cloneable repo — no
   local-only paths in a published manifest).
3. Fill in `wiring` honestly: only declare `provides` capabilities the module actually
   implements, and only declare `consumes` capabilities the module actually needs at
   runtime.
4. Add the stack to the catalog table in the root [`README.md`](../README.md).

See [`open201miles/agent-ops-stack`](https://github.com/open201miles/agent-ops-stack) for a
worked example (`agent-ops.manifest.json` + a small installer that reads it).

## Third-party modules

Schema v1 can describe where a module comes from, but it cannot yet carry the
complete admission and removal evidence required for third-party code. Do not
interpret a v1 manifest entry as a trust decision. Until the backward-compatible
extension in [`KONZEPT.md`](../KONZEPT.md) is implemented, third-party entries stay
outside the fetcher's input or in quarantine and must have a separate, explicit adoption record.
