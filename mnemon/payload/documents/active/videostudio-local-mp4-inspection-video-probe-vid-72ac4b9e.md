---
id: "72ac4b9e-9c9e-40b5-92f6-0b7d2f9c71ea"
title: "VideoStudio local MP4 inspection: video_probe, video_index limits, and video_storyboard output"
description: "Verified behavior of video_probe, video_index, and video_storyboard on a local VideoStudio MP4, with frame counts, compact-grid settings, and offline transcript caveats."
status: "active"
created_at: "2026-12-19T16:46:12.478Z"
updated_at: "2026-12-19T16:46:12.478Z"
content_hash: "cea0577641c8ed901d434497e1513602f88ce49ce088560fe2a14d541a0406a8"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-e3803205-6dfb-407f-be95-a9eccc944173"
memory_body_ids:
  []
---

# VideoStudio local MP4 inspection: verified tool behavior

Tested 2026-12-19 on the local HyperFrames motion export `D:\VideoStudio\output\vs-e2e-hyperframes-20261217\motion-diag-export.mp4`, with no ASR and no external services.

## video_probe: accepts local files

Returned metadata: duration **2.50 s**, **1080x1920**, **30.00 fps**, aspect 0.563, rotation 0, h264, container `mov,mp4,m4a,3gp,3g2,mj2`, **no audio**, no subtitles. The tool noted it had analysed the 0–2.5 s window before (last on 2026-12-19 10:12); with no audio track, the transcript is empty and the grid is visual only.

## video_index: rejects local files

The call failed with: video_index only accepts a Bilibili video — a BV id (`BV1xxxxxxxxx`) or a `bilibili.com/video/BV…` link — and pointed to `video_storyboard` for anything else, since it decodes locally. **Zero** frames/storyboards were extracted. Do not spend a video_index call on local VideoStudio outputs.

## video_storyboard: works locally and offline

A minimal run with `transcript:"off"` succeeded:

- **Output:** one grid image `storyboard-1.png`, **420x756**, holding **4 frames on 1 image** over the 0.00–2.50 s window; compact strategy, each cell 210x369 px, about 200 vision tokens. ffmpeg 9.1-essentials build.
- **Cells (frame = cell midpoint):** 00:00.00–00:00.63, 00:00.63–00:01.25, 00:01.25–00:01.88, 00:01.88–00:02.50. All 4 of 4 cells shown.
- **Motion:** `motion=0.3`, `cuts=0`; largest gap 0.6 s at 00:01.56–00:02.19. A gap has no sampled frame inside it, which does not mean nothing happened there.
- **Delivery:** the sheet came back as an inline image in the tool response; no separate on-disk storyboard path was returned. The `path` field was the source video path. Do not promise a saved PNG path for the sheet.
- **Transcript caveats:** `transcript:"off"` means nothing was listened to or transcribed; it is not evidence that the video lacks speech. For this file, video_probe separately reported no audio track. Cells had no OCR labels (`""`), so the visual description came from viewing the sheet.

## What the sample sheet showed

Reported from the parent's view of the sheet: a near-static title card on a dark navy background, yellow circle upper right, blue circle lower left, text "Motion Export", "DSH × CLAUDE MOTION" and "1080×1920 | 30 fps | real MP4". The first cell had no title; it appeared in cells 2–4 (a simple reveal).

## Related record

Managed document `4914c8d5-5378-43e0-9ff6-714e4e182552` covers importing the two VideoStudio MCP servers into DSH and connector verification quirks; it does not cover these `video_*` calls.
