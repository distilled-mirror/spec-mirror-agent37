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

# Examples

> Everything you can build on the Agent37 API in one table: chat apps, a branded dashboard, your own model or Composio, custom images, webhooks, and a live agent desktop you can watch and take over, most with a forkable repo.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/examples.md and follow it.
I want to build something on Agent37. Ask me what, pick the closest guide in the table, then read that guide and follow it.
Done when it is running and I can try it.
My key is in AGENT37_API_KEY.
```

Every guide in this section ends with something running, and almost every one comes with a public repo. Each one opens with a prompt to paste into your coding agent. There are two ways in:

* **Fork a finished app** when you want to ship fast: point it at your `sk_live_` key, rebrand, deploy.
* **Build it yourself** when you want the API pattern: the guides walk through the exact calls.

Start with the sandbox capability or application you need. Agent hosting and chat apps are examples of what a template can add to an instance.

| I want to… | Guide | Code |
| - | - | - |
| Create a sandbox, run a command, and access a service | [Quickstart](https://www.agent37.com/docs/quickstart.md) | None |
| Run my own tools, services, or harness in a custom Docker image | [Build a custom image](https://www.agent37.com/docs/agents-api/custom-image.md) | [custom-agent-image](https://github.com/agent37-platform/custom-agent-image) |
| Move the **Docker containers** I already run on my own servers, and stop paying for idle machines | [Move from Docker](https://www.agent37.com/docs/agents-api/migrate-from-docker.md) | None |
| Run a **full VM** with Docker-in-Docker, Compose, and a Linux desktop | [VM instances](https://www.agent37.com/docs/agents-api/vm-instances.md) | [Ubuntu image](https://github.com/agent37-platform/templates/tree/main/images/vm/ubuntu) |
| Share files across sandboxes, and keep them after a sandbox is deleted, in **my own S3 bucket** | [Mount an S3 bucket](https://www.agent37.com/docs/agents-api/mount-s3.md) | None |
| Reach a database or API that only accepts **known IP addresses**, from a fixed outbound IP | [Static outbound IP](https://www.agent37.com/docs/agents-api/static-ip.md) | None |
| **Stream a Linux desktop** to a browser tab, with sound and a microphone | [Stream a Linux desktop](https://www.agent37.com/docs/agents-api/stream-desktop.md) | None |
| Drive an **Android 14 phone** with ADB and watch its screen in the browser | [Host an Android phone](https://www.agent37.com/docs/agents-api/android.md) | [Android image](https://github.com/agent37-platform/templates/tree/main/images/vm/android) |
| Host **Claude Code** on its own always-on instance, signed in to my own Anthropic account | [Host Claude Code](https://www.agent37.com/docs/agents-api/claude-code.md) | None |
| Host **Codex** on its own always-on instance, signed in to my own OpenAI account | [Host Codex](https://www.agent37.com/docs/agents-api/codex.md) | None |
| Connect an **OpenAI Agents API** session to a persistent sandbox, with OpenAI running the agent and Agent37 running its commands | [OpenAI Agents API on Agent37](https://www.agent37.com/docs/agents-api/openai-agents.md) | None |
| Give an **OpenAI Agents SDK** sandbox agent a remote shell and filesystem | [OpenAI Agents SDK](https://www.agent37.com/docs/agents-api/openai-agents-sdk.md) | None |
| Run a sandbox agent inside a **Temporal** workflow, where a retried step never runs a command twice | [Temporal](https://www.agent37.com/docs/agents-api/temporal.md) | None |
| Run my **Omnara** agents on machines in my own Agent37 workspace, while Omnara runs the agent loop | [Omnara](https://www.agent37.com/docs/agents-api/omnara.md) | None |
| Give a **LangChain Deep Agent** a remote shell and filesystem | [LangChain Deep Agents](https://www.agent37.com/docs/agents-api/langchain.md) | [langchain-agent37](https://github.com/agent37-platform/langchain-agent37) |
| Run the sandbox of a **Vercel Eve** agent on Agent37, with its servers still running after a pause | [Vercel Eve](https://www.agent37.com/docs/agents-api/eve.md) | [eve](https://github.com/agent37-platform/examples/tree/main/eve) |
| Send my first message through an agent template | [Send your first agent message](https://www.agent37.com/docs/agents-api/agent-quickstart.md) | None |
| A chat UI on one always-on agent, replies streamed token by token | [Build a chat app](https://www.agent37.com/docs/agents-api/chat-app.md) | [hermes-chat](https://github.com/agent37-platform/examples/tree/main/hermes-chat) |
| Let users ask the agent for a **website** and get a live public URL back | [Build a website builder](https://www.agent37.com/docs/agents-api/site-builder.md) | [site-builder](https://github.com/agent37-platform/examples/tree/main/site-builder) |
| Let users ask the agent for a web **app that keeps data**: every app gets its own **Postgres with Claimable Neon**, and the user claims it to keep it | [Build an app builder with a database](https://www.agent37.com/docs/agents-api/app-builder.md) | [app-builder](https://github.com/agent37-platform/examples/tree/main/app-builder) |
| **Fork an agent with its database** to run a task several ways in parallel, each on its own **Neon branch**, and keep the best attempt | [Fork an agent with its data](https://www.agent37.com/docs/agents-api/fork-with-data.md) | [fork-agent](https://github.com/agent37-platform/examples/tree/main/fork-agent) |
| Give every user a personal agent like OpenAI's **Dots**: it owns ongoing jobs, keeps its own schedule, messages them first, and lets them watch and take over its computer | [Build a proactive agent like Dots](https://www.agent37.com/docs/agents-api/dots.md) | [dots](https://github.com/agent37-platform/examples/tree/main/dots) |
| Build an assistant users **text on iMessage**, like Instinct: its own line, inbox, and calls, plus reminders that text them first | [Build a texting assistant like Instinct](https://www.agent37.com/docs/agents-api/instinct.md) | [instinct](https://github.com/agent37-platform/examples/tree/main/instinct) |
| Give every user a **team of named Bots** on one shared computer, like xAI's Grok Bot: parallel chats, routines, and a team chat | [Build an agent team like Grok Bot](https://www.agent37.com/docs/agents-api/grok-bot.md) | [grok-bot](https://github.com/agent37-platform/examples/tree/main/grok-bot) |
| Give every user a personal agent like Meta's **Muse**: daily ideas, goals it checks in on, and a library of what it made | [Build a personal assistant like Muse](https://www.agent37.com/docs/agents-api/muse.md) | [muse](https://github.com/agent37-platform/examples/tree/main/muse) |
| Ship a branded product: a multi-tenant dashboard with chat, files, app integrations, and one-click terminal access | [White-label dashboard](https://www.agent37.com/docs/agents-api/white-label.md) | [starter-kit](https://github.com/agent37-platform/starter-kit) |
| Let my users message their agent from **Telegram, WhatsApp, Slack or Discord**, connected from my own UI | [Messaging channels](https://www.agent37.com/docs/agents-api/messaging.md) | [starter-kit](https://github.com/agent37-platform/starter-kit) |
| Run agents on **my own model keys** instead of the managed LLM: my models, a token per agent, my spend caps | [Use your own model](https://www.agent37.com/docs/agents-api/byo-model.md) | [hermes-byo-model](https://github.com/agent37-platform/hermes-byo-model) |
| Run integrations on **my own Composio**: my API key, my users' connected accounts, my metering | [Use your own Composio](https://www.agent37.com/docs/agents-api/composio.md) | [hermes-openclaw-composio](https://github.com/agent37-platform/hermes-openclaw-composio) |
| Give my users' agents a **Browser Use** cloud browser (stealth, residential proxies, CAPTCHA solving) without putting my Browser Use key in their instance | [Browser Use](https://www.agent37.com/docs/agents-api/browser-use.md) | [hermes-browser-use](https://github.com/agent37-platform/examples/tree/main/hermes-browser-use) |
| Run the tools of my **Claude Managed Agents** sessions on an always-on instance I control, while Anthropic runs the agent loop | [Self-host Claude Managed Agents](https://www.agent37.com/docs/agents-api/claude-managed-agents.md) | None |
| Run Claude Code on **my own OpenRouter key**: override the Anthropic base URL, pick the model per role | [Bring your own model](https://www.agent37.com/docs/agents-api/claude-code.md#bring-your-own-model) | [claude-code-byo-model](https://github.com/agent37-platform/examples/tree/main/claude-code-byo-model) |
| Host **Grok** on its own always-on instance, on my own xAI API key | [Host Grok](https://www.agent37.com/docs/agents-api/grok.md) | None |
| Host **OpenCode** on its own always-on instance: works out of the box on the managed model, no account needed | [Host OpenCode](https://www.agent37.com/docs/agents-api/opencode.md) | None |
| Host **Pi**, the minimal open-source harness, on its own always-on instance: the managed model out of the box, or my own provider key or Claude/ChatGPT/Copilot subscription | [Host Pi](https://www.agent37.com/docs/agents-api/pi.md) | None |
| Host **n8n**, the workflow automation tool, on its own always-on instance: visual editor, webhooks, AI nodes on the managed model | [Host n8n](https://www.agent37.com/docs/agents-api/n8n.md) | None |
| Run an agent we have no template for, in my own image, on the managed LLM and Composio | [Managed services in your image](https://www.agent37.com/docs/agents-api/managed-services.md) | [pi-agent-image](https://github.com/agent37-platform/pi-agent-image) |
| Give Hermes a public URL for webhook deliveries | [Hermes webhooks](https://www.agent37.com/docs/agents-api/hermes-webhooks.md) | None |
| Let each user **text their agent on iMessage**, with its own email address and phone calls | [Text your agent on iMessage](https://www.agent37.com/docs/agents-api/imessage.md) | [instinct](https://github.com/agent37-platform/examples/tree/main/instinct) |
| Give an agent a **phone number** that people can text, with **Dial** | [Give your agent a phone number with Dial](https://www.agent37.com/docs/agents-api/dial.md) | None |
| Watch my agent's desktop **live**: a browser view of it clicking and typing, embeddable in my own app, and takeover when a site needs me | [Browser and desktop](https://www.agent37.com/docs/agents-api/desktop.md) | [hermes-vnc-desktop](https://github.com/agent37-platform/examples/tree/main/custom-images/hermes-vnc-desktop) |

All the runnable folders above live in the [Agent37 Cookbook](https://github.com/agent37-platform/examples): example apps, ready-to-build custom images, and pointers to the full apps. New examples land there as they ship.

New to the API itself? Read [Core concepts](https://www.agent37.com/docs/agents-api/concepts.md) first, then come back and pick a row.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.