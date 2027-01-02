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

# Migrate from E2B to Agent37

> Move sandboxes from E2B to Agent37, cut usage spend by 90 to 96 percent, remove the 150 dollar Pro fee and 24-hour session cap, and keep memory-preserving sleep.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/migrate-from-e2b.md and follow it. Every other page is listed in https://www.agent37.com/docs/llms.txt.
Migrate my codebase from E2B to Agent37.
1. Inventory every E2B import and call site (e2b, @e2b/code-interpreter, @e2b/desktop, e2b_code_interpreter): Sandbox.create, Sandbox.connect, commands.run, files.read/write, pause/betaPause, setTimeout, getHost/sandboxDomain, templates, Volumes, and runCode.
2. Wrap both providers behind a single sandbox interface so new sessions run on Agent37 while existing E2B sandboxes stay intact until cutover.
3. Add a thin Agent37 client (fetch in TypeScript or requests in Python) calling https://api.agent37.com/v1 with Authorization: Bearer $AGENT37_API_KEY and https://sandbox.agent37.app/v1/instances/{id}/exec with X-Agent37-Key: $AGENT37_API_KEY.
4. Port e2b.Dockerfile templates to Agent37 templates with npx agent37 templates build . --name <template>.
5. Replace timeout rollover loops and manual pause/resume orchestration with auto_sleep: true and idle_timeout_seconds.
6. Run local tests first and do not kill E2B sandboxes or revoke E2B_API_KEY until I approve cutover.
My key is in AGENT37_API_KEY.
```

Move your sandboxes from E2B to Agent37 by replacing E2B SDK calls with Agent37's REST API (or the drop-in TypeScript/Python client below) and rebuilding E2B templates as Agent37 workspace templates. Agent37 instances have no 1-hour or 24-hour session deadline, require no monthly Pro subscription, and include persistent disks, idle auto-sleep with sub-second memory wakes, native SSH, and derivable preview URLs for every port.

## What you save

At published list rates for a 2 vCPU / 4 GB sandbox (E2B: \$0.000014/vCPU-s + \$0.0000045/GiB-s plus \$150/mo Pro plan for sessions over 1 hour and custom sizes; Agent37 Default: \$4.72/mo including 4 GB disk; Agent37 VM: \$11.32/mo; rates checked December 2026):

| Usage per sandbox | E2B (usage + \$150 Pro on 100x) | Agent37 Default | Savings (100 sandboxes) | Agent37 VM |
| - | - | - | - | - |
| Always-on (730 hrs/mo) | \$120.89/mo (\$12,239 for 100) | \$4.72/mo | **\$11,767/mo (96%)** | \$11.32/mo (91% less) |
| Active 4 hrs/day (120 hrs/mo), asleep the rest | \$19.87/mo (\$2,137 for 100) | \$1.04/mo | **\$2,033/mo (95%)** | \$2.13/mo (90% less) |
| Active 1 hr/day (30 hrs/mo), asleep the rest | \$4.97/mo (\$647 for 100) | \$0.50/mo | **\$597/mo (92%)** | \$0.77/mo (88% less) |

Agent37 has no recurring plan fee and bills sleeping instances for disk alone (\$0.08/GB-mo). See [Agent37 vs E2B](https://www.agent37.com/compare/e2b) for full pricing assumptions and lifecycle benchmarks.

## How E2B maps to Agent37

| E2B (SDK 2.x) | Agent37 |
| - | - |
| `E2B_API_KEY` | `AGENT37_API_KEY` (`sk_live_...`) |
| `e2b template build` / `Template` | `npx agent37 templates build . --name <name>` or `POST /v1/templates` |
| `Sandbox.create(template, { envs, timeoutMs })` | `POST /v1/instances` (`template`, `env`, `auto_sleep: true`; no max session timeout) |
| `Sandbox.connect(sandboxId)` | Keep the instance `id`; `exec`, `start`, or any URL request wakes a sleeping instance automatically |
| `sandbox.commands.run(cmd, { background })` | `POST https://sandbox.agent37.app/v1/instances/{id}/exec` (`background: true` for servers/jobs) |
| `sandbox.files.write(path, data)` / `read(path)` | Inline helper over `exec` (up to 1 MB), `scp` over [SSH](https://www.agent37.com/docs/agents-api/ssh.md), or [`/v1/files`](https://www.agent37.com/docs/agents-api/files) on agent templates |
| `sandbox.pause()` / `lifecycle: { onTimeout: "pause" }` | `POST /v1/instances/{id}/sleep` or `"auto_sleep": true, "idle_timeout_seconds": 900` |
| `sandbox.setTimeout(ms)` | Not needed for staying alive; instances run indefinitely or sleep when idle (`auto_delete_seconds` for automatic expiry) |
| `sandbox.kill()` | `DELETE /v1/instances/{id}` |
| `sandbox.getHost(port)` / `sandboxDomain` | `https://{id}-{port}.agent37.app` (`X-Agent37-Key`), [`signed-url`](https://www.agent37.com/docs/agents-api/urls#browser-access-with-signed-urls) for browsers, or [`public-ports`](https://www.agent37.com/docs/agents-api/public-ports) |
| `allowInternetAccess` / network allowlist | `"network": "deny-all"` or `{ "allow": ["github.com", "*.pypi.org"] }` |
| `Volume.create()` | Built-in persistent disk per instance, or [mount S3/R2](https://www.agent37.com/docs/agents-api/mount-s3.md) on VMs for shared storage |
| Firecracker microVM isolation | `"type": "default"` (gVisor, \$4.72/mo) or `"type": "vm"` (KVM VM with guest kernel and Docker, \$11.32/mo) |

## 1. Build your E2B template on Agent37

Create an API key in the [dashboard](https://www.agent37.com/dashboard/cloud/api-keys) (new accounts get \$5 free credit after adding a card). For general Linux code execution, you can start immediately with `agent37-base` (Node, Python, git, build tools) or `agent37-ubuntu` (`"type": "vm"`, Ubuntu with Docker and XFCE desktop).

If you have an `e2b.Dockerfile`, copy or rename it to `Dockerfile` in your build directory and build it into an Agent37 [workspace template](https://www.agent37.com/docs/agents-api/custom-image.md) (built on Agent37's infrastructure, no local Docker needed):

```bash theme={null}
export AGENT37_API_KEY=sk_live_...
cp e2b.Dockerfile Dockerfile
npx agent37 templates build . --name my-e2b-env
```

Two Dockerfile tips:

* Ensure the image keeps a main process running (`CMD ["sleep", "infinity"]` if you only run commands through `exec`, or your service bound to `0.0.0.0`).
* Install system tools and Python/Node packages outside `$HOME` (`/usr/local`, `/opt`, or `/app`), because the instance's persistent disk mounts at `$HOME` (`/root` or `/home/node`, or a custom `mount_path`).

## 2. Drop in a small Agent37 client

You do not need an npm or PyPI SDK to migrate cleanly. Add a compact client module using built-in `fetch` or `requests` (or start from the [one-file Python client](https://www.agent37.com/docs/python-sdk.md)) and point your existing E2B call sites at it:

```typescript agent37.ts theme={null}
const API = "https://api.agent37.com/v1";
const SANDBOX = "https://sandbox.agent37.app/v1";
const KEY = process.env.AGENT37_API_KEY!;

async function api<T>(path: string, init: RequestInit = {}): Promise<T> {
  const res = await fetch(`${API}${path}`, {
    ...init,
    headers: {
      Authorization: `Bearer ${KEY}`,
      "Content-Type": "application/json",
      ...init.headers,
    },
  });
  if (!res.ok) throw new Error(`${res.status}: ${await res.text()}`);
  return res.json() as Promise<T>;
}

export class Sandbox {
  constructor(public readonly id: string) {}

  static async create(params: Record<string, unknown> = {}) {
    const data = await api<{ id: string }>("/instances", {
      method: "POST",
      body: JSON.stringify({ auto_sleep: true, idle_timeout_seconds: 900, ...params }),
    });
    return new Sandbox(data.id);
  }

  static connect(id: string) {
    return new Sandbox(id);
  }

  async run(command: string, opts: { user?: "root"; background?: boolean } = {}) {
    const res = await fetch(`${SANDBOX}/instances/${this.id}/exec`, {
      method: "POST",
      headers: { "X-Agent37-Key": KEY, "Content-Type": "application/json" },
      body: JSON.stringify({ command, ...opts }),
    });
    if (!res.ok) throw new Error(`${res.status}: ${await res.text()}`);
    return res.json() as Promise<{ exit_code: number; stdout: string; stderr: string; pid?: number }>;
  }

  async writeFile(filePath: string, content: string | Buffer) {
    const b64 = Buffer.from(content).toString("base64");
    const q = JSON.stringify(filePath);
    return this.run(`mkdir -p "$(dirname ${q})" && printf '%s' '${b64}' | base64 -d > ${q}`);
  }

  async readFile(filePath: string) {
    const r = await this.run(`base64 -w0 ${JSON.stringify(filePath)}`);
    if (r.exit_code !== 0) throw new Error(r.stderr);
    return Buffer.from(r.stdout.trim(), "base64").toString("utf8");
  }

  hostUrl(port: number) {
    return `https://${this.id}-${port}.agent37.app`;
  }

  signedUrl(port: number, ttlSeconds = 300) {
    return api<{ url: string }>(`/instances/${this.id}/signed-url`, {
      method: "POST",
      body: JSON.stringify({ port, ttl_seconds: ttlSeconds }),
    });
  }

  pause() {
    return api(`/instances/${this.id}/sleep`, { method: "POST" });
  }

  kill() {
    return api(`/instances/${this.id}`, { method: "DELETE" });
  }
}
```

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
        body = {"auto_sleep": True, "idle_timeout_seconds": 900, **params}
        r = requests.post(f"{API}/instances", headers={"Authorization": f"Bearer {key}"}, json=body, timeout=120)
        r.raise_for_status()
        return cls(r.json()["id"], key)

    @classmethod
    def connect(cls, instance_id: str, api_key: str | None = None):
        return cls(instance_id, api_key)

    def run(self, command: str, user: str | None = None, background: bool = False):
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
        return self.run(f'mkdir -p "$(dirname {q})" && printf %s {shlex.quote(b64)} | base64 -d > {q}')

    def read_file(self, path: str) -> str:
        r = self.run(f"base64 -w0 {shlex.quote(path)}")
        if r["exit_code"] != 0:
            raise RuntimeError(r["stderr"])
        return base64.b64decode(r["stdout"].strip()).decode("utf-8")

    def host_url(self, port: int) -> str:
        return f"https://{self.id}-{port}.agent37.app"

    def pause(self):
        self._api.post(f"{API}/instances/{self.id}/sleep", timeout=120).raise_for_status()

    def kill(self):
        self._api.delete(f"{API}/instances/{self.id}", timeout=120).raise_for_status()
```

## 3. Replace E2B calls in your app

```typescript TypeScript theme={null}
import { Sandbox } from "./agent37";

// Create once per user or task; auto_sleep handles idle billing
const sb = await Sandbox.create({
  template: "my-e2b-env",
  resources: { cpu: 2, memory: 4, disk: 8 },
  env: { APP_ENV: "production" },
  network: { allow: ["github.com", "*.npmjs.org"] },
});

await sb.writeFile("/home/node/script.py", "print(2 + 2)\n");
const result = await sb.run("python3 /home/node/script.py");

// Later (even days later), connect and run: wakes transparently with memory intact
const same = Sandbox.connect(sb.id);
await same.run("ls -la /home/node");
```

```python Python theme={null}
from agent37 import Sandbox

sb = Sandbox.create(
    template="my-e2b-env",
    resources={"cpu": 2, "memory": 4, "disk": 8},
    env={"APP_ENV": "production"},
    network={"allow": ["github.com", "*.pypi.org"]},
)

sb.write_file("/home/node/script.py", "print(2 + 2)\n")
result = sb.run("python3 /home/node/script.py")
print(result["stdout"])
```

Notice what disappears when you move off E2B: you no longer need background timers calling `setTimeout()` to extend a 1-hour or 24-hour session ceiling, and `Sandbox.connect(id)` does not even need a round trip because `exec` and preview URL requests wake a sleeping instance automatically.

## 4. Adapting E2B-specific features

* **Code Interpreter (`@e2b/code-interpreter` / `runCode`):** For stateless scripts, write the code and run it via `exec` (installed packages and files persist on disk across calls). For persistent Jupyter notebook state between cells, install `jupyter-server` and `ipykernel` in your template, run it on port `8888`, and send cell execution requests over `https://{id}-8888.agent37.app` with `X-Agent37-Key`.
* **Desktop SDK (`@e2b/desktop`):** Create an `agent37-ubuntu` instance with `"type": "vm"`. It ships with an XFCE desktop and Firefox on port `6080`. Mint a [signed URL](https://www.agent37.com/docs/agents-api/desktop.md#open-the-desktop) for live human viewing/takeover, and drive screenshots, clicks, and typing over `exec` with `scrot`, `xdotool`, or Playwright. For mobile automation, use [`agent37-android`](https://www.agent37.com/docs/agents-api/android).
* **E2B Volumes and large file transfers:** Each Agent37 instance already keeps a persistent disk (up to 80 GB Default, 100 GB VM) across sleep, stop, restart, and updates. To share files across multiple instances or keep them past deletion, [mount an S3 or R2 bucket](https://www.agent37.com/docs/agents-api/mount-s3.md) on a VM with `rclone mount` (or sync with `rclone copy` on Default). For files over 1 MB, transfer directly with `scp` or `sftp` over native [SSH](https://www.agent37.com/docs/agents-api/ssh.md).
* **MCP gateway:** Run any MCP server inside the instance on its own port (reachable at `https://{id}-{port}.agent37.app` with `X-Agent37-Key`), or enable Agent37's built-in [Composio MCP integrations](https://www.agent37.com/docs/agents-api/integrations.md) so OAuth credentials stay off the sandbox.
* **Secrets and request transforms:** `network.rules` adds headers to a site's calls outside the sandbox, as E2B's does: `{ "rules": { "api.openai.com": { "headers": { "Authorization": "Bearer sk-..." } } } }`. A site with a rule is reachable without an entry in `allow`. See [Keep keys out of the sandbox](https://www.agent37.com/docs/agents-api/secret-injection.md). To send all traffic through a proxy of yours, set [`network.proxy`](https://www.agent37.com/docs/agents-api/instance-network#your-own-proxy), or use [Managed services](https://www.agent37.com/docs/agents-api/managed-services.md) for LLM and Brave Search calls with per-instance budgets.
* **Sub-second startup expectations:** Keep one persistent instance per user or workspace with `auto_sleep: true`; most wakes restore memory in under a second while asleep instances cost \$0.32/mo for 4 GB disk. If your app allocates brand-new sandboxes on a latency-critical HTTP request, keep a small standby pool of sleeping instances (wake on demand) or request a [Performance account](https://www.agent37.com/docs/agents-api/billing.md#performance-accounts).
* **Self-hosted BYOC:** If compliance mandates hosting the sandbox runtime inside your own AWS, GCP, or Azure VPC, keep those regulated workloads on E2B Enterprise BYOC and migrate your standard hosted sandboxes to Agent37.

## 5. Move data and cut over

1. **Export existing E2B files or Volumes:** Archive workspace data inside the E2B sandbox (`tar -czf /tmp/work.tar.gz /home/user`) and push to S3/R2 or download via `sandbox.files.read`.
2. **Load into Agent37:** Unpack over [SSH](https://www.agent37.com/docs/agents-api/ssh.md) (`scp work.tar.gz ab12cd34ef.agent37.app:/tmp/`) or pull from S3/R2 with `rclone copy`.
3. **Stage traffic:** Keep E2B and Agent37 behind your sandbox interface, send new sessions to Agent37, verify commands, URLs, and auto-sleep behavior, then retire E2B sandboxes and cancel the E2B Pro plan.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.