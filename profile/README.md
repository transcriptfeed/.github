# TranscriptFeed — YouTube Transcript API (v1.0)

Live REST and Streamable HTTP MCP API delivering structured public YouTube transcripts, playback timestamps, chapter-aware RAG chunks, opt-in AI speech-to-text fallback, public channel/playlist/search/comments data, and managed upload webhooks in **JSON**, **Markdown**, **SRT**, and **plain text**.

This organization hosts the public machine-readable specifications, schemas, and discovery artifacts for [https://transcriptfeed.com](https://transcriptfeed.com). Product source code remains private.

## Highlights

- **REST API (`v1.0.0`, 14 `/v1/*` routes):** Single & synchronous 100-video batch transcripts (`video_ids`, `playlist`, or `channel`), video metadata, channel uploads, 0-credit direct RSS (`/v1/youtube/channel/latest`), playlists, search, top-level comments, and Channel Monitors (Beta) with HMAC-SHA256 HTTPS webhooks.
- **Streamable HTTP MCP (`/mcp`):** 9 read-only closed-schema tools over JSON-RPC 2.0 (`protocolVersion 2025-03-26`) at `https://transcriptfeed.com/mcp` for Claude Code, Cursor, Codex, and n8n.
- **Deterministic Credit Pricing (Non-Expiring PAYG):**
  - **Free Trial:** `100 cr` for 90 days (no credit card required).
  - **One-Time Credit Packs:** Starter `$10 / 5K cr` (`$2.00/1K`), Growth `$35 / 25K cr` (`$1.40/1K`), Pro `$110 / 100K cr` (`$1.10/1K`), Scale `$450 / 500K cr` (`$0.90/1K`) — `$0.90–$2.00/1K` live, paid credits never expire.
  - **Action Rates:** `1 cr` live · `0.5 cr` cached (`X-Cache: HIT`, 50% discount) · `0 cr` confirmed 4xx/5xx errors, missing captions (`stt_fallback=false`), disabled comments, and direct RSS (within daily tier caps).
  - **Opt-In STT Fallback:** `6 cr/min` (`0.1 cr/s`, 10s minimum, up to 45 minutes on paid packs when active).
  - **Channel Monitors (Beta):** `0.125 cr/poll` scheduled RSS polling (including empty polls), with optional paid `auto_transcript` (`1 cr` live / `0.5 cr` cached).

## Explore

- **Official Site & Workbench:** [https://transcriptfeed.com](https://transcriptfeed.com)
- **REST API Reference:** [https://transcriptfeed.com/docs](https://transcriptfeed.com/docs)
- **Pricing & Credit Packs:** [https://transcriptfeed.com/pricing](https://transcriptfeed.com/pricing)
- **MCP Server Setup Guide:** [https://transcriptfeed.com/mcp-guide](https://transcriptfeed.com/mcp-guide)
- **System Status:** [https://transcriptfeed.com/status](https://transcriptfeed.com/status)
- **Free Quota Calculator & Browser RAG Chunker:** [https://transcriptfeed.com/tools/quota-calculator](https://transcriptfeed.com/tools/quota-calculator)
- **RAG Chunking Guide:** [https://transcriptfeed.com/guides/youtube-transcripts-for-rag](https://transcriptfeed.com/guides/youtube-transcripts-for-rag)
- **OpenAPI 3.1 Spec:** [https://transcriptfeed.com/openapi.json](https://transcriptfeed.com/openapi.json)
- **LLM Index (`llms.txt`):** [https://transcriptfeed.com/llms.txt](https://transcriptfeed.com/llms.txt)
- **MCP Server Card:** [https://transcriptfeed.com/.well-known/mcp/server-card.json](https://transcriptfeed.com/.well-known/mcp/server-card.json)
- **Public Specs Repository:** [https://github.com/transcriptfeed/docs](https://github.com/transcriptfeed/docs)

## Independence & Contact

TranscriptFeed is an independent API project unaffiliated with Google LLC or YouTube.

Support: `support@transcriptfeed.com` · Security: `security@transcriptfeed.com`
