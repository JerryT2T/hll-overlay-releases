# HLL Overlay - Releases

Download repository for **HLL Overlay**. It contains only release builds, no source code (source: private source repository). Releases here are immutable: once published, files never change.

**Latest stable download:** <https://github.com/JerryT2T/hll-overlay-releases/releases/latest/download/HLL-Overlay-Setup-x64.exe>

Every release also ships a portable zip (`*-portable-x64.zip`), `SHA256SUMS.txt` and `latest.json` (version, sizes, hashes).

More apps: [jerry-tools](https://jerry-tools.vercel.app/)

## Unsigned builds - Windows SmartScreen

These builds are not code-signed. Windows SmartScreen may show "Windows protected your PC": click **More info**, then **Run anyway**. To verify your download, compare its hash with `SHA256SUMS.txt` from the same release:

```powershell
Get-FileHash .\HLL-Overlay-Setup-x64.exe -Algorithm SHA256
```

Built and published by [release-kit](https://github.com/JerryT2T/release-kit).
