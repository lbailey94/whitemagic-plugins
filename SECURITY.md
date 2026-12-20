# Security Policy

## Scope

`whitemagic-plugins` packages editor, CLI, and agent-runtime adapters for
WhiteMagic (`whitemagic-mcp`). Security-relevant classes include:

- **Adapter & manifest integrity**: pinned `whitemagic-mcp` versions, config
  templates, and tool/permission declarations across Antigravity, Codex,
  Cursor, Gemini CLI, VS Code, and ClawHub adapters.
- **Secret & environment hygiene**: no static credentials, unsafe shell
  interpolation, or unrequested permission escalation in generated configs or
  install scripts.
- **Supply chain**: npm publishing via OIDC Trusted Publishing and pinned
  GitHub Actions workflows (including `release-sync.yml` PR automation).

## Reporting a Vulnerability

Please report suspected vulnerabilities privately. **Do NOT file a public issue.**

1. GitHub Security Advisory (preferred):
   https://github.com/lbailey94/whitemagic-plugins/security/advisories/new
2. Email: `security@whitemagic.dev`

Include affected adapter/version, reproduction steps, potential impact, and a
minimal proof of concept if available.

## Response SLA

- **Acknowledgment:** within 48 hours.
- **Detailed assessment:** within 7 days.
- **Remediation:** coordinated patch release via OIDC Trusted Publishing and
  advisory publication after fix availability.

## Supported Versions

Only the latest release on npm receives security fixes. Older versions are
archival.
