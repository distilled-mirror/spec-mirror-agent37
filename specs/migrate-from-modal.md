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

# Migrate from Modal Sandboxes to Agent37

> Move persistent Linux CPU sandboxes off Modal's 3x sandbox multiplier and 24-hour cap to Agent37, cutting CPU sandbox spend by 93 to 97 percent.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/migrate-from-modal.md and follow it. Every other page is listed in https://www.agent37.com/docs/llms.txt.
Migrate my codebase's CPU sandboxes from Modal Sandboxes to Agent37 while leaving any Modal GPU functions or inference endpoints on Modal.
1. Inventory every modal.Sandbox call site (Sandbox.create, Sandbox.from_id, sb.exec, sb.tunnels, snapshot_filesystem, snapshot_directory, Exit Snapshots, modal.Image, modal.Volume, modal.Secret, sb.terminate).
2. Convert modal.Image definitions into a Dockerfile and build them as Agent37 workspace templates with npx agent37 templates build . --name <template>.
3. Add a thin Agent37 Python or TypeScript client calling https://api.agent37.com/v1 (Authorization: Bearer $AGENT37_API_KEY) and https://sandbox.agent37.app/v1/instances/{id}/exec (X-Agent37-Key: $AGENT37_API_KEY).
4. Replace 24-hour session rollover and Exit Snapshot restore loops with persistent Agent37 instances using auto_sleep: true and idle_timeout_seconds.
5. Keep both providers behind one module until I verify and approve cutover; do not delete Modal Volumes or revoke Modal tokens.
My key is in AGENT37_API_KEY.
```

**Keep GPU inference, training, and serverless Python functions on Modal; move your persistent Linux CPU agent sandboxes to Agent37.** Modal bills sandboxes at 3x its base Function rate, caps each sandbox at 24 hours, and charges \$0.04/GiB for egress past included allowances. Moving CPU sandboxes to Agent37 removes the 24-hour ceiling, gives every sandbox a persistent disk and native SSH, and cuts recurring sandbox spend by 93 to 97 percent.

## What you save

At published list rates for a 2 vCPU / 4 GB sandbox (Modal Sandbox: \$0.00003942/physical-core-s + \$0.00000667/GiB-s; Agent37 Default: \$4.72/mo including 4 GB disk; Agent37 VM: \$11.32/mo; rates checked December 2026):

| Usage per sandbox | Modal Sandboxes | Agent37 Default | Savings (100 sandboxes) | Agent37 VM |
| - | - | - | - | - |
| Always-on (730 hrs/mo) | \$173.71/mo | \$4.72/mo | **\$16,899/mo (97%)** | \$11.32/mo (93% less) |
| Active 4 hrs/day (120 hrs/mo), asleep the rest | \$28.56/mo | \$1.04/mo | **\$2,751/mo (96%)** | \$2.13/mo (92% less) |
| Active 1 hr/day (30 hrs/mo), asleep the rest | \$7.14/mo | \$0.50/mo | **\$664/mo (93%)** | \$0.77/mo (89% less) |

Excludes Modal's Team plan fee (\$250/mo), region-pinning multipliers (1.15x to 1.75x), and egress charges (\$0.04/GiB past plan allowance), as well as Starter's \$30/mo credit. See [Agent37 vs Modal](https://www.agent37.com/compare/modal) for full pricing assumptions and benchmarks.

## How Modal Sandboxes map to Agent37

| Modal Sandboxes (Python SDK) | Agent37 |
| - | - |
| Modal token (`modal token set`) | `AGENT37_API_KEY` (`sk_live_...`) |
| `modal.Image.debian_slim().pip_install(...)` | `Dockerfile` built with `npx agent37 templates build . --name <name>` (or `agent37-base` / `agent37-ubuntu`) |
| `modal.Sandbox.create(app=..., image=..., cpu=2, memory=4096)` | `POST /v1/instances` (`resources: { cpu: 2, memory: 4 }`; RAM is in GB, not MiB) |
| `modal.Sandbox.from_id(id)` | Keep the instance `id`; `exec`, `start`, or URL requests reach and wake it directly |
| `sb.exec("python", "-c", "...")` | `POST https://sandbox.agent37.app/v1/instances/{id}/exec` (`command` runs via `sh -c`) |
| `timeout` (max 24h) / `idle_timeout` | No session ceiling; set `"auto_sleep": true, "idle_timeout_seconds": 900` (and optional `auto_delete_seconds`) |
| `sb.tunnels()` (`encrypted_ports` / `unencrypted_ports`) | Any port works automatically at `https://{id}-{port}.agent37.app` (`X-Agent37-Key`), [`signed-url`](https://www.agent37.com/docs/agents-api/urls#browser-access-with-signed-urls), or [`public-ports`](https://www.agent37.com/docs/agents-api/public-ports) |
| `sb.snapshot_filesystem()` / Exit Snapshots | `POST /v1/instances/{id}/snapshot` (returns a reusable template; `"mode": "full"` on VMs keeps running programs) |
| `modal.Volume.from_name(...)` | Built-in persistent disk per instance, or [mount S3/R2](https://www.agent37.com/docs/agents-api/mount-s3.md) on VMs for shared storage |
| `modal.Secret` | `env` on create, or [`network.rules`](https://www.agent37.com/docs/agents-api/secret-injection) for an API key the code should not see |
| `block_network=True` / `cidr_allowlist` | `"network": "deny-all"` or `{ "allow": ["github.com", "*.pypi.org", "203.0.113.0/24"] }` |
| `sb.terminate()` | `DELETE /v1/instances/{id}` (or `POST /v1/instances/{id}/sleep` to keep disk and memory while paying disk alone) |
| gVisor vs VM isolation | `"type": "default"` (gVisor, \$4.72/mo) or `"type": "vm"` (KVM VM with guest kernel and Docker, \$11.32/mo) |

## 1. Convert `modal.Image` into a template

Create an API key in the [dashboard](https://www.agent37.com/dashboard/cloud/api-keys) (new accounts get \$5 free credit after adding a card). Translate your `modal.Image` builder chain into a standard `Dockerfile`:

```dockerfile Dockerfile theme={null}
FROM python:3.12-slim

RUN apt-get update && apt-get install -y --no-install-recommends git curl \
 && rm -rf /var/lib/apt/lists/*
RUN pip install --no-cache-dir pandas numpy requests

WORKDIR /app
CMD ["sleep", "infinity"]
```

Build and register it on Agent37's infrastructure (no local Docker required):

```bash theme={null}
export AGENT37_API_KEY=sk_live_...
npx agent37 templates build . --name python-agent
```

Put installed packages and app files outside `$HOME` (`/usr/local`, `/opt`, or `/app`), because the instance's persistent disk mounts at `$HOME` (`/root` or `/home/node`, or a custom `mount_path`).

## 2. Drop in a small Python or TypeScript client

Agent37 is plain HTTPS with two hosts: `https://api.agent37.com/v1` (`Authorization: Bearer`) for lifecycle operations and `https://sandbox.agent37.app/v1` (`X-Agent37-Key`) for `exec`. Drop this small client into your repo (or start from the [one-file Python client](https://www.agent37.com/docs/python-sdk.md)):

```python agent37.py theme={null}
import base64
import os
import shlex
import requests

API = "https://api.agent37.com/v1"
SANDBOX = "https://sandbox.agent37.app/v1"


class Sandbox:
    def __init__(self, instance_id: str, api_key: str | None = None):
        key = api_key or os.environ["AGENT37_API_KEY"]
        self.id = instance_id
        self._api = requests.Session()
        self._api.headers["Authorization"] = f"Bearer {key}"
        self._sb = requests.Session()
        self._sb.headers["X-Agent37-Key"] = key

    @classmethod
    def create(cls, api_key: str | None = None, **params):
        key = api_key or os.environ["AGENT37_API_KEY"]
        r = requests.post(f"{API}/instances", headers={"Authorization": f"Bearer {key}"}, json=params or {}, timeout=120)
        r.raise_for_status()
        return cls(r.json()["id"], key)

    @classmethod
    def from_id(cls, instance_id: str, api_key: str | None = None):
        return cls(instance_id, api_key)

    def exec(self, command: str, user: str | None = None, background: bool = False):
        body = {"command": command}
        if user:
            body["user"] = user
        if background:
            body["background"] = True
        r = self._sb.post(f"{SANDBOX}/instances/{self.id}/exec", json=body, timeout=900)
        r.raise_for_status()
        return r.json()

    def write_file(self, path: str, data: bytes | str):
        raw = data.encode() if isinstance(data, str) else data
        b64 = base64.b64encode(raw).decode()
        q = shlex.quote(path)
        return self.exec(f'mkdir -p "$(dirname {q})" && printf %s {shlex.quote(b64)} | base64 -d > {q}')

    def tunnel_url(self, port: int) -> str:
        return f"https://{self.id}-{port}.agent37.app"

    def snapshot_filesystem(self, name: str, mode: str = "filesystem"):
        r = self._api.post(f"{API}/instances/{self.id}/snapshot", json={"name": name, "mode": mode}, timeout=120)
        r.raise_for_status()
        return r.json()

    def sleep(self):
        self._api.post(f"{API}/instances/{self.id}/sleep", timeout=120).raise_for_status()

    def terminate(self):
        self._api.delete(f"{API}/instances/{self.id}", timeout=120).raise_for_status()
```

```typescript agent37.ts theme={null}
const API = "https://api.agent37.com/v1";
const SANDBOX = "https://sandbox.agent37.app/v1";
const KEY = process.env.AGENT37_API_KEY!;

async function api<T>(path: string, init: RequestInit = {}): Promise<T> {
  const res = await fetch(`${API}${path}`, {
    ...init,
    headers: { Authorization: `Bearer ${KEY}`, "Content-Type": "application/json", ...init.headers },
  });
  if (!res.ok) throw new Error(`${res.status}: ${await res.text()}`);
  return res.json() as Promise<T>;
}

export const agent37 = {
  create: (body: Record<string, unknown> = {}) =>
    api<{ id: string; url: string }>("/instances", { method: "POST", body: JSON.stringify(body) }),
  exec: async (id: string, command: string, opts: { user?: "root"; background?: boolean } = {}) => {
    const res = await fetch(`${SANDBOX}/instances/${id}/exec`, {
      method: "POST",
      headers: { "X-Agent37-Key": KEY, "Content-Type": "application/json" },
      body: JSON.stringify({ command, ...opts }),
    });
    if (!res.ok) throw new Error(`${res.status}: ${await res.text()}`);
    return res.json() as Promise<{ exit_code: number; stdout: string; stderr: string; pid?: number }>;
  },
  snapshot: (id: string, name: string, mode: "filesystem" | "full" = "filesystem") =>
    api(`/instances/${id}/snapshot`, { method: "POST", body: JSON.stringify({ name, mode }) }),
  sleep: (id: string) => api(`/instances/${id}/sleep`, { method: "POST" }),
  terminate: (id: string) => api(`/instances/${id}`, { method: "DELETE" }),
};
```

## 3. Replace `modal.Sandbox` calls

```python Python (Agent37) theme={null}
from agent37 import Sandbox

sb = Sandbox.create(
    template="python-agent",
    resources={"cpu": 2, "memory": 4, "disk": 8},
    env={"PYTHONUNBUFFERED": "1"},
    auto_sleep=True,
    idle_timeout_seconds=900,
    network={"allow": ["github.com", "*.pypi.org"]},
)

res = sb.exec("python3 -c 'import pandas as pd; print(pd.__version__)'")
print(res["stdout"])

# Save a reusable snapshot template (starts new instances with the same files)
sb.snapshot_filesystem("python-agent-warm")

# Keep the sandbox around indefinitely: it sleeps when idle and wakes on the next exec
```

```python Calling your existing Modal GPU endpoint from Agent37 theme={null}
# Keep GPU inference on Modal and call it over HTTPS from your Agent37 CPU sandbox
res = sb.exec('curl -sS -X POST https://your-org--inference-predict.modal.run -d \'{"prompt":"..."}\'')
```

## 4. Adapting Modal-specific features

* **Splitting GPU and CPU workloads:** Keep `@app.function(gpu=...)` model inference, fine-tuning, and GPU RL workers on Modal, and expose them as HTTPS web endpoints that your Agent37 CPU sandboxes call. Your agent workspaces get persistent disks, native SSH, and 93 to 97 percent lower CPU compute bills without giving up Modal GPUs.
* **Persistent storage (`modal.Volume` / `snapshot_directory`):** Every Agent37 instance ships with a persistent local disk (up to 80 GB Default, 100 GB VM) that survives sleep, stop, restart, and template updates, eliminating most per-user Volume wiring. For datasets shared across many sandboxes, [mount an S3 or Cloudflare R2 bucket](https://www.agent37.com/docs/agents-api/mount-s3.md) as a folder with `rclone mount` on a VM (or sync with `rclone copy` on Default).
* **Secrets (`modal.Secret`):** Pass config the code has to read in `env`. For an API key it only has to use, set `network.rules`, and the real header is added to the site's calls outside the sandbox: `{ "rules": { "api.openai.com": { "headers": { "Authorization": "Bearer sk-..." } } } }`. See [Keep keys out of the sandbox](https://www.agent37.com/docs/agents-api/secret-injection.md). For LLM, Brave Search, and Composio calls, use [Managed services](https://www.agent37.com/docs/agents-api/managed-services.md).
* **Tunnels and browser access (`sb.tunnels()`):** You do not have to declare ports upfront. Any HTTP or WebSocket service listening on `0.0.0.0:<port>` is immediately reachable at `https://{id}-{port}.agent37.app` with `X-Agent37-Key`. Mint a [signed URL](https://www.agent37.com/docs/agents-api/urls.md#browser-access-with-signed-urls) for browser sessions or a [public port](https://www.agent37.com/docs/agents-api/public-ports.md) for webhooks. For raw TCP tunneling or interactive shells, use native [SSH](https://www.agent37.com/docs/agents-api/ssh.md) (`ssh -L`).
* **Command timeouts and streaming:** `exec` on `sandbox.agent37.app` waits up to 15 minutes for synchronous commands. For longer jobs, pass `"background": true` with output redirected to a log file (`python train.py > run.log 2>&1`) and poll or tail it with follow-up `exec` calls, or stream interactively over [SSH](https://www.agent37.com/docs/agents-api/ssh.md).
* **Warm starts and bursting:** Reuse one persistent sandbox per user or repo with `auto_sleep: true` so most wakes restore memory in under a second while asleep sandboxes cost \$0.32/mo for 4 GB disk. Running builds, compiles, or other sustained heavy CPU work? Use `"type": "performance"`. Need fast, consistent starts across a fleet? Ask about a [Performance account](https://www.agent37.com/docs/agents-api/billing.md#performance-accounts).

## 5. Move existing Volume data and cut over

1. **Export Modal Volume data** using `modal volume get <volume-name> / ./export` (or sync directly from a Modal Function to S3/R2).
2. **Import into Agent37:** For shared read/write datasets, point your Agent37 VMs at that S3/R2 bucket with [Mount an S3 bucket](https://www.agent37.com/docs/agents-api/mount-s3.md). For per-sandbox files, copy directly with `scp` over [SSH](https://www.agent37.com/docs/agents-api/ssh.md).
3. **Stage cutover:** Keep GPU functions on Modal and switch new CPU sandbox creations to Agent37 behind your sandbox wrapper. Once verified, stop creating CPU sandboxes on Modal and clean up unused Modal snapshots and volumes.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.