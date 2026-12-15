# Install AnthraCode V2

Stable: [2.5.1-anthra356](https://github.com/rafa57600/anthracode-ai/releases/tag/v2.5.1-anthra356). Beta: [2.5.1-anthra357](https://github.com/rafa57600/anthracode-releases/releases/tag/v2.5.1-anthra357). Windows x64 and Linux x64 only.

## CLI / TUI / Web UI

Use npm from your Node.js installation:

```bash
npm install -g @anthracode/cli --include=optional
anthracode --version
```

For the Stable release, expect `2.5.1-anthra356`. Use `@anthracode/cli@beta` for the Beta. Run `anthracode` in a project directory. npm selects a platform-specific optional package; do not omit optional dependencies.

Published targets: Windows x64 and baseline; Linux x64, baseline, musl and baseline-musl. Availability is not proof of compatibility with every host.

If V1 is installed, follow [migration](migration-v1-to-v2.md) rather than installing both packages into the same prefix. For Desktop, use [the installers](desktop.md). Desktop bundles its own CLI.

## Updates and removal

The CLI does not update itself. To install a newer published V2 CLI, run `npm install -g @anthracode/cli --include=optional` (or `@anthracode/cli@beta` for the Beta) and verify the version. The Windows Desktop app updates automatically; for Linux Desktop use the newer release installer.

To remove the global V2 npm package, use `npm uninstall -g @anthracode/cli` in the same npm environment. For Desktop use the OS application manager or remove the AppImage you installed. Do not delete profile data unless you intend to erase it and have backed it up.
