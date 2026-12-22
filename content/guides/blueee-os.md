---
title: 'BlueeeOS: An Introduction to Building Your Own Operating System'
description: >-
  Get introduced to BlueeeOS and the process of building your own operating
  system, from generating custom bootc images and ISOs to sharing them.
date: '2026-12-05T18:35:18Z'
draft: false
keywords:
  - os
  - bootc
  - ostree
  - operating system
tags:
  - linux
  - blue-build
  - ci/cd
  - iso
  - image
isCJKLanguage: false
headless: false
slug: blueee-os
preview: >-
  https://raw.githack.com/Pratyay360/pratyay360.github.io/main/static/images/Gemini_Generated_Image_5f3d5f91f96cf832.webp
---
Containerizing applications is increasingly common. So why not containerize the operating system too? That question leads to a very different way of building and running systems. If you have explored cloud-native technology, you may already have met bootc and ostree.

## What is bootc?

Bootc enables a radically different way of interacting with computers. Rather than starting containers on top of a host, you boot directly into a container. The system is immutable: the root directory (`/`) cannot be modified in place. That sounds restrictive, but it brings real advantages for security, consistency, and reliability.

## Why run an immutable, containerized OS?

Compared with a conventional OS, a bootc system has very few avenues for things to go wrong. You can still break it, but there is no need to panic: your system behaves as though it were under version control.

- **Easy updates.** Updates are fetched and unpacked from the update source while you keep using the system, then applied in the background. An update either succeeds completely or is fully undone. There is no partial success.
- **Simple rollback.** If an update, or a regression it introduces, turns out to be unsuitable, reboot to return to the last good version. Full system operation resumes instantly.
- **Excellent tooling.** bootc has strong supporting tools and examples. One of them is BlueBuild, which has an impressive community. Your OS is treated like a container, so it can be tailored, built, and shared through a normal container registry.

## Producing and sharing your own ISOs

Creating a container image is relatively simple. Using it on bare metal is the harder part: container images cannot be deployed directly to a fresh system.

One approach is to deploy a base OS such as Fedora CoreOS and rebase it onto your bespoke image. But why go to the effort of devising recipes to adapt a base OS when you can build a brand-new, pristine system from source?

With BlueBuild you can even build ISOs yourself (`bluebuild generate-iso`). The local resources required are intensive, though, so it makes sense to run the job on GitHub Actions. There is a catch: GitHub Actions only allows artifacts of up to 2 GB to be shared, and OS ISOs often greatly exceed that.



![Maximum GitHub Actions artifact size](https://raw.githack.com/Pratyay360/pratyay360.github.io/main/static/images/image.webp "Maximum GitHub Actions artifact size")

Indeed, the ISOs produced in this project average 5–6 GB, far too large to share through standard GitHub Actions artifacts.

![Example ISO size](https://raw.githack.com/Pratyay360/pratyay360.github.io/main/static/images/image-af15d4.webp "Example ISO size")

### Sharing large files with GoFile.io

Object stores such as AWS S3 are one option, but data transfer in and out can become expensive quickly. Paying extra for a personal project is neither cost-effective nor advisable. Services such as [GoFile.io](https://gofile.io) offer an outstanding "set it and forget it" option for sharing large files efficiently.

![GoFile file management](https://raw.githack.com/Pratyay360/pratyay360.github.io/main/static/images/image-800884.webp "GoFile file management")

![Latest GoFile upload](https://raw.githack.com/Pratyay360/pratyay360.github.io/main/static/images/image-e458b3.webp "Latest GoFile upload")

Please be kind to GitHub Actions runners: ISO production is resource intensive.

![GitHub Actions workflow run](https://raw.githack.com/Pratyay360/pratyay360.github.io/main/static/images/image-4c64a4.webp "GitHub Actions workflow run")

![Monthly cost](https://raw.githack.com/Pratyay360/pratyay360.github.io/main/static/images/image-deb720.webp "Monthly cost")

The GitHub repository used to produce these ISOs is [Pratyay360/blueee-os](https://github.com/Pratyay360/blueee-os).

## Requirements

This assumes you already have a CI pipeline producing bootc container images (based on the BlueBuild workshop). The document continues from the point where image production works.

Popular upstream base image registries:


| Distribution  | Base image registry    |
| :------------- | :---------------------- |
| Fedora        | fedora-ostree-desktops |
| AlmaLinux     | almalinuxorg           |
| CentOS Stream | centos-bootc           |
| RHEL          | rhel-bootc             |


## Configuring GoFile

1. Register for an account on [gofile.io](https://gofile.io).
2. Open your account settings and create an API key.
3. Add the API key to your GitHub repository secrets as `GOFILE_TOKEN`.
4. Optionally, add your account ID as `GOFILE_ACCOUNT_ID` too.

![Overview of GoFile storage](https://raw.githack.com/Pratyay360/pratyay360.github.io/main/static/images/image-2b0c53.webp "Overview of GoFile storage")



![Adding secrets to GitHub](https://raw.githack.com/Pratyay360/pratyay360.github.io/main/static/images/image-ab0c93.webp "Adding secrets to GitHub")

## Automation scripts

The workflow uses a set of Bash scripts kept in `.github/scripts/`, which keeps the GitHub Actions file uncluttered and easy to manage.

```bash
.github/scripts/
├── common.sh
├── extract-image-name.sh
├── generate-iso.sh
├── install-toolchain.sh
├── upload.sh
├── view-upload.sh
└── write-job-summary.sh
```

### common.sh

```bash
#!/usr/bin/env bash
set -euo pipefail
log() { printf '%s\n' "$1"; }
warn() { printf '::warning::%s\n' "$1"; }
error() { printf '::error::%s\n' "$1" >&2; }
die() {
    error "$1"
    exit 1
}
require_env() {
    local name
    for name in "$@"; do
        [[ -n "${!name:-}" ]] || die "Missing required environment variable: $name"
    done
}
github_output() {
    if [[ -n "${GITHUB_OUTPUT:-}" ]]; then
        printf '%s\n' "$1" >> "$GITHUB_OUTPUT"
    else
        log "[output] $1"
    fi
}
step_summary() {
    if [[ -n "${GITHUB_STEP_SUMMARY:-}" ]]; then
        printf '%s\n' "$1" >> "$GITHUB_STEP_SUMMARY"
    else
        log "$1"
    fi
}
```

### `install-toolchain.sh`

Installs the relevant software and the BlueBuild CLI onto a GitHub Actions runner.

```bash
#!/usr/bin/env bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPT_DIR/common.sh"
log "Ensuring base dependencies are installed..."
sudo apt-get update
sudo apt-get install -y podman jq curl python3
log "Installing BlueBuild CLI..."
curl -fsSL https://raw.githubusercontent.com/blue-build/cli/main/install.sh | sh
log "Toolchain installation complete."
```

### extract-image-name.sh

Extracts a short image name from a complete image identifier.

```bash
#!/usr/bin/env bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPT_DIR/common.sh"
require_env IMAGE
BASENAME="${IMAGE##/}"
NAME="${BASENAME%:}"
[[ -n "$NAME" ]] || die "Could not derive a name from IMAGE=$IMAGE"
log "Image: $IMAGE -> name: $NAME"
github_output "name=$NAME"
```

### generate-iso.sh

Produces an ISO for a published container image, with standardized output.

{% raw %}

```bash
#!/usr/bin/env bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPT_DIR/common.sh"
require_env IMAGE NAME
OUTPUT_DIR="${OUTPUT_DIR:-$(pwd)/output}"
mkdir -p "$OUTPUT_DIR"
OUTPUT_DIR="$(cd "$OUTPUT_DIR" && pwd)"
ISO_PATH="$OUTPUT_DIR/${NAME}.iso"
log "Generating ISO: image=$IMAGE name=$NAME output=$OUTPUT_DIR"
for tag in latest v1.4.0; do
    if ! podman pull "ghcr.io/jasonn3/build-container-installer:${tag}"; then
        warn "Warm-up pull of ${tag} failed; continuing."
    fi
done
if ! bluebuild generate-iso --iso-name "${NAME}.iso" --output-dir "$OUTPUT_DIR" image "$IMAGE"; then
    warn "bluebuild generate-iso failed; retrying once with VERSION=42 (lorax fallback)."
    VERSION=42 bluebuild generate-iso --iso-name "${NAME}.iso" --output-dir "$OUTPUT_DIR" image "$IMAGE"
fi
if [[ ! -f "$ISO_PATH" ]]; then
    mapfile -t candidates < <(find "$OUTPUT_DIR" -maxdepth 3 -type f -name '*.iso' | sort)
    if [[ ${#candidates[@]} -gt 0 ]]; then
        log "Expected $ISO_PATH; promoting ${candidates[0]} instead."
        cp -v "${candidates[0]}" "$ISO_PATH"
    fi
fi
[[ -f "$ISO_PATH" ]] || die "ISO not found at $ISO_PATH"
ls -lh "$ISO_PATH"
github_output "iso-output-path=$ISO_PATH"
```

{% endraw %}

### upload.sh

Uploads the ISO to GoFile and generates both a download link and a QR code link.

```bash
#!/usr/bin/env bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPT_DIR/common.sh"
require_env FILE NAME IMAGE
[[ -f "$FILE" ]] || die "ISO file not found: $FILE"

response_url() {
    local url
    url="$(printf '%s' "$1" | jq -r '.data.downloadPage // .data.directLink // empty' 2>/dev/null || true)"
    if [[ -n "$url" && "$url" != "null" ]]; then
        printf '%s' "$url"
    fi
    return 0
}

TOKEN="${GOFILE_TOKEN:-${TOKEN:-}}"
log "Uploading $FILE ($(du -h "$FILE" | cut -f1)) to GoFile..."
RESPONSE=""
if [[ -n "$TOKEN" ]]; then
    RESPONSE="$(curl -sS --fail-with-body -X POST -F "file=@$FILE" -F "token=$TOKEN" \
        https://upload.gofile.io/uploadFile 2>&1)" || RESPONSE=""
    if [[ -z "$(response_url "$RESPONSE")" ]]; then
        RESPONSE="$(curl -sS --fail-with-body -X POST -F "file=@$FILE" \
            -H "Authorization: Bearer $TOKEN" https://upload.gofile.io/uploadFile 2>&1)" || RESPONSE=""
    fi
fi
if [[ -z "$(response_url "$RESPONSE")" ]]; then
    RESPONSE="$(curl -sS --fail-with-body -X POST -F "file=@$FILE" \
        https://upload.gofile.io/uploadFile 2>&1)" || RESPONSE=""
fi
log "GoFile response: $RESPONSE"
URL="$(response_url "$RESPONSE")"
[[ -n "$URL" ]] || die "Could not parse a download URL from the GoFile response."
QR_DATA="$(python3 -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1], safe=""))' "$URL")"
QRCODE="https://api.qrserver.com/v1/create-qr-code/?size=256x256&data=${QR_DATA}"
github_output "url=$URL"
github_output "qrcode=$QRCODE"
log "GoFile URL: $URL"
log "GoFile QR:  $QRCODE"
```

### view-upload.sh and write-job-summary.sh

These scripts present the results, so the outcome is easy to read in both the GitHub Actions log and the job summary page.

```bash
# view-upload.sh
#!/usr/bin/env bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPT_DIR/common.sh"
require_env ISO_FILE URL QRCODE
log "=========================================================="
log "✅ ISO Build & Upload Complete!"
log "----------------------------------------------------------"
log "📦 File:     $ISO_FILE"
log "🔗 Download: $URL"
log "📱 QR Code:  $QRCODE"
log "=========================================================="
```

```bash
# write-job-summary.sh
#!/usr/bin/env bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPT_DIR/common.sh"
require_env NAME IMAGE URL QRCODE
step_summary "### ✅ ISO Build Successful: \`${NAME}\`"
step_summary "- Source Image: \`${IMAGE}\`"
step_summary "- Download URL: [Click here to download ISO](${URL})"
step_summary "- QR Code for Quick Access:"
step_summary "![QR Code](${QRCODE})"
step_summary ""
step_summary "---"
```

## GitHub Actions workflow

The workflow itself lives in `iso-action.yaml`. It runs when the primary BlueBuild workflow completes, builds ISOs for a matrix of images, and shares them.

{% raw %}

```yaml
name: Build ISO and Upload
on:
  workflow_run:
    workflows: ["bluebuild"]
    types:
      - completed
  workflow_dispatch:
concurrency:
  group: iso-build-${{ github.ref || github.run_id }}
  cancel-in-progress: false
env:
  BLUEBUILD_VERSION: "0.9.42"
jobs:
  iso:
    name: Build ISO
    runs-on: ubuntu-latest
    permissions:
      contents: write
      packages: write
    strategy:
      fail-fast: false
      matrix:
        images:
          - quay.io/pratyay360/catchy-kinoite:latest
          - quay.io/pratyay360/catchy-silverblue:latest
          - quay.io/pratyay360/catchy-sway:44
          - quay.io/pratyay360/catchy-cosmic:latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@main
      - name: Install toolchain
        run: ./.github/scripts/install-toolchain.sh
      - name: Extract image name
        id: recipe
        env:
          IMAGE: ${{ matrix.images }}
        run: ./.github/scripts/extract-image-name.sh
      - name: Generate ISO from published image
        id: generate-iso
        env:
          IMAGE: ${{ matrix.images }}
          NAME: ${{ steps.recipe.outputs.name }}
        run: ./.github/scripts/generate-iso.sh
      - name: Upload ISO to GoFile
        id: gofile
        env:
          FILE: ${{ steps.generate-iso.outputs.iso-output-path }}
          IMAGE: ${{ matrix.images }}
          NAME: ${{ steps.recipe.outputs.name }}
          GOFILE_TOKEN: ${{ secrets.GOFILE_TOKEN }}
        run: ./.github/scripts/upload.sh
      - name: View URL and QR Code
        if: always()
        env:
          ISO_FILE: ${{ steps.generate-iso.outputs.iso-output-path }}
          URL: ${{ steps.gofile.outputs.url }}
          QRCODE: ${{ steps.gofile.outputs.qrcode }}
        run: ./.github/scripts/view-upload.sh
      - name: Add job step summary
        if: always()
        env:
          NAME: ${{ steps.recipe.outputs.name }}
          IMAGE: ${{ matrix.images }}
          URL: ${{ steps.gofile.outputs.url }}
          QRCODE: ${{ steps.gofile.outputs.qrcode }}
        run: ./.github/scripts/write-job-summary.sh
```

{% endraw %}

## The result

After the workflow runs, your GitHub Actions summary page is neatly laid out, with a QR code for effortless sharing to a phone.

![QR codes for ISO](https://raw.githack.com/Pratyay360/pratyay360.github.io/main/static/images/image-256f44.webp "QR codes for ISO")
