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

# Migrate from Daytona to Agent37

> Move Linux sandboxes from Daytona v2 or v0 to Agent37, cut compute spend by 90 to 96 percent, and keep persistent disks, memory sleep, SSH, and preview URLs.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/migrate-from-daytona.md and follow it. Every other page is listed in https://www.agent37.com/docs/llms.txt.
Migrate my codebase's Linux sandboxes from Daytona to Agent37.
1. Inventory every Daytona import and call site (@daytonaio/sdk, daytona_sdk, daytona.v2, daytona.v0): images, create, exec/executeCommand, runCode, fs methods, git methods, pause/stop/start, snapshots, forks, volumes, preview links, networkPolicy, env, and resources.
2. Put both providers behind one module so new sessions can run on Agent37 while existing Daytona sandboxes stay untouched until cutover.
3. Add a thin Agent37 client (fetch in TypeScript or requests in Python) using https://api.agent37.com/v1 with Authorization: Bearer $AGENT37_API_KEY for lifecycle calls, and https://sandbox.agent37.app/v1/instances/{id}/exec with X-Agent37-Key: $AGENT37_API_KEY for commands.
4. Port Dockerfiles to workspace templates with npx agent37 templates build . --name <template>.
5. Keep any Windows, macOS, or GPU jobs on Daytona; move all Linux CPU sandboxes to Agent37 with auto_sleep enabled where sandboxes sit idle.
6. Run local checks first and do not delete existing Daytona sandboxes or revoke DAYTONA_API_KEY until I confirm cutover.
My key is in AGENT37_API_KEY.
```

Move your Linux sandboxes from Daytona to Agent37 by swapping Daytona SDK calls for Agent37's REST API (or a small TypeScript/Python client module below) and building your Dockerfiles as Agent37 workspace templates. Agent37 keeps the capabilities Daytona workloads rely on: image `ENTRYPOINT`, persistent disks, idle auto-sleep with memory restore, wake-on-request, signed preview URLs, native SSH, and full Linux VMs with Docker and memory-preserving snapshots.

## What you save

At published list rates for a 2 vCPU / 4 GB sandbox (Daytona: \$0.0504/vCPU-hr + \$0.0162/GiB-hr; Agent37 Default: \$4.72/mo including 4 GB disk; Agent37 VM with its own kernel: \$11.32/mo; rates checked December 2026):

| Usage per sandbox | Daytona | Agent37 Default | Savings (100 sandboxes) | Agent37 VM |
| - | - | - | - | - |
| Always-on (730 hrs/mo) | \$120.89/mo | \$4.72/mo | **\$11,617/mo (96%)** | \$11.32/mo (91% less) |
| Active 4 hrs/day (120 hrs/mo), asleep the rest | \$19.87/mo | \$1.04/mo | **\$1,883/mo (95%)** | \$2.13/mo (89% less) |
| Active 1 hr/day (30 hrs/mo), asleep the rest | \$4.97/mo | \$0.50/mo | **\$447/mo (90%)** | \$0.77/mo (84% less) |

Agent37 prices include 4 GB of persistent disk while running or asleep (\$0.08/GB-mo) with no subscription fee. See [Agent37 vs Daytona](https://www.agent37.com/compare/daytona) for full pricing assumptions and lifecycle benchmarks.

## How Daytona maps to Agent37

Daytona ships two SDK generations: SDK 2.x (`daytona.v2`) and SDK 0.x (`@daytonaio/sdk` / `daytona.v0`). Both map directly to Agent37:

| Daytona v2 (`daytona.v2`) | Daytona v0 (SDK 0.x) | Agent37 |
| - | - | - |
| `DAYTONA_API_KEY` | `DAYTONA_API_KEY` | `AGENT37_API_KEY` (`sk_live_...`) |
| `daytona.v2.images` / Dockerfile | `daytona.snapshot.create()` | `npx agent37 templates build . --name <name>` or `POST /v1/templates` |
| `daytona.v2.create({ image, resources, env, persistent: true })` | `daytona.create({ snapshot, envVars })` | `POST /v1/instances` (persistent by default; omit `type` for Default or pass `"type": "vm"` for a KVM VM) |
| `sandbox.exec(cmd)` | `process.executeCommand(cmd)` / `process.exec(cmd)` | `POST https://sandbox.agent37.app/v1/instances/{id}/exec` (`X-Agent37-Key`) |
| `sandbox.fs.uploadFile` / `writeBytes` | `fs.uploadFile` / `downloadFile` | Helper over `exec` (up to 1 MB), `scp` over [SSH](https://www.agent37.com/docs/agents-api/ssh.md), or [`/v1/files`](https://www.agent37.com/docs/agents-api/files) on agent templates |
| `sandbox.pause()` | `sandbox.stop()` / `autoStopInterval` | `POST /v1/instances/{id}/sleep` or `"auto_sleep": true` (keeps memory and disk; bills disk alone) |
| `lifecyclePolicy.idleExpirySeconds` | `autoStopInterval` | `"auto_sleep": true, "idle_timeout_seconds": 900` (300 to 259,200 s) |
| `lifecyclePolicy.wakeOnRequest` | Wake on request | Enabled by default (`"auto_wake": true`); wakes on URL request, `exec`, `start`, or SSH |
| `sandbox.stop()` / `start()` | `sandbox.stop()` / `start()` | `POST /v1/instances/{id}/stop` and `POST /v1/instances/{id}/start` |
| `daytona.v2.delete(sandbox)` | `daytona.delete(sandbox)` | `DELETE /v1/instances/{id}` |
| `daytona.v2.get(id)` / `search()` | `daytona.get()` / `list()` | `GET /v1/instances/{id}` and `GET /v1/instances` |
| `sandbox.ports.previewLink(port)` | `sandbox.getPreviewLink(port)` | `https://{id}-{port}.agent37.app` (`X-Agent37-Key`) or `POST /v1/instances/{id}/signed-url` for browsers |
| `sandbox.ports.expose(port, { public: true })` | `sandbox.setPublic()` | `POST /v1/instances/{id}/public-ports` or `public_ports` on create |
| `sandbox.captureImage()` | `sandbox.createSnapshot()` | `POST /v1/instances/{id}/snapshot` (`"mode": "filesystem"`) |
| `sandbox.createSnapshot()` (memory + disk) | VM memory snapshot | `POST /v1/instances/{id}/snapshot` with `"mode": "full"` on `vm` or `performance` instances |
| `sandbox.fork()` | `sandbox.fork()` | `POST /v1/instances/{id}/fork` (files copy; use `"mode": "full"` snapshot to clone running VM memory) |
| `networkPolicy` (`blockAll`, `allowDomains`, `allowCidrs`) | `networkBlockAll`, `domainAllowList` | `"network": "deny-all"` or `{ "allow": ["github.com", "*.npmjs.org", "203.0.113.0/24"] }` |
| Volumes | Volumes | Persistent instance disk by default, or [mount S3/R2](https://www.agent37.com/docs/agents-api/mount-s3.md) on VMs |

## 1. Set your API key and build your template

Create an API key in the [dashboard](https://www.agent37.com/dashboard/cloud/api-keys) (new accounts get \$5 free credit after adding a card). If you used Daytona's base image, start directly with Agent37's `agent37-base` (Node, Python, git, build tools) or `agent37-ubuntu` (`"type": "vm"`, Ubuntu with Docker, Compose, buildx, and XFCE desktop).

If you built a custom Daytona image from a Dockerfile, publish it as a [workspace template](https://www.agent37.com/docs/agents-api/custom-image.md) with one command (built on Agent37's infrastructure, no local Docker required):

```bash theme={null}
export AGENT37_API_KEY=sk_live_...
npx agent37 templates build . --name my-sandbox --default-port 3000
```

Keep two image details in mind:

* Your `ENTRYPOINT` or `CMD` runs automatically when the instance boots and must stay running (use `CMD ["sleep", "infinity"]` if you only drive the sandbox via `exec`).
* Bake binaries and packages into `/usr/local`, `/opt`, or `/app`. Files baked into `$HOME` (`/root` or `/home/node`, or a custom `mount_path`) are masked at runtime by the instance's persistent disk.

## 2. Drop in a small Agent37 client

Agent37's REST surface is small enough that you do not need a heavy SDK package. Add a thin client module in your repo (or copy the [one-file Python client](https://www.agent37.com/docs/python-sdk.md)) so every call site stays typed and clean. Lifecycle calls go to `https://api.agent37.com/v1` with `Authorization: Bearer`; commands go directly to `https://sandbox.agent37.app/v1` with `X-Agent37-Key` for low latency.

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

export const agent37 = {
  create: (body: Record<string, unknown> = {}) =>
    api<{ id: string; status: string; url: string }>("/instances", {
      method: "POST",
      body: JSON.stringify(body),
    }),
  get: (id: string) => api<Record<string, unknown>>(`/instances/${id}`),
  exec: async (id: string, command: string, opts: { user?: "root"; background?: boolean } = {}) => {
    const res = await fetch(`${SANDBOX}/instances/${id}/exec`, {
      method: "POST",
      headers: { "X-Agent37-Key": KEY, "Content-Type": "application/json" },
      body: JSON.stringify({ command, ...opts }),
    });
    if (!res.ok) throw new Error(`${res.status}: ${await res.text()}`);
    return res.json() as Promise<{ exit_code: number; stdout: string; stderr: string; pid?: number }>;
  },
  writeFile: (id: string, filePath: string, content: string | Buffer) => {
    const b64 = Buffer.from(content).toString("base64");
    const q = JSON.stringify(filePath);
    return agent37.exec(id, `mkdir -p "$(dirname ${q})" && printf '%s' '${b64}' | base64 -d > ${q}`);
  },
  readFile: async (id: string, filePath: string) => {
    const r = await agent37.exec(id, `base64 -w0 ${JSON.stringify(filePath)}`);
    if (r.exit_code !== 0) throw new Error(r.stderr);
    return Buffer.from(r.stdout.trim(), "base64");
  },
  signedUrl: (id: string, port: number, ttlSeconds = 300) =>
    api<{ url: string }>(`/instances/${id}/signed-url`, {
      method: "POST",
      body: JSON.stringify({ port, ttl_seconds: ttlSeconds }),
    }),
  sleep: (id: string) => api(`/instances/${id}/sleep`, { method: "POST" }),
  start: (id: string) => api(`/instances/${id}/start`, { method: "POST" }),
  snapshot: (id: string, name: string, mode: "filesystem" | "full" = "filesystem") =>
    api(`/instances/${id}/snapshot`, { method: "POST", body: JSON.stringify({ name, mode }) }),
  fork: (id: string, body: Record<string, unknown> = {}) =>
    api<{ id: string }>(`/instances/${id}/fork`, { method: "POST", body: JSON.stringify(body) }),
  delete: (id: string) => api(`/instances/${id}`, { method: "DELETE" }),
};
```

```python agent37.py theme={null}
import base64
import os
import shlex
import requests

API = "https://api.agent37.com/v1"
SANDBOX = "https://sandbox.agent37.app/v1"


class Agent37:
    def __init__(self, api_key: str | None = None):
        key = api_key or os.environ["AGENT37_API_KEY"]
        self.api = requests.Session()
        self.api.headers["Authorization"] = f"Bearer {key}"
        self.sandbox = requests.Session()
        self.sandbox.headers["X-Agent37-Key"] = key

    def create(self, **params):
        r = self.api.post(f"{API}/instances", json=params or {}, timeout=120)
        r.raise_for_status()
        return r.json()

    def exec(self, instance_id: str, command: str, user: str | None = None, background: bool = False):
        body = {"command": command}
        if user:
            body["user"] = user
        if background:
            body["background"] = True
        r = self.sandbox.post(f"{SANDBOX}/instances/{instance_id}/exec", json=body, timeout=900)
        r.raise_for_status()
        return r.json()

    def write_file(self, instance_id: str, path: str, data: bytes | str):
        raw = data.encode() if isinstance(data, str) else data
        b64 = base64.b64encode(raw).decode()
        q = shlex.quote(path)
        return self.exec(instance_id, f'mkdir -p "$(dirname {q})" && printf %s {shlex.quote(b64)} | base64 -d > {q}')

    def read_file(self, instance_id: str, path: str) -> bytes:
        r = self.exec(instance_id, f"base64 -w0 {shlex.quote(path)}")
        if r["exit_code"] != 0:
            raise RuntimeError(r["stderr"])
        return base64.b64decode(r["stdout"].strip())

    def signed_url(self, instance_id: str, port: int, ttl_seconds: int = 300):
        r = self.api.post(f"{API}/instances/{instance_id}/signed-url", json={"port": port, "ttl_seconds": ttl_seconds})
        r.raise_for_status()
        return r.json()["url"]

    def sleep(self, instance_id: str):
        self.api.post(f"{API}/instances/{instance_id}/sleep", timeout=120).raise_for_status()

    def start(self, instance_id: str):
        self.api.post(f"{API}/instances/{instance_id}/start", timeout=120).raise_for_status()

    def snapshot(self, instance_id: str, name: str, mode: str = "filesystem"):
        r = self.api.post(f"{API}/instances/{instance_id}/snapshot", json={"name": name, "mode": mode}, timeout=120)
        r.raise_for_status()
        return r.json()

    def delete(self, instance_id: str):
        self.api.delete(f"{API}/instances/{instance_id}", timeout=120).raise_for_status()
```

## 3. Translate sandbox creation, commands, and URLs

Replace Daytona's create, exec, file, preview, and network calls with the client above:

```typescript TypeScript (Agent37) theme={null}
import { agent37 } from "./agent37";

const sb = await agent37.create({
  template: "my-sandbox",            // or omit for agent37-base
  resources: { cpu: 2, memory: 4, disk: 8 },
  env: { NODE_ENV: "production" },
  auto_sleep: true,
  idle_timeout_seconds: 900,         // sleeps after 15 min idle, wakes on request
  network: { allow: ["github.com", "*.npmjs.org"] },
  metadata: { user_id: "usr_42" },
});

await agent37.writeFile(sb.id, "/home/node/app.py", "print('hello from agent37')\n");
const out = await agent37.exec(sb.id, "python3 /home/node/app.py");

// Background server, then a browser-safe signed preview URL
await agent37.exec(sb.id, "python3 -m http.server 3000 > server.log 2>&1", { background: true });
const { url } = await agent37.signedUrl(sb.id, 3000, 600);
```

```python Python (Agent37) theme={null}
from agent37 import Agent37

a37 = Agent37()
sb = a37.create(
    template="my-sandbox",
    resources={"cpu": 2, "memory": 4, "disk": 8},
    env={"PYTHONUNBUFFERED": "1"},
    auto_sleep=True,
    idle_timeout_seconds=900,
    network={"allow": ["github.com", "*.pypi.org"]},
    metadata={"user_id": "usr_42"},
)

a37.write_file(sb["id"], "/home/node/app.py", "print('hello from agent37')\n")
out = a37.exec(sb["id"], "python3 /home/node/app.py")
url = a37.signed_url(sb["id"], port=3000, ttl_seconds=600)
```

Every port your service listens on is immediately reachable at `https://{id}-{port}.agent37.app` with `X-Agent37-Key` (no registration step). Use [`POST /v1/instances/{id}/signed-url`](https://www.agent37.com/docs/agents-api/urls#browser-access-with-signed-urls) for time-boxed browser links, and [`POST /v1/instances/{id}/public-ports`](https://www.agent37.com/docs/agents-api/public-ports) for permanent unauthenticated URLs such as webhooks.

## 4. Adapting Daytona-specific features

* **Choosing Default vs VM (`type`):** Omit `type` (gVisor) for most coding agents and scripts (\$4.72/mo at 2 vCPU / 4 GB). Pass `"type": "vm"` (\$11.32/mo) when you need a guest kernel, Docker/Compose/buildx, `systemd` as PID 1, S3 FUSE mounts, `"mode": "full"` memory snapshots, or EU placement (`region: "eu"`). Pass `"type": "performance"` for builds, compiles, and other sustained heavy CPU work. See [Instance sizing](https://www.agent37.com/docs/agents-api/instance-sizing.md) and [VM instances](https://www.agent37.com/docs/agents-api/vm-instances.md).
* **Memory-preserving forks:** `POST /v1/instances/{id}/fork` copies files on every instance type. To spawn new instances that inherit running processes and memory state (like Daytona's memory fork), take a VM [snapshot](https://www.agent37.com/docs/agents-api/instances/snapshot.md#keep-running-programs) with `"mode": "full"` and create instances from that snapshot template.
* **Volumes and large file transfers:** Most single-sandbox Daytona volumes are no longer needed because every Agent37 instance has a persistent local disk (up to 80 GB Default, 100 GB VM) that survives stop, sleep, restart, and template updates. For files shared across multiple instances, [mount an S3 or Cloudflare R2 bucket](https://www.agent37.com/docs/agents-api/mount-s3.md) with `rclone mount` on a VM (or sync with `rclone copy` on Default). For transferring files larger than 1 MB, use `scp` or `sftp` over [SSH](https://www.agent37.com/docs/agents-api/ssh.md).
* **Code execution kernels (`runCode`):** Run Python/Node scripts directly via `exec` (files and installed packages persist across calls). If you need a stateful kernel between calls, start `jupyter-server` or a persistent worker process in your template and hit its preview URL `https://{id}-8888.agent37.app`.
* **Git methods (`git.clone`, `git.commit`, `git.push`):** `git` is preinstalled in every base template. Call `git` directly through `exec` using a short-lived GitHub App installation token or deploy key.
* **Sessions, PTY, and SSH:** Use native OpenSSH (`npx agent37 ssh setup` then `ssh root@{id}.agent37.app` for interactive PTY, `-L` port forwarding, and VS Code Remote SSH), embed the built-in browser terminal on port `7681` via a signed URL, or run `tmux` through `exec`.
* **Desktop and Computer Use:** Create an `agent37-ubuntu` VM (`"type": "vm"`), which runs XFCE and Firefox on port `6080` (open or embed via signed URL; drive with Playwright, `xdotool`, or `scrot` over `exec`), or `agent37-android` for Android 14 and ADB. See [Browser and desktop](https://www.agent37.com/docs/agents-api/desktop.md).
* **Secrets and outbound proxy:** Keep API keys out of the sandbox with `network.rules`, which adds the real header to a site's calls outside it: `{ "rules": { "api.openai.com": { "headers": { "Authorization": "Bearer sk-..." } } } }` (see [Keep keys out of the sandbox](https://www.agent37.com/docs/agents-api/secret-injection.md)). Your code keeps a placeholder in `env`. To send all traffic through a proxy of yours, set [`network.proxy`](https://www.agent37.com/docs/agents-api/instance-network#your-own-proxy). For LLM, Brave Search, and Composio OAuth calls, use [Managed services](https://www.agent37.com/docs/agents-api/managed-services.md) so provider keys never enter the sandbox.
* **Cold-start sensitivity:** Reuse one persistent instance per user or repo with `auto_sleep: true`; most wakes restore memory in under a second while asleep instances bill \$0.32/mo for 4 GB disk. If you need instant allocation for first-time sessions, keep a small standby pool of sleeping instances or ask about a [Performance account](https://www.agent37.com/docs/agents-api/billing.md#performance-accounts).
* **Windows, macOS, GPUs, and BYOC:** Agent37 runs managed Linux sandboxes and VMs. If you have Windows, macOS, GPU, or self-hosted BYOC workloads, keep those specific jobs on Daytona and move your Linux CPU sandboxes to Agent37 behind the same provider interface.

## 5. Move existing files and cut over safely

1. **Archive files out of an existing Daytona sandbox** (`tar -czf /tmp/export.tar.gz /workspace` and download via Daytona `fs.downloadFile`, or push directly to an S3/R2 bucket).
2. **Import into the Agent37 instance** over [SSH](https://www.agent37.com/docs/agents-api/ssh.md) (`scp export.tar.gz ab12cd34ef.agent37.app:/tmp/` then unpack via `exec`) or pull from S3/R2 with `rclone copy`.
3. **Run dual-provider cutover:** Route new sessions to Agent37 while existing sessions finish on Daytona. Verify commands, preview URLs, auto-sleep wakes, and network rules before retiring Daytona sandboxes and revoking `DAYTONA_API_KEY`.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.