# Security Policy

`stacks` is a documentation and schema-reference repository. It contains no
executable application code, no credentials, and performs no network calls itself.

## Scope

Security issues in the modules referenced by a stack's manifest (e.g.
`open201miles/201miles-stack`, `open201miles/agent-ops-stack`) should be reported to those
repositories directly, not here.

## Reporting a Vulnerability

If you find an issue specific to this repository (e.g. a broken/malicious link in the
catalog, or an error in the manifest schema documentation that could mislead an
installer into unsafe behavior), please report it responsibly:

1. **GitHub Private Security Advisory (Preferred):** [Submit an Advisory](https://github.com/open201miles/stacks/security/advisories/new)
2. **Detail-free fallback** (if private reporting is not enabled for this repository): open a [detail-free security contact request](https://github.com/open201miles/stacks/issues/new?title=Security%20contact%20request) containing only the words `"Security contact request"` — never put vulnerability details, logs, paths, or exploit steps into a public issue. A maintainer will then arrange a private channel.
3. There is currently no monitored security mailbox; please do not report by e-mail.
