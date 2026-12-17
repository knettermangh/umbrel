# Store ZIP transfer

The GitHub **Download ZIP** archive contains app-store source files only. It does not contain Docker images and is not an offline installer.

The app store URL is:

```
https://github.com/knettermangh/umbrel
```

The optional `install-offline.sh` script only stages the three app directories, Store metadata and pictograms in a local Umbrel app-store directory. It does not load or build images. The required application images must already be published in GHCR and reachable by the Umbrel host. Knots still synchronizes its configured pruned chain on first start.
