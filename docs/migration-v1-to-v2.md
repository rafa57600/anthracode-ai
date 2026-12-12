# Upgrade from AnthraCode V1 to V2

V1 is `anthracode-ai`; V2 is `@anthracode/cli`. Both register `anthracode`. This is a package transition, not an in-place npm version upgrade.

## Before upgrading

Close running AnthraCode sessions and applications. Back up your V1 profile, project configuration and important data. Record the original version and installation method:

```bash
anthracode --version
npm prefix -g
npm list -g --depth=0
```

Windows PowerShell:

```powershell
Get-Command anthracode -All
```

Linux (Bash, including WSL):

```bash
type -a anthracode
```

If V1 was installed outside the active npm prefix (another Node version manager, standalone installer or package manager), use that installation's normal removal or PATH procedure. Do not delete unknown executables.

## Switch from a global npm installation of V1

Use the npm installation/prefix that owns V1. Run each command separately and stop if it fails:

```bash
npm uninstall -g anthracode-ai
npm install -g @anthracode/cli@beta --include=optional
anthracode --version
```

For this Public Beta expect `2.3.2-anthra352`. Future Beta tags may point to a later version.

Installing V2 alone does not guarantee replacement of V1's command. Avoid `--force` and do not manually delete npm shims. If the command still opens V1, open a fresh terminal (or use `hash -r` in Bash), inspect the command paths again and resolve the remaining conflict with its owning package manager.

## Existing data and Desktop

V2 uses an independent global profile. V1 sessions, credentials and Memory are not automatically imported. Reconnect your provider and review your project settings. Keep your V1 backup; do not copy databases or credentials directly between products. See [configuration](configuration.md).

Desktop includes its own CLI. Installing V2 Desktop can coexist with a V1 global terminal installation and does not guarantee replacement of the terminal command.

## Rollback

Close V2 and run `npm uninstall -g @anthracode/cli` in the same npm environment. Reinstall the exact V1 version you recorded using `npm install -g anthracode-ai@VERSION` with VERSION replaced by that version, or use the V1 stable channel:

```bash
npm install -g anthracode-ai@latest
anthracode --version
```

Confirm the version and PATH before continuing. Restore data from your backup only if necessary. Do not delete V2 profile data as part of this package transition.

This is the recommended explicit transition for npm installs. Upgrade, rollback and V1 data preservation were tested for global npm installs on Windows x64 (V1 `1.18.31-anthra349` to V2 `2.3.2-anthra352`). Linux, WSL, macOS and other package managers are not yet tested. Report unexpected collisions or data behavior.
