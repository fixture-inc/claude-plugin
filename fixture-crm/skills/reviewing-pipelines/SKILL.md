---
name: reviewing-pipelines
description: Reviews a Fixture Pipeline with Stage totals, material Deals, and open follow-ups. Use when the user asks how their Pipeline or forecast looks, which Deals need attention, or wants a weekly or monthly Pipeline review.
---

# Review a Pipeline and follow-ups

These steps use the Fixture connector's tools. If they are not available, ask the user to connect Fixture from the plugin's Connectors list.

1. Call `fixture_read_pipelines` with `action=list` to identify the requested Pipeline. Ask the user to choose when more than one could match.
2. Call `fixture_read_pipelines` with `action=snapshot`, the selected `pipeline`, and `include_stage_totals=true`. Follow `nextCursor` while you need more rows, and say so when you summarize a partial page. Report the dollar values the tool returns, not integer cents.
3. Read the Deals that drive the totals with `fixture_read_deals` (`action=get`). For change over time, use `fixture_pipeline_delta`, `fixture_time_in_stage`, or `fixture_stage_conversion`.
4. For follow-ups, call `fixture_read_tasks` with `action=summary` and `assignee_id=me` for the user's own Tasks, or `action=list` with a Deal as the linked entity for that Deal's Tasks. Say whether a count covers the user or the whole Organization.
5. Summarize Stage totals first, then the Deals that need attention and why, then open follow-ups. Cite returned record IDs or links. Keep recorded facts separate from your assessment.

Moving Deals or creating Tasks changes the user's CRM. Offer those changes and make them only after the user agrees; the `logging-meeting-outcomes` skill covers how.
