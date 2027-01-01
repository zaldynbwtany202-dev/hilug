---
id: "a11c455a-2faa-47ac-8af8-01c167a22c84"
title: "ChatGPT farm OTP recovery (zemail srcdoc) and Scene Forge reference-image run notes"
description: "Workaround for zemail OTP extraction failure via iframe.srcdoc and OpenAI about-you gate during account provisioning, plus verified Scene Forge reference-image (refs) generation and PowerShell Tee-Object false-exit-code caveat."
status: "active"
created_at: "2027-01-01T11:21:26.606Z"
updated_at: "2027-01-01T11:21:26.606Z"
content_hash: "b356538508ceab46298acbd26c6352286d3f3bf05a5ff3ec084cb76e00f1c7de"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-8bcb1c3d-e6bc-4f91-92a5-3edb627e5103"
memory_body_ids:
  []
---

# ChatGPT farm OTP recovery (zemail `srcdoc`) and Scene Forge reference-image notes

Observed 2027-01-01 in workspace `C:\Users\Admin\Pictures\العقل تصميم الصور`. Related prior Scene Forge notes: document `5e17b1bc-83ad-47b7-902f-91d6d2b5b349` (session troubleshooting; does not cover the items below).

## 1. zemail OTP failure in `enter-code-now.js` (root cause + workaround)

- Symptom: farm signup reached `https://auth.openai.com/email-verification`, resend loops ran 3 attempts, every poll logged `email opened but no code yet`, then `FAILED: no-code` and a `cdp-timeout:Page.captureScreenshot` error.
- Root cause (verified by DOM inspection): `zemail.me` now renders the opened message body inside an isolated `<iframe srcdoc="...">` (and its `body.innerText` snippet stops at email CSS before the code). Page HTML also contains internal Livewire email IDs (6-digit-looking numbers in `wire:key="email-<id>"` / `selectedId === <id>`), which are **message IDs, not OTP codes** — do not regex bare 6-digit numbers off the outer page HTML.
- Working extraction: read the message `iframe` element's `srcdoc` attribute and search the 6-digit code inside the decoded HTML text/body. Ignore inner empty helper iframes (`srcdoc=""`).
- After submitting the OTP code, OpenAI redirected to `https://auth.openai.com/about-you` requiring **Full name** (`input[name=name]`) and **Age** (`input[name=age]`) then Continue. Filling both and submitting navigated to `https://chatgpt.com/`.
- Reliable provisioning checks used by the script tail:
  - Session check: `fetch('/api/auth/session').then(r=>r.json())` → `j.user.email` (`OUT` if absent).
  - Readiness check: presence of `.ProseMirror` composer on `chatgpt.com`. Do **not** rely on `/backend-api/me` for email — it returns an empty email even for healthy accounts (comment in script tail).
- Saved account line goes to the farm CSV via `appendAccount` (`ChatGPT,<email>,NONE,Book Author,30,<date>,Temp email (zemail.me) - single-profile; temp account`). Keep Chrome/profile open when subsequent Scene Forge runs reuse that profile.

## 2. Scene Forge reference image (`refs`) — verified working

- Passing the reference image path in a scene's `refs` field in `scenes.json` successfully attached the photo to the ChatGPT composer.
- Confirmation log lines: `Attached <file> — chip confirmed by the page.` and `composer attachment chips 1/1`, followed by image capture via `watcher:reply` (~20s generation, ~25s total pass; output PNG `1672x941`, valid PNG signature).
- Run layout used: standalone run config under `_build/forge_run/` (`scene-forge.config.json` + `scenes.json`), `profileDir` pointed at the fresh farm profile (`D:\book the end of world\.profile4`), Chrome CDP port `9423`, `autoSignup: false`. `doctor` confirmed `signedIn: true` and `ready: true`.
- **PowerShell exit-code trap:** running `node "D:\scene-forge\bin\scene-forge.js" run --json 2>&1 | Tee-Object ...` in PowerShell reported `[exit code: 1]` with `NativeCommandError` because `[info]` lines on **stderr** were treated as NativeCommandError. The JSON events showed `run_complete: ok=true, complete=true` and the PNG file was verified on disk. Trust the JSON `run_complete` event and output-file checks, not PowerShell's pipeline exit code with `2>&1`.
- Note: model `kimi-k3.2-flash` cannot read image inputs (`does not declare image input`); visual content of generated PNGs was not verified in-session, only file integrity/signature and page attachment confirmation.
