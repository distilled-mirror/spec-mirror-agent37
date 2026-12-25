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

# Core concepts

> How Agent37 Cloud sandboxes work: API authentication, instances, templates, derivable port URLs, and billing.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/concepts.md and follow it.
I want to know how Agent37 works before I build on it.
Ask me what I am building, then tell me in plain words which template, instance type, and API I need.
Done when I know what to create first.
My key is in AGENT37_API_KEY.
```

Agent37 Cloud provides persistent Linux sandboxes for running code, services, and AI agents. Each sandbox is an **instance**, and a **template** selects the Docker image inside it.

Choose a default sandbox (`type: "default"`, omitted by default) for everyday code and services, a [full Linux VM](https://www.agent37.com/docs/agents-api/vm-instances.md) (`type: "vm"`) when you need a dedicated kernel, Docker-in-Docker, Compose, or nested KVM, or `type: "performance"` for sustained heavy CPU workloads. See [Instance sizing](https://www.agent37.com/docs/agents-api/instance-sizing.md) to compare runtimes and shapes.

## API and authentication

There is no required SDK: everything is plain HTTPS and JSON authenticated by a single workspace key (`sk_live_...`). Mint keys in the [dashboard](https://www.agent37.com/dashboard/cloud/api-keys), or call [`POST /v1/signup`](https://www.agent37.com/docs/agents-api/signup) for programmatic onboarding.

| Surface | Base URL | Auth header | What it serves |
| - | - | - | - |
| **Control plane** | `https://api.agent37.com/v1` | `Authorization: Bearer sk_live_...` | Create and manage [instances](https://www.agent37.com/docs/agents-api/instances.md), [templates](https://www.agent37.com/docs/agents-api/templates.md), [domains](https://www.agent37.com/docs/agents-api/domains.md), [webhooks](https://www.agent37.com/docs/agents-api/webhooks.md), and [billing](https://www.agent37.com/docs/agents-api/billing.md). |
| **Sandbox host** | `https://sandbox.agent37.app/v1` | `X-Agent37-Key: sk_live_...` | Run shell commands ([exec](https://www.agent37.com/docs/agents-api/exec.md)) and read [logs](https://www.agent37.com/docs/agents-api/logs.md) directly on the host machine. |
| **Port URLs** | `https://{instanceId}-{port}.agent37.app` | `X-Agent37-Key: sk_live_...` | Reach any HTTP service listening inside your sandbox over HTTPS. |

Everything under `agent37.app` takes your key in `X-Agent37-Key` instead of `Authorization`, which leaves the `Authorization` header free for software running inside your sandbox.

```bash theme={null}
curl https://sandbox.agent37.app/v1/instances/ab12cd34ef/exec \
  -H "X-Agent37-Key: sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"command": "uname -s"}'
```

> [!NOTE]
>
> Port URLs require auth on every request: the `X-Agent37-Key` header for backend calls, or a time-boxed [signed URL](https://www.agent37.com/docs/agents-api/urls.md#browser-access-with-signed-urls) for browser tabs. Unauthenticated requests get `401` unless you expose a [public port](https://www.agent37.com/docs/agents-api/public-ports.md).

A key can carry an **IP allowlist** (up to 20 IPv4/IPv6 addresses or CIDR ranges, edited per key in the [dashboard](https://www.agent37.com/dashboard/cloud/api-keys)). Requests from other addresses get `403 ip_not_allowed` with the observed IP in the message. [Signed URLs](https://www.agent37.com/docs/agents-api/urls.md) and [public ports](https://www.agent37.com/docs/agents-api/public-ports.md) carry their own authorization and are unaffected.

A key can also carry an **expiry date**, chosen at creation time in the [dashboard](https://www.agent37.com/dashboard/cloud/api-keys). After that day ends, the key returns `401`.

## The resource model

| Concept | What it is |
| - | - |
| **Instance** | An isolated, persistent Linux computer built from a [template](https://www.agent37.com/docs/agents-api/templates.md). Lives until you delete it, with no fixed session cap. Metered per minute: full rate while running, disk alone while stopped or sleeping. Create one per user, session, or job. |
| **Template** | A named `linux/amd64` container image, built from a Dockerfile in the cloud or imported from a registry, with an optional `default_port`. Pass `template` on create, or omit it for `agent37-base`. |

Instances keep their disk across stops, restarts, resizes, and wakes. Enable [`auto_sleep: true`](https://www.agent37.com/docs/agents-api/instance-auto-sleep) so idle instances checkpoint their memory and processes to `sleeping`, bill disk alone, and wake automatically on the next `exec` call or HTTPS request.

## Every port has a derivable URL

Nothing about ports has to be declared per instance:

* Every listening port is reachable at its **preview URL**, `https://{instanceId}-{port}.agent37.app`, for example `https://ab12cd34ef-8000.agent37.app`.
* The bare **instance URL**, `https://{instanceId}.agent37.app`, routes to the template's `default_port`. The default template (`agent37-base`) has no default port, so its bare URL has nothing behind it.
* Any port can also be given a permanent unauthenticated URL through [public ports](https://www.agent37.com/docs/agents-api/public-ports.md), or served under your own hostname with [custom domains](https://www.agent37.com/docs/agents-api/domains.md).

See [Instance and preview URLs](https://www.agent37.com/docs/agents-api/urls.md) for routing and signed browser URLs, and [Templates](https://www.agent37.com/docs/agents-api/templates.md) for setting `default_port` on your own images.

## One wallet, per-minute billing

Your workspace has one prepaid wallet, funded from the [billing dashboard](https://www.agent37.com/dashboard/cloud/billing) or [`POST /v1/billing/top-up`](https://www.agent37.com/docs/agents-api/billing#fund-the-wallet-from-the-api).

* **Compute:** Metered per minute. Running time bills CPU, memory, and disk; `sleeping` and `stopped` time bills disk alone. See [Billing](https://www.agent37.com/docs/agents-api/billing.md).
* **Concurrency:** Controlled by your workspace's total awake memory limit (`memory_limit_gb`), which scales automatically with cumulative top-ups. Sleeping and stopped instances do not count against it.
* **Optional managed services:** Instances also receive credentials for Agent37's LLM router, Brave Search, and Composio, gated by per-instance [budgets](https://www.agent37.com/docs/agents-api/budgets.md) (default cap \$0, so nothing spends unless you opt in).

## Conventions

* **Instance ids** are bare 10-character lowercase alphanumerics, like `ab12cd34ef`, and double as the DNS label in instance and preview URLs.
* **Money** is integer micros (`USD x 1e6`) in `*_micros` fields.
* **Timestamps** are epoch seconds across the Sandbox API.
* **Lists** wrap results in `{ "data": [...] }`, newest first.
* **Instance statuses** are `provisioning`, `running`, `stopping`, `stopped`, `starting`, `restarting`, `updating`, `sleeping`, `waking`, `failed`, `deleting`, and `deleted`.

## Hosted agent templates (optional)

If you use one of Agent37's prebuilt agent harness templates (`agent37-hermes`, `agent37-openclaw`, `agent37-claude-code`, `agent37-codex`, `agent37-grok`, `agent37-opencode`, or `agent37-pi`), the image includes a gateway on port `3737` that exposes an optional chat, sessions, and files API at `https://{instanceId}.agent37.app/v1/*`. Custom Docker images and `agent37-base` do not include this gateway. See [First agent message](https://www.agent37.com/docs/agents-api/agent-quickstart.md) if you want a prebuilt harness.

## Next steps

> [card] [Quickstart](https://www.agent37.com/docs/quickstart.md)
>
> Create a sandbox, run a command, and reach a service over HTTPS.

> [card] [Build a custom image](https://www.agent37.com/docs/agents-api/custom-image.md)
>
> Turn your Dockerfile into a template with one CLI command.

> [card] [Migrate from E2B](https://www.agent37.com/docs/agents-api/migrate-from-e2b.md)
>
> Map E2B SDK calls and templates directly to Agent37.

> [card] [REST API reference](https://www.agent37.com/docs/agents-api/overview.md)
>
> Browse every endpoint, parameter, and response shape.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.