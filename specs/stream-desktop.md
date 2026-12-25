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

# Stream a Linux desktop

> Run a full Linux desktop on Agent37 and use it live in a browser tab, at 60 frames a second, with sound and your microphone.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/stream-desktop.md and follow it.
I want a Linux desktop I can use live in my browser, with sound and my microphone.
Create it on Agent37, wait until it answers, and mint a signed URL for it.
Done when you give me a link that opens the desktop.
My key is in AGENT37_API_KEY.
```

![A Linux desktop streamed to a browser tab, showing Chromium on the Agent37 docs and a terminal running htop](https://mintcdn.com/agent37/dq-By1-gLY5-KQg_/images/stream-desktop.webp?fit=max\&auto=format\&n=dq-By1-gLY5-KQg_\&q=85\&s=3ee64d04d47f70fbe3683bf5afd2cc50)

The desktop in a browser tab, with Chromium and a terminal open.

## Start the desktop

The desktop is [Webtop](https://docs.linuxserver.io/images/docker-webtop/), an open-source Ubuntu image with XFCE and Chromium, streamed by [Selkies](https://github.com/selkies-project/selkies).

You need an [API key](https://www.agent37.com/dashboard/cloud/api-keys) in `AGENT37_API_KEY`. Register the image as a [template](https://www.agent37.com/docs/agents-api/templates.md). You do this once, and it can take a few minutes:

```bash curl theme={null}
curl -X POST https://api.agent37.com/v1/templates \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "linux-desktop",
    "image_ref": "lscr.io/linuxserver/webtop:ubuntu-xfce",
    "default_port": 3000,
    "entrypoint": ["/bin/sh", "-c", "[ $$ = 1 ] && exec /init; exec 3<&-; exec unshare --pid --fork --mount-proc --kill-child /init"]
  }'
```

Copy the `entrypoint` as it is. The image's own start program has to be the first process, and this line gives it that place on every [instance type](https://www.agent37.com/docs/agents-api/instances/create.md#request-body).

Create an instance from it:

```bash curl theme={null}
curl -X POST https://api.agent37.com/v1/instances \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "template": "linux-desktop",
    "resources": { "cpu": 4, "memory": 8 },
    "auto_sleep": true,
    "env": {
      "SELKIES_MICROPHONE_ENABLED": "true",
      "SELKIES_MICROPHONE_ON_START": "true",
      "START_DOCKER": "false"
    }
  }'
```

Take the `id` from the response and wait for the desktop to answer `200`, usually a few seconds:

```bash theme={null}
curl -s -o /dev/null -w '%{http_code}\n' \
  -H "X-Agent37-Key: $AGENT37_API_KEY" https://ab12cd34ef.agent37.app/
```

Then mint a [signed URL](https://www.agent37.com/docs/agents-api/urls.md#browser-access-with-signed-urls), and open the `url` it returns:

```bash curl theme={null}
curl -X POST https://api.agent37.com/v1/instances/ab12cd34ef/signed-url \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "port": 3000, "ttl_seconds": 86400 }'
```

Allow the microphone when the browser asks, and click once on the desktop so the browser starts the sound. The tab at the left edge opens the stream's own settings: sound, microphone, frame rate, clipboard, and file transfer.

Whoever has the link controls the desktop, including a terminal with `sudo`.

## Put it close to the viewer

Delay follows distance, so create the instance in the [region](https://www.agent37.com/docs/agents-api/instances/create.md#request-body) nearest the person using it. `eu` and `ap-south` run VMs, so add the type:

```json theme={null}
{ "template": "linux-desktop", "type": "vm", "region": "eu" }
```

The template, `env`, and every call above stay the same. A [VM](https://www.agent37.com/docs/agents-api/vm-instances.md) is also the type to pick for heavy work inside the desktop, in any region.

## WebSocket or WebRTC

The stream uses a WebSocket by default. It travels over the instance's HTTPS URL, so it works on any network a website works on. Start here.

WebRTC carries the same picture and sound over UDP, which copes better with a weak mobile or wireless connection. Add this to `env`:

```json theme={null}
{ "SELKIES_MODE": "webrtc" }
```

The browser and the instance then connect to each other directly. Someone on a network that blocks UDP needs a TURN relay, such as [Cloudflare's](https://developers.cloudflare.com/realtime/turn/): set `SELKIES_ENABLE_CLOUDFLARE_TURN`, `SELKIES_CLOUDFLARE_TURN_TOKEN_ID`, and `SELKIES_CLOUDFLARE_TURN_API_TOKEN`.

### Bring your own WebRTC server

Your own streaming server works the same way. An instance can send UDP to any address, and no UDP port on it is open to the internet, so:

* Send your signaling over the instance's URL, as HTTPS or a WebSocket.
* Give both sides a STUN server, so they can find each other and connect directly.
* Add a hosted TURN relay for viewers whose network blocks UDP. The relay itself cannot run on an instance.

## Serve it on a path

To have the desktop at `/linux/` instead of `/`, set `"SUBFOLDER": "/linux/"` in `env`.

A URL leads to one port. To send `/linux/` to the desktop and everything else to another program, put a small proxy on a port of its own and use that port's URL. Two files:

```text Caddyfile theme={null}
:8000 {
	redir /linux /linux/
	handle /linux/* {
		reverse_proxy localhost:3000
	}
	handle {
		reverse_proxy localhost:8080
	}
}
```

```dockerfile Dockerfile theme={null}
FROM lscr.io/linuxserver/webtop:ubuntu-xfce
COPY --from=caddy:2 /usr/bin/caddy /usr/local/bin/caddy
COPY Caddyfile /etc/caddy/Caddyfile
RUN mkdir -p /custom-services.d \
 && printf '#!/bin/bash\nexec caddy run --config /etc/caddy/Caddyfile\n' > /custom-services.d/caddy \
 && chmod +x /custom-services.d/caddy
```

[Build it](https://www.agent37.com/docs/agents-api/custom-image.md#build-it-in-the-cloud) with `npx agent37 templates build . --name linux-desktop-paths --default-port 8000`, then create the instance with `SUBFOLDER` set as above. Your other program listens on `8080`; add one `handle` block for each further path. On a VM, set the same `entrypoint` as above on this template with [`PATCH /v1/templates/{name}`](https://www.agent37.com/docs/agents-api/templates#update-a-template).

## A permanent link, or inside your own app

* **A link that never expires.** Give the port a [public port](https://www.agent37.com/docs/agents-api/public-ports.md) and set `CUSTOM_USER` and `PASSWORD` in `env`, so the desktop asks for a login. Without them, anyone who finds the URL has the machine.
* **Inside your own page.** Mint the signed URL with [`"embed": true`](https://www.agent37.com/docs/agents-api/urls#embed-a-preview-in-your-own-app) and let the frame use the microphone:

```html theme={null}
<iframe src="EMBED_URL" allow="microphone; autoplay; clipboard-read; clipboard-write; fullscreen"></iframe>
```

## Worth knowing

* **Nothing to install, no GPU.** The viewer needs only a browser, and the desktop runs on the cheapest instance type.
* **Sleep keeps the desktop as it was.** With `auto_sleep` on, an instance nobody is watching sleeps and bills its disk alone. Opening the link wakes it in a second or two, with the same windows open. An open tab keeps it awake.
* **Files are kept** in `/config`, the desktop user's home. Programs you add with `apt` belong in a [custom image](https://www.agent37.com/docs/agents-api/custom-image.md), built `FROM` the same Webtop image.
* **Size.** 4 vCPU / 8 GB is comfortable for a browser and full-screen motion. 2 vCPU / 4 GB is enough for lighter use.
* **Other desktops.** KDE, MATE, and other distributions are [other tags](https://docs.linuxserver.io/images/docker-webtop/) of the same image.
* **Every setting**, from bitrate to clipboard rules, is an environment variable in the [Selkies reference](https://docs.linuxserver.io/selkies/user-guide/configuration/).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.