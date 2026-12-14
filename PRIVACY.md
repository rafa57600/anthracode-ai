# AnthraCode — Privacy Policy

**Last updated: 2026-12-14**

This policy covers AnthraCode 2.x: the command line, the terminal interface, the local web interface and the desktop app.

AnthraCode runs on your machine. The AnthraCode project **does not operate a server that receives your code, prompts or usage**. The builds contain no advertising or usage-analytics service.

**Data controller:** Silo Khalaf, *entrepreneur individuel* (RAFA57), 6 Faubourg Sainte-Croix, 57600 Forbach, France — **privacy@anthracode.com** (see `LEGAL_NOTICE.md`).

## 1. What is stored on your machine

Your sessions (prompts, answers, tool results), settings, saved credentials, memory and logs are stored in your user profile on your own computer. Your files stay where they are.

Parts of this content **are sent** to the services below when you use them. In particular, your prompts, the file content the agent reads and the memory that applies to your request are sent to the model provider you use.

## 2. What leaves your machine, and when

### 2.1 AI model providers
Your prompts, the relevant context and attachments (including images or audio if you use them) go to the model provider you selected, with your own account or key. Their terms and privacy policy apply. Requests to some providers carry headers that name the client as "opencode", the open-source project AnthraCode is based on.

### 2.2 Free models — no account needed
AnthraCode offers free models through the **OpenCode Zen** service at `opencode.ai`, run by the upstream OpenCode project. If you use one, your prompts and context are sent to that service under its terms, even though you entered no key. Do not use free models for confidential content. Set `ANTHRACODE_DISABLE_FREE_MODELS=1` to hide them.

### 2.3 Model list — on by default
AnthraCode downloads the list of available models from `models.opencode.ai` at start and about every 5 minutes. The request identifies the AnthraCode version. No prompts or files are sent. Set `ANTHRACODE_DISABLE_MODELS_FETCH=1` to turn it off.

### 2.4 Updates
- **Command line:** the built-in update check is turned off. You update with your package manager.
- **Desktop app (AnthraCode):** on Windows, versions with automatic updates check `github.com/rafa57600/anthracode-releases` at start and every 10 minutes, and download a newer release from there. You can turn automatic checks off in Settings. GitHub receives your IP address and ordinary request data.

### 2.5 Web search and web pages
The agent contacts a web page when it fetches it. Web search sends your search query to the search provider you choose (for example Exa, Parallel, Tavily, Firecrawl, TinyFish, or the OpenCode Console).

### 2.6 Extensions you add
Plugins, MCP servers, skills and some provider packages can be downloaded from the npm registry or contacted over the network. Each one has its own behaviour and policy. Signing in to a remote MCP server may show it a client description hosted at `opencode.ai`.

### 2.7 Optional accounts and services
If you sign in to the OpenCode Console, GitHub Copilot, ChatGPT or another service, AnthraCode exchanges the data needed for that service with it. If you pair a phone for notifications, AnthraCode sends notifications through the relay address that the phone registers.

### 2.8 Telemetry — off by default
AnthraCode sends OpenTelemetry data only if you set `OTEL_EXPORTER_OTLP_ENDPOINT`, and only to the collector you name.

## 3. We do not sell or share your data

We do not receive your code, prompts or usage, so we have none to sell or share. If you write to us or open an issue on GitHub, we receive what you send.

## 4. Children

AnthraCode is a developer tool. It is not directed to children under 13 (or the applicable age in your country).

## 5. Your controls

- Choose the model provider, or run a local model.
- Turn off free models and the model list download with the settings above.
- Turn off automatic update checks in the desktop app.
- Delete sessions in the app, or delete AnthraCode's folders in your user profile to remove its local data.
- Telemetry stays off unless you turn it on.

## 6. Your rights (GDPR)

Where the GDPR applies, you have the rights of access, rectification, erasure, restriction, portability and objection for personal data we process. Data on your own computer is under your control. For data you sent to a provider, contact that provider. To use a right with us, write to **privacy@anthracode.com**. You may also complain to the French authority, the **CNIL** (https://www.cnil.fr), or your local authority.

## 7. Changes

Material changes are published here with a new date.

## 8. AnthraCode 1.x

The [previous policy (2026-05-30)](https://github.com/rafa57600/anthracode-ai/blob/0838ec9e47dec00756199053ec296a9a3c96f26b/PRIVACY.md) describes the 1.x command line.

> This document describes the behaviour of the AnthraCode software. It is not legal advice.
