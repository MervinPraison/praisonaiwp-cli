---
title: core Command
description: Check WordPress core version, verify checksums, and manage core updates across configured servers.
---

# `core` Command — WordPress Core Management

Check WordPress core version, verify checksums, and manage core updates across configured servers.

## Usage

Run `--help` to inspect all subcommands, flags, and `--server` targeting options available in your installed version:

```bash
praisonaiwp core --help
```

Target a specific WordPress server defined in your PraisonAIWP configuration with `--server`:

```bash
praisonaiwp core --server default --help
```

## Available Subcommands

- `get-core-version` — Get WordPress core version
- `update-core` — Update WordPress core
- `download-core` — Download WordPress core
- `install-core` — Install WordPress core
- `verify-core` — Verify WordPress core files
- `check-core-update` — Check for WordPress core updates

## Related Guides

- [Configuration](/docs/getting-started/configuration) — configure SSH or Kubernetes WordPress servers.
- [Commands Overview](/docs/commands/index) — browse all PraisonAIWP CLI command groups.
