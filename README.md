# ApexHive Labs

Local-first software for AI agent tooling, Web3 payment verification, multi-branch operations, email defense, and read-only trading risk analysis across four engineering areas.

- **Showcase & Context Calculator:** [apexhive-showcase.pages.dev](https://apexhive-showcase.pages.dev)
- **GitHub Portfolio (`@apexhive-hq`):** [github.com/apexhive-hq](https://github.com/apexhive-hq)
- **Official MCP Registry:** `io.github.apexhive-hq/slimmcp-proxy`
- **Glama MCP Directory:** [glama.ai/mcp/servers/apexhive-hq/slimmcp-proxy](https://glama.ai/mcp/servers/apexhive-hq/slimmcp-proxy)
- **Support:** `apexhive.hq@proton.me`

---

## AI Agent & MCP Tools

| Project | What It Solves | Links & License |
|---|---|---|
| **`slimmcp-proxy`** (`v1.0.5`) | Cuts 60-tool MCP schema context overhead by ~98% across `stdio`, Streamable-HTTP, and SSE upstreams (`Node >=22.13 LTS`). Exposes 3 meta-tools for BM25 discovery, lazy single-tool schema loading, secret redaction, and RBAC rules. | [GitHub](https://github.com/apexhive-hq/slimmcp-proxy) &bull; `npx -y slimmcp-proxy --help` &bull; [Glama](https://glama.ai/mcp/servers/apexhive-hq/slimmcp-proxy) &bull; `MIT` |
| **`mcp-doctor`** (`v1.0.4`) | Static CI security and context-tax linter for MCP configs and JSON tool catalogs (`Node >=20 LTS`). Detects prompt injections, leaked secrets, bloated schemas, and policy violations with `A–F` grading and SARIF 2.1.0 output. | [GitHub](https://github.com/apexhive-hq/mcp-doctor) &bull; `npx -y apexhive-mcp-doctor status` &bull; `MIT` |
| **`mcplock`** (`v1.0.0`) | Runtime SHA-256 lock and change detector for MCP tool lists (`Node >=24`, `node:sqlite`). Fail-closes on silent rug pulls, description poisoning, stealth Unicode, and schema drift (`--ci`, JSON, SARIF 2.1.0, `stdio` MCP). | [GitHub](https://github.com/apexhive-hq/mcplock) &bull; `npx -y @apexhive.hq/mcplock --demo` &bull; `MIT` |
| **`burnguard`** (`v1.0.0`) | Local-first AI API and agent spend circuit breaker (`Node >=24`, `node:sqlite`). Meters OpenAI/Anthropic/Gemini calls on `127.0.0.1`, blocks tight loops, supports `KILL` switch and `stdio` MCP, and trips `429` before runaway bills. | [GitHub](https://github.com/apexhive-hq/burnguard) &bull; `npx -y burnguard --demo` &bull; `MIT` |
| **`skillcurator`** (`v1.0.0`) | Human-gated distillation, cold edge-case vault, and swarm governance for `agentskills.io` `SKILL.md` skills (`Node >=24`, `node:sqlite`). Prevents context rot with a fail-closed inbox ledger, secret/path linter, subagent-isolated English prompt pack, and `stdio` MCP server. | [GitHub](https://github.com/apexhive-hq/skillcurator) &bull; `npx -y skillcurator --demo` &bull; `MIT` |
| **`chatatlas`** (`v1.0.0`) | Local-first unified search, topic evolution markers (`start`/`evolved`/`jump`/`return`), and `A->B->C->A` stitching across 10 AI chat &amp; agent formats (`Node >=24`, `node:sqlite`). Enforces `--scope` account isolation, fail-closed MCP redaction, and optional local LLM embeddings. | [GitHub](https://github.com/apexhive-hq/chatatlas) &bull; `npx -y chatatlas --demo` &bull; `MIT` |
| **`portlobby`** (`v1.0.0`) | Zero-dependency local multi-port service lobby dashboard (`127.0.0.1` only), read-only workspace &amp; launcher script hazard scanner, `--dry-run` preflight, PID-scoped/loopback `shutdownUrl` safe stop, bundled `SKILL.md`, and `stdio` MCP server (`Node >=24`). | [GitHub](https://github.com/apexhive-hq/portlobby) &bull; `npx -y portlobby --demo` &bull; `MIT` |
| **`openapi-slim`** (`v1.0.0`) | Zero-dependency offline CLI (`slim`) with a built-in YAML 1.2 parser compressing OpenAPI 3.0/3.1 specs into a slim LLM endpoint catalog (`Node >=24`). Safely collapses cyclic `$ref`s and prints UTF-8 byte &amp; token reduction stats. | [GitHub](https://github.com/apexhive-hq/openapi-slim) &bull; `npx -y openapi-slim --demo` &bull; `MIT` |
| **`zafkiel-vault`** (`v1.0.0`) | Zero-dependency local AI memory incremental backup CLI (`Node >=24.20.0`, native `node:zlib` Zstd + `node:sqlite` `backup()`). SHA-256 dedup, fast `size + mtimeMs` skip, Tier A/B/C policy, `.zafkielignore`, and GFS `prune --dry-run`. | [GitHub](https://github.com/apexhive-hq/zafkiel-vault) &bull; `npx -y zafkiel-vault --demo` &bull; `MIT` |

---

## Payments & Web3 Ops

| Project | What It Solves | Links & License |
|---|---|---|
| **`zerofiat-base-checkout-kit`** (`v2.1.2`) | Non-custodial Base Mainnet USDC payment verifier on Cloudflare Workers (`Node >=22.18 LTS`) with EOA + Smart Wallet (`ERC-1271` / `EIP-6492`) proofs, Durable Object anti-replay locks, and offline Ed25519 receipts. | [GitHub](https://github.com/apexhive-hq/zerofiat-base-checkout-kit) &bull; [Reference Worker](https://zerofiat-base-checkout-kit.apexhive-hq.workers.dev) &bull; `MIT` |
| **`web3-ops-automation-pack`** (`v1.0.3`) | Four verification and QA utilities (`Node >=22.18 LTS` / `Python 3.12+`): Base USDC watcher, `finalized` Solana SPL USDC verifier, Playwright EIP-1193 checkout QA harness, and HMAC-authenticated n8n webhooks. | [GitHub](https://github.com/apexhive-hq/web3-ops-automation-pack) &bull; `MIT` |
| **`@apexhive.hq/chainguard`** (`v1.0.0`) | Read-only Base / EVM contract and vault security sentinel CLI + optional Cloudflare Worker (`Node >=24`, `node:sqlite`). Multi-RPC failover, strict `BigInt` log parsing, anti-replay state, and SSRF-safe HMAC webhooks. | [GitHub](https://github.com/apexhive-hq/chainguard) &bull; `npx -y @apexhive.hq/chainguard watch --demo` &bull; `MIT` |

---

## Operations & Email Defense

| Project | What It Solves | Links & License |
|---|---|---|
| **`open-center-os`** (`v2.2.2`) | Self-hosted multi-branch ERP for schools, studios, and service centers (`Node >=24`, `node:sqlite`) with CRM trial leads, weekly timetables, QR check-in passes, POS invoicing, bilingual EN/ZH receipts, and `scrypt` session auth. | [GitHub](https://github.com/apexhive-hq/open-center-os) &bull; `MIT` |
| **`dmarczero`** (`v1.0.2`) | Zero-dependency DNS/DMARC/TLS anti-drift guard and streaming `RUA` aggregate analyzer (`Node >=20` CLI / `>=22.13` Worker; rejects `RUF` forensic PII), paired with an authenticated Cloudflare Email Worker and HTML reports. | [GitHub](https://github.com/apexhive-hq/dmarczero) &bull; `MIT` |
| **`linkrot-guard`** (`v1.0.0`) | Local-first CLI checking supplied links across HTML, Markdown, sitemaps, CSV, and SQLite files (`Node >=24`). Detects 4xx/5xx dead links, broken anchors, and redirect cycles with `--ci`, JSON output, and fail-closed SSRF guardrails on opt-in `--live`. | [GitHub](https://github.com/apexhive-hq/linkrot-guard) &bull; `npx -y linkrot-guard --demo` &bull; `MIT` |
| **`cassette-guard`** (`v1.0.0`) | Zero-dependency offline CLI scanning recorded HTTP test fixtures (`HAR 1.2`, `nock.back`, `VCR` / `VCR.py` YAML, `Polly.js`) for unmasked credentials and local paths (`Node >=24`), outputting redacted human or JSON reports with zero traffic replay. | [GitHub](https://github.com/apexhive-hq/cassette-guard) &bull; `npx -y cassette-guard --demo` &bull; `MIT` |
| **`pathguard`** (`v1.0.0`) | Zero-dependency offline CLI scanning Git-tracked and local file trees for Windows and cross-platform unsafe paths: reserved device names, illegal chars, trailing dots/spaces, `MAX_PATH`, and case conflicts (`Node >=24`). | [GitHub](https://github.com/apexhive-hq/pathguard) &bull; `npx -y pathguard --demo` &bull; `MIT` |
| **`bindguard`** (`v1.0.0`) | Zero-dependency static inbound-bind checker catching `listen()` calls missing a host, `0.0.0.0` / `::` wildcard binds, Vite/webpack `host: true`, and `vite --host` package scripts (`Node >=24`). | [GitHub](https://github.com/apexhive-hq/bindguard) &bull; `npx -y bindguard --demo` &bull; `MIT` |
| **`nativelock`** (`v1.0.0`) | Zero-dependency offline CLI auditing `package.json` and lockfiles for dependencies requiring a local C/C++ toolchain (`node-gyp`, `binding.gyp`, or known native addons); allows prebuilt `esbuild`, `workerd`, and Playwright (`Node >=24`). | [GitHub](https://github.com/apexhive-hq/nativelock) &bull; `npx -y nativelock --demo` &bull; `MIT` |
| **`adstxtguard`** (`v1.0.0`) | Zero-dependency offline CLI validating local `ads.txt`, `app-ads.txt`, and `sellers.json` IAB syntax, required fields, and same-tree cross-checks (`Node >=24`, EN/zh-TW docs). | [GitHub](https://github.com/apexhive-hq/adstxtguard) &bull; `npx -y adstxtguard --demo` &bull; `MIT` |
| **`@apexhive.hq/packguard`** (`v1.0.0`) | Zero-dependency offline npm pack hygiene checker verifying root MIT `LICENSE`, packed `bin` targets, and zero `dist`/`test`/`node_modules`/secret leaks (`Node >=24`, EN/zh-TW docs). | [GitHub](https://github.com/apexhive-hq/packguard) &bull; `npx -y @apexhive.hq/packguard --demo` &bull; `MIT` |

---

## Trading Risk Control

| Project | Capabilities & Licensing | Links |
|---|---|---|
| **`slimquant`** (`v1.0.2`) | Non-advisory deterministic quantitative risk gate, purged walk-forward backtester, Brier hash-chained `node:sqlite` ledger, TradingView Pine Script v6 export, and stdio MCP server (`Node >=22.13 LTS`; zero automated trading). | [GitHub](https://github.com/apexhive-hq/slimquant) &bull; `npx -y slimquant doctor` &bull; `MIT` |
| **`evalshield-copilot`** (`v3.1.0`) | **EvalShield Copilot — Read-Only Prop-Firm & Futures Risk Shield** (`Node >=24`, `MIT`). Six modules without broker API keys: **Drawdown Guard**, **Cross-Market Sizer**, **Portfolio Anti-Hedge Check**, **Trade Journal (`node:sqlite`)**, **Macro Event Calendar**, and **25k Monte Carlo & Alert Webhook**. | [GitHub](https://github.com/apexhive-hq/evalshield-copilot) &bull; [Web App](https://evalshield-copilot.apexhive-hq.workers.dev/) &bull; `MIT` |

---

## Quick Start

```bash
# 1. Meta-MCP context proxy (Node >=22.13 LTS)
npx -y slimmcp-proxy --help
npx -y slimmcp-proxy status

# 2. Static MCP security, rug-pull locks & AI spend breaker
npx -y apexhive-mcp-doctor status
npx -y @apexhive.hq/mcplock --demo
npx -y burnguard --demo
npx -y skillcurator --demo
npx -y chatatlas --demo
npx -y portlobby --demo
npx -y openapi-slim --demo
npx -y linkrot-guard --demo
npx -y cassette-guard --demo
npx -y pathguard --demo
npx -y bindguard --demo
npx -y nativelock --demo
npx -y adstxtguard --demo
npx -y @apexhive.hq/packguard --demo
npx -y @apexhive.hq/chainguard watch --demo
npx -y zafkiel-vault --demo

# 3. Deterministic quant risk gate (Node >=22.13 LTS)
npx -y slimquant doctor

# 4. Clone & run the 60-tool slimmcp-proxy benchmark from source
git clone https://github.com/apexhive-hq/slimmcp-proxy.git
cd slimmcp-proxy/cli
pnpm install --ignore-scripts
pnpm run typecheck && pnpm test && pnpm run benchmark
```

---

## Policies & Support

- **Terms of Use:** [apexhive-showcase.pages.dev/terms](https://apexhive-showcase.pages.dev/terms)
- **Privacy (Zero Telemetry / Zero Cookies):** [apexhive-showcase.pages.dev/privacy](https://apexhive-showcase.pages.dev/privacy)
- **Donate (Optional):** [apexhive-showcase.pages.dev/donate](https://apexhive-showcase.pages.dev/donate)
- **Contact:** `apexhive.hq@proton.me`
