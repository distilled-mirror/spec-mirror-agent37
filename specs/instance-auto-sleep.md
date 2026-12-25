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

# Auto-sleep

> Keep an instance available while paying disk-only rates when it is idle.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/instance-auto-sleep.md and follow it.
I want my instance to sleep when nobody is using it and wake on the next request.
Ask me which instance. Ask me how long it should sit idle first, then turn on auto-sleep.
Done when reading the instance back shows auto_sleep on with that idle time.
My key is in AGENT37_API_KEY.
```

An instance with `auto_sleep: true` does not have to be up to be available. Once no bytes have moved through any of its URLs for `idle_timeout_seconds` (default 900, from five minutes to three days), the platform checkpoints it and `status` becomes `sleeping`: CPU and memory are released, the disk stays reserved, and billing drops to the disk rate alone (see [Billing](https://www.agent37.com/docs/agents-api/billing.md)). The status flips at the start of the checkpoint, not the end; writing it takes tens of seconds on a large instance, and `stop`, `start`, and `exec` return `409 try_again` until it is done. Activity is data flow in either direction on any of the instance's URLs, or a command run through [exec](https://www.agent37.com/docs/agents-api/exec.md); a connection that is open but silent does not count, and API reads like `GET /v1/instances/{id}` never reset the timer.

Work the instance does on its own does not count either. A running process, or a call the instance makes out to another service, never resets the timer, so an instance busy on a long job with no requests coming in still goes to sleep. To decide for yourself when it sleeps, leave `auto_sleep` off, call [`POST /v1/instances/{id}/sleep`](https://www.agent37.com/docs/agents-api/instances/sleep) when the work is done, and call [`start`](https://www.agent37.com/docs/agents-api/instances/start) when there is more.

Sleeping carries no price premium: awake minutes bill the ordinary compute rate, the same as an always-on instance, and asleep time bills disk alone. A mostly-idle instance therefore costs a fraction of the always-on price: a 2 vCPU / 4 GB instance awake an hour a day costs about \$0.50 per month, versus \$4.72 always-on. It is worth turning on for anything that is idle most of the day.

Waking is transparent. Any request to any of the instance's URLs wakes it: the request is held while the instance restores, then forwarded. Most wakes take under a second, and the instance comes back with its memory: processes carry on where they stopped. After a long sleep a wake takes a few seconds, whatever the disk holds, and longer for a VM with tens of GB of memory in use. An explicit [`POST /v1/instances/{id}/start`](https://www.agent37.com/docs/agents-api/instances/start), a command sent through [exec](https://www.agent37.com/docs/agents-api/exec.md), or an [`update`](https://www.agent37.com/docs/agents-api/instances/update) wakes it too; for a private sandbox with no ports, which receives no requests, those are the only wake paths. On the rare occasion a wake boots fresh instead, processes and in-memory state from before the sleep are gone while files on disk are kept, and the instance's [`status_reason`](https://www.agent37.com/docs/agents-api/instances/object) reads `memory_not_restored` until its next lifecycle call, so your code can tell. A wake that boots fresh returns `running` while the agent inside is still starting; poll `GET /v1/health` for `"healthy": true` before sending work. Treat anything that must outlive a sleep as a file. An instance whose memory cannot be saved still goes to sleep, with `memory_not_saved` in its [`status_reason`](https://www.agent37.com/docs/agents-api/instances/object), and its next wake boots fresh; see [Sleep an instance](https://www.agent37.com/docs/agents-api/instances/sleep.md).

While asleep:

* The instance object reports `status: "sleeping"` from the moment the checkpoint starts, and `slept_at`, for example `"slept_at": 1781222400`.
* [Signed URLs](https://www.agent37.com/docs/agents-api/urls.md#browser-access-with-signed-urls) can still be minted, and opening one is exactly the kind of request that wakes the instance.
* `stop` works, and means "stay down until I `start`" (see [Stop](https://www.agent37.com/docs/agents-api/instances/stop.md)). While the checkpoint is being written it returns `409 try_again`, for tens of seconds on a large instance; retry with backoff. A sleeper already moved to cold storage returns `400 invalid_request` (parked in cold storage): wake it with `start` or any request to its URL, or delete it.
* `update` wakes the instance and then updates it, leaving it `running` (see [Update](https://www.agent37.com/docs/agents-api/instances/update.md)). It validates the requested template before the wake, so an update it rejects leaves the instance asleep.
* `restart` drops the saved memory and boots the instance fresh in one call, leaving it `running` (see [Restart](https://www.agent37.com/docs/agents-api/instances/restart.md#restart-a-sleeping-instance)).
* `resize` and `restore` return `400`: wake the instance first, with any request to its URL or an explicit [`start`](https://www.agent37.com/docs/agents-api/instances/start).

`auto_sleep` and `idle_timeout_seconds` are set at create and editable any time with `PATCH /v1/instances/{id}`, no restart needed. Instances default to `auto_sleep: false` and never sleep on their own unless you opt them in. To put an instance to sleep right away, with auto-sleep on or off, call [`POST /v1/instances/{id}/sleep`](https://www.agent37.com/docs/agents-api/instances/sleep).

## Decide what wakes an instance

By default any request wakes a sleeping instance. Set `auto_wake: false`, at [create](https://www.agent37.com/docs/agents-api/instances/create.md) or with [`PATCH /v1/instances/{id}`](https://www.agent37.com/docs/agents-api/instances/edit), to keep it asleep until you wake it yourself. It is `true` unless you set it, and the [instance object](https://www.agent37.com/docs/agents-api/instances/object.md) always returns it.

With `auto_wake: false`, while the instance is asleep:

* A request to any of its URLs returns `409` with `{"error": "auto_wake_disabled"}` and the instance stays asleep. That covers the instance URL, preview URLs, [signed URLs](https://www.agent37.com/docs/agents-api/urls.md#browser-access-with-signed-urls), [public ports](https://www.agent37.com/docs/agents-api/public-ports.md), [custom domains](https://www.agent37.com/docs/agents-api/domains.md), and WebSocket upgrades.
* An [SSH](https://www.agent37.com/docs/agents-api/ssh.md) connection is refused and does not wake it.
* [`start`](https://www.agent37.com/docs/agents-api/instances/start), [`exec`](https://www.agent37.com/docs/agents-api/exec), [`update`](https://www.agent37.com/docs/agents-api/instances/update), and [`restart`](https://www.agent37.com/docs/agents-api/instances/restart) still wake it.

```bash wrap theme={null}
curl -X PATCH https://api.agent37.com/v1/instances/ab12cd34ef \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{ "auto_wake": false }'
```

`auto_wake` only matters while the instance is asleep: a running instance serves requests as usual, and `auto_sleep` still decides whether it sleeps on idle. A change takes effect within about a minute. A [fork](https://www.agent37.com/docs/agents-api/instances/fork.md) takes its source's setting. An instance suspended for non-payment keeps answering `402 instance_suspended`.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.