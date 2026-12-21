# WhiteMagic plugins

[![whitemagic.agent](https://dmv.agentcommunity.org/badge?id=UNIT-FA2-46DL)](https://dmv.agentcommunity.org/c/UNIT-FA2-46DL/whitemagic)

Multi-client plugin marketplace, editor/agent adapters, and free offline
Continuity Receipt verifier for [WhiteMagic](https://whitemagic.dev) — a
local-first memory and session continuity layer for AI coding agents. The MCP
server runs a local Rust binary and keeps its memory store on your device.

## What's included

- **Client adapters (`plugins/` & `clawhub/`):** Antigravity, Cursor, Codex CLI,
  Gemini CLI, VS Code / GitHub Copilot, OpenClaw (ClawHub), and an optional
  Claude Code plugin compatibility bundle (`plugins/whitemagic`).
- **Offline verification & Crystals MCP (`bin/`):** free, local stdio MCP servers
  and CLI verifier — no account, no network, no telemetry.

## Clients

| Client | Adapter | Install |
| :--- | :--- | :--- |
| Antigravity | `plugins/antigravity` (plugin: `mcp_config.json` + skill) | copy to `~/.gemini/config/plugins/whitemagic` |
| Cursor | `plugins/cursor` (Cursor plugin: `mcp.json` + rule + skill) | manual `.cursor/mcp.json` today; marketplace submission pending |
| Codex CLI | `plugins/codex` (`config.toml` + recall skill) | append the config snippet; copy/install the skill |
| Gemini CLI | `plugins/gemini` (extension: mcp + `GEMINI.md` + skill) | `gemini extensions link ./plugins/gemini` |
| VS Code / GitHub Copilot | `plugins/vscode` (`mcp.json` + agent skill) | copy to `.vscode/mcp.json` + `.github/skills/` |
| OpenClaw | `clawhub/whitemagic` | see the ClawHub section below |
| Claude Code *(compatibility)* | `plugins/whitemagic` | `/plugin marketplace add lbailey94/whitemagic-plugins` |

## Install

For Gen 3 adapters, install Node.js 18+ and make sure `npx` is on PATH. The
first launch downloads the pinned WhiteMagic binary (these plugin manifests
currently pin `11.2.1`; latest upstream WhiteMagic release is
[`v11.3.0`](https://github.com/lbailey94/whitemagic/releases/tag/v11.3.0)).
Native builds support Linux x86-64/ARM64 with glibc 2.39+ and Apple Silicon
macOS. On Linux, check `getconf GNU_LIBC_VERSION` first. For Windows or Intel
macOS, use the [Gen 2 fallback](#windows-x86_64--intel-macos-x86_64-fallback-gen2-934).

### Cursor

Add the server to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json`
(global), then copy the recall rule into `.cursor/rules/`:

```json
{
  "mcpServers": {
    "whitemagic": {
      "command": "npx",
      "args": ["-y", "whitemagic-mcp@11.2.1", "serve", "--profile", "cyberbrain"]
    }
  }
}
```

The full bundle lives at `plugins/cursor/` (`.cursor-plugin/plugin.json`,
`mcp.json`, `rules/whitemagic-recall.mdc`,
`skills/whitemagic-recall/SKILL.md`) and is listed in
`.cursor-plugin/marketplace.json`. Details: `plugins/cursor/README.md`.

### Native Gen 3 binary (without `npx`)

```sh
curl -fsSL 'https://www.whitemagic.dev/install.sh?ref=plugin' | sh -s -- --version v11.2.1
"$HOME/.local/bin/wm" --version
"$HOME/.local/bin/wm" --store "$HOME/.local/share/whitemagic/gen3" grimoire --plan
```

In manual client JSON/TOML for a native Gen 3 binary, pass an explicit expanded
absolute path to both the binary and store (because `$HOME` is not expanded there):

```json
{
  "command": "/absolute/home/.local/bin/wm",
  "args": ["--store", "/absolute/home/.local/share/whitemagic/gen3", "serve", "--profile", "cyberbrain"]
}
```

Gen 3 has no `connect` subcommand (use `wm setup` or `wm grimoire --plan`) and
does not use the Gen 2 `curated` profile. Use `wm grimoire --plan` (or
`wm serve --help`) to inspect paths and profiles; one store should have one
writer at a time.

### Windows (`x86_64`) & Intel macOS (`x86_64`) fallback (Gen 2 `9.3.4`)

Gen 3 does not currently publish native Windows or Intel macOS binaries.
On those platforms, pin **Gen 2 `9.3.4`** (`--profile curated`, 30 curated tools):

- `npx`: `npx -y whitemagic-mcp@9.3.4 serve --profile curated`
- Intel macOS native: `curl -fsSL 'https://www.whitemagic.dev/install.sh?ref=plugin' | sh -s -- --version v9.3.4` (or `brew install lbailey94/tap/whitemagic`)
- Windows PowerShell: `& ([scriptblock]::Create((irm 'https://raw.githubusercontent.com/lbailey94/whitemagic/v9.3.4/scripts/install.ps1'))) -Version 'v9.3.4' -Dir (Join-Path $env:LOCALAPPDATA 'WhiteMagic\bin') -Ref 'plugin'` (or `scoop bucket add whitemagic https://github.com/lbailey94/scoop-whitemagic && scoop install whitemagic`)

On Gen 2 `9.3.4`, `wm connect` / `wm connect --write` preview and write client configs
with `["serve", "--profile", "curated"]`. Keep Gen 2 and Gen 3 stores separate.

## ClawHub (OpenClaw)

`clawhub/whitemagic/` is a ClawHub-publishable skill (AgentSkills `SKILL.md`).
It teaches OpenClaw agents to wire WhiteMagic and to use recall-first behavior.

```bash
clawhub login   # browser OIDC
clawhub skill publish ./clawhub/whitemagic \
  --slug whitemagic --name "WhiteMagic Memory" \
  --categories agents,development,knowledge \
  --topics memory,continuity,mcp,recall,provenance
```

For native Gen 3 (`v11.2.1`), configure OpenClaw with the expanded store and
`--profile cyberbrain`; on Windows or Intel macOS (`v9.3.4`), `"$gen2_cli" setup openclaw`
previews configuration and `"$gen2_cli" setup openclaw --write` applies the
reviewed change. Confirm the executable version first. The OpenClaw-specific adapter
is a source recipe; a checked-in adapter does not prove a client handshake
or memory round trip.

## Free offline receipt verification

This repo ships a free, offline receipt verifier and an MCP server for receipt
tools — no account, no network, no telemetry.

Release 1.3.1 corrects draft-profile assurance reporting.
`receipts.scitt_profile` compares optional caller expectations and reports
in-band head/anchor declarations separately. It does not authenticate external
anchors, verify COSE/SCITT registration, or evaluate retention/authority policy;
the stronger consumer-profile values are `null` (not evaluated). See
[the assurance contract](docs/VERIFIER-ASSURANCE.md). The default optional
reference is pinned to qualified `continuity-receipt@0.1.2`; missing or
unsupported references retain explicit integrity-only checking. Version 1.3.1
is a new immutable artifact; the older 1.3.0 package is not replaced.

| Piece | Command / tool | Notes |
| :--- | :--- | :--- |
| Receipts MCP server | `npx -y --package whitemagic-plugins whitemagic-receipts-mcp` (or `node bin/receipts-mcp.mjs`) | Tools: `receipts.verify`, `receipts.inspect`, `receipts.hash`, `receipts.did_resolve`, `receipts.scitt_profile` (stdio) |
| Crystals MCP server | `npx -y --package whitemagic-plugins whitemagic-crystals-mcp` (or `node bin/crystals-mcp.mjs`) | Non-custodial Memory Crystals (`wm-crystal/1.0`): `crystal_remember`, `crystal_recall`, `crystal_forget`, `crystal_status` (stdio) |
| CLI verifier | `npx -y --package whitemagic-plugins verify-receipt receipt.json` (or `node bin/verify-receipt.mjs receipt.json`) | `--json`, `-q`, `--require-anchor`, `--revocations <file>` |

> Note: run via `npx --package whitemagic-plugins` (the package is `whitemagic-plugins`;
> there is no separate `whitemagic-receipts-mcp` package on npm — that name in older
> docs resolved to a 404). After `npm i -g whitemagic-plugins`, the bare bin names
> `verify-receipt` / `whitemagic-receipts-mcp` work directly.

Verification modes (reported as `mode` in output):

- `wm-profile-exact` — WhiteMagic emitted continuity receipts
  (`continuity-receipt/0.5#session` / `#state_transition`) verified against the
  issuer DID with the kernel's exact `canonical_signing_bytes` recipe. No store
  access required.
- `continuity-receipt-ref` — continuity-receipt bundles (spec 0.1–0.6) delegated
  to the official [`continuity-receipt`](https://www.npmjs.com/package/continuity-receipt)
  package (optional dependency): full parity with the Python reference —
  71/71 conformance vectors, zero verdict mismatches.
- `integrity-only` — fallback when the official package is not installed:
  Ed25519 signatures + hash-chain linkage only. Verdicts are reported as
  `INTEGRITY_OK` / `INTEGRITY_FAILED` and never claim conformance.

The per-client `whitemagic-verify` skills teach agents when to reach for these
surfaces: review task evidence, verify execution receipts, audit signatures, or
validate proof bundles.

## The stack

> Local memory → governed execution → verifiable continuity

- [`whitemagic`](https://github.com/lbailey94/whitemagic) — local-first memory and session continuity for AI agents
- [`whitemagic-crystal`](https://github.com/lbailey94/whitemagic-crystal) — client-side encrypted memory crystals and off-store commitments
- [`continuity-receipt`](https://github.com/lbailey94/continuity-receipt) — portable, offline-verifiable evidence for governed tasks (Apache-2.0)
- [`mandala`](https://github.com/lbailey94/mandala) · [`mandalaos-gate-lite`](https://github.com/lbailey94/mandalaos-gate-lite) — bounded agent execution that emits receipts
- [`whitemagic-pay`](https://github.com/lbailey94/whitemagic-pay) — autonomous x402 payment client and Proof-of-Context notarization
- [`citadel-defense`](https://github.com/lbailey94/citadel-defense) — 7-ring active defense, Landlock confinement, and audit chains
- [`whitemagic-plugins`](https://github.com/lbailey94/whitemagic-plugins) — multi-client integrations, adapters, and offline verifier (this repo)

Each repository stands on its own: WhiteMagic does not require MandalaOS, and
Continuity Receipt does not require WhiteMagic. Docs: [whitemagic.dev](https://www.whitemagic.dev/install).

## Optional: Claude Code compatibility

The repo retains `.claude-plugin/marketplace.json` and `plugins/whitemagic/` for
users who run that client. The bundle registers `whitemagic-mcp@11.2.1`
(`--profile cyberbrain`, 19 tools) plus the `whitemagic-recall` skill:

```text
/plugin marketplace add lbailey94/whitemagic-plugins
/plugin install whitemagic@whitemagic
```

Validation:

```bash
claude plugin validate ./plugins/whitemagic --strict
```

## License

MIT licensed.
