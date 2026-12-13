# Desktop

Download [Public Beta](https://github.com/rafa57600/anthracode-releases/releases/tag/v2.5.1-anthra353).

- [Windows x64 NSIS](https://github.com/rafa57600/anthracode-releases/releases/download/v2.5.1-anthra353/anthracode-desktop-win-x64.exe)
- [Linux x64 AppImage](https://github.com/rafa57600/anthracode-releases/releases/download/v2.5.1-anthra353/anthracode-desktop-linux-x86_64.AppImage)
- [Linux x64 DEB](https://github.com/rafa57600/anthracode-releases/releases/download/v2.5.1-anthra353/anthracode-desktop-linux-amd64.deb)
- [SHA256SUMS](https://github.com/rafa57600/anthracode-releases/releases/download/v2.5.1-anthra353/SHA256SUMS)

## Verify

Compare the SHA-256 of your download with the matching entry in SHA256SUMS before opening it.

Windows PowerShell:

```powershell
Get-FileHash .\anthracode-desktop-win-x64.exe -Algorithm SHA256
```

Linux (run for the file you downloaded):

```bash
sha256sum anthracode-desktop-linux-x86_64.AppImage
sha256sum anthracode-desktop-linux-amd64.deb
```

Stop if the checksum differs. Matching bytes do not establish a code-signing identity.

## Install

Windows: open the verified NSIS installer and follow its prompts. Linux AppImage: run `chmod +x anthracode-desktop-linux-x86_64.AppImage`, then launch it from its containing directory. DEB: use your distribution's normal DEB package installer (package `anthracode-beta`).

The app is AnthraCode Beta. Installers are unsigned; do not disable OS security protections. Open a project, connect a provider and review permissions. Desktop bundles its own CLI and manages its server. A global npm CLI is a separate installation.

Automatic updates are disabled. Use a newer approved installer manually when available, after backing up important data.
