<p align="center"><img src="assets/anthracode-icon.png" alt="AnthraCode" width="128"></p>

# AnthraCode V2

**A local-first AI coding agent for Desktop, Terminal and Web.**

[Stable 2.5.1-anthra356](https://github.com/rafa57600/anthracode-ai/releases/tag/v2.5.1-anthra356) · [Beta 2.5.1-anthra357](https://github.com/rafa57600/anthracode-releases/releases/tag/v2.5.1-anthra357) · [npm](https://www.npmjs.com/package/@anthracode/cli) · [Report an issue](https://github.com/rafa57600/anthracode-ai/issues)

AnthraCode V2 is based on [OpenCode](https://github.com/anomalyco/opencode). It brings AI-assisted coding, project sessions, tools, permission controls and project Memory to Desktop, Terminal and the embedded Web UI.

Available for **Windows x64 and Linux x64**. The Stable release is 2.5.1-anthra356; the newer Beta is 2.5.1-anthra357 (npm `beta` tag).

## Download Desktop

| Platform | Download |
| --- | --- |
| Windows x64 | [Windows installer](https://github.com/rafa57600/anthracode-ai/releases/download/v2.5.1-anthra356/anthracode-desktop-win-x64.exe) |
| Linux x64 | [AppImage](https://github.com/rafa57600/anthracode-ai/releases/download/v2.5.1-anthra356/anthracode-desktop-linux-x86_64.AppImage) |
| Linux x64 (Debian-based) | [DEB](https://github.com/rafa57600/anthracode-ai/releases/download/v2.5.1-anthra356/anthracode-desktop-linux-amd64.deb) |

[SHA256SUMS](https://github.com/rafa57600/anthracode-ai/releases/download/v2.5.1-anthra356/SHA256SUMS) · [Desktop installation](docs/desktop.md)

Installers are not code-signed yet, so Windows may show a warning. The Windows app updates automatically; if you have 2.5.1-anthra353 or earlier, install this version once by hand.

## Install the CLI

```bash
npm install -g @anthracode/cli --include=optional
anthracode --version
anthracode
```

To try the Beta instead, use `@anthracode/cli@beta`.

If the Windows CLI reports OpenTUI DLL error 126 at startup, see the [temporary-directory workaround](docs/troubleshooting.md#windows-opentui-dll-error-126). Reinstalling V1 or V2 is not required for this workaround.

## Upgrade from V1 to V2

V1 (`anthracode-ai`) and V2 (`@anthracode/cli`) use the same `anthracode` command. Close running sessions, record your V1 version and back up your data. If V1 was installed globally with npm, use that same npm installation/prefix. Run these commands separately and stop on failure:

```bash
npm uninstall -g anthracode-ai
npm install -g @anthracode/cli --include=optional
anthracode --version
```

V2 uses a separate profile and does not import V1 sessions, credentials or Memory. See the [migration guide](docs/migration-v1-to-v2.md).

## Get started

Open a project in Desktop or run `anthracode` from a project directory. Connect a model provider and start a session. Review proposed edits and commands before approving them. The embedded Web UI is available via `anthracode serve`; use a trusted connection.

## Documentation

| Guide | Description |
| --- | --- |
| [Installation](docs/installation.md) | CLI and manual updates |
| [V1 to V2 migration](docs/migration-v1-to-v2.md) | Upgrade and rollback |
| [Desktop](docs/desktop.md) | Installers and checksums |
| [CLI and Web UI](docs/cli.md) | Commands and flags |
| [Configuration](docs/configuration.md) | Project settings and compatibility |
| [Providers](docs/providers.md) | Connect and select models |
| [Memory](docs/memory.md) | Project decisions and opt-in capture |
| [Permissions and safety](docs/permissions.md) | Approvals and data boundaries |
| [Troubleshooting](docs/troubleshooting.md) | Installation and runtime issues |
| [Beta limitations](docs/known-limitations.md) | Published scope |
| [Changelog](CHANGELOG.md) | Public V2 release notes |

## V1 (legacy terminal edition)

V1 remains available separately as [anthracode-ai](https://www.npmjs.com/package/anthracode-ai). The [original README and demos](README-v1.md) are preserved for reference. Do not follow V1 installation instructions when you want V2.

## License, privacy and feedback

V2 is distributed as binaries; its source is private. OpenCode's original MIT license is preserved; AnthraCode-owned V2 additions have separate executable-use terms. See [V2 licensing](docs/licensing.md) and [permissions and safety](docs/permissions.md). See the [V2 privacy policy](PRIVACY.md).

For ordinary bugs use [GitHub Issues](https://github.com/rafa57600/anthracode-ai/issues). Report security issues privately to security@anthracode.com. Do not post credentials, private code or transcripts.

AnthraCode is not built by or affiliated with the OpenCode team.
