---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://www.agent37.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://www.agent37.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# REST API reference

> Endpoints, request examples, response fields, and authentication for Agent37 Cloud sandboxes.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/overview.md and follow it.
I want to use the Agent37 API from my code.
Ask me what I am building, then read the pages of the endpoints it needs.
Done when my code makes those calls and they work.
My key is in AGENT37_API_KEY.
```

The Agent37 Cloud API is plain HTTPS and JSON with no required SDK. Create sandboxes, run commands, manage templates, configure networking, and read billing from any language.

Start with [Create an instance](https://www.agent37.com/docs/agents-api/instances/create.md) for a request you can copy, or follow the [Quickstart](https://www.agent37.com/docs/quickstart.md) to create a sandbox, run a command, and reach a service.

Request examples include required and optional fields in curl, Python, and Node. Replace the example values with yours and omit optional fields you do not need; the field reference describes defaults, accepted values, and alternative forms.

## Sandbox API

| Resource | Reference |
| - | - |
| Instances | [Create, list, inspect, and delete](https://www.agent37.com/docs/agents-api/instances.md), [instance object](https://www.agent37.com/docs/agents-api/instances/object.md) |
| Lifecycle | [Stop](https://www.agent37.com/docs/agents-api/instances/stop.md), [start](https://www.agent37.com/docs/agents-api/instances/start.md), [sleep](https://www.agent37.com/docs/agents-api/instances/sleep.md), [restart](https://www.agent37.com/docs/agents-api/instances/restart.md), [update](https://www.agent37.com/docs/agents-api/instances/update.md), [resize](https://www.agent37.com/docs/agents-api/instances/resize.md), [fork](https://www.agent37.com/docs/agents-api/instances/fork.md), [snapshot](https://www.agent37.com/docs/agents-api/instances/snapshot.md) |
| Backups | [List](https://www.agent37.com/docs/agents-api/instances/list-backups.md), [create](https://www.agent37.com/docs/agents-api/instances/create-backup.md), [restore](https://www.agent37.com/docs/agents-api/instances/restore.md) |
| Execution | [Run commands](https://www.agent37.com/docs/agents-api/exec.md), [SSH](https://www.agent37.com/docs/agents-api/ssh.md) |
| Templates | [System catalog, cloud builds, and custom images](https://www.agent37.com/docs/agents-api/templates.md) |
| Networking | [Instance and preview URLs](https://www.agent37.com/docs/agents-api/urls.md), [public ports](https://www.agent37.com/docs/agents-api/public-ports.md), [custom domains](https://www.agent37.com/docs/agents-api/domains.md) |
| Observability | [Logs](https://www.agent37.com/docs/agents-api/logs.md), [metrics](https://www.agent37.com/docs/agents-api/metrics.md), [webhooks](https://www.agent37.com/docs/agents-api/webhooks.md) |
| Account & billing | [Billing and wallet](https://www.agent37.com/docs/agents-api/billing.md), [sign up](https://www.agent37.com/docs/agents-api/signup.md), [members](https://www.agent37.com/docs/agents-api/members.md), [feedback](https://www.agent37.com/docs/agents-api/feedback.md), [errors](https://www.agent37.com/docs/agents-api/errors.md) |

## Authentication

See [Core concepts](https://www.agent37.com/docs/agents-api/concepts.md#api-and-authentication) for base URLs, `Authorization: Bearer` vs `X-Agent37-Key` headers, and IP allowlists. No key yet? [`POST /v1/signup`](https://www.agent37.com/docs/agents-api/signup) creates a workspace and key in one unauthenticated call.

Building with a coding agent? Connect the [docs MCP server and agent skill](https://www.agent37.com/docs/agent-skill-and-mcp.md).

## Optional add-ons

* **Managed services:** Per-instance [budgets](https://www.agent37.com/docs/agents-api/budgets.md) for the managed LLM router and Brave Search, [app integrations](https://www.agent37.com/docs/agents-api/integrations.md) via Composio, and scheduled [crons](https://www.agent37.com/docs/agents-api/crons.md).
* **Agent template API:** Prebuilt harness templates (`agent37-hermes`, `agent37-openclaw`, `agent37-claude-code`, and others) expose a gateway on port `3737` for [chat](https://www.agent37.com/docs/agents-api/chat.md), [streaming](https://www.agent37.com/docs/agents-api/streaming.md), [sessions](https://www.agent37.com/docs/agents-api/sessions.md), [models](https://www.agent37.com/docs/agents-api/models.md), [files](https://www.agent37.com/docs/agents-api/files.md), and [health](https://www.agent37.com/docs/agents-api/health.md). Plain sandboxes (`agent37-base`) and custom images do not require or serve this API.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.