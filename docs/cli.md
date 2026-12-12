# CLI, TUI and Web UI

`anthracode [directory]` starts the terminal UI in the selected directory, or the current directory. Use `anthracode --help` for the installed version's exact commands and flags.

| Flag | Purpose |
| --- | --- |
| `--continue`, `-c` | Continue the last session |
| `--session <id>`, `-s <id>` | Continue or create a session |
| `--prompt <text>` | Start with a prompt |
| `--standalone` | Use a private server instead of the background service |
| `--server <url>` | Connect to a specified server |
| `--auto` | Auto-approve requests not explicitly denied; use with care |
| `--wizard` | Guided command mode |
| `--completions <shell>` | Shell completions |
| `--log-level <level>`, `--print-logs` | Logging; standalone for server logs |

| Command | Purpose |
| --- | --- |
| `anthracode run <message>` | Run without TUI |
| `anthracode serve` | API and embedded Web UI |
| `anthracode pair` | One-time connection links |
| `anthracode auth` | Integrations and credentials |
| `anthracode models` | List models |
| `anthracode mcp`, `anthracode plugin` | Manage servers and plugins |
| `anthracode session` | Manage sessions |
| `anthracode service` | Background server |
| `anthracode reload` | Reload configuration |
| `anthracode stats` | Usage statistics |
| `anthracode mini` | Minimal interactive interface |
| `anthracode acp` | Agent Client Protocol |
| `anthracode api` | Request the running server |
| `anthracode debug` | Troubleshooting |

Automatic updates are disabled in this Beta; use [manual installation](installation.md). Use your owning package manager for removal. For the Web UI, run `anthracode serve` in a trusted environment. Use the address printed by the server; do not expose an unauthenticated service to the internet.
