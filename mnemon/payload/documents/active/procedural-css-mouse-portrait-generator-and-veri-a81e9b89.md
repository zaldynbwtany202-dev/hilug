---
id: "a81e9b89-747d-4ee6-9b7b-390522fdeb55"
title: "Procedural CSS mouse portrait: generator and verification handoff"
description: "Handoff for the from-scratch procedural CSS mouse generator, its verified output, and anchor-plus-shadow pixel accounting."
status: "active"
created_at: "2027-01-01T14:26:20.264Z"
updated_at: "2027-01-01T14:26:20.264Z"
content_hash: "3840bd8ed94fa05e86f392e27e5fb92aecb12c9867e0a473cad7db619d9fad4b"
source_paths:
  - "output/procedural-css-art/mouse-portrait/draw_mouse.py"
session_ids:
  - "mnemon-review-v1-4ec6a06b-c588-46fa-8bca-4c81dfeea456"
memory_body_ids:
  []
---

# Procedural CSS mouse portrait: generator and verification handoff

Related workflow document: `458a52a4-d08f-4902-b2e2-db000fd4427a` (Procedural CSS art skill: verified workflow and realism boundary). This note records only the new mouse implementation and its verification correction.

## Artifact

- Generator: `output/procedural-css-art/mouse-portrait/draw_mouse.py`.
- Output: `output/procedural-css-art/mouse-portrait/mouse.html` — standalone offline CSS art, 800×450, 360,000 pixels, 6,370,055 bytes.
- Preview: `output/procedural-css-art/mouse-portrait/preview_mouse.png` (435,432 bytes).
- Built from scratch on the user's request «انشئ صورة فار باستخدام التقنية الكودية» with no input image and no image generator.

## How it is drawn

- Analytic geometry for body, ear, tail, feet, nose, eye and whiskers; no bitmap input or tracing.
- Fur is composited from 156,003 strands with varying direction, length and colour; the base is analytic shading.
- Iteration used smaller drafts (`mdraft.html`, `mdraft2.html`, 480×270 logical grid, 129,600 pixels) for about 4.5 s renders. The final run reported an internal grid of 1600×900 and rendered in 29.3 s to the 800×450 output.
- All pixels are still emitted as one CSS `box-shadow` per pixel across 104 `<i>` tiles; the output contains no images, SVG or external links.

## Verification gotcha and passing check

- Each tile's origin pixel is painted by that element's `background`, and is deliberately excluded from its `box-shadow` list. Therefore the correct final accounting is `shadow_px 359896 + anchor_px 104 = 360000`, not 360,000 shadow entries.
- A first verifier expected 360,000 shadow pixels and failed; an earlier count of 360,001 also failed. The corrected independent check reported `tiles 104 shadow_px 359896 anchor_px 104 unique_px 360000 bad_refs []` and `VERIFY PASS`.
- Reuse this anchor-plus-shadow accounting for future 64 px-tile procedural renders; do not weaken it to a loose lower bound.

## Realism boundary

- The procedural mouse is an illustrative/rendered drawing, not a photograph. Analytic shading and fur strands did not reach photographic realism in this pass; the final handoff stated that explicitly.
- Earlier in the same project, photographic-looking CSS pixels came from `output/procedural-css-art/trace_photo.py`, which samples a local source image via Pillow. That is tracing, not from-scratch procedural drawing; keep the two modes distinct when describing results.
- `output/procedural-css-art/cat-portrait/draw_cat_v2.py` remains the analytic cat attempt; `SKILL.md` was not modified to add these modes.
