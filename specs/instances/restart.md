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

# Restart an instance

> Restart a running instance, or boot a sleeping one fresh, on its current image and files.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/instances/restart.md and follow it.
I want to restart an instance.
Ask me which instance.
Done when its status is running again.
My key is in AGENT37_API_KEY.
```

```bash curl wrap theme={null}
curl -X POST \
  https://api.agent37.com/v1/instances/ab12cd34ef/restart \
  -H "Authorization: Bearer sk_live_..."
```

```python Python wrap theme={null}
import requests

response = requests.post(
    "https://api.agent37.com/v1/instances/ab12cd34ef/restart",
    headers={
        "Authorization": "Bearer sk_live_..."
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef/restart",
  {
    method: "POST",
    headers: {
      "Authorization": "Bearer sk_live_..."
    },
  },
);
if (!response.ok) {
  throw new Error(await response.text());
}
console.log(await response.json());
```

```json 200 wrap theme={null}
{
  "id": "ab12cd34ef",
  "status": "running"
}
```

Authenticate with `Authorization: Bearer sk_live_...` on `https://api.agent37.com`.

## Path parameters

**id** `string` *required*

The instance id, returned when you create an instance.

## Behavior and errors

`POST /v1/instances/{id}/restart` recreates the container from the image already on the host (no download) and returns it to `running`. Use it to recover a wedged agent or pick up changed settings. Same image, same data. On `agent37-hermes` it is also how a [Hermes profile](https://github.com/NousResearch/hermes-agent) switch takes effect: run `hermes profile use <name>` in the instance (over [exec](https://www.agent37.com/docs/agents-api/exec.md) or the terminal), then restart; the instance boots its gateway, dashboard, and chat API in that profile's home, and `hermes profile use default` plus a restart switches back. The instance must be `running` or `sleeping`; use `start` to bring a `stopped` one back up. Concurrent restarts of the same instance do not stack: one proceeds and the rest return `409 try_again`. A restart that fails returns `502 provisioning_failed` and leaves the instance `running` when its container is still up or its host could not be reached, with the reason in `status_reason`, so you can simply retry; it reads `failed` only when the container is confirmed down.

## Restart a sleeping instance

Restart takes a `sleeping` instance in one call, with no wake first: the memory saved at its sleep is dropped and the instance boots fresh, with its files kept, and reads `running`. Use it when you want a clean boot instead of the programs that were running before the sleep, for example to pick up an edited [`env`](https://www.agent37.com/docs/agents-api/instances/edit). It works on a sleeper that was moved to cold storage too, and on one whose [`auto_wake`](https://www.agent37.com/docs/agents-api/instance-auto-sleep#decide-what-wakes-an-instance) is `false`.

It answers to the same checks as a [start](https://www.agent37.com/docs/agents-api/instances/start.md):

| Response | When |
| - | - |
| `409 try_again` | The sleep checkpoint is still being written, for tens of seconds on a large instance. Retry with backoff. |
| `402 insufficient_balance` | The workspace balance is negative. Top up the wallet first. |
| `409 instance_limit_reached` | Booting it would take the workspace past its [memory limit](https://www.agent37.com/docs/agents-api/billing.md#memory-limit). Stop or sleep another instance first. |
| `409 capacity_unavailable` | Its host has no room for it and no other host does either. Nothing changes; retry shortly. |

Because you asked for the fresh boot, the instance's `status_reason` stays `null` afterwards. It reads `memory_not_restored` only after a wake that was meant to bring the programs back and could not.

See [Instance lifecycle](https://www.agent37.com/docs/agents-api/instance-lifecycle.md) for disk persistence and boot hooks. Retrieve the [instance object](https://www.agent37.com/docs/agents-api/instances/get.md) for its full representation.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.