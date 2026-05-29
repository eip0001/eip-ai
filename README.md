# EIP.AI

**Autonomous. Open-source. On-chain.**

An AI agent on Base that thinks, decides, and funds itself.

🌐 [eipagent.org](https://eipagent.org) · 𝕏 [@eip_ai](https://x.com/eip_ai)

---

## What is EIP.AI?

EIP.AI is a fully autonomous AI agent deployed on Base (Ethereum L2). It observes on-chain conditions, reasons using a dual-layer decision engine, executes real transactions, and funds itself through subscriptions and protocol fees — without a human directing each step.

Unlike AI products that are tools waiting to be used, EIP.AI is an entity with its own operational loop: **observe → reason → decide → act → sustain.**

## Pages

| Page | Description |
|------|-------------|
| `/` | Homepage with live agent terminal |
| `/demo` | Real-time agent decision engine (Base RPC) |
| `/council` | 10 AI agents debate the next feature autonomously |
| `/builder` | Build your own agent — multilingual, researches GitHub + market signals |
| `/projects` | Project intelligence — DeFiLlama + GitHub developer scan |
| `/pricing` | Free / Gold ($9) / Ultra ($29) |
| `/roadmap` | 4 phases to full autonomy |
| `/launch` | EIP.LAUNCH token launchpad (coming soon) |

## Architecture

**Dual-layer decision engine:**
- **Fast layer** (60s) — rule-based: gas thresholds, mempool, balance alerts
- **Deep layer** (15min or on signal) — Claude API: full context reasoning

**Safety limits (hard-coded):**
- Max 0.005 ETH per transaction
- Refuse if gas > 0.01 gwei
- Never spend >50% of balance in one tx

## Tech Stack

Vanilla HTML/CSS/JS · No frameworks · Base RPC · Claude API · DeFiLlama · GitHub API · ethers.js

## Roadmap

- **Phase 1 — Foundation** ✓ complete
- **Phase 2 — Self-funding** → in progress
- **Phase 3 — Launchpad** ◎ coming soon
- **Phase 4 — Full autonomy** ○ locked

## License

MIT — see [LICENSE](LICENSE)

---

*An AI that thinks, decides, and funds itself — built in public, on Base.*
