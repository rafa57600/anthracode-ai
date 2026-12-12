# Configuration

V2 reads anthracode.json and anthracode.jsonc in projects, in .anthracode/ and in its global configuration directory. The V2 global profile is separate from V1 and OpenCode.

Example project config requesting edit approval:

```json
{"permission":{"edit":"ask"}}
```

Check the first actual request in a disposable project before relying on a rule.

AnthraCode config files take precedence over OpenCode config files in the same directory; JSONC overrides JSON. Without an AnthraCode file, opencode.json(c) may be read. Malformed AnthraCode config is not silently replaced by the legacy file. Project extensions under .anthracode/ take precedence over conflicting project extensions in .opencode/; review inherited instructions and plugins. Managed policy still takes precedence where applicable. V2 writes its own config, normally anthracode.jsonc; explicitly selected config files are read-only.

Supported runtime flags prefer ANTHRACODE_ over corresponding OPENCODE_ names, including explicit false values. Not all upstream flags or provider credentials are aliases.

| Variable | Purpose |
| --- | --- |
| ANTHRACODE_CONFIG | Explicit config file |
| ANTHRACODE_CONFIG_DIR | Global config directory override |
| ANTHRACODE_CONFIG_CONTENT | Inline config document |
| ANTHRACODE_CONFIG_PROJECT_DISABLE | Ignore project configuration |
| ANTHRACODE_DISABLE_MODELS_FETCH | Disable model-catalog fetching |
| ANTHRACODE_PRINT_LOGS | Print logs |
| ANTHRACODE_LOG_LEVEL | Logging level |

Keep API keys out of project files and version control.
