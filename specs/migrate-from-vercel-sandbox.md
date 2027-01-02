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

# Migrate from Vercel Sandbox to Agent37

> Move sandboxes from Vercel Sandbox to Agent37, cut compute spend by 85 to 98 percent even at low CPU use, and keep ENTRYPOINT, memory sleep, SSH, and signed URLs.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/migrate-from-vercel-sandbox.md and follow it. Every other page is listed in https://www.agent37.com/docs/llms.txt.
Migrate my codebase from Vercel Sandbox (@vercel/sandbox or vercel Python SDK) to Agent37.
1. Inventory every Vercel Sandbox import and call site: Sandbox.create, Sandbox.get, Sandbox.getOrCreate, Sandbox.list, runCommand, fs.writeFile/readFileToBuffer, domain(port), stop, delete, snapshot, fork, Drives, onResume hooks, and networkPolicy.
2. Keep my frontend/API hosted where it is (including Vercel if applicable); only swap the sandbox provider calls to Agent37 behind one module so we can cut over cleanly.
3. Add a thin Agent37 client using fetch (TypeScript) or requests (Python) calling https://api.agent37.com/v1 with Authorization: Bearer $AGENT37_API_KEY and https://sandbox.agent37.app/v1/instances/{id}/exec with X-Agent37-Key: $AGENT37_API_KEY.
4. Build custom images into workspace templates with npx agent37 templates build . --name <template> (Agent37 runs ENTRYPOINT and CMD automatically).
5. Replace manual timeout tracking, extendTimeout, and onResume process restarts with auto_sleep: true and idle_timeout_seconds.
6. Run local checks first and do not delete Vercel sandboxes or Drives until I approve cutover.
My key is in AGENT37_API_KEY.
```

Keep your Next.js app or API hosted on Vercel if you want, and point its sandbox calls at Agent37 over HTTPS. Moving the sandboxes themselves cuts monthly spend by 85 to 98 percent (even with zero billed CPU, Vercel's 4 GB provisioned memory alone costs \$61.90/mo versus \$4.72/mo on Agent37 Default or \$11.32/mo on an Agent37 VM) and removes Vercel Sandbox's 45-minute Hobby and 24-hour Pro session limits. You also get back automatic image `ENTRYPOINT`, idle auto-sleep with memory restore, wake-on-request, private and signed preview URLs, and native SSH.

## What you save

At published list rates for a 2 vCPU / 4 GB sandbox (Vercel Sandbox `iad1`: \$0.128/active-vCPU-hr + \$0.0212/GB-hr provisioned memory; Agent37 Default: \$4.72/mo including 4 GB disk; Agent37 VM: \$11.32/mo; rates checked December 2026):

| Usage per sandbox | Vercel Sandbox | Agent37 Default | Savings (100 sandboxes) | Agent37 VM |
| - | - | - | - | - |
| Always-on (730 hrs/mo, 100% CPU) | \$248.78/mo | \$4.72/mo | **\$24,406/mo (98%)** | \$11.32/mo (95% less) |
| Always-on (730 hrs/mo, 10% active CPU) | \$80.59/mo | \$4.72/mo | **\$7,587/mo (94%)** | \$11.32/mo (86% less) |
| Always-on (730 hrs/mo, 0% CPU floor) | \$61.90/mo | \$4.72/mo | **\$5,718/mo (92%)** | \$11.32/mo (82% less) |
| Active 4 hrs/day (120 hrs/mo, 10% CPU), asleep the rest | \$13.25/mo | \$1.04/mo | **\$1,220/mo (92%)** | \$2.13/mo (84% less) |
| Active 1 hr/day (30 hrs/mo, 10% CPU), asleep the rest | \$3.31/mo (+snap) | \$0.50/mo | **\$281/mo (85%)** | \$0.77/mo (77% less) |

Excludes Vercel Pro (\$20/mo, with \$20 credit), snapshot storage (\$0.08/GB-mo), Drive storage (\$0.05/GB-mo), and data transfer (\$0.15/GB). Agent37 includes 4 GB persistent disk in every row above with no subscription fee. See [Agent37 vs Vercel Sandbox](https://www.agent37.com/compare/vercel) for full pricing assumptions and benchmarks.

## How Vercel Sandbox maps to Agent37

| Vercel Sandbox (`@vercel/sandbox` 2.x) | Agent37 |
| - | - |
| `VERCEL_OIDC_TOKEN` or token + team/project ID | Single `AGENT37_API_KEY` (`sk_live_...`) works from Vercel Functions or any host |
| Managed image / Vercel Container Registry | `agent37-base`, `agent37-ubuntu` (`"type": "vm"`), `npx agent37 templates build .`, or any registry via `image_ref` |
| `Sandbox.create({ name, resources, env, ports })` | `POST /v1/instances` (persistent by default; no need to pre-declare ports) |
| `Sandbox.get({ name })` / `Sandbox.list()` | Store returned `id` (or tag via `name` / `metadata`) and call `GET /v1/instances/{id}` or `GET /v1/instances` |
| `sandbox.runCommand(cmd, args, { detached, sudo })` | `POST https://sandbox.agent37.app/v1/instances/{id}/exec` (`user: "root"`, `background: true`; runs via `sh -c`) |
| `sandbox.fs.writeFile` / `readFileToBuffer` | Inline helper over `exec` (up to 1 MB), `scp` over [SSH](https://www.agent37.com/docs/agents-api/ssh.md), or [`/v1/files`](https://www.agent37.com/docs/agents-api/files) on agent templates |
| `sandbox.stop()` (saves files only, kills processes) | `POST /v1/instances/{id}/sleep` or `"auto_sleep": true` (saves files AND process memory; wakes on request) |
| `onResume` hook to restart processes | Usually unnecessary: sleeping wakes restore running processes; `ENTRYPOINT` also runs automatically on cold boot |
| `timeout` / `extendTimeout()` (max 45m Hobby / 24h Pro) | No session deadline; set `"auto_sleep": true, "idle_timeout_seconds": 900` (and optional `auto_delete_seconds`) |
| `sandbox.delete()` | `DELETE /v1/instances/{id}` |
| `sandbox.domain(port)` (public only; 410 when stopped) | `https://{id}-{port}.agent37.app` (`X-Agent37-Key`), [`signed-url`](https://www.agent37.com/docs/agents-api/urls#browser-access-with-signed-urls), or [`public-ports`](https://www.agent37.com/docs/agents-api/public-ports); all wake a sleeper transparently |
| `sandbox.snapshot()` (stops session, files only) | `POST /v1/instances/{id}/snapshot` (instance stays running; `"mode": "full"` on VMs keeps running programs) |
| `Sandbox.fork()` | `POST /v1/instances/{id}/fork` (files copy; use `"mode": "full"` VM snapshot to clone running processes) |
| Vercel Drives | Built-in persistent disk per instance, or [mount S3/R2](https://www.agent37.com/docs/agents-api/mount-s3.md) on VMs for shared storage |
| `networkPolicy` | `"network": "allow-all"`, `"deny-all"`, or `{ "allow": ["github.com", "*.npmjs.org", "203.0.113.0/24"] }` |

## 1. Set your key and register your image

Create an API key in the [dashboard](https://www.agent37.com/dashboard/cloud/api-keys) (new accounts get \$5 free credit after adding a card) and add `AGENT37_API_KEY` to your Vercel project environment variables (or `.env.local`).

If you used Vercel's default image, start with `agent37-base` (Node, Python, git, build tools) or `agent37-ubuntu` (`"type": "vm"`, Ubuntu 26.04 with Docker, Compose, buildx, and XFCE desktop). If you pushed a custom image to Vercel Container Registry, build its `Dockerfile` directly into an Agent37 [workspace template](https://www.agent37.com/docs/agents-api/custom-image.md) (or pass its public/private `image_ref`):

```bash theme={null}
export AGENT37_API_KEY=sk_live_...
npx agent37 templates build . --name my-sandbox --default-port 3000
```

Unlike Vercel Sandbox, Agent37 runs your image's `ENTRYPOINT` and `CMD` automatically on boot (including `systemd` as PID 1 on VMs). Make sure the main process stays running (`CMD ["sleep", "infinity"]` if you only drive it via `exec`), and install system tools outside `$HOME` (`/usr/local`, `/opt`, or `/app`) because the persistent disk mounts at `$HOME` or your custom `mount_path`.

## 2. Drop in a small Agent37 client

You can call Agent37 directly from Next.js Route Handlers, Server Actions, or Python backends with built-in `fetch` or `requests` (or copy the [one-file Python client](https://www.agent37.com/docs/python-sdk.md)). Drop this small module into your codebase to replace `@vercel/sandbox`:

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

  static get(id: string) {
    return new Sandbox(id);
  }

  async runCommand(command: string, opts: { user?: "root"; background?: boolean } = {}) {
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
    return this.runCommand(`mkdir -p "$(dirname ${q})" && printf '%s' '${b64}' | base64 -d > ${q}`);
  }

  async readFileToBuffer(filePath: string) {
    const r = await this.runCommand(`base64 -w0 ${JSON.stringify(filePath)}`);
    if (r.exit_code !== 0) throw new Error(r.stderr);
    return Buffer.from(r.stdout.trim(), "base64");
  }

  domain(port: number) {
    return `https://${this.id}-${port}.agent37.app`;
  }

  signedUrl(port: number, ttlSeconds = 300) {
    return api<{ url: string }>(`/instances/${this.id}/signed-url`, {
      method: "POST",
      body: JSON.stringify({ port, ttl_seconds: ttlSeconds }),
    });
  }

  publicPort(port: number, prefix?: string) {
    return api<{ url: string }>(`/instances/${this.id}/public-ports`, {
      method: "POST",
      body: JSON.stringify({ port, ...(prefix ? { prefix } : {}) }),
    });
  }

  sleep() {
    return api(`/instances/${this.id}/sleep`, { method: "POST" });
  }

  snapshot(name: string, mode: "filesystem" | "full" = "filesystem") {
    return api(`/instances/${this.id}/snapshot`, { method: "POST", body: JSON.stringify({ name, mode }) });
  }

  delete() {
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

    def run_command(self, command: str, user: str | None = None, background: bool = False):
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
        return self.run_command(f'mkdir -p "$(dirname {q})" && printf %s {shlex.quote(b64)} | base64 -d > {q}')

    def read_file(self, path: str) -> bytes:
        r = self.run_command(f"base64 -w0 {shlex.quote(path)}")
        if r["exit_code"] != 0:
            raise RuntimeError(r["stderr"])
        return base64.b64decode(r["stdout"].strip())

    def sleep(self):
        self._api.post(f"{API}/instances/{self.id}/sleep", timeout=120).raise_for_status()

    def delete(self):
        self._api.delete(f"{API}/instances/{self.id}", timeout=120).raise_for_status()
```

## 3. Replace Vercel Sandbox calls

```typescript TypeScript (Next.js Route Handler or backend) theme={null}
import { Sandbox } from "./agent37";

const sb = await Sandbox.create({
  template: "my-sandbox",
  resources: { cpu: 2, memory: 4, disk: 8 },
  name: "workspace-user-42",
  env: { NODE_ENV: "development" },
  network: { allow: ["github.com", "*.npmjs.org"] },
});

await sb.writeFile("/home/node/hello.js", "console.log('ready')\n");
const out = await sb.runCommand("node /home/node/hello.js");

// Start a dev server; browser users get a signed URL, webhooks get a public port
await sb.runCommand("npm run dev -- --host 0.0.0.0 --port 3000 > dev.log 2>&1", { background: true });
const { url } = await sb.signedUrl(3000, 600);
```

## 4. Adapting Vercel-specific features

* **No more `onResume` or HTTP 410 wake handling:** On Vercel Sandbox, stopping kills processes and requests to a stopped URL return HTTP 410 until your backend resumes it. On Agent37, `auto_sleep: true` checkpoints process memory and any request to an instance URL, preview URL, signed URL, public port, or `exec` wakes the instance transparently (usually in under a second). Set `"auto_wake": false` if you prefer explicit wakes via `start` or `exec`.
* **Unique lookup by name (`Sandbox.get({ name })`):** Agent37 identifies instances by their 10-character `id` (`name` is a display label, not a unique key). Store the returned `id` beside your user or session record in your database (just as you stored Vercel's `name`), or tag instances with `metadata` and filter from `GET /v1/instances`.
* **Vercel Drives:** Single-sandbox persistence is already built into every Agent37 instance's disk (up to 80 GB Default, 100 GB VM). For files shared across multiple sandboxes or retained after deletion, [mount an S3 or Cloudflare R2 bucket](https://www.agent37.com/docs/agents-api/mount-s3.md) on a VM with `rclone mount` (or sync with `rclone copy` on Default).
* **Firewall credential brokering:** A `transform` with headers becomes an entry in `network.rules`: `{ "rules": { "api.github.com": { "headers": { "Authorization": "Bearer ghp_..." } } } }`. `forward_to` sends a site's calls to a server of yours: the call's own path is added to the URL you give, and `X-Forwarded-Host` names the site. Rules apply to a whole site, so a rule that matched on method or path has to move to that server. See [Keep keys out of the sandbox](https://www.agent37.com/docs/agents-api/secret-injection.md). For LLM, Brave Search, and Composio OAuth calls, use [Managed services](https://www.agent37.com/docs/agents-api/managed-services.md) so provider keys never enter the sandbox.
* **Regions (`iad1` and 19 Vercel regions vs `us`, `eu`, `ap-south`):** Agent37 runs `default`, `vm`, and `performance` in `us` and `ap-south` (India or Singapore), and `vm` / `performance` in `eu` (France/UK), at the same prices everywhere. Even at the VM rate (\$11.32/mo), EU and Asia instances are still 82 to 95 percent cheaper than Vercel Sandbox.
* **Docker and guest-kernel workloads:** Pass `"type": "vm"` (or `"template": "agent37-ubuntu", "type": "vm"`) for Docker, Compose, buildx, `systemd`, and `"mode": "full"` memory-preserving snapshots.
* **Large files and interactive terminals:** For files over 1 MB or interactive debugging, use native [SSH](https://www.agent37.com/docs/agents-api/ssh.md) (`scp`, `sftp`, interactive PTY, and VS Code Remote SSH) on any template.

## 5. Move existing files and cut over

1. **Export files from Vercel sandboxes or Drives:** Archive files inside the Vercel sandbox (`tar -czf /tmp/work.tar.gz /vercel`) and download via `readFileToBuffer` or push to an S3/R2 bucket.
2. **Import into Agent37:** Transfer with `scp` over [SSH](https://www.agent37.com/docs/agents-api/ssh.md) or pull from S3/R2 with `rclone copy`.
3. **Cut over cleanly:** Keep your Vercel app deployed as-is; add `AGENT37_API_KEY` to Vercel env vars, route new sessions to Agent37 behind your sandbox module, verify previews and auto-sleep, then delete unused Vercel sandboxes and Drives.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.