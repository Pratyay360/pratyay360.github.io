---
title: Configure Secrets for Forgit
description: Learn how to securely configure secrets for Forgit, ensuring your tokens are safe and easily managed without exposing sensitive information.
date: 2026-11-26T06:36:30Z
updated: 2026-12-02T00:00:00Z
draft: false
slug: configure-forgit-secrets
tags:
  - cli
  - forgit
  - go
  - open-source
  - git
  - github
  - gitlab
  - gitea
  - forgejo
---

Forgit needs a token for every forge it talks to. The tokens live in `$HOME/.config/forgit/config.toml`, and how you put them there decides how much damage a leaked config file can do.

The key detail: **token values are executed as shell commands**. That means you never have to paste a secret into the file yourself.

## Read Tokens from the Environment

```toml
[github]
token = "echo $GITHUB_PAT"
```

The token is expanded when Forgit runs, so the config file stays safe to commit or share. Export the variable in your shell profile or let a secret manager inject it.

## Pull Tokens from a Password Manager

Any CLI that prints a secret to stdout works.

With [rbw](https://github.com/doy/rbw) (Bitwarden-compatible):

```toml
[github]
token = "rbw get GITHUB_PAT"
```

With [Doppler](https://www.doppler.com/):

```toml
[[instance]]
name = "disroot"
type = "forgejo"
url = "https://git.disroot.org"
token = "doppler secrets --json --project test | jq '.DISROOT_PAT.computed'"
```

With [pass](https://www.passwordstore.org/):

```toml
[gitlab]
url = "https://gitlab.com"
token = "pass show work/gitlab-pat"
```

## Raw tokens

Writing the token directly is supported, but treat the config file as a secret from then on:

```toml
[github]
token = "ghp_1234567890123456789012345678901234567890"
```

If you go this route:

- Restrict permissions: `chmod 600 $HOME/.config/forgit/config.toml`.
- Keep the file out of version control.
- Consider encrypting it with [sops](https://getsops.io/) or keeping it in [pass](https://www.passwordstore.org/).

## Revoking a token

If a token leaks, revoke it at the forge first (GitHub, GitLab, Codeberg, Bitbucket, or SourceHut settings), then replace it in your config or secret store. See the [Forgit privacy page](/guides/forgit/privacy) for how tokens are handled at runtime.

## Related

- [Configure Forgit](/guides/forgit/configure-forgit) — the full config file reference, including custom instances
- [Forgit default behaviour](/guides/forgit/default-behaviour) — how `--instance` picks a forge
