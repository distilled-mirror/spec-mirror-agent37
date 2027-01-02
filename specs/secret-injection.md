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

# Keep keys out of the sandbox

> Let code in an instance call an API with your key and never see the key.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/secret-injection.md and follow it.
I want the code on my instance to use my API keys without being able to read them.
Ask me which instance, which sites it calls, and the key for each one. Set the rules, and ask before you restart it.
Done when a call from inside the instance works and the key is nowhere inside it.
My Agent37 key is in AGENT37_API_KEY.
```

An agent that holds a key can be talked into printing it. With a rule, it has no key to print: the instance calls the site with a placeholder, and the real header is added after the call has left the instance. The key is not in its environment, its files or its memory.

Rules work with any program that calls a site over HTTPS, on every [template](https://www.agent37.com/docs/agents-api/templates.md) and instance type, at no extra cost.

## Add a key to a site

Put the site and its header in `network.rules` when you create the instance. This one runs Claude Code on your Anthropic key:

```bash theme={null}
curl -X POST https://api.agent37.com/v1/instances \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "template": "agent37-claude-code",
    "env": { "ANTHROPIC_API_KEY": "placeholder" },
    "network": {
      "rules": {
        "api.anthropic.com": { "headers": { "x-api-key": "sk-ant-..." } }
      }
    }
  }'
```

Claude Code starts because it finds a key in `env`, and every call it makes to api.anthropic.com carries the real one. A rule's header replaces the one the code sent.

The same shape fits other services:

| Used by | Site | Header | In `env` |
| - | - | - | - |
| Claude Code and Anthropic SDKs, with an API key | `api.anthropic.com` | `x-api-key: sk-ant-...` | `ANTHROPIC_API_KEY=placeholder` |
| Claude Code, with a token from `claude setup-token` | `api.anthropic.com` | `Authorization: Bearer <token>` | `CLAUDE_CODE_OAUTH_TOKEN=placeholder` |
| Codex and OpenAI SDKs, with an API key | `api.openai.com` | `Authorization: Bearer sk-...` | `OPENAI_API_KEY=placeholder` |
| GitHub's API and `gh` | `api.github.com` | `Authorization: Bearer <token>` | `GH_TOKEN=placeholder` |
| `git clone`, `git push` over HTTPS | `github.com` | `Authorization: Basic <encoded>` | Nothing |

For `git`, encode the token first:

```bash theme={null}
printf 'x-access-token:%s' "$GITHUB_TOKEN" | base64 | tr -d '\n'
```

To use one key on many instances, or to change it in one place, [save it](https://www.agent37.com/docs/agents-api/saved-keys.md) and write its name in the header: `"x-api-key": "{{ANTHROPIC_KEY}}"`.

## On an instance you already have

Send the same `network` with [`PATCH /v1/instances/{id}`](https://www.agent37.com/docs/agents-api/instances/edit):

```bash theme={null}
curl -X PATCH https://api.agent37.com/v1/instances/ab12cd34ef \
  -H "Authorization: Bearer $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "network": { "rules": { "api.openai.com": { "headers": { "Authorization": "Bearer sk-..." } } } } }'
```

If the instance had no rules before, [restart](https://www.agent37.com/docs/agents-api/instances/restart.md) it once. To add a header, the platform opens the HTTPS connection to that site, and programs need to trust its certificate. An instance picks that up when it starts. Until then, calls to sites with a rule fail with a certificate error, and every other site works as before.

An instance created with at least one rule never needs this restart. If you will add keys later, create it with an empty rule, such as `{ "rules": { "github.com": {} } }`.

Later changes need no restart:

* **A new key is used from the next request.** Open connections stay open.
* **Adding or removing a rule cuts the open connections to that site**, so programs connect again under the new rules.
* **A `PATCH` replaces the whole `network` value.** Send every rule you want to keep, with its keys, and `allow` and `proxy` if the instance has them.
* **Keys are never returned.** The instance object shows each header's name with `***` as its value. Sending `***` back returns `400 invalid_request`. A [saved key](https://www.agent37.com/docs/agents-api/saved-keys.md) is shown by its name and can be sent back.

## Check it

Ask a site that answers with the headers it got. Give `httpbin.org` a rule with `"X-Api-Key": "my-key"`, then run:

```bash theme={null}
curl -X POST https://sandbox.agent37.app/v1/instances/ab12cd34ef/exec \
  -H "X-Agent37-Key: $AGENT37_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "command": "curl -s https://httpbin.org/headers -H \"X-Api-Key: placeholder\"; env | grep my-key" }'
```

The answer shows `my-key`, and the `grep` finds nothing.

## Limit where the key can go

A rule protects the key. It does not stop the code from sending your data somewhere else. Add an `allow` list, and the instance reaches only the sites in `allow` and the sites with a rule:

```json theme={null}
{
  "network": {
    "allow": [],
    "rules": {
      "api.anthropic.com": { "headers": { "x-api-key": "sk-ant-..." } },
      "github.com": {},
      "registry.npmjs.org": {}
    }
  }
}
```

An empty rule, as on `github.com` here, adds no header and still checks every request. A site in `allow` is matched on the name a connection gives when it opens, so code could open a connection as one site and ask for another one behind the same network. On a site with a rule, each request has to be for that site, or it is refused. To be strict, give every site a rule and leave `allow` empty.

## Send a site's calls to your own server

`forward_to` sends every call for a site to a server of yours, which can log it, check it or sign it:

```json theme={null}
{
  "network": {
    "rules": {
      "api.example.com": {
        "forward_to": "https://relay.yourdomain.com/example",
        "headers": { "X-Relay-Key": "a-password-you-choose" }
      }
    }
  }
}
```

A call for `https://api.example.com/v1/me` arrives at `https://relay.yourdomain.com/example/v1/me`, with `X-Forwarded-Host: api.example.com`. Check the password header on your server: code in the instance cannot read it, so a call that carries it came through the rule. The server must be on the public internet, over HTTPS with a valid certificate.

## Rules reference

| | |
| - | - |
| Site | A domain such as `api.github.com`, or `*.github.com` for github.com and one level of names under it. An exact name wins over a wildcard. |
| `headers` | Up to 20 per site. Each value is one line of plain text, up to 8 KB. |
| `forward_to` | An `https://` URL, with a path if you like. No login, `?` or `#`. |
| Sites with `headers` or `forward_to` | Up to 20 per instance |
| Sites in all | Up to 100 per instance, 64 KB in total |

* **Some headers cannot be set**: `Host`, `Content-Length`, `Transfer-Encoding`, `Connection`, `Keep-Alive`, `Upgrade`, `Expect`, `TE`, `Trailer`, `HTTP2-Settings`, `X-Forwarded-Host`, and every `Proxy-` header.
* **Never put a key on a wildcard where other people can make sites**, such as `*.vercel.app`. The key goes to every site the wildcard covers.
* **Rules work with [`allow`](https://www.agent37.com/docs/agents-api/instance-network#domains) and [`proxy`](https://www.agent37.com/docs/agents-api/instance-network#your-own-proxy).** With a proxy, the key is added first and the proxy sees only encrypted traffic.
* **A rule stays** through stop, start, restart, sleep, resize, update, backups and restores. A [fork](https://www.agent37.com/docs/agents-api/instances/fork.md) starts with its source's rules. An instance created from a [snapshot](https://www.agent37.com/docs/agents-api/instances/snapshot.md) does not: send `network` in the create.
* **Bodies and answers pass through and are not stored.** Traffic to sites with no rule is never opened.
* **A call that breaks a rule gets an HTTP answer that starts with `agent37:`** and says why.

## Programs that need one more step

Most programs trust the certificate with no setup: curl, git, Node.js, Python, Go, Ruby, PHP, Bun, Deno and the tools built on them. A few keep a list of their own.

**Java.** Add the certificate to its list once:

```bash theme={null}
keytool -importcert -noprompt -cacerts -storepass changeit -alias agent37 -file /.agent37/bin/agent37-ca.crt
```

**Chrome, Chromium, Playwright and Puppeteer.** Add it for the user the browser runs as (on Debian and Ubuntu, `certutil` is in `libnss3-tools`):

```bash theme={null}
mkdir -p ~/.pki/nssdb
certutil -d sql:$HOME/.pki/nssdb -N --empty-password
certutil -d sql:$HOME/.pki/nssdb -A -t C,, -n agent37 -i /.agent37/bin/agent37-ca.crt
```

**Docker containers in a VM.** Pass the folder and the variables your program reads:

```bash theme={null}
docker run -v /.agent37/bin:/.agent37/bin:ro \
  -e SSL_CERT_FILE=/.agent37/bin/ca-bundle.crt \
  -e NODE_EXTRA_CA_CERTS=/.agent37/bin/agent37-ca.crt \
  my-image
```

`REQUESTS_CA_BUNDLE`, `CURL_CA_BUNDLE` and `GIT_SSL_CAINFO` take the same path as `SSL_CERT_FILE`.

**Programs with a fixed list built in**, as some Rust programs have, need their own setting for an extra certificate.

## What rules do not cover

* **Use of the key.** Code in the instance can do what the key allows on that site while the rule is there. Give the key only the access the work needs.
* **Answers.** If a site repeats the key in its answer, the code sees it.
* **Keys that do not travel in a header.** AWS and S3 sign each request with the key, and databases, SSH and web forms take it another way.
* **Anything but HTTPS on port 443.** A call to `http://`, another port or a bare IP address goes past the rule, and is blocked only by an `allow` list.
* **gRPC, and programs that accept only one exact certificate** for a site. Calls to a site with a rule use HTTP/1.1 and WebSockets.
* **Builds.** Rules apply to instances, not while a [custom image](https://www.agent37.com/docs/agents-api/custom-image.md#build-secrets) is built.

An instance with rules can hold 1,024 HTTPS connections open at once.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.