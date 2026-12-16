# Intent: Segment Builder

*When I know who my event is for, I want to describe my audience groups in plain language, or name specific people, and get working segments, so targeting and personalization are ready before I build registration.*

Read this file when the router picks Builder. SKILL.md defines the common steps and the X-rules; this file defines the three input modes, how a description becomes a rule, the draft, the write and the undo.

## Input modes

| Planner gives | Mode | Segment |
| --- | --- | --- |
| A description of one or more groups ("VIPs, speakers and APAC partners", an audience brief) | Describe | rule-based, one per group |
| Company names or email domains ("everyone from Acme, Globex and Initech") | Company list | rule-based, one segment: `Company (contact field) INCLUDES ANY OF …` (text, many) or an email-domain field if the event has one |
| Named people or pasted emails ("put these 12 people in Board Dinner") | People list | manual: `create_segment(MANUAL)` then `update_segment_members(add)` |

Default to rule-based (SB03). Manual only when the planner names specific people. "Everyone from Acme" is rule-based; "these 12 people" is manual.

**People list needs `update_segment_members`** (SKILL.md, Optional tools). When that tool is not in the connection, DO NOT run people mode: make no tool call, reply with the member line and stop. Never create the manual segment on its own. The same applies wherever this file offers a manual segment from a list (SB08, `RULES_NOT_ENABLED`, an empty manual segment found in a copied event): offer it as something the planner does in Cvent.

## Steps

| Step | Action | Tool |
| --- | --- | --- |
| B1 | Common Step 1: resolve the event; keep timezone. | `find_events`, `event_details` |
| B2 | For each proposed segment, `search_segments_by_name` on the proposed name and each key term; `get_segment` on every hit for type and count (X11). A match, including an empty manual segment from a copied event: show it and offer reuse. A reused segment leaves the draft. | `search_segments_by_name`, `get_segment` |
| B3 | *Describe and company modes:* `list_segment_rule_fields(eventId)`; read every page (or one `category` when the planner names the source). Note `categorySummary` for unavailable categories. | `list_segment_rule_fields` |
| B4 | Match each phrase to a field (next section). For each `values: list` field, `list_segment_rule_field_values` with a `query` from the planner's words. *People mode instead:* Common Step 3 per person, up to 50; resolved people go in the draft, not-found and ambiguous in a separate list (SB04). | `list_segment_rule_field_values`, `find_attendees` |
| B5 | ✅ **Show the full draft with `templates/draft-segments.md` and wait for confirmation.** Every rule has its conditions table with the kind of field on every row, the sentence under it saying how the conditions combine and how empty values behave, a `Your call` line for each reading the planner can choose between (references/output-conventions.md, rule 4), and unavailable categories or operators called out. The closing question has an option for each `Your call` line, then `Change the name` and `Edit conditions`. A batch has one block per segment, under one header and one closing question. Nothing is created yet. The planner can drop or change any segment before confirming (SB05). | |
| B5b | The planner picks a fix or asks for a change: rebuild the draft, show it again in full, and wait for a "yes" to that draft (X01). A fix that needs a new field or value goes back through B3 and B4. `Change the name`: ask for the new name, run B2 on it, and show the draft again. The draft is the only point at which the name can change, because a created segment can't be renamed from here. `Edit conditions`: ask what to change. | |
| B6 | On an unambiguous "yes": one `create_segment` per segment, in draft order. Rule-based: `type: RULE_BASED, rules`. Manual: `type: MANUAL`, then `update_segment_members({ add: ids })`. One confirmation covers the batch (X01). | `create_segment`, `update_segment_members` |
| B7 | Read back: `get_segment` per created segment for `memberCount` and `status`; `get_registration_summary` once for the registrant total at this moment (`registrationCount`, the accepted registrants: `references/tool-map.md`, "Reading the snapshot"), used only for the catch-all test and never shown (Output conventions, rule 1). Every created segment is reported with its status in one of the three forms in references/output-conventions.md, rule 4, icon first: the status line for one segment (`✅ Ready · As of [time]`, `⏳ Evaluating since [time]`, `⛔ Last evaluation failed · As of [time]`), a filled Status cell on every row for several. Never the word alone and never a sentence in its place. If the first read shows `EVALUATING`, run the one automatic re-check before replying (references/output-conventions.md, rule 6). Still `EVALUATING`: the count is "so far, not final", with the sentence saying what Evaluating means. Warn at 0 after `READY`, or equal to every registrant (SB06). Keep each `segmentId` with the event id and add the segment link (rule 9). | `get_segment`, `get_registration_summary` |
| B8 | Optional, and only when the planner names someone they expect in: resolve them (Common Step 3) and check with `list_attendee_segments(segmentId)`. While the segment is `EVALUATING`, say the check is not final. | `find_attendees`, `list_attendee_segments` |
| B9 | Failure handling per segment (section below). A manual segment whose member add failed entirely is deleted and reported. Successful siblings stay. | `delete_segment` |

## From words to a rule (describe mode)

1. Split the request into phrases, one per intended condition: "executives", "at Acme", "Vegan or Vegetarian".
2. For each phrase, pick the field from the full field list by label, category, `note` and `valueCount`. A value-only phrase with no field hint ("Platinum"): check the likeliest fields' values with `list_segment_rule_field_values(query)`, up to three fields, then ask.
3. Two or three plausible fields with no clear winner ("executives" → Job Title, Job Level, Registration Type): stop and ask with one line per candidate (SB01). Never pick.
4. Pick the operator from the field's type in `operatorsByType`. Choice phrases → `IncludesAny`; a single value on `single-select` → `Equals`; "not"/"except" → `NotEquals` / `ExcludesAny` only if listed, else say the negation isn't available.
5. Values: `values: list` → ids from `list_segment_rule_field_values`; when the query returns nothing, show the closest labels and ask. Typed → type the value per `references/rule-readback.md`.
6. Decide `match`: AND when phrases narrow one group, `IncludesAny` within one condition when the phrases name alternatives. More than 5 conditions or mixed logic: offer a split.
7. A mapped word gets a `Your call` line only when another reading would give a different audience and that reading can be built in this event (references/output-conventions.md, rule 4); otherwise it gets no note. Every blank-able field gets its empty-value sentence under its segment's table. A rule with no Invitee status condition gets no note about registration status (SB09).
8. Two or more unclear words in one brief: ask about them together in one prompt (`templates/common.md`, Field candidates).

## Rules

| ID | Rule | Acceptance |
| --- | --- | --- |
| SB01 | Build rules only from fields, operators and values the tools returned for this event. If the planner's wording does not match one field clearly, offer the closest 2–3 and ask. | No rule references a field, operator or value id the tools did not return. "Executives" produces a question listing Job Level, Job Title and Registration Type. |
| SB02 | Flag an interpretation the planner can change: a `Your call` line with a matching option when another reading gives a different audience and can be built in this event. No line and no bullet otherwise. | "Attendees" states whether it means registrants (Invitee Status) or participants (Marked as event participant), and offers the other one. "Picked AI & Data", mapped to Track Interests with no other reading that can be built, has no line. |
| SB03 | Default to rule-based. Manual only for named people. | "Everyone from Acme" is rule-based; "these 12 people" is manual. |
| SB04 | People mode resolves each person to one attendee (X03) and adds only resolved ones. Not-found and ambiguous are listed with the reason. Cap 50 per run. | 12 emails with 1 not registered add 11 and list 1. |
| SB05 | A batch produces one draft and one confirmation. | "Drop the APAC one" removes it without restarting. |
| SB06 | After creation, report each count with its status, shown as its icon and word (`✅ Ready`, `⏳ Evaluating since [time]`, `⛔ Last evaluation failed`). Warn at 0 after `READY` and at 100% of registrants. | A rule matching all 412 registrants is flagged as a catch-all. |
| SB07 | Name segments as the planner said; otherwise by the audience alone. Never include the event name. | "Vegetarian or Vegan", not "Summit 2026 — Vegetarian or Vegan". |
| SB08 | **Unsupported criteria.** When no field in the event supports the request, say so. Offer (a) a rule on a custom field or question whose label suggests it stores this, confirmed by the planner, or (b) a manual segment from a list. Never invent a field. | "First-time attendees" never produces a rule on an invented field. |
| SB09 | **No registration-status note.** A draft or result never says that the rule doesn't check registration status, or that cancelled, declined or any-status people are in, and the closing question never offers `Accepted registrants only` on its own. When the planner asks for a status ("accepted only", "registered people"), add Invitee Status as a normal condition and read it back like any other. | A "Vegetarian or Vegan" draft has no status bullet and no status option. |

## Unsupported criteria

Segments cannot evaluate attendance at past events, prior registrations or anything outside this event's data. Requests that hit this: "first-time attendees", "returning attendees", "people who came last year", "attended 2 of our last 3 events". Respond with the two routes in SB08, using `templates/draft-segments.md`, Unsupported layout. Search the field list for a custom contact field or question whose label suggests it (`First-Time Attendee`, `Returning`, `Previous events`); offer it and ask the planner to confirm it is kept up to date. If nothing matches, the only offer is a manual segment.

## Error handling on create

| `Error.reason` | What happened | Skill |
| --- | --- | --- |
| `VALIDATION_FAILED` with `conditionErrors` | One or more conditions failed server validation (`FIELD_NOT_FOUND`, `OPERATOR_NOT_ALLOWED`, `VALUE_COUNT`, `VALUE_FORMAT`, `VALUE_NOT_FOUND`, `CATEGORY_UNAVAILABLE`, `RULE_SHAPE`) | Fix every listed condition from the `message` (it lists allowed operators or values), show the corrected draft, re-confirm, then create. One retry. Nothing was created. |
| `NAME_EXISTS` | Name already used | Show that segment (`search_segments_by_name` → `get_segment`); offer reuse or a new name. Never auto-suffix. |
| `LIMIT_REACHED` | Event at its segment limit | Stop this and any remaining segments in the batch; say how many were created. |
| `RULES_NOT_ENABLED` | Event can't use rule-based segments | Offer the same group as a manual segment from a list. |
| `SEARCH_ERROR` | Backing service failed or validation timed out; nothing created | Retry once. Then report and move to the next segment. |
| `SEGMENT_MAY_EXIST` | Segment saved, rule save and cleanup both failed | `search_segments_by_name(name)`; if present, `update_segment_rules` with the same rules; never `create_segment` again. |
| Manual: `update_segment_members` returns `failed[]` | Some people not added (`LIMIT_REACHED` per attendee) | Report them by name. Segment stays. |
| Manual: `update_segment_members` fails entirely or `SEGMENT_BUSY` | Empty manual segment left behind | `SEGMENT_BUSY`: wait, ask the planner to confirm a retry. Hard failure: `delete_segment` (X12), report. |

## Edge cases

| Case | Expected behaviour |
| --- | --- |
| Changes after creation, including later in the same conversation | Hand off to the Editor (`references/editor.md`), which edits in place (X14). Delete and recreate is never offered. A name can't be changed from here once the segment exists; say so, and never delete and recreate to rename. |
| Copied events | A copied event can carry an empty manual segment with the same name as a group in the brief. B2 surfaces it (`get_segment` shows `MANUAL`, 0 members) and asks whether to populate it or create new. |
| Company list, text field | `Company INCLUDES ANY OF` is an exact match per value, not a substring: "Acme" won't match "Acme Corp". Say so, and offer `CONTAINS` per company (one condition each, cap 5) when the planner wants looser matching. |
| Company list, free-mail domains | Drop gmail.com, outlook.com, yahoo.com and similar with a count; a free-mail domain would match unrelated attendees. |
| Evaluation not finished at B7, after the one automatic re-check | Report the count as "[count] so far, not final" with the status `⏳ Evaluating since [rulesLastModified]` (X05) and say what Evaluating means. Offer `Check segment membership again now`. Never a second automatic re-check. A re-check reply carries the status line for the status it finds (`✅ Ready · As of [time]` once it is ready) and the segment link again. |
| `categorySummary` shows a category `UNAVAILABLE` that the request needs | Say the category is not on for this event (`FEATURE_OFF`), couldn't be checked (`SOURCE_FAILED`, retry the first page once), or is not available for this event (no `reason`; no retry). Offer the rest of the draft. |
| Request needs an operator the field doesn't list | Say the condition isn't available in this event; offer the nearest available ("enrolled in a session" instead of "not enrolled in any"). |
| More than 5 conditions, or AND and OR mixed | Offer two segments and say why. |
| Over 50 pasted people | Resolve the first 50, say the cap, ask the planner to send the rest or import in Cvent. |

## Checklist (Builder)

- ☐ B2 duplicate check ran for every proposed segment, including copied-event manual segments.
- ☐ Every category, fieldId, operator and value id in every rule came from `list_segment_rule_fields` / `list_segment_rule_field_values` in this run.
- ☐ Every `Your call` line passes the three tests in references/output-conventions.md, rule 4, and a reading that can't be built has no line; every empty-value behaviour is in the sentence under its segment's table; a batch has one block per segment and no combined table; every condition in a table shows its kind of field; unavailable categories and operators were called out.
- ☐ No draft or result has a note about registration status, and `Accepted registrants only` was offered only if the planner asked about status (SB09).
- ☐ Every `Your call` line has an option in the closing question, followed by `Change the name` and `Edit conditions`; a picked option produced a new full draft and a new confirmation.
- ☐ The full draft was shown and an unambiguous "yes" preceded every `create_segment`.
- ☐ A `conditionErrors` retry was shown to the planner and re-confirmed before the second attempt.
- ☐ Counts reported with timestamp and timezone; `EVALUATING` never shown as a final 0, and explained in plain words.
- ☐ Every after-create reply and every re-check shows each segment's status as its icon and word (`✅ Ready`, `⏳ Evaluating since [time]`, `⛔ Last evaluation failed`): the status line under the header for one segment, a filled Status cell on every row for several. Never the word alone or a sentence in its place.
- ☐ No draft or result showed the event's registrant total or a share of it; every created segment has its link.
- ☐ People mode ran only with `update_segment_members` in the connection; without it, the member line was the whole reply and no manual segment was created.
- ☐ Any manual segment left empty by a failed member add was deleted and reported; no other `delete_segment` call was made.
