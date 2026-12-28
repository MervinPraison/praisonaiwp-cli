---
title: backup Command
description: Create, list, and restore WordPress database backups safely on remote servers configured in PraisonAIWP.
---

# `backup` Command — Database Backup & Restore

Create, list, and restore WordPress database backups safely on remote servers configured in PraisonAIWP.

## Usage

Run `--help` to inspect all subcommands, flags, and `--server` targeting options available in your installed version:

```bash
praisonaiwp backup --help
```

Target a specific WordPress server defined in your PraisonAIWP configuration with `--server`:

```bash
praisonaiwp backup --server default --help
```

## Available Subcommands

- `export-database` — Export WordPress database
- `import-database` — Import WordPress database
- `create-backup` — Create a timestamped database backup

## Related Guides

- [Configuration](/docs/getting-started/configuration) — configure SSH or Kubernetes WordPress servers.
- [Commands Overview](/docs/commands/index) — browse all PraisonAIWP CLI command groups.
