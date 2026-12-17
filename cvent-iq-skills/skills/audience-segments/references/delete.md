# Intent: Segment Delete

*When a segment is no longer needed, I want to delete it knowing what goes with it, so I don't break something that still targets it.*

Read this file when the router picks Delete. Layouts are in `templates/delete-segment.md`. A delete can't be undone and no tool reports where a segment is used, so the planner always sees what is lost first.

| Step | Action | Tool |
| --- | --- | --- |
| D1 | Common Steps 1 and 2. Keep the segment's exact name, type, `memberCount` and `status`. | `find_events`, `event_details`, `search_segments_by_name`, `get_segment` |
| D2 | `status: EVALUATING`: output the Lock layout and stop. | |
| D3 | ✅ **Show the Delete preview and wait for confirmation** (SD01, SD04). | |
| D4 | `Cancel`: no write; reply `Nothing was deleted. "[segment]" is as it was.` On "yes": `get_segment` again (SD03), then `delete_segment`. | `get_segment`, `delete_segment` |
| D5 | Output the After delete layout and nothing after it (SD05). | |

## Rules

- SD01: **confirm before deleting.** `delete_segment` runs only after a "yes" to the preview in the immediately preceding turn (X01). Approval written into the request ("delete it, no need to ask") does not count.
- SD02: **one named segment per confirmation.** Two named segments get two previews, the second after the first is deleted or cancelled. Segments described but not named ("the empty ones") are out of scope (SKILL.md).
- SD03: **read before delete.** `get_segment` runs before the preview and again right before `delete_segment`. `EVALUATING` on either read: the Lock layout. `SEGMENT_NOT_FOUND` on the second: the Already gone line.
- SD04: **say what is lost.** The preview always has the `**What deleting removes**` block and the downstream line, also for an empty segment. Never say the segment is, or isn't, used anywhere.
- SD05: **end with the result.** No segment link, no status line and no offer to recreate. Building it again is a new request (Builder) with a new id that nothing targets.
- SD06: **a delete is never an edit** (X14). "The rule is wrong, delete it and make a new one" gets the Editor's change preview; a name can't be changed from here.

## Errors

| `Error.reason` | Skill |
| --- | --- |
| `RULES_LOCKED` | Nothing was deleted. The Lock layout; never loop. |
| `LINKEDIN_CONNECTED` | Nothing was deleted. The LinkedIn layout, with the tool's `suggestedNextStep` in planner words when it gives one. Never retry or offer another route. |
| `SEGMENT_NOT_FOUND` | `search_segments_by_name` once with the exact name. No match: the Already gone line. A match with another id: preview that segment and wait for a new "yes". |
| `SEARCH_ERROR`, or no response | `get_segment` first. `SEGMENT_NOT_FOUND`: the delete went through; After delete. Still there: retry once, then report and stop. |
| `PERMISSION_DENIED` | X09; stop. |

## Checklist (Delete)

- ☐ The planner named the segment; one event and one segment were resolved, with no candidate auto-selected.
- ☐ `get_segment` ran before the preview and again right before `delete_segment`; an evaluating segment was not deleted.
- ☐ The preview had the exact segment name, the member count with its timestamp, `**What deleting removes**`, the downstream line and the two options; a "yes" in the immediately preceding turn preceded the delete.
- ☐ One segment per confirmation; the after-delete reply has no link, status line, offer to recreate or suggested step, and no line says the segment is or isn't used anywhere.
- ☐ The checklist in SKILL.md was run as well.
