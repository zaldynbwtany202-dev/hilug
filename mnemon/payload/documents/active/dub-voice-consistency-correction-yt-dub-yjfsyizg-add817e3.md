---
id: "add817e3-804d-4ec5-a15f-88d36b6db8bf"
title: "Dub voice-consistency correction: yt-dub-yJfsYizgxfw — lines 001/002 frozen as voice reference"
description: ""
status: "active"
created_at: "2027-01-01T21:33:10.723Z"
updated_at: "2027-01-01T21:33:10.723Z"
content_hash: "91c6f43b3a93232679a4b574f7009b92e39b60dc621eae1438fdd1c2cedd74dc"
source_paths:
  - "projects/yt-dub-yJfsYizgxfw/audio/lines_egy"
  - "projects/yt-dub-yJfsYizgxfw/script/chat_batch.mjs"
  - "projects/yt-dub-yJfsYizgxfw/logs/auditions.jsonl"
session_ids:
  - "mnemon-review-v1-578b592e-a2de-4966-90cc-6b664c7843d3"
memory_body_ids:
  []
---

# Dub voice-consistency correction: yt-dub-yJfsYizgxfw (Iapetus)

Complements active handoff document `e5019370-1ecd-47b4-a087-75e18e0afb7f` (project state, batch technique, mix pitfalls). This records only the user's later correction and its consequences.

## User feedback after preview 1 (2027-01-01)

- The dub's voice was good at the start of the segment, then changed and became bad, and sync was poor (user: «الصوت في بداية المقطع كان جيد ثم تغير واصبح سيء ايضا المزامنة سيئة», then «اريد نفس الصوت لي في الثواني الاولى»).

## Evidence

- Line durations vs slots (`audio/lines_egy/*.mp3`): 001 dur=12.89 ratio=0.715, 002 21.08/0.893, 003 12.85/0.739, 004 18.97/1.004, 005 8.46/0.872, 006 12.4/0.861, 007 10.11/0.674, 008 18.36/0.883, 009 14.48/0.641. Lines 001/003/007/009 were rushed (ratio 0.64–0.74) → bunched speech then silence gaps.

## Decisions locked in

- **Voice reference = lines 001 and 002 as already rendered.** They are kept verbatim and must never be regenerated; the voice the user approved is whatever 001/002 sound like.
- Every regenerated line (003–009) and every remaining line (010–029) must reuse the exact voice prompt of line 001 (Egyptian man, ~40s, calm bass, rambling/thinking-out-loud) plus an explicit target duration in seconds per line to prevent TTS rushing.
- Diagnosed cause of drift: per-line generation with weaker prompts let the model wander off the Iapetus character; fix is prompt pinning, not a new voice.

## Environment recovery note

- Overnight the dedicated Chrome profile closed → `ECONNREFUSED 127.0.0.1:9222`. Recovery: relaunch with `--remote-debugging-port=9222 --remote-allow-origins=* --user-data-dir=C:/Users/Admin/.gemini/gemini-voice-browser --profile-directory=Default`, reopen the original Gemini conversation tab (e.g. `https://gemini.google.com/app/<id>`); CDP then worked. TTS quota still showed `QUOTA_OR_DISABLED`; persistent per-minute retry script runs in background until quota returns, then regenerates 003–009 and continues 010–029.
