---
title: Privacy
description: Privacy policy for the Forgit CLI.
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
slug: privacy
---

## Privacy Statement for Forgit-Cli

Forgit is an open-source command-line tool, licensed under Apache 2.0, so anyone can audit its code. It runs locally on your machine and lets you work across Git forges from your terminal. The publisher does not operate any backend servers, proxy services, or telemetry endpoints, and Forgit collects no telemetry, analytics, or crash reports.

## 1. Data accessed, transmitted, and services contacted

Forgit communicates directly with the Git forges configured on your machine through the configuration file:

- **GitHub**
- **GitLab**
- **Forgejo / Codeberg**
- **SourceHut**
- **Bitbucket**

When you run commands that talk to a Git forge, Forgit is in no way responsible for monitoring those requests.

Forgit reads tokens from your configuration file, from `FORGIT_*` environment variables, or from a command you configure (for example, a password manager CLI). Tokens are held in memory only while a command runs and are sent only to the forge they belong to. Forgit does not write them to output, logs, or cache files.

All authentication tokens, API keys, and credentials are stored locally on the user's machine. API endpoints are accessed directly through the tool itself, with no data passing through our servers. No telemetry, proxy, or cloud services are used.

## 2. Public License Data (`forgit license`)

When running `forgit license` or `forgit license search`, Forgit fetches public license files from `https://raw.githubusercontent.com/spdx/license-list-data/main/`. No authentication tokens, account identifiers, or repository data are included in these requests. Template values (`--year` and `--holder`) are substituted locally only.

## Contact

If you have questions or privacy concerns regarding Forgit, please open an issue at [github.com/Pratyay360/forgit/issues](https://github.com/Pratyay360/forgit/issues) or contact the publisher [through the form](https://app.youform.com/forms/8kgi7jvm).

*This privacy policy may be updated from time to time.*
