---
name: hedy-topics-and-context
description: >-
  Use this skill when the user wants to organize Hedy meetings into topics,
  read Team Topics, manage reusable session contexts, or update custom
  vocabulary for transcription accuracy.
---

# Hedy Topics, Contexts & Vocabulary

## Topics (Personal & Hedy Pro)

- **List & Inspect** (all plans):
  - `GetAllTopics(includeArchived?)` — list folders/categories.
  - `GetTopicDetails(topicId)` — description, session count, and AI-generated insights.
  - `GetTopicSessions(topicId)` — all sessions in a topic.
- **Organize** (Hedy Pro):
  - `CreateTopic(name, description?, color?, iconName?, topicContext?, dominantSessionType?)` — set `topicContext` so every session filed under this topic inherits custom AI analysis instructions.
  - `UpdateTopic(topicId, ...)` — rename, recolor, or update `topicContext`.
  - `AssignSessionToTopic(sessionId, topicId)` — move a cloud-synced session into a topic (or pass `null` to unfile).
  - `DeleteTopic(topicId)` — removes the topic while preserving its sessions.

## Team Topics (Hedy Team, Read-Only)

- `GetTeamTopics(limit?, cursor?)` — list Team Topics visible to the user, including custom instructions.
- `GetTeamTopicSessions(topicId, cursor?)` — list sessions teammates added to the Team Topic.
- `GetTeamSessionDetails(topicId, ownerUid, sessionId)` — retrieve transcript, recap, detailed notes, session notes, and to-dos.

## Session Contexts

Session contexts provide background information Hedy uses during live coaching and analysis.

- `ListSessionContexts()` / `GetSessionContext(contextId)`
- `CreateSessionContext(title, content?, isDefault?)` (Free plan allows 1 context)
- `UpdateSessionContext(contextId, title?, content?, isDefault?)`
- `DeleteSessionContext(contextId)`

## Custom Vocabulary

Improves speech recognition accuracy for names, acronyms, and domain terms.

1. Always call `GetVocabulary()` first to inspect existing `terms` and `enabled` status.
2. Merge your additions/removals into the full list (max 100 unique terms, each 2–50 characters).
3. Call `SetVocabulary(terms, enabled?)` with the complete list.
