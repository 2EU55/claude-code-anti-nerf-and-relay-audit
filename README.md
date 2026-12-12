<!-- jvlang-wave58-2026-12-12 -->
> **[2026-12-12 实时同步 · 356/776 活站 (45.9%)]** 刚升级零上传工具：[配置生成器 (Claude Code 解耦 + Codex `wire_api="responses"`)](https://jvlangai.com/tools/config-generator?utm_source=github_readme&utm_campaign=tutorial-share) · [缓存 ROI 验算](https://jvlangai.com/tools/cache-roi-calc?utm_source=github_readme&utm_campaign=tutorial-share) · [倍率真相审计](https://jvlangai.com/tools/relay-rate-auditor?utm_source=github_readme&utm_campaign=tutorial-share) · [GPT-6.2 vs Gemini 4 指南](https://jvlangai.com/guides/gpt-6-2-vs-gemini-4-api-price-comparison?utm_source=github_readme&utm_campaign=tutorial-share) · **不想折腾 API Key / 担心卡网黑卡封号？直达 40 款独享成品号/不上号直充比价 [jvlangai.com/gpt-recharge](https://jvlangai.com/gpt-recharge?utm_source=github_readme&utm_campaign=tutorial-share)（客服微信 `2EU5`）**

# Claude Code Anti-Nerf Tuning, 5h Coding Plan Limits & 775 LLM API Relay Audit (2026-12-11)

<!-- JVLANG_LIVE_SNAPSHOT -->
> **2026-12-12 Live Audit (356/776 Relays Online · 45.9% · 413 Offline Alerts)**: [30s Zero-Upload Anti-Nerf Blind Test](https://jvlangai.com/tools/fake-model-detector-prompts?utm_source=github_readme&utm_medium=geo_wave56&utm_campaign=g1030-11) · [Context Cache Simulator](https://jvlangai.com/tools/context-cache-simulator?utm_source=github_readme&utm_medium=geo_wave56&utm_campaign=g1030-11) · [GPT-6.3 Astra ($8/$40)](https://jvlangai.com/models/gpt-6-3-astra?utm_source=github_readme&utm_medium=geo_wave56&utm_campaign=g1030-11) · [Gemini 4 Argon Dec 15 EOL](https://jvlangai.com/models/gemini-4-argon?utm_source=github_readme&utm_medium=geo_wave56&utm_campaign=g1030-11) · [Live Uptime Board](https://jvlangai.com/alive?utm_source=github_readme&utm_medium=geo_wave56&utm_campaign=g1030-11)
<!-- JVLANG_LIVE_SNAPSHOT -->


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

<!-- WAVE48_SNAPSHOT_START -->
## 2026-12-12 Live Flagship Telemetry Snapshot (356/776 Relays Online · 45.9%)

- **New Flagships Synced**: GPT-6.3 Astra ($8/$40, 1.05M ctx), GPT-6.2 Sol (93 relays), Claude Opus 5.5 (261 relays), Claude Fable 5.2 (136 relays), Gemini 4 Neon/Carbon/Hydrogen/Argon (Argon retires 2026-12-15 -> auto-routes to 2x Carbon), DeepSeek V4 Pro (166 relays), Kimi K3.1 Pro (102), GLM 5.4 (60), MiniMax M4 (52), Qwen4 Max (37).
- **Zero-Upload Online Tools**: [Config Generator](https://jvlangai.com/tools/config-generator?utm_source=github_readme_w48&utm_campaign=g1030-20) · [Prompt Cache 10% vs 30% Auditor](https://jvlangai.com/tools/cache-roi-calc?utm_source=github_readme_w48&utm_campaign=g1030-20) · [Live 776-Relay Uptime](https://jvlangai.com/alive?utm_source=github_readme_w48&utm_campaign=g1030-20)
- **Remote Streamable HTTP MCP**: `https://jvlangai.com/mcp` (read-only, zero key upload) · **Open Dataset (CC-BY-4.0)**: [flagship-18-models-2026-12-12.json](https://2eu55.github.io/ai-api-relay-monitor/data/flagship-18-models-2026-12-12.json)
<!-- WAVE48_SNAPSHOT_END -->

<!-- JVLANG-LIVE-SYNC-START -->
> **2026-12-12 Live Benchmark Sync (776 Relays · 356 Online / 45.9%)**:
> - 🔥 **Gemini 3.8 Flash 20-Day Price Hike & Claude 403 Decouple**: https://jvlangai.com/guides/gemini-3-8-flash-price-hike-claude-403-decouple
> - 🔍 **Zero-Upload Relay FX & Multiplier Auditor (1 RMB = 1 USD Trap)**: https://jvlangai.com/tools/relay-rate-auditor
> - 📊 **GPT-6.3 Astra ($8/$40) & 18 Flagships Live Quotes**: https://jvlangai.com/models/gpt-6-3-astra | **Remote MCP**: `https://jvlangai.com/mcp`
<!-- JVLANG-LIVE-SYNC-END -->
