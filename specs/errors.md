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

# Errors

> Stable, machine-readable error codes on both planes: branch on the code, show the message.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/errors.md and follow it.
I want my code to handle Agent37 errors properly.
Branch on the error code, never on the message, and retry only the codes that page says are worth retrying.
Done when every Agent37 call in my codebase handles its errors this way.
```

Every error uses a standard HTTP status code and returns a stable, machine-readable code in a JSON `error` field: an object with a `code` on both API catalogs, a flat string on transport failures between you and the gateway. Branch on the code, never on `message` or the HTTP status alone. There are two catalogs because there are two planes, plus a short list of transport errors.

> [!NOTE]
>
> Both planes take the same `sk_live_` key, as `Authorization: Bearer` on the Sandbox API and as `X-Agent37-Key` on instance URLs, but their error envelopes differ: the Agent API adds optional `param`, `hint`, and `response_id` fields. See [Core concepts](https://www.agent37.com/docs/agents-api/concepts.md) for the two planes.

## Sandbox API errors

Errors from `https://api.agent37.com/v1/*` always carry `code` and `message`, plus `detail` on the one error that has raw output worth showing: a `provisioning_failed` includes the tail of your container's console log, so a container the runtime could not start returns its own startup error. A container that starts and then exits is not a failed create: the instance is created and `running`, and the crash shows up in [logs](https://www.agent37.com/docs/agents-api/logs.md) and in the `health` beside them. There is no `param` or `hint` on this plane.

```json wrap theme={null}
{
  "error": {
    "code": "insufficient_balance",
    "message": "Not enough balance: this instance needs at least $0.1624 in the wallet. Add credit with a card (POST /v1/billing/top-up) and try again."
  }
}
```

**error.code** `string`

A stable, machine-readable identifier. Branch on this.

**error.message** `string`

A human-readable description. Safe to show, but do not parse it.

**error.detail** `string`

Optional. Raw failure output, present on a `provisioning_failed` wherever the platform got a verdict back from your container or its host: a failed create, and a failed lifecycle action (`start`, `restart`, `update`, `resize`, `restore`, or a host move). It is the last lines of your container's console log (host paths and IPs redacted, truncated to the final 2,000 characters). The console log is appended across boots, so lines from an earlier boot can appear above the failing boot's lines; read from the bottom. On those responses `error.message` is the classified reason too, and both persist on the instance as [`status_reason`](https://www.agent37.com/docs/agents-api/instances/object), so the error body alone is enough to act on.

### Sandbox API codes

| Code | HTTP | When |
| - | - | - |
| `invalid_api_key` | 401 | The `sk_live_` Bearer key is missing, malformed, or revoked, on any `/v1` path. |
| `ip_not_allowed` | 403 | The key is valid but the request came from an IP outside the key's [IP allowlist](https://www.agent37.com/docs/agents-api/concepts.md#api-and-authentication). The `message` includes the observed IP. |
| `invalid_request` | 400/409 | A request field is invalid: bad JSON, an unsupported resource shape, a direct image ref where a template name belongs, a `default` instance create in any region but `us` (the others run VM and Performance instances only), a [template](https://www.agent37.com/docs/agents-api/templates.md) create with no `image_ref`, a registry reference the platform cannot pull (private without `registry_auth`, or a wrong login), starting a [template build](https://www.agent37.com/docs/agents-api/templates.md#build-an-image-in-the-cloud) whose context is missing or over 1 GB or whose `secrets` or `registry_auth` body is malformed, a lifecycle action in the wrong state, `stop` on a sleeping instance parked in cold storage (wake it with `start` or delete it), an invalid [`update`](https://www.agent37.com/docs/agents-api/instances/update) body (any field other than `template`, or a bad or unpublished [version pin](https://www.agent37.com/docs/agents-api/templates.md#pin-a-template-version)), a [`restore`](https://www.agent37.com/docs/agents-api/instances/restore) with a malformed body, a field other than `backup`, or on an instance that is not `running` or `stopped`. As a 409 on [fork](https://www.agent37.com/docs/agents-api/instances/fork.md) it means the source instance was deleted before the copy finished. |
| `image_too_large` | 400 | A [template](https://www.agent37.com/docs/agents-api/templates.md)'s staged image is over the 15 GB decimal cap (`15,000,000,000` bytes). |
| `forbidden` | 403/409 | A write to a system template (system templates are read-only). As a 409 on [`POST /v1/members`](https://www.agent37.com/docs/agents-api/members) it means the address is already a member or already invited, and on a member delete it means the workspace's last admin. |
| `not_found` | 404 | No instance, template, [backup](https://www.agent37.com/docs/agents-api/instances/list-backups.md), or [member](https://www.agent37.com/docs/agents-api/members.md) with that id or name in your workspace, or an unknown `/v1` path. |
| `insufficient_balance` | 402 | The wallet holds less than a day of the instance's running rate at create, or is negative at `start`, `restart` or `resize`, or at `update` or `restore` of an instance that is not stopped. Also a [template build](https://www.agent37.com/docs/agents-api/templates.md#build-an-image-in-the-cloud), or a template made from an image in an outside registry, while the wallet is empty, and a member invite from a workspace made by [`POST /v1/signup`](https://www.agent37.com/docs/agents-api/signup) before its wallet is funded. |
| `instance_limit_reached` | 409 | A create, a start, a resize, or a restart of a sleeping instance would take the workspace past its [memory limit](https://www.agent37.com/docs/agents-api/billing.md#memory-limit): 40 GB of memory running at once once you have topped up, 200 GB once top-ups total \$50, 1,000 GB once they total \$250, 3,200 GB on the [\$500 a month plan](https://www.agent37.com/docs/agents-api/billing.md#monthly-plans), 8,000 GB on the \$2,000 one, and 32 GB on the free credit. Sleeping and stopped instances never count. The message says what the limit is, how much is running and how much this call would add. Stop or sleep one, or use the chat bubble in the dashboard to raise it further. |
| `tier_limit` | 403 | A [custom domain](https://www.agent37.com/docs/agents-api/domains.md) is registered before your top-ups total \$50. |
| `capacity_unavailable` | 409 | `start` or `resize`: no host in the instance's `region` can fit it, or the resize increase, right now. Also a wake (`start` on a sleeping instance, or a [restart](https://www.agent37.com/docs/agents-api/instances/restart.md#restart-a-sleeping-instance) of one) that has to move the instance to another host when none has room. |
| `template_conflict` | 409 | A template create or rename targets a name that already exists. |
| `build_conflict` | 409 | A [template build](https://www.agent37.com/docs/agents-api/templates.md#build-an-image-in-the-cloud) `start` on a build that already started, or while ten builds are already running in the workspace. Wait for one to finish and retry. |
| `idempotency_key_reused` | 409 | A [create](https://www.agent37.com/docs/agents-api/instances/create.md) carries an `Idempotency-Key` that already created an instance from a different request body. Send the original body to get that instance, or a new key to create another. |
| `domain_exists` | 409 | A [custom domain](https://www.agent37.com/docs/agents-api/domains.md) registration names a hostname already registered, by your workspace or any other. |
| `webhook_limit_reached` | 409 | A [webhook](https://www.agent37.com/docs/agents-api/webhooks.md) registration when the workspace already has 5. Delete one first. |
| `try_again` | 409/503 | A transient state conflict: the instance is mid-transition, for example `stop`, `start`, `restart`, `exec` or `update` while a sleep checkpoint is being written, which takes tens of seconds on a large instance, or a `start`/`update` on an instance another request is already waking. Retry with backoff. As a 503 it means a backing service was briefly unavailable: [metrics](https://www.agent37.com/docs/agents-api/metrics.md), or a [template build](https://www.agent37.com/docs/agents-api/templates.md#build-an-image-in-the-cloud) `start` that could not get a build machine (that build is left `failed`, so retry on a new one). |
| `rate_limited` | 429 | An on-demand [backup](https://www.agent37.com/docs/agents-api/instances/create-backup.md) inside the 15-minute per-instance window, or while another backup is running on the same host. `Retry-After` says how many seconds to wait. Also an eleventh image being copied at once for [templates](https://www.agent37.com/docs/agents-api/templates.md#errors), and more than 50 [invitations](https://www.agent37.com/docs/agents-api/members.md) in a day. |
| `no_capacity` | 503 | Create only: no host in the requested `region` can fit the requested shape right now. Safe to retry. |
| `image_ingest_failed` | 502 | Registering a [template](https://www.agent37.com/docs/agents-api/templates.md) failed while copying the image into private storage, for a reason on our side (not a bad image). Retry, or contact [support@agent37.com](mailto:support@agent37.com). |
| `provisioning_failed` | 502/500 | A container or host operation failed (image pull, container start, lifecycle action), including a wake via `start` or `update` that failed; after a failed wake the instance reads `sleeping` again, and after a failed [restore](https://www.agent37.com/docs/agents-api/instances/restore.md) it reads `stopped`, or `running` when the restore never took the container down, with the reason in `status_reason` either way. A failed [restart](https://www.agent37.com/docs/agents-api/instances/restart.md) likewise leaves the instance `running` unless its container is confirmed down, and an [update](https://www.agent37.com/docs/agents-api/instances/update.md) that never reached the instance's host leaves a running instance `running`. A [backup](https://www.agent37.com/docs/agents-api/instances/list-backups.md) list while backup storage is unreachable fails the same way rather than returning an empty list, and the instance is untouched. A failed create or lifecycle action carries the classified reason in `error.message` and your container's console tail in `error.detail`, the same pair the instance's `status_reason` keeps. Creates debit nothing, so a failed create costs nothing. |
| `memory_not_saved` | 502 | A [sleep](https://www.agent37.com/docs/agents-api/instances/sleep.md) could not save the instance's memory. The instance is `sleeping` without it and boots fresh on the next wake, with its files kept. The message names the cause when it is one you can fix. |

> [!NOTE]
>
> Lookups are uniform: an id that belongs to another workspace returns the same 404 as an id that does not exist, and unknown `/v1` paths 404 only after your key is validated. Nothing about other workspaces leaks through error responses.

A wake that boots fresh is not an HTTP error: the request that woke the instance succeeds, and the instance's [`status_reason`](https://www.agent37.com/docs/agents-api/instances/object) reads `memory_not_restored` (with `operation: "wake"`) until its next lifecycle call. It means the memory from before the sleep was not restored, so the programs that were running have stopped, and files are kept. An instance created from a [snapshot that holds running programs](https://www.agent37.com/docs/agents-api/instances/snapshot.md#keep-running-programs) reads the same code with `operation: "create"` when it started from the saved files instead: the call still succeeds and the instance is `running`.

A [template build](https://www.agent37.com/docs/agents-api/templates.md#build-an-image-in-the-cloud) that fails after starting is not an HTTP error either: `GET /v1/template-builds/{id}` returns `200` with `status: "failed"` and the reason (`build_failed`, `build_timeout`, `invalid_request`, `invalid_image_archive`, `image_too_large`, `image_ingest_failed`, `try_again`, or `internal_error`) in its `error` field.

## Agent API errors

Errors from the gateway at `https://{instanceId}.agent37.app/v1/*` use the same envelope plus optional `param`, `hint`, and `response_id`.

```json wrap theme={null}
{
  "error": {
    "code": "validation_error",
    "message": "goal mode is not yet supported on this gateway.",
    "param": "mode",
    "hint": "Use mode \"chat\"."
  }
}
```

**error.param** `string`

The request field that was invalid. Present on `validation_error` when a specific field is at fault; a malformed JSON body has no `param`.

**error.hint** `string`

A suggested next step, when one applies.

**error.response\_id** `string`

On `session_busy`: the id of the response already running on the session. Reattach with `GET /v1/responses/{id}/stream` or cancel it. Every `session_busy` from a current gateway carries it; treat it as optional only for instances still on an older gateway.

### Transport errors

Auth, instance lookup, and routing happen on the platform between you and the gateway, and rejections there use a flat string instead of the envelope: `{"error": "<code>"}`. Some carry a human-readable `message` (and, on a 401 with no credentials, a `docs` link); branch on the code, not on either. Check whether `error` is a string before reading `code`.

| Code | HTTP | When |
| - | - | - |
| `invalid_api_key` | 401 | No credential, or a key or signed URL that did not verify. The `message` says which, and how to authenticate a browser request. |
| `ip_not_allowed` | 403 | The key is valid but the request came from an IP outside the key's [IP allowlist](https://www.agent37.com/docs/agents-api/concepts.md#api-and-authentication). The `message` includes the observed IP. Signed URLs are unaffected. |
| `instance_suspended` | 402 | The instance is suspended for non-payment, so the request will not wake it. Top up the workspace wallet and retry. |
| `auto_wake_disabled` | 409 | The instance is asleep and its [`auto_wake`](https://www.agent37.com/docs/agents-api/instance-auto-sleep#decide-what-wakes-an-instance) is `false`, so the request did not wake it. Wake it with `start`, `exec`, `update`, or `restart`, or set `auto_wake` back to `true`. |
| `instance_limit_reached` | 409 | The request reached a sleeping instance that cannot wake in place (it was moved to cold storage, or its host has no room) while the workspace is at its [memory limit](https://www.agent37.com/docs/agents-api/billing.md#memory-limit), so it was not woken. The `message` says what the limit is and how much is running. Sleep or stop another instance and retry. |
| `not_found` | 404 | An instance URL that does not route: unknown, deleted, `failed`, or another workspace's. |
| `container_unavailable` | 502 | The instance is not running, typically `stopped`. Start it and retry. |
| `container_unreachable` | 502 | The instance is up but its service did not answer on the routed port, which is common briefly during a restart or update. Transient; retry. |
| `upstream_unreachable` | 502 | The platform could not reach the instance's host. Transient; retry. |
| `instance_saturated` | 503 | A flood of simultaneous connections to one instance, far beyond what one user's agent produces. The instance is protected and your other instances are unaffected; retry in a moment. |
| `host_mesh_not_ready` | 503 | The instance's host is still joining the platform network. Transient; retry. |
| `wake_timeout` | 503 | A [wake](https://www.agent37.com/docs/agents-api/urls.md#sleeping-instances-wake-on-request) of a sleeping instance did not finish within about 3 minutes. It keeps waking in the background; retry. |
| `wake_failed` | 503 | A wake of a sleeping instance failed. It stays `sleeping`, and the next request tries again. |
| `upstream_timeout` | 504 | The instance went silent for 15 minutes, either before the response started or mid-stream (see [Long requests](https://www.agent37.com/docs/agents-api/urls.md#long-requests)). Agent turns have no time limit of their own, since the gateway answers immediately and keeps the stream alive. The work keeps running inside the instance: retry, or read the result from its session. |
| `internal_error` | 500 | Unexpected platform error. |

### Agent API codes

| Code | HTTP | When |
| - | - | - |
| `validation_error` | 400 | A request field is invalid (`param` names it), the body is not valid JSON, or `mode` is `"goal"` (reserved). |
| `not_a_directory` | 400 | `GET /v1/files?path=` or `GET /v1/files/archive?path=` points at something that isn't a directory. |
| `response_not_found` | 404 | No response with that id. |
| `profile_not_found` | 404 | No profile with that name on the instance (`profile` on `POST /v1/responses`, `?profile=` on the session reads). |
| `file_not_found` | 404 | No file or directory at that path (`GET /v1/files`, `GET /v1/files/archive`, `GET /v1/files/content`, `PATCH /v1/files`). |
| `not_found` | 404 | Unknown route on the instance URL. |
| `rename_unsupported` | 405 | `PATCH /v1/sessions/{id}` against a harness that cannot rename sessions (no native editable title). |
| `session_busy` | 409 | A response is already running on this session; `error.response_id` names it (absent only on instances still on an older gateway). |
| `title_conflict` | 409 | `PATCH /v1/sessions/{id}`: the requested title is already used by another session. |
| `file_exists` | 409 | `PUT /v1/files/content` with `overwrite=false` when a file already exists at the path. |
| `modified` | 412 | `PUT /v1/files/content` with `X-Expected-Mtime` when the file changed since you read it (lost-update guard). |
| `payload_too_large` | 413 | A JSON request body exceeds 2 MB. The raw-body `PUT /v1/files/content` write is exempt. |
| `rate_limited` | 429 | An upstream provider rate limit. Back off and retry. |
| `agent_error` | 502 | The agent backend failed without a more specific code. |
| `agent_unavailable` | 503 | The targeted harness is not available on this instance: not provisioned here, or down. |
| `internal_error` | 500 | Unexpected gateway error. |

> [!NOTE]
>
> The Agent API catalog is open-ended past this table. Failures inside the agent can surface provider-specific codes at 502 or 503 (for example a provider auth or quota error passes its raw code through, and an agent that is still warming up returns 503 with its own code). On OpenClaw a turn that ends in error carries OpenClaw's own error kind as `error.code` (`refusal`, `timeout`, `context_length`, or `unknown`); a provider rate limit arrives as `rate_limited`, and when OpenClaw reports no kind the code is `agent_error`. Treat any code you do not recognize as an agent-side failure: log it and show `message`.

> [!NOTE]
>
> Not every failed turn is an HTTP error. `POST /v1/responses` never rejects because the agent failed: once the turn is accepted, the call returns 200 with `status: "failed"` and the same error object in the response body's `error` field, and streams end with a `response.failed` event. `rate_limited`, `agent_error`, `agent_unavailable`, and the provider-specific codes reach you this way on a turn, never as their HTTP status; the statuses in the table apply when the same failure hits a session or model call. Check `status`, not just the HTTP code. See [Send a message](https://www.agent37.com/docs/agents-api/chat.md) and [Streaming](https://www.agent37.com/docs/agents-api/streaming.md).

> [!NOTE]
>
> The BYO-account harnesses signal a missing account with `auth_error`. Until an account is connected, a turn comes back `status: "failed"` with `error.code` `auth_error` and a `hint`, and `GET /v1/health` reports `"healthy": false`. On [Claude Code](https://www.agent37.com/docs/agents-api/claude-code.md#connect-your-claude-account) the hint says to connect a Claude account; on [Codex](https://www.agent37.com/docs/agents-api/codex.md#connect-your-openai-account) it says to run `codex login --device-auth` or set `OPENAI_API_KEY`; on [Grok](https://www.agent37.com/docs/agents-api/grok.md) it says to set `XAI_API_KEY` or run `grok login --device-code`.

## Handle them

Read `code`, then act by remedy: busy sessions get a cancel or a new session, transient codes get a retry with backoff, validation errors get fixed (read `param`), and anything unknown is agent-side.

```python python wrap theme={null}
import requests

r = requests.post(
    "https://ab12cd34ef.agent37.app/v1/responses",
    headers={
        "X-Agent37-Key": "sk_live_...",
        "Content-Type": "application/json",
    },
    json={
        "input": "Research the top 3 EV makers, write a memo.",
        "session_id": "7f3e0b6c52a949d2b1c4a8e9d0f31726",
    },
)

body = r.json()
if not r.ok or body.get("status") == "failed":
    error = body["error"]
    if isinstance(error, str):
        raise RuntimeError(f"transport error: {error}")  # flat platform error, e.g. container_unavailable
    code = error["code"]
    if code == "session_busy":
        ...  # cancel the running response or start another session
    elif code == "rate_limited":
        ...  # transient: back off and retry
    elif code == "validation_error":
        raise ValueError(f"{error.get('param')}: {error['message']}")
    else:
        ...  # unknown codes are agent-side failures: log code, show message
```

```javascript node wrap theme={null}
const res = await fetch("https://ab12cd34ef.agent37.app/v1/responses", {
  method: "POST",
  headers: {
    "X-Agent37-Key": "sk_live_...",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    input: "Research the top 3 EV makers, write a memo.",
    session_id: "7f3e0b6c52a949d2b1c4a8e9d0f31726",
  }),
});

const body = await res.json();
if (!res.ok || body.status === "failed") {
  const { error } = body;
  if (typeof error === "string") {
    // flat platform error, e.g. "container_unavailable": see the transport table
    throw new Error(`transport error: ${error}`);
  }
  switch (error.code) {
    case "session_busy":
      // cancel the running response or start another session
      break;
    case "rate_limited":
      // transient: back off and retry
      break;
    case "validation_error":
      throw new Error(`${error.param}: ${error.message}`);
    default:
      // unknown codes are agent-side failures: log code, show message
      console.error(error.code, error.message);
  }
}
```

The same grouping works on the Sandbox API: `insufficient_balance` sends your user to the billing dashboard, `no_capacity` is retryable, and `invalid_request` means fix the request before retrying.

> [!TIP]
>
> `no_capacity` (503, Sandbox API) and `rate_limited` (429, Agent API) are safe to retry with backoff. So are `try_again` (409, Sandbox API) and a `provisioning_failed` create: creates debit nothing (the meter only starts once the instance runs), so retrying never double-bills. Send an [`Idempotency-Key`](https://www.agent37.com/docs/agents-api/instances/create#headers) on a create and a retry never makes a second instance either.

## Codes worth a closer look

> [accordion] insufficient\_balance (402): the workspace wallet is empty
>
> The workspace wallet cannot cover a charge. You see it in three places: at create, when the wallet holds less than one day of the instance's running rate (a check, not a debit; the meter only starts once the instance runs); at `start`, `restart`, `update`, `resize` or `restore`, when the workspace balance is negative; and inside agent behavior, when a managed call (LLM, Brave search, Composio) finds the wallet empty. That third case does not reach the Agent API as `insufficient_balance`: the refused LLM call fails the turn (`status: "failed"`, or a `response.failed` event) with `error.code` `quota_exhausted`, the same code a spent instance budget produces; the `message` names the workspace balance, so it tells the two apart. The fix is the same everywhere: top up the wallet at `https://www.agent37.com/dashboard/cloud/billing` (\$5 minimum, \$10,000 max per top-up), and enable [automatic top-up](https://www.agent37.com/docs/agents-api/billing.md#automatic-top-up) so it does not recur. See [Billing](https://www.agent37.com/docs/agents-api/billing.md).

> [accordion] instance\_budget\_exhausted (402): this instance hit its budget
>
> The wallet has funds, but this instance has used up its own managed-spend budget: the monthly cap is consumed and no one-time top-up headroom remains. Only managed calls are refused; the instance keeps running and compute billing is unaffected. Raise the cap with `PATCH /v1/instances/{id}/budget` or add headroom with `POST /v1/instances/{id}/budget/top-up`. See [Budgets](https://www.agent37.com/docs/agents-api/budgets.md). You will not see this code in an API error on either plane: it is what the managed endpoint returns to the agent's own call inside the instance. What you see is the failed turn (`status: "failed"`, or a `response.failed` event); on Hermes its `error.code` is `quota_exhausted`, with a hint naming the fix.

> [accordion] session\_busy (409): one response at a time
>
> A session runs one response at a time. Posting new input while a turn is in flight returns this, with the running response's id in `error.response_id`. Three ways out: reattach to the running turn with `GET /v1/responses/{response_id}/stream`, cancel it with `POST /v1/responses/{response_id}/cancel` (a finished response just returns its terminal state), or start a fresh session by omitting `session_id`. If the field is absent (an instance still on an older gateway), read `active_response_id` from `GET /v1/sessions/{id}` instead. See [Sessions](https://www.agent37.com/docs/agents-api/sessions.md).

> [accordion] The capacity trio: instance\_limit\_reached, capacity\_unavailable, no\_capacity
>
> Three different walls, three different fixes. `instance_limit_reached` (409, create, start or resize): the instances already awake leave no room for this one under the workspace's memory limit (40 GB at once once you have topped up, 200 GB once top-ups total \$50, 1,000 GB once they total \$250, 3,200 GB on the [\$500 a month plan](https://www.agent37.com/docs/agents-api/billing.md#monthly-plans), 8,000 GB on the \$2,000 one, 32 GB on the free credit); stop or sleep instances you are not using, or use the chat bubble in the dashboard to raise the ceiling. `no_capacity` (503, create): no host can fit the requested shape right now; retry with backoff or pick a smaller shape, and a create that fails this way does not keep your money. `capacity_unavailable` (409, start or resize): the host that holds the instance's disk cannot fit it, and no other host has room to take it either (when the home host is full, the platform moves the instance to one with room before it ever fails); retry later. See [Instances](https://www.agent37.com/docs/agents-api/instances.md).

> [!NOTE]
>
> Both 402 reasons are billing limits, not bugs. When a managed call is refused mid-turn, the refusal shows up in agent behavior (the turn fails or the agent reports it); the instance itself never goes down over managed spend.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.