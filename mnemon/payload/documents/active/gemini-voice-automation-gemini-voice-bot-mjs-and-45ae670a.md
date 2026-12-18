---
id: "45ae670a-f9a4-467b-bedf-e5fa6a022406"
title: "Gemini voice automation: gemini-voice-bot.mjs and live self-test evidence"
description: "Reusable automation route for Gemini voiceovers: gemini-voice-bot.mjs CLI, observed signed-in workflow, live self-test evidence, and verification caveats."
status: "active"
created_at: "2026-12-18T22:46:59.903Z"
updated_at: "2026-12-18T22:46:59.903Z"
content_hash: "d6c2249d82ec779985819398cef7d58b0ddfb698b03364e40b3208095a128827"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-7a89a487-d297-4147-ae59-24293d60b537"
memory_body_ids:
  []
---

# Gemini voice automation: gemini-voice-bot.mjs

## Why this route exists

On 2026-12-18 the parent completed a verified Arabic Puck narration through Gemini Task mode, but the manual browser operation took about **36 minutes**. The practical end-to-end target in the voice skill is under about **60 seconds in normal conditions**, measured from request to verified file rather than generation time alone.

The completed session produced a bot to automate the route and updated the local runbook to make it the first choice:

- Script: `C:\Users\Admin\.gemini\config\plugins\gemini-voice\skills\gemini-voice\scripts\gemini-voice-bot.mjs`
- Authoritative runbook: `C:\Users\Admin\.gemini\config\plugins\gemini-voice\skills\gemini-voice\SKILL.md`

The existing human-driven instructions remain fallback and background; the local skill now directs agents to try the bot first instead of repeating slow manual browser control.

## Published invocation

```powershell
node "C:\Users\Admin\.gemini\config\plugins\gemini-voice\skills\gemini-voice\scripts\gemini-voice-bot.mjs" `
  --prompt "النص المطلوب..." --seconds 25
```

Observed result fields include `ok`, `file`, `bytes`, `seconds`, `expectedSeconds`, `source`, and `elapsedSeconds`.

## Observed automated flow

In the completed live self-test, the bot targeted the saved Gemini conversation titled `البحث عن ملفات صوتية للقمر - Google Gemini`. The checkpoint shows:

1. A dry run returned `ok:true`, `dryRun:true`, `promptChars:41`, and reported seven existing generated tracks.
2. The full run reported the conversation ready, delivered a 219-character prompt to the composer, then waited up to 90 seconds for Gemini.
3. After Gemini finished, it fetched the genuine downloadable audio source with the signed-in session, saved the bytes, and entered audio verification.
4. Its result reported `ok:true` with output `D:\VideoStudio\projects\_incoming\audio\gemini-voice-bot-self-test.mp3`: **201,645 bytes**, measured **10.08 s** against `expectedSeconds:10`, and `elapsedSeconds:40.7`.

That is one successful run on an existing conversation with prior generated tracks. It does not establish performance on a cold session, refusal recovery, or every voice/script; do not turn 40.7 s into a latency guarantee.

## Verified output evidence

| Output | Evidence |
| --- | --- |
| Manual delivery: `D:\VideoStudio\projects\_incoming\audio\moon-ar-25s-puck.mp3` | **501,645 bytes**, **25.08 s**, expected 25 s, error 0.3%, verifier `PASS`. ID3v2.4 MP3, MPEG layer III v2, 160 kbps, 24 kHz mono. SHA-256 `9d904ef1835b2de4a0d206bc402d0fd1608b7c5f3e993784b9ed98181d3e9beb`. |
| Bot self-test: `D:\VideoStudio\projects\_incoming\audio\gemini-voice-bot-self-test.mp3` | Bot reported `ok:true`, 201,645 bytes, 10.08 s, 40.7 s elapsed, and logged entry into verification. |

## Failure lesson: an MP3 filename is not MP3 data

Repeated browser downloads were canceled, and fetching the Gemini source URL with an unauthenticated shell request followed a redirect to Google sign-in. The saved `.mp3` was actually HTML (first bytes `3c21646f63747970`) and the verifier rejected it as an unrecognised container. The working route used the signed-in session to obtain the real downloadable source, saved its bytes, and verified the result. Never report success from a player, a URL, an HTTP status, or a filename alone; check the actual container and duration. Temporary signed download URLs are deliberately not preserved here.

## Boundaries and related records

- Follow the current runbook's user rules: Gemini only, explicit Task mode, the user's signed-in personal Default Chrome, and no alternate TTS providers. The bot title observed above is the saved moon Task conversation, not the separate VoxStudio project conversation, and the checkpoint does not prove fresh-session Task-toggle enforcement. Check the script or runbook for that behavior before relying on it.
- Manual verified Task-mode procedure and second-test evidence: managed document `898f81e4-2747-48ba-90d3-43ba21be77e5`.
- Duration correction by asking Gemini to retime: managed document `9845a979-4080-45a8-8f02-8652ac6fc19c`.
- Verification checks container integrity and measured duration; it does not independently prove speaker identity or verbatim transcription.
