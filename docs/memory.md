# Memory

Project Memory stores decisions with subject, revision history and provenance. Personal Memory is a separate scope. V2 does not automatically import V1 Memory.

Ask the agent to save, search or update a decision. Memory writes ask for permission; personal-memory writes require manual approval. Do not store credentials.

## Opt-in automatic project capture

Off by default. Ask the agent to turn on automatic project memory for the current checkout and manually approve it. Opt-in is checkout-specific and persists in that profile. Earlier messages are not captured.

Start an eligible user message with decision lines:

```text
#decision package-manager: Use pnpm 9
#decision db-engine: Use Postgres 16
```

Capture recognizes decision lines at the start of user client-submitted messages, not model replies, tool output, attachments or imports. Subjects use letters, digits, dot, underscore or hyphen (up to 64 characters). At most five lines per message, 2,000 characters per decision.

Same text for a subject is skipped. Changed text becomes a revision; history is retained. Denied, conflicting and secret-looking decisions may be skipped. Automatic capture does not save personal Memory.

Use `/memory` or `memory_search` to inspect decisions. Correct a subject with a new decision line or manual update. Failed captures can be inspected in `/memory`; retry requires manual approval. Ask the agent to turn capture off; existing decisions remain.

Decisions live in the local profile and may reach the selected model through project context or search. Plugins and local tools run with the app's privileges. Memory is not an OS-isolated secret vault.
