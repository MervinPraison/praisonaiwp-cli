---
title: search-replace Command
description: Run serialization-safe database search-and-replace operations (with dry-run previews) across WordPress tables.
---

# `search-replace` Command — Search & Replace

Run serialization-safe database search-and-replace operations (with dry-run previews) across WordPress tables.

## Usage

Run `--help` to inspect all subcommands, flags, and `--server` targeting options available in your installed version:

```bash
praisonaiwp search-replace --help
```

Target a specific WordPress server defined in your PraisonAIWP configuration with `--server`:

```bash
praisonaiwp search-replace --server default --help
```

## Available Subcommands

- `run-search-replace` — Search and replace in database
- `optimize-database` — Optimize database
- `repair-database` — Repair database
- `check-database` — Check database status

## Related Guides

- [Configuration](/docs/getting-started/configuration) — configure SSH or Kubernetes WordPress servers.
- [Commands Overview](/docs/commands/index) — browse all PraisonAIWP CLI command groups.
