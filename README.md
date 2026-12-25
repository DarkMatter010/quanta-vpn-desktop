# Quanta VPN Desktop — Official Releases

Official binary releases for Windows x64 (`quanta-vpn-desktop`).

This repository is for **distribution, release notes, and checksum verification only**.
The application client source code is proprietary (see [LICENSE](LICENSE) and [TRADEMARK.md](TRADEMARK.md)).

## Latest Release: v1.0.0

Download from the **Releases** tab:
- `quanta-vpn-desktop-1.0.0-win64.zip`
- `SHA256SUMS.txt`

### Verify Checksum (PowerShell)
```powershell
Get-FileHash .\quanta-vpn-desktop-1.0.0-win64.zip -Algorithm SHA256
```
Expected SHA-256:
```
344b7130c94763d6129895a487f4d0ecc9542ba6dff694b659570a30d92bb02e
```

## Third-Party Components
See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for licenses and upstream source links of bundled open-source cores (`Xray-core`, `sing-box`, `Wintun`).
