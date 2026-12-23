---
id: "eed63f21-69cf-4e93-9ee2-6de178534315"
title: "AI Studio Apps dubbing attempts and the professional-dubbing skill"
description: "Evidence that fresh AI Studio Apps sessions do not reset TTS quota or expose direct TTS in Build, plus the professional-dubbing skill created for all future dubbing work."
status: "active"
created_at: "2026-12-23T17:26:51.872Z"
updated_at: "2026-12-23T17:26:51.872Z"
content_hash: "c0f06dd7d16ca398b7f48dc46b9ded7bda7d0c4b90c1d207bda4f35ceca53816"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-8dac056e-8894-4694-9987-84d27c8c3c34"
memory_body_ids:
  []
---

# AI Studio Apps dubbing attempt and the `professional-dubbing` skill

## Outcome

- The user rejected the older shared Arabic audio studio and asked for **Google AI Studio Apps, using a brand-new session for every attempt**. They then asked for a professional dubbing skill to be created and used on every dubbing request.
- Skill created: `C:\Users\Admin\.dsh\skills\professional-dubbing\SKILL.md`. A standing rule to load and follow it at the start of any video-dubbing request was recorded in the parent session (runtime memory is not editable from this review).

## What the new-session attempts proved (evidence, 2026-12-23)

1. **A fresh AI Studio Apps session does not reset TTS quota.** Session `43f14edc-fa31-4b69-b294-7fc401faa603` (asked to build a small app that emits the Arabic MP3) built the app but produced no audio: the agent reported the free daily quota was exhausted for `gemini-3.8-flash-lite-tts` and the pro TTS model (**10 requests/day**, renewing in roughly 14–15 hours) and suggested a billed API key. App link returned: `https://ais-dev-7jej7zctwq542fzpia7f6a-766592305969.europe-west3.run.app`.
2. **Build mode has no direct TTS tool.** Fresh session `81f094e6-7b41-4168-b2d0-d4555006f967`, prompted to generate the MP3 directly without creating an app, server, or API key, replied after 13 s that no direct text-to-speech tool is available in that environment. So a new session alone is not a working generation route for Build.
3. A later try of the same prompt landed back on the existing studio app, showing that precise prompting is needed to stay in a new session.
4. Helper used for UI-driven submission: `D:\VideoStudio\projects\yt-dub-DFo15Grp0G8\script\helium_send.mjs`.

## Skill contents (as reported by the parent)

- Natural-voice principle: no automatic speed-up or clipped words; adjust Arabic wording to fit scene duration.
- Line/character table, timing control, overlap prevention.
- User's routing rule: AI Studio Apps in a **new session each time**, never the old studio app.
- Honest handling of quota/429 without paid usage.
- Merging, ducking, loudness level, and final video verification.

## Related existing procedures

- Verified Gemini Task-mode voice generation and MP3 verification: managed document `898f81e4-2747-48ba-90d3-43ba21be77e5`.
- Bot-first automation route and caveats: `45ae670a-f9a4-467b-bedf-e5fa6a022406`.
- End-to-end Arabic YouTube dubbing handoff and verification boundary: `5cbc2ac9-6ada-4e3b-90fc-40b1b33d5bd9`.

## Verification boundary

The quota and capability statements are the AI Studio agent's own replies observed in the page, not independently metered API results. The `professional-dubbing` skill was created and registered; later attempts still need to demonstrate a successful audio generation path.
