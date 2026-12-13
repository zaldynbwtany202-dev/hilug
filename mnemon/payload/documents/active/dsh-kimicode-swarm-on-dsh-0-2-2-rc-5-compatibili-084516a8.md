---
id: "084516a8-7859-40a1-876d-5505d286d2d6"
title: "dsh-kimicode-swarm on DSH 0.2.2-rc.5: compatibility audit and swarm_batch tool contract"
description: "Read-only audit of dsh-kimicode-swarm 0.2.4 against DSH 0.2.2-rc.5 (verdict COMPATIBLE) plus the exact swarm_batch registration, parameter schema, item shape, and /swarm activation gate, with file:line evidence and unverified gaps."
status: "active"
created_at: "2026-12-13T00:43:34.072Z"
updated_at: "2026-12-13T00:43:34.072Z"
content_hash: "502c8173039401fe25d0730e8137ccaa52579e073cf8d168bbd22f6d3f0fabd6"
source_paths:
  []
session_ids:
  - "mnemon-review-v1-89690e2d-c27c-4b47-ac3b-2076dd70e7cf"
memory_body_ids:
  []
---

# dsh-kimicode-swarm on DSH 0.2.2-rc.5 — audit + tool contract

Read-only investigation (no files modified). Two independent read-only subagents: one audited host compatibility, one audited how `swarm_batch` is registered. Environment note: `bash` is blocked by the session sandbox policy (workspace-write without a verification backend), so all evidence came from `read`/`glob`/`grep`; no plugin was actually loaded and no `node -e` probe was run. All paths below are under `C:/Users/Admin/.dsh/profiles/desktop/node_modules/dsh-kimicode-swarm/` unless stated otherwise.

## 1. Host compatibility — verdict COMPATIBLE

- Installed host: `@deepseek-ai/dsh-desktop-runtime` = **0.2.2-rc.5**; all `@deepseek-ai/*` packages pinned to exactly that version, with `schemastery 3.19.0` and `cordis 4.1.0`.
- Plugin under test: `dsh-kimicode-swarm` **0.2.4**.
- `peerDependencies` (package.json:63–73): `dsh-subagent` and `dsh-session` at `^0.2.2-rc.2` — satisfied by rc.5 (same 0.2.2 triple, higher prerelease); remaining peers are `*`. `react ^18.2.0 || ^19.0.0` could not be verified.
- `lib/index.js` imports only 4 host APIs (lines 1–4): `defineTool` (dsh-tools), `z` (schemastery), `appendPluginRecord`/`pluginRecordOf` (dsh-session), `createUserMessage` (dsh-llm). All present in rc.5 export lists.
- Host contracts used are all present in rc.5: `ToolsService.register` requiring `output {schema, render, presentationMeta}`, `WebServer.register` with `{kind:"exact", path, handler}`, `CommandRuntime`, and the `ctx.subagents` surface (`getProvider` 3250, `interrupt` 3120, `sendMessage` 3102, `resolveMaxDepth` 3004, `startActivation` 3018 with `delivery`/`agentPreset`/`agentOptions`) plus events `session/event`, `session/created`, `agent/request-error`, `subagent/end`, `tools/result`. No removed or renamed API found.
- All six `dsh.client.inject` entries exist in rc.5: `dsh-api-remotes`, `dsh-api-session-controller`, `dsh-client-ui-settings`, `dsh-client-ui-tool`, `dsh-client-ui-plugin-manager`, `dsh-client-locale`.
- `cordis.patch.yml` is 5 lines: an `insert` with only `id`/`name`, no version fields.

Why the verdict matters: an incompatibility here would surface as a load-time failure of the whole plugin (no `swarm_batch` at all), not as a runtime error during a batch, so the peer/import check is the cheap pre-flight signal.

## 2. `swarm_batch` registration

- Name `swarm_batch` (index.js:1029), built with `defineTool({...})` from `@deepseek-ai/dsh-tools` (1, 1028), registered via `ctx.tools.register(swarmTool(...))` inside `ctx.effect` (1010). Injected deps: `systemPrompt, tools, subagents, commands, webServer, sessionProjections` (992–999). `isConcurrencySafe: () => false` (1032) — batches never run concurrently with other tool calls.
- Parameters `swarmParameters` (9–58, mirrored in `lib/types/core/types.d.ts:77–130`):
  - `description` — string, **the only `required: true`** (14–18)
  - `fork` — boolean
  - `subagent_type` — string
  - `model` — string
  - `prompt_template` — string (not schema-required, but enforced at execute time when `items` is present)
  - `items` — array
  - `resume_agent_ids` — type `json`, not `object` (a `Record<string,string>` by description)
- No defaults in the schema itself; defaults are behavioral: item type `"coder"` (102, `normalize.d.ts:8`), `requireSwarmMode` true (793), `timeoutMs` 7 200 000 (774), `maxConcurrency` 0, `initialLaunchLimit` 5, `launchIntervalMs` 700 (171–179).
- Item shape (31–53): `oneOf` of `string` and object `{item: string (required), model: string, type: string}` with `additionalProperties: false`; real validation in `normalizeItems` (124–141); type `SwarmItemsInput = Array<string | SwarmItemInput>` (`core/types.d.ts:14`).
- Activation gate: yes. `execute` checks `config.requireSwarmMode.get() && !mode.get(exec.agent.session).active` and throws `SwarmArgsError("Swarm mode is off. Only the user can enable it; ask the user to run /swarm on.")` (1057). State comes from a projection keyed `kimicodeSwarmMode` (639), written as record `plugin:dsh-kimicode-swarm/mode` (638). Toggled by `/swarm on|off|task` (731–768); `trigger:"task"` auto-clears on `turn/end` (663–667). **`get()` always reports off for any session with `origin === "subagent"` (703)** — a child agent can neither enable swarm mode nor bypass the gate.
- Additional confirmed constraints: 2..128 items unless `resume_agent_ids` is set (78–79); `prompt_template` must contain `{{item}}` (81); duplicate prompts rejected (156–159); `fork` cannot combine with `model`/`subagent_type`/`resume` (120–123).

## 3. Unverified / open gaps

- Actual `react` version: `node_modules/react/package.json` is not present inside `app.asar`, so the `react` peer range stays unverified.
- `dsh-client-ui-primitives` and `dsh-client-store` are not node packages — they load through `window.__ModuleLoader__` from the shell's static table (same path used by installed plugins such as `dsh-agent-teams` and `dsh-better-sidebar`).
- `defineTool` accepting boolean `required:true` and `oneOf` inside `items` is supported only by behavioral evidence (the tool is visible in a live session with exactly those six fields and that literal description), not by reading `dsh-tools` source: the second subagent could not locate the package under `profiles/desktop/node_modules/@deepseek-ai`, while the first read it successfully from `app.asar` — a source-access conflict, not a conflicting result.
- No real load test of the plugin. Doing one would need `danger-full-access` or disabling the fail-closed setting in Settings > Plugins > dsh-gitbash-shell; not changed during the audit.
