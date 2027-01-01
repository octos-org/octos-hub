# Octos Hub

[English](README.md) | [中文](README_CN.md)

Community discovery registry for [Octos 3.0](https://github.com/octos-org/octos) and [OctoSpace](https://github.com/octos-org/octospace). Browse and install reviewed skills (`SKILL.md`) and MCP connectors directly from OctoSpace (`Plugins` → `Available to install`) or via CLI.

## Octos 3.0 Custom Plugin Standard

Octos 3.0 replaces legacy v2 `manifest.json` binary plugins with **three composable standard layers**:

| Layer | Standard | What it provides | How to install |
|---|---|---|---|
| **1. Tools / Capabilities** | **MCP** (Streamable HTTP or Stdio) | External APIs, databases, local CLIs, craft engines, robot gateways (`arp-sdk`) | OctoSpace `Plugins → Add → Add connector`, or `octos ext install <name>` for official bundles |
| **2. Workflows / Knowledge** | **`SKILL.md`** (`SKILL.md` + optional `references/`, `agents/`, `workflows/`) | Agent playbooks, checklists, domain conventions, multi-step recipes | OctoSpace `Plugins → Skills → Install skill from URL`, or `octos skill install <owner/repo\|url>` |
| **3. Lifecycle Hooks** | **Hermetic JS Extensions** (`.octos/extensions/*.js` or `<data_dir>/extensions/*.js` on Boa) or Rust `AgentExtension` | `before_agent_start`, `before_tool_call`, `after_tool_result`, `before_compact` | Drop `.js` script into `.octos/extensions/` or `<data_dir>/extensions/` |

## Official Extension Bundles (`octos ext`)

Official bundles ship a compiled Rust MCP server + bundled `skills/*/SKILL.md` in one repo and can be installed with one click in OctoSpace (`Plugins → Official extensions`) or via CLI:

```bash
octos ext list
octos ext install web-tools   # Metasearch, deep research, crawl, fetch & browser (MCP)
octos ext install office      # GridCraft XLSX, WordCraft DOCX, PdfCraft PDF, DeckCraft PPTX, DesignCraft (CLI + MCP)
octos ext install media       # FilmCraft NLE, SoundCraft DAW, EffectCraft motion graphics (CLI + MCP)
octos ext install creative    # FigCraft UI/UX, PhotoCraft raster/PSD, VectorCraft SVG (CLI + MCP)
octos ext install voice       # OpenAI-compatible & local TTS / STT voice server (MCP)
octos ext install channels    # Standalone IM bridge (Telegram, Discord, Feishu, WeCom, Matrix)
```

## Installing Community Skills & Connectors

### Skills (`SKILL.md` / Multi-skill Repos)

```bash
# GitHub owner/repo shorthand (installs root SKILL.md and/or skills/*/SKILL.md)
octos skill install octos-org/octos-robot-skills

# Pin a specific commit SHA
octos skill install octos-org/octos-robot-skills --rev 11ad176380ebd2a343d9dd36f2e1f953d84be295

# Direct raw SKILL.md URL or local directory
octos skill install https://raw.githubusercontent.com/owner/repo/main/SKILL.md
octos skill list
octos skill remove <name>
```

Or paste any `owner/repo`, GitHub URL, or raw `SKILL.md` URL in OctoSpace **`Plugins → Skills → Install skill from URL`**.

### Skill Layout Requirements

```text
# Single-skill repo
my-skill/
  SKILL.md           # Required (UTF-8 regular file, <= 512 KiB, optional YAML frontmatter)
  references/        # Optional companion docs (<= 256 files, <= 16 MiB total, symlinks skipped)
  agents/            # Optional agent role prompts
  workflows/         # Optional workflow definitions

# Multi-skill repo (installed automatically as a bundle)
my-skill-suite/
  skills/
    skill-a/SKILL.md
    skill-b/SKILL.md
```

Skill names must be 1–64 ASCII characters starting with a letter or digit (`[A-Za-z0-9][A-Za-z0-9_-]*`).

## Publishing to Octos Hub (`discovery.json`)

OctoSpace fetches `discovery.json` from this repository. Open a PR adding an entry with a **40-character pinned `source_commit`** and ISO `reviewed_at` date:

```json
{
  "kind": "skill",
  "name": "my-skill-suite",
  "description": "One-line description of what this skill bundle adds",
  "repo": "owner/my-skill-suite",
  "source_commit": "0123456789abcdef0123456789abcdef01234567",
  "reviewed_at": "2027-01-01",
  "permissions": "Markdown skill instructions only (no executable binaries).",
  "review_summary": "Verified SKILL.md layout and companion references."
}
```

For an HTTP MCP connector entry, set `"kind": "connector"`, `"transport": "http"`, and `"url": "https://..."` (or loopback `http://127.0.0.1:<port>/mcp/`).

> Legacy Octos 2.x packages using `manifest.json` binary hooks (such as `mofa-skills`) are no longer listed in `discovery.json`.
