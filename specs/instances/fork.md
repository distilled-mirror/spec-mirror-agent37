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

# Fork an instance

> Copy an instance into an independent instance with its own id, URLs, budget, and billing.

```bash curl wrap theme={null}
curl -X POST \
  https://api.agent37.com/v1/instances/ab12cd34ef/fork \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{
    "resources": {
      "cpu": 2,
      "memory": 4,
      "disk": 6
    },
    "name": "burst-worker",
    "metadata": {
      "plan": "pro"
    },
    "auto_sleep": true,
    "idle_timeout_seconds": 900
  }'
```

```python Python wrap theme={null}
import requests

response = requests.post(
    "https://api.agent37.com/v1/instances/ab12cd34ef/fork",
    headers={
        "Authorization": "Bearer sk_live_...",
        "Content-Type": "application/json"
    },
    json={
        "resources": {
            "cpu": 2,
            "memory": 4,
            "disk": 6
        },
        "name": "burst-worker",
        "metadata": {
            "plan": "pro"
        },
        "auto_sleep": True,
        "idle_timeout_seconds": 900
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef/fork",
  {
    method: "POST",
    headers: {
      "Authorization": "Bearer sk_live_...",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      "resources": {
        "cpu": 2,
        "memory": 4,
        "disk": 6
      },
      "name": "burst-worker",
      "metadata": {
        "plan": "pro"
      },
      "auto_sleep": true,
      "idle_timeout_seconds": 900
    }),
  },
);
if (!response.ok) {
  throw new Error(await response.text());
}
console.log(await response.json());
```

```json 201 (excerpt) wrap theme={null}
{
  "id": "7f91ab02cd",
  "status": "running",
  "name": "burst-worker"
}
```

Authenticate with `Authorization: Bearer sk_live_...` on `https://api.agent37.com`.

## Path parameters

**id** `string` *required*

The instance id, returned when you create an instance.

## Response and behavior

The response contains the full [instance object](https://www.agent37.com/docs/agents-api/instances/object.md); the example shows selected fields.

`POST /v1/instances/{id}/fork` copies an instance into a second instance: the same image and the same files, with its own id, URLs, starter credential, budget, and meter. The source keeps running throughout and is not touched. The body is optional and every field in it defaults to the source's, so a bare `POST` clones the instance as it stands. Most forks are `running` within a few seconds, whatever the disk holds.

To start many instances from one setup, [snapshot](https://www.agent37.com/docs/agents-api/instances/snapshot.md) it instead: a snapshot is a template you create from as often as you like.

| Field | Default |
| - | - |
| `resources` | the source's shape |
| `name`, `metadata` | the source's |
| `auto_sleep`, `idle_timeout_seconds`, `auto_delete_seconds` | the source's |
| `mode` | `filesystem`: the fork gets the source's files and boots fresh. See [Keep running programs](#keep-running-programs) |

The fork also takes the source's [`auto_wake`](https://www.agent37.com/docs/agents-api/instance-auto-sleep#decide-what-wakes-an-instance). The body does not accept that field: change it on the fork with [`PATCH`](https://www.agent37.com/docs/agents-api/instances/edit).

`resources` is the field that makes fork more than a copy: `cpu` and `memory` may move in either direction, so a fork can be smaller or larger than its source. `disk` can only match or grow, since the fork has to hold the same files, and a smaller one returns `400`. To change one instance's size and keep its id and URLs, [resize](https://www.agent37.com/docs/agents-api/instances/resize.md) it instead; fork when you want a second instance at the other size. The new instance is created under the same gates as any other, so it counts against your workspace's [memory limit](https://www.agent37.com/docs/agents-api/billing.md#memory-limit) and needs a day of balance (see [Capacity and limit errors](https://www.agent37.com/docs/agents-api/instances/create.md#capacity-and-limit-errors)).

Unless you ask otherwise, what is copied is the source's disk, not its memory: processes running in the source do not carry over, and the fork boots fresh with the same files. The copy is taken at the moment of the call. From there the two instances are fully independent, each with its own disk, so a write in one is never visible in the other.

The fork gets fresh URLs, and its [public ports](https://www.agent37.com/docs/agents-api/public-ports.md) are its template's defaults minted for its own id, never the source's: a slug is the credential for the port it opens, so it is not shared out by a copy. Anything the agent keeps in its own files does come across, including credentials you put there, which is what makes a fork a fork. If the source has a messaging channel connected, both instances will hold the same bot token, so disconnect it on one of them.

A fork that cannot be made beside its source (the source is parked in cold storage, or there is no room there) is copied the long way, and a large one can then outrun its request. It then returns `202` with the new instance `provisioning` and the platform finishes it on its own: poll `GET /v1/instances/{id}` until it reads `running`. The source must be `running`, `stopped`, or `sleeping`. Delete the source only after the fork reads `running`: a fork whose source is deleted while it is still copying ends `failed` and its call returns `409 invalid_request`.

## Keep running programs

A fork of a [VM instance](https://www.agent37.com/docs/agents-api/vm-instances.md) (`type` `vm` or `performance`) can carry the programs the source is running, not only its files. Send `"mode": "full"`:

```bash curl wrap theme={null}
curl -X POST \
  https://api.agent37.com/v1/instances/ab12cd34ef/fork \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{ "mode": "full" }'
```

The fork starts with those programs already running, carrying on from the moment of the call with everything they held in memory. The source runs on beside it.

The source pauses while its memory is copied, then runs on. A VM that has slept and woken at least once pauses for under a second. One that has not pauses longer the first time, up to about 2 seconds per GB of its `memory`.

| `mode` | The fork gets | Works on |
| - | - | - |
| `filesystem` | The source's files. It boots fresh. This is what you get when you leave `mode` out | Every instance |
| `full` | The source's files and its running programs | `vm` and `performance` instances |

Any other value returns `400 invalid_request`, and so does `"mode": "full"` on a `default` instance.

Four rules decide whether the programs come along:

* **The fork has to be the source's size.** Running programs are carried only into a fork with the source's `cpu`, `memory`, and `disk`. A `full` fork that asks for another size boots fresh from the files, exactly as a `filesystem` fork does.
* **A stopped source has no running programs**, so its fork boots fresh. A sleeping source's programs are carried, and the fork starts `running`.
* **The copy has to be made beside its source.** A fork that is copied the long way (the source is parked in cold storage, or there is no room beside it) holds the source's files and boots fresh.
* **A VM created before this was released needs one [restart](https://www.agent37.com/docs/agents-api/instances/restart.md) first.** Until then its forks boot fresh.

A fork that should have carried its programs and could not still lands `running`, started from the copied files. Its [`status_reason`](https://www.agent37.com/docs/agents-api/instances/object) then reads `memory_not_restored` with `operation: "fork"`, so your code can tell and start what it needs. A fork that carried its programs reads `status_reason: null`, and so does one that was never going to: a `filesystem` fork, another size, or a stopped source.

A program carried into the fork keeps the environment it was started with in the source, the source's `AGENT37_*` variables included. Anything you start in the fork afterwards gets the fork's own.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.