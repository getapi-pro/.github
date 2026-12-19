# Security Policy

This security policy applies to all public repositories maintained under the [`getapi-pro`](https://github.com/getapi-pro) GitHub organization.

## Supported Versions

Security fixes are shipped on the latest release of each repository:

| Repository | Supported Release |
| :--- | :--- |
| [`getapi-mcp-server`](https://github.com/getapi-pro/getapi-mcp-server) | Latest (`0.2.x`) |
| [`n8n-nodes-getapi`](https://github.com/getapi-pro/n8n-nodes-getapi) | Latest (`0.2.x`) |
| [`getapi-comfyui-nodes`](https://github.com/getapi-pro/getapi-comfyui-nodes) | Latest (`1.1.x`) |
| [`n8n-workflows`](https://github.com/getapi-pro/n8n-workflows) | Latest (`1.0.x`) |
| [`getapi-examples`](https://github.com/getapi-pro/getapi-examples) | Latest (`1.0.x`) |

## Reporting a Vulnerability

Please **do not** open public GitHub issues or pull requests for suspected security vulnerabilities.

Instead, send a private report to **`support@getapi.pro`** with:

- The affected repository and version or commit SHA.
- A concise description of the issue and its potential impact.
- Reproduction steps or a minimal proof of concept (without including real API keys or customer data).

We aim to acknowledge reports within **48 hours** and coordinate a fix and public advisory once resolved.

## Organization Security Baselines

- **Signed npm Supply Chain**: Both `getapi-mcp-server` and `n8n-nodes-getapi-pro` publish exclusively through GitHub Actions Trusted Publishing (OIDC) with zero static npm tokens and verifiable SLSA provenance attestations.
- **Host Allowlists and SSRF Protection**: Integrations restrict authenticated requests to official `https://api.getapi.pro` and `https://*.getapi.pro` endpoints by default, block redirects on authenticated requests, strip authorization headers on external media downloads, validate redirect targets hop-by-hop, and enforce streaming byte limits.
- **Credential Hygiene**: Templates, workflows, and verification scripts contain zero hardcoded API keys. Error messages redact `sk-*` key patterns before logging or surfacing exceptions.
- **Local File Boundaries**: File-reading and media-saving helpers enforce sanitized paths and configurable workspace boundaries (for example `GETAPI_ALLOWED_WORKDIR` in `getapi-mcp-server`).
