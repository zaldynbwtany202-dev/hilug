---
id: "458a52a4-d08f-4902-b2e2-db000fd4427a"
title: "Procedural CSS art skill: verified workflow and realism boundary"
description: "Verified workflow, environment gotchas, artifacts and realism boundary for the installed procedural-css-art skill."
status: "active"
created_at: "2027-01-01T14:11:58.302Z"
updated_at: "2027-01-01T14:11:58.302Z"
content_hash: "323e5b8fd12f79d171d59732d1e4716d7e09f2c5fa4e5468737487fc5d561f94"
source_paths:
  - "output/procedural-css-art/sunset-test/draw.py"
  - "output/procedural-css-art/sunset-test/sunset.html"
  - "output/procedural-css-art/cat-portrait/draw_cat.py"
  - "output/procedural-css-art/cat-portrait/cat.html"
session_ids:
  - "mnemon-review-v1-28185190-9360-47db-a8d9-933490322927"
memory_body_ids:
  []
---

# Procedural CSS art: installed skill and verified rendering workflow

## Installed capability

- Local skill: `C:\Users\Admin\.dsh\skills\procedural-css-art\SKILL.md`.
- Installed at the user's request and visible in the session skill catalog as `procedural-css-art`.
- It generates original artwork from mathematical functions, one CSS `box-shadow` pixel per sample, tiled into standalone offline HTML. It forbids image models, downloaded art, bitmap sampling, tracing, canvas, SVG, scripts or data URLs inside the output.

## Operating procedure

1. Apply the skill directly when the user asks for it; do not substitute an image generator or pause to discuss the approach.
2. Put each scene in its own directory under `output\procedural-css-art\<scene>\`. Start from the skill's tiled writer, but replace the sunset scene and its helpers for the requested subject.
3. On this machine `py` and `python` are not on PATH. Run the renderer with the bundled runtime:
   `C:\Users\Admin\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe`.
4. Keep the tiled writer's exclusive-create behavior and 64 px tiles. At 800×450 the verified layout is 104 tiles covering 360,000 pixels.
5. Verify the generated HTML independently: tile count, exact origins, covered pixel count, one `<i>` per tile, self-containment, and expected byte size. Then open the real file in Chrome for visual inspection; headless screenshots worked with `C:\Program Files\Google\Chrome\Application\chrome.exe`.
6. Deliver the standalone HTML, editable scene source and preview image, reporting actual dimensions, size and checks.

## Gotchas observed

- The skill template's `clamp(t)` accepts one argument. Custom scene code that calls `clamp(value, low, high)` fails with `TypeError: clamp() takes 1 positional argument but 3 were given`. Add a bounded clamp helper or rewrite those calls before rendering.
- Final renders are CPU-heavy: the sunset took about 32 s and the cat portrait about 94 s. Use lower-resolution drafts while iterating.

## Verified artifacts (2027-01-01)

- Sunset self-test: `output\procedural-css-art\sunset-test\` — `draw.py`, `sunset.html` (6,369,929 bytes), previews at 800×450 and 390×844. Render reported 360,000 pixels; verification found 104/104 tiles and full coverage; Chrome inspection passed at native and narrow widths.
- Cat portrait: `output\procedural-css-art\cat-portrait\` — `draw_cat.py`, `cat.html` (6,370,081 bytes), `preview_800x450.png` (217,322 bytes). Render took 93.8 s; verification passed with 104 tiles and 360,000 covered pixels. The scene is custom mathematical code for orange tabby fur, green slit-pupil eyes, pink nose, whiskers, chest fur and a bokeh background.

## Realism boundary

The user asked for a realistic cat image using this tool. The delivered result was explicitly described as a semi-realistic procedural painted portrait, not a photograph. Structural checks prove a complete, renderable CSS output; they do not prove photographic realism. Keep this distinction in future requests and do not route around the skill's no-bitmap/no-image-model rule to claim a photo.
