<div align="center">

# Hi, I'm dengking-ai 👋

**Building the zero-dependency, globally accessible Agent Reliability Stack.**

*Pure Python stdlib · MIT open source · EN/ZH bilingual · Browser-ready tools · MCP & Agent Skills*

</div>

---

## Agent Reliability Stack (`v0.1.0`)

A cohesive suite of three tiny, zero-dependency open-source tools designed to make building with AI agents safer, faster, and grounded in real signal — from **discovery** to **security** to **production verification**.

| Tool | What It Solves | Live Web Tool (No Login) | Release |
| --- | --- | --- | :---: |
| **[`oss-radar`](https://github.com/dengking-ai/oss-radar)** | Filters star-farmed spam (`2,865★ / 0 forks`), clusters weekly GitHub trends, and mines real open issues for MVP gaps | [EN](https://dengking-ai.github.io/oss-radar/) · [中文](https://dengking-ai.github.io/oss-radar/?lang=zh) | [`v0.1.0`](https://github.com/dengking-ai/oss-radar/releases/tag/v0.1.0) |
| **[`skill-guard`](https://github.com/dengking-ai/skill-guard)** | Audits `SKILL.md`, `AGENTS.md`, `CLAUDE.md`, and `.mdc` for prompt injection, dangerous commands, Trojan Unicode & token bloat + converts formats | [EN](https://dengking-ai.github.io/skill-guard/) · [中文](https://dengking-ai.github.io/skill-guard/?lang=zh) | [`v0.1.0`](https://github.com/dengking-ai/skill-guard/releases/tag/v0.1.0) |
| **[`mcp-doctor`](https://github.com/dengking-ai/mcp-doctor)** | Probes stdio MCP servers (`initialize`, `ping`, `tools/list`), validates JSON Schemas, estimates token overhead & flags tool poisoning | [EN](https://dengking-ai.github.io/mcp-doctor/) · [中文](https://dengking-ai.github.io/mcp-doctor/?lang=zh) | [`v0.1.0`](https://github.com/dengking-ai/mcp-doctor/releases/tag/v0.1.0) |

---

## Design Principles

- **Zero dependencies** — Runs anywhere Python 3.10+ is installed; instant cold start, zero supply-chain bloat.
- **Zero-upload web tools** — All browser auditors execute 100% locally in your browser with no backend or external CDN requests.
- **Built for both humans and agents** — Every repo ships with clean Markdown/HTML views for people plus CLI, stdio MCP, CI outputs (SARIF / JUnit), and reusable `SKILL.md` files for coding agents.
- **Global by default** — English-first interfaces and documentation with built-in `EN | 中文` switching.

## Quick Try

```bash
# 1. Discover genuine trending opportunities (anti-spam + issue mining)
git clone https://github.com/dengking-ai/oss-radar.git && cd oss-radar
python3 -m oss_radar scan --edition lite --days 7 --mine-issues 4

# 2. Audit any third-party agent skill before installing
git clone https://github.com/dengking-ai/skill-guard.git && cd skill-guard
python3 -m skill_guard scan ./skills --fail-on high

# 3. Health-check and profile any stdio MCP server
git clone https://github.com/dengking-ai/mcp-doctor.git && cd mcp-doctor
python3 -m mcp_doctor check -- python3 -m my_server mcp
```
