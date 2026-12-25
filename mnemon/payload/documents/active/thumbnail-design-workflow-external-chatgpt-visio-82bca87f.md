---
id: "82bca87f-a762-4209-8992-c43f0c6b03d0"
title: "Thumbnail design workflow: external ChatGPT vision critic and reference-clan grounding"
description: "Reusable closed-loop thumbnail workflow using contact sheets, ChatGPT vision critique over CDP, Scene Forge reference-guided generation, and measured Arabic typography overlays."
status: "active"
created_at: "2026-12-25T18:01:39.167Z"
updated_at: "2026-12-25T18:01:39.167Z"
content_hash: "bdf2fa1145ecb1595de740d59bfa2e70bd45147ed931fe7aecd626fbb9d8a2b7"
source_paths:
  - "ثامبنيل_قوة_التركيز/vision_critic.js"
  - "ثامبنيل_قوة_التركيز/vision_audit/ask_chatgpt_vision.js"
  - "ثامبنيل_قوة_التركيز/دروس_المحرك_الثامبنيلي_v2.md"
  - "ثامبنيل_قوة_التركيز/scenes_v3.json"
session_ids:
  - "mnemon-review-v1-c477ab0f-5358-4086-8ba3-ee338d9a0e36"
memory_body_ids:
  []
---

# Thumbnail design with an external vision critic (observed 2026-12-25)

## Why this exists
The agent's active model could not inspect images directly and initially designed thumbnails from text reports/numeric scores. That produced literal schoolbook metaphors (lens, prism, pillars, rope ball) and clean 3D shapes on an ivory void that the user strongly rejected. Using ChatGPT's signed-in vision via CDP as an external creative director fixed the taste gap.

## Reusable workflow
1. **Build contact sheets of real references and failures.** Encode the user's top reference images as `R01..R24` on one labeled sheet and the rejected attempts (`FAIL_A..D`) on another. Ask the vision model for:
   - honest visual description of the references (medium, lighting, texture, typography);
   - 3–4 named visual "clans" with reference numbers;
   - specific visual reasons the failed attempts look cheap/clipart-like;
   - one concrete concept with layout, hex palette, Arabic title placement/size, and an English generation prompt.
2. **Drive ChatGPT vision through CDP (port 9423).** Reuse `D:/scene-forge/src/browser/cdp` and `ChatGPTProvider` from `D:/scene-forge/src/providers/chatgpt` (`provider.attachPanels(files)`, `provider.typePrompt(prompt)`), click the Send button via `Runtime.evaluate`, and poll the last `[data-message-author-role="assistant"]` until its text is unchanged for 3 checks (~3.5s apart) and no visible Stop button exists. Note: assistant innerText starts with `"ChatGPT said:"`. Work in a root `https://chatgpt.com/` tab for a fresh conversation.
3. **Generate with reference images passed as style/lighting/texture references**, not just text prompts (Scene Forge supports this).
4. **Run a closed-loop critique round** on candidate contact sheets (raw + finished text overlays), then apply only targeted typographic/compositing edits rather than regenerating good art.
5. **Reusable script:** `C:\Users\Admin\Pictures\العقل تصميم الصور\ثامبنيل_قوة_التركيز\vision_critic.js` (external critic runner) and `ثامبنيل_قوة_التركيز\دروس_المحرك_الثامبنيلي_v2.md` (project lessons file). Final 1920×1080 deliverables were saved under `ثامبنيل_قوة_التركيز\final\`.

## Visual findings from this user's reference library (qualitative, re-verify for other libraries)
- Winning references clustered into three clans:
  1. Dramatic human photography: a real person in an emotional state, warm cinematic key light, deep teal/petrol shadows, motion-blurred surroundings.
  2. Expressive cinematic painting: visible brush texture, deep symbolic color (e.g., large painted eye with inner flame).
  3. Bold editorial design: high-contrast B&W macro eye + a single terracotta/red block + integrated strong Arabic title (ref R04).
- Literal metaphors explaining the concept ("explaining focus") scored worse than scenes that make the viewer *feel* the mental state.
- For composited Arabic text at 1920×1080: keep safe margins from edges, let the dominant word lead (e.g., «التركيز» width ~25–27%, «قوة» font size ~15–20% smaller so it reads as a lead-in), warm ivory `#F2E8D5`, minimal shadow, soft low-opacity scrim (~10–15%) instead of a visible dark block, and omit decorative UI-like bars above words.
- Image models can sometimes render correct connected Arabic directly inside the artwork, but every result must be visually checked; otherwise composite text programmatically with measured widths.

## Environment gotcha
`python` is not on PATH in Git Bash. Use the bundled runtime: `C:\Users\Admin\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe` (Pillow available).

Related document: `5e17b1bc-83ad-47b7-902f-91d6d2b5b349` (Scene Forge config, CDP/ChatGPT session troubleshooting, bundled Python runtime).
