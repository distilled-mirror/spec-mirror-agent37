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

# Connect Hermes Desktop

> Point the Hermes Desktop app at an instance over SSH.

Hermes Desktop drives your instance over SSH. Set up [SSH access](https://www.agent37.com/docs/agents-api/ssh.md) once:

```bash wrap theme={null}
npm install -g agent37
export AGENT37_API_KEY=sk_live_...   # https://www.agent37.com/dashboard/cloud/api-keys
agent37 ssh setup
```

Then in **Settings**, **Gateway**, pick **Connect via SSH**:

| Field | Value |
| - | - |
| Host | `<instance-id>.agent37.app` |
| User | `node` |
| Everything else | Leave blank |

Click **Test SSH**, then **Save and reconnect**. Done.

![Hermes Desktop's Gateway settings with the Connect via SSH mode selected](https://mintcdn.com/agent37/I36XmJoQEyOzGeJ6/images/hermes-desktop-ssh-gateway.jpg?fit=max\&auto=format\&n=I36XmJoQEyOzGeJ6\&q=85\&s=0899be7b6d47972689f8708415ad2de6)

Hermes Desktop, Settings, Gateway.

If **Test SSH** fails, the instance is stopped, on an old image, or not running Hermes: [start](https://www.agent37.com/docs/agents-api/instances/start.md) or [update](https://www.agent37.com/docs/agents-api/instances/update.md) it and retry.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.