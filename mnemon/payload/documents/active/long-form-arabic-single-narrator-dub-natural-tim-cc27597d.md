---
id: "cc27597d-1ac9-44bb-bc4f-9bf3a2d12f1b"
title: "Long-form Arabic single-narrator dub: natural-timing rebuild and warm cinematic remaster"
description: "Reusable natural-timing Arabic single-narrator dub rebuild: warm cinematic voice chain, bed ducking, mastering settings, and verified output evidence."
status: "active"
created_at: "2026-12-24T21:10:42.703Z"
updated_at: "2026-12-24T21:10:42.703Z"
content_hash: "89843a29c62abb5983cdf9f10f69f0a2d07db87c7534cebe817de7f0d2b7c72f"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-f81dd2aa-6db6-45fe-9619-ce6af6039c1c"
memory_body_ids:
  []
---

# Long-form Arabic single-narrator dub: natural-timing rebuild and warm cinematic remaster

## Scope and outcome

Project: `D:/VideoStudio/projects/yt-dub-5aR-5cNABAI` (48 Arabic Fusha narration lines in `script/lines.json`). An earlier delivered dub was rejected by the user for voice quality. The completed checkpoint rebuilds the narration and final mix without automatic tempo fitting, then replaces the source audio while copying the video stream.

Delivered file: `D:/VideoStudio/output/yt-dub-5aR-5cNABAI/yt-dub-5aR-5cNABAI_ar.mp4`.

Observed final container: 351.514 s, 53,837,680 bytes; video AV1, 1920x1080 at 59693/1000 fps, ~1.025 Mb/s; audio AAC stereo 48 kHz, ~192 kb/s. This is the single-narrator, natural-timing counterpart to managed documents `f3749521-12d1-4385-bff2-15f1994cca27` (multi-voice absolute-time alignment) and `5cbc2ac9-6ada-4e3b-90fc-40b1b33d5bd9` (short voice-only handoff).

## Why the pipeline changed

- A longer native voice take made the original slot layout overflow; diagnostics showed 20 overflow lines and then zero overflows after rebuilding at natural pace. The final check reported `OVERFLOWS 0 []`.
- The earlier mastering path and alternates were auditioned using duration, median f0, spectral centroid, and band energy measurements. These are useful for detecting dullness or boomy tone, not for proving naturalness or listener preference.
- The accepted build keeps the narration at natural speed and adjusts tone presence instead: more chest/bass weight and warmth, less upper-mid harshness, gentle treble presence, compression, and a subtle synthetic hall tail. This is the rationale for a cinematic narrator sound rather than a loud, bright read.

## Implemented mix (`script/build-mix.mjs`)

The final reviewed script uses `audio/voice.wav`, the isolated instrumental bed `audio/stems/source_(Instrumental)_UVR-MDX-NET-Inst_HQ_3.wav`, and `audio/hall_ir.wav`. Intermediates live in `audio/_build/` (`filter.txt`, `mix_pre.wav`, `loudnorm.json`, `final_mix.wav`).

1. **Voice tone and dynamics:** resample mono voice to 48 kHz float; high-pass at 50 Hz; bass +5 dB at 95 Hz; peaking EQ +2.5 dB at 150 Hz, -1.5 dB at 280 Hz, +0.8 dB at 2.6 kHz; treble +0.5 dB at 6.5 kHz. Compress at threshold 0.025, ratio 5, 5 ms attack, 100 ms release, makeup 3, then blend dry and compressed signal with weights 0.75/0.4.
2. **Cinematic space:** split the voice into sidechain, reverb input, and dry paths. Convolve the reverb path with the hall impulse (`afir`, wet only) and sum dry plus wet convolution at weights 1 and 0.14; limit at 0.89 with 5 ms attack / 80 ms release.
3. **Bed and ducking:** bed gain defaults to +3 dB and duck ratio to 3. Key the bed from the processed voice with `sidechaincompress` (threshold 0.03, ratio 3, attack 15 ms, release 350 ms, makeup 1). Sum voice and ducked bed with normalization off, trim to program duration, and limit at 0.891251. CLI switches support no-duck, mix-only, and mux-only work.
4. **Master:** measure `mix_pre.wav` with `ebur128`; apply dynamic gain bounded to +/-12 dB toward -16 LUFS, then a 0.75 limiter and 48 kHz stereo 24-bit output. Checkpoint run: pre-master -21.9 LUFS, gain +5.9 dB, final mix -16.3 LUFS with true peak -2.0 dBFS. The final MP4's independent loudness pass reported LRA 4.6 LU and true peak -2.1 dBFS.
5. **Mux:** copy the source video stream unchanged, encode only the mastered mix as AAC 192 kb/s, 48 kHz stereo, faststart, audio language `ara`, with an Arabic title. `build-mix.mjs` also runs ffprobe and prints `MUXED` details.

## Verification evidence and limits

- Final `audio/voice.wav` is a rebuilt natural-pace take (checkpoint summary: raw old Charon take); voice diagnostics showed median f0 ~134.5 Hz, centroid ~542 Hz, RMS ~-20.6 dB, voice peak -1.0 dBFS. `mix_pre.wav` measured f0 ~100.4 Hz, centroid ~429 Hz, RMS ~-22.0 dB. The script has no pitch-shift filter, so do not attribute the lower measured f0 to pitch shifting; it is a diagnostic of the processed mix.
- Source and delivered output video-stream MD5 both `83cfa94c07a83aeb1755a31586572c40`. Full decode exited 0. These checks cover stream preservation and integrity, not artistic quality.
- An attempted ASR pronunciation check failed because `faster_whisper` was not installed. Translation fidelity, pronunciation, and subjective voice improvement therefore remain unverified by the supplied evidence; the delivered claim rests on the chosen processing and objective media/loudness checks.

## Operational caution

Gemini batch automation was not reliable in this run: `script/chat_batch.mjs` hit a disabled composer/possible quota, and its prompt-receipt guard failed with `036: composer did not receive prompt (len 0)` after earlier lines had been produced. Do not treat a batch start as completion of every line. The successful rebuild instead used a verified raw take from the existing voice workflow; future reruns should verify a complete 48-line raw narration before rebuilding the master.

Related background: professional-dubbing workflow evidence is recorded in managed document `eed63f21-69cf-4e93-9ee2-6de178534315`.
