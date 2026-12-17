# Knettermans Umbrel App Store

This repository is the official Knettermans Umbrel app store.

## Apps

- **Knettermans Knots** (`knettermans-knots`) — a standalone BLAKE2b Knots node.
- **Knettermans Datum** (`knettermans-datum`) — a standalone DATUM Gateway for Sia-style BLAKE2b ASIC miners. It connects to Knettermans Knots.
- **Knatum** (`knettermans-knatum`) — a self-contained package that includes its own Knots node, DATUM Gateway, Tor, I2P, dashboard and wallet workspace.

Knatum does not require the separate Knettermans Knots or Knettermans Datum apps. Its node, gateway and supporting services run inside the Knatum app with their own data directories. Users can install Knatum alone for the complete integrated package, or install the standalone apps individually.

## Images and automated builds

All Knettermans application images are built and published to GitHub Container Registry under `ghcr.io/knettermangh` by [the GitHub Actions workflow](.github/workflows/knatum-build.yml).

The workflow independently builds and publishes:

| Image | Used by | Version source |
|---|---|---|
| `ghcr.io/knettermangh/knettermans-knots` | Standalone Knettermans Knots | `knettermans-knots/umbrel-app.yml` |
| `ghcr.io/knettermangh/knettermans-datum` | Standalone Datum and Knatum's internal Datum service | `knettermans-datum/umbrel-app.yml` |
| `ghcr.io/knettermangh/knatum-knots` | Knatum's internal Knots node | `knettermans-knatum/umbrel-app.yml` |
| `ghcr.io/knettermangh/knatum` | Knatum dashboard and wallet workspace | `knettermans-knatum/umbrel-app.yml` |

Images are built for `linux/amd64` and `linux/arm64`. Each release tag is checked against the matching app manifest and Compose reference. The builds use pinned upstream source revisions where applicable; upstream source repositories remain build inputs, while all Knettermans images are published from this repository's workflow.

A successful CI run verifies the automated checks and image builds. It does not replace installation and live-node testing on Umbrel hardware.

## Install the store

Add this repository as a community app store in Umbrel:

```
https://github.com/knettermangh/umbrel
```

## Knatum wallet safety

The browser wallet accepts a BIP84 account xpub and master fingerprint; it does not request a mnemonic, passphrase, xprv or private key. Keep the Android signer air-gapped for real funds. The web workspace has not undergone an independent security audit.

## Validation

The workflow validates the app-store manifests, Compose service topology, startup hooks, shell syntax, server-side security tests, browser-wallet build and published multi-architecture images.
