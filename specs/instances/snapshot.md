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

# Snapshot an instance

> Save an instance as a template, then start any number of new instances that already hold its files.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/instances/snapshot.md and follow it.
I want to save an instance I have set up as a template, and start new ones from it.
Ask me which instance. Ask me what to call the template.
Done when an instance created from the template has the same files.
My key is in AGENT37_API_KEY.
```

```bash curl wrap theme={null}
curl -X POST \
  https://api.agent37.com/v1/instances/ab12cd34ef/snapshot \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-setup",
    "description": "Repos cloned, dependencies installed"
  }'
```

```python Python wrap theme={null}
import requests

response = requests.post(
    "https://api.agent37.com/v1/instances/ab12cd34ef/snapshot",
    headers={
        "Authorization": "Bearer sk_live_...",
        "Content-Type": "application/json"
    },
    json={
        "name": "my-setup",
        "description": "Repos cloned, dependencies installed"
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef/snapshot",
  {
    method: "POST",
    headers: {
      "Authorization": "Bearer sk_live_...",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      "name": "my-setup",
      "description": "Repos cloned, dependencies installed"
    }),
  },
);
if (!response.ok) {
  throw new Error(await response.text());
}
console.log(await response.json());
```

```json 201 wrap theme={null}
{
  "name": "my-setup",
  "scope": "workspace",
  "status": "saving",
  "revision": 1,
  "image_digest": "sha256:9b2e...c41f",
  "agents": [],
  "mode": "filesystem",
  "description": "Repos cloned, dependencies installed",
  "default_port": null,
  "entrypoint": null,
  "public": false,
  "created": 1764662400,
  "updated": 1764662400
}
```

Authenticate with `Authorization: Bearer sk_live_...` on `https://api.agent37.com`.

Set an instance up once: clone the repositories, install the packages, sign in to the tools. Snapshot it, and every instance you create from the snapshot starts with all of that already in place.

## Path parameters

**id** `string` *required*

The instance id, returned when you create an instance.

## Body parameters

**name** `string` *required*

The name of the template the snapshot is saved as: 2 to 63 characters, lowercase letters, numbers, and hyphens, starting with a letter. A name you have already used publishes the next revision of that template.

**description** `string`

A note for your own reference.

**mode** `string` (default: filesystem)

What the snapshot saves: `filesystem` for the instance's files, or `full` for its files and the programs it is running. `full` is for `vm` and `performance` instances; on a `default` instance it returns `400`. See [Keep running programs](#keep-running-programs).

## Response and behavior

The response is a [template object](https://www.agent37.com/docs/agents-api/templates.md#the-template-object). A snapshot is a template: it is listed with your other templates, and you start instances from it by name.

`POST /v1/instances/{id}/snapshot` saves everything on the instance's disk, wherever it was written: the data disk and every package and file changed outside it. The call returns in seconds whatever the disk holds, and the instance keeps running throughout. It copies files and not memory unless you ask otherwise, so running processes are not carried over.

The source must be `running`, `stopped`, or `sleeping`.

### Start instances from it

```bash curl wrap theme={null}
curl -X POST https://api.agent37.com/v1/instances \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{ "template": "my-setup" }'
```

Each new instance holds the snapshot's files on a disk of its own, so nothing one instance writes reaches another, or the instance the snapshot was taken from. What the body leaves out is taken from that instance:

| Field | Default | You can change it |
| - | - | - |
| `type` | the saved instance's | No. A sandbox's snapshot starts sandboxes, a VM's starts VMs |
| `region` | the saved instance's | Within the US only: `us`, `us-east`, or `us-west` |
| `resources.cpu`, `resources.memory` | the saved instance's | Yes, to any [shape](https://www.agent37.com/docs/agents-api/instance-sizing.md) |
| `resources.disk` | the saved instance's | Only to a larger disk |

A request that names a different `type`, a `region` outside the one it was saved in, or a smaller `disk`, returns `400`. `us-east` and `us-west` take VM and Performance snapshots only. An instance on the other coast from the one it was saved on starts once the template's `status` is `ready`; until then the create returns `409 try_again`.

The instance's [network access](https://www.agent37.com/docs/agents-api/instance-network.md) is not taken over. A new instance has the open internet unless the create sends `network`, its allow list, proxy and [rules](https://www.agent37.com/docs/agents-api/secret-injection.md) included. One started from a `full` snapshot is already running its programs, so its first rules need a [restart](https://www.agent37.com/docs/agents-api/secret-injection.md#on-an-instance-you-already-have).

### Keep running programs

A snapshot of a [VM instance](https://www.agent37.com/docs/agents-api/vm-instances.md) (`type` `vm` or `performance`) can hold the programs it is running beside its files. Send `"mode": "full"`:

```bash curl wrap theme={null}
curl -X POST \
  https://api.agent37.com/v1/instances/ab12cd34ef/snapshot \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{ "name": "my-running-setup", "mode": "full" }'
```

Every instance you create from it then starts with those programs already running, carrying on from the moment of the snapshot with everything they held in memory. Two instances started from one snapshot each carry on by themselves.

The instance pauses while its memory is saved, then runs on. A VM that has slept and woken at least once pauses for under a second. One that has not pauses longer the first time, up to about 2 seconds per GB of its `memory`.

| `mode` | The snapshot saves | Works on |
| - | - | - |
| `filesystem` | The instance's files. Instances started from it boot fresh. This is what you get when you leave `mode` out | Every instance |
| `full` | The instance's files and its running programs | `vm` and `performance` instances |

Any other value returns `400 invalid_request`, and so does `"mode": "full"` on a `default` instance.

The template's `mode` says what was saved. It reads `filesystem` after you asked for `full` when the instance was stopped, since a stopped instance has no running programs, and for a VM created before this was released until it has been [restarted](https://www.agent37.com/docs/agents-api/instances/restart.md) once.

A create carries the programs only at the size they were saved on: the snapshot's own `cpu`, `memory`, and `disk`, which is what you get when the body names no `resources`. A create that asks for another size boots fresh from the files.

A create that should have carried the programs and could not still lands `running`, started from the saved files. Its [`status_reason`](https://www.agent37.com/docs/agents-api/instances/object) then reads `memory_not_restored` with `operation: "create"`. An instance that carried them reads `status_reason: null`, and so does one created at another size.

A program carried into a new instance keeps the environment it was started with in the saved one, that instance's `AGENT37_*` variables included. Anything you start afterwards gets the new instance's own.

### `saving` and `ready`

A new snapshot reads `"status": "saving"`. You can create instances from it straight away. `GET /v1/templates/{name}` reads `ready` a little later, sooner for a small disk and after a few minutes for a large one.

While it is still `saving`, a create can return `409 try_again` when there is no room for another instance beside the original. Retry in a moment, or wait for `ready`.

### Revisions

Snapshot under the same name again and the template moves to the next revision. New instances start from the newest one, and an earlier one stays available by its [pin](https://www.agent37.com/docs/agents-api/templates.md#pin-a-template-version): `"template": "my-setup@1"`.

### Size and price

A snapshot can be as large as the instance's disk. The 15 GB limit on template images does not apply to it.

Storage is billed at the [disk rate](https://www.agent37.com/docs/agents-api/billing.md#compute-pricing), \$0.08 per GB per month by default, on what the instance's disk held when the snapshot was taken, from the moment it is taken until you delete the template. A `full` snapshot's saved memory is counted with its files, at the same rate. Taking one requires a balance in your [wallet](https://www.agent37.com/docs/agents-api/billing.md).

`GET /v1/templates/{name}` returns each revision's `size_bytes`, the size the charge is on, and its `snapshot_id`. In [`GET /v1/usage`](https://www.agent37.com/docs/agents-api/billing#read-workspace-usage) the charge is counted under compute, in a row of its own in `instances` whose `id` is that `snapshot_id`.

### Delete it

[Delete the template](https://www.agent37.com/docs/agents-api/templates.md#delete-a-template) and every revision's snapshot goes with it, which ends the storage charge. Instances already started from it keep running: their disks are their own.

## Snapshot or fork

| | Snapshot | [Fork](https://www.agent37.com/docs/agents-api/instances/fork.md) |
| - | - | - |
| You get | A template | A second instance |
| Use it to | Start many instances from one setup, now and later | Copy one instance once |
| The source afterwards | Can be deleted | Can be deleted once the fork is `running` |
| Keeps the source's `env`, `network`, name, and metadata | No, set them on create | Yes |
| Can keep running programs (`"mode": "full"`, VM instances) | Yes, in every instance started from it | Yes |

## What cannot be snapshotted

* An instance of an Agent37 agent template, such as `agent37-hermes` or `agent37-claude-code`, or of `agent37-n8n`. [Fork](https://www.agent37.com/docs/agents-api/instances/fork.md) it instead. Instances of `agent37-base`, `agent37-ubuntu`, and your own templates can be snapshotted.
* An instance parked in cold storage. [Start](https://www.agent37.com/docs/agents-api/instances/start.md) it first.

A template that holds a snapshot stays private: it cannot be [shared with other workspaces](https://www.agent37.com/docs/agents-api/templates.md#share-a-template-with-other-workspaces). An existing instance cannot be [updated](https://www.agent37.com/docs/agents-api/instances/update.md) onto one, since a snapshot is a whole disk and an update keeps the instance's own.

## Errors

| Status | Code | When |
| - | - | - |
| `400` | `invalid_request` | The name is not a valid template name, the instance is not `running`, `stopped`, or `sleeping`, or its template cannot be snapshotted. Also a `mode` that is not `full` or `filesystem`, or `full` on a `default` instance |
| `402` | `insufficient_balance` | The wallet is empty |
| `409` | `try_again` | The instance is starting, stopping, restoring, or being updated. Retry in a few seconds |
| `409` | `invalid_request` | The instance is parked in cold storage, or was deleted while it was being saved |


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.