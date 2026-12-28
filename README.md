# Quanta VPN Desktop — Official Releases

Official binary releases for Windows x64 (`quanta-vpn-desktop`).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.1.2

Download from the **Releases** tab:
- `quanta-vpn-desktop-1.1.2-win64.zip`
- `SHA256SUMS.txt`

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\quanta-vpn-desktop-1.1.2-win64.zip -Algorithm SHA256
```
Expected SHA-256:
```
ce43d5cc45dfe0b9549b05a9185ba355a7770fa61a6e2da9c15f4ca558243399
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `Wintun`).
