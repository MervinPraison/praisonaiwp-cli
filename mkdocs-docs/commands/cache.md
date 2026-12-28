---
title: cache Command
description: Flush, inspect, and manage WordPress object and page caches via WP-CLI over SSH.
---

# `cache` Command — Cache Management

Flush, inspect, and manage WordPress object and page caches via WP-CLI over SSH.

## Usage

Run `--help` to inspect all subcommands, flags, and `--server` targeting options available in your installed version:

```bash
praisonaiwp cache --help
```

Target a specific WordPress server defined in your PraisonAIWP configuration with `--server`:

```bash
praisonaiwp cache --server default --help
```

## Available Subcommands

- `flush-cache` — Flush WordPress cache
- `add-cache` — Add item to cache
- `get-cache` — Get item from cache
- `delete-cache` — Delete item from cache
- `list-cache` — List cache items

## Related Guides

- [Configuration](/docs/getting-started/configuration) — configure SSH or Kubernetes WordPress servers.
- [Commands Overview](/docs/commands/index) — browse all PraisonAIWP CLI command groups.
