# Troubleshooting

**Command still opens V1:** use `anthracode --version`, `npm prefix -g` and `npm list -g --depth=0`. Windows PowerShell: `Get-Command anthracode -All`. Linux Bash: `type -a anthracode`. Follow [migration](migration-v1-to-v2.md), refresh the terminal, and resolve older installations or PATH conflicts with their owning package manager. Avoid forced overwrites.

**npm binary installation fails:** check Windows/Linux x64, optional dependencies, and the actual npm error. Do not install a different platform binary blindly.

**Desktop fails:** compare the SHA-256 with [the release checksums](desktop.md). Linux runtime requirements vary. Do not disable security controls.

**Provider errors:** check account, model availability, quota and connection. Reconnect if migrating from V1.

Report exact version, OS, architecture, installation method, steps, expected and actual behavior, and sanitized errors. If an unwanted edit occurs, stop approving requests and use backups or version control.

[GitHub Issues](https://github.com/rafa57600/anthracode-ai/issues). Report vulnerabilities privately to security@anthracode.com. Do not post credentials, private code or unredacted logs.
