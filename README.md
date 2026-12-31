<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Simultech369 — Verifiable AI Guardrails, EVM Security & Local-First Systems" src="./assets/banner-dark.svg" width="100%">
</picture>

<p align="left">
  <a href="https://rapidapi.com/JoshDuncan-3Tl1QLZ2t/api/ai-shield-gateway"><img src="https://img.shields.io/badge/RapidAPI-AI_Shield_Gateway-0055DA?style=flat&logo=rapidapi&logoColor=white" alt="RapidAPI Live Listing"></a>
  <a href="https://ai-shield-gateway-7zlt.onrender.com"><img src="https://img.shields.io/badge/Base_x402-Live_Mainnet-10b981?style=flat" alt="Base Mainnet x402"></a>
  <a href="https://glama.ai/mcp/servers/Simultech369/ai-shield-gateway"><img src="https://glama.ai/mcp/servers/Simultech369/ai-shield-gateway/badge" alt="AI Shield MCP on Glama"></a>
  <a href="https://ai-shield-gateway-7zlt.onrender.com/verify"><img src="https://img.shields.io/badge/Receipt_Verifier-Live_SHA--256-10b981?style=flat" alt="Live Cryptographic Receipt Verifier"></a>
  <a href="https://github.com/Simultech369/ai-shield-gateway/releases/tag/v1.5.0"><img src="https://img.shields.io/badge/GitHub_Action-v1.5.0-2088FF?style=flat&logo=githubactions&logoColor=white" alt="GitHub Marketplace Action"></a>
  <a href="https://www.npmjs.com/package/@simultech369/ai-shield-mcp"><img src="https://img.shields.io/badge/npm-ai--shield--mcp_0.2.1-CB3837?style=flat&logo=npm&logoColor=white" alt="npm ai-shield-mcp"></a>
  <a href="https://www.npmjs.com/package/@simultech369/dizzy-control-plane"><img src="https://img.shields.io/badge/npm-dizzy--control--plane_0.2.0-CB3837?style=flat&logo=npm&logoColor=white" alt="npm dizzy-control-plane"></a>
  <a href="https://dev.to/simultech369/"><img src="https://img.shields.io/badge/Dev.to-Writing-0A0A0A?style=flat&logo=devdotto&logoColor=white" alt="Dev.to"></a>
  <a href="https://x.com/Simul_J"><img src="https://img.shields.io/badge/X-@Simul__J-111827?style=flat&logo=x&logoColor=white" alt="X @Simul_J"></a>
  <img src="https://img.shields.io/badge/Base_Builder_Code-bc__uq3zsflx-0052FF?style=flat" alt="ERC-8021 Base Builder Code">
</p>

Independent systems builder working on **fail-closed AI agent infrastructure**, **deterministic EVM & smart-contract security**, and **public-interest transparency ledgers**.

Most of my work follows one rule: every claim an agent, verifier, or financial pipeline makes should be backed by a reproducible test, a deterministic check, or a signed receipt.

---

### Flagship Projects

| Project | What it does | Status |
| :--- | :--- | :--- |
| **[`ai-shield-gateway`](https://github.com/Simultech369/ai-shield-gateway)** | Zero-leak AES-256-GCM PII proxy, SSRF-hardened web-to-markdown extractor, linear-time Solidity linter, RAG citation verifier, live `tx_hash` Base/ETH USDC & cbBTC deposit verifier, Layer 2 rehearsal/99%-drain circuit breaker (`/v1/verify-treasury-flow`), free public 10-schema SHA-256 receipt verifier (`/verify` & `/v1/verify-receipt`), 9-tool Official MCP Registry server + offline CLI (`npx -y @simultech369/ai-shield-mcp verify`), and Node 24 SARIF 2.1.0 GitHub Marketplace Action (`v1.5.0`). | **Live (`v1.5.0`)** · [Receipt Verifier](https://ai-shield-gateway-7zlt.onrender.com/verify), [GitHub Action](https://github.com/Simultech369/ai-shield-gateway/releases/tag/v1.5.0), [RapidAPI](https://rapidapi.com/JoshDuncan-3Tl1QLZ2t/api/ai-shield-gateway), [Base x402](https://ai-shield-gateway-7zlt.onrender.com), [Glama MCP](https://glama.ai/mcp/servers/Simultech369/ai-shield-gateway), [MCP npm](https://www.npmjs.com/package/@simultech369/ai-shield-mcp) & [Antseed npm](https://www.npmjs.com/package/@simultech369/antseed-provider-ai-shield) |
| **[`Dizzy-the-Polymath`](https://github.com/Simultech369/Dizzy-the-Polymath)** | Local-first AI control plane + zero-dependency [`@simultech369/dizzy-control-plane@0.2.0`](https://www.npmjs.com/package/@simultech369/dizzy-control-plane) x402 v2 client payment guard (EIP-3009 + Permit2, `resource.url` & redirect guard, `x402Client` hooks, `CostKillSwitch`, `RunawayExecutionWatchdog`, `viem`/AgentKit/LangChain wrappers). | **Active** · [npm `0.2.0`](https://www.npmjs.com/package/@simultech369/dizzy-control-plane) |
| **[`CouncilEngine`](https://github.com/Simultech369/CouncilEngine)** | Offline deterministic verification helper: AST/policy auditing, multi-agent review routing, typed receipts, and human-approval promotion gates. | **Active** · Zero-egress verifier |
| **[`Pharmacy-Fiduciary-Commons`](https://github.com/Simultech369/Pharmacy-Fiduciary-Commons)** | Fiduciary commons prototype for voluntary pharmaceutical rebate pass-through accounting, Merkle claim proofs, omission threat modeling, and patient-governed funds. | **Prototype** · Unaudited (testnet/local) |

---

### How the Stack Connects

```mermaid
flowchart LR
    A["External Agents / Apps"] -->|Guarded by dizzy-control-plane 0.2.0| B["AI Shield Gateway v1.5.0<br/>(PII Proxy · Deposit &amp; Treasury Guard · SARIF Action · MCP · Receipt Verifier)"]
    H["Human Operator"] <--> C["Dizzy-the-Polymath<br/>(Local Router &amp; Approval Inbox)"]
    C <-->|Typed Receipts &amp; HITL Tokens| D["CouncilEngine<br/>(Offline AST / Policy Verifier)"]
    D -.->|Domain Verification| E["Pharmacy-Fiduciary-Commons<br/>(Rebate Accounting &amp; Merkle Proofs)"]
```

---

### Selected Upstream Open-Source Work

- **[`x402-foundation/community-tools#20`](https://github.com/x402-foundation/community-tools/pull/20)** — Official x402 Foundation third-party utility listing for [`@simultech369/dizzy-control-plane@0.2.0`](https://www.npmjs.com/package/@simultech369/dizzy-control-plane) (feeds `docs.x402.org`) *(merged)*
- **[`punkpeye/awesome-mcp-servers#25446`](https://github.com/punkpeye/awesome-mcp-servers/pull/25446)** — Listing [`@simultech369/ai-shield-mcp@0.2.1`](https://www.npmjs.com/package/@simultech369/ai-shield-mcp) (`io.github.Simultech369/ai-shield-mcp` on Official MCP Registry & Glama) under Security *(open, checks passing)*
- **[`tenstorrent/tt-metal#65659`](https://github.com/tenstorrent/tt-metal/pull/65659)** — Discrete residual correction in Wormhole B0 & Blackhole SFPU kernels for `ttnn.rdiv` floor/trunc numerical accuracy *(open)*
- **[`BasedHardware/omi#20045`](https://github.com/BasedHardware/omi/pull/20045)** — Safe deserialization guards for app reviews and personas to prevent production HTTP 500s *(approved)*
- **[`supabase/supabase#48830`](https://github.com/supabase/supabase/pull/48830)** — Fixed Studio Flask ConnectSheet environment variable mismatch *(merged)*
- **[`nirium-protocol/nirium#80`](https://github.com/nirium-protocol/nirium/pull/80)** — GitHub Action for automated audit CID verification *(merged)*
- **[`qtop/qtop`](https://github.com/qtop/qtop)** — Native Windows 11 portability testing, demo/Slurm regression capture, and interactive key verification for CERN's HPC queue monitor

---

### How I Work

- **Fail closed by default** — missing checks, malformed inputs, or ambiguous state halt instead of guessing.
- **Evidence over noise** — narrow diffs, explicit reproduction commands, and tamper-evident receipts.
- **Honest boundaries** — clearly separate live production code from unaudited prototypes and synthetic fixtures.
- **Respect maintainers' conventions** — adapt to the codebase's patterns instead of inventing unnecessary abstractions.

---

*Building autonomous Base/x402 agents, MCP security tooling, or EVM deposit-verification pipelines? Reach out via [X (`@Simul_J`)](https://x.com/Simul_J) or open an issue on any repo above.*
