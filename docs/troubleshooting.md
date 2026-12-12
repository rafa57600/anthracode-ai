# Troubleshooting

**Command still opens V1:** use `anthracode --version`, `npm prefix -g` and `npm list -g --depth=0`. Windows PowerShell: `Get-Command anthracode -All`. Linux Bash: `type -a anthracode`. Follow [migration](migration-v1-to-v2.md), refresh the terminal, and resolve older installations or PATH conflicts with their owning package manager. Avoid forced overwrites.

**npm binary installation fails:** check Windows/Linux x64, optional dependencies, and the actual npm error. Do not install a different platform binary blindly.

## Windows OpenTUI DLL error 126

On the published V2 Beta `2.3.2-anthra352`, `anthracode --version` can succeed while the terminal UI fails with `Failed to initialize OpenTUI render library` and `error code 126`. This was reproduced on a Windows machine with TEMP and TMP pointing to the system temporary directory. The same installed CLI opened successfully with a normal user-owned temporary directory.

Open a regular (non-elevated) PowerShell session. Check the current values:

```powershell
$env:TEMP
$env:TMP
```

If the failure persists, try a session-only workaround using your normal per-user temporary directory. Use it only if it exists and is a trusted directory under your own profile, not a shared or redirected location:

```powershell
$oldTemp = $env:TEMP
$oldTmp = $env:TMP
$userTemp = Join-Path $env:LOCALAPPDATA 'Temp'
if (-not (Test-Path -LiteralPath $userTemp -PathType Container)) {
    throw 'Your per-user Temp directory is unavailable.'
}
try {
    $env:TEMP = $userTemp
    $env:TMP = $userTemp
    anthracode
}
finally {
    $env:TEMP = $oldTemp
    $env:TMP = $oldTmp
}
```

This changes the environment of the current launch only and restores the shell values after exit. It does not change Windows settings, directory permissions, installed packages or V1 data. The underlying per-user TEMP workaround was verified on an affected machine; this exact documentation snippet has not been tested on every Windows configuration. Automatic recovery is not available in the published Beta. If the error remains, report your version, Windows build and sanitized TEMP/TMP paths. Do not disable antivirus, relax ACLs or download replacement DLLs.

**Desktop fails:** compare the SHA-256 with [the release checksums](desktop.md). Linux runtime requirements vary. Do not disable security controls.

**Provider errors:** check account, model availability, quota and connection. Reconnect if migrating from V1.

Report exact version, OS, architecture, installation method, steps, expected and actual behavior, and sanitized errors. If an unwanted edit occurs, stop approving requests and use backups or version control.

[GitHub Issues](https://github.com/rafa57600/anthracode-ai/issues). Report vulnerabilities privately to security@anthracode.com. Do not post credentials, private code or unredacted logs.
