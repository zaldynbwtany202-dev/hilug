---
id: "5cbc2ac9-6ada-4e3b-90fc-40b1b33d5bd9"
title: "30-second Arabic YouTube dubbing: verified voice-only MP4 handoff"
description: "Verified workflow and evidence for producing a 30-second Arabic-dubbed MP4 with original video preserved, Gemini narration, and timeout caveat."
status: "active"
created_at: "2026-12-21T18:00:50.815Z"
updated_at: "2026-12-21T18:00:50.815Z"
content_hash: "2c7bb64d22141fd9b1f639e9196c25a68722efb70d5d1176123ee8370fd97942"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-8b57c325-a715-491f-b1ab-aa48729e7cdf"
memory_body_ids:
  []
---

# Short-form Arabic YouTube dubbing: verified voice-only handoff

## Outcome

- **Request (Arabic):** dub only 30 seconds of `https://www.youtube.com/watch?v=nTuh-eUTLYQ`.
- **Delivered video:** `D:\VideoStudio\output\yt-dub-nTuh-eUTLYQ\nTuh-eUTLYQ-ar-dub-30s.mp4`, 7,394,207 bytes.
- **Narration track:** `D:\VideoStudio\projects\yt-dub-nTuh-eUTLYQ\audio\dub-ar-puck.mp3`, 601,485 bytes; formal Arabic, Puck voice, requested through Gemini Task mode.
- **Project workspace:** `D:\VideoStudio\projects\yt-dub-nTuh-eUTLYQ` (frames, audio, and helper scripts).

## What was verified

- Final container is **30.000 s**, with H.264 video at 1920×1080, 30 fps, and AAC audio at 48 kHz stereo. Closed captions were not part of this deliverable.
- The video stream was copied without re-encoding: source and output video-stream MD5 both `40c35f8d352157591763944efcaa9ecb`. This checks the video payload, not the full-file hash.
- Gemini audio passed `verify-audio.mjs` with exit 0: real MP3, **30.07 s** against a 30 s target (0.2% error), about 160 kbps, 24 kHz.
- Final audio loudness measured **−17.0 LUFS integrated**, true peak −2.3 dBTP, LRA 2.4 LU.
- These checks establish media integrity, duration, stream preservation, and loudness only. They do not independently establish translation fidelity, speaker identity, or pronunciation quality.

## Reusable procedure and pitfalls

1. Obtain the source and isolate the first 30 seconds; keep the source video stream intact and replace the original audio with the new narration.
2. Generate a roughly 30 s Arabic take with `gemini-voice-bot.mjs` as the first route, following the verified Task-mode procedure in managed document `898f81e4-2747-48ba-90d3-43ba21be77e5` and automation caveats in `45ae670a-f9a4-467b-bedf-e5fa6a022406`. When a take overshoots, the retime procedure in `9845a979-4080-45a8-8f02-8652ac6fc19c` applies.
3. **Do not equate a bot timeout with absent audio.** On this run the bot logged `FAIL: Timed out waiting for new MP3 from Gemini` after its bounded wait (50 s in that invocation). A page check later found the new completed response and its own downloadable MP3. Inspect the completed latest response before regenerating; regenerating wastes a generation and can create a different take.
4. A helper script (`poll-voice.mjs` in the project) inspected the signed-in Gemini page for resource links and response state, and the verified bytes were saved to the project audio path. The installed generator also contains a fallback for audio exposed only through a Canvas player's `blob:` iframe (reads the MP3 from its `<audio>` element); that fallback was not needed to verify this delivered file. Treat any signed download URLs as temporary credentials and never store them in project notes.
5. Always verify the saved MP3's actual bytes and measured duration, then mux it with the selected source video slice and remux/encode audio as AAC for MP4. Re-probe the final file and compare the source/output video-stream hashes. Example commands are not preserved in the checkpoint; derive them from the actual local tools rather than copying invented flags.

## Deliberate scope choice

The delivered mix contains **narration only**, with the original English audio and any original background music absent. The parent disclosed this to the user and offered a later version retaining background music or changing voice/dialect. If original music or ambience is wanted, keep it as a separate stem and lower it under the new voice instead of remuxing the original mixed audio at full level.

## Related project records

- Gemini Task-mode operating procedure and verifier: `898f81e4-2747-48ba-90d3-43ba21be77e5`.
- Voice bot automation and its latency/verification boundaries: `45ae670a-f9a4-467b-bedf-e5fa6a022406`.
- Retiming an overshooting Gemini take: `9845a979-4080-45a8-8f02-8652ac6fc19c`.
