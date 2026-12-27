# Knowledge Spaces API

Public developer documentation and OpenAPI v1.2.0 contract for **Knowledge Spaces** by [Sprinklenet](https://sprinklenet.com).

Last reviewed December 27, 2026. See the [changelog](CHANGELOG.md) for what changed.

[Knowledge Spaces](https://sprinklenet.com/knowledge-spaces/) is Sprinklenet's proprietary commercial enterprise AI control plane and knowledge application layer. Knowledge Spaces itself is not open source; it is delivered as a hosted managed service or under a commercial license in the customer's cloud or on-premises environment. This documentation repository, OpenAPI specification, and companion integration repositories under [`SprinklenetAI`](https://github.com/SprinklenetAI) are published under **Apache-2.0** so engineering teams and AI agents can build and integrate against Knowledge Spaces using its public HTTP API.

Developers use the API to call their organization's governed bots across more than 16 foundation models, carry conversations across calls, stream cited answers over Server-Sent Events (SSE), and manage conversation sessions.

## Quickstart

1. Register at <https://spaces.sprinklenet.com/register> with your organization name. Registration creates your organization workspace and its Organization API Key.
2. Sign in to the console and add a model provider key (BYOK), or choose a managed-model plan.
3. Create a bot, assign its approved knowledge sources and foundation model policy, and copy its bot ID.
4. Open **Account Settings**, find **Organization API Key**, and select **Regenerate Key** (or **Generate API Key** if no key is set). Copy the key when it is shown; it is displayed only once.
5. Call the bot, using a new UUID as the `session_id` for each conversation:

```bash
export KS_API_KEY="ks_live_your_key_here"
export KS_BOT_ID="YOUR_BOT_ID"

curl -X POST "https://spaces.sprinklenet.com/api/bots/${KS_BOT_ID}/chat" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: ${KS_API_KEY}" \
  -d '{"session_id": "'"$(uuidgen)"'", "text": "What should I read first?"}'
```

## Documentation

- Overview, request and response formats, errors, and rate limits: [`docs/overview.md`](docs/overview.md)
- Quickstart: [`docs/quickstart.md`](docs/quickstart.md)
- OpenAPI 3 contract: [`openapi/knowledge-spaces-public.yaml`](openapi/knowledge-spaces-public.yaml)
- Deployment and data controls: [`docs/deployment-and-data-controls.md`](docs/deployment-and-data-controls.md)
- Machine-readable index for LLMs and coding agents: [`llms.txt`](llms.txt)
- Changelog: [`CHANGELOG.md`](CHANGELOG.md)
- Language walkthroughs: [cURL](examples/curl-chat.sh), [JavaScript](examples/javascript-chat.mjs), [JavaScript streaming](examples/javascript-stream.mjs), [Python](examples/python_chat.py)

## Open-Source Ecosystem (`Apache-2.0`)

Build faster with Sprinklenet's open-source repositories built around the public OpenAPI v1.2.0 contract and enterprise AI governance workflows:

- **SDKs (TypeScript and Python):** [`SprinklenetAI/knowledge-spaces-sdk`](https://github.com/SprinklenetAI/knowledge-spaces-sdk) provides zero-dependency clients for all seven public endpoints, rate-limit header parsing, retry backoff, and cumulative SSE streaming (`Apache-2.0`).
- **MCP Server:** [`SprinklenetAI/knowledge-spaces-mcp`](https://github.com/SprinklenetAI/knowledge-spaces-mcp) exposes your organization's Knowledge Spaces bots to Claude Desktop, Cursor, and coding agents over stdio JSON-RPC 2.0 (`Apache-2.0`).
- **Chat UI Starter:** [`SprinklenetAI/knowledge-spaces-chat-ui`](https://github.com/SprinklenetAI/knowledge-spaces-chat-ui) ships a streaming SSE frontend with an inline citation rail, institutional light and dark design tokens, and a zero-dependency Node proxy (`Apache-2.0`).
- **Connector Contracts:** [`SprinklenetAI/knowledge-spaces-connectors`](https://github.com/SprinklenetAI/knowledge-spaces-connectors) defines public TypeScript connector interfaces alongside reference USAspending.gov and eCFR public-data adapters (`Apache-2.0`).
- **AI Governance Application Starter:** [`SprinklenetAI/merlin-open-core`](https://github.com/SprinklenetAI/merlin-open-core) runs use case intake, risk tiering, and KPI tracking locally and upgrades to hosted Knowledge Spaces in three environment variables (`Apache-2.0`).
- **Governance Toolkits:** [`SprinklenetAI/enterprise-ai-governance-toolkits`](https://github.com/SprinklenetAI/enterprise-ai-governance-toolkits) packages 15 ungated enterprise and federal AI governance workbooks (30 CSV and Excel files) plus `model-retirements.json` (`Apache-2.0`).
- **Computer Vision Release Gates:** [`SprinklenetAI/vanguard-open-core`](https://github.com/SprinklenetAI/vanguard-open-core) provides COCO and YOLO dataset QA leak and drift checks, release-gate scoring, Ed25519 manifest signing, and a SHA-256 evidence log (`Apache-2.0`).

## Reference Specifications and LLM Indexes

- [Enterprise AI Control Plane: Architecture and Specification](https://sprinklenet.com/enterprise-ai-control-plane/)
- [Multi-LLM Orchestration and Enterprise Connectors](https://sprinklenet.com/integrations-and-models/)
- [Agentic AI Guardrails and Hash-Chained Audit Trails](https://sprinklenet.com/agentic-ai-guardrails-audit-trails/)
- [Knowledge Spaces Security White Paper](https://sprinklenet.com/knowledge-spaces-security/)
- [Sprinklenet llms.txt](https://sprinklenet.com/llms.txt) and [llms-full.txt](https://sprinklenet.com/llms-full.txt)

## Authentication

Send the Organization API Key on every request, in either form:

```http
X-API-Key: ks_live_...
Authorization: Bearer ks_live_...
```

A key reaches only the bots and sessions owned by its organization. Keep it on your server; never ship it in browser or mobile code.

## Endpoints

Base URL: `https://spaces.sprinklenet.com/api`

| Method | Path | Purpose |
|--------|------|---------|
| `POST` | `/bots/{bot_id}/chat` | Send a message; set `"stream": true` for Server-Sent Events |
| `GET` | `/bots/{bot_id}/chat?session_id=...` | Read the 10 most recent messages in a session |
| `GET` | `/sessions/{session_id}` | Read session details |
| `PUT` | `/sessions/{session_id}/context` | Attach metadata and an end-user ID |
| `POST` | `/sessions/{session_id}/end` | End a session (transcript retained) |
| `DELETE` | `/sessions/{session_id}` | Delete a session and its messages |
| `GET` | `/rate-limit/info` | Published rate-limit policy (no auth) |

## What You Can Build

- Cited answers over private document sets with retrieval-time document ACLs
- Multi-LLM applications routing across Anthropic Claude, Google Gemini, OpenAI, AWS Bedrock, xAI Grok, and open-weight models through one governed integration
- Governed assistants and agentic workflows with role-based access, runtime guardrails, and SHA-256 hash-chained audit logging configured in the console

## License

Documentation, OpenAPI schema, and examples in this repository are licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE). Knowledge Spaces itself is proprietary commercial software operated and licensed separately by Sprinklenet.

## Contact

- Platform access, enterprise plans, and partnerships: <https://sprinklenet.com/contact/>
- Developer platform and pricing: <https://sprinklenet.com/developers/>
- Federal ordering via GSA MAS (`47QTCA25D00F0`): <https://sprinklenet.com/gsa-schedule/>
- Security model: [Knowledge Spaces security white paper](https://sprinklenet.com/knowledge-spaces-security/)
- Newsletter: [Hold the Controls](https://newsletter.sprinklenet.com/)
