# Matrix Media Support Audit (March 24, 2026)

## Scope
- `crates/matrix/src/handler.rs`
- `crates/matrix/src/outbound.rs`
- Reference implementation: `crates/telegram/src/handlers.rs`

## Findings

### 1) Inbound media is detected but never forwarded as attachments (High)
- Matrix handler classifies image/audio/video/file events into message kinds, but uses an empty body for those event types and does not extract media bytes.
- The handler always calls `dispatch_to_chat(...)` and never calls `dispatch_to_chat_with_attachments(...)`.

**Suggested fix:** implement Matrix media download (`mxc://`), build `ChannelAttachment`, and dispatch with attachments when present.

### 2) OTP code is leaked to untrusted requesters (Critical)
- Matrix OTP flow sends the generated OTP code directly in chat (`Ask the admin to approve code: **{code}**`).
- Telegram explicitly documents the opposite rule: never expose OTP to the requester.

**Suggested fix:** do not include code in Matrix challenge text; keep code visible only in trusted owner/admin surfaces.

### 3) Outbound `send_media` is a stub (High)
- Matrix outbound sends optional text but does not upload or send media files.
- Current behavior logs that URL-based media upload is not implemented.

**Suggested fix:** fetch/upload media to Matrix content repository and send typed message events (`m.image`, `m.file`, `m.audio`, etc.).

### 4) Voice STT pipeline is missing for Matrix (Medium)
- Matrix audio events are mapped to `ChannelMessageKind::Audio`, but there is no audio download + transcription flow.
- Telegram includes a full voice STT path (`download -> transcribe -> dispatch transcript`).

**Suggested fix:** implement Matrix audio retrieval + `event_sink.transcribe_voice(...)`, and dispatch transcript/caption similarly to Telegram.

### 5) Empty media-derived turns are dispatched (Medium)
- Matrix dispatches even when message body is empty.
- Telegram guards dispatch with a `has_content` check (`body || attachments`).

**Suggested fix:** add a `has_content` guard in Matrix and only dispatch when there is text or at least one attachment.
