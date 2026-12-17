# Release and validation status

## Store

- Repository: https://github.com/knettermangh/umbrel
- Store ID: `knettermans`
- App directories: `knettermans-knots`, `knettermans-datum`, and `knettermans-knatum`.

## Application architecture

- **Knettermans Knots** is the standalone BLAKE2b node.
- **Knettermans Datum** is the standalone DATUM Gateway and depends on Knettermans Knots.
- **Knatum** is a self-contained app. It runs its own Knots node, DATUM Gateway, Tor, I2P, dashboard and wallet workspace. It does not depend on either standalone app.

## Image publishing

The GitHub Actions workflow builds and publishes four multi-architecture images to `ghcr.io/knettermangh`:

- `knettermans-knots` — standalone node.
- `knettermans-datum` — standalone gateway and Knatum's internal gateway.
- `knatum-knots` — Knatum's internal node.
- `knatum` — Knatum dashboard and wallet workspace.

Each image release tag is checked against its app manifest and Compose reference. Knots and DATUM upstream source revisions are pinned in the repository. The GHCR packages must be public for Umbrel installations to pull them without registry credentials.

## Validation scope

CI validates manifests, Compose service topology, image tags, startup hooks, shell syntax, Python security tests, the browser-wallet bundle, and image publication for `linux/amd64` and `linux/arm64`.

A successful CI run does not replace live installation testing on Umbrel. Before treating a release as production-verified, test:

- Fresh installation and update of all three apps.
- Knatum's bundled Knots, DATUM, Tor and I2P startup.
- Knots RPC connectivity and chain synchronization.
- Datum dashboard configuration persistence and miner Stratum connectivity.
- Watch-only wallet scanning and transaction preparation.
- Android offline-signer PSBT round trip and regtest broadcast.
