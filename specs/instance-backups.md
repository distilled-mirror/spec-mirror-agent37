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

# Backups

> Understand backup retention and restore an instance's data.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/instance-backups.md and follow it.
I want a restore point for my instance.
Ask me which instance. Take a backup now.
Done when the backup is in its list of backups and you tell me how to restore it.
My key is in AGENT37_API_KEY.
```

Every instance's data (`/home/node`) is backed up nightly into seven rotating slots, so the last seven nights are available as restore points. You can also take a backup on demand, into a separate slot that only your next on-demand backup replaces. A new instance gets its first nightly backup after its first day, so take one on demand if you need a restore point before then. Backups and restores are free. To turn off automatic backups for your account, email [support@agent37.com](mailto:support@agent37.com): nothing is then copied unless you ask, and a deleted instance's backups are erased within an hour.

> [card] [Create a backup](https://www.agent37.com/docs/agents-api/instances/create-backup.md)
>
> Save a restore point now.

> [card] [List backups](https://www.agent37.com/docs/agents-api/instances/list-backups.md)
>
> Find available restore points.

> [card] [Restore a backup](https://www.agent37.com/docs/agents-api/instances/restore.md)
>
> Roll an instance back in place.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.