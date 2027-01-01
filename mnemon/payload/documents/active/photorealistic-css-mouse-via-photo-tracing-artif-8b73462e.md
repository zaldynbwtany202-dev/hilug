---
id: "8b73462e-a3de-4bca-8fc3-f0ab2028b7b8"
title: "Photorealistic CSS mouse via photo tracing: artifacts and provenance boundary"
description: "Photorealistic CSS mouse variant made by tracing a locally generated photo; artifacts, verification and the disclosure boundary versus from-scratch procedural drawing."
status: "active"
created_at: "2027-01-01T14:31:24.867Z"
updated_at: "2027-01-01T14:31:24.867Z"
content_hash: "bd8aacdfe50d5559caa0aa0930882b1a5371d8273f06f8d98a23829e97350187"
source_paths:
  - "output/procedural-css-art/mouse-portrait/mouse-photo-css.html"
  - "output/procedural-css-art/mouse-portrait/preview_mouse_photo_css.png"
  - "output/mouse-photo/output/mouse-01-realistic-house-mouse.png"
  - "output/procedural-css-art/mouse-portrait/draw_mouse.py"
session_ids:
  - "mnemon-review-v1-944dbb9e-3450-4a1c-a29c-3d05712d043a"
memory_body_ids:
  []
---

# Photorealistic CSS mouse by photo tracing: artifacts, checks, and provenance boundary

Follow-up to the from-scratch mouse handoff `a81e9b89-747d-4ee6-9b7b-390522fdeb55` and the workflow/realism boundary note `458a52a4-d08f-4902-b2e2-db000fd4427a`. Those documents cover the analytic generator and the skill; this note records only the later photorealism request and its photo-traced deliverable.

## Request and outcome

After seeing the analytic mouse, the user asked for a completely realistic image made with code («اريد صورة واقعية تماما هل فهمت بالكود»). The response produced a photographic-looking CSS portrait, but its realism came from tracing a locally generated photorealistic source photo, not from procedural equations. The final handoff disclosed that provenance explicitly and kept the two techniques separate.

## Artifacts (all under `output/`)

- Traced CSS deliverable: `procedural-css-art/mouse-portrait/mouse-photo-css.html` — standalone offline HTML, 800×450, 104 tiles, pure CSS `box-shadow` pixels; verifier read 8,513,466 bytes.
- Chrome preview: `procedural-css-art/mouse-portrait/preview_mouse_photo_css.png` — 567,989 bytes.
- Source photograph: `mouse-photo/output/mouse-01-realistic-house-mouse.png` — 1672×941, 3,125,809 bytes, generated locally through Scene Forge (`mouse-photo/scene-forge.config.json`, `mouse-photo/scenes.json`). This is a generated source image, not a user-supplied photo.
- From-scratch comparison: `procedural-css-art/mouse-portrait/draw_mouse.py` → `mouse.html`, 800×450, 6,370,055 bytes, 156,003 fur strands. It stayed illustrative; do not present it as photographic.

## Workflow that produced the realistic CSS

1. Generate or otherwise obtain a detailed local photographic source (here Scene Forge wrote the PNG above).
2. Run `output/procedural-css-art/trace_photo.py` to sample that local image with Pillow and emit tiled CSS pixels.
3. Independently verify tile count, pixel coverage, colour count and absence of external/image references, then inspect the Chrome preview before delivery.

The tracing run reported `trace exit=0 time=1.5s`, `chrome exit=0`, 104 tiles and 360,000 colours. The corrected verifier reported `tiles 104 colors 360000 bad_refs [] bytes 8513466` and `VERIFY PASS`; an earlier assertion expecting `px == 360001` failed and was corrected, not waived. The generation log's byte count differed by two from the verifier's read; cite the verifier's measured size for the file on disk.

## Reusable boundary and reporting rule

- CSS-only output is not the same claim as from-scratch procedural drawing. `mouse-photo-css.html` contains no `<img>`, SVG, links, embedded bitmap or data URI, but every pixel encodes a sampled photograph. Say both parts plainly: pure-CSS final artifact, photo-traced origin.
- Do not claim analytic fur/shading reached photographic realism; this checkpoint's evidence says the opposite. If the user insists on photorealism without any bitmap sampling or image model, treat that as an unmet constraint requiring a different rendering approach, not as something `trace_photo.py` satisfies.
- Keep the analytic generator and traced variant as separate named outputs so later work does not misattribute provenance.
