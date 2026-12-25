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

# Use your own model

> Run Hermes on Agent37 with your own OpenRouter key: a forkable kit with an LLM proxy you host, a revocable token per instance, per-instance spend caps, and real per-instance cost tracking.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/byo-model.md and follow it.
I want my agents to run on my own OpenRouter key instead of the managed model: my models, a revocable token per agent, my own spend caps.
Clone https://github.com/agent37-platform/hermes-byo-model and follow the guide's Get started steps; setup needs my OPENROUTER_API_KEY and a Supabase access token (ask me for both), and npm run dev needs the cloudflared binary installed.
Done when the agent answers a chat message through my OpenRouter key and its Settings tab shows the cost.
My key is in AGENT37_API_KEY.
```

Every instance boots with a [managed model](https://www.agent37.com/docs/agents-api/managed-services.md): zero setup, and Agent37 meters the spend from your wallet against each instance's [budget](https://www.agent37.com/docs/agents-api/budgets.md). When you'd rather own the model layer (your `OPENROUTER_API_KEY`, your choice of models, your own per-user metering and limits), the **hermes-byo-model** kit is the supported path. It's a complete forkable app in which every Hermes turn runs on your OpenRouter account, through a proxy hosted in your own app.

> [card] [agent37-platform/hermes-byo-model](https://github.com/agent37-platform/hermes-byo-model)
>
> The full app, ready to fork: auth, workspaces, chat, files, a per-agent model budget with real spend, and the money proxy that enforces it. Next.js and Supabase, deploys to Vercel. MIT.

## Managed model or your own?

| | Managed (default) | Your own (this kit) |
| - | - | - |
| Setup | None, built into every instance | Fork the kit, add your `OPENROUTER_API_KEY` |
| Model choice | Agent37's managed catalog | Anything your OpenRouter key can reach, 300+ models |
| Turn path | Instance → Agent37's starter credentials | Instance → an LLM proxy in your app → OpenRouter |
| Spend | Billed from your wallet, capped by the instance [budget](https://www.agent37.com/docs/agents-api/budgets.md) | Billed by OpenRouter to you; free on Agent37's side apart from compute |
| Limits | The instance budget returns `402` mid-chat | Your proxy decides; the kit caps each agent per month |
| Cost data | [Usage endpoint](https://www.agent37.com/docs/agents-api/billing.md), per instance | Your own table: per agent, per model, per day |

Compute is billed the same either way: an instance is a computer, whoever's model it calls.

## How it works

```text theme={null}
agent instance (Hermes on Agent37 Cloud)
  └─ ~/.hermes/config.yaml → custom provider: https://your-app.com/api/llm/v1
       api_key: orp_…   (a per-agent token, worthless anywhere else)
        └─ your app: token → agent → month-to-date spend vs that agent's cap
             402 when the agent is over budget; the agent says so in chat
             forward to OpenRouter with your key, usage accounting on
             read the real cost off the reply (SSE included) → Postgres
                └─ OpenRouter → Claude / GPT / Kimi / Gemini / …
```

* **Your key stays home.** The instance holds only a revocable per-agent token; the OpenRouter key lives in your app's environment and never reaches an instance or the browser. Rotating a token is a button in the kit's Settings tab.
* **Per-agent budgets, enforced before the call.** Each agent carries a monthly cap. The proxy checks month-to-date spend first and refuses with `402` when it's reached, and the agent surfaces that as a plain message in chat rather than failing silently.
* **Real cost, not estimates.** The proxy asks OpenRouter to include usage accounting and records the dollars it reports, per agent, per model, per day. That table is what you'd invoice your own users from.
* **The clean base image.** The kit registers a workspace [template](https://www.agent37.com/docs/agents-api/templates.md) on Agent37's `hermes-base` image, which boots with no model provider at all, so the config the app writes is the only one the agent has. The stock `agent37-hermes` template re-wires the managed model at every boot, which would leave a second, Agent37-billed model sitting in the picker.

> [!NOTE]
>
> Nothing here is OpenRouter-specific on the Agent37 side. Hermes needs an OpenAI-compatible endpoint serving `GET /v1/models` and `POST /v1/chat/completions`, so you can point the kit's proxy at any provider, or at your own inference, by changing one constant. OpenRouter is the default because one key reaches every major model.

## Get started

**1. Get your keys**

Three secrets, each behind a login: an `sk_live_` [API key](https://www.agent37.com/dashboard/cloud/api-keys) from a funded workspace (see [Billing](https://www.agent37.com/docs/agents-api/billing.md)), an `OPENROUTER_API_KEY` from [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys) with credit on it, and a [Supabase access token](https://supabase.com/dashboard/account/tokens); the kit provisions a free Supabase project for you.

**2. Clone it**

```bash theme={null}
git clone https://github.com/agent37-platform/hermes-byo-model
cd hermes-byo-model
```

**3. Run setup**

The fastest path is agent-driven: open the folder in Claude Code or Codex and paste the setup prompt from the README. It asks for your three keys, provisions Supabase, and registers the agent template in your workspace.

By hand: `npm install`, then `npm run setup` twice. The first run creates `.env.local` and exits asking for the keys; paste them in and run it again, then run `npm run templates:publish`.

**4. Run it**

```bash theme={null}
npm run dev
```

Open `http://localhost:3000`, sign up, and create an agent. Agents run on Agent37 Cloud and call your app for *every* turn, so the app needs a public URL: `npm run dev` opens a free cloudflared quick tunnel automatically (it needs the `cloudflared` binary, `brew install cloudflared`, but no Cloudflare account), and in production it's just your deployed URL. Creating an agent without one is refused, rather than producing an agent with no way to think.

The first turn takes a minute: a new agent is configured over [exec](https://www.agent37.com/docs/agents-api/exec.md) and restarted before it answers. After that, the agent's **Settings** tab shows what each conversation cost you within seconds of the reply.

## What you get

The kit is the [Agent37 white-label dashboard](https://www.agent37.com/docs/agents-api/white-label.md) with the model layer swapped: the same multi-tenant app (email sign-in, workspaces, instance management, native **Chat** and **Files** tabs) plus a per-agent model budget, live spend on your OpenRouter account, and a token you can rotate. The chat model picker lists every model your key can reach; a one-line allow-list in `src/config/models.ts` narrows that to the models you approve, enforced in the proxy rather than trusted in the UI. Fork it, rebrand it (`src/config/branding.ts`), and ship it.

> [!NOTE]
>
> Happy with the managed model and just want the app? Use the [white-label dashboard](https://www.agent37.com/docs/agents-api/white-label.md): same experience on Agent37's built-in credentials, one key fewer. Want your own **integrations** instead of your own model? That's [Use your own Composio](https://www.agent37.com/docs/agents-api/composio.md).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.