---
title: user Command
description: List, create, update roles, and manage WordPress user accounts over SSH or Kubernetes.
---

# `user` Command — User Management

List, create, update roles, and manage WordPress user accounts over SSH or Kubernetes.

## Usage

Run `--help` to inspect all subcommands, flags, and `--server` targeting options available in your installed version:

```bash
praisonaiwp user --help
```

Target a specific WordPress server defined in your PraisonAIWP configuration with `--server`:

```bash
praisonaiwp user --server default --help
```

## Available Subcommands

- `list-users` — List WordPress users
- `get-user` — Get user details
- `create-user` — Create a new user
- `update-user` — Update user
- `delete-user` — Delete user

## Related Guides

- [Configuration](/docs/getting-started/configuration) — configure SSH or Kubernetes WordPress servers.
- [Commands Overview](/docs/commands/index) — browse all PraisonAIWP CLI command groups.
