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

# Migrate from Cloudflare Sandbox to Agent37

> Move off Cloudflare Sandbox SDK 0.x or Durable Object container wrappers to Agent37, simplify your control plane, and cut compute spend by 67 to 96 percent.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/migrate-from-cloudflare-sandbox.md and follow it. Every other page is listed in https://www.agent37.com/docs/llms.txt.
Migrate my codebase from Cloudflare Sandbox (SDK 0.x getSandbox or SDK 1.0+ ctx.container Durable Objects) to Agent37.
1. Inventory every Cloudflare Sandbox call site and wrangler.jsonc container binding: getSandbox, ctx.container.start, exec, writeFile, readFile, exposePort, containerSnapshot, R2 mounts, and Durable Object lifecycle handlers.
2. Build each sandbox Dockerfile into an Agent37 workspace template with npx agent37 templates build . --name <template>.
3. Keep my Cloudflare Worker (or backend) if it serves other routes, and replace container calls with fetch requests to https://api.agent37.com/v1 (Authorization: Bearer $AGENT37_API_KEY) and https://sandbox.agent37.app/v1/instances/{id}/exec (X-Agent37-Key: $AGENT37_API_KEY).
4. Replace Durable Object sleep/snapshot management with persistent Agent37 instances using auto_sleep: true and idle_timeout_seconds.
5. Keep both paths behind one interface until I verify and approve cutover; do not remove R2 buckets or existing container bindings until verified.
My key is in AGENT37_API_KEY.
```

Move your sandboxes from Cloudflare Sandbox (either legacy Sandbox SDK 0.x, whose updates end December 31, 2026, or the SDK 1.0+ `ctx.container` Durable Object model) to Agent37. You remove the Workers and Durable Objects orchestration wrapper, lift Cloudflare's 4 vCPU / 12 GiB default size cap (up to 4 vCPU / 32 GB Default and 8 vCPU / 64 GB VM), gain memory-preserving auto-sleep and native SSH, and cut monthly spend by 67 to 96 percent.

## What you save

At published list rates for a 2 vCPU / 4 GB sandbox (Cloudflare Containers: \$0.000020/active-vCPU-s + \$0.0000025/GiB-s + \$0.00000007/GB-s disk; Agent37 Default: \$4.72/mo including 4 GB disk; Agent37 VM: \$11.32/mo; rates checked December 2026):

| Usage per sandbox | Cloudflare Sandbox | Agent37 Default | Savings (100 sandboxes) | Agent37 VM |
| - | - | - | - | - |
| Always-on (730 hrs/mo, 100% CPU) | \$132.14/mo | \$4.72/mo | **\$12,742/mo (96%)** | \$11.32/mo (91% less) |
| Always-on (730 hrs/mo, 10% active CPU) | \$37.53/mo | \$4.72/mo | **\$3,281/mo (87%)** | \$11.32/mo (70% less) |
| Always-on (730 hrs/mo, 0% CPU floor) | \$27.02/mo | \$4.72/mo | **\$2,230/mo (82%)** | \$11.32/mo (58% less) |
| Active 4 hrs/day (120 hrs/mo, 10% CPU), asleep the rest | \$6.17/mo | \$1.04/mo | **\$513/mo (83%)** | \$2.13/mo (65% less) |
| Active 1 hr/day (30 hrs/mo, 10% CPU), asleep the rest | \$1.54/mo | \$0.50/mo | **\$104/mo (67%)** | \$0.77/mo (50% less) |

Excludes the \$5/mo Workers Paid plan, Workers and Durable Objects request/duration charges, and Cloudflare's small monthly included allowances (375 vCPU-minutes, 25 GiB-hours, 200 GB-hours), which only affect tiny hobby usage. See [Agent37 vs Cloudflare Sandbox](https://www.agent37.com/compare/cloudflare) for full pricing assumptions and benchmarks.

## How Cloudflare Sandbox maps to Agent37

| Cloudflare Sandbox (0.x / 1.0+ `ctx.container`) | Agent37 |
| - | - |
| `wrangler.jsonc` `containers` binding + `Dockerfile` | `npx agent37 templates build . --name <name>` (or `agent37-base` / `agent37-ubuntu`) |
| `getSandbox(env.Sandbox, id)` / `ctx.container.start()` | `POST /v1/instances` once per workspace (store the returned `id`; no Durable Object class required) |
| `sandbox.exec(cmd)` / container HTTP bridge | `POST https://sandbox.agent37.app/v1/instances/{id}/exec` (`X-Agent37-Key`) |
| `sandbox.writeFile` / `readFile` | Inline helper over `exec` (up to 1 MB), `scp` over [SSH](https://www.agent37.com/docs/agents-api/ssh.md), or [`/v1/files`](https://www.agent37.com/docs/agents-api/files) on agent templates |
| `sandbox.exposePort(port)` / Worker fetch proxy | Any port is live at `https://{id}-{port}.agent37.app` (`X-Agent37-Key`), [`signed-url`](https://www.agent37.com/docs/agents-api/urls#browser-access-with-signed-urls), or [`public-ports`](https://www.agent37.com/docs/agents-api/public-ports) |
| `sleepAfter` / idle stop | `"auto_sleep": true, "idle_timeout_seconds": 900` (preserves process memory and wakes transparently on request) |
| `containerSnapshot` (beta, filesystem-only, 30-day retention) | `POST /v1/instances/{id}/snapshot` (no 30-day expiry; `"mode": "full"` on VMs also saves running programs) |
| R2 bucket storage for persistence | Built-in persistent disk per instance (up to 80 GB Default, 100 GB VM), plus [S3/R2 mounting](https://www.agent37.com/docs/agents-api/mount-s3.md) on VMs |
| Worker egress / firewall rules | `"network": "deny-all"` or `{ "allow": ["github.com", "*.npmjs.org", "203.0.113.0/24"] }` |
| Default ceiling (4 vCPU / 12 GiB) | Up to 4 vCPU / 32 GB Default or 8 vCPU / 64 GB VM (`"type": "vm"`) |

## 1. Build your container Dockerfile as a template

Create an API key in the [dashboard](https://www.agent37.com/dashboard/cloud/api-keys) (new accounts get \$5 free credit after adding a card). If your Worker calls Agent37, save it with `wrangler secret put AGENT37_API_KEY`.

Take the `Dockerfile` currently referenced by your `wrangler.jsonc` container binding and build it on Agent37's infrastructure (no local Docker needed):

```bash theme={null}
export AGENT37_API_KEY=sk_live_...
npx agent37 templates build . --name my-cf-sandbox --default-port 8080
```

Make sure the Dockerfile's `ENTRYPOINT` or `CMD` stays running (use `CMD ["sleep", "infinity"]` if you only run commands via `exec`), and install binaries outside `$HOME` (`/usr/local`, `/opt`, or `/app`) because the persistent disk mounts at `$HOME` or your custom `mount_path`.

## 2. Drop in a Worker-compatible Agent37 client

Because Agent37 uses plain `fetch`, the exact same client works inside Cloudflare Workers, Node.js, Bun, or Deno with zero Node-only dependencies (and Python backends can copy the [one-file Python client](https://www.agent37.com/docs/python-sdk.md)):

```typescript agent37.ts (Works in Cloudflare Workers and Node) theme={null}
const API = "https://api.agent37.com/v1";
const SANDBOX = "https://sandbox.agent37.app/v1";

export function createAgent37(apiKey: string) {
  async function api<T>(path: string, init: RequestInit = {}): Promise<T> {
    const res = await fetch(`${API}${path}`, {
      ...init,
      headers: {
        Authorization: `Bearer ${apiKey}`,
        "Content-Type": "application/json",
        ...init.headers,
      },
    });
    if (!res.ok) throw new Error(`${res.status}: ${await res.text()}`);
    return res.json() as Promise<T>;
  }

  async function exec(id: string, command: string, opts: { user?: "root"; background?: boolean } = {}) {
    const res = await fetch(`${SANDBOX}/instances/${id}/exec`, {
      method: "POST",
      headers: { "X-Agent37-Key": apiKey, "Content-Type": "application/json" },
      body: JSON.stringify({ command, ...opts }),
    });
    if (!res.ok) throw new Error(`${res.status}: ${await res.text()}`);
    return res.json() as Promise<{ exit_code: number; stdout: string; stderr: string; pid?: number }>;
  }

  return {
    create: (body: Record<string, unknown> = {}) =>
      api<{ id: string; url: string }>("/instances", {
        method: "POST",
        body: JSON.stringify({ auto_sleep: true, idle_timeout_seconds: 900, ...body }),
      }),
    exec,
    writeFile: (id: string, filePath: string, text: string) => {
      let bin = "";
      for (const b of new TextEncoder().encode(text)) bin += String.fromCharCode(b);
      const b64 = btoa(bin);
      const q = JSON.stringify(filePath);
      return exec(id, `mkdir -p "$(dirname ${q})" && printf '%s' '${b64}' | base64 -d > ${q}`);
    },
    readFile: async (id: string, filePath: string) => {
      const r = await exec(id, `base64 -w0 ${JSON.stringify(filePath)}`);
      if (r.exit_code !== 0) throw new Error(r.stderr);
      const bytes = Uint8Array.from(atob(r.stdout.trim()), (c) => c.charCodeAt(0));
      return new TextDecoder().decode(bytes);
    },
    previewUrl: (id: string, port: number) => `https://${id}-${port}.agent37.app`,
    signedUrl: (id: string, port: number, ttlSeconds = 300) =>
      api<{ url: string }>(`/instances/${id}/signed-url`, {
        method: "POST",
        body: JSON.stringify({ port, ttl_seconds: ttlSeconds }),
      }),
    snapshot: (id: string, name: string, mode: "filesystem" | "full" = "filesystem") =>
      api(`/instances/${id}/snapshot`, { method: "POST", body: JSON.stringify({ name, mode }) }),
    sleep: (id: string) => api(`/instances/${id}/sleep`, { method: "POST" }),
    delete: (id: string) => api(`/instances/${id}`, { method: "DELETE" }),
  };
}
```

```typescript worker.ts (Calling Agent37 from an existing Worker) theme={null}
import { createAgent37 } from "./agent37";

export default {
  async fetch(request: Request, env: { AGENT37_API_KEY: string }) {
    const a37 = createAgent37(env.AGENT37_API_KEY);

    const sb = await a37.create({
      template: "my-cf-sandbox",
      resources: { cpu: 2, memory: 4, disk: 8 },
      network: { allow: ["github.com", "*.npmjs.org"] },
    });

    await a37.writeFile(sb.id, "/home/node/hello.txt", "hello from agent37\n");
    const out = await a37.exec(sb.id, "cat /home/node/hello.txt");
    return Response.json({ id: sb.id, output: out.stdout });
  },
};
```

## 3. Adapting Cloudflare-specific features

* **Keeping your Workers frontend / API:** You do not need to leave Cloudflare Workers, KV, D1, or R2 to move your sandboxes. Your Worker calls Agent37 over standard `fetch` (as shown above), and you delete only the Durable Object container plumbing and `containers` bindings from `wrangler.jsonc`.
* **Cloudflare R2 buckets:** Your existing R2 buckets work directly with Agent37 because R2 is S3-compatible. Pass your R2 credentials and `RCLONE_S3_ENDPOINT` in `env` and follow [Mount an S3 bucket](https://www.agent37.com/docs/agents-api/mount-s3.md) (`rclone mount` on a VM, or `rclone copy` on a Default instance). Most per-sandbox state can simply live on the instance's own persistent disk without touching R2.
* **Replacing Durable Object container IDs:** Instead of deriving a Durable Object stub from a string key (`idFromName(sessionId)`), store the returned Agent37 `id` in D1, KV, or your app database keyed by `sessionId` (and pass `Idempotency-Key: sessionId` on `POST /v1/instances` so retries never create duplicates).
* **Worker-side secret injection and egress controls:** Put the key in `network.rules` and it is added to the sandbox's calls outside the sandbox: `{ "rules": { "api.openai.com": { "headers": { "Authorization": "Bearer sk-..." } } } }`. To run your own code on those calls, as an outbound Worker does, send them to it with `forward_to`. Add `allow` to limit every other site. See [Keep keys out of the sandbox](https://www.agent37.com/docs/agents-api/secret-injection.md) and [Network access](https://www.agent37.com/docs/agents-api/instance-network.md). For LLM, Brave Search, and Composio calls, use [Managed services](https://www.agent37.com/docs/agents-api/managed-services.md).
* **MicroVM kernel and global placement:** Cloudflare runs every container in a microVM. On Agent37, use `"type": "default"` (gVisor, \$4.72/mo in `us` or `ap-south`) for general scripts and harnesses, or `"type": "vm"` (KVM VM with its own Linux kernel and Docker, \$11.32/mo) in `us`, `eu` (France/UK), or `ap-south` (India or Singapore). Even at the VM rate, Agent37 stays 58 to 91 percent cheaper than Cloudflare Sandbox on always-on workloads.
* **When to keep a workload on Cloudflare:** If a container runs only a few minutes per month inside Cloudflare's included Workers Paid allowance or needs direct edge colocation with Durable Object storage, keeping that narrow path on Cloudflare can make sense. Move persistent workspaces and scaled fleets to Agent37 behind the same interface.

## 4. Move existing files and cut over

1. **Export workspace files:** If your sandboxes already sync state to Cloudflare R2, point Agent37 directly at the same R2 bucket using `rclone`. Otherwise archive files out of active containers and upload via `scp` over [SSH](https://www.agent37.com/docs/agents-api/ssh.md).
2. **Cut over incrementally:** Route new sessions from your Worker or backend to Agent37 while existing sessions drain on Cloudflare. Verify commands, preview URLs, R2 access, and auto-sleep wakes, then remove the `containers` block from `wrangler.jsonc`.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.