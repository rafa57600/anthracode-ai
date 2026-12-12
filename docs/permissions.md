# Permissions and responsible use

AnthraCode can read and modify files and execute commands. Use a disposable project first and maintain backups.

When a tool requires approval, the interface offers Deny, Allow once and Allow always. Allow once applies to a single request; Allow always can persist a rule. Not every operation necessarily prompts; behavior depends on settings and agent mode. Keep automatic approval off if you want to inspect requests. `--auto` can skip prompts for requests that are not explicitly denied.

See the [configuration example](configuration.md) and verify the first actual request. Permission controls are not an OS sandbox. Plugins, shell commands and other same-user programs may access local files. Only use trusted extensions, providers and projects; do not store secrets in Memory.

V2 uses independent profile data. V1 sessions and credentials are not automatically imported. Provider requests can contain prompts and relevant context. Local-first does not mean offline-only.

This is operational safety guidance, not a complete V2 privacy or network audit. The existing V1 privacy policy is historical context. Report security issues privately to security@anthracode.com. Ordinary bugs: [GitHub Issues](https://github.com/rafa57600/anthracode-ai/issues).
