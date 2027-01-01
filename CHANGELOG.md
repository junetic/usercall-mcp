# Changelog

## Unreleased

- `update_study` accepts a preview whose question `text` is up to 50000 characters, and whose `customTransitionCondition` and `mediaDescription` have no length limit, so a guide the preview returns can be saved back.
- A basic study question under five characters is left out of the preview and is not sent back.
- `create_study` and `update_study` accept interview extension, auto-analyze, completion confirmation, email collection, and silent link context. `get_study_preview` returns them. Defaults on create do not change, and an update changes only the settings it sends. `auto_analyze_on_completion` can spend credits and is off by default.
- Screen capture, phone calls, and hidden branding are read only. `create_study` and `update_study` now forward unknown keys, so the Agent API rejects a read-only setting with an explanation instead of it being dropped.
- `get_study_preview` and `update_study` descriptions say how to edit a guide without losing settings: read `workflow_questions` from the preview, change one question, and send the whole list back. The Agent API returns that list. The README has an example, and the research skills give the same steps. `study_media` also replaces an image uploaded in the app. `follow_up_depth` is described as an input shortcut for `followUpCount` and `isAdaptive`, which the preview returns in its place. To change media on one question, also clear `mediaUploadedFile` and `mediaImage`.
- Add `list_interviews`: list a study's finished interviews with paging and filters (`external_id`, `email`, link context, date, length, completion), or pass `call_id` to read one interview with its transcript and participant details. Read-only. Needs the matching Agent API release. The server now has 19 tools.
- Document the interview JSON the Agent API already returns. `simulate_interview`: omit `persona` and the server writes one from the research question (including that the person did not do the thing the study is about); a sent persona (`name` 1–80, `prompt` 1–4000) is used as-is; start is still `status: "running"` plus `simulation_id`; a finished transcript is `role` and `content` only. `review_study` keeps `findings` and adds `suggested_edits` (an `update_study` body, or `null`); send it to `update_study` as-is; nothing is applied. `get_study_status`: zero interviews is `not_started`; `running` means an interview is underway; `next_step` is `update_study` while a ready review still has unapplied edits, and `share` once the guide matches those edits (or there are no edits), a terminal simulation or review exists, and completed interviews are still 0. `create_study` success is HTTP 201. Links are `https://app.usercall.co/interview/...`.
- Document the new study results fields from the Agent API. `get_study_results` returns themes before the interview target is met, with `is_partial` and `analyzed_interviews`; `quote_details` says who said each quote (`call_id`, `external_id`, `link_context`, `email`); `format=full` returns every finished transcript. `get_study_status` and `get_study_results` report `status: "failed"` with `analysis_error` when the analysis stopped.
- Research skills say results are partial, and draw no findings or verdict from them, while `is_partial` is true, which includes a failed analysis. When `analysis_error` is set, they give the user `analysis_error.analysis_url` so a person can retry.
- Tool descriptions, parameter descriptions, and initialize instructions name the research job (churn, onboarding drop-off, failed actions, product assumptions, themes, quotes) and the limits. The first ~512 characters of initialize instructions are that category language plus product facts. Workflow order stays in `skills/run-user-research/SKILL.md`.
- ChatGPT plugin package is 1.1.0, separate from the npm package version. Root skills match the live listing (`run-user-research`, `investigate-product-friction`, `investigate-user-behavior`, `validate-with-users`) plus a `setup` skill that runs after install. `pnpm plugin:check` validates the manifests and writes the submission ZIP. The Claude bundle copies those four research skills and must stay identical.
- Removed the cross-tool order that was written so OpenAI tool search would read a fixed interview sequence from server instructions and from each tool description.

## 0.4.0

- Official MCP Registry metadata: `mcpName` `co.usercall/mcp` and root `server.json`
- Server instructions on initialize: tool order, simulation cap, and human handoff for credits and trigger activation
- Annotations for OpenAI tool search: no tool is open-world, `get_trigger_sdk_setup` is read-only, deletes stay destructive
- Human-readable titles and descriptions that say when to call each tool and how it differs from its siblings
- Add `simulate_interview` and `review_study`. The stdio server now matches the hosted catalog: 17 tools
- `create_study`: `business_context` is optional (`key_research_goal` alone still creates a study); `languages` replaces `language`; add `voice_gender`, `enable_link_context`, and `custom_link_variables`
- `update_study`: add `languages`, `voice_gender`, `enable_link_context`, and `custom_link_variables`; `workflow_questions` is a list of question objects with `text`
- `create_study` tells the agent to simulate before sharing the interview link
- `create_research_trigger` / `update_research_trigger`: add `invite_link_params`
- `update_study` returns the API error body with `http_status`, so a guide update after a failed simulation keeps suggestions
- `get_study_results` returns the API payload. Stay on summary; use full only for a quote
- `create_research_trigger` / `update_research_trigger`: choose `delivery_method` (`intercept` or `webhook`) with `webhook_url` and a write-only `webhook_secret`

## 0.3.0

- Add Research Trigger tools: `get_trigger_capabilities`, `get_trigger_sdk_setup`, `list_trigger_events`, `get_trigger_event_schema`, `list_studies`, `create_research_trigger`, `list_research_triggers`, `get_research_trigger`, `update_research_trigger`, `delete_research_trigger`
- Triggers are always created paused; agents cannot activate (HTTP 409 with `activation_url`)
- Trigger create/update forward unknown conditions to the API, which rejects them with an explanation, instead of silently dropping them
- Add `pnpm test` (tool parity with the hosted MCP via `fixtures/tool-manifest.json`, request mapping, error passthrough), `pnpm smoke:triggers`, and CI
- `run-user-interviews` skill covers the Research Trigger workflow and the "agents cannot activate" rule
- Package the hosted MCP for [cursor.directory](https://cursor.directory): `.mcp.json`, Agent Plugin manifests, Cursor plugin manifest, and `run-user-interviews` skill

## 0.2.0

- Align create/update study tools with Agent API v1 and the hosted catalog at `https://mcp.usercall.co`
- Add `interview_mode` (`voice` | `text` | `voice_and_text`) on create and update
- Add `language: ko` (now `auto` | `en` | `ko`)
- Honor caller `target_interviews` instead of always sending `1`
- Add `update_study` guide fields: `ai_agent_intro_message`, `key_learning_goals`, `workflow_end_message`, `workflow_questions`; allow `study_media: null` to clear
- Add MCP tool titles and annotations
- Surface `checkout_url` on HTTP 402 insufficient credits
- Document hosted MCP as the recommended Claude / ChatGPT / Cursor path; keep this package as the local API-key path

## 0.1.1

- Previous npm release
