---
name: hedy-meeting-workflow
description: >-
  Use this skill when the user wants to prepare for an upcoming meeting, follow
  a live Hedy session in progress, or review and follow up on past Hedy
  meetings (transcripts, summaries, highlights, action items, or planned
  sessions).
---

# Hedy Meeting Workflow

Use the Hedy MCP tools across the full meeting lifecycle: **Before**, **During**, and **After** a meeting.

## 1. Before a Meeting (Prep & Planned Sessions)

1. **Check upcoming meetings & plans**: Call `ListPlannedSessions` (with optional date filter) to see existing plans and un-prepped Google/Outlook calendar events.
2. **Gather historical context**:
   - Use `GetSessions` (or `GetAllTopics` + `GetTopicSessions`) to find relevant past meetings.
   - Call `GetSessionDetails` and `GetSessionHighlights` on the most relevant sessions to extract open questions, decisions, and commitments.
3. **Create or update a plan / context**:
   - Use `CreatePlannedSession` or `UpdatePlannedSession` to attach an agenda or prep notes (Markdown supported; pass the calendar meeting reference if prepping a listed calendar event).
   - Use `CreateSessionContext` (or `UpdateSessionContext`) to save background context that Hedy's live coaching will use during the call.

## 2. During a Live Meeting (Catch Up)

1. **Locate the active session**: Call `GetSessions` with `limit: 5` — the newest session is the one in progress (requires Cloud Sync enabled; transcript lags by ~30 seconds as finished lines sync).
2. **Read progress**: Call `GetSessionDetails` with `sessionId` to inspect the live transcript.
3. **Incremental catch-up**: On repeated "catch up" requests, re-read `GetSessionDetails` and summarize only what is new since the previous check, plus open questions or draft follow-ups.

## 3. After a Meeting (Review & Follow-Up)

1. **Pull complete outputs**: Call `GetSessionDetails`, `GetSessionHighlights`, and `GetSessionToDos` for the `sessionId`.
2. **Manage action items**:
   - List all open items across meetings with `GetToDos` (`includeCompleted: false` by default).
   - Mark items done or reopen them with `UpdateToDoCompletion(sessionId, todoId, completed)`.
   - Set or clear due dates with `UpdateToDoDueDate(sessionId, todoId, dueDate)` (accepts natural text like `"next Friday"` or ISO dates like `"2026-08-22"`, or `""` to clear).
3. **Fix or refine notes**:
   - Read the current text via `GetSessionDetails` first.
   - Call `UpdateSessionSummary(sessionId, recap?, meetingMinutes?)` with the full updated text for whichever section(s) changed.
4. **File under a Topic** (Hedy Pro): Call `AssignSessionToTopic(sessionId, topicId)` so Hedy updates the topic's AI overview.
