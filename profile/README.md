<p align="center">
  <img src="https://raw.githubusercontent.com/getapi-pro/.github/main/profile/logo.svg" width="64" height="64" alt="GetAPI logo" />
</p>

<h1 align="center">GetAPI</h1>

<p align="center">
  Official open-source SDKs, MCP server, n8n community nodes, ComfyUI custom nodes, workflows, and verification tools for <a href="https://getapi.pro">GetAPI (getapi.pro)</a>.
</p>

<p align="center">
  <a href="https://getapi.pro"><img src="https://img.shields.io/badge/Website-getapi.pro-09090B?style=flat-square" alt="Website" /></a>
  <a href="https://getapi.pro/skills"><img src="https://img.shields.io/badge/Skills_Hub-getapi.pro%2Fskills-0F766E?style=flat-square" alt="Official Skills Hub" /></a>
  <a href="https://www.npmjs.com/package/getapi-mcp-server"><img src="https://img.shields.io/npm/v/getapi-mcp-server?style=flat-square&label=MCP%20npm&color=0D9488" alt="MCP Server npm" /></a>
  <a href="https://www.npmjs.com/package/n8n-nodes-getapi-pro"><img src="https://img.shields.io/npm/v/n8n-nodes-getapi-pro?style=flat-square&label=n8n%20npm&color=0284C7" alt="n8n Node npm" /></a>
  <a href="https://registry.comfy.org/publishers/getapi-pro/nodes/getapi-comfyui-nodes"><img src="https://img.shields.io/badge/ComfyUI_Registry-getapi--comfyui--nodes-0D9488?style=flat-square" alt="ComfyUI Registry" /></a>
  <a href="https://github.com/getapi-pro/.github/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/License-MIT-334155?style=flat-square" alt="MIT License" /></a>
</p>

---

## Official AI Agent Skills and Shared MCP (`getapi-mcp-server`)

Explore the official Skill Center at [`getapi.pro/skills`](https://getapi.pro/skills). All official MIT skills install from [`getapi-pro/skills`](https://github.com/getapi-pro/skills) across **macOS, Windows, and Linux** and share one `npx -y getapi-mcp-server` stdio server (Node.js 20+):

- **[`getapi-pricing`](https://github.com/getapi-pro/skills/tree/main/skills/getapi-pricing)**: Keyless live model lookup, official USD rate comparison, prompt cache tier inspection, and workload cost estimation.
- **[`getapi-image`](https://getapi.pro/skills/getapi-image)**: Text-to-image and multi-reference image editing with mandatory live USD pre-quote approval before billing, optional local saving, and `/v1/generation` receipt verification.
- **[`getapi-video`](https://getapi.pro/skills/getapi-video)**: Non-blocking async text-to-video and opening-frame image-to-video workflows with pre-quote approval, `engine` / `taskId` progress polling, MP4 download, and receipt auditing.
- **One-Command Install**: `npx skills add getapi-pro/skills` (or install individual skills with `--skill <name>`) and connect via `npx -y getapi-mcp-server`.

## Open-Source Integrations (MIT)

| Repository | Latest | Highlights | Registry / Docs |
| :--- | :--- | :--- | :--- |
| [`skills`](https://github.com/getapi-pro/skills) | [`v1.0.0`](https://github.com/getapi-pro/skills) | Official MIT Agent Skills (`SKILL.md`): `getapi-pricing` (keyless live USD comparison), `getapi-image`, and `getapi-video` via `npx skills add getapi-pro/skills`. | [Skills Hub](https://getapi.pro/skills) / [MCP Server](https://github.com/getapi-pro/getapi-mcp-server) |
| [`getapi-mcp-server`](https://github.com/getapi-pro/getapi-mcp-server) | [`v0.2.1`](https://github.com/getapi-pro/getapi-mcp-server/releases/tag/v0.2.1) | Official MCP server with 9 tools (catalog, pricing, chat/Responses, image, video, TTS, ASR, task recovery, receipt), 2 resources, read-only `doctor`, and `config` generator for 10 MCP clients. Glama 100%, M8ven Grade B, HOL Registry Verified. | [npm](https://www.npmjs.com/package/getapi-mcp-server) / [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.getapi-pro/getapi-mcp-server) |
| [`llm-cache-audit`](https://github.com/getapi-pro/llm-cache-audit) | [`v0.1.0`](https://github.com/getapi-pro/llm-cache-audit) | Zero-dependency PyPI CLI to audit Anthropic Prompt Caching passthrough, `thinking.signature` integrity, OpenAI Responses, and `/v1/generation` receipts. | [PyPI](https://pypi.org/project/llm-cache-audit/) / [Quickstart](https://getapi.pro/docs/quickstart) |
| [`n8n-nodes-getapi`](https://github.com/getapi-pro/n8n-nodes-getapi) | [`v0.2.1`](https://github.com/getapi-pro/n8n-nodes-getapi/releases/tag/v0.2.1) | Official n8n community node (`n8n-nodes-getapi-pro`) with 0 runtime dependencies, 11 live catalog dropdowns, chat/Responses/Anthropic Messages, image editing, binary I2V video chaining, TTS, and ASR. | [npm](https://www.npmjs.com/package/n8n-nodes-getapi-pro) / [Quickstart](https://getapi.pro/docs/quickstart) |
| [`getapi-comfyui-nodes`](https://github.com/getapi-pro/getapi-comfyui-nodes) | [`v1.2.0`](https://github.com/getapi-pro/getapi-comfyui-nodes/releases/tag/v1.2.0) | 11 ComfyUI nodes covering Seedance, Kling, Wan, HappyWan, MiniMax H3 video/image, Nano Banana, GPT Image, Qwen Image, TTS, task recovery, shared config, and receipt audit, with native `ProgressBar` and cancel support. | [ComfyUI Registry](https://registry.comfy.org/publishers/getapi-pro/nodes/getapi-comfyui-nodes) / [ComfyUI Docs](https://getapi.pro/docs/comfyui) |
| [`n8n-workflows`](https://github.com/getapi-pro/n8n-workflows) | [`v1.1.0`](https://github.com/getapi-pro/n8n-workflows/releases/tag/v1.1.0) | 7 import-ready n8n workflow templates with native Header Auth / `GetAPI API` credentials, bounded async polling, real multi-model routing, canvas sticky notes, and official node showcase. | [AI Video API](https://getapi.pro/solutions/ai-video-api) |
| [`getapi-examples`](https://github.com/getapi-pro/getapi-examples) | [`v1.0.0`](https://github.com/getapi-pro/getapi-examples/releases/tag/v1.0.0) | Zero-cost connectivity checker (`--check-only`), Anthropic and OpenAI Responses receipt verifier, IDE setup scripts, Python/TypeScript/cURL examples, and engineering guides. | [Coding API](https://getapi.pro/solutions/coding-api) |

## Quick Start

```bash
# 1. Configure GetAPI MCP Server for Cursor (or claude-code, vscode, windsurf, cline, etc.)
npx -y getapi-mcp-server config cursor

# 2. Install the official n8n community node in n8n Settings -> Community Nodes
#    Package name: n8n-nodes-getapi-pro

# 3. Install ComfyUI custom nodes via ComfyUI Registry CLI
comfy node install getapi-comfyui-nodes

# 4. Run zero-cost connectivity check against your key and live catalog
git clone https://github.com/getapi-pro/getapi-examples.git
python getapi-examples/verify/verify_getapi.py --check-only
```

## Engineering and Security Guarantees

- **Native Protocol Pass-Through**: Direct `/v1/messages` (preserving Anthropic Prompt Caching and Extended Thinking), OpenAI `/v1/responses`, `/v1/chat/completions`, and native async video/image/audio protocols through one unified `https://api.getapi.pro` host.
- **Verifiable Per-Call Receipts**: Query `GET /v1/generation?id=<generation_id>` on any integration to inspect itemized input, output, cached token counts, latency, and exact USD cost.
- **Supply-Chain and SSRF Hardening**: Both npm packages publish via pure GitHub Actions OIDC Trusted Publishing with SLSA provenance attestations. Client integrations enforce official host allowlists, SSRF-safe media downloads, streaming byte limits, and secret redaction. See [`SECURITY.md`](https://github.com/getapi-pro/.github/blob/main/SECURITY.md).
- **Zero Prompt Data Retention**: Stateless request forwarding with transparent, live USD pricing published at [`getapi.pro/pricing`](https://getapi.pro/pricing) and [`getapi.pro/models`](https://getapi.pro/models).

## Documentation and Community

- **Documentation**: [English Quickstart](https://getapi.pro/docs/quickstart) | [简体中文快速开始](https://getapi.pro/zh-cn/docs/quickstart) | [Official Skills Hub](https://getapi.pro/skills) | [WorkBuddy Guide](https://getapi.pro/docs/workbuddy) | [Cherry Studio Guide](https://getapi.pro/docs/cherry-studio)
- **Live Models and Pricing**: [Models](https://getapi.pro/models) | [Pricing](https://getapi.pro/pricing) | [中文价目表](https://getapi.pro/zh-cn/pricing) | [Playground](https://getapi.pro/playground)
- **Architecture Comparison**: [GetAPI vs OpenRouter](https://getapi.pro/compare/getapi-vs-openrouter)
- **Community and Support**: [X `@getapi_pro`](https://x.com/getapi_pro) | [Telegram `@getapipro`](https://t.me/getapipro) | `support@getapi.pro`
- **Official Domain**: `getapi.pro` (operated by Kaelis Technologies, S.L., Spain, EU; legacy `getapi.one` is permanently retired and 301-redirected to `getapi.pro`).
