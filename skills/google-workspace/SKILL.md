---
name: google-workspace
description: Google Workspace (Gmail, Google Calendar, Google Drive, Docs, Sheets, Slides, Tasks, Contacts, Meet) workflow via official @googleworkspace/gwscli / gws CLI or workspace-mcp (Streamable HTTP / stdio MCP)
version: 1.0.0
author: octos-org
---

# Google Workspace Workflow Skill (Gmail / Calendar / Drive / Docs / Sheets)

Use this skill when the user wants to read/search/draft Gmail messages, manage Google Calendar events & availability, search/organize Google Drive files, edit Docs/Sheets/Slides, or manage Tasks and Contacts.

## Two Supported Backends

### Option A: Official Google Workspace CLI (`@googleworkspace/gwscli` / `@googleworkspace/cli`)
- Install once (requires Node.js >= 18):
  ```bash
  npm install -g @googleworkspace/gwscli
  # or community CLI with 40+ dynamic Discovery APIs:
  npm install -g @googleworkspace/cli
  ```
- Authenticate with your Google account / OAuth credentials (`gwscli auth login` or `gws auth setup`).
- Always inspect exact flags with `gwscli --help` / `gws <service> --help` before running commands.

### Option B: Google Workspace MCP Server (`google-workspace-mcp`)
- Powered by [`taylorwilsdon/google_workspace_mcp`](https://github.com/taylorwilsdon/google_workspace_mcp) (`@presto-ai/google-workspace-mcp` / `workspace-mcp`) covering Gmail, Calendar, Drive, Docs, Sheets, Slides, Forms, Tasks, Chat, and Contacts.
- **Streamable HTTP mode** (matches the `google-workspace-mcp` entry in Octos Hub at `http://127.0.0.1:8000/mcp`):
  ```bash
  GOOGLE_OAUTH_CLIENT_ID=<client_id> GOOGLE_OAUTH_CLIENT_SECRET=<client_secret> \
    npx -y @presto-ai/google-workspace-mcp --transport streamable-http --port 8000
  ```
- **Local Stdio mode** (encrypted credentials in Octos store):
  ```bash
  octos mcp add google-workspace \
    --env GOOGLE_OAUTH_CLIENT_ID=<client_id> \
    --env GOOGLE_OAUTH_CLIENT_SECRET=<client_secret> \
    -- npx -y @presto-ai/google-workspace-mcp
  ```
- *Note*: Consumer `@gmail.com` accounts require creating a free Google Cloud project with Gmail/Calendar/Drive APIs enabled and a Desktop OAuth Client ID (first run triggers browser Google Sign-In).

## Safety & Privacy Rules

- **Draft first for Gmail**: prefer creating a Gmail draft (`draft`) rather than sending email directly unless the user explicitly asks to send and confirms recipient(s), subject, and body.
- **Confirm external invites & shares**: confirm attendees before creating/canceling Calendar events, and confirm target emails/roles before changing Google Drive sharing permissions.
- **Never delete permanently without confirmation**: prefer archive/trash over permanent deletion (`delete` / `emptyTrash`).
- **Scope queries**: always pass narrow Gmail search queries (e.g. `from:... newer_than:7d`) or Drive `q` filters with bounded page sizes so context stays compact.
