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

# Network access

> Cut an instance off from the internet, let it reach only what you list, or send everything it does through your own proxy.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/instance-network.md and follow it.
I want my instance to reach only the domains I list, and nothing else on the internet.
Ask me which instance. Ask me for the domains, then set the list.
Done when a listed domain answers from inside the instance and any other one does not.
My key is in AGENT37_API_KEY.
```

Every instance can reach the public internet by default. The `network` field limits where it can connect, can send its traffic through a [proxy of yours](#your-own-proxy), and can add your API keys to its calls [without the instance ever holding them](https://www.agent37.com/docs/agents-api/secret-injection.md). Set it when you [create](https://www.agent37.com/docs/agents-api/instances/create.md) the instance, or change it any time with [`PATCH /v1/instances/{id}`](https://www.agent37.com/docs/agents-api/instances/edit). A change applies to the running instance within seconds, with no restart, and connections it no longer allows are cut.

| Value | What the instance can reach |
| - | - |
| `"allow-all"` | The whole public internet. The default. |
| `"deny-all"` | Nothing, including DNS. |
| `{ "allow": [...] }` | Only the listed domains and IPv4 addresses and ranges, up to 100 entries. |
| `{ "proxy": "..." }` | The whole public internet, through your proxy. |
| `{ "allow": [...], "proxy": "..." }` | Only what is listed, through your proxy. |
| `{ "rules": { ... } }` | The whole public internet, with [headers added](https://www.agent37.com/docs/agents-api/secret-injection.md) to its calls to the sites you name. Goes with `allow` and `proxy` too. |

```bash theme={null}
curl -X PATCH https://api.agent37.com/v1/instances/ab12cd34ef \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "network": { "allow": ["github.com", "*.npmjs.org", "203.0.113.0/24"] } }'
```

The response is the full [instance object](https://www.agent37.com/docs/agents-api/instances/object.md), with the list as stored: a domain comes back lowercase, a bare address comes back as `/32`, and a range is written as its network address (`203.0.113.9/24` becomes `203.0.113.0/24`).

A common pattern is to install dependencies with the internet open, then lock the instance down before it runs code you do not trust:

```bash theme={null}
curl -X POST https://sandbox.agent37.app/v1/instances/ab12cd34ef/exec \
  -H "X-Agent37-Key: $AGENT37_API_KEY" -H "Content-Type: application/json" \
  -d '{ "command": "npm install" }'

curl -X PATCH https://api.agent37.com/v1/instances/ab12cd34ef \
  -H "Authorization: Bearer $AGENT37_API_KEY" -H "Content-Type: application/json" \
  -d '{ "network": "deny-all" }'
```

When the `PATCH` returns `200`, the policy is in force. If it returns `503 try_again`, the new policy is saved and reaches the instance within two minutes; send the same request again to confirm it.

## Domains

A domain entry lets the instance make HTTPS connections to that name.

* `github.com` matches github.com only.
* `*.github.com` matches github.com and every name under it, such as api.github.com. The `*` must be a whole label at the start.
* Write the name alone, with no `https://`, path or port.

Domains cover HTTPS on port 443, which is how package registries, git over HTTPS and model APIs are reached. Plain HTTP and every other port follow the address entries only, so an `http://` URL or SSH to a listed domain stays blocked unless its address is on the list too.

With a domain on the list, only the names on the list can be looked up, whichever DNS resolver a program uses. Code cannot send data out inside a lookup. Any other name does not resolve: curl reports `Could not resolve host`, and Node reports `ENOTFOUND`. A program that already has the address and connects to a site that is not on the list gets a TLS access denied alert (`tlsv1 alert access denied`, or `ERR_SSL_TLSV1_ALERT_ACCESS_DENIED` in Node).

* **A server you list by address needs its name too**, if the program connects by name. For a database at `db.example.com`, send `["203.0.113.10", "db.example.com"]`.
* **For `mongodb+srv://`, list the cluster's domain with a wildcard**, such as `*.ab12c.mongodb.net`, because the driver looks up several names under it.
* **To let every name resolve**, add `1.1.1.1` and `8.8.8.8` to the list.

A domain entry is matched on the name a connection gives when it opens. To have every request inside the connection checked too, give the site an empty [rule](https://www.agent37.com/docs/agents-api/secret-injection.md#limit-where-the-key-can-go): `{ "allow": [], "rules": { "github.com": {} } }`.

## Your own proxy

Give `network.proxy` the URL of a proxy, and every TCP connection the instance makes leaves through it: browsers, package managers, databases and SSH. The sites it reaches see the proxy's address. There is nothing to set inside the instance, and no program inside it can go around the proxy.

```bash theme={null}
curl -X PATCH https://api.agent37.com/v1/instances/ab12cd34ef \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "network": { "proxy": "socks5://USER:PASSWORD@proxy.example.com:1080" } }'
```

| Proxy | URL | Port when left out |
| - | - | - |
| SOCKS5 | `socks5://USER:PASSWORD@host:port` | 1080 |
| HTTP (`CONNECT`) | `http://USER:PASSWORD@host:port` | 80 |
| HTTP over TLS | `https://USER:PASSWORD@host:port` | 443 |

* **Use SOCKS5 for databases and SSH.** Many HTTP proxies pass only port 443.
* **The login is optional.** Percent-encode special characters in it, such as `%40` for `@`. The username and password can be up to 255 bytes each.
* **The login is never returned.** The `network` field reads back as `socks5://***@proxy.example.com:1080`. Sending that value back returns `400 invalid_request`.
* **A `PATCH` replaces the whole `network` value.** To change the list and keep the proxy and the rules, send all of them. To remove the proxy, leave it out.
* **If the proxy is down or refuses the login, connections fail.** Nothing goes out directly instead. The program sees its connection open and then close.
* **UDP is refused**, apart from DNS. That covers HTTP/3 and WebRTC. Browsers load pages over TCP instead.
* **DNS lookups do not use the proxy.** On port 443 the proxy is given the site's name and looks it up itself. On other ports it is given the address.
* **With an `allow` list, the same rules apply as without a proxy.** A connection that is not on the list never reaches the proxy.
* **The proxy must be on the public internet**, at a domain or an IPv4 address. Have it check the login, since the address an instance connects to it from can change.
* **Changing the proxy cuts open connections.** An instance with a proxy can hold 1,024 connections open at once.

## What a policy covers

* **Outbound connections only.** Requests to the instance's own URLs, [public ports](https://www.agent37.com/docs/agents-api/public-ports.md), [exec](https://www.agent37.com/docs/agents-api/exec.md), [logs](https://www.agent37.com/docs/agents-api/logs.md), and [SSH](https://www.agent37.com/docs/agents-api/ssh.md) keep working under any policy.
* **DNS counts as a connection.** Under `deny-all` or a list of addresses only, names do not resolve unless a resolver is on the list. Add `1.1.1.1` and `8.8.8.8` to look names up. A list with any domain resolves the names on it without them, and [no others](#domains).
* **Managed services count too.** The built-in model and tools are reached at `api.agent37.com`, so add that domain to a list to keep them. Under `deny-all` they are unavailable. With a proxy they go through it too.
* **Private ranges stay blocked.** Listing a private address (such as `10.0.0.0/8`), or a domain that points at one, has no effect: an instance can never reach private networks, other instances, or the machine it runs on. To reach your own private machines, put a VM on your network with [Tailscale](https://www.agent37.com/docs/agents-api/tailscale.md).
* **Entries are domains and IPv4.** IPv6 returns `400 invalid_request`.

The policy stays with the instance through stop, start, restart, sleep, resize, update, backups and restores, and a [fork](https://www.agent37.com/docs/agents-api/instances/fork.md) starts with its source's policy. An instance created from a [snapshot](https://www.agent37.com/docs/agents-api/instances/snapshot.md) does not: send `network` in the create. It works the same on [VM instances](https://www.agent37.com/docs/agents-api/vm-instances.md).

For a fixed outbound address that another service can put on its own allow list, see [Static outbound IP](https://www.agent37.com/docs/agents-api/static-ip.md).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.