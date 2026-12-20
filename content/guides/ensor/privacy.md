---
title: Privacy
description: Privacy policy for ensor, the secret detection and redaction CLI.
date: '2026-12-15T10:09:16Z'
draft: false
keywords:
  - privacy
  - policy
  - ensor
tags:
  - privacy
  - policy
  - ensor
isCJKLanguage: false
headless: false
---

ensor is an open-source secret detection and redaction tool that runs locally on your machine.

## What ensor handles

- It reads the project files you point it at, skipping `.env*`, `.git/*`, `node_modules/`, and `vendor/` by default.
- Detected secrets are redacted in place and written to a local `.env` file (or the format you choose).
- Your code and secrets stay in your working directory; nothing is uploaded to a service operated by this project.

## What you should do

- Keep generated `.env` files out of version control; add them to `.gitignore`.
- Review redactions before committing, and rotate any secret that was ever committed.
- See the [ensor guide](/guides/ensor/ensor/) for the full list of commands and options.

## Contact

Questions or concerns? Open an issue at [github.com/Pratyay360/ensor/issues](https://github.com/Pratyay360/ensor/issues) or use the [contact form](https://app.youform.com/forms/8kgi7jvm).
