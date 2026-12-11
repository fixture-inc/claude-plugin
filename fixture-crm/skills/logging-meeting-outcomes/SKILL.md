---
name: logging-meeting-outcomes
description: Records what happened in a customer Meeting or call in Fixture CRM as a Note, a Deal update, and follow-up Tasks. Use when the user shares call notes or a recap, says a Meeting just ended, or asks to log, update, or file something in Fixture.
---

# Log a Meeting's outcome in Fixture

These steps change the user's CRM, so propose every write and make it only after the user confirms. If the Fixture connector's tools are not available, ask the user to connect Fixture from the plugin's Connectors list.

1. Find the records. Use `fixture_search` with the customer or company name, or `fixture_read_meetings` (`action=list`) for a recent Meeting, then read the Account, Contacts, and Deal with their `fixture_read_*` tools (`action=get`). Ask the user to choose when more than one record matches; never pick one by guess.
2. Draft the changes and show them to the user in one list before writing anything:
   - one Note with the decisions, objections, and next steps, attached to the Deal, or to the Account when there is no Deal;
   - Deal changes the conversation supports, such as a new Stage, amount, or close date;
   - one follow-up Task per committed next step, with a title, due date, and owner.
3. After the user confirms, write the changes:
   - Note: `fixture_manage_notes` with `request.action="create"`, `entity_type`, `entity_id`, and `content`.
   - Deal: `fixture_manage_deals` with an `items` entry `{action: "update", record_id, changes}`. Get Stage IDs from `fixture_read_pipelines` (`action=list`) and use only fields the tool's schema lists.
   - Tasks: `fixture_manage_tasks` with `request.action="create"` and `changes` holding `title`, `due_date`, `assignee_id` (`"me"` is not valid here; use a User ID from `fixture_list_users`), and the linked `entity_type` and `entity_id`.
4. Reply with what changed and the IDs or links the tools returned. When a write fails, report the tool's error message and leave the other changes as they are; do not retry with guessed values.

Do not delete records while logging an outcome. Deletion uses `fixture_delete_record` and only when the user asks for it by name.
