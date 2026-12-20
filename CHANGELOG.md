# AnthraCode V2 changelog

## 2.6.4-anthra361 - December 20, 2026 (Stable)

[Downloads](https://github.com/rafa57600/anthracode-ai/releases/tag/v2.6.4-anthra361)

Based on OpenCode 2.6.4.

- **Memory saves more reliably**: a statement was silently dropped when the project already held a memory saved without a subject, or when the subject was in Arabic. Both are fixed.
- **A failed save is retried** from another session of the same project, so a correction is no longer lost when the session ends.
- **Older statements are archived** in the background when a newer one replaces them. Archived memories can be restored in the Memory tab.
- A project's memory block keeps the best match even when the model re-check finds none.
- Known limit: in a very large project, a question in another language than the saved statement may not bring that memory into the automatic block. The agent can still find it with memory search.

## 2.5.1-anthra359 - December 18, 2026 (Stable)

[Downloads](https://github.com/rafa57600/anthracode-ai/releases/tag/v2.5.1-anthra359)

Includes the changes from the 2.5.1-anthra357 Beta below.

- **Session search**: the agent can search past sessions of the current project. Passwords and keys are hidden from the results.
- **Memory tab**: tags now match the ones session search uses.
- Fixed: a folder inside a Git repository at your home folder now opens as its own project.
- Fixed an extra console window opening on Windows when the background server restarted.

## 2.5.1-anthra357 - December 15, 2026 (Beta)

[Downloads](https://github.com/rafa57600/anthracode-releases/releases/tag/v2.5.1-anthra357)

- **Plan and Build switch**: the agent can enter and leave Plan mode itself, asking you first. Turn on automatic switching in Settings, or per project.
- **Memory prompts**: clearer titles and short text for every memory request. Allow always applies to the project only.
- **Memory tab**: a new read-only tab lists a project's saved memory, with a graph view.
- **Delete one version** of a saved memory.
- Fixed the todo list pill not showing.

## 2.5.1-anthra356 - December 15, 2026

[Downloads](https://github.com/rafa57600/anthracode-ai/releases/tag/v2.5.1-anthra356)

- **Delete a saved memory**: ask the agent to forget something; it shows the text and deletes only after you approve.
- **Secrets are not saved to memory**: text that looks like a password, key or token is refused.
- **Learns from your corrections**: when you correct it with a lasting project rule, it offers to save it and asks you first.
- **Todo list** is now on by default.
- **Get beta updates**: a new Desktop setting, off by default.
- Fixed the launch logo in dark mode.

## 2.5.1-anthra355 - December 15, 2026

[Downloads](https://github.com/rafa57600/anthracode-ai/releases/tag/v2.5.1-anthra355)

- **Tray icon (Windows and Linux)**: closing the Desktop window keeps AnthraCode in the tray. Use the tray menu to open it or to quit, which also stops the background server.
- **`/session`** in the Desktop and web apps finds the current project's sessions.
- **Separate from development servers**: the app no longer connects to a server started from a source checkout, which showed a different set of sessions.

## 2.5.1-anthra354 - December 14, 2026 (Public Beta)

[Downloads](https://github.com/rafa57600/anthracode-ai/releases/tag/v2.5.1-anthra354)

- **Desktop updates**: the Windows app now updates automatically. If you have 2.5.1-anthra353 or earlier, install this version once by hand.
- **Clearer approvals**: memory prompts in the terminal show the scope and text you are approving.
- **New app icons**.

## 2.5.1-anthra353 - December 13, 2026 (Public Beta)

[Downloads](https://github.com/rafa57600/anthracode-ai/releases/tag/v2.5.1-anthra353)

- **OpenCode base**: updated from 2.3.2 to 2.5.1.
- **Memory**: only saved decisions relevant to your message are added to the context, and memory search finds more matches.

## 2.3.2-anthra352 - December 11, 2026 (Public Beta)

[Downloads](https://github.com/rafa57600/anthracode-ai/releases/tag/v2.3.2-anthra352)

First public V2 Beta, based on OpenCode 2.3.2.

- Desktop application for Windows x64 and Linux x64 (NSIS, AppImage, DEB).
- Compiled CLI/TUI and embedded Web UI distributed as `@anthracode/cli` with platform-specific optional packages.
- AnthraCode configuration and compatible OpenCode project settings, with an independent V2 global profile.
- Permission controls and project Memory; see [opt-in automatic project capture](docs/memory.md).
- Separate V1 distribution; see [migration](docs/migration-v1-to-v2.md).

Unsigned installers, disabled automatic updates and deferred platforms remain. See [limitations](docs/known-limitations.md). These are notes for the shipped Beta, not a claim of complete upgrade or platform verification.
