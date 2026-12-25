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

# Instances

> Create, inspect, and manage persistent sandboxes.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/instances.md and follow it.
I want my app to create and manage Agent37 sandboxes.
Write a small client for my codebase from that page and the endpoint pages it links to.
Done when a script creates an instance, runs a command in it, and deletes it.
My key is in AGENT37_API_KEY.
```

An instance is a persistent, isolated computer for code, services, or agent harnesses. Choose a template, run commands, and reach services on its ports.

> [card] [Create an instance](https://www.agent37.com/docs/agents-api/instances/create.md)
>
> Start with a copyable request.

> [card] [Run commands](https://www.agent37.com/docs/agents-api/exec.md)
>
> Execute code on your sandbox.

## Endpoints

| Method | Path | Returns |
| - | - | - |
| `POST` | [`/v1/instances`](https://www.agent37.com/docs/agents-api/instances/create) | `201` with the full instance object |
| `GET` | [`/v1/instances`](https://www.agent37.com/docs/agents-api/instances/list) | `200` `{ "data": [...] }`, newest first, each the full instance object |
| `GET` | [`/v1/instances/{id}`](https://www.agent37.com/docs/agents-api/instances/get) | `200` with the full instance object |
| `PATCH` | [`/v1/instances/{id}`](https://www.agent37.com/docs/agents-api/instances/edit) | `200` with the full instance object |
| `DELETE` | [`/v1/instances/{id}`](https://www.agent37.com/docs/agents-api/instances/delete) | `200` `{ "id": "...", "deleted": true }` |
| `POST` | [`/v1/instances/{id}/stop`](https://www.agent37.com/docs/agents-api/instances/stop) | `200` `{ id, status }` ack |
| `POST` | [`/v1/instances/{id}/start`](https://www.agent37.com/docs/agents-api/instances/start) | `200` `{ id, status }` ack |
| `POST` | [`/v1/instances/{id}/restart`](https://www.agent37.com/docs/agents-api/instances/restart) | `200` `{ id, status }` ack |
| `POST` | [`/v1/instances/{id}/update`](https://www.agent37.com/docs/agents-api/instances/update) | `200` `{ id, status, image_ref, image_digest, template_revision }` ack |
| `POST` | [`/v1/instances/{id}/resize`](https://www.agent37.com/docs/agents-api/instances/resize) | `200` `{ id, status, resources }` ack |
| `POST` | [`/v1/instances/{id}/fork`](https://www.agent37.com/docs/agents-api/instances/fork) | `201` with the new instance's full object |
| `GET` | [`/v1/instances/{id}/backups`](https://www.agent37.com/docs/agents-api/instances/list-backups) | `200` `{ "data": [...] }`, newest first, each a [backup record](https://www.agent37.com/docs/agents-api/instances/list-backups.md) |
| `POST` | [`/v1/instances/{id}/backups`](https://www.agent37.com/docs/agents-api/instances/create-backup) | `201` with the backup record |
| `POST` | [`/v1/instances/{id}/restore`](https://www.agent37.com/docs/agents-api/instances/restore) | `200` `{ id, status }` ack |

## Create an instance

See [Create an instance](https://www.agent37.com/docs/agents-api/instances/create.md).

### Shapes and pricing

See [Shapes and pricing](https://www.agent37.com/docs/agents-api/instance-sizing.md).

### Example

See [Example](https://www.agent37.com/docs/agents-api/instances/create.md).

## Environment variables

See [Environment variables](https://www.agent37.com/docs/agents-api/instance-environment.md).

## The instance object

See [The instance object](https://www.agent37.com/docs/agents-api/instances/object.md).

## List, get, delete

[List instances](https://www.agent37.com/docs/agents-api/instances/list.md), [get an instance](https://www.agent37.com/docs/agents-api/instances/get.md), or [delete an instance](https://www.agent37.com/docs/agents-api/instances/delete.md).

## Edit name, metadata, and auto-sleep

See [Edit name, metadata, and auto-sleep](https://www.agent37.com/docs/agents-api/instances/edit.md).

## Lifecycle

See [Lifecycle](https://www.agent37.com/docs/agents-api/instance-lifecycle.md).

### Stop

See [Stop](https://www.agent37.com/docs/agents-api/instances/stop.md).

### Start

See [Start](https://www.agent37.com/docs/agents-api/instances/start.md).

### Restart

See [Restart](https://www.agent37.com/docs/agents-api/instances/restart.md).

### Update

See [Update](https://www.agent37.com/docs/agents-api/instances/update.md).

### Resize

See [Resize](https://www.agent37.com/docs/agents-api/instances/resize.md).

### Boot hooks

See [Boot hooks](https://www.agent37.com/docs/agents-api/instance-lifecycle.md#boot-hooks).

## Backups

See [Backups](https://www.agent37.com/docs/agents-api/instance-backups.md).

### List backups

See [List backups](https://www.agent37.com/docs/agents-api/instances/list-backups.md).

### Back up now

See [Back up now](https://www.agent37.com/docs/agents-api/instances/create-backup.md).

### Restore

See [Restore](https://www.agent37.com/docs/agents-api/instances/restore.md).

## Fork

See [Fork](https://www.agent37.com/docs/agents-api/instances/fork.md).

## Auto-sleep

See [Auto-sleep](https://www.agent37.com/docs/agents-api/instance-auto-sleep.md).

## Statuses

See [Statuses](https://www.agent37.com/docs/agents-api/instances/object.md#statuses).

## Capacity and limit errors

See [Capacity and limit errors](https://www.agent37.com/docs/agents-api/instances/create.md#capacity-and-limit-errors).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.