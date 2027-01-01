---
name: youtube
description: YouTube workflow for searching videos, fetching transcripts/subtitles, inspecting channel metadata & playlists, and analyzing video performance via YouTube Data API v3 MCP or yt-dlp
version: 1.0.0
author: octos-org
---

# YouTube Workflow Skill

Use this skill when the user wants to search YouTube videos, extract transcripts/captions, summarize long videos, inspect channel/playlist metadata, or check video analytics.

## Capabilities & Backends

1. **YouTube MCP Server (`ZubeidHendricks/youtube-mcp-server`)**:
   - Supports YouTube Data API v3 video/channel/playlist search, metadata inspection, comment reading, and caption/transcript retrieval.
   - Local Stdio setup (encrypted API key in Octos store):
     ```bash
     octos mcp add youtube \
       --env YOUTUBE_API_KEY=<your_youtube_data_api_v3_key> \
       -- npx -y youtube-mcp-server
     ```
2. **Local Transcript / Metadata Fallback (`yt-dlp`)**:
   - For public videos when only subtitles or metadata are needed without an API key:
     ```bash
     yt-dlp --skip-download --write-auto-subs --sub-lang zh-Hans,en --sub-format vtt "<video_url>"
     yt-dlp --dump-single-json --no-warnings "<video_url>"
     ```

## Workflow Guidelines

- **Summarize with timestamps**: when summarizing a YouTube video from its transcript, group key takeaways by chapter/timestamp (`MM:SS`) so the user can jump directly to relevant moments.
- **Avoid downloading large raw videos unless asked**: use `--skip-download` when only transcripts, titles, descriptions, or chapters are needed.
- **Verify write actions**: if OAuth upload/comment/playlist-edit scopes are enabled, confirm title, visibility (`private`/`unlisted`/`public`), and target channel before modifying anything.
