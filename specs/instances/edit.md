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

# Edit an instance

> Change an instance's labels, metadata, environment variables, or auto-sleep settings.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/instances/edit.md and follow it.
I want to change the name, metadata, environment, auto-sleep, or network settings of an instance.
Ask me which instance. Ask me what to change.
Done when reading it back shows the change. Tell me if it needs a restart to take effect.
My key is in AGENT37_API_KEY.
```

```bash curl wrap theme={null}
curl -X PATCH \
  https://api.agent37.com/v1/instances/ab12cd34ef \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Production agent",
    "metadata": {
      "plan": "pro"
    },
    "env": {
      "APP_GATEWAY_URL": "https://api.example.com",
      "RETIRED_FLAG": null
    },
    "auto_sleep": true,
    "idle_timeout_seconds": 900
  }'
```

```python Python wrap theme={null}
import requests

response = requests.patch(
    "https://api.agent37.com/v1/instances/ab12cd34ef",
    headers={
        "Authorization": "Bearer sk_live_...",
    },
    json={
        "name": "Production agent",
        "metadata": {
            "plan": "pro",
        },
        "env": {
            "APP_GATEWAY_URL": "https://api.example.com",
            "RETIRED_FLAG": None,
        },
        "auto_sleep": True,
        "idle_timeout_seconds": 900,
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef",
  {
    method: "PATCH",
    headers: {
      Authorization: "Bearer sk_live_...",
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      name: "Production agent",
      metadata: {
        plan: "pro",
      },
      env: {
        APP_GATEWAY_URL: "https://api.example.com",
        RETIRED_FLAG: null,
      },
      auto_sleep: true,
      idle_timeout_seconds: 900,
    }),
  },
);
if (!response.ok) {
  throw new Error(await response.text());
}
console.log(await response.json());
```

```json 200 (excerpt) wrap theme={null}
{
  "id": "ab12cd34ef",
  "name": "Production agent",
  "metadata": {
    "plan": "pro"
  },
  "auto_sleep": true,
  "idle_timeout_seconds": 900
}
```

Authenticate with `Authorization: Bearer sk_live_...` on `https://api.agent37.com`.

## Path parameters

**id** `string` *required*

The instance id, returned when you create an instance.

## Request body

The examples include every editable field. Send only the fields you want to change.

**name** `string | null`

A label for the instance, up to 200 characters. `null` or `""` clears it.

**metadata** `object | null`

Your key/value pairs, up to 4 KB serialized. The keys you send are merged into the stored object: a key it already has takes the new value, and the rest stay. `null` or `{}` clears the whole object.

**env** `object`

[Environment variables](https://www.agent37.com/docs/agents-api/instance-environment.md) for the container. The keys you send are set, a `null` value unsets that one variable, and the rest of the stored environment is left alone. Stored only: the new values reach the container on its next start, restart, update, or resize of CPU or memory, never on a wake. Write-only, so `env` is never returned.

**auto\_sleep** `boolean`

Turn [auto-sleep](https://www.agent37.com/docs/agents-api/instance-auto-sleep.md) on or off. Takes effect within about half a minute, with no restart and no recreate.

**idle\_timeout\_seconds** `integer`

The new idle timeout: an integer from `300` to `259200` seconds.

**auto\_wake** `boolean`

Whether a request to one of the instance's URLs, or an SSH connection, wakes it from sleep. `false` keeps a sleeping instance asleep until you call `start`, `exec`, `update`, or `restart`. Takes effect within about a minute, with no restart. See [Decide what wakes an instance](https://www.agent37.com/docs/agents-api/instance-auto-sleep.md#decide-what-wakes-an-instance).

**auto\_delete\_seconds** `integer | null`

Delete the instance once it has stayed asleep or stopped for this many seconds: an integer from `3600` to `31536000`, or `null` to turn it off. See [Auto-delete](https://www.agent37.com/docs/agents-api/instance-auto-delete.md).

**network** `string | object`

Where the instance can connect: `"allow-all"`, `"deny-all"`, or an object with any of `allow`, `proxy` and [`rules`](https://www.agent37.com/docs/agents-api/secret-injection). The value you send replaces the whole policy, so leaving `proxy` or `rules` out removes it. Applies to the running instance within seconds. Only its [first rules need a restart](https://www.agent37.com/docs/agents-api/secret-injection.md#on-an-instance-you-already-have). See [Network access](https://www.agent37.com/docs/agents-api/instance-network.md).

**region** `string`

`"us"`, on an instance created in `us-east` or `us-west`, lets it run on either US coast. A running instance stays where it is and keeps running; the change applies the next time it starts. Use it when a start returns `409 capacity_unavailable` because the coast is full. Any other region change returns `400 invalid_request`.

## Response

The response contains the full [instance object](https://www.agent37.com/docs/agents-api/instances/object.md), including its resources, URLs, and timestamps. The example shows only the id and edited fields.

## Update behavior

`PATCH /v1/instances/{id}` edits the instance's `name` and `metadata` after creation, plus its [auto-sleep](https://www.agent37.com/docs/agents-api/instance-auto-sleep.md) and [auto-delete](https://www.agent37.com/docs/agents-api/instance-auto-delete.md) settings, its [network access](https://www.agent37.com/docs/agents-api/instance-network.md), and its `region`. These are the same fields you can set at create, and they are the only things this call changes: it never touches the running container. It returns `200` with the full instance object, the same shape as `GET`.

The patch is partial: only the keys you send change, the rest are left alone. Send a string to set a label field, or `null` (or `""`) to clear it. You must send at least one of `name`, `metadata`, `env`, `auto_sleep`, `auto_wake`, `idle_timeout_seconds`, `auto_delete_seconds`, `network`, or `region`; an empty body returns `400 invalid_request`.

Edits never bill and never recreate the container, and they work in any state except `deleted`. Unknown, deleted, or other-workspace ids return `404 not_found`.

`env` is the one field whose effect is not immediate. A container is handed its environment when it starts, so an edit changes what the *next* container build carries: restart the instance (or stop and start it, update it, or resize it) for the new values to arrive. Processes already running keep the environment they started with, and so does a sleeping instance that wakes, because a wake restores that same process: restart a sleeper to boot it on the new values. An edit that would push the merged environment past the limits on [Environment variables](https://www.agent37.com/docs/agents-api/instance-environment.md), or that names a platform-owned variable, returns `400 invalid_request` and changes nothing.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.