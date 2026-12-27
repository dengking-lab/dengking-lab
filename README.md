<div align="center">

# dengking-lab

**Zero-dependency tools for reliable AI agents — try every tool in your browser with zero uploads.**

*Pure Python 3.10+ stdlib · MIT License · EN / 中文 · CLI + stdio MCP + Agent Skills + GitHub Pages*

</div>

---

## Start Here — Top 3 Flagship Tools

| Flagship | Why Developers Use It | Live Demo (No Login) | Quick Link |
| --- | --- | --- | :---: |
| **[`oss-radar`](https://github.com/dengking-lab/oss-radar)** | Filters star-farmed spam (e.g. `1,300–2,200★ / 1–5 forks`) from GitHub Trending, clusters weekly tech shifts, and mines real open issues | [EN](https://dengking-lab.github.io/oss-radar/) · [中文](https://dengking-lab.github.io/oss-radar/?lang=zh) | [`v0.1.1`](https://github.com/dengking-lab/oss-radar/releases/tag/v0.1.1) |
| **[`compose-sec-lint`](https://github.com/dengking-lab/compose-sec-lint)** | Audits `Dockerfile` & `docker-compose.yml` for root execution, `0.0.0.0` exposure, `docker.sock`, and hardcoded secrets — **no PyYAML**, SARIF 2.1.0 | [EN](https://dengking-lab.github.io/compose-sec-lint/) · [中文](https://dengking-lab.github.io/compose-sec-lint/?lang=zh) | [Glama](https://glama.ai/mcp/servers/dengking-lab/compose-sec-lint) · [`v0.1.2`](https://github.com/dengking-lab/compose-sec-lint/releases/tag/v0.1.2) |
| **[`oss-license-gate`](https://github.com/dengking-lab/oss-license-gate)** | Scans `LICENSE`, manifests & CycloneDX/SPDX SBOMs for copyleft (`AGPL`/`GPL`), missing licenses, and non-OSI **AI-vendor exclusions** (e.g. `MITNC-1.0`) | [EN](https://dengking-lab.github.io/oss-license-gate/) · [中文](https://dengking-lab.github.io/oss-license-gate/?lang=zh) | [`v0.1.1`](https://github.com/dengking-lab/oss-license-gate/releases/tag/v0.1.1) |

```bash
# 1. Scan real GitHub trends without star-farming noise
git clone https://github.com/dengking-lab/oss-radar.git && cd oss-radar
python3 -m oss_radar scan --edition lite --days 7 --mine-issues 4

# 2. Catch root/0.0.0.0/docker.sock issues before docker compose up (exit 2 on high)
git clone https://github.com/dengking-lab/compose-sec-lint.git && cd compose-sec-lint
python3 -m compose_sec_lint scan . --fail-on high

# 3. Block AGPL/non-OSI AI-vendor exclusions in CI (SARIF 2.1.0)
git clone https://github.com/dengking-lab/oss-license-gate.git && cd oss-license-gate
python3 -m oss_license_gate scan . --policy commercial --format sarif
```

---

## Full Stack — Agent Reliability & 3D Pipeline (12 Tools)

<details open>
<summary><b>Browse all tools by lifecycle stage</b></summary>

| Stage | Tool | One-Line Summary | Live Demo |
| --- | --- | --- | --- |
| **Discover** | [`oss-radar`](https://github.com/dengking-lab/oss-radar) | Anti-spam GitHub Trending scanner & open-issue opportunity miner | [Open](https://dengking-lab.github.io/oss-radar/) |
| **Discover** | [`skill-index`](https://github.com/dengking-lab/skill-index) | Local catalog, search, SHA-256 duplicate finder & stack recommender for `SKILL.md` / `AGENTS.md` | [Open](https://dengking-lab.github.io/skill-index/) |
| **Sanitize** | [`har-redact`](https://github.com/dengking-lab/har-redact) | Strips cookies, Bearer/JWT/API keys, emails & static assets from `.har` captures + extracts compact endpoints | [Open](https://dengking-lab.github.io/har-redact/) |
| **Security** | [`skill-guard`](https://github.com/dengking-lab/skill-guard) | Prompt-injection, shell-risk, Trojan Unicode & token-budget scanner + converter for Agent Skills | [Open](https://dengking-lab.github.io/skill-guard/) |
| **Security** | [`mcp-doctor`](https://github.com/dengking-lab/mcp-doctor) | Live stdio MCP probe, latency profiler, JSON Schema validator & tool-poisoning auditor | [Open](https://dengking-lab.github.io/mcp-doctor/) |
| **Security** | [`compose-sec-lint`](https://github.com/dengking-lab/compose-sec-lint) | Zero-dependency Dockerfile & Compose security linter + hardened starter generator | [Open](https://dengking-lab.github.io/compose-sec-lint/) |
| **Compliance** | [`oss-license-gate`](https://github.com/dengking-lab/oss-license-gate) | License & non-OSI vendor-exclusion gate for repos, manifests & CycloneDX/SPDX SBOMs | [Open](https://dengking-lab.github.io/oss-license-gate/) |
| **Runtime** | [`mcp-sandbox-policy`](https://github.com/dengking-lab/mcp-sandbox-policy) | Declarative least-privilege `allow / ask / deny` policy engine & JSONL audit logger for agents | [Open](https://dengking-lab.github.io/mcp-sandbox-policy/) |
| **Runtime** | [`agent-trace-lint`](https://github.com/dengking-lab/agent-trace-lint) | Post-execution JSONL trace auditor: secret leaks, indirect injections, retry loops & truncated JSON | [Open](https://dengking-lab.github.io/agent-trace-lint/) |
| **Eval** | [`prompt-bench-diff`](https://github.com/dengking-lab/prompt-bench-diff) | Offline LLM assertion runner, baseline-vs-candidate regression diff & token-budget cost diff | [Open](https://dengking-lab.github.io/prompt-bench-diff/) |
| **3D Pipeline** | [`archrefine-blender-bridge`](https://github.com/dengking-lab/archrefine-blender-bridge) | Open-source GPL-3.0 stdio MCP server & localhost TCP bridge connecting Blender 4.2+/5.x to AI agents (`v1.1.0`) | [Showcase](https://archrefine.com/?ref=github) |
| **3D Pipeline** | [`glb-lint`](https://github.com/dengking-lab/glb-lint) | Binary GLB 2.0 inspector, duplicate-material deduplicator & atomic writer without Blender | [Open](https://dengking-lab.github.io/glb-lint/) |

</details>

---

## Principles

- **Zero dependencies** — Pure Python 3.10+ stdlib; fast startup, zero supply-chain surface.
- **Zero-upload web UIs** — Every Pages demo runs 100% client-side with zero external CDN requests.
- **Human + Agent native** — Clean EN/ZH docs for humans; deterministic exit codes (`2` on gate failure), SARIF/JUnit, stdio MCP (`Dockerfile` + `glama.json` included), and `SKILL.md` for agents.
