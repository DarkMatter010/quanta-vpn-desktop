# Quanta VPN Desktop — Official Releases

Official binary releases for Windows x64 (`quanta-vpn-desktop`).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.1.4

Download from the **Releases** tab:
- `quanta-vpn-desktop-1.1.4-win64.zip`
- `SHA256SUMS.txt`

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\quanta-vpn-desktop-1.1.4-win64.zip -Algorithm SHA256
```
Expected SHA-256:
```
5fe3295244b6fc687d1ac916c214249fcb23fcc4b14f09ebc1dfcd051a677a04
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `Wintun`).
