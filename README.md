# MediaVault releases

Release files for MediaVault, a Windows tool that sends videos from a PC to a phone (and files
from a phone to the PC) over the local network. This repository holds release files only; the
source code is not published.

- **Installers:** `MediaVault-Setup.exe` and its `.sha256`, attached to each
  [release](../../releases).
- **`update.json`:** read by MediaVault only when you click «التحقق من التحديثات». It names the
  newest version, its notes and the installer's URL, size and SHA-256, and is signed with the
  publisher's Ed25519 key. MediaVault installs nothing that is not signed with that key, does
  not match the signed size and SHA-256, is older than the installed version, or comes from
  outside GitHub.

## Verify a download

In PowerShell, compare the result with the SHA-256 published with the release:

```powershell
Get-FileHash .\MediaVault-Setup.exe -Algorithm SHA256
```

The installer is not code-signed yet, so Windows SmartScreen may warn. Use only files from this
repository whose checksum matches. Never turn off Smart App Control, your antivirus or your
firewall for MediaVault.

MediaVault uses plain HTTP on your local network (not encrypted): use it only on a network you
trust.

Copyright (c) 2026 hubksa. All rights reserved.
