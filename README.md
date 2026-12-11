# Claude Code Anti-Nerf Tuning, 5h Coding Plan Limits & 775 LLM API Relay Audit (2026-12-11)

> **Live Summary (2026-12-11):** Automated probes across **775 LLM API relays** show **360 online (46.5%)** and **413 offline alerts**; **130 relays** still list deprecated `gpt-5` after OpenAI's Dec 11 sunset. Because gateways go offline or change multipliers daily, always verify today's green status at **[jvlangai.com/alive](https://jvlangai.com/alive?utm_campaign=g1030-20&utm_source=github_anti_nerf_readme)** before topping up.

## Live Multi-Language Static Pages (GitHub Pages)
- 🇨🇳 **中文实测版（防降智 + 5h 限流 + 验真）**：https://2eu55.github.io/claude-code-anti-nerf-and-relay-audit/
- 🌍 **Global English Edition**：https://2eu55.github.io/claude-code-anti-nerf-and-relay-audit/en.html
- 🇪🇺 **EEA Europe Edition (DE / FR / NL / ES / EN · EUR & GDPR)**：https://2eu55.github.io/claude-code-anti-nerf-and-relay-audit/eea-eu.html
- 📡 **Live Outage RSS 2.0 Feed**：https://jvlangai.com/feed.xml

## Key Technical Findings (2026-12-11)
| Parameter / Signal | Recommended Setting | Why It Matters |
| :--- | :--- | :--- |
| `CLAUDE_CODE_EFFORT_LEVEL` | `high` | Prevents silent reasoning downgrade in multi-file edits |
| `MAX_THINKING_TOKENS` | `16000` | Keeps deep reasoning active while capping runaway token bills |
| `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING` | `1` | Fixes HTTP 400 on third-party New-API / One-API gateways |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | **Do NOT blindly set `1`** | Can shrink 1-hour Prompt Cache TTL to 5 minutes (2x–3x cost spike) |
| `thinking.signature` | Verify cryptographic block | Detects silent model swapping; pair with 10% vs 30% cache billing checks |

## Open Summary Snapshot
- JSON: [`data/anti-nerf-audit-2026-12-11.json`](./data/anti-nerf-audit-2026-12-11.json)
- Live 775-Relay Green Status & Free Outage Email Alerts: https://jvlangai.com/alive?utm_campaign=g1030-20
- Stable Claude API Relays: https://jvlangai.com/best/claude-api?utm_campaign=tutorial-share
- Direct Official Accounts / Recharge: https://jvlangai.com/gpt-recharge?utm_campaign=tutorial-share
