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

# Instance sizing

> Choose CPU, memory, disk, and an instance runtime type.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/instance-sizing.md and follow it.
I want the right size for my instance.
Ask me what I will run on it, then choose the CPU, memory, disk, and type.
Done when you give me the create request and its price.
My key is in AGENT37_API_KEY.
```

## Choose a runtime

Pick the instance `type` (and template, if you need Docker or Android) based on your workload:

| Workload | Configuration |
| - | - |
| Light use: scripts, web services, coding sessions, mostly idle workloads | Omit `type` (`default`), the cheapest option. Turn on [auto-sleep](https://www.agent37.com/docs/agents-api/instance-auto-sleep.md) so idle time bills disk alone. |
| Steady CPU use, browser or desktop automation for long stretches | `"type": "vm"`, at 2.5x the default compute rate. See [Instance types](https://www.agent37.com/docs/agents-api/billing.md#default-and-performance-instances). |
| Builds, compiles, and sustained heavy CPU | `"type": "performance"`, at 4x the default compute rate: its cores are held for it alone, so speed stays consistent under load. |
| Full Linux VM, Docker-in-Docker, or Compose | `"template": "agent37-ubuntu"` with `"type": "vm"`. Docker, Compose, buildx, and an XFCE desktop are preinstalled. See [VM instances](https://www.agent37.com/docs/agents-api/vm-instances.md). |
| Android phone automation | `"template": "agent37-android"` with `"type": "vm"`. Includes Android 14, ADB, and a live screen on port `6901`. See [Host an Android phone](https://www.agent37.com/docs/agents-api/android.md). |

## CPU, memory, and disk shapes

| cpu | memory | disk | Price at the default disk |
| - | - | - | - |
| 2 | 4 GB | 2-12 GB | \$4.72 per month (the default) |
| 4 | 8 GB | 2-20 GB | \$9.28 per month |
| 4 | 16 GB | 2-40 GB | \$15.36 per month |
| 4 | 32 GB | 2-80 GB | \$27.52 per month |

Disk bills at \$0.08 per GB per month, included in the prices above at the default disk. Those are the default rates for the `default` [instance type](https://www.agent37.com/docs/agents-api/billing.md#default-and-performance-instances). The monthly price is the rate; the wallet is metered per minute, and only for what the instance holds: running time bills the full rate, and stopped or sleeping time bills the disk alone. Deleting an instance settles its final minutes and billing ends. With a minimum monthly spend, disk goes as low as \$0.02 per GB per month and CPU and RAM rates are negotiable: see [Volume pricing](https://www.agent37.com/docs/agents-api/billing.md#volume-pricing).

These four shapes stop at 4 vCPU. A create that asks for more cores keeps the memory it
asked for and comes back with that shape's cores, at the price above, so a request for `{ "cpu": 16, "memory": 32 }`
provisions 4 vCPU / 32 GB. The `resources` in the response is always what the instance actually has.

A [VM instance](https://www.agent37.com/docs/agents-api/vm-instances.md) takes the same four shapes, and its compute is 2.5x the default rate. A VM or `performance` instance takes 2-60 GB of disk on the 2 vCPU / 4 GB shape and 2-100 GB on every larger one, and can also be 8 vCPU / 32 GB RAM, with 24 GB of disk unless you choose another, or 8 vCPU / 64 GB RAM, with 48 GB. A VM can also be 2 vCPU / 8 GB ([prices](https://www.agent37.com/docs/agents-api/vm-instances.md#sizing-and-price)).

With `resources` omitted, `agent37-ubuntu` uses 2 vCPU / 4 GB RAM / 12 GB disk and
`agent37-android` uses 4 vCPU / 8 GB RAM / 12 GB disk. These two templates require
`"type": "vm"` and default to 12 GB disk even if you select a different CPU/RAM shape.
Other templates default to 4, 6, 12, or 24 GB disk by shape. Pass `resources.disk` to choose
another whole number within the shape's range.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.