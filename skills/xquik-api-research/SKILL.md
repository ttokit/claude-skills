---
name: xquik-api-research
description: Use Xquik public REST API docs, OpenAPI schema, or MCP output for source-backed X data research, normalization, and concise analysis.
---

# Xquik API Research

Use this skill when a user needs X data research through Xquik's public API, OpenAPI schema, exported results, or MCP server.

## Public References

- API docs: https://docs.xquik.com/api-reference/introduction
- OpenAPI schema: https://xquik.com/openapi.json
- MCP docs: https://docs.xquik.com/mcp/overview
- MCP manifest: https://xquik.com/.well-known/mcp.json

## Inputs

The user can provide:
- A topic or account to research.
- Xquik JSON or CSV exports.
- Copied Xquik API responses.
- MCP tool output.

For live REST API use, read `XQUIK_API_KEY` from the environment and send it as the `x-api-key` header. Never print, paste, store, or commit API keys.

## Workflow

1. Clarify the research question, target entities, date range, and output format.
2. Check the OpenAPI schema before selecting endpoints or parameters.
3. Use the narrowest endpoint or MCP tool that answers the question.
4. Normalize records into IDs, text, author, timestamp, URL, metrics, and source.
5. Analyze only the returned or supplied data.
6. Return endpoint names, evidence, limitations, and next-step options.

## Output

Prefer one of these formats:
- A compact Markdown table for comparisons.
- A short research brief for themes and findings.
- Structured JSON when downstream code will consume the result.

## Guardrails

- Do not claim access to unsupported endpoints.
- Do not infer sensitive traits from public X activity.
- Do not help with spam, credential collection, or access-control bypass.
- Do not mention non-public implementation details or pricing mechanics.
