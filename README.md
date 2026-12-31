# Quanta VPN Desktop — Official Releases

Official binary releases for Windows x64 (`quanta-vpn-desktop`).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.1.5

Download from the **Releases** tab:
- `quanta-vpn-desktop-1.1.5-win64.zip`
- `SHA256SUMS.txt`

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\quanta-vpn-desktop-1.1.5-win64.zip -Algorithm SHA256
```
Expected SHA-256:
```
6f1fab57f5a999a9c5882887a0ea428b09d5e3c8318b61a1e16f15f34eff8124
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `Wintun`).
