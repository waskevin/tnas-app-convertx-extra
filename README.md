# ConvertX for TerraMaster TOS

Offline packaging materials for ConvertX.

- x86_64 App ID: `convertx-extra-tnas`
- aarch64 App ID: `convertx-extra-tnas-arm64`
- Image: `c4illin/convertx:v0.20.0`
- Persistent path: `/app/data`
- Web port: `3000`

The package uses PUID/PGID 1000 and does not enable unauthenticated access. Configure a strong JWT secret through the platform's secret mechanism before deployment; never commit a real secret.

This repository is preparation only and has not been submitted to TerraMaster.

Upstream: https://github.com/C4illin/ConvertX
