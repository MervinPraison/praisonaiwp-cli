---
title: theme Command
description: List, install, activate, update, and inspect WordPress themes on configured servers.
---

# `theme` Command — Theme Management

List, install, activate, update, and inspect WordPress themes on configured servers.

## Usage

Run `--help` to inspect all subcommands, flags, and `--server` targeting options available in your installed version:

```bash
praisonaiwp theme --help
```

Target a specific WordPress server defined in your PraisonAIWP configuration with `--server`:

```bash
praisonaiwp theme --server default --help
```

## Available Subcommands

- `list-themes` — List WordPress themes
- `activate-theme` — Activate a WordPress theme
- `install-theme` — Install a WordPress theme
- `delete-theme` — Delete a WordPress theme

## Related Guides

- [Configuration](/docs/getting-started/configuration) — configure SSH or Kubernetes WordPress servers.
- [Commands Overview](/docs/commands/index) — browse all PraisonAIWP CLI command groups.
