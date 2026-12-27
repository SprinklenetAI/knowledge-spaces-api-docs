# Changelog

## Documentation Update (December 27, 2026)

No API endpoints or request schemas changed.

- Added machine-readable [`llms.txt`](llms.txt) for coding agents and LLM crawlers.
- Documented the commercial platform boundary between proprietary Knowledge Spaces and the Apache-2.0 open-source integration ecosystem.
- Aligned all eight companion `SprinklenetAI` repositories (including `vanguard-open-core` and `enterprise-ai-governance-toolkits`) on `Apache-2.0` and linked canonical `sprinklenet.com/llms.txt` references.

## 1.2.0 (December 14, 2026)

Reviewed every documented endpoint. No endpoints were added or removed, and the request format is unchanged.

- Documented that a session belongs to one bot in one organization: conversation memory and history for a `session_id` include only that bot's messages, and another organization using the same value never shares them.
- Documented that a model-setup problem (no usable provider key, a model the key or plan cannot use, a retired model, or a provider error) returns `200` with an explanation in `text.content` and no source list, in JSON and streaming responses. The JavaScript and Python examples now check that `text.resources` is an array before iterating.
- Broadened `402` to cover spend limits and inactive subscriptions as well as usage limits, with the reason in `text.content`.
- Documented the `errors` array on `400` validation responses, and that validation runs before the API key is checked.
- Listed all three `401` messages in the troubleshooting table.
- Documented the `RateLimit-Policy` header, and clarified that the `RateLimit-*` response headers, not the published default policy, give the limit applied to each request. Described the `windows` object returned by `GET /rate-limit/info`.
- Documented that conversation history returns an empty array for a session with no messages and does not paginate.
- Added `400` responses to `GET` and `DELETE /sessions/{session_id}` in the OpenAPI contract.
- Added DeepSeek to the provider list, matching the developer platform page.
- Added a "Last reviewed" date and a review checklist in `CONTRIBUTING.md`.

## 1.1.0 (October 5, 2026; revised November 4, 2026)

- Documented the chat response format: `text` is an object with `content`, `resources`, and `isComplete`.
- Documented streaming on `POST /bots/{bot_id}/chat` with `"stream": true`, including the `receive-message`, `done`, and `error` events. Removed the separate streaming path from the contract.
- Documented `Authorization: Bearer` as an alternative to `X-API-Key`.
- Documented that the Organization API Key is provisioned at registration and rotated with **Regenerate Key**.
- Added complete error, rate-limit header, and session response documentation.
- Updated all examples to use a new UUID per conversation and added a JavaScript streaming example.
- Updated plan names to match current pricing.
- Replaced the data sovereignty roadmap with Deployment and Data Controls, matching the developer platform page: what every plan includes, and the Enterprise architecture options scoped per deployment (November 4).

## 1.0.0 (July 7, 2026)

- Initial public documentation: bot chat, conversation history, sessions, and rate-limit policy.
