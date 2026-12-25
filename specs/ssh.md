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

# SSH

> Open a real shell on an instance with your own SSH keypair: ssh, scp, sftp, port forwarding, and VS Code Remote SSH, on any template image.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/ssh.md and follow it.
I want to ssh into my Agent37 instances from this computer.
Run npx agent37 ssh setup, then ask me which instance to connect to.
Done when ssh {instanceId}.agent37.app runs a command on it.
My key is in AGENT37_API_KEY.
```

`ssh` into any instance your workspace owns, with the keypair you already have. Once your public key is registered, the whole OpenSSH toolchain works: interactive shells with a PTY, `scp` and `sftp` for files, port forwarding with `-L`, and **VS Code Remote SSH** for editing straight on the box.

Nothing is installed in your image. The platform injects the SSH server into the sandbox at runtime, so SSH works on `agent37-base`, `agent37-hermes`, `agent37-openclaw`, `agent37-claude-code`, `agent37-codex`, `agent37-grok`, `agent37-opencode`, `agent37-pi`, `agent37-n8n`, and every [custom image](https://www.agent37.com/docs/agents-api/custom-image.md) you build, including images that ship no `sshd` and no shell tooling of their own.

## Quickstart

```bash wrap theme={null}
export AGENT37_API_KEY=sk_live_...   # https://www.agent37.com/dashboard/cloud/api-keys
npx agent37 ssh setup
ssh ab12cd34ef.agent37.app
```

`ssh setup` is a one-time step and safe to re-run. It saves your API key to `~/.config/agent37/config.json` (prompting for it if `AGENT37_API_KEY` is not set), registers `~/.ssh/id_ed25519.pub` with your workspace under your machine's hostname (generating the keypair if you do not have one, and treating an already-registered key as done), and writes a managed block into `~/.ssh/config`:

```text ~/.ssh/config wrap theme={null}
# >>> agent37 >>>
Host *.agent37.app
  ProxyCommand agent37 tunnel %h
  User root
  ServerAliveInterval 60
  StrictHostKeyChecking no
  UserKnownHostsFile /dev/null
  IdentityFile ~/.ssh/id_ed25519
# <<< agent37 <<<
```

The block goes at the top of the file, because `ssh` keeps the first value it finds for each setting and a `Host *` stanza further down would otherwise override it. `IdentityFile` names the key `setup` registered, so the connection still works if your existing config sets `IdentitiesOnly yes`.

That block is the whole client-side configuration. `ProxyCommand` is what carries the SSH stream (there is no port to dial directly), and `setup` writes it as the absolute path of the CLI that wrote it, so it works without a global install. Run under `npx` that path is inside the npx cache, so `npm install -g agent37` is the durable form; if `ssh` ever reports the `ProxyCommand` is missing, re-run `agent37 ssh setup`. `User root` is the default login and works on any image. `ssh node@<instance-id>.agent37.app` logs in as the user the agent runs as instead, so the agent's CLI, config, and files are exactly where the session lands. Use it (or set the `User` accordingly in your tool) when the point of the session is to drive the agent itself. `ServerAliveInterval` keeps an idle session from being dropped. Host-key checking is off because an instance regenerates its host key when the platform relocates it, and the tunnel is already TLS plus your API key, so a pinned known-hosts entry would warn on a legitimate move.

You do not have to touch `~/.ssh/config` at all. `agent37 ssh` connects with the same options inline, and takes plain `ssh` arguments after `--`:

```bash wrap theme={null}
npx agent37 ssh ab12cd34ef
npx agent37 ssh ab12cd34ef -- -L 8080:localhost:3737
```

## How it works

`ssh` runs `agent37 tunnel` as its `ProxyCommand`, which pipes the SSH byte stream over a WebSocket to `https://{instanceId}-22022.agent37.app`, carrying your `sk_live_` key in the `X-Agent37-Key` header. The Agent37 edge authenticates that key, checks your workspace owns the instance, and hands the stream to the instance's SSH server, which then authenticates your SSH public key. The instance has no public IP and no listening port on the internet.

So there are two independent layers, and a connection needs both:

1. **Your workspace API key**, checked at the edge. Revoking the key closes the door for every SSH client using it.
2. **Your SSH private key**, checked by the SSH server inside the instance. The platform never sees it; only the public half is registered.

## Manage keys

`ssh setup` calls these for you. Use them directly to enroll a teammate's key, rotate keys from CI, or audit what is registered. The dashboard lists the same keys under [**Cloud API → Settings → SSH access**](https://www.agent37.com/dashboard/cloud/settings#ssh-access), for the selected workspace.

| Method | Path | Returns |
| - | - | - |
| `POST` | `/v1/ssh-keys` | `201` with the key object |
| `GET` | `/v1/ssh-keys` | `200` `{ "data": [...] }`, newest first |
| `DELETE` | `/v1/ssh-keys/{id}` | `200` `{ "id": "...", "deleted": true }` |

### Register a key

**public\_key** `string` *required*

One OpenSSH public key line, the contents of a `.pub` file: `ssh-ed25519 AAAA... you@laptop`. Accepted types are `ssh-ed25519`, `ssh-rsa`, `ecdsa-sha2-nistp256`, `ecdsa-sha2-nistp384`, `ecdsa-sha2-nistp521`, `sk-ssh-ed25519@openssh.com`, and `sk-ecdsa-sha2-nistp256@openssh.com`. A private key, an unsupported type, or a malformed line returns `400 invalid_request`.

**name** `string`

A label for the key, such as `laptop`. Optional: omit it and the key's trailing comment is used.

The curl example uses `jq` to encode the public key as JSON.

```bash curl wrap theme={null}
jq -n --rawfile public_key "$HOME/.ssh/id_ed25519.pub" '{
  public_key: $public_key,
  name: "laptop"
}' | curl -X POST \
  https://api.agent37.com/v1/ssh-keys \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  --data-binary @-
```

```python Python wrap theme={null}
from pathlib import Path
import requests

public_key = Path("~/.ssh/id_ed25519.pub").expanduser().read_text().strip()
response = requests.post(
    "https://api.agent37.com/v1/ssh-keys",
    headers={
        "Authorization": "Bearer sk_live_...",
        "Content-Type": "application/json"
    },
    json={
        "public_key": public_key,
        "name": "laptop"
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
import fs from "node:fs/promises";
import { homedir } from "node:os";

const publicKey = await fs.readFile(`${homedir()}/.ssh/id_ed25519.pub`, "utf8");
const response = await fetch(
  "https://api.agent37.com/v1/ssh-keys",
  {
    method: "POST",
    headers: {
      "Authorization": "Bearer sk_live_...",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      "public_key": publicKey.trim(),
      "name": "laptop"
    }),
  },
);
if (!response.ok) {
  throw new Error(await response.text());
}
console.log(await response.json());
```

```json response wrap theme={null}
{
  "id": "9f2c1a7b4e0d6538ac91b2f4",
  "name": "laptop",
  "fingerprint": "SHA256:FO8faHNFPBZFVHE/8suuP499UfSYL1FkJUeEz8Ca0ms",
  "type": "ssh-ed25519",
  "created": 1781222420
}
```

**id** `string`

The key's id. Pass it to `DELETE /v1/ssh-keys/{id}` to revoke.

**name** `string | null`

The label you sent, the key's trailing comment when you omitted `name`, or `null` when the key carries no comment either.

**fingerprint** `string`

The key's SHA256 fingerprint, the same string `ssh-keygen -lf ~/.ssh/id_ed25519.pub` prints. Compare it locally to confirm you registered the key you meant to.

**type** `string`

The key type, for example `ssh-ed25519`.

**created** `integer | null`

When the key was registered, in epoch seconds.

A fingerprint registers once per workspace: sending a key that is already registered returns `409 ssh_key_exists`. A workspace holds at most 20 keys; the 21st returns `400 invalid_request`.

### List keys

```bash curl wrap theme={null}
curl -X GET \
  https://api.agent37.com/v1/ssh-keys \
  -H "Authorization: Bearer sk_live_..."
```

```python Python wrap theme={null}
import requests

response = requests.get(
    "https://api.agent37.com/v1/ssh-keys",
    headers={
        "Authorization": "Bearer sk_live_..."
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/ssh-keys",
  {
    method: "GET",
    headers: {
      "Authorization": "Bearer sk_live_..."
    },
  },
);
if (!response.ok) {
  throw new Error(await response.text());
}
console.log(await response.json());
```

```json response wrap theme={null}
{
  "data": [
    {
      "id": "9f2c1a7b4e0d6538ac91b2f4",
      "name": "laptop",
      "fingerprint": "SHA256:FO8faHNFPBZFVHE/8suuP499UfSYL1FkJUeEz8Ca0ms",
      "type": "ssh-ed25519",
      "created": 1781222420
    }
  ]
}
```

Only your workspace's keys are listed, and the public key blob is not echoed back. Match on `fingerprint`.

### Delete a key

```bash curl wrap theme={null}
curl -X DELETE \
  https://api.agent37.com/v1/ssh-keys/9f2c1a7b4e0d6538ac91b2f4 \
  -H "Authorization: Bearer sk_live_..."
```

```python Python wrap theme={null}
import requests

response = requests.delete(
    "https://api.agent37.com/v1/ssh-keys/9f2c1a7b4e0d6538ac91b2f4",
    headers={
        "Authorization": "Bearer sk_live_..."
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/ssh-keys/9f2c1a7b4e0d6538ac91b2f4",
  {
    method: "DELETE",
    headers: {
      "Authorization": "Bearer sk_live_..."
    },
  },
);
if (!response.ok) {
  throw new Error(await response.text());
}
console.log(await response.json());
```

```json response wrap theme={null}
{ "id": "9f2c1a7b4e0d6538ac91b2f4", "deleted": true }
```

The delete acts once: repeating it returns `404 not_found`, and another workspace's key id returns the same `404`.

## Keys are workspace-wide

A registered key opens **every** instance your workspace owns, current and future. There are no per-instance keys.

Key changes reach running instances automatically, within about two minutes of the API call. An instance you create after registering a key has it from the moment it boots, with nothing to wait for.

## Copy files

`scp` and `sftp` work as they do anywhere, recursive copies included:

```bash wrap theme={null}
scp ./report.csv ab12cd34ef.agent37.app:data/
scp -r ab12cd34ef.agent37.app:output ./output
sftp ab12cd34ef.agent37.app
```

For programmatic file movement from a backend, the instance's own [files endpoints](https://www.agent37.com/docs/agents-api/files.md) are usually the better fit: they need no SSH key and no CLI.

## VS Code Remote SSH

With the `~/.ssh/config` block in place, the instance is an ordinary SSH host to VS Code. Install the **Remote - SSH** extension, run **Remote-SSH: Connect to Host**, and enter `ab12cd34ef.agent37.app`. The instance shows up in the host list on later connections.

VS Code installs its remote server into the instance on the first connect, so that connect is the slow one and later ones come up fast. Any editor that speaks plain SSH works the same way.

The Hermes Desktop app rides the same access: its **Connect via SSH** mode starts Hermes on the instance and tunnels it back to the app. [Our Hermes Desktop guide](https://www.agent37.com/blog/hermes-agent-desktop-app#how-do-you-connect-hermes-desktop-to-an-agent-hosted-on-agent37) walks through it.

## Revoke

Two ways, neither on a timer. There are no TTLs and no expiring sessions, so access lasts until you take it away.

* **Delete the SSH key** (`DELETE /v1/ssh-keys/{id}`) to stop that keypair from logging in anywhere in the workspace.
* **Revoke the `sk_live_` API key** to stop every SSH client configured with it, whatever keypair it holds.

Revocation reaches running instances within about two minutes. It stops new logins; a session that is already open keeps running until it exits, so [restart](https://www.agent37.com/docs/agents-api/instances/restart.md) or [stop](https://www.agent37.com/docs/agents-api/instances/stop.md) the instance if you need live sessions cut immediately.

## Rules and limits

* **You log in as `root` by default; `node` is also accepted.** `ssh node@<id>.agent37.app` lands as the user the agent runs as, with its config and files in place. Prefer it when the session is about the agent, since files a root session writes into the agent's home can wedge the agent. On a [custom template](https://www.agent37.com/docs/agents-api/custom-image.md), a non-root login works when your image has that account unlocked (`hermes-base` children do; otherwise add `usermod -p '*' node`, since a Debian-locked account is refused even for key auth); `root` works on any image. Password authentication is off: keys only.
* **An instance on an image published before 9 August 2026 accepts `root` only.** Its `node` account predates the unlock above, so [update](https://www.agent37.com/docs/agents-api/instances/update.md) the instance once and `node` login works from then on.
* **An instance created before 3 August 2026 needs one restart.** The SSH server is injected when the sandbox is built, and a sandbox that is already running cannot be given one, so [restart](https://www.agent37.com/docs/agents-api/instances/restart.md) that instance once (or [start](https://www.agent37.com/docs/agents-api/instances/start.md) it, if it is stopped). Its disk is preserved; anything held in memory is not. Instances created since then have SSH from first boot.
* **A stopped instance refuses connections.** [Start](https://www.agent37.com/docs/agents-api/instances/start.md) it first. Connecting to a sleeping instance [wakes it](https://www.agent37.com/docs/agents-api/urls.md#sleeping-instances-wake-on-request), the same as any other request to its URLs. When its [`auto_wake`](https://www.agent37.com/docs/agents-api/instance-auto-sleep#decide-what-wakes-an-instance) is `false` the connection is refused instead and the instance stays asleep: [start](https://www.agent37.com/docs/agents-api/instances/start.md) it, then connect. `ssh` waits at connect while the wake runs; on the rare occasion a wake boots fresh, `tmux` and `screen` sessions from before the sleep are gone and files on disk are not.
* **An open session counts as activity.** Keepalives keep bytes moving, so an [auto-sleep](https://www.agent37.com/docs/agents-api/instance-auto-sleep.md) instance stays awake for as long as you are connected. Close the session when you are done.
* **Port `22022` can never be exposed without a credential.** It is a reserved platform port: no [public port](https://www.agent37.com/docs/agents-api/public-ports.md) and no [signed URL](https://www.agent37.com/docs/agents-api/urls.md#browser-access-with-signed-urls) can be minted for it, so a WebSocket carrying an authenticated `sk_live_` key is the only way in.
* **20 SSH keys per workspace**, one entry per fingerprint.
* SSH traffic is ordinary instance traffic and is not metered separately.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.