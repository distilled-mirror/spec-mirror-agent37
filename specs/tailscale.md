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

# Tailscale

> Put a VM on your Tailscale network, so it can open your private machines and they can open it.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/tailscale.md and follow it.
I want every VM I create to join my Tailscale network by itself.
Ask me for a Tailscale auth key. Build the template, then create a VM from it with that key in its env.
Done when tailscale status on the VM shows it with a 100.x address.
My Agent37 key is in AGENT37_API_KEY.
```

Once a VM is on your Tailscale network, it can connect to your private databases and servers, and your laptop can open any port on the VM. Neither side needs a public address.

This needs a [VM instance](https://www.agent37.com/docs/agents-api/vm-instances.md). A default instance [cannot join fully](#on-a-default-instance).

## 1. Get an auth key

On the [Keys page](https://login.tailscale.com/admin/settings/keys) of the Tailscale admin console, click **Generate auth key** and choose:

* **Reusable**, so every VM can join with the same key.
* **Tags**, with a [tag](https://tailscale.com/docs/features/tags) you have added to your access rules, such as `tag:sandbox`. Those rules then decide what the VMs may reach. A tagged machine also stays signed in, while an untagged one is signed out after 180 days by default.
* **Ephemeral**, only for VMs you delete when they are done. Tailscale removes an ephemeral machine from your network 30 to 60 minutes after it goes offline, so leave this off for a VM you stop or put to sleep.

Everything running in the VM can read the key, so give its tag access to only what the VM needs. A key lasts 90 days at most. VMs that have already joined stay on your network after it expires, and new VMs need a new key.

## 2. Build a template that joins at launch

Put these two files in a folder:

```dockerfile Dockerfile theme={null}
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y curl kmod \
 && curl -fsSL https://tailscale.com/install.sh | sh
COPY --chmod=755 start.sh /start.sh
ENTRYPOINT ["/start.sh"]
```

```bash start.sh theme={null}
#!/bin/sh
tailscaled --statedir="$HOME/tailscale/$(hostname)" &
until tailscale status --json > /dev/null 2>&1; do sleep 0.2; done
tailscale up --auth-key="$TS_AUTHKEY" --timeout=30s
exec sleep infinity
```

Replace `sleep infinity` with your own program if the VM runs one. Keep `kmod`: Tailscale does not start without it, because the VM needs it to load its firewall modules.

Build the template from that folder:

```bash theme={null}
npx agent37 templates build . --name tailscale-vm
```

## 3. Create a VM

Pass the auth key in [`env`](https://www.agent37.com/docs/agents-api/instance-environment):

```bash theme={null}
curl -X POST https://api.agent37.com/v1/instances \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "template": "tailscale-vm",
    "type": "vm",
    "env": { "TS_AUTHKEY": "tskey-auth-..." }
  }'
```

A few seconds later the VM is on your network, and its machine name is its instance id. A service that listens on `0.0.0.0:8000` in the VM opens from your laptop at `http://ab12cd34ef:8000`.

To see it from the VM's side, run `tailscale status` with [exec](https://www.agent37.com/docs/agents-api/exec.md):

```bash theme={null}
curl -X POST https://sandbox.agent37.app/v1/instances/ab12cd34ef/exec \
  -H "X-Agent37-Key: $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "user": "root", "command": "tailscale status" }'
```

If the VM did not join, the reason is in its [logs](https://www.agent37.com/docs/agents-api/logs.md), for example `invalid key: API key does not exist`.

## Add a VM you already have

One exec installs Tailscale and joins. This works on `agent37-ubuntu`:

```bash theme={null}
curl -X POST https://sandbox.agent37.app/v1/instances/ab12cd34ef/exec \
  -H "X-Agent37-Key: $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "user": "root",
    "command": "curl -fsSL https://tailscale.com/install.sh | sh && (setsid tailscaled --statedir=$HOME/tailscale/$(hostname) > /tmp/tailscaled.log 2>&1 &) && until tailscale status --json > /dev/null 2>&1; do sleep 0.2; done && tailscale up --timeout=30s --auth-key=tskey-auth-..."
  }'
```

Nothing starts Tailscale again after a `stop`, `restart`, `resize`, or `update`, so send the same exec once the VM is running. A VM from the template above does it by itself.

## What to expect

* **Restarts keep the machine.** The VM comes back with the same name and Tailscale address, because its identity is saved under `$HOME`.
* **Sleep keeps the connection, but Tailscale traffic does not wake a VM.** It does not count as activity either, so leave [auto-sleep](https://www.agent37.com/docs/agents-api/instance-auto-sleep.md) off for a VM you reach only over Tailscale.
* **A fork joins as a machine of its own.** A [fork](https://www.agent37.com/docs/agents-api/instances/fork.md) keeps the `env` and signs in under its own instance id, so the key has to be reusable.
* **A network allow list needs `*.tailscale.com`.** With a [list](https://www.agent37.com/docs/agents-api/instance-network.md) in force, traffic goes through Tailscale's relays instead of straight between machines, which is slower. The list does not see what travels inside Tailscale. Your Tailscale access rules control that.
* **Subnet routers need one more flag.** To reach machines behind a [subnet router](https://tailscale.com/docs/features/subnet-routers), add `--accept-routes` to `tailscale up`.

## On a default instance

A default instance cannot create the network device Tailscale uses. Tailscale runs there only in [userspace mode](https://tailscale.com/docs/concepts/userspace-networking), where each program has to be sent through a proxy. Use a VM to have everything on the machine connected.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.