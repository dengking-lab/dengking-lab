<div align="center">

# Hi, I'm dengking-lab 👋

**Building the zero-dependency, globally accessible Agent Reliability Stack.**

*Pure Python stdlib · MIT open source · EN/ZH bilingual · Browser-ready tools · MCP & Agent Skills*

</div>

---

## Agent Reliability Stack (`v0.1.0`)

A cohesive suite of tiny, zero-dependency open-source tools designed to make building with AI agents safer, faster, and grounded in real signal — from **discovery** to **security** to **sandbox policies** and **asset verification**.

| Tool | What It Solves | Live Web Tool (No Login) | Release |
| --- | --- | --- | :---: |
| **[`oss-radar`](https://github.com/dengking-lab/oss-radar)** | Filters star-farmed spam (`2,865★ / 0 forks`), clusters weekly GitHub trends, and mines real open issues for MVP gaps | [EN](https://dengking-lab.github.io/oss-radar/) · [中文](https://dengking-lab.github.io/oss-radar/?lang=zh) | [`v0.1.0`](https://github.com/dengking-lab/oss-radar/releases/tag/v0.1.0) |
| **[`skill-guard`](https://github.com/dengking-lab/skill-guard)** | Audits `SKILL.md`, `AGENTS.md`, `CLAUDE.md`, and `.mdc` for prompt injection, dangerous commands, Trojan Unicode & token bloat + converts formats | [EN](https://dengking-lab.github.io/skill-guard/) · [中文](https://dengking-lab.github.io/skill-guard/?lang=zh) | [`v0.1.0`](https://github.com/dengking-lab/skill-guard/releases/tag/v0.1.0) |
| **[`mcp-doctor`](https://github.com/dengking-lab/mcp-doctor)** | Probes stdio MCP servers (`initialize`, `ping`, `tools/list`), validates JSON Schemas, estimates token overhead & flags tool poisoning | [EN](https://dengking-lab.github.io/mcp-doctor/) · [中文](https://dengking-lab.github.io/mcp-doctor/?lang=zh) | [`v0.1.0`](https://github.com/dengking-lab/mcp-doctor/releases/tag/v0.1.0) |
| **[`mcp-sandbox-policy`](https://github.com/dengking-lab/mcp-sandbox-policy)** | Declarative least-privilege `allow / ask / deny` policy engine, preset generator & JSONL audit logger for desktop & coding AI agents | [EN](https://dengking-lab.github.io/mcp-sandbox-policy/) · [中文](https://dengking-lab.github.io/mcp-sandbox-policy/?lang=zh) | [`v0.1.0`](https://github.com/dengking-lab/mcp-sandbox-policy/releases/tag/v0.1.0) |
| **[`glb-lint`](https://github.com/dengking-lab/glb-lint)** | Real binary GLB 2.0 parser, duplicate-material deduplicator, draw-call auditor & atomic writer (`.tmp`-safe) for AI 3D pipelines | [EN](https://dengking-lab.github.io/glb-lint/) · [中文](https://dengking-lab.github.io/glb-lint/?lang=zh) | [`v0.1.0`](https://github.com/dengking-lab/glb-lint/releases/tag/v0.1.0) |

---

## Design Principles

- **Zero dependencies** — Runs anywhere Python 3.10+ is installed; instant cold start, zero supply-chain bloat.
- **Zero-upload web tools** — All browser tools execute 100% locally in your browser with no backend or external CDN requests.
- **Built for both humans and agents** — Every repo ships with clean Markdown/HTML views for people plus CLI, stdio MCP, CI outputs (SARIF / JUnit), and reusable `SKILL.md` files for coding agents.
- **Global by default** — English-first interfaces and documentation with built-in `EN | 中文` switching.

## Quick Try

```bash
# 1. Discover genuine trending opportunities (anti-spam + issue mining)
git clone https://github.com/dengking-lab/oss-radar.git && cd oss-radar
python3 -m oss_radar scan --edition lite --days 7 --mine-issues 4

# 2. Audit any third-party agent skill before installing
git clone https://github.com/dengking-lab/skill-guard.git && cd skill-guard
python3 -m skill_guard scan ./skills --fail-on high

# 3. Health-check and profile any stdio MCP server
git clone https://github.com/dengking-lab/mcp-doctor.git && cd mcp-doctor
python3 -m mcp_doctor check -- python3 -m my_server mcp

# 4. Enforce least-privilege boundaries on agent actions
git clone https://github.com/dengking-lab/mcp-sandbox-policy.git && cd mcp-sandbox-policy
python3 -m mcp_sandbox_policy eval --preset read-only --action fs_write --target ./file.txt --strict

# 5. Inspect & deduplicate GLB 2.0 assets without Blender
git clone https://github.com/dengking-lab/glb-lint.git && cd glb-lint
python3 -m glb_lint inspect model.glb --fail-on-warn
```
