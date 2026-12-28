<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.png">
  <img src="docs/logo.webp" alt="DropYourFiles" width="460">
</picture>

**Private file transfer between your own devices, hosted on your own GitHub account.**

[![Tests](../../actions/workflows/test.yml/badge.svg)](../../actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-0b5c6b)](LICENSE)
![Dependencies: none to install](https://img.shields.io/badge/dependencies-none_to_install-0b5c6b)

[Live demo](https://kvsp7.github.io/dropyourfiles/?demo=1) · [Get started](https://kvsp7.github.io/dropyourfiles/) · [Documentation](docs/DOCUMENTATION.md) · [Security](SECURITY.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screens-dark.webp">
  <img src="docs/screens-light.webp" alt="Choosing files on a phone and downloading them on a computer" width="860">
</picture>

</div>

## Overview

DropYourFiles is a static web app that moves files between your devices through a private GitHub
repository. It runs entirely in the browser and is served by GitHub Pages, so there is no server to
maintain and no service involved other than GitHub.

## Features

| | |
|---|---|
| **Transfer** | Files, folders, images and text, up to 500 MiB per file, with pause, resume and cancel |
| **Preview and edit** | Images, PDF, video, audio and text in the browser; text files can be edited in place |
| **Unlock** | A six-word passphrase, or a passkey with fingerprint, face or PIN |
| **Recovery** | A recovery code restores access without creating a new token |
| **Encryption** | Optional AES-256-GCM encryption of files and file names before upload |
| **Devices** | Desktop and mobile, light and dark mode |

## Getting started

**Requirements:** a GitHub account with two-factor authentication, and a current desktop or mobile browser.

Open the **[setup guide](https://kvsp7.github.io/dropyourfiles/)**. It links to the right GitHub page for each step:

1. Fork this repository.
2. Enable GitHub Pages in the fork.
3. Open your page and complete the setup.

For manual installation, see the [documentation](docs/DOCUMENTATION.md#set-it-up-from-zero).

## How it works

```mermaid
flowchart LR
  A["Public repository<br>web app and locked token"] -->|GitHub Pages| B["Your browser<br>unlocks the token in memory"]
  B <-->|GitHub API| C["Private repository<br>your files"]
```

A fine-grained GitHub token, limited to the private repository, is encrypted with a key derived from your
passphrase (Argon2id) or passkey (WebAuthn PRF). Only the encrypted token is stored. It is decrypted in
memory when you unlock the page, and discarded when the page locks.

## Security

- The project is new and has not been independently audited.
- It is a transfer tool, not a backup. Keep the original until you have downloaded the file.
- Without file encryption, GitHub can read the files in your private repository.
- It is not intended for passwords, identity documents or an employer's data.

The full threat model, and how to report a vulnerability, are in [SECURITY.md](SECURITY.md).

## Documentation

| Topic | Links |
|---|---|
| Installation and daily use | [Set it up](docs/DOCUMENTATION.md#set-it-up-from-zero) · [Use it](docs/DOCUMENTATION.md#using-it-every-day) |
| Common questions | [FAQ](docs/DOCUMENTATION.md#frequently-asked-questions) · [Troubleshooting](docs/DOCUMENTATION.md#troubleshooting) |
| Internals | [Architecture](docs/DOCUMENTATION.md#how-it-works) · [Code guide](docs/DOCUMENTATION.md#code-guide) |

## Development

The app is plain JavaScript with no framework and no build step.

```sh
node dev/server.mjs        # serve locally
node dev/unit.mjs          # unit tests
node dev/e2e.mjs           # browser tests (requires Playwright and OpenSSL)
node dev/make-hashes.mjs   # update SHA256SUMS after changing a site file
```

Bug reports and pull requests are welcome.

## License

Released under the [MIT License](LICENSE). Bundled third-party files are listed in the
[documentation](docs/DOCUMENTATION.md#outside-files-and-licence).
