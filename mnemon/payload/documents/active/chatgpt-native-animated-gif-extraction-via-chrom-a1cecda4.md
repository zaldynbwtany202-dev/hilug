---
id: "a1cecda4-82a8-4892-aa1f-9ed2f7f939cb"
title: "ChatGPT native animated GIF extraction via Chrome CDP"
description: "Correction to Scene Forge GIF assumptions: extract ChatGPT's native animated GIF from rendered blob via CDP, with evidence and working file paths."
status: "active"
created_at: "2026-12-24T12:42:57.142Z"
updated_at: "2026-12-24T12:42:57.142Z"
content_hash: "985cf1f49aed78836de5bbc4bb6ca05939db505c58a86df6cfe730d4873ad2e3"
source_paths:
  - "cdp.mjs"
  - "expr.js"
  - "extract_gif.mjs"
  - "output/chatgpt-cat-yarn.gif"
  - "output/cats-slideshow.gif"
session_ids:
  - "mnemon-review-v1-bf5b0624-bad2-4ae6-b838-18fd4bb6e357"
memory_body_ids:
  []
---

# Native animated GIF extraction from ChatGPT image mode

Observed 2026-12-24 while producing a cat GIF in `C:\Users\Admin\.dsh-research`. This is a correction/addendum to the Scene Forge document `5e17b1bc-83ad-47b7-902f-91d6d2b5b349`: that document is right that **Scene Forge's automated run saves static PNGs**, but that does not mean ChatGPT cannot generate an animated GIF. An earlier assistant incorrectly concluded it could not, built a Pillow slideshow from the five PNGs, and the user corrected the approach.

## Key lesson

- ChatGPT image mode can generate a real animated GIF directly inside the conversation. Check the existing conversation for a generated GIF before substituting a locally assembled slideshow.
- A Pillow/GIF assembly from separate PNGs is only a fallback; it is not the same deliverable as ChatGPT's native animated GIF.
- Do not rely solely on Scene Forge run logs for GIF availability: the GIF was already present in the user's open ChatGPT conversation, outside the Scene Forge output folder.

## Working extraction procedure

1. Confirm the ChatGPT conversation has produced a GIF: inspect the rendered image elements. The working case exposed an image with `alt: "Generated GIF 1"` and a `blob:` source, alongside ordinary generated PNGs.
2. Use the already-running automation Chrome with its DevTools endpoint. In this session Chrome was listening on `127.0.0.1:9423`; helper `cdp.mjs` was created to talk to that endpoint and evaluate a page expression supplied through `expr.js`.
3. Read the GIF bytes from the rendered blob, not from a screenshot or thumbnail: the verification result was `image/gif`, size 781237 bytes, magic bytes beginning `47 49 46 38 39 61` (`GIF89a`), dimensions 439x387.
4. Save those bytes to the project output folder. `extract_gif.mjs` was created for this and wrote `C:\Users\Admin\.dsh-research\output\chatgpt-cat-yarn.gif`.
5. Independently verify the saved file by parsing it (for example with Pillow): observed 9 frames, 1440 ms total duration, infinite loop, 439x387, GIF89a.

## Relevant files

- `C:\Users\Admin\.dsh-research\cdp.mjs` — Chrome DevTools connection helper.
- `C:\Users\Admin\.dsh-research\expr.js` — page-expression input used during inspection.
- `C:\Users\Admin\.dsh-research\extract_gif.mjs` — saved the rendered blob as a GIF file.
- `C:\Users\Admin\.dsh-research\output\chatgpt-cat-yarn.gif` — verified native animated GIF (781237 bytes; 439x387; 9 frames; 1.44 s; loop forever).
- `C:\Users\Admin\.dsh-research\output\cats-slideshow.gif` — earlier locally assembled fallback, 720x405, 45 frames, 11.2 s; not a ChatGPT-generated GIF.
- Related document: `5e17b1bc-83ad-47b7-902f-91d6d2b5b349` (Scene Forge config, session troubleshooting, Pillow assembly).

## Boundaries

- The observation proves ChatGPT's web image mode can surface a native animated GIF; it does not prove Scene Forge's automation API can save one.
- Blob URLs and conversation/session state are ephemeral; re-inspect the live page rather than reusing old URLs. Do not copy cookies, tokens, passwords, or account details into notes.
