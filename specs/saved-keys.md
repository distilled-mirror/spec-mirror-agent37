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

# Saved keys

> Save a key once in your workspace and use it by name on any instance. Change it in one place.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/saved-keys.md and follow it.
I want to save my API keys once and use them by name on my instances.
Ask me for each key and where it is used. Use it in a network rule unless the program has to read it.
Done when a call from an instance works and my code sends the key's name, never its value.
My Agent37 key is in AGENT37_API_KEY.
```

Save a key under a name, then use the name wherever you would have sent the key. When the key changes, save it again under the same name, and every instance that uses it gets the new one.

| Method | Path | Returns |
| - | - | - |
| `PUT` | `/v1/secrets/{name}` | `200` with the saved key's name and times |
| `GET` | `/v1/secrets` | `200` `{ "data": [...] }`, newest first |
| `DELETE` | `/v1/secrets/{name}` | `200` `{ "name": "...", "deleted": true }` |

You can also do all of this in the dashboard, under **Settings**.

## Save a key

**name** `string` *required*

Up to 64 letters, digits and underscores. It cannot start with a digit.

**value** `string` *required*

The key, up to 64 KB of text. Saving under a name you already have replaces its value.

```bash theme={null}
curl -X PUT https://api.agent37.com/v1/secrets/OPENAI_KEY \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "value": "sk-..." }'
```

```json response theme={null}
{
  "name": "OPENAI_KEY",
  "created": 1798848000,
  "updated": 1798848000
}
```

The value is stored encrypted and is never returned. A workspace can hold 100 saved keys.

## Use it in a network rule

Write `{{NAME}}` in a header of a [network rule](https://www.agent37.com/docs/agents-api/secret-injection.md). Code in the instance can use the key on that site and cannot read it:

```bash theme={null}
curl -X PATCH https://api.agent37.com/v1/instances/ab12cd34ef \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "network": {
      "rules": {
        "api.openai.com": { "headers": { "Authorization": "Bearer {{OPENAI_KEY}}" } }
      }
    }
  }'
```

The header reads back as you wrote it, so you can send the same `network` again without holding the key. A header that mixes a saved key with other text, apart from one word in front such as `Bearer`, reads back as `***`.

The value has to fit in a header: one line of plain text, up to 8 KB.

## Use it as an environment variable

Write `{ "secret": "NAME" }` as the value in `env`, when a program has to read the key itself, such as a database password:

```bash theme={null}
curl -X POST https://api.agent37.com/v1/instances \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "template": "agent37-base",
    "env": {
      "DATABASE_URL": { "secret": "DATABASE_URL" },
      "LOG_LEVEL": "info"
    }
  }'
```

Any code in the instance can read it, as with every [environment variable](https://www.agent37.com/docs/agents-api/instance-environment.md).

## Change or delete a key

| | Network rule | Environment variable |
| - | - | - |
| You save a new value | Used within two minutes, with no restart | Used from the next [restart](https://www.agent37.com/docs/agents-api/instances/restart.md) |
| You delete the key | Within two minutes, every call to the site is refused with an answer that starts with `agent37:` and names the key | The instance keeps it until its next restart, then starts without the variable |

To make one instance use a new value at once, send its `network` again with [`PATCH`](https://www.agent37.com/docs/agents-api/instances/edit).

## Who can use a saved key

Saved keys belong to the workspace. Anyone with one of its `sk_live_` API keys can use a saved key on an instance, and so can read it. Never put an `sk_live_` key in an instance that runs code you do not trust. In the dashboard, every member sees the names and only admins save or delete.

## Errors

| Status | Code | When |
| - | - | - |
| `400` | `invalid_request` | The name or value is not allowed, the workspace already has 100 saved keys, or a rule or `env` names a key that is not saved |
| `404` | `not_found` | `DELETE` of a name the workspace does not have |


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.