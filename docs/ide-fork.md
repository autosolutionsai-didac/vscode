# Auto IDE Fork Notes

This repository is a fork of Microsoft's MIT-licensed Code - OSS source. The
initial fork identity is `Auto IDE`; rename the product metadata before a public
release if the final brand changes.

## Current Fork Decisions

- Product name: `Auto IDE`
- Desktop application ID: `auto-ide`
- URL protocol: `auto-ide://`
- User data folder: `.auto-ide`
- Server data folder: `.auto-ide-server`
- GitHub fork: `https://github.com/autosolutionsai-didac/vscode`
- Upstream source: `https://github.com/microsoft/vscode`

## Distribution Boundaries

Visual Studio Code is not the same artifact as this fork. The Microsoft
distribution adds Microsoft branding, product services, Marketplace access,
telemetry endpoints, update services, and some proprietary integration pieces.
This fork should not use Microsoft Visual Studio Code trademarks or configure
the Visual Studio Marketplace as its extension gallery unless there is a
separate license granting that access.

For a public build, decide these items before shipping:

- Final product name, logo, icons, and app signing identity.
- Extension gallery strategy, such as Open VSX or a private registry.
- Update service and release channel ownership.
- Telemetry policy and endpoints, or telemetry disabled by default.
- Fork maintenance cadence for rebasing from `microsoft/vscode`.

## Local Development

Use the Node version from `.nvmrc` when possible:

```sh
npm install
npm run watch
./scripts/code.sh
```

On macOS, install Git LFS before checkout so packaged assets are materialized:

```sh
brew install git-lfs
git lfs install
```
