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

# Browser and desktop

> Browser use and computer use on Agent37: the stock agent drives a headless browser, and one cloud build gives it a full desktop you can watch live and take over.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/desktop.md and follow it.
I want to watch my agent use a browser and take over when it needs me.
Build https://github.com/agent37-platform/examples/tree/main/custom-images/hermes-vnc-desktop with npx agent37 templates build . --name hermes-vnc-desktop --default-port 3737, create an instance from that template with a budget, mint a signed URL for port 6901, and open it at /vnc.html.
Done when I can see the agent's browser move while it answers a chat turn.
My key is in AGENT37_API_KEY.
```

The stock `agent37-hermes` template includes a headless browser: the agent opens pages, clicks, fills forms, and reads what comes back. Build the desktop recipe and the same browser runs on a screen you can open in a tab, watch live, and take control of when a site needs a human. Other templates include different tools; a browser is not installed on every instance.

| You want | Use |
| - | - |
| The agent to work on websites on its own | `agent37-hermes`, nothing to set up |
| To watch it work, and take over the mouse and keyboard | The [desktop template](#add-a-desktop), one cloud build |
| A full Linux desktop for my own automation harness, plus Docker | [`agent37-ubuntu` with `"type": "vm"`](https://www.agent37.com/docs/agents-api/vm-instances), including XFCE and Firefox on port `6080` |
| A Linux desktop a person uses live, with sound and a microphone | [Stream a Linux desktop](https://www.agent37.com/docs/agents-api/stream-desktop.md) |
| An Android phone with ADB and a live screen | [`agent37-android` with `"type": "vm"`](https://www.agent37.com/docs/agents-api/android) |

On the Ubuntu VM, your harness can install Chrome and its own screenshot, click, typing, and
recording tools. Agent37 provides the machine, desktop, exec, and SSH; it does not bundle a
general desktop-control SDK or session recording service.

## Browsing with no screen

Nothing to configure: `agent37-hermes` ships Chromium and a browser tool, so "book me a table" or "pull the pricing off these five sites" works from the first chat turn. See [Chat](https://www.agent37.com/docs/agents-api/chat.md). To run that browser on Browser Use Cloud for stealth and residential proxies, see [Browser Use](https://www.agent37.com/docs/agents-api/browser-use.md).

The agent also has the rest of the machine. It can install software with `apt-get`, run scripts, and serve its own ports, as itself or through [exec](https://www.agent37.com/docs/agents-api/exec.md) as root:

```bash curl theme={null}
curl -X POST https://sandbox.agent37.app/v1/instances/ab12cd34ef/exec \
  -H "X-Agent37-Key: sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{ "command": "apt-get update && apt-get install -y ffmpeg", "user": "root" }'
```

What a headless browser can't do is show you what happened, or let you finish a step it can't: a sign-in, a code texted to your phone, a CAPTCHA. That is what the desktop is for.

## Add a desktop

[hermes-vnc-desktop](https://github.com/agent37-platform/examples/tree/main/custom-images/hermes-vnc-desktop) is the stock Hermes image plus a view: a visible Chromium that the agent's browser tool drives, and [noVNC](https://github.com/novnc/noVNC) serving that screen on port `6901`. Everything the stock template does still happens, because the recipe wraps the stock entrypoint rather than replacing it: the [managed model](https://www.agent37.com/docs/agents-api/managed-services.md), [app connections](https://www.agent37.com/docs/agents-api/integrations.md), web search, and the `agent37` CLI the agent uses to [schedule itself](https://www.agent37.com/docs/agents-api/crons.md#your-agent-can-schedule-itself).

Build it into a [workspace template](https://www.agent37.com/docs/agents-api/templates.md) once. The build runs on Agent37, so you don't need Docker:

```bash theme={null}
git clone https://github.com/agent37-platform/examples
cd examples/custom-images/hermes-vnc-desktop

export AGENT37_API_KEY=sk_live_...
npx agent37 templates build . --name hermes-vnc-desktop --default-port 3737
```

Then create instances from the name, exactly as you would from a system template:

```bash curl theme={null}
curl -X POST https://api.agent37.com/v1/instances \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "template": "hermes-vnc-desktop", "budget": { "monthly_cap_micros": 5000000 }, "auto_sleep": true }'
```

`--default-port 3737` makes the create wait for the gateway, so the instance is ready to chat when it returns. The desktop adds nothing to the bill: a running instance is priced by its [shape](https://www.agent37.com/docs/agents-api/instances.md), not by what runs inside.

> [!TIP]
>
> Tell the agent it has an audience. Add a line to its instructions saying the user can see its screen, so it browses in the visible browser and asks the user to take over on a sign-in instead of asking for a password in chat.

## Open the desktop

Mint a [signed URL](https://www.agent37.com/docs/agents-api/urls.md#browser-access-with-signed-urls) for port `6901` and change the path from `/` to `/vnc.html`, keeping the token:

```bash curl theme={null}
curl -X POST https://api.agent37.com/v1/instances/ab12cd34ef/signed-url \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{ "port": 6901, "ttl_seconds": 300 }'
```

```text theme={null}
https://ab12cd34ef-6901.agent37.app/vnc.html?a37_token=6abc...e1f0&autoconnect=1&resize=scale
```

Open that in a top-level tab. Add `&view_only=1` to watch without controlling. Ask the agent to browse something and watch it work.

## Embed it in your own app

Load the noVNC client in your own page and connect its WebSocket straight to the instance, with the signed token in the query string. That connection needs no cookie, so it works from your origin in every browser.

Your server mints the token for the signed-in user's own instance and hands the browser only a WebSocket URL:

```javascript node theme={null}
app.post("/api/computer", async (req, res) => {
  const { instanceId } = await db.users.get(req.session.userId); // their own instance only
  const r = await fetch(`https://api.agent37.com/v1/instances/${instanceId}/signed-url`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.AGENT37_API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ port: 6901, ttl_seconds: 60 }),
  });
  if (!r.ok) return res.status(r.status).json(await r.json());
  const signed = new URL((await r.json()).url);
  res.json({ ws: `wss://${signed.host}/websockify?a37_token=${signed.searchParams.get("a37_token")}` });
});
```

noVNC is plain ES modules, so the page imports a pinned release from a CDN, with nothing to install and no build step. Start in view-only mode. **Take over** cancels the turn in flight, so you and the agent never fight over the mouse, and turns view-only off; **Return control** turns it back on:

```html theme={null}
<div id="screen" style="aspect-ratio: 16 / 10"></div>
<span id="who">Your agent has control</span> <button id="control">Take over</button>

<script type="module">
  import RFB from "https://cdn.jsdelivr.net/npm/@novnc/novnc@1.7.0/core/rfb.js";

  let activeResponseId = null; // set from response.created while a chat turn streams

  const { ws } = await (await fetch("/api/computer", { method: "POST" })).json();
  const rfb = new RFB(document.getElementById("screen"), ws);
  rfb.scaleViewport = true;
  rfb.viewOnly = true;

  document.getElementById("control").onclick = async (event) => {
    if (rfb.viewOnly && activeResponseId) {
      // your server forwards this to POST /v1/responses/{id}/cancel on the instance
      await fetch(`/api/responses/${activeResponseId}/cancel`, { method: "POST" });
    }
    rfb.viewOnly = !rfb.viewOnly;
    if (!rfb.viewOnly) rfb.focus();
    event.target.textContent = rfb.viewOnly ? "Take over" : "Return control";
    document.getElementById("who").textContent = rfb.viewOnly
      ? "Your agent has control"
      : "You have control";
  };
  rfb.addEventListener("disconnect", () => {
    // POST /api/computer again and connect a new RFB with the fresh URL
  });
</script>
```

You and the agent share one browser, so the page you leave open is the one it sees next. Tell it so: send a line of context with the first message after a takeover, saying the user used the computer and it should look at the browser before carrying on.

> [!WARNING]
>
> Don't iframe a default signed URL. Its auth rides a `SameSite=Lax` cookie, which a cross-site frame does not send, so noVNC's sub-resources come back `401`. Connecting noVNC to the WebSocket, as above, needs no cookie. If you would rather frame the page, mint the link with [`embed: true`](https://www.agent37.com/docs/agents-api/urls#embed-a-preview-in-your-own-app): its token is part of the hostname, so it needs no cookie either.

### About the token

* **It grants full control.** `viewOnly` is a setting in your page, not a permission: anyone holding the token can connect a VNC client that clicks and types. Mint it only for the instance's owner.
* **It is checked only when the socket opens.** Keep `ttl_seconds` at `60`, the minimum: every reconnect mints a fresh one. An open socket keeps working after the token expires or is [revoked](https://www.agent37.com/docs/agents-api/urls.md#revoke-a-signed-url), until the instance restarts.
* **Opening it wakes a sleeping instance.** The edge holds the connection while the instance restores, and the screen comes back as the agent left it.

## Worth knowing

* **The login survives.** Chromium keeps a persistent profile on the instance's home volume, so a sign-in you finish during a takeover stays signed in across restarts, updates, and sleep, and the agent's browser uses the same profile.
* **[Auto-sleep](https://www.agent37.com/docs/agents-api/instance-auto-sleep.md) works.** The desktop and the visible Chromium survive the checkpoint and restore, with the page the agent left open. Connect the view only while it is on screen: it streams even when nothing changes, and that traffic counts as activity, so an open view keeps the instance awake.
* **Give it room.** The default 2 vCPU / 4 GB works; use 4 / 8 if the agent opens heavy pages.
* **Ports.** `6901` serves noVNC. VNC (`5900`) and DevTools (`9222`) stay on loopback inside the instance.
* **Screen size** is 1440x900. Add `ENV AGENT37_SCREEN_GEOMETRY=1920x1080x24` to the Dockerfile for another size.
* **Crons** work as on `agent37-hermes`, with one difference: on a workspace template, set `"agent": "hermes"` when you create one, or the run records its `session_id` only once the turn finishes. See [Crons](https://www.agent37.com/docs/agents-api/crons.md).
* **Telegram** webhook ports are wired at create on `agent37-hermes` only, so a Telegram bot on this template polls and needs `auto_sleep` off. See [Public ports](https://www.agent37.com/docs/agents-api/public-ports.md).

A full app built on this is [Build a proactive agent like Dots](https://www.agent37.com/docs/agents-api/dots.md): a personal agent with its computer beside the chat.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.