---
id: "9b4970f1-4f23-49fc-8bec-8e89ff99db2c"
title: "ChatGPT guest image analysis (v3.0): verified workflow and caveats"
description: "Verified guest-mode ChatGPT image analysis workflow, script behavior, profile rotation, and output-quality caveats."
status: "active"
created_at: "2027-01-01T12:54:54.402Z"
updated_at: "2027-01-01T12:54:54.402Z"
content_hash: "5dc4f93c784e92c832a0608378c1cf5139218aaf487f5032d1579b9d73d11923"
source_paths:
  - "_build/cg_guest_analyze.js"
  - "_build/analysis_guest/space-ref-01-space-facts-ref_v3_guest.md"
  - "العقل الداخلي للتصميم/prompt_full_v3.txt"
session_ids:
  - "mnemon-review-v1-eb10cf21-1c40-47c2-b5a3-6b1e3d99c42d"
memory_body_ids:
  []
---

# ChatGPT Guest Image Analysis (v3.0): Verified Workflow

## Purpose and routing

In this project, image generation stays with the signed-in Scene Forge/farm path, while image analysis uses ChatGPT Web as a guest without signing in. The working rule recorded by the completed session is: analyze as a guest via ChatGPT Web and `prompt_full_v3.txt`; when quota is exhausted, rotate to a fresh Chrome profile and remove the old one.

This supersedes the earlier assumption that guest analysis must rely only on the agent's own `read_image`. On 2027-01-01 a guest run successfully attached an image and obtained a full report. The reusable script is `_build/cg_guest_analyze.js`; the project skill `farm-account-scene-forge` was updated to match. This document records the browser workflow, not the visual judgments in any one report.

## Components

- `_build/cg_guest_analyze.js` — launches a fresh guest Chrome profile, opens ChatGPT, attaches one image through the composer, submits the analysis prompt, waits for a stabilized response, and saves the report. Its log reports `rotations=0` for the successful run.
- `العقل الداخلي للتصميم/prompt_full_v3.txt` — the v3.0 Arabic analysis prompt requesting 15 numbered sections and explicit `[Observed]` / `[Inferred]` / `[Measured]` / `[Unknown]` labels. Existing batch documentation for this prompt is managed document `f450dd89-245b-4f81-b21b-3877f6e014b3`.
- `_build/analysis_guest/` — saved guest reports, each with a header identifying source image, model/mode, prompt reference, timestamp, and conversation URL.

## Guest browser behavior that matters

- The guest composer is present on `https://chatgpt.com/`. In the observed page it was `textarea#mobile-composer-prompt` and the add button was labelled `Add files and more`.
- Open the plus menu and choose the item whose visible text is **`Add photos`**. That entry was available in guest mode and the upload succeeded.
- Do not key the automation on `Upload from computer` or assume every upload-looking entry is gated. In the same guest menu, `Add files. Log in to use.`, `Create image. Log in to use.`, and `Deep research. Log in to use.` were separately marked as login-only. The first failed guest attempt used the wrong menu-item detection and stopped with `add-photos menu item not visible`; inspecting the actual menu labels resolved it.
- A successful attachment appeared as `Remove file: cg_one.png`. That chip, followed by a submitted conversation URL and a completed saved report, is the evidence that guest image upload worked in this run.

## Profile lifecycle

- Use a fresh temporary guest Chrome profile for this workflow rather than the user's normal profile or the signed-in generation account.
- On refusal/quota, rotate to a new guest profile with a fresh fingerprint and remove the superseded temporary profile. The failed attempt rotated from its original temporary profile to a fresh one and removed the old directory.
- The successful run did not need a quota rotation. Automatic recovery specifically from a quota/refusal response was therefore not independently exercised in this checkpoint; do not report it as tested.
- Only remove temporary profiles created by this workflow. The successful run's `cg_guest_rot1_1798807913432` directory was still listed after the run; do not assume a successful run automatically deletes its profile.

## Verified run (2027-01-01)

- Input: `output/space-ref-01-space-facts-ref.png`.
- Log evidence: `START guest analysis ... promptChars=4501`; fresh guest profile ready; attachment chip observed; prompt sent at 12:52:22; `DONE chars=13881 heads=16 ... rotations=0` at 12:53:05, process exit code 0.
- Saved report: `_build/analysis_guest/space-ref-01-space-facts-ref_v3_guest.md` (551 lines, 22,633 bytes). A separate inspection found all 15 requested numbered section headings.
- The script's `heads=16` count and the separate 15-section check use different counting scopes; use the saved-report check when deciding whether all requested sections are present.

## Quality caveat

The prompt asks for a compact report of roughly 3,500–5,000 characters and treats more than 5,500 as unacceptable, yet the saved guest response contained 13,881 characters. Thus the run proves the guest attachment/extraction pipeline works; it does not prove the model obeyed the requested length budget. A successful `DONE`, expected heading count, or exit code 0 is not a full quality gate.

Reports are ChatGPT's visual interpretation. Treat its classifications, inferred intent, estimated colors/dimensions, and design verdicts as analysis claims rather than project measurements, and label them accordingly when reusing them.
