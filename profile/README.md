# TranscriptFeed

**YouTube Transcript API & Streamable HTTP MCP Server for RAG Pipelines and AI Agents.**

Extract timestamped captions (`JSON`, `Markdown`, `SRT`, `plain text`) and deterministic chapter-aware RAG chunks from public YouTube videos with playback citation URLs, synchronous 100-video playlist/channel batching, metadata, search, comments, 0-credit direct RSS polling, Channel Monitors (Beta), and opt-in Whisper STT fallback.

- **Website:** [https://transcriptfeed.com](https://transcriptfeed.com)
- **API Docs & OpenAPI 3.1:** [https://transcriptfeed.com/docs](https://transcriptfeed.com/docs) · [OpenAPI JSON](https://transcriptfeed.com/openapi.json) · [llms.txt](https://transcriptfeed.com/llms.txt)
- **Pricing:** [https://transcriptfeed.com/pricing](https://transcriptfeed.com/pricing)
- **MCP Setup Guide:** [https://transcriptfeed.com/mcp-guide](https://transcriptfeed.com/mcp-guide) (`POST https://transcriptfeed.com/mcp`)
- **Official MCP Registry:** [`io.github.transcriptfeed/transcriptfeed-mcp` (`v0.1.0`)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.transcriptfeed%2Ftranscriptfeed-mcp/versions/0.1.0)
- **Live Status:** [https://transcriptfeed.com/status](https://transcriptfeed.com/status)
- **Tools & Guides:** [Quota Calculator & Browser RAG Chunker](https://transcriptfeed.com/tools/quota-calculator) · [RAG Chunking Guide](https://transcriptfeed.com/guides/youtube-transcripts-for-rag)

## Official Repositories, SDKs & Integrations

| Package / Repo | Description | Install / Quick Link |
| --- | --- | --- |
| [`transcriptfeed/docs`](https://github.com/transcriptfeed/docs) | CC-BY-4.0 public OpenAPI 3.1 spec, `llms.txt`, active MCP server card, and canonical guide summaries | [Guides](https://github.com/transcriptfeed/docs/tree/main/guides) |
| [`transcriptfeed/transcriptfeed-mcp`](https://github.com/transcriptfeed/transcriptfeed-mcp) | MIT MCP stdio proxy, CLI, `server.json`, `glama.json`, and 2 Agent Skills | `npx skills add transcriptfeed/transcriptfeed-mcp` |
| [`transcriptfeed/transcriptfeed-go`](https://github.com/transcriptfeed/transcriptfeed-go) | Zero-dependency Go stdlib REST SDK (`v0.1.0`) | [`pkg.go.dev`](https://pkg.go.dev/github.com/transcriptfeed/transcriptfeed-go) |
| [`transcriptfeed/transcriptfeed-python`](https://github.com/transcriptfeed/transcriptfeed-python) | Sync & async (`httpx`) Python SDK (`v0.1.0`) + runnable RAG notebook | [Open in Colab](https://colab.research.google.com/github/transcriptfeed/transcriptfeed-python/blob/main/notebooks/youtube_transcript_rag_pipeline.ipynb) |
| [`transcriptfeed/transcriptfeed-js`](https://github.com/transcriptfeed/transcriptfeed-js) | Zero-dependency native `fetch` TypeScript/JS SDK (`v0.1.0`, ESM + JSR config) | `npm install github:transcriptfeed/transcriptfeed-js#v0.1.0` |
| [`transcriptfeed/n8n-nodes-transcriptfeed`](https://github.com/transcriptfeed/n8n-nodes-transcriptfeed) | MIT n8n community node (`usableAsTool: true`) + 2 workflow templates | [Workflows](https://github.com/transcriptfeed/n8n-nodes-transcriptfeed/tree/main/workflows) |
| [`transcriptfeed/dify-plugin-transcriptfeed`](https://github.com/transcriptfeed/dify-plugin-transcriptfeed) | MIT 8-tool Dify plugin (`v0.1.0`, 0-credit `/v1/account` auth validation) | [Dify Marketplace](https://marketplace.dify.ai/plugin/transcriptfeed/transcriptfeed) ([PR #4567](https://github.com/langgenius/dify-plugins/pull/4567)) |

## Pricing Summary (Option B — Non-Expiring PAYG)

- **Free Trial:** `100` credits for `90` days (no card required)
- **Credit Packs:** Starter `$10` (`5,000 cr`, `$2.00/1K`) · Growth `$35` (`25,000 cr`, `$1.40/1K`) · Pro `$110` (`100,000 cr`, `$1.10/1K`) · Scale `$450` (`500,000 cr`, `$0.90/1K`)
- **Tier Retention:** Paid credits never expire; capacity tiers (QPS/concurrency/monitors) stay active via either 180-day qualifying spend or holding `5K / 25K / 100K / 250K` remaining paid credits
- **Fair Billing:** `0.5 cr` cache hits (`X-Cache: HIT`) · `0 cr` confirmed `4xx/5xx` errors, disabled comments, and direct RSS polling · `6 cr/min` opt-in Whisper STT (`0.1 cr/s`, 10s min, up to 45m) · `0.125 cr/poll` Channel Monitors (Beta, HMAC-SHA256 HTTPS webhooks)

---

*TranscriptFeed is an independent software service unaffiliated with Google LLC or YouTube.*
