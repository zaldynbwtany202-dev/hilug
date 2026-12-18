---
id: "898f81e4-2747-48ba-90d3-43ba21be77e5"
title: "Gemini voice generation: verified Task-mode operating procedure and second test evidence"
description: "Verified Gemini voice workflow: explicit Task mode, real signed-in Chrome, fresh-session retry, single submission, MP3 download, and verification evidence."
status: "active"
created_at: "2026-12-18T19:08:05.365Z"
updated_at: "2026-12-18T19:08:05.365Z"
content_hash: "868e669d527c1357f758233d50c3fcd4ffe9246bc3e2c09bba5f4db3d02bb049"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-556856cf-b144-484b-9f2e-7b0584992e9b"
memory_body_ids:
  []
---

# Verified Gemini voice-generation runbook

## Outcome

A second end-to-end test on 2026-12-18 produced real spoken audio through Gemini in a fresh **Task** session in the user's signed-in desktop Chrome. The downloaded MP3 passed the repository verifier.

| Item | Second verified test | Earlier verified test |
|---|---|---|
| Output | `D:\VideoStudio\projects\_incoming\audio\test-voice-gemini-runbook.mp3` | `D:\VideoStudio\projects\_incoming\audio\test-voice-gemini.mp3` |
| Size | 108,045 bytes | 101,805 bytes |
| Measured duration | 5.40 s | 5.09 s |
| Format | MP3, MPEG-2 Layer III, 160 kbps, 24 kHz, mono | MP3 |
| SHA-256 | `e6e0d6214642aaa9bf093aad9e87c5cf4b775e511e8269943e95e58627800983` | `a8d2cf55e8a4b9a827e9f8403ea874ddfde8c1de9081b2e2291808a0c79874a2` |

The second test requested Puck and the Arabic text «مرحباً، هذا الاختبار الثاني لتأكيد أن أداة الصوت تعمل بسرعة.» Its verifier output was `PASS — real mp3 audio, 5.4s, 108045 bytes` with exit 0. The first test also passed with exit 0. The failures that prompted the workflow were a normal Chat reply refusing audio generation because of service limits, and an earlier attempt that treated an on-page player as proof without downloading a file.

## Operating procedure

1. **Always select Gemini Task mode explicitly** from the composer toggle; do not use Chat. The user stated this requirement repeatedly.
2. **Use the real desktop Chrome window signed into the user's existing profile.** Do not use the DSH `ego` browser, a guest or clean profile, or another account. Follow the current runbook for the profile-picker exception after a Chrome restart.
3. **If the service refuses generation, start a fresh Task session and retry there.** Do not keep retrying in the refused conversation.
4. **Send the Arabic voice request once.** Do not resend because a UI screenshot is slow to update; wait and poll screenshots, or reload the conversation. Reloading is safer than submitting duplicate generation requests.
5. **Download the actual MP3 from the completed audio card.** Observed button labels include `تنزيل ملف MP3` and `تحميل ملف MP3`. Pressing Play is not proof that a deliverable exists.
6. **Hash-check intake and verify the file before reporting success.** Copy the downloaded MP3 to the project input path, confirm SHA-256 matches the source, then run the verifier with the expected duration and a 0.6 s tolerance. Require `PASS` and exit 0.

## Authoritative files and verification command

- Gemini voice runbook: `C:\Users\Admin\.gemini\config\plugins\gemini-voice\skills\gemini-voice\SKILL.md`
- Verifier: `C:\Users\Admin\.gemini\config\plugins\gemini-voice\skills\gemini-voice\scripts\verify-audio.mjs`
- Mirrored project notes: `D:\VideoStudio\integration\dsh\skills\video-studio-director\SKILL.md` and `C:\Users\Admin\.dsh\skills\video-studio-director\SKILL.md`

```text
node "C:\Users\Admin\.gemini\config\plugins\gemini-voice\skills\gemini-voice\scripts\verify-audio.mjs" "D:\VideoStudio\projects\_incoming\audio\<name>.mp3" --expect-seconds <N> --tolerance 0.6
```

## Verification boundary

The verifier checks that the bytes are real MP3 audio and that the measured duration is within tolerance. It does not prove speaker identity or transcription accuracy. Those came from Gemini's audio card, which displayed the requested voice and text in the successful tests. A displayed player alone is not evidence; only the downloaded file and passing verifier are.
