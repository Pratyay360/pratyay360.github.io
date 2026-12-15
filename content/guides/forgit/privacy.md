---
title: Privacy
description: Privacy policy for forgit cli
date: '2026-12-15T09:02:40Z'
draft: false
keywords:
  - privacy
  - policy
  - forgit
tags:
  - forgit
  - privacy
  - policy
isCJKLanguage: false
headless: false
---
### Privacy Statement for forgit-cli

Forgit is an open source cli tool that runs on the user’s machine allowing users to work across multiple Git forges directly from the terminal. The publisher does not operate any backend servers, proxy services, or telemetry endpoints for the forgit cli.

#### 1. Data Accessed, Transmitted, and Services Contacted

Communicates directly with the Git forge configured in the user's machine, through the configuration file.

- **GitHub**
- **Gitlab**
- **Forgejo / codeberg**
- **Sourcehut**
- **Bitbucket**

When you execute commands that communicates with a Git forge directly.

- **Account &amp; Authentication Data:** Your configured API token, personal access token, or OAuth token; for Bitbucket Basic authentication, your configured Atlassian account email/username and workspace slug; and for SourceHut, your authenticated username resolved from your token.
- **Repository &amp; Project Metadata:** Repository names, owner/organization namespaces, descriptions, public/private visibility flags, web URLs, and project/board names.
- **Issues &amp; Tickets:** Issue numbers, titles, descriptions/bodies, states, labels, assignees, authors, timestamps, comments, and URLs.
- **Pull Requests, Merge Requests &amp; Patchsets:** PR/MR/patchset numbers, titles, descriptions/bodies, states, draft/merged status, authors, labels, branch names, commit SHAs, diffs/patches, comments, merge options, and URLs.
- **CI/CD Workflows &amp; Runs:** Workflow names, IDs, states, and URLs; CI run/pipeline/build IDs, names, statuses, branches, and URLs.
- **GitHub Gists (`forgit gist create`):** User-supplied gist descriptions, visibility (`public` or `private`), filenames, and file contents.

### Public SPDX License Data (`forgit license`)

When running `forgit license` or `forgit license search`, `forgit` fetches public SPDX license metadata and license text files over HTTPS from `https://raw.githubusercontent.com/spdx/license-list-data/main/`. No authentication tokens, account identifiers, or repository data are included in these requests. Template values (`--year` and `--holder`) are substituted locally only.

### Local Repository &amp; Browser Actions

- `forgit git` and `forgit pr checkout` inspect local Jujutsu (`jj`) / Git repositories by invoking the local `jj` CLI on your machine.
- `forgit browse` opens the selected repository, issue, or pull request URL in your local default web browser (`open`, `xdg-open`, or `rundll32`).

---

## 2. Storage and Protection of Authentication Tokens and Configuration

- **Configuration File:** `forgit` reads configuration from the path specified by `--config`, the `FORGIT_CONFIG` environment variable, or the default path `~/.config/forgit/config.toml`. `forgit` never creates or modifies `config.toml` automatically.
- **Environment Variables:** Credentials and instance URLs may also be supplied via `FORGIT_*` environment variables (such as `FORGIT_GITHUB_TOKEN`, `FORGIT_GITLAB_TOKEN`, `FORGIT_FORGEJO_TOKEN`, `FORGIT_SOURCEHUT_TOKEN`, and `FORGIT_BITBUCKET_TOKEN`). Environment values are read into process memory only for the lifetime of the command.
- **Dynamic Command-Based Token Resolution:** Instead of storing plaintext tokens in `config.toml`, you can configure a token field as a shell command (for example, invoking a local password manager or keyring CLI). `forgit` executes the command locally via `/bin/sh -c` and holds the resolved token only in process memory during execution.
- **In-Transit Protection &amp; Logging:** Credentials are transmitted only in standard HTTP authorization headers over HTTPS to the corresponding configured forge API endpoints. `forgit` does not write tokens to stdout, stderr, log files, or cache files.
- **Local File Protection:** If you store static tokens in `config.toml`, you are responsible for protecting that file with restrictive filesystem permissions (e.g., `chmod 600 ~/.config/forgit/config.toml` on Unix-like systems or appropriate NTFS ACLs on Windows).

---

## 3. Telemetry and Analytics

`forgit` collects **no telemetry, analytics, usage metrics, crash reports, or diagnostics**. Nothing is sent to the publisher or any third-party analytics provider.

---

## 4. Retention, Deletion, and User Control

- **No Publisher Storage:** Because `forgit` runs strictly locally and talks directly to your configured forges, the publisher retains no user data. Forge API responses are held in memory only while the command runs (or while the `forgit browse` TUI is open) and are discarded on exit.
- **Local Files &amp; Cache:**
  - Your configuration file (`~/.config/forgit/config.toml` or custom path) remains on your disk solely under your control until you edit or delete it.
  - When `forgit license` is used, `forgit` caches the public SPDX license ID list locally at `<UserCacheDir>/forgit/spdx-ids.json` (falling back to `~/.cache/forgit/spdx-ids.json`) for up to 7 days. This cache contains only public SPDX license identifiers and no personal or account data.
  - Files explicitly generated by you (such as `forgit license -o LICENSE`) remain wherever you choose to save them.
- **User Control, Revocation, and Deletion:**
  - You control which forges, instances, and token scopes `forgit` can access.
  - You can stop all access at any time by deleting your `config.toml` file, unsetting `FORGIT_*` environment variables, or revoking/rotating access tokens in your forge account settings.
  - Removing the `forgit` binary uninstalls the application; to remove remaining local files, delete `~/.config/forgit/` and the `forgit` cache directory.
- **Third-Party Forge Policies:** Data accessed from or submitted to GitHub, GitLab, Forgejo/Codeberg, SourceHut, Bitbucket, or any self-hosted forge instance is subject to that service provider's or instance operator's own privacy, retention, and deletion policies.

---

## 5. Contact

If you have questions or privacy concerns regarding `forgit`, please open an issue at [https://github.com/Pratyay360/forgit/issues](https://github.com/Pratyay360/forgit/issues) or contact the publisher at [form](https://app.youform.com/forms/8kgi7jvm)
