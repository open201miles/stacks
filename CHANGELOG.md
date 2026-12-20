# Changelog

## Unreleased

- **Phase 5 Stage 2 Ecosystem Naming & Pages Alignment (2026-12-20)**: Updated visible branding, badges, catalog headings (`201miles-stack`), organization onboarding links (`open201miles` / `mile201`), and interactive browser links (`https://open201miles.github.io/stack-composer.html` and `https://open201miles.github.io`) across `README.md`, `README_de.md`, `llms.txt`, and `KONZEPT.md`, while preserving the backward-compatible `ellmos-stack-manifest-v1` schema identifier and existing banner assets.
- **Security Policy & Multi-Host `.gitignore` Hardening (2026-12-20)**: Updated `SECURITY.md` to use GitHub Private Security Advisories with a detail-free fallback instead of public vulnerability issues, and certified multi-host cloud-sync conflict-copy and `LOCK*.txt` exclusions in `.gitignore`.
- Integrated the official ellmos-ai umbrella banner (`assets/stacks-umbrella-banner.png`) into `README.md` and `README_de.md` as central repository visual recognition header (Ref T-20260801-13).
- Named cross-machine sync in the `agent-ops-stack` catalog entry (README EN/DE,
  `llms.txt`). That stack gained `sync-master` as a seventh module on 2026-07-23;
  the catalog still described the six-module capability set.
- Clarified the canonical `ellmos-ai/stacks` search context and its distinction from
  the Stacks Bitcoin blockchain, generic cloud stacks, and hosted LLM platforms.
- Refreshed crawler context and banner accessibility metadata.

## 1.0.2 (2026-07-26)

- Enhanced repository discoverability and visual design (Path B audit).
- Added Shields.io badges (License, Ecosystem, llms.txt) and GFM AI callout notes to `README.md` and `README_de.md`.
- Added Mermaid system architecture diagram illustrating catalog & manifest schema composition.
- Refreshed `llms.txt` verification timestamp to 2026-07-26.

## 1.0.1 (2026-07-13)

- Clarified that `agent-ops-stack` is an independent stack family, while
  `ellmos-stack` and the planned research/dev/media stacks share the original
  stack-family lineage.
- Added the public `modules[].kind` labels to the manifest schema reference and
  refreshed `llms.txt`.

## 1.0.0 (2026-07-04)

- Initial release: stack catalog (`ellmos-stack`, `agent-ops-stack`, plus planned
  `ellmos-research-stack` / `ellmos-dev-stack` / `ellmos-media-stack`), the
  `ellmos-stack-manifest-v1` schema reference (`docs/manifest-schema.md`), and the
  "what is a stack" composition-principle documentation.
