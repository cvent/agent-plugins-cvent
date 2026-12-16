# Intent: Activity Cohort Builder

*When attendee activity tells me who needs a nudge, I want a ready-made segment for that group in one step, so I can reach them while it still matters.*

Read this file when the router picks Cohort. Three presets, each a fixed rule resolved against the event's field list at run time. The planner gets a count, a live segment and (once the member-list tool is available) a first page of members, instead of a report they would export and re-import.

## Pick the preset

| Prompt contains | Preset |
| --- | --- |
| "hasn't picked / chosen / selected any sessions", "empty agenda", "zero sessions", "still need to build their schedule", "nothing on their agenda" | 1 — No Session Enrollment |
| "enrolled but hasn't attended / shown up", "skipping sessions", "haven't checked into a session", "hasn't been to a single session" | 2 — No Session Attendance |
| "post-event segments", "participants and no-shows", "who came and who didn't", "no-show segment for the follow-up", "everyone who actually showed up", "attended and didn't-attend audiences" | 3 — Participants and No-Shows |

Two presets match, or none: ask, naming the three presets in one line.

## Steps (all presets)

| Step | Action | Tool |
| --- | --- | --- |
| C1 | Common Step 1; keep timezone and event format. | `find_events`, `event_details` |
| C2 | `search_segments_by_name` with each of the preset's search terms; `get_segment` on rule-based hits for count, status and rules (CB03). A match with the preset's rules: offer reuse; reuse skips to C7. | `search_segments_by_name`, `get_segment` |
| C3 | `list_segment_rule_fields(eventId, category)` for `REGISTRATION_INFORMATION`, `SESSION_ACTIVITY` and (Preset 3) `GENERAL_EVENT_ACTIVITY`. Pass the code exactly; a label or mixed-case code fails input validation. Resolve each preset field by label (next section) and confirm the operator the preset needs is in that field's type (CB02). Missing field or operator: name it, create nothing, stop. | `list_segment_rule_fields` |
| C4 | `list_segment_rule_field_values(REGISTRATION_INFORMATION, <Invitee Status fieldId>, query "Accepted")` for the Accepted value id. | `list_segment_rule_field_values` |
| C5 | ✅ **Show the segment name(s) and rules with `templates/draft-segments.md` and wait for confirmation.** Each rule has its conditions table, with the kind of field on every row, and the sentence under it saying how the conditions combine (references/output-conventions.md, rule 3). Include the preset's `Timing:` line where it has one. The closing question never offers other presets: planners don't know presets exist (CB04). It is the standard one: the "yes", then `Change the name` and `Edit conditions`. Under each table goes the preset's `Under the table` line and nothing else (CB09). The draft has no `Your call` line, bullet or option about registration status and no invitee counts (CB07), and no tool is called between C4 and the draft (CB08). | |
| C6 | On "yes": `create_segment(RULE_BASED, rules)` per segment. | `create_segment` |
| C7 | `get_segment` for count and status; `get_registration_summary` once for the denominator, which is `registrationCount` (CB08). This is the only point in the run where it is called. Apply the preset's sanity check. The reply always has the status in one of the three forms in references/output-conventions.md, rule 4, icon first: the status line under the header for one segment (`✅ Ready · As of [time]`, `⏳ Evaluating since [time]`, `⛔ Last evaluation failed · As of [time]`), a filled Status cell on every row for Preset 3's two segments. If the first read shows `EVALUATING`, run the one automatic re-check before replying (references/output-conventions.md, rule 6). Still `EVALUATING`: give the count as "so far, not final", with the sentence saying what Evaluating means. Add the segment link (Output conventions, rule 9). | `get_segment`, `get_registration_summary` |
| C8 | **Needs `list_segment_members`** (SKILL.md, Optional tools). In the connection: `list_segment_members(limit 25)`; `attendee_details` on those 25 ids for registration type, confirmation number and `registeredAt`. Show 25 with the total (X07). Order is by last name (the tool's order); say so. Not in the connection: skip this step, call no other tool for members, and show no member table and no line in its place; the count and the segment link stand on their own. | `list_segment_members`, `attendee_details` |
| C9 | End with the result. If the preset has a `Membership note`, add it as one plain closing sentence (how the segment changes as attendees act). Never suggest what to do with the segment (X13). A segment still evaluating ends with the `Check segment membership again now` / `I'm done` choice instead. | |

Errors on create follow `references/builder.md`, Error handling on create.

## Resolving preset fields at run time

Preset rules are written by label and resolved to `fieldId` from `list_segment_rule_fields` each run (CB01). Labels are the catalog's `en-US` labels; match case-insensitively and allow small wording differences, but never pick a field whose label names a different activity.

| Preset field | Category | Label to match | Known fieldId (verify) | Operator needed | Type that lists it |
| --- | --- | --- | --- | --- | --- |
| Invitee Status | `REGISTRATION_INFORMATION` | "Invitee status" | `status` | `Equals` + value id | `single-select` |
| Registered for session | `SESSION_ACTIVITY` | "Registered for session" | `sessionRegistered` | `IsBlank` (P1) / `IsNotBlank` (P2) | `IsNotBlank`: `common-operators` or `single-select`; `IsBlank`: `single-select` only |
| Attended session | `SESSION_ACTIVITY` | "Attended session" | `sessionAttended` | `IsBlank` (P2) | `single-select` only |
| Marked as event participant | `GENERAL_EVENT_ACTIVITY` | "Marked as event participant" | `eventParticipant` | `IsTrue` (P3a), `IsFalse` (P3b) | `IsTrue`: `is-true` or `boolean-activity`; `IsFalse`: `boolean-activity` only |

A session field typed `common-operators` or a participant field typed `is-true` means this event does not offer absence checks. Then Presets 1, 2 and 3b are not available here (CB02). Say: `This event can't build "no sessions / not attended / no-shows" segments yet: [field] can't be checked for absence here.` Preset 3a (Participants) still works.

## Rules

| ID | Rule | Acceptance |
| --- | --- | --- |
| CB01 | Preset rules are fixed by label but resolved to ids against the event each run. | The same preset works across events whose fieldIds or value ids differ. |
| CB02 | Fail closed if a preset field or operator is unavailable in the event. | The skill names the missing piece and creates nothing. |
| CB03 | Reuse before create. | An existing "No Sessions" with the same rules is offered first. |
| CB04 | Rules shown in read-back grammar before creating; presets are never named to the planner as options. | The planner confirms the rules shown; a wrong match is corrected with `Edit conditions` or a new request. |
| CB05 | Lead with the count as a sentence, then 25 members: name, email, registration type, confirmation number. Order by last name (tool order); say so. Without `list_segment_members`: the count sentence and no member table; nothing replaces it. | "126 confirmed registrants have no sessions. Showing 25 of 126, by last name." Without the tool: the same first sentence and no member table. |
| CB06 | End with the result. Never trigger the segment, suggest what to do with it, or call it live (X13). | No send, no schedule, no suggested use. |
| CB07 | The Accepted condition is fixed, not a reading the planner chose. Someone who hasn't registered for the event can't pick or attend sessions, so every preset is about accepted registrants. No `Your call` line, bullet or closing option questions that condition or offers to drop it, and the draft says nothing about how many invitees are registered or haven't responded. A planner who wants another status says so through `Edit conditions`. | "Who hasn't picked any sessions" in an event with 500 accepted registrants and 500 invitees who haven't responded drafts the two-condition rule, with no status note and no "any status" option. |
| CB08 | The registration summary is read once, at C7, for the share and the sanity check: after the create, or after the planner chooses to reuse a segment. It is never read before the draft. Accepted registrants are `registrationCount`; `totalNoResponse` and the other status counts are separate groups of invitees and are never the denominator (`references/tool-map.md`). | 500 accepted and 500 no response: the denominator is 500, and the segment is not expected to be empty. |
| CB09 | Under each table goes the preset's `Under the table` line and nothing else. The presets' `IS BLANK` and `IS NOT BLANK` conditions get no sentence about blank values, because the blank is the condition. In any sentence, sessions are "enrolled in" or "on their agenda", never "registered": "registered" means registered for the event. | The No Sessions draft has `Only people who match both conditions are in.` under its table and nothing more. |

## Preset 1: No Session Enrollment (Prepare, a few weeks out)

*When I am a few weeks out, I want to find confirmed registrants who have not enrolled in any session, so I can reach out before they arrive with nothing to do.*

| Setting | Value |
| --- | --- |
| Name | `No Sessions` |
| Search terms | No Sessions, No Session Registrations, Zero Sessions |
| Rule | `match: ALL` · `Invitee Status EQUALS Accepted` · `Registered for session (session activity) IS BLANK` |
| Under the table | `Only people who match both conditions are in.` Nothing else. |
| Denominator | Accepted registrants: `registrationCount` from `get_registration_summary`, read at C7 |
| Sanity check | More than 60% match: warn. Usually sessions aren't open for selection yet, or registrants need a nudge. Say which is likelier given the event dates. |
| Membership note | Members leave as they enroll. |
| Edge case | Events that auto-enroll everyone into included sessions show near-zero matches. That is correct; say so rather than suggesting outreach. |

## Preset 2: No Session Attendance (Monitor, during the event)

*When I am at the event, I want to find registrants who enrolled in sessions but have not attended any, so I can follow up and move attendance numbers.*

| Setting | Value |
| --- | --- |
| Name | `Not Attended` |
| Search terms | Not Attended, No Session Participated, Zero Sessions Attended |
| Rule | `match: ALL` · `Invitee Status EQUALS Accepted` · `Registered for session IS NOT BLANK` · `Attended session IS BLANK` |
| Under the table | `Only people who match all three conditions are in.` Nothing else. |
| Denominator | Registrants enrolled in at least one session. Not available as one number; use Accepted registrants and say "of accepted registrants". |
| Sanity check | More than 70% of accepted registrants match: warn. Usually session check-in isn't being captured. |
| Membership note | Members leave as they check in. |

**Timing line, always shown (C5 and C9), written as `**Timing:**` and one or two sentences.** At 10 AM on day one this segment contains everyone whose first session is later today or on day two. They haven't skipped anything yet. State the local time and how much of the program has run (event start/end from `event_details`), and say the count is more meaningful after the first full session block has run. The structural fix is a rule condition "enrolled in a session that has already started", which is a rule-engine change; not something this skill can do.

## Preset 3: Participants and No-Shows (Conclude, right after the event)

*When my event ends, I want participant and no-show segments created right away, so follow-up campaigns start from accurate groups.*

| Setting | Value |
| --- | --- |
| Names | `Segment 1: Participant` and `Segment 2: No-shows` (two segments, one confirmation; the `Segment 1:` / `Segment 2:` prefix is fixed so the pair reads as a set) |
| Search terms | Participant, Participants, Attended, No-Shows, No Shows |
| Participants rule | `match: ALL` · `Invitee Status EQUALS Accepted` · `Marked as event participant (general event activity) IS TRUE` |
| No-Shows rule | `match: ALL` · `Invitee Status EQUALS Accepted` · `Marked as event participant IS FALSE` |
| Denominator | Accepted registrants |
| Sanity check | Fewer than 50% participants: warn before confirming. A broken scanner shouldn't turn 300 people into no-shows. |

**Completeness check (C7).** `IsFalse` (read back as IS FALSE) is stored as "did not", so an attendee with no participant value counts as a no-show (confirmed engine behaviour). Participants + No-Shows should therefore equal Accepted registrants once both are `READY`. If they don't, say so with the gap; the likeliest cause is one segment still evaluating.

## Checklist (Cohort)

- ☐ Exactly one preset was picked, or the planner was asked.
- ☐ C2 reuse check ran with the preset's search terms.
- ☐ C3 resolved every preset field by label from `list_segment_rule_fields` and confirmed the needed operator is listed for its type; a missing one stopped the run with nothing created and no flag talk.
- ☐ The Accepted value id came from `list_segment_rule_field_values`.
- ☐ The rules were shown in read-back grammar and a "yes" preceded the create.
- ☐ Preset 2's timing warning was shown; Preset 3's completeness check was reported.
- ☐ `get_registration_summary` was called once, at C7 and never before the draft, and the sanity check used `registrationCount` as the accepted-registrant denominator (CB08).
- ☐ Under each table the draft has only the preset's `Under the table` line: no sentence about blank values, nothing that says "registered" about sessions, and no `Your call` line, bullet or option about registration status (CB07, CB09).
- ☐ Member list showed 25 with the total and stated the order, or was left out, with no line in its place, because `list_segment_members` is not in the connection; count carried timestamp and timezone, and the status as its icon and word (`✅ Ready`, `⏳ Evaluating since [time]`, `⛔ Last evaluation failed`) on the create reply and on every re-check, never the word alone or a sentence in its place.
- ☐ Nothing was sent, scheduled or triggered, and no next use was suggested (X13).
