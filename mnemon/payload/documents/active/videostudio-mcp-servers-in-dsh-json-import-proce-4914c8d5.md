---
id: "4914c8d5-5378-43e0-9ff6-714e4e182552"
title: "VideoStudio MCP servers in DSH: JSON import procedure, tool counts, and verification quirks"
description: "How the two VideoStudio MCP servers (openmontage-local, cozyclay-video-studio) were imported into DSH via mcp_connector_import_json, their exact stdio config, verified tool counts (5 / 27), and the connector-tool-call quirks hit while verifying."
status: "active"
created_at: "2026-12-13T18:16:44.331Z"
updated_at: "2026-12-13T18:16:44.331Z"
content_hash: "b03856ccf074509994a8be170a402a4e8fe54f9866e5ea1bbd7e0c6735b7f23d"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-e8479795-5a71-4482-b2a1-2b9fab322f97"
memory_body_ids:
  []
---

# VideoStudio MCP servers in DSH

Outcome: both VideoStudio MCP servers are imported into the DSH Host as global stdio connections and verified read-only. No DSH restart, no provider/model/profile change, no previous connection touched, no media generator or cloud service invoked.

## Import path (do not edit the connector DB directly)

Use the native Host management tool `mcp_connector_import_json` once, with `scope = global` and the `mcpServers` JSON body. JSON import registers **local** connections only — it does not publish to any marketplace. The two connections are stored under keys `json-openmontage-local` and `json-cozyclay-video-studio` (the `json-` prefix is added by the importer).

## Working configuration (paths on D:)

`openmontage-local` — type stdio, command `cmd.exe`, args `["/c", "D:\VideoStudio\tools\openmontage-mcp.cmd"]`, cwd `D:\VideoStudio\integration\dsh\openmontage-mcp`, env:
- `VIDEO_STUDIO_ROOT=D:\VideoStudio`
- `OPENMONTAGE_ROOT=D:\VideoStudio\core\openmontage`
- `VIDEO_STUDIO_PYTHON=D:\VideoStudio\runtime\venvs\openmontage\Scripts\python.exe`
- `PYTHONPATH=D:\VideoStudio\core\openmontage`
- `PYTHONIOENCODING=utf-8`

`cozyclay-video-studio` — type stdio, command `cmd.exe`, args `["/c", "D:\VideoStudio\tools\cozyclay-mcp.cmd"]`, cwd `D:\VideoStudio\projects\cozyclay-mcp`, env:
- `COZYCLAY_PROJECT_ROOT=D:\VideoStudio\projects\cozyclay-mcp`
- `COZYCLAY_LIVE_PORT=5184`

## Verified tool inventory

| Connection | Status | Tools |
|---|---|---|
| `openmontage-local` | connected, health `ok` | 5 |
| `cozyclay-video-studio` | connected, health `ok` | 27 |

openmontage (5): `audio_mixer`, `audio_probe`, `subtitle_gen`, `video_stitch`, `visual_qa`.
cozyclay (27): `live_status`, `describe_scene`, `describe_shot`, `describe_camera_move`, `frame_shot`, `set_camera`, `mark_camera_move`, `add_character`, `place_character`, `remove_character`, `focus_character`, `add_scene`, `switch_scene`, `place_object`, `update_object`, `remove_object`, `group_objects`, `apply_batch`, `sculpt_object`, `compare_sculpt`, `import_mesh`, `open_project`, `save_project`, `capture_frame`, `render_prompt`, `studio_commands`, `studio_run`.

## Verification quirks worth remembering

- **`host-tools-pending` is transient.** The first `mcp_connector_status` read right after import shows status unknown with diagnostic `Host 状态观测 / host-tools-pending` ("background tool discovery in progress"). A re-read seconds later shows `已连接` / `可用性确认 / ok`. Do not treat the first read as a failure or re-import.
- **`mcp_connector_tools_list` needs the composite ids**, not the friendly names: `connectorId="__json__"` plus `connectionKey="json-openmontage-local"` (or `json-cozyclay-video-studio`). Passing the bare server name as `connectorId`, or the prefixed key alone, returns "连接器 … 不存在或当前工作区不可见". These composite params are what make the count reliable.
- tools_list output is **truncated** for large servers (cozyclay prints 10 names then `… 还有 17 个`); there is no expand parameter. Use the Host-registered tool names (or `mcp_connector_tool_search`) to enumerate the remainder.
- `mcp_connector_tool_search` reads the last successful tool cache; 0 matches for a query does not mean tools are missing.

## Read-only smoke test evidence

- `mcp__openmontage-local__openmontage_audio_probe` on `D:\VideoStudio\output\hypit-local-smoke-test.mp4` → `success: true`, `error: null`: 2 s duration, 6,984 bytes, bit_rate 27,936, container `mov,mp4,m4a,3gp,3g2,mj2`, 2 streams, audio `aac` 48 kHz stereo, bit_rate 2,317, execution 0.61 s, `cost_usd: 0`, no artifacts.
- `mcp__cozyclay-video-studio__live_status` → literal reply `No live editor connected; using in-memory state.` The cozyclay server is alive and answering, but no CozyClay editor is open on port 5184, so `describe_scene`/`capture_frame` operate on default in-memory state rather than an editor scene. Start the editor on 5184 before trusting scene/camera reads.
