---
id: "e5019370-1ecd-47b4-a087-75e18e0afb7f"
title: "Dub handoff: yt-dub-yJfsYizgxfw — Egyptian dialect, voice Iapetus (K), 9/29 lines, quota retry"
description: "Handoff state for the Egyptian dub of yJfsYizgxfw: Iapetus voice chosen, 9/29 lines done, quota-blocked, CDP batch technique and mix pitfalls."
status: "active"
created_at: "2027-01-01T20:41:43.764Z"
updated_at: "2027-01-01T20:41:43.764Z"
content_hash: "f32164b7c90372c8e158a0703ea188bc1d6c7fd23f82c9c383741ee15bd37c32"
source_paths:
  - "projects/yt-dub-yJfsYizgxfw/script/audition_egy.mjs"
  - "projects/yt-dub-yJfsYizgxfw/script/chat_batch.mjs"
  - "projects/yt-dub-yJfsYizgxfw/logs/auditions.jsonl"
session_ids:
  - "mnemon-review-v1-0de6c1c5-03b8-44d4-b797-526cb9544254"
memory_body_ids:
  []
---

# Dub handoff: yt-dub-yJfsYizgxfw — Egyptian dialect, voice Iapetus, 9/29 lines done

## Project state at checkpoint (2027-01-01)

- Project root: `D:\VideoStudio\projects\yt-dub-yJfsYizgxfw`; source video ~170 s preview target, full program ~8:25.
- User auditioned 11 voices in two batches (A–F: Schedar, Charon, Gacrux, Orus, Fenrir, Puck; G–K: Kore, Zephyr, Alnilam, Enceladus, Iapetus) with the same Egyptian test sentence, all generated through the signed-in Gemini Task conversation over CDP 9222.
- **User chose voice K = Iapetus** ("عفوي مسترسل" / thinking-out-loud character). User's requirement for this dub: a human, non-repeating, previously-unused voice with its own voiceprint ("بصمة صوتية خاصة") — do not reuse voices from earlier dubs.
- All 29 lines were rewritten in professional Egyptian colloquial (`OK 29 lines rewritten in Egyptian dialect, voice=Iapetus`); generation log `logs/auditions.jsonl`.
- Lines 001–009 rendered to `audio/lines_egy/*.mp3` (WAV downloaded, ffprobe-verified, ratio vs slot 0.64–1.00). Lines 010–029 blocked: Gemini composer disabled by temporary TTS quota; background retry script waits and resumes automatically. After completion: full mix with ducked instrumental bed `audio/stems/source_(Instrumental)_UVR-MDX-NET-Inst_HQ_3.wav` (no tempo fitting), mux with video copy, final QA.

## Reusable batch technique (`script/audition_egy.mjs`, `script/chat_batch.mjs`, 108 lines each)

CDP (port 9222) against the real signed-in Gemini tab, WebSocket Runtime.evaluate for state, `Input.insertText` + coordinate mouse click on the send button, duplicate-prompt detection in composer, idempotent resume by matching the prompt key as the last query, DOM audio-player `src` download via `Network.loadNetworkResource` with `includeCredentials: true` + `IO.read` streaming, ffprobe duration validation before rename, JSONL logging.

Key guardrails that proved necessary:
- After sending, confirm the prompt appears as the last query before retrying; a "submission not confirmed" failure must not resend (duplicate avoidance) — the script exits and the resume path detects the already-sent prompt.
- Disabled `[contenteditable]` composer = TTS quota exhausted; poll until it returns instead of erroring out.
- `Emulation.setFocusEmulationEnabled` focus emulation plus periodic re-focus keeps the composer usable during long waits.
- Preview mixing failures to avoid: bash globbing on `(Instrumental)` parentheses needs quoting; this ffmpeg build lacks `filter_complex_script` support — use inline `-filter_complex`; per-line inputs are `[N:a]highpass=f=55,volume=4.5dB,adelay=<ms>:all=1[aXXX]` → `amix` (normalize=0) with the ducked bed, `alimiter=limit=0.89`, then mux `-c:v copy`.

## Related managed documents

- `eed63f21-69cf-4e93-9ee2-6de178534315` — AI Studio Apps quota evidence and the professional-dubbing skill.
- `cc27597d-1ac9-44bb-bc4f-9bf3a2d12f1b` — natural-timing rebuild and warm cinematic remaster mix chain (prior project).
- `898f81e4-2747-48ba-90d3-43ba21be77e5`, `45ae670a-f9a4-467b-bedf-e5fa6a022406`, `5cbc2ac9-6ada-4e3b-90fc-40b1b33d5bd9` — verified Gemini Task voice route, bot-first automation caveats, Arabic dub handoff.
