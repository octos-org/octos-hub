---
name: medium
description: Medium workflow for reading author/publication RSS feeds, researching articles, formatting Markdown posts, and creating drafts via Medium MCP
version: 1.0.0
author: octos-org
---

# Medium Workflow Skill

Use this skill when reading Medium feeds/articles or preparing and publishing Markdown drafts to Medium.

## Capabilities & Real-World API Constraints

- **Reading public articles & feeds (no auth needed)**:
  - Author RSS feed: `https://medium.com/feed/@<username>`
  - Publication RSS feed: `https://medium.com/feed/<publication-slug>`
  - Tag feed: `https://medium.com/feed/tag/<tag>`
  - Use Octos `web-tools` (`web_fetch`) to pull and parse RSS XML cleanly.
- **Publishing drafts via Medium MCP**:
  - Medium closed self-service issuance of new legacy Integration Tokens for newer accounts.
  - If you already hold a legacy `MEDIUM_ACCESS_TOKEN`, connect [`Dishant27/medium-mcp-server`](https://github.com/Dishant27/medium-mcp-server) via local stdio:
    ```bash
    octos mcp add medium \
      --env MEDIUM_ACCESS_TOKEN=<your_legacy_token> \
      -- npx -y medium-mcp-server
    ```
  - Otherwise, prepare clean Medium-ready Markdown (H1 title, subtitle, canonical URL, <= 5 tags, inline image links) and use browser-assisted draft creation or Medium's Story Import.

## Safety & Publishing Rules

- **Draft-only by default**: always set `publishStatus: "draft"` when creating stories through the API; never publish live (`public`) without explicit user confirmation of title, tags, canonical URL, and publication target.
- **Respect paywalls**: never attempt to bypass member-only paywalls or anti-bot gates.
