---
title: option Command
description: Read, update, list, and delete WordPress `wp_options` entries safely via WP-CLI over SSH.
---

# `option` Command — Options Management

Read, update, list, and delete WordPress `wp_options` entries safely via WP-CLI over SSH.

## Usage

Run `--help` to inspect all subcommands, flags, and `--server` targeting options available in your installed version:

```bash
praisonaiwp option --help
```

Target a specific WordPress server defined in your PraisonAIWP configuration with `--server`:

```bash
praisonaiwp option --server default --help
```

## Available Subcommands

- `get-option` — Get WordPress option value
- `set-option` — Set WordPress option value
- `delete-option` — Delete WordPress option

## Related Guides

- [Configuration](/docs/getting-started/configuration) — configure SSH or Kubernetes WordPress servers.
- [Commands Overview](/docs/commands/index) — browse all PraisonAIWP CLI command groups.
