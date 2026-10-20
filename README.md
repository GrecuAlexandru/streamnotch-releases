# StreamNotch releases

This public repository contains notarized macOS DMGs and the Sparkle `appcast.xml` update feed for [StreamNotch](https://streamnotch.com).

- **Download:** <https://streamnotch.com/download> always points at the latest release's `StreamNotch.dmg`.
- **Updates:** the app reads `https://streamnotch.com/appcast.xml`, which serves `appcast.xml` from this repository's `main` branch.

Each release is tagged `vX.Y.Z` and carries one asset named `StreamNotch.dmg`, so the `releases/latest/download/StreamNotch.dmg` URL stays stable.

Source code, debug symbols, signing keys, the Sparkle EdDSA private key and CI secrets are intentionally not published here. Releases are built from the private StreamNotch source repository and are created as drafts for smoke testing before publication.
