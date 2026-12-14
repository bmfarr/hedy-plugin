# Hedy AI Plugin Rules

Guidelines for working with the Hedy MCP server (`https://api.hedy.bot/mcp`, or `https://eu-api.hedy.bot/mcp` for EU data-residency accounts).

## Authentication & Requirements

- Hedy's MCP server uses OAuth 2.1 with PKCE (scopes `mcp:read mcp:write`). Never pass a static `Authorization: Bearer` header.
- Cloud Sync must be enabled in Hedy for sessions to be reachable over MCP.
- Plan tiers:
  - **Free**: Reading sessions, highlights, to-dos, topics, account info, vocabulary, and managing 1 session context.
  - **Hedy Pro**: Required for `CreateTopic`, `UpdateTopic`, `AssignSessionToTopic`, `DeleteTopic`, and all 5 Planned Session tools (`ListPlannedSessions`, `GetPlannedSession`, `CreatePlannedSession`, `UpdatePlannedSession`, `DeletePlannedSession`).
  - **Hedy Team**: Required for `GetTeamTopics`, `GetTeamTopicSessions`, and `GetTeamSessionDetails` (read-only).

## Safe Editing Rules

- **Read before editing summaries**: `UpdateSessionSummary` replaces the entire `recap` (Summary) or `meetingMinutes` (Detailed Notes) field. Always call `GetSessionDetails` first, modify the returned Markdown, and send the complete corrected text. Do not send empty strings, and send very long `meetingMinutes` without a `recap` in the same call.
- **Look up IDs first**: Always fetch `todoId` via `GetToDos` or `GetSessionToDos` before calling `UpdateToDoCompletion` or `UpdateToDoDueDate`. (Very old to-dos without IDs are read-only.)
- **Vocabulary replacement**: `SetVocabulary` replaces the entire custom vocabulary list (up to 100 unique terms, 2–50 chars each). Always call `GetVocabulary` first if you want to add or remove terms without losing existing ones.
- **No destructive transcript/audio access**: MCP cannot delete meeting recordings or transcripts, and Team Topic tools never expose session chat or audio.
