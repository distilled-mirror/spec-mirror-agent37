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

# Host Grok

> Run xAI's Grok coding agent on its own always-on instance, on your own xAI API key.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/grok.md and follow it.
I want Grok, xAI's coding agent, on its own always-on instance, using my own xAI API key.
Create it with POST /v1/instances using the agent37-grok template, passing my xAI key as XAI_API_KEY in the instance's env (ask me for the key).
Done when a message to https://{instanceId}.agent37.app/v1/responses returns a reply from Grok.
My key is in AGENT37_API_KEY.
```

The `agent37-grok` [template](https://www.agent37.com/docs/agents-api/templates.md) runs Grok, xAI's coding agent, on an Agent37 instance: an always-on computer with the same chat API, sessions, files, and URLs as every other template. The image is lean, with no browser and no desktop. Grok runs on **your own xAI API key**: Agent37 never supplies or bills xAI model usage, and there is no managed-model option on this template, so set your key before the first chat turn.

## Create the instance

One call to the Sandbox API at `https://api.agent37.com`, with your xAI API key as [instance env](https://www.agent37.com/docs/agents-api/instance-environment.md):

```bash curl theme={null}
curl -X POST https://api.agent37.com/v1/instances \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{ "template": "agent37-grok", "env": { "XAI_API_KEY": "xai-..." } }'
```

The `201` response carries the instance id and its URL, `https://{instanceId}.agent37.app`, which routes to the gateway on port `3737`. The terminal is on port `7681` and the file browser on `8080`, each at `https://{instanceId}-{port}.agent37.app`; see [Instance and preview URLs](https://www.agent37.com/docs/agents-api/urls.md).

Grok reads `XAI_API_KEY` straight from the environment, so there is no login step: the first turn works as soon as the instance is running. Until a key is set, a chat turn fails with `auth_error`, and `GET /v1/health?agent=grok` on the instance URL reports `"healthy": false`. To connect a Grok subscription account instead of a key, mint a [signed URL](https://www.agent37.com/docs/agents-api/urls.md#browser-access-with-signed-urls) for the terminal port and run `grok login --device-code` in the shell; the login persists on the instance volume.

## Send the first message

Chat is the instance URL plus a path, with the same `sk_live_` key sent as the `X-Agent37-Key` header. `grok` is the template's default agent, so there is no `agent` field to pass:

```bash curl theme={null}
curl https://ab12cd34ef.agent37.app/v1/responses \
  -H "X-Agent37-Key: sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{ "input": "Clone github.com/expressjs/express and summarize how routing works." }'
```

Set `"stream": true` to receive the turn as Server-Sent Events instead of one JSON body, and reuse the returned `session_id` to continue the conversation. Grok owns its session store, so start a session by omitting `session_id`; you cannot bring an unknown id on the first turn. See [Send a message](https://www.agent37.com/docs/agents-api/chat.md) and [Streaming](https://www.agent37.com/docs/agents-api/streaming.md).

## Models

`GET /v1/models?agent=grok` on the instance lists the models your xAI key can run, the `grok-4.x` family. With no key set the list is empty. Pass an id as `model` on a turn, and set `reasoning_effort` per turn (`ultra` maps to Grok's `max`; non-reasoning models ignore the knob). The response's `reasoning_effort` reports the level sent to Grok, which on a non-reasoning model is a level nothing ran at. Usage bills to your xAI account, not your Agent37 wallet, and each turn's `usage` reports the real USD cost. See [Models](https://www.agent37.com/docs/agents-api/models.md).

## Connect apps

[App integrations](https://www.agent37.com/docs/agents-api/integrations.md) work here like on every system template: drive the `/v1/integrations` endpoints to connect your users' Gmail, Slack, Notion, and hundreds of other apps, and the platform registers its Composio MCP server with Grok automatically (in `~/.grok/config.toml`).

## Custom image

To add your own tools, build on the clean base image, which ships Grok and the gateway with no managed integrations, the same pattern as `hermes-base`:

```dockerfile theme={null}
FROM ghcr.io/agent37-platform/grok-base:latest
```

See [Build a custom image](https://www.agent37.com/docs/agents-api/custom-image.md).

## Image source

The image behind `agent37-grok` is built from a public Dockerfile, [`images/b2b/grok`](https://github.com/agent37-platform/templates/tree/main/images/b2b/grok) in [agent37-platform/templates](https://github.com/agent37-platform/templates). Read it, or point your coding agent at it, to see exactly what the instance has installed and how the entrypoint configures Grok at boot. It is the fastest way to tell whether something comes from the image or from your own setup.

Each published version is a git tag in that repo, `b2b-grok/<tag>`, matching `agent37-grok@<tag>`. `main` can be ahead of what you run, so take the tag from the template's `image_ref` on [`GET /v1/templates`](https://www.agent37.com/docs/agents-api/templates) and open that tag.

## Troubleshooting

| Symptom | Fix |
| - | - |
| A turn fails with `auth_error` | No xAI credential is present yet: set `XAI_API_KEY` in the instance env (recreate, or [update](https://www.agent37.com/docs/agents-api/instances/update.md) with new env), or run `grok login --device-code` in the terminal. |
| `GET /v1/health?agent=grok` reports `"healthy": false` | Same cause: the harness reports unhealthy until a key or login is present. `ok: true` alone only means the gateway is up. |
| A first turn on a `session_id` you chose is rejected with `400 validation_error` (`param: session_id`) | Grok owns its session ids: a client cannot bring an unknown `session_id` on the first turn. Omit it to start a session, then reuse the id the response returns. Sessions you start in the terminal appear in `GET /v1/sessions?agent=grok` on their own. |
| `PATCH /v1/sessions/{id}` returns `405 rename_unsupported` | Grok stores no editable session title, so rename is not available on this harness. |
| A turn returns `503 agent_unavailable` | The Grok binary is not present on this instance, so a turn that has to create or resolve a session cannot run. Unlike Hermes (which returns `200` with `status: "failed"`), Grok answers `503`. Recreate or [update](https://www.agent37.com/docs/agents-api/instances/update.md) the instance to a template revision that ships Grok. |


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.