# Quanta VPN Desktop — Official Releases

Official binary releases for Windows x64 (`quanta-vpn-desktop`).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.0.2

Download from the **Releases** tab:
- `quanta-vpn-desktop-1.0.2-win64.zip`
- `SHA256SUMS.txt`

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\quanta-vpn-desktop-1.0.2-win64.zip -Algorithm SHA256
```
Expected SHA-256:
```
fd7e0fb6f7946be56aa965c9d11c95e960fd0569e6248cb58bf7b3c99de7a4d1
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-box`, `Wintun`).
