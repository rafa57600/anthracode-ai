# Install AnthraCode V2

Current public Beta: [2.3.2-anthra352](https://github.com/rafa57600/anthracode-ai/releases/tag/v2.3.2-anthra352). Windows x64 and Linux x64 only.

## CLI / TUI / Web UI

Use npm from your Node.js installation:

```bash
npm install -g @anthracode/cli@beta --include=optional
anthracode --version
```

For this release, expect `2.3.2-anthra352`. Run `anthracode` in a project directory. npm selects a platform-specific optional package; do not omit optional dependencies.

Published targets: Windows x64 and baseline; Linux x64, baseline, musl and baseline-musl. Availability is not proof of compatibility with every host.

If V1 is installed, follow [migration](migration-v1-to-v2.md) rather than installing both packages into the same prefix. For Desktop, use [the installers](desktop.md). Desktop bundles its own CLI.

## Updates and removal

Automatic updates are disabled. To install a newer published V2 CLI Beta, run `npm install -g @anthracode/cli@beta --include=optional` and verify the version. For Desktop use the matching newer release installer, when available.

To remove the global V2 npm package, use `npm uninstall -g @anthracode/cli` in the same npm environment. For Desktop use the OS application manager or remove the AppImage you installed. Do not delete profile data unless you intend to erase it and have backed it up.
