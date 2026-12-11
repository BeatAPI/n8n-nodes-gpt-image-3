<p align="center">
  <img src="assets/banner.svg" alt="n8n-nodes-gpt-image-3 by BeatAPI" width="100%" />
</p>

# n8n-nodes-gpt-image-3 — GPT Image 3 (Aurora) / GPT Image 3 n8n Community Node (by BeatAPI)

[![CI](https://github.com/BeatAPI/n8n-nodes-gpt-image-3/actions/workflows/ci.yml/badge.svg)](https://github.com/BeatAPI/n8n-nodes-gpt-image-3/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/BeatAPI/n8n-nodes-gpt-image-3?style=flat-square&color=1258ff)](https://github.com/BeatAPI/n8n-nodes-gpt-image-3/releases)
[![Powered by BeatAPI](https://img.shields.io/badge/Powered%20by-BeatAPI-1258ff?style=flat-square)](https://beatapi.io/gpt-image-2-6-api)
[![n8n Community Node](https://img.shields.io/badge/n8n-Community%20Node-ff6d5a?style=flat-square)](https://github.com/BeatAPI/n8n-nodes-gpt-image-3)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

> **Watchlist Notice:** OpenAI has not published a public GPT Image 3 API yet (see our coverage on [beatapi.io/blog/gpt-image-3-aurora-leaks](https://beatapi.io/blog/gpt-image-3-aurora-leaks)). This repository does not fabricate GPT Image 3 specs or pricing: it ships production-tested integrations targeting BeatAPI’s live **GPT Image 2.6 Flare Beta** (`gpt-image-2.6-flare-beta`) and **Sunburst Beta** (`gpt-image-2.6-sunburst-beta`) endpoints today (1K **$0.013**, 2K **$0.022**, 4K **$0.03**, GIF **$0.04**, up to 16 reference images), with `BEATAPI_MODEL` ready for Day-0 switching when GPT Image 3 launches.

Automate **GPT Image 3 (Aurora) / GPT Image 3** (`gpt-image-2.6-flare-beta`) generation pipelines directly inside **n8n** with automatic `Idempotency-Key` headers, built-in asynchronous polling, a single **BeatAPI API** Bearer credential, and a ready-to-import workflow JSON template.

- **Model Page & Docs:** [beatapi.io/gpt-image-2-6-api](https://beatapi.io/gpt-image-2-6-api)
- **66+ Verified Prompt Gallery (EN/ZH/JA):** [beatapi.io/gpt-image-2-6-prompts](https://beatapi.io/gpt-image-2-6-prompts)
- **Official Launch & SDK 3.8.0 Guide:** [GPT Image 3 (Aurora) Leaks & Release Watch — BeatAPI Analysis](https://beatapi.io/blog/gpt-image-3-aurora-leaks)
- **All BeatAPI Models:** [beatapi.io/models](https://beatapi.io/models)
- **Get a BeatAPI API Key:** [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys)

## Architecture

```mermaid
flowchart LR
  A["n8n Trigger & Workflow Items"] --> B["BeatAPI GPT Image 3 n8n Node"]
  B -->|"Optional local media"| C["POST /v1/files"]
  C -->|"Public HTTPS URL"| B
  B -->|"Idempotency-Key + model=gpt-image-2.6-flare-beta"| D["POST /v1/images/tasks"]
  D -->|"task_id"| E["Poll GET /v1/tasks/{id} or Webhook"]
  E -->|"succeeded"| F["PNG / JPEG Image URL + Usage Receipt"]
  E -->|"failed / moderated"| G["100% Automatic Refund"]
```

## Supported Operations

| Operation | BeatAPI Endpoint | Description |
| --- | --- | --- |
| **Generate / Edit Image** (`generate`) | `POST /v1/images/tasks` | Generate 1K–4K images or edit up to 16 comma-separated reference image URLs. |
| **Get Task Result** (`getTask`) | `GET /v1/tasks/{task_id}` | Fetch status, output PNG/JPEG URL, and billing metadata for an existing task ID. |

## Build & Install in Self-Hosted n8n

```bash
git clone https://github.com/BeatAPI/n8n-nodes-gpt-image-3.git
cd n8n-nodes-gpt-image-3
npm install
npm run build
node tests/verify-package.mjs
```

Link or install into your n8n custom nodes folder (`~/.n8n/custom`), then restart n8n:

```bash
mkdir -p ~/.n8n/custom && cd ~/.n8n/custom
npm install /path/to/n8n-nodes-gpt-image-3
```

## Credentials Setup

1. Create a BeatAPI API key at [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys).
2. In n8n, go to **Credentials → New Credential → BeatAPI API**.
3. Paste your Bearer API key (Gateway Base URL defaults to `https://api.beatapi.io`).
4. Click **Test** — n8n verifies the credential live against `GET /v1/usage`.

## Ready-to-Import n8n Workflow

Import [`workflows/quickstart-workflow.json`](workflows/quickstart-workflow.json) directly inside n8n (**Workflows → Import from File**), select your **BeatAPI API** credential, and click **Execute Workflow**.

## Production Prompt & Workflow Cookbook (GPT Image 2.6 / GPT Image 3 Aurora Watchlist)

Live `gpt-image-2.6-flare-beta` and `gpt-image-2.6-sunburst-beta` on BeatAPI cut flat-rate 4K generation by **up to 74%** vs token-billed rates while supporting up to **16 reference images** and **animated GIFs**:

### Recipe 1: 16-Reference Brand & Character Composition
- Supply up to 16 PNG/JPEG/WebP reference images via `images` on `gpt-image-2.6-flare-beta` (**1K $0.013 · 2K $0.022 · 4K $0.03**):
  > *"Isometric retail flagship store displaying the packaging designs from images 1–6 on minimalist oak shelves, warm museum lighting, crisp readable label typography."*

### Recipe 2: Text-to-Animated-GIF Motion Previews (`$0.04`)
- Set `output_format: "gif"` and **omit `images`, `resolution`, and `aspect_ratio`** (strict OpenAPI rule):
  > *"Minimalist matte-black espresso machine smoothly dispensing golden crema into a clear glass cup, looping subtle steam motion."*

### Recipe 3: Flare vs Sunburst Aesthetic Comparison
- Run the exact same prompt on `gpt-image-2.6-flare-beta` (**$0.013–$0.03**) and `gpt-image-2.6-sunburst-beta` (**$0.015–$0.035**) using one BeatAPI key to pick the best lighting and color palette.

## Why Use BeatAPI for GPT Image 3?

| Capability | BeatAPI (`gpt-image-2.6-flare-beta`) | Typical Third-Party Wrappers |
| --- | --- | --- |
| **Verified Pay-As-You-Go Rates** | 1K (gpt-image-2.6-flare-beta): **$0.013**/img · 2K (gpt-image-2.6-flare-beta): **$0.022**/img · 4K (gpt-image-2.6-flare-beta): **$0.03**/img | Often marked up or bundled into expiring credits |
| **Pricing Benchmark** | Token-billed GPT Image 2.6 Flare estimates: $0.0338 (1K), $0.0687 (2K), $0.1142 (4K) — Flare Beta saves up to 74% | Opaque credit multipliers |
| **Failed / Moderated Jobs** | **100% automatic refund** to balance | Frequently non-refundable |
| **Idempotency & Retries** | Native `Idempotency-Key` header prevents duplicate charges | Rare or manual |
| **Unified Multi-Model Gateway** | One Bearer key unlocks image, video, audio, and LLM routes on `api.beatapi.io` | Separate keys & schemas per vendor |
| **Zero-Code Day-0 Upgrade** | Override `BEATAPI_MODEL` when next-gen model ID ships | Hardcoded routes require rewrites |

## Verified Live BeatAPI Pricing

| Tier | BeatAPI Rate | Notes |
| --- | --- | --- |
| `1K (gpt-image-2.6-flare-beta)` | **$0.013** / image | 62% below token-billed 1K ($0.0338) |
| `2K (gpt-image-2.6-flare-beta)` | **$0.022** / image | 68% below token-billed 2K ($0.0687) |
| `4K (gpt-image-2.6-flare-beta)` | **$0.03** / image | 74% below token-billed 4K ($0.1142) |
| `GIF (gpt-image-2.6-flare-beta)` | **$0.04** / image | Animated GIF from text prompt alone (no images/resolution) |
| `1K–4K (gpt-image-2.6-sunburst-beta)` | **$0.015** / image | 1K $0.015 · 2K $0.025 · 4K $0.035 · GIF $0.04 |

## Live Gateway Contract & Practical Notes

- **Gateway Base URL:** `https://api.beatapi.io`
- **Create Task Endpoint:** `POST /v1/images/tasks`
- **Task Status Endpoint:** `GET /v1/tasks/{task_id}`
- **Media Upload Endpoint:** `POST /v1/files` (raw binary body + exact `Content-Type` + explicit `Content-Length`)
- **Default Live Model:** `gpt-image-2.6-flare-beta` (selectable live models: `gpt-image-2.6-flare-beta`, `gpt-image-2.6-sunburst-beta`, `gpt-image-2.6-flare`, `gpt-image-2.6-sunburst`, `gpt-image-2.5-flare`)
- Accepts up to 16 public HTTPS PNG/JPEG/WebP reference images via `images` for multi-subject editing and brand consistency.
- Supports `output_format: "png"` (still) or `"gif"` (short animation); when `output_format: "gif"`, omit `images`, `resolution`, `aspect_ratio`, and `size` (strict OpenAPI rule).
- Flare (`gpt-image-2.6-flare-beta`) and Sunburst (`gpt-image-2.6-sunburst-beta`) share the exact same schema; switch via `model` or `BEATAPI_MODEL` anytime.
- Never send `output_format: "jpeg"` — GPT Image 2.6 strictly outputs `png` or `gif`.

## Troubleshooting & HTTP Status Codes

| HTTP Status | Meaning | How to Fix |
| --- | --- | --- |
| `401 Unauthorized` | Missing or invalid `BEATAPI_API_KEY` | Generate or rotate your Bearer key at [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys). |
| `402 Payment Required` | Insufficient USD balance for selected tier | Top up your BeatAPI balance; failed jobs are refunded automatically. |
| `413 / 415` | Upload file exceeds size limit or unsupported MIME | Keep images/audio ≤ 50 MB and videos ≤ 100 MB; send raw bytes with exact `Content-Type` & `Content-Length`. |
| `422 Unprocessable Entity` | Parameter outside live model contract | Verify resolution, aspect ratio, duration, and reference counts against the live model spec. |
| `429 Too Many Requests` | Short-term burst rate limit hit | Respect `Retry-After` and reuse the same `Idempotency-Key` when retrying safely. |
| `status: "failed"` | Upstream render or safety check failed | Inspect `task.error.message`; BeatAPI automatically refunds failed tasks. |

## Frequently Asked Questions (FAQ)

### 1. Is GPT Image 3 (Aurora) / GPT Image 3 officially released yet?
No. OpenAI (GPT Image) has not launched a confirmed public `gpt-image-3` API endpoint yet. Rather than shipping fake placeholders, this n8n community node runs today against BeatAPI’s live **`gpt-image-2.6-flare-beta`** production route and lets you switch on Day 0 via `BEATAPI_MODEL`.

### 2. How much does it cost to run GPT Image 3 via BeatAPI?
Live GPT Image 2.6 Flare Beta on BeatAPI: 1K $0.013 · 2K $0.022 · 4K $0.03 · animated GIF $0.04 (up to 74% off token-billed 4K). There is no monthly seat subscription—you only pay for succeeded output images.

### 3. How do I switch models when a new GPT Image 3 model ID launches?
Set `BEATAPI_MODEL=<new-model-id>` (or pass the `model` parameter directly in your n8n community node). Because BeatAPI normalizes `POST /v1/images/tasks` and `GET /v1/tasks/{task_id}`, your integration keeps working without rewriting request or polling logic.

### 4. Does this support multi-image editing and 4K output?
Yes. Live `gpt-image-2.6-flare-beta` supports text-to-image and multi-image editing with up to **16 reference images** at **1K, 2K, and 4K** in PNG or JPEG format.

### 5. Do I get charged if a generation fails or hits content moderation?
No. BeatAPI automatically refunds 100% of the task charge when a job ends in `failed` or `canceled` status, and every `POST` request includes an `Idempotency-Key` to prevent duplicate billing on network retries.

### 6. Does the n8n node handle asynchronous polling automatically?
Yes. Leave **Wait Until Completed** enabled to poll `GET /v1/tasks/{task_id}` respecting `poll_after_seconds` until the final media URL is ready, or disable it to return immediately with `task_id` for webhook/split-batch flows.

## Related BeatAPI Projects

- **Live BeatAPI Model Page & Playground:** [beatapi.io/gpt-image-2-6-api](https://beatapi.io/gpt-image-2-6-api)
- **GPT Image 2.6 Prompts Gallery:** [beatapi.io/gpt-image-2-6-prompts](https://beatapi.io/gpt-image-2-6-prompts)
- **BeatAPI/awesome-gpt-image-2-6-prompts:** [github.com/BeatAPI/awesome-gpt-image-2-6-prompts](https://github.com/BeatAPI/awesome-gpt-image-2-6-prompts)
- **What Is GPT Image 2.6?:** [beatapi.io/blog/what-is-gpt-image-2-6](https://beatapi.io/blog/what-is-gpt-image-2-6)
- **GPT Image 2.6 API Pricing:** [beatapi.io/blog/gpt-image-2-6-api-pricing](https://beatapi.io/blog/gpt-image-2-6-api-pricing)
- **MCP Server (Claude / Cursor / Glama):** [BeatAPI/gpt-image-3-mcp](https://github.com/BeatAPI/gpt-image-3-mcp)
- **ComfyUI Custom Nodes:** [BeatAPI/gpt-image-3-comfyui](https://github.com/BeatAPI/gpt-image-3-comfyui)
- **Python / Node.js / cURL Starter Kit:** [BeatAPI/gpt-image-3-api](https://github.com/BeatAPI/gpt-image-3-api)
- **BeatAPI CLI & Agent Skill:** [BeatAPI/beatapi-cli](https://github.com/BeatAPI/beatapi-cli) · [BeatAPI/beatapi-skill](https://github.com/BeatAPI/beatapi-skill)

## License

MIT — see [LICENSE](LICENSE).
