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

# Static outbound IP

> Give an instance a fixed outbound IP address, so a database, API or firewall that only accepts known addresses lets it in.

An instance's outbound IP address can change. When a database, an API or a company firewall only accepts addresses on its allow list, send the instance's traffic through a proxy that has a static IP. The other side sees the proxy's address, and that is the address you put on the list.

Any proxy provider with static IPs works. [QuotaGuard Static](https://www.quotaguard.com/) is one: you get a proxy URL with a username and password in it, and two static IP addresses to allow.

## Set the proxy on the instance

Put the proxy URL in `network.proxy` when you create the instance:

```bash theme={null}
curl -X POST https://api.agent37.com/v1/instances \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "network": { "proxy": "socks5://USER:PASSWORD@proxy.example.com:1080" }
  }'
```

On an instance you already have, send the same `network` with [`PATCH /v1/instances/{id}`](https://www.agent37.com/docs/agents-api/instances/edit). It applies within seconds, with no restart.

Check the address with one [exec](https://www.agent37.com/docs/agents-api/exec.md):

```bash theme={null}
curl -X POST https://sandbox.agent37.app/v1/instances/ab12cd34ef/exec \
  -H "X-Agent37-Key: $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "command": "curl -s https://api.ipify.org" }'
```

`stdout` is one of your proxy's static addresses.

## What goes through the proxy

Every TCP connection the instance makes, whatever program opens it: scripts, browsers, database drivers, git and SSH. Your code needs no change, and nothing inside the instance can connect directly instead. If the proxy is down, connections fail.

The URL can be `socks5://`, `http://` or `https://`. Take the SOCKS5 one when your provider offers it: many HTTP proxies pass only port 443, which leaves out databases and SSH.

UDP does not work with a proxy set, apart from DNS lookups. [Network access](https://www.agent37.com/docs/agents-api/instance-network.md#your-own-proxy) has the full rules, and how to combine the proxy with an allow list.

## One command only

To send one program through the proxy and leave the rest of the instance direct, leave `network` alone. Keep the URL of an HTTP proxy in [`env`](https://www.agent37.com/docs/agents-api/instance-environment) under a name of your own, such as `PROXY_URL`, and set the variables on that command:

```bash theme={null}
HTTPS_PROXY=$PROXY_URL NODE_USE_ENV_PROXY=1 node sync.js
```

curl, git, npm, pip and Python read `HTTPS_PROXY` by themselves. Node.js 22.21, or 24.5 and later, does with `NODE_USE_ENV_PROXY` set.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.