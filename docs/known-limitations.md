# Public Beta scope

Stable [2.5.1-anthra356](https://github.com/rafa57600/anthracode-ai/releases/tag/v2.5.1-anthra356) and Beta [2.5.1-anthra357](https://github.com/rafa57600/anthracode-releases/releases/tag/v2.5.1-anthra357), December 15, 2026.

- CLI: Windows x64 and baseline; Linux x64, baseline, musl and baseline-musl packages. Package availability does not prove every host is compatible. Do not infer native Linux Desktop, musl or non-AVX2 coverage solely from publication.
- Desktop: Windows x64 NSIS, Linux x64 AppImage and DEB. Installers are unsigned.
- No published V2 macOS or ARM64 builds in this Beta.
- Automatic updates: Windows Desktop only. The CLI and Linux Desktop are updated by hand.
- No separate SDK, plugin or Node SEA npm distribution in this Beta.
- V1 and V2 use different npm packages with the same command. Upgrade, rollback and V1 data preservation were tested for global npm installs on Windows x64 (V1 `1.18.31-anthra349` to V2 `2.3.2-anthra352`). Linux, WSL, macOS and other package managers are not yet tested.
- V2 has an independent profile; no automatic import of V1 sessions, credentials or Memory.
- Windows CLI startup can fail with OpenTUI DLL error 126 under an unsuitable temporary directory. A [session-only workaround](troubleshooting.md#windows-opentui-dll-error-126) is available; automatic recovery is not included in this published Beta.
- English documentation for V2 Beta. V1 documentation and demos remain separate.

Report reproducible issues; lack of reports is not proof of stability.
