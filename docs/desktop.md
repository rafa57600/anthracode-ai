# Desktop

Download [Stable 2.5.1-anthra356](https://github.com/rafa57600/anthracode-ai/releases/tag/v2.5.1-anthra356).

- [Windows x64 NSIS](https://github.com/rafa57600/anthracode-ai/releases/download/v2.5.1-anthra356/anthracode-desktop-win-x64.exe)
- [Linux x64 AppImage](https://github.com/rafa57600/anthracode-ai/releases/download/v2.5.1-anthra356/anthracode-desktop-linux-x86_64.AppImage)
- [Linux x64 DEB](https://github.com/rafa57600/anthracode-ai/releases/download/v2.5.1-anthra356/anthracode-desktop-linux-amd64.deb)
- [SHA256SUMS](https://github.com/rafa57600/anthracode-ai/releases/download/v2.5.1-anthra356/SHA256SUMS)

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

The app is AnthraCode. Installers are unsigned; do not disable OS security protections. Open a project, connect a provider and review permissions. Desktop bundles its own CLI and manages its server. A global npm CLI is a separate installation.

The Windows app updates automatically. Linux installers are updated by hand: download a newer release and verify it again. Back up important data first. The newer [Beta 2.5.1-anthra357](https://github.com/rafa57600/anthracode-releases/releases/tag/v2.5.1-anthra357) installers are on its release page.
