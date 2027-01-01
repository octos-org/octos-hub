---
name: wechat-mp
description: WeChat Official Account (微信公众号) MCP workflow for drafts, article publishing, permanent/temporary media assets, followers & tags, article comments, messaging, and analytics via wechat-official-account-mcp
version: 1.0.0
author: octos-org
---

# WeChat Official Account (微信公众号) Workflow Skill

Use this skill when managing a WeChat Official Account (微信公众号) through **`wechat-official-account-mcp`** (`wechat-mcp`, [`xwang152-jack/wechat-official-account-mcp`](https://github.com/xwang152-jack/wechat-official-account-mcp)).

## Capabilities (14 Read/Write-Separated Tools, 101 Actions)

- **Action Discovery & Generic Dispatch**:
  - `search_actions` — discover exact action IDs, read/write mode (`r`/`w`/`d`), and parameter schemas before invoking domain actions
  - `execute_read_action` / `execute_write_action` — invoke discovered read-only or mutating actions
- **Content (Drafts & Publishing)**:
  - `wechat_content_read` — list/count/inspect drafts (`{"action":"count"}` is ideal for connectivity checks) and published articles
  - `wechat_content_write` — create/update/delete drafts, submit drafts for publishing (freepublish)
- **Media Assets (Covers & Inline Images)**:
  - `wechat_media_read` / `wechat_media_write` — list, inspect, upload, and delete permanent/temporary media and article inline images (`filePath` for local stdio, Base64 `fileData` for HTTP)
- **Audience (Followers, Tags & Blacklist)**:
  - `wechat_audience_read` / `wechat_audience_write` — query follower counts/profiles, manage user tags and blacklists
- **Engagement (Article Comments)**:
  - `wechat_engagement_read` / `wechat_engagement_write` — list comments, mark featured (精选), reply, or moderate comments
- **Messaging (Template / Customer Service / Mass Broadcast)**:
  - `wechat_messaging_read` / `wechat_messaging_write` — inspect templates/quota and send template, customer-service, subscription, or broadcast messages
- **Analytics**:
  - `wechat_statistics` — retrieve article read/share stats (`get_article_read`, `get_article_share`), user growth, message, and API call statistics

## Setup & Authentication

1. Obtain `AppID` and `AppSecret` in WeChat MP Console (**设置与开发 → 基本配置**), and **add your machine's outbound public IP to the IP whitelist (IP 白名单)**.
2. Connect via **Local Stdio** (credentials encrypted in Octos store):
   ```bash
   npm install -g wechat-official-account-mcp
   octos mcp add wechat-mp \
     --env WECHAT_APP_ID=<your_app_id> \
     --env WECHAT_APP_SECRET=<your_app_secret> \
     -- wechat-mcp mcp
   ```
   Or connect via **Streamable HTTP** (`wechat-mp-mcp` in OctoSpace Hub):
   ```bash
   WECHAT_APP_ID=<your_app_id> WECHAT_APP_SECRET=<your_app_secret> MCP_HTTP_TOKEN=<secret_token> \
     wechat-mcp mcp -m http --host 127.0.0.1 -p 3001
   ```
   Then add `http://127.0.0.1:3001/mcp` in OctoSpace (`Plugins → Add → Add connector`) with **Auth: Bearer Token** set to `MCP_HTTP_TOKEN`.
3. Verify connectivity with `wechat_content_read` (`{"action":"count"}`).

## Safety & Publishing Rules

- **Draft-first workflow**: always upload cover/inline images via `wechat_media_write` and save articles to the **draft box** (`wechat_content_write`) first so the user can preview formatting on WeChat.
- **Explicit confirmation before irreversible writes**: NEVER trigger freepublish, mass broadcast (`wechat_messaging_write`), or permanent deletion (`d` actions) without explicit user approval after showing title, summary, and target audience.
- **Check action schemas first**: call `search_actions` when unsure about an action's exact parameter names. If WeChat returns error `40164` (invalid IP), report the exact outbound IP from the error message so the user can add it to the MP IP whitelist.
