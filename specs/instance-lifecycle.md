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

# Instance lifecycle

> Understand persistence, lifecycle changes, and boot hooks.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/instance-lifecycle.md and follow it.
I want my program to come back by itself every time my instance boots.
Ask me which instance. Ask me what to run, start it now over exec, and put it in ~/.agent37/hooks/post-restart.sh.
Done when it is running again after a restart.
My key is in AGENT37_API_KEY.
```

Six calls control whether the instance's computer is running, which image it runs, and how big it is. Each is a `POST` to a subpath; `stop`, `start`, [`sleep`](https://www.agent37.com/docs/agents-api/instances/sleep), and `restart` take no body, `update` takes an optional `template` version, and `resize` takes the new size. They acknowledge the new state only, returning `{ id, status }` (`update` adds nullable `image_ref`, `image_digest`, and `template_revision`; `resize` adds `resources`); `GET` the instance for its full representation. `start` and `resize` answer `202` instead of `200` when they moved the instance to another host and the move is still finishing (`status` still `starting`/`updating`); poll `GET` until it reads `running`, or register a [webhook](https://www.agent37.com/docs/agents-api/webhooks.md) to be sent every status change.

The whole disk persists, like a VM. Files anywhere on the filesystem, installed packages, edited config, connected accounts: all of it survives `stop`, `start`, `restart`, and `resize`, and rides along if the platform ever moves the instance between hosts. The one exception is `update`, which resets the operating system layer to the fresh image while keeping your data (the image user's home folder, `/home/node` on every system template, or the folder you set with [`mount_path`](https://www.agent37.com/docs/agents-api/instances/create#request-body)); a [boot hook](https://www.agent37.com/docs/agents-api/instance-lifecycle.md#boot-hooks) can put back what it resets. Writes outside that directory share a 10 GB operating-system layer separate from the instance's billed disk. In-memory state is lost whenever the container is recreated; anything that must outlive a restart belongs in a file.

## Boot hooks

Two scripts in the instance's home run on their own as it boots, so you can put back what an `update` resets or a recreate loses. Every system template except `agent37-n8n` has them, and so does an image built on our [base images](https://www.agent37.com/docs/agents-api/templates.md#build-on-the-hermes-base-image) that keeps the base `ENTRYPOINT`. The first boot creates both, holding only comments, so they do nothing until you add commands.

| Script | When it runs |
| - | - |
| `~/.agent37/hooks/post-image-update.sh` | On a boot whose image differs from the one the script last completed on: the first boot, and the boot after an `update` that changes the image or moves the instance onto another template. It gets up to 15 minutes; if it fails or times out, it runs again on the next boot. |
| `~/.agent37/hooks/post-restart.sh` | On every boot, including after `start`, `restart`, `update`, a `resize` of CPU or memory, `restore`, and a wake that boots fresh. A wake that restores a sleep checkpoint is not a boot, so it does not run. It gets up to 5 minutes; a failure is logged and the boot carries on. |

Both run as the image's default user (`node` on system templates), not root, with the instance's env vars; when both run, `post-image-update.sh` goes first. Their output lands in the instance's [logs](https://www.agent37.com/docs/agents-api/logs.md). The chat API is already up while they run, so a turn can arrive before a hook finishes. Saving a script does not run it: do the install once now over [exec](https://www.agent37.com/docs/agents-api/exec.md), and the hook repeats it after every image change. Anything that needs root, such as `apt-get`, cannot go in a hook; rerun it over exec as `root` after the update.

An `update` of a running instance that keeps the same image still resets everything outside the instance's [`mount_path`](https://www.agent37.com/docs/agents-api/instances/create#request-body), but it is not an image change, so `post-image-update.sh` does not run. To keep something in place across every update, put a guarded line in `post-restart.sh` that checks on each boot and reinstalls only what is missing. For example, a Python package in Hermes's own environment:

```bash curl theme={null}
cat > post-restart.sh <<'EOF'
#!/usr/bin/env bash
set -e
"$HERMES_PYTHON" -c 'import some_package' 2>/dev/null || uv pip install --python "$HERMES_PYTHON" some-package
EOF

curl -X PUT "https://ab12cd34ef.agent37.app/v1/files/content?path=~/.agent37/hooks/post-restart.sh" \
  -H "X-Agent37-Key: sk_live_..." \
  --data-binary @post-restart.sh
```


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.