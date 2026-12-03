# Direct mode

A user asks to look up attendees (Pattern 1), change one attendee's contact or registration fields (Pattern 2), add or remove an attendee from a session (Pattern 3), invite or register a person who isn't in the event yet (Pattern 4), or add or remove an attendee's role (Pattern 5). Read this file when a user prompt invokes the skill. SKILL.md defines the Resolution steps; this file defines intent detection, Pattern 1, the lookup output and how to output each STOP. Patterns 2 to 5 live in `references/writes.md`.

## Contents

- Output rules for Resolution steps
- Intent detection
- Pattern 1: Lookup (read-only)
- Patterns 2 to 5: writes
- Checklist (direct mode)

## Output rules for Resolution steps

- **STOP** → output the stop message, then each `notes` line verbatim on its own line. Nothing else.
- **Step 1 candidate handling** → output the Candidate List Template from SKILL.md, then any `notes` lines.
- **Step 2 page limit reached** → STOP. Output: `I have loaded [N] attendees so far ([pages] pages) and more exist. Reply "continue" to load the next batch, or narrow the filter by company, registration type, or check-in status.` On "continue" → resume Step 2 as SKILL.md's paging rule defines, then re-apply Step 2 result handling to all records fetched. On any other reply → treat it as a new filter and restart Step 2.
- **Step 2 capped with no cursor** → STOP. Output: `I have loaded [N] attendees and more exist, but Cvent returned no way to load the rest. Narrow the filter by company, registration type, or check-in status.`
- **Step 2 zero attendees with a `company` filter** → output the near-match table from `templates/lookup-result.md` if Step 2 found near matches, then each `notes` line.

## Intent detection (REQUIRED before any tool call)

First apply the SKILL.md Scope **Out of scope** table. If the request is out of scope → output its decline line and stop. DO NOT call any tool.

Then match the user's prompt against every row of this table. If exactly one row matches, use it. If 2 or more rows match, or no row matches → ask, using the Intent Clarification Template. DO NOT call any tool first. Vague verbs such as "handle", "deal with", "sort out", "take care of" + an attendee match no row; they always go to the Intent Clarification Template, and the event and attendee named in the prompt are kept for the chosen pattern.

| Prompt contains | Pattern |
| --- | --- |
| "update", "change", "fix", "edit", "correct" + a contact detail (name, email, title, company, phone, address, pronouns) or a contact custom field | Pattern 2 — Contact edit |
| "update", "change", "fix", "edit", "correct", "set" + a registration field (registration type, registration note, reference ID, visibility, registration question answer) | Pattern 2 — Registration edit |
| "cancel", "withdraw", "unregister" + a registration or an event (not a session) | Pattern 2 — Registration edit, with `status` = `Cancelled` |
| A request (not a question) with "add to", "register for", "sign up for", "sign [name] up for", "enroll in", "put in" + a session | Pattern 3 — Session add |
| A request (not a question) with "remove from", "unregister from", "drop from", "take out of" + a session | Pattern 3 — Session remove |
| A request with "invite", "add as an invitee", "add to the invitation list" + a person + an event (no session) | Pattern 4 — Invite |
| A request (not a question) with "register", "sign up" + a person + an event (no session) | Pattern 4 — Register |
| A request (not a question) with a role word ("moderator", "check-in staff", "OnArrival", "video host", "speaker") + "add as", "make", "assign", "set as", "give", "remove", "revoke", "take off"; or with "team member", "add to the team" | Pattern 5 — Role |
| "who", "find", "look up", "show", "list", "is/are ... registered", "is/are ... attending", "did ... register", "did ... attend", "anyone from" + a name, email, or company | Pattern 1 — Lookup |

A prompt can match both Pattern 2 rows (for example a title change and a registration note). That is one Pattern 2 request; Step P2-3 splits it.

The Pattern 5 row wins over the Pattern 3 and Pattern 4 rows. "Add Utkarsh as a session moderator for the keynote" is Pattern 5, and the session it names is the role's session, not a session registration. "Register Dana and make her check-in staff" is Pattern 5; `references/roles.md` runs the registration first.

A question such as "did Bob register for the Tuesday workshop" or "is Sam registered for the keynote" is a lookup, not a session add; it matches only the Pattern 1 row.

Intent Clarification Template (required content):

```
I can do one of these things for [attendee name or "this attendee"]:
1. Look up their registration and show what is on record.
2. Update a field on their attendee record (contact details, title, company, registration type, or a question response).
3. Add them to or remove them from a session.
4. Invite or register them for the event.
5. Add or remove a role (moderator, check-in staff, video host).
Which one do you want?
```

Use the attendee's name if the prompt gives one; otherwise use "this attendee". If the reply to this template picks none of the options (for example "yes") → output: `Reply 1, 2, 3, 4 or 5 to choose what to do.` DO NOT call any tool.

When the user picks an option, keep every detail from the original prompt (event name, attendee name, field and value) and continue with that pattern. DO NOT ask again for anything the original prompt gave.

## Pattern 1: Lookup (READ-ONLY)

**Step P1-1.** Extract the attendee filter from the prompt: any combination of `company`, `name`, `email`, `title`, `checkedIn`, `confirmationNumber`. When the prompt names 2 or more companies, extract each one exactly as written as a separate `company` value; SKILL.md Step 2's company rule handles the calls. If NONE of `company`, `name`, `email`, `title`, `confirmationNumber` can be extracted (the user asked for everyone in the event) → STOP. DO NOT call `find_attendees`. Output: `This skill looks up specific attendees. Give me a name, email, or company to search for in [event]. For a full roster or registrant counts, use a reporting skill.`

Set `checkedIn` with this table. Use the first row that matches. DO NOT ask the user to clarify when a row matches; apply the mapping.

| Prompt wording | `checkedIn` filter |
| --- | --- |
| "no-shows", "did not attend", "didn't attend", "didn't show", "registered but did not check in" | `false` |
| "participants", "participated", "attended", "showed up", "was there", "were there", "checked in", "on site", "in the room" | `true` |
| "registered", "registrants", "signed up", "on the list", "RSVP'd", "attending", "going to", "will be at" | omit the filter |
| None of the above | omit the filter |

"Attending" means registered. "Attended" means checked in. DO NOT treat "participants" and "registered" as the same request.

- Upcoming event guard: after Step 1 resolves the event, if the table mapped to `true` or `false` AND the event `status` is `Upcoming` → omit the filter and add this line to `notes`: `[event title] has not started, so no one is checked in yet. Showing registrants instead.` If Step 1 was skipped and `status` is unknown → skip this guard and keep the mapped filter.
- Unmatched wording note: if the "None of the above" row matched AND Step 2 returned 2 or more attendees → add this line to `notes`: `No check-in filter applied. Results include registrants who did not check in. Say "participants" to restrict to checked-in attendees.`

**Step P1-2.** Run SKILL.md Resolution Steps 1–3. Apply every skip rule and STOP condition exactly as written.

**Step P1-3: Detail calls.** **Detail limit = 20 attendees**, counted after all filters (SKILL.md Step 2 "Step 2 returned"). Every other mention says "the detail limit". Fields available from `find_attendees` are: firstName, lastName, email, company. `registrationType`, `registrationStatus`, and `checkedIn` are NOT returned in the slim record and require `attendee_details`.

Decide both needs first, then make at most ONE `attendee_details` call for this result set:

| Need | When it applies |
| --- | --- |
| Enrichment | The prompt requests any field outside the `find_attendees` set (examples: phone, title, address, pronouns, custom field answers, registration question answers) |
| Check-in column | No `checkedIn` filter was applied in Step 2 |

- Neither need applies → skip this step.
- Enrichment applies AND Step 2 returned more than the detail limit → STOP. DO NOT make the call. Output: `I found [N] attendees matching [filter]. Showing full details for groups over [detail limit] is not supported — narrow your search by name or email and I will show the full record.`
- Only the check-in column applies AND Step 2 returned more than the detail limit → DO NOT make the call. Add this line to `notes`: `Checked-in status not shown for result sets over [detail limit]. Say "participants" or "no-shows" to filter by check-in.`
- Otherwise → call `attendee_details` with `attendees = [<every attendee ID from Step 3>]` and merge the result into the record set.

DO NOT call `attendee_details` speculatively. Output only the fields the user asked for; the response also holds phones and addresses.

**Step P1-4.** Output `templates/lookup-result.md`. This step makes no tool calls. DO NOT call any write tool.

- Row order: when 2 or more companies are present, sort by company, then last name. Otherwise sort by last name.
- Enrichment: when Step P1-3 fetched requested fields, add each one as an extra column; use "(empty)" for any value not present.
- `Checked in` column, filled by exactly one of these rules:
  - A `checkedIn` filter was applied in Step 2 → every row is `Yes` (filter `true`) or `No` (filter `false`).
  - Step P1-3 fetched `attendee_details` → `Yes` when `checkedIn` is `true`; `No` when it is `false` or absent.
  - Step P1-3 added the over-limit note → omit the column.
- Near-match table: output it when Step 2 found near matches. If the user replies "include" → add the near-match attendees to the result set and repeat Steps P1-3 and P1-4 with the combined set. DO NOT make another `find_attendees` call.

## Patterns 2 to 5: writes

When Intent detection picks Pattern 2, 3, 4 or 5 → read `references/writes.md` now, before any tool call, and follow it. For Pattern 5, also read `references/roles.md` and follow it. A lookup never reads that file.

## Checklist (direct mode)

- ☐ The Out of scope table was checked before intent detection, and a decline made no tool call.
- ☐ Pattern 1: an attendee filter was extracted, the Step P1-1 check-in wording table was applied, the Upcoming event guard was applied, no write tool was called, and `templates/lookup-result.md` was used.
- ☐ Pattern 1: `attendee_details` was called at most once per result set, only in Step P1-3, only within the detail limit.
- ☐ Pattern 1: the `Checked in` column is populated or the over-limit note was emitted, and near matches appear only in the near-match table.
- ☐ Patterns 2 to 5: `references/writes.md` (and `references/roles.md` for Pattern 5) was read before the first tool call, and every item on its checklist is complete.

🛠️ Generated by AI - edited and modified by a human
