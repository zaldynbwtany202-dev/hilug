---
id: "f3749521-12d1-4385-bff2-15f1994cca27"
title: "Long-form Arabic multi-voice dub mix: timeline alignment and verified delivery"
description: "Long-form Arabic multi-voice dub mix: observed truncation, absolute-time alignment design, and verified final media evidence."
status: "active"
created_at: "2026-12-22T14:08:17.231Z"
updated_at: "2026-12-22T14:08:17.231Z"
content_hash: "f2020fc3a9a337bce1035233bf8cc5b363f93dc15777acbfb5da0997df40738f"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-c2bbee44-baef-4340-a201-48b8818fa56e"
memory_body_ids:
  []
---

# Long-form Arabic multi-voice dub: mix alignment and verified delivery

## Scope and result

Completed checkpoint for project `yt-dub-DFo15Grp0G8`: an Arabic Modern Standard multi-voice dub over the original Russian-language video's music and effects. This note records the audio-mix engineering evidence and the delivered file; it is not a transcript, translation review, or listening-quality report.

- Delivered file: `D:/VideoStudio/output/yt-dub-DFo15Grp0G8/yt-dub-DFo15Grp0G8_ar.mp4`
- Size: 185,050,407 bytes; container duration 450.420688 s.
- Video: original VP9 stream, 1920×1080 at 30 fps, duration 450.367313 s, reported bitrate about 3.087 Mb/s. It was stream-copied: source and output video-stream MD5 both reported as `8a59fec8755577a5ece0881d05de0e4e` (this is a stream hash, not a whole-file hash).
- Audio: Arabic (`language=ara`), AAC stereo, 48 kHz, about 192 kb/s, measured duration 450.420687 s.
- Final loudness check: integrated −16.1 LUFS, LRA 6.0 LU, peak −1.6 dBFS. Full-file decode exited 0.
- Decoded-output placement check: all 17 voice chunks present at their scheduled starts; `bad 0`.
- Assistants' final voice mapping: Puck for narrator/wolf, Fenrir for pig, Kore for fox.

## Documented mix defect and implementation handoff

The project build script is `D:/VideoStudio/projects/yt-dub-DFo15Grp0G8/script/build-mix.mjs`; timeline input is `script/chunks.json`; rendered voice chunks live in `audio/chunks/`; build intermediates go to `audio/_build/`; final audio is `final_mix.wav`.

An intermediate diagnostic build in this checkpoint produced `final=267.604979` s even though its pre-master signal measured `pre=450.420688` s. A prior directory listing likewise showed `final_mix.wav` at 77,070,336 bytes versus 172,961,636 bytes for `mix_pre.wav`. This is concrete evidence of severe timeline truncation before the corrected delivery; the bounded checkpoint does not preserve enough version history to identify every individual edit responsible.

The pipeline revision excerpted at checkpoint event 1660 explicitly keeps each placed voice on the full program timeline:

1. For each available chunk, resample/format to 48 kHz stereo float, adjust tempo and gain, limit, trim, and reset timestamps. Schedule its start with `adelay=delays=${ms}:all=1`, where `ms` comes from the chunk's absolute timeline start.
2. Pad the delayed voice to the full program duration with `apad=whole_dur=${TOTAL}` before mixing. The code comment explains the intent: prepend silence in-stream so PTS stays at zero, and pad each input so `amix` retains the timeline.
3. Sum the 17 voices with `amix=inputs=N:normalize=0:dropout_transition=0`, pad/trim to `TOTAL`, then split into a sidechain key and dry voice bus.
4. Duck the bed against the voice key (`sidechaincompress`, checkpoint values threshold 0.03, ratio 3, attack 15 ms, release 350 ms) and sum dry voices plus ducked bed with `normalize=0`, trim to `TOTAL`, then limit. A no-duck branch is also present.
5. Master to −16 LUFS / −1.5 dBTP target settings with two-pass `loudnorm`; mux into the original video using stream copy for video and AAC for audio.

The checkpoint's last full file display stops at line 104 and does not reproduce the entire final filter graph. Check the retained project script before reusing exact runtime values; the durable design lesson is absolute-time placement plus padding each contributor to the full program length, followed by end-to-end duration and placement verification.

## Verification that matters for dubbed timelines

- Probe both streams, not only the container: in the intermediate bad build the finished audio was much shorter than the source video. Container duration alone or a successful mux exit is insufficient.
- After final mux, decode the delivered output and run per-chunk level checks around each scheduled start/end. The preserved check reported `OK` for C1–C8, N-AB, N-C, N-D, N-E, N-F1, N-F2, D1, D2, and N7.
- Check video-stream hash against the source to confirm no video re-encode or substitution while remuxing.
- Measure integrated loudness, LRA and peak on the delivered audio, and run a full decode error check.

## Limits and related knowledge

Technical/timing checks and assistant's result do not establish human-verified pronunciation, translation accuracy, speaker identity, or absence of audible artifacts. No full human listening pass was reported.

Related earlier project document: `5cbc2ac9-6ada-4e3b-90fc-40b1b33d5bd9` covers a short voice-only Arabic dub; this note is a distinct long-form, multi-speaker, music-and-effects mix.
