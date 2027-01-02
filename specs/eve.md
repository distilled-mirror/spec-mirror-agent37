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

# Vercel Eve

> Run the sandbox of a Vercel Eve agent on Agent37 with one adapter file. It sleeps while the agent is idle and wakes with its servers still running.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/eve.md and follow it.
I want my Vercel Eve agent to work in an Agent37 sandbox.
Copy the adapter file into my Eve project and use it as the sandbox. If I have no Eve project yet, create one.
Done when the agent, asked to run uname -a, shows the output and an instance named eve-... is in my workspace.
My key is in AGENT37_API_KEY.
```

Give an [Eve](https://eve.dev) agent an Agent37 sandbox to work in. Eve runs the agent and calls the model, on Vercel or on your own server. Every session gets its own Agent37 instance, where the agent's `bash`, `read_file`, `write_file`, and `edit_file` tools run.

Five minutes after a session goes idle, its instance sleeps and bills disk alone. The next message [wakes it](https://www.agent37.com/docs/agents-api/instance-auto-sleep.md) with its files in place and its processes still running, so a dev server the agent started before the break still answers.

## Set up

You need Node.js 24 or newer, an [Agent37 API key](https://www.agent37.com/dashboard/cloud/api-keys), a funded [workspace wallet](https://www.agent37.com/docs/agents-api/billing.md), and an Eve project. To create one, run `npx eve@latest init my-agent`.

**1. Copy the adapter**

From the root of your Eve project:

```bash theme={null}
mkdir -p agent/lib
curl -o agent/lib/agent37-sandbox.ts \
  https://raw.githubusercontent.com/agent37-platform/examples/main/eve/agent/lib/agent37-sandbox.ts
```

It is [one file](https://github.com/agent37-platform/examples/blob/main/eve/agent/lib/agent37-sandbox.ts) with no package to install, tested with `eve` 1.27.

**2. Use it as the sandbox**

```ts agent/sandbox.ts theme={null}
import { defineSandbox } from "eve/sandbox";
import { Agent37Sandbox } from "./lib/agent37-sandbox";

export const environment = Agent37Sandbox.environment();

export default defineSandbox(() => environment.open());
```

**3. Add your key**

```bash .env.local theme={null}
AGENT37_API_KEY=sk_live_...
```

**4. Run the agent**

```bash theme={null}
npx eve dev
```

Ask it to run a command, such as `Run uname -a and python3 --version`. The instance appears in your [dashboard](https://www.agent37.com/dashboard/cloud) with a name that starts with `eve-`.

Or start from the [example project](https://github.com/agent37-platform/examples/tree/main/eve), which has all of this in place.

## Install packages once

Commands run as root on [`agent37-base`](https://www.agent37.com/docs/agents-api/templates), which has Node, Python, git, and build tools. Install anything else in `prepare`:

```ts agent/sandbox.ts theme={null}
export const environment = Agent37Sandbox.environment({
  prepare: async (sandbox) => {
    const { exitCode, stderr } = await sandbox.run({
      command: "apt-get update && apt-get install -y ffmpeg && pip install pandas",
    });
    if (exitCode !== 0) throw new Error(stderr);
  },
});
```

`prepare` runs once, during `eve build` or the first time `eve dev` needs a sandbox. The result, together with your workspace files and skills, is saved as a [template](https://www.agent37.com/docs/agents-api/instances/snapshot.md) in your workspace, and every session's instance starts from it.

A change to the sandbox file, the workspace files, or a skill saves a new template. Templates bill [storage](https://www.agent37.com/docs/agents-api/instances/snapshot.md#size-and-price), so [delete](https://www.agent37.com/docs/agents-api/templates.md#delete-a-template) the old `eve-` ones that no deployment uses.

## Open what the agent builds

Every port in the sandbox can have a link. This tool lets the agent send one:

```ts agent/tools/preview_url.ts theme={null}
import { defineTool } from "eve/tools";
import { z } from "zod";
import { environment } from "../sandbox";

export default defineTool({
  description: "Get a link the user can open in a browser for a web server running in the sandbox.",
  inputSchema: z.object({ port: z.number().int().describe("The port the server listens on") }),
  async execute({ port }, ctx) {
    const sandbox = await ctx.getSandbox(environment);
    return { url: await sandbox.signedUrl(port) };
  },
});
```

Ask for "a web page I can open" and the agent builds it, serves it, and replies with the link. The link works for one hour; pass a number of seconds as the second argument of `signedUrl` to change that. Opening it wakes a sleeping instance.

For any other [Sandbox API](https://www.agent37.com/docs/agents-api/overview.md) call, `sandbox.instanceId` is the instance's id.

## Choose the size, type, and network

```ts agent/sandbox.ts theme={null}
export const environment = Agent37Sandbox.environment({
  type: "vm",
  resources: { cpu: 4, memory: 8 },
  env: { NODE_ENV: "development" },
});

export default defineSandbox(() =>
  environment.open({ networkPolicy: { allow: ["github.com", "*.npmjs.org"] } }),
);
```

| Option | What it sets |
| - | - |
| `resources` | CPU, memory, and disk, from the [available shapes](https://www.agent37.com/docs/agents-api/instance-sizing.md). 2 vCPU and 4 GB by default |
| `type` | `default`, or `vm` for a [full virtual machine](https://www.agent37.com/docs/agents-api/vm-instances.md) that can run Docker, or `performance` |
| `region` | `us`, `eu`, or `ap-south`. `eu` needs `type` `vm` or `performance` |
| `template` | The [template](https://www.agent37.com/docs/agents-api/templates.md) to start from. One of your own needs Bash and GNU coreutils |
| `env` | Environment variables for every command |
| `idleTimeoutMs` | How long after a session goes idle its instance sleeps. 5 minutes by default |
| `auto_delete_seconds` | [Deletes](https://www.agent37.com/docs/agents-api/instance-auto-delete.md) an instance that has stayed asleep this long |

`networkPolicy` takes `"allow-all"`, `"deny-all"`, or a list of domains and address ranges, and [Network access](https://www.agent37.com/docs/agents-api/instance-network.md) covers what each one allows. A tool can change it during a session with `sandbox.setNetworkPolicy()`. A `transform` that adds headers to a domain's requests [keeps the key out of the sandbox](https://www.agent37.com/docs/agents-api/secret-injection.md). `match`, `forwardURL`, `response`, and `subnets.deny` are not supported, and a policy that uses them throws an error.

## Deploy

Set `AGENT37_API_KEY` where the agent is built and where it runs. On Vercel, one project variable covers both:

```bash theme={null}
npx vercel env add AGENT37_API_KEY production
npx eve deploy
```

On your own server, set the same variable, then run `npx eve build` and `npx eve start`.

## When instances are deleted

Eve deletes a session's instance when the session ends, and a session ends after 30 idle days unless you change [`limits.sessionTimeoutMs`](https://eve.dev/docs/concepts/sessions-runs-and-streaming). Until then the instance sleeps and pays for disk. To delete it sooner, set `auto_delete_seconds`: a later message then starts a fresh sandbox without the old files.

`eve dev` keeps sessions in memory, so closing it ends them and deletes their instances.

## Limits

* `spawn({ stdin: true })` is not supported.
* [Keyed MCP tool sessions](https://eve.dev/docs/channels/mcp#tool-sessions) cannot open a sandbox.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.