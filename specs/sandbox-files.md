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

# Files and storage

> Read, write, upload, download, and share files on any Agent37 sandbox using exec, SSH/scp, or S3 mounts.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/sandbox-files.md and follow it.
I want to upload, read, or share files on my Agent37 sandbox.
Ask me the file sizes and whether multiple sandboxes need to share them, then wire up exec, scp over SSH, or S3.
Done when a test file transfers cleanly and persists.
My key is in AGENT37_API_KEY.
```

Every instance has a persistent disk that survives stops, sleeps, restarts, and resizes. How you transfer files depends on the size of the files and whether you want to share storage across instances.

| Method | Best for | Works on |
| - | - | - |
| [`exec`](https://www.agent37.com/docs/agents-api/exec) | Small files and scripts (request body up to 1 MB) from backend code | Every instance |
| [`scp` / `sftp` over SSH](https://www.agent37.com/docs/agents-api/ssh) | Large files, binaries, folders, and interactive editing (VS Code Remote SSH) | Every instance |
| [Mount an S3 bucket](https://www.agent37.com/docs/agents-api/mount-s3.md) | Shared files across instances or data that outlives instance deletion | VM instances (use `rclone copy` on default instances) |
| [Agent template `/v1/files`](https://www.agent37.com/docs/agents-api/files) | HTTP file CRUD from the instance URL | Hosted agent templates only (`agent37-hermes`, `agent37-claude-code`, etc.) |

## Small files over `exec`

For text files, configs, or payloads under 1 MB, write and read directly through [`POST /v1/instances/{id}/exec`](https://www.agent37.com/docs/agents-api/exec) without setting up SSH keys.

Write a file using base64 so quotes and binary bytes pass cleanly:

```bash theme={null}
CONTENT=$(base64 < local-script.py | tr -d '\n')

curl --fail-with-body -sS \
  "https://sandbox.agent37.app/v1/instances/$INSTANCE_ID/exec" \
  -H "X-Agent37-Key: $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"command\": \"printf '%s' '$CONTENT' | base64 -d > /home/node/script.py\"}"
```

Read a file back:

```bash theme={null}
curl --fail-with-body -sS \
  "https://sandbox.agent37.app/v1/instances/$INSTANCE_ID/exec" \
  -H "X-Agent37-Key: $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"command": "cat /home/node/output.txt"}'
```

## Large files and directories with `scp` and `sftp`

Every instance runs an injected SSH server with no image setup required. After running [`npx agent37 ssh setup`](https://www.agent37.com/docs/agents-api/ssh) once, transfer files and whole folders with standard OpenSSH tools:

```bash theme={null}
# Upload a folder to the sandbox
scp -r ./project ab12cd34ef.agent37.app:/home/node/project

# Download artifacts back
scp ab12cd34ef.agent37.app:/home/node/build.tar.gz ./build.tar.gz
```

See [SSH](https://www.agent37.com/docs/agents-api/ssh.md) for registering keys via `POST /v1/ssh-keys` in CI or backend automation.

## Shared storage across instances

An instance's disk belongs to that single instance and is removed when the instance is deleted. To share files across multiple instances or keep data after deletion, mount your own S3 or R2 bucket on a VM instance or copy with `rclone` on a default instance. See [Mount an S3 bucket](https://www.agent37.com/docs/agents-api/mount-s3.md).

## Persistence across image updates

Everything on the instance's persistent volume (the image user's home directory, `/home/node` on system templates, or your custom [`mount_path`](https://www.agent37.com/docs/agents-api/instances/create#request-body)) survives `update` calls that replace the underlying template image. Writes outside that folder live on a 10 GB OS layer that persists across `stop`, `start`, `restart`, and `resize`, and resets on `update`. See [Instance lifecycle](https://www.agent37.com/docs/agents-api/instance-lifecycle.md).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.