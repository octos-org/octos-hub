---
name: feishu
description: Feishu / Lark OpenAPI MCP workflow for cloud docs (Docx/Wiki), Bitable multi-dimensional tables, Calendar events, Tasks, Contacts, and IM messages via @larksuiteoapi/lark-mcp
version: 1.0.0
author: octos-org
---

# Feishu / Lark Workflow Skill

Use this skill when working with Feishu (飞书, `https://open.feishu.cn`) or international Lark (`https://open.larksuite.com`) resources through the official **`@larksuiteoapi/lark-mcp`** MCP server (`feishu-mcp`).

## Capabilities (Official Presets)

- **Cloud Docs & Wiki (`preset.doc.default`)**:
  - Search documents (`docx_builtin_search`) and wiki nodes (`wiki_v1_node_search`)
  - Read raw document text (`docx_v1_document_rawContent`) and inspect wiki spaces (`wiki_v2_space_getNode`)
  - Import Markdown/HTML into new Feishu cloud docs (`docx_builtin_import`) and grant collaborator access (`drive_v1_permissionMember_create`)
  - *Note*: Direct in-place block editing and binary file upload/download are not exposed by `lark-mcp` yet; import a new doc or share artifacts via the IM channel bridge when delivering files.
- **Bitable / Multi-dimensional Tables (`preset.base.default`)**:
  - List tables & fields (`bitable_v1_appTable_list`, `bitable_v1_appTableField_list`)
  - Search, create, batch-create, and update records (`bitable_v1_appTableRecord_search/create/batchCreate/update`)
- **Calendar & Tasks (`preset.calendar.default`, `preset.task.default`)**:
  - Check primary calendar & free/busy availability (`calendar_v4_calendar_primary`, `calendar_v4_freebusy_list`)
  - Create, read, and update calendar events (`calendar_v4_calendarEvent_create/get/patch`)
  - Create tasks, add members, and set reminders (`task_v2_task_create/patch/addMembers/addReminders`)
- **IM & Contacts (`preset.im.default`)**:
  - List/search group chats, inspect chat members, read chat message history (`im_v1_message_list`), and send messages (`im_v1_message_create`)
  - Resolve user IDs from emails/mobiles (`contact_v3_user_batchGetId`)

## Authentication Modes

1. **App Identity (`tenant_access_token`)**: works immediately with `App ID` + `App Secret` for bot-accessible chats, shared bases, and app-owned docs.
2. **User Identity (`user_access_token` / `--oauth`)**: required for personal cloud docs search (`docx_builtin_search`), personal calendar, and private wiki nodes. Run once in terminal:
   ```bash
   npx -y @larksuiteoapi/lark-mcp login -a <app_id> -s <app_secret>
   ```
   Or start `lark-mcp` in Streamable HTTP OAuth mode (`-m streamable -p 3000 --oauth --token-mode user_access_token`) and authorize via OctoSpace's MCP OAuth button.

## Safety & Hygiene Rules

- **Verify recipients before sending**: confirm target `chat_id` / `open_id` / calendar attendees before calling `im_v1_message_create`, `calendar_v4_calendarEvent_create`, or `drive_v1_permissionMember_create`.
- **Inspect table schema first**: always call `bitable_v1_appTableField_list` before creating or updating Bitable records so field names and value types match exactly.
- **Respect permissions**: if an API returns permission denied (`99991672` / missing scope), report the exact required Feishu Open Platform scope name to the user rather than retrying in a loop.
