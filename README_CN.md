# Octos Hub

[English](README.md) | [中文](README_CN.md)

[Octos 3.0](https://github.com/octos-org/octos) 与 [OctoSpace](https://github.com/octos-org/octospace) 的社区扩展发现目录。你可以直接在 OctoSpace（**插件 → 可安装扩展**）或通过 CLI 浏览并安装经过核验的技能包（`SKILL.md`）与 MCP 连接器。

## Octos 3.0 自定义插件标准

Octos 3.0 已弃用旧版 2.x 的 `manifest.json` 二进制插件加载器，统一采用**三层可组合标准**：

| 层级 | 标准协议 / 格式 | 提供什么能力 | 安装方式 |
|---|---|---|---|
| **1. 工具 / 执行能力** | **MCP**（Streamable HTTP 或 Stdio） | 外部 API、数据库、本地 CLI、创作引擎、机器人控制面（如 `arp-sdk`） | OctoSpace `插件 → 添加 → 添加连接器`，或官方包 `octos ext install <name>` |
| **2. 工作流 / 领域知识** | **`SKILL.md`**（+ 可选 `references/`、`agents/`、`workflows/`） | Agent 操作规程、检查清单、工具组合套路与最佳实践 | OctoSpace `插件 → 技能 → 从 URL 安装技能`，或 `octos skill install <owner/repo\|url>` |
| **3. 生命周期钩子** | **沙箱 JS 扩展**（`.octos/extensions/*.js` 或 `<data_dir>/extensions/*.js`，基于 Boa 引擎）或 Rust `AgentExtension` | `before_agent_start`、`before_tool_call`、`after_tool_result`、`before_compact` | 将 `.js` 脚本放入 `.octos/extensions/` 或 `<data_dir>/extensions/` |

## 官方扩展包（`octos ext`）

官方扩展包将纯 Rust MCP 服务与配套 `skills/*/SKILL.md` 打包在同一仓库中，支持在 OctoSpace **插件 → 官方扩展** 一键安装，或命令行安装：

```bash
octos ext list
octos ext install web-tools   # 18 引擎元搜索、深度研究、递归抓取、网页读取与浏览器（MCP）
octos ext install office      # GridCraft 表格、WordCraft 文档、PdfCraft PDF、DeckCraft 演示与排版（CLI + MCP）
octos ext install media       # FilmCraft 视频剪辑、SoundCraft 音频工作站与 EffectCraft 动效（CLI + MCP）
octos ext install creative    # FigCraft 界面设计、PhotoCraft 图像/PSD 与 VectorCraft 矢量（CLI + MCP）
octos ext install voice       # OpenAI 兼容及本地 TTS / STT 语音服务（MCP）
octos ext install channels    # 独立 IM 桥接（Telegram、Discord、飞书、企微、Matrix）
```

## 安装社区技能与 MCP 连接器

### 技能包（`SKILL.md` / 多技能仓库）

```bash
# GitHub owner/repo 简写（自动安装根目录 SKILL.md 和/或 skills/*/SKILL.md）
octos skill install octos-org/octos-robot-skills

# 锁定特定提交 SHA
octos skill install octos-org/octos-robot-skills --rev 11ad176380ebd2a343d9dd36f2e1f953d84be295

# 直接安装 raw SKILL.md 链接或本地目录
octos skill install https://raw.githubusercontent.com/owner/repo/main/SKILL.md
octos skill list
octos skill remove <name>
```

也可以在 OctoSpace **`插件 → 技能 → 从 URL 安装技能`** 中直接粘贴 `owner/repo`、GitHub 仓库链接或 `SKILL.md` 直链一键安装。

### 技能目录规范

```text
# 单技能仓库
my-skill/
  SKILL.md           # 必填（UTF-8 普通文件，<= 512 KiB，支持可选 YAML frontmatter）
  references/        # 可选参考文档（总计 <= 256 个文件、<= 16 MiB，自动跳过软链接）
  agents/            # 可选角色提示词
  workflows/         # 可选工作流定义

# 多技能仓库（自动批量导入）
my-skill-suite/
  skills/
    skill-a/SKILL.md
    skill-b/SKILL.md
```

技能目录名需为 1–64 位 ASCII 字符，以字母或数字开头（`[A-Za-z0-9][A-Za-z0-9_-]*`）。

## 提交到 Octos Hub（`discovery.json`）

OctoSpace 会从此仓库拉取 `discovery.json`。提 PR 新增条目时，必须包含 **40 位小写十六进制 `source_commit`** 与 ISO 日期 `reviewed_at`：

```json
{
  "kind": "skill",
  "name": "my-skill-suite",
  "description": "一句话说明该技能包提供的能力",
  "repo": "owner/my-skill-suite",
  "source_commit": "0123456789abcdef0123456789abcdef01234567",
  "reviewed_at": "2027-01-01",
  "permissions": "仅安装 Markdown 技能说明，不包含可执行二进制。",
  "review_summary": "已核验 SKILL.md 结构与附属参考目录。"
}
```

HTTP MCP 连接器条目需额外提供 `"kind": "connector"`、`"transport": "http"` 和 `"url"`（`https://...` 或本机环回 `http://127.0.0.1:<port>/mcp/`）。

> 依赖旧版 Octos 2.x `manifest.json` 二进制钩子的历史包（如旧版 `mofa-skills`）不再收录于 `discovery.json`。
