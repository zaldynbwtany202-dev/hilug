---
id: "9845a979-4080-45a8-8f02-8652ac6fc19c"
title: "Gemini voice duration retiming: 48.72 s to 40.08 s verified MP3"
description: "Observed Gemini narration retiming technique to bring an overshooting audio take within target duration, with verified output metadata."
status: "active"
created_at: "2026-12-18T20:44:08.038Z"
updated_at: "2026-12-18T20:44:08.038Z"
content_hash: "e164775e648c05bf87707b9caeec36642aedc6c0f4f702ea1d66c8d68a9b15bc"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-9322e882-4118-46d8-b4a4-9f212c0f453d"
memory_body_ids:
  []
---

# Gemini voice: correcting an overshooting narration duration

## Evidence from the completed lunar-narration run

- **Request:** formal Arabic narration about the moon, voice **Puck**, target about **40 seconds**, generated in Gemini **Task** mode.
- **First downloaded MP3:** `moon_narration_puck.mp3`, 974,445 bytes. The verifier measured **48.72 s**, about **21.8%** over the 40 s target. The intake copy `D:\VideoStudio\projects\_incoming\audio\moon-ar-puck-48s.mp3` was removed after the shorter result passed.
- **Correction:** a follow-up asked Gemini to speed up the same text slightly. The resulting audio card was downloaded as `moon_narration_puck_40s.mp3`.
- **Delivered file:** `D:\VideoStudio\projects\_incoming\audio\moon-ar-40s-puck.mp3`, **801,645 bytes**, SHA-256 `98bfc6c3dead15bdb24fc7a3e483a4f7c805f90880b649166f2f3a8fce62e228`.
- **Verification:** `PASS — real mp3 audio, 40.08s, 801645 bytes`; measured error against 40 s was **0.2%**.

## Reusable procedure

When Gemini's completed narration overshoots the requested duration, request that Gemini retime (slightly speed up) the take inside Gemini, then download the new card's actual MP3, copy it into the project intake folder, and rerun the duration verifier. Do not treat the edited player as a deliverable. This observation covers one successful retime; the checkpoint does not preserve the exact retime prompt, voice parameters, or whether any tempo controls were changed. Speaker identity and wording were not independently verified here.

## Related records

- Existing workflow and base verification rules: managed document `898f81e4-2747-48ba-90d3-43ba21be77e5` (Task mode, signed-in Chrome, fresh-session retry, hash-checked download, verifier).
- Local runbook updated by the parent: `C:\Users\Admin\.gemini\config\plugins\gemini-voice\skills\gemini-voice\SKILL.md`.
