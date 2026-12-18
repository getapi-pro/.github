# GetAPI (`getapi.pro`)

Unified multi-model AI API gateway built for coding agents, multimodal video/image pipelines, and verifiable usage accounting.

## Engineering Highlights

- **Native Protocol Pass-Through**: Direct `/v1/messages` support preserving Anthropic Prompt Caching (`cache_read_input_tokens`, `cache_creation_input_tokens`) and Extended Thinking, alongside OpenAI `/v1/responses` and `/v1/chat/completions`.
- **Single-SKU Multimodal Async Pipeline**: Unified API surface across leading video and image models (`Seedance 2.5`, `Kling 4.0`, `Wan 3.0`, `MiniMax H3`, `Nano Banana 3`, `Qwen-Image 3.0 Pro`) with task polling and 24-hour durable media links.
- **Verifiable Per-Call Cost Receipts**: Query `/v1/generation?id=<gen_id>` for itemized input, output, cache read/write, and USD cost breakdowns aligned to upstream specifications.
- **Zero Data Retention**: Stateless request forwarding with unified USD billing.

## Open-Source Repositories (MIT)

| Repository | Purpose | Guide |
| :--- | :--- | :--- |
| [getapi-examples](https://github.com/getapi-pro/getapi-examples) | Claude Code, Cursor, Codex & `/v1/generation` cache/cost verifiers | [Coding API](https://getapi.pro/solutions/coding-api) |
| [getapi-comfyui-nodes](https://github.com/getapi-pro/getapi-comfyui-nodes) | 6 ComfyUI custom nodes + JSON workflows for video & image orchestration | [ComfyUI Docs](https://getapi.pro/docs/comfyui) |
| [n8n-workflows](https://github.com/getapi-pro/n8n-workflows) | Import-ready n8n async video generation & cost receipt pipelines | [AI Video API](https://getapi.pro/solutions/ai-video-api) |

## Documentation & Reference

- **Quickstart**: [https://getapi.pro/docs/quickstart](https://getapi.pro/docs/quickstart)
- **Model Directory**: [https://getapi.pro/models](https://getapi.pro/models)
- **Architecture & Fee Comparison**: [https://getapi.pro/compare/getapi-vs-openrouter](https://getapi.pro/compare/getapi-vs-openrouter)
- **Support**: `support@getapi.pro`