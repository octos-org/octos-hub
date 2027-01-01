---
name: wecom
description: Enterprise WeChat (WeCom / 企业微信) workflow via official @wecom/cli covering messages, enterprise mail, docs, sheets, smartsheets, smartpages, slides, calendar, meetings, todos, WeDrive disk, and contacts
version: 1.0.0
author: octos-org
---

# Enterprise WeChat (WeCom / 企业微信) Workflow Skill

Use this skill whenever the user wants to work with Enterprise WeChat (企业微信) messages, enterprise mail, online docs/sheets/smartsheets/smartpages/slides, calendar schedules, online meetings (including transcripts & minutes), todos, WeDrive (微盘), or corporate contacts through the official **`@wecom/cli`** (`wecom-cli`, [`WecomTeam/wecom-cli`](https://github.com/WecomTeam/wecom-cli)).

## Prerequisites & Auth Check

Before running any business command, verify CLI installation and authorization:

```bash
wecom-cli --version
wecom-cli auth show --status
```

- If `wecom-cli` is missing or older than `1.2.1`, install/upgrade it (requires Node.js >= 18):
  ```bash
  npm install -g @wecom/cli
  ```
- If `wecom-cli auth show --status` prints `unauthorized`, initialize credentials via QR-code login (runs once):
  ```bash
  wecom-cli auth init --noninteractive
  ```
  Wait for the user to scan the authorization QR code / link with Enterprise WeChat, then re-verify `wecom-cli auth show --status` returns `authorized`.
- Use `wecom-cli doctor` to diagnose environment, credential, or network issues.

## Core Subcommands

Always run `wecom-cli <subcommand> --help` (and `wecom-cli <subcommand> <action> --help`) before constructing flags rather than guessing parameter names.

| Subcommand | Capability |
|---|---|
| `wecom-cli contact` | Search corporate directory by name, pinyin, or alias; inspect department/title |
| `wecom-cli chat` | List recent conversations and inspect conversation messages |
| `wecom-cli message` | Send Markdown, text, image, file, voice, or video messages to recent chats |
| `wecom-cli mail` | Search enterprise emails, read body/attachments, send, reply, or forward mail |
| `wecom-cli doc` | Create, import, search, rename, manage permissions, and read/write online Word docs |
| `wecom-cli sheet` | Create/import online spreadsheets, read/update/append cells, manage worksheets |
| `wecom-cli smartsheet` | Create & manage smartsheets (sub-tables, fields, records, views, dashboard charts) |
| `wecom-cli smartpage` | Create, organize, and edit smart documents / page trees / content blocks (default for unspecified docs) |
| `wecom-cli slide` | Create, edit, and import online PPT / slide decks |
| `wecom-cli calendar` | Create, list, search, update, cancel calendar events; check free/busy and book meeting rooms |
| `wecom-cli meeting` | Schedule, update, cancel, and query online meetings; fetch meeting minutes & full transcripts |
| `wecom-cli todo` | Create, list, update, assign, and complete todos |
| `wecom-cli disk` | Search, list, upload, download, and rename WeDrive (微盘) files and folders |
| `wecom-cli media` | Upload or download media files (`media_id`) for messages |

## Disambiguation & Safety Rules

- **Calendar vs. Online Meeting**: if the user says "约个会 / 安排个会" without specifying whether an online meeting link is needed, ask whether they want a plain calendar event (`calendar`) or an online meeting with a meeting ID/link (`meeting`). When querying ("最近有什么会"), check both `calendar` and `meeting` and merge the results.
- **Verify recipients before external actions**: confirm recipients, subject, and target chat/email before sending messages (`message`), sending/replying/forwarding emails (`mail`), canceling meetings/events, or granting document permissions.
- **Never expose raw internal IDs unless needed**: present human-readable names, titles, times, and clickable links in summaries.
