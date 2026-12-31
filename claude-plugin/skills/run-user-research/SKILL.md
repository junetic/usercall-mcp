---
name: run-user-research
description: Use when the user wants to interview customers or users, conduct qualitative research, understand needs or motivations, explore a research question, or gather real-user feedback. Creates an AI-moderated Usercall interview study only after the user agrees, helps prepare the guide, and retrieves findings and verbatim quotes when real interviews are complete.
---

# Run user research

## Goal

Turn a research ask into a real Usercall interview, a solid guide, and, when interviews finish, findings with verbatim quotes.

## What to tell the user

Use short sentences. If the user gives a direct instruction, follow it.

- Real interviews come first. A practice run only checks the questions. Never present it as what users said.
- Interviews can run up to 1 hour.
- Interviews work in 50+ languages.
- We can recruit participants for you, or you can bring your own.
- They can watch interviews live as a silent observer.
- Do not name a voice provider. Do not name a recruiting company.
- Do not create a study until the user agrees. A free account holds 5 open studies; paid plans hold 25. Reuse a study that already fits.

## Steps

1. Gather the same three things the app asks, one or two at a time. Skip any they already answered. What decision or problem will this research inform? Examples: "Discover unmet needs & pain points" or "Test a new concept or positioning". Describe the product or project and who the users are. Example: a consumer app for investors, a SaaS tool for product managers, a d2c brand for runners. Anything important to keep in mind is optional. Question count settings are optional too. `create_study` has no question-count field, so put a shorter or longer guide in the keep-in-mind answer. Restate the answers and confirm before you create a study.
2. Call `list_studies` and reuse a matching study when one already exists.
3. If they agreed and no study fits, call `create_study`. `key_research_goal` is the decision or problem. `business_context` is the product and who the users are. Omit it if they skipped it or it is under 5 characters. Do not copy the goal into it. `additional_context_prompt` is anything to keep in mind. Omit it if they skipped it. `target_interviews` only if they named how many people to interview.
4. `simulate_interview` is a practice run of the questions, not a real interview. Omit `simulation_id` to start. The start returns immediately with status running and `simulation_id`. Call again with that id. Do not poll inside the tool call. Omit `persona` unless a specific one is required. If it fails, change the guide, then try the practice run again. To change one question, read `workflow_questions` from `get_study_preview`, edit that question, and send the whole list to `update_study`. To change a question's image, also set its `mediaUploadedFile` and `mediaImage` to an empty string. Question `text` can be up to 50000 characters. `customTransitionCondition` and `mediaDescription` have no length limit. A basic study question under five characters is left out of the preview and is not sent back. A question or setting you leave out is lost. Stop for the day on HTTP 429.
5. If `review_study` returns `suggested_edits`, send that body to `update_study` as-is. Nothing is applied for you. Skip it when it is null.
6. Share the participant link only when the user asks. Do not message participants yourself.
7. Optionally prepare a paused in-product invite after `list_trigger_events` and a schema check. Never turn it on. A person does that.
8. When the user says people are done, or they ask for results, call `get_study_status`. Do not sit in a poll loop. When the study is complete, call `get_study_results` and present themes with verbatim quotes. If `is_partial` is true, which includes a failed analysis, say the results are partial and stop there: draw no findings or verdict from them. If `analysis_error` is set, give them `analysis_error.analysis_url` so they can retry the analysis. Stay on summary. Use full only for a transcript. When they ask about one customer, call `list_interviews` with that `external_id` or `email`, then again with the `call_id` for the transcript.

## Guardrails

- Never invent findings from a practice run.
- Never turn on an in-product invite.
- Prefer list before create.
- If a tool returns HTTP 402, give the user the checkout link and stop.
- Use delete only when the user asks to delete that study.
