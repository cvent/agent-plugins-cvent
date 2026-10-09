---
name: event-attendee-management
description: "Look up Cvent attendee registrations by name, email, or company for a given event. Use this skill instead of calling the Cvent MCP tools (find_events, find_attendees, attendee_details, update_attendee) directly; those tools are this skill's internals. Triggers include \"who from [company] is registered for [event]\", \"is anyone from [company] attending [event]\", \"find Jane's registration\", \"did Bob register for [event]\", \"what company is Bob registered under\". Also handles field updates (\"update Jane's email\", \"fix the company on Bob's registration\") and session adds/removes (\"add Sam to the keynote\", \"remove Lee from the Tuesday workshop\"); always previews changes before writing. A list of attendees from one company is in scope. Full-event rosters, registrant counts, audience breakdowns, and registration pacing are not; those are reporting jobs for other Cvent IQ skills. Other skills may invoke this skill as a shared library to resolve an event ID and attendee records before doing their own work."
---

# Event & Attendee Management

This skill runs in two modes:

- **Direct mode** — a user asks to look up one or more attendees (Pattern 0), update one attendee's fields (Pattern 1), or add/remove an attendee from a session (Pattern 2).
- **Library mode** — another Cvent workflow skill invokes this skill to resolve an event and its attendees before doing its own work. In library mode this skill MUST NOT call any write tool.

## The Golden Rule

Follow every instruction in this file as written, not as you think it should be interpreted. Every step has exactly one path forward. If a step seems unnecessary, that is a design flaw to report, not a decision to make. Consistency across model tiers matters more than prose quality.

## Library contract

A calling skill MUST invoke this skill instead of calling `Cvent_MCP:find_events` or `Cvent_MCP:find_attendees` itself, and MUST pass:

| Input | Required | Accepted values |
| --- | --- | --- |
| `event_identifier` | Yes | An event ID, an event name, or a Slack channel name |
| `attendee_filter` | No | Any combination of `company`, `email`, `name`, `title`, `checkedIn`, `registrationStatus` (array), `registrationType` (name string) |
| `update_context` | No | `true` or `false`. Default `false`. Set `true` only when the caller will call `Cvent_MCP:update_attendee` next |

In library mode, run Resolution Steps 1–4 and return the Library Output Template. Do nothing else.

## Resolution steps (REQUIRED — RUN IN ORDER — DO NOT SKIP)

Read `references/mcp-tool-map.md` for exact tool signatures before the first call.

### Step 1: Resolve the event (NON-SKIPPABLE)

**1A — Input is an event ID.**

Call: `Cvent_MCP:event_details`
Parameter: `ids = [<event ID>]`

- If the ID appears in `notFound` → STOP. Output exactly: `Event ID [ID] does not exist in this Cvent account.`
- If the ID is returned → proceed to Step 2 with that ID and title.

DO NOT skip this call. DO NOT assume a caller-supplied ID is valid.

**1B — Input is a name or Slack channel.**

Build search term S1: the input string with a leading `#` removed. If S1 is longer than 15 characters, truncate to the first 15 characters. If S1 is shorter than 3 characters → STOP. Output exactly: `The event name "[input]" is too short to search. Provide at least 3 characters.`

Call 1: `Cvent_MCP:find_events`
Parameter: `title = S1`

- If 1 result → proceed to Step 2. DO NOT call `Cvent_MCP:event_details` to re-confirm; the `status` field in this response is the liveness signal.
- If 2 or more results → go to **Candidate handling** below.
- If 0 results → build S2 and make Call 2.

Build search term S2: remove all digits and punctuation from S1, collapse repeated spaces, trim, truncate to 15 characters. If S2 is identical to S1, or S2 is shorter than 3 characters → skip Call 2 and STOP with the zero-result output below.

Call 2: `Cvent_MCP:find_events`
Parameter: `title = S2`

- If 1 result → proceed to Step 2 and add this line to `notes`: `Event resolved via fuzzy match on "[S2]" from "[input]".`
- If 2 or more results → go to **Candidate handling**.
- If 0 results → build S3 and make Call 3.

Build search term S3: the first 4 characters of S2. The `title` filter is a plain substring match, so a slug such as `acmecon` never matches a spaced title such as "Acme Con 2026"; the first word fragment does. If S2 is 4 characters or shorter (so S3 would equal S2) → skip Call 3 and STOP with the zero-result output below.

Call 3: `Cvent_MCP:find_events`
Parameter: `title = S3`

- If 1 result → proceed to Step 2 and add this line to `notes`: `Event resolved via fuzzy match on "[S3]" from "[input]".`
- If 2 or more results → go to **Candidate handling**. A short fragment is expected to return several candidates; the candidate list is the correct outcome.
- If 0 results → STOP with the zero-result output.

Zero-result output (COPY EXACTLY): `No event matching "[input]" was found. Searched: "[S1]"[, "[S2]"][, "[S3]"].`
In library mode, return the Library Output Template instead, with `event.id`, `event.title`, and `event.status` set to `null`, `candidates` empty, `attendees` empty, and the zero-result sentence as the only line in `notes`.

DO NOT make a fourth search call. DO NOT call `Cvent_MCP:find_events` without a `title` parameter. DO NOT pick a partially matching event as a stand-in.

**Candidate handling (2 or more results).**

STOP. DO NOT select a candidate. Order the candidates with this exact sort, then output the Candidate List Template:

1. Events with `status` of `Upcoming` or `Ongoing` first; all other statuses after.
2. Within each group, titles that contain the word `test` (case-insensitive) last.
3. Within each remaining tie, keep the order the tool returned.

Every candidate MUST appear in the list. NEVER drop a candidate.

Candidate List Template (COPY EXACTLY):

```
More than one event matches "[input]". Which one do you mean?
| # | Event | Status | Start date |
| --- | --- | --- | --- |
| 1 | [title] | [status] | [startDate] |
| 2 | [title] | [status] | [startDate] |
```

In library mode, return the same rows in the `event.candidates` field of the Library Output Template and set `event.id` to `null`.

### Step 2: Resolve the attendee(s) (NON-SKIPPABLE)

Call: `Cvent_MCP:find_attendees`
Parameters: `event = { id: <event ID from Step 1> }`, plus every filter the caller or user supplied, exactly as supplied.

NEVER call this tool without the `event` parameter. NEVER search across events.

Name filter rule: `name` is a starts-with match on first name OR last name. When the user gives a full name, pass ONLY the first name as `name`, then match the last name yourself against the returned records. DO NOT pass "First Last" as one string.

Result handling:

- If `nextCursor` is present in the response → fetch the next page by calling `Cvent_MCP:find_attendees` again with `cursor = <nextCursor>` and no other parameters. Repeat while `nextCursor` is present, up to a **page limit of 5 pages** (at most 500 records) per fetch batch. Combine all pages into one result set before Step 3. DO NOT re-query with `lastModifiedAfter` as a paging strategy.
- If `nextCursor` is still present after the 5th page → STOP fetching. Keep the records already fetched. Then:
  - Direct mode: output exactly: `I have loaded [N] attendees so far ([pages] pages) and more exist. Reply "continue" to load the next 5 pages, or narrow the filter by company, registration type, or check-in status.` On "continue" → fetch up to 5 more pages from the saved cursor, then re-apply this rule. On any other reply → treat it as a new filter and restart Step 2.
  - Library mode: set `next_cursor` in the Library Output Template to the last `nextCursor` value and add this line to `notes`: `Page limit reached after [pages] pages ([N] attendees). More attendees match; pass next_cursor to continue.` Then continue to Step 3 with the records fetched.

  The 5-page limit is the current setting; adjust it in this step only, based on test results.
- If 1 or more results → proceed to Step 3.
- If 0 results AND a `company` or `name` filter was supplied → make exactly one diagnostic call, then STOP:

  Diagnostic call: `Cvent_MCP:find_attendees`
  Parameters: `event = { id: <event ID> }`, all supplied filters EXCEPT `company` and `name`.

  Add this line to `notes`: `Zero attendees match the filter as given. [N] attendees exist in the event with the other filters kept; company values present: [distinct company list].` Then output the Library Output Template (library mode) or the note as a sentence (direct mode) and STOP.

- If 0 results AND no `company` or `name` filter was supplied → STOP. Output exactly: `No attendees match this filter in [event title].`

DO NOT make more than one diagnostic call. DO NOT guess an alternate spelling and re-query.

### Step 3: Map identifiers (ZERO tool calls)

For every attendee returned in Step 2, record: event ID, attendee ID, first name, last name, email, company. All values come from the Step 2 response. DO NOT call another tool in this step.

When 2 or more attendees were returned, ALSO build the `by_company` grouping. Group on the exact company string as Cvent returned it. DO NOT merge near-duplicate company strings. If two company strings differ only by case, punctuation, or a suffix such as `Inc`, `LLC`, `Corp`, add this line to `notes`: `Near-duplicate company names present: "[A]" and "[B]". Not merged.`

Matching attendees to CRM or external account records is OUT OF SCOPE. DO NOT do it.

### Step 4: Fetch update context (ONLY when `update_context = true`)

Call: `Cvent_MCP:attendee_details`
Parameter: `attendees = [<every attendee ID from Step 3>]`

- If any ID appears in `notFound` → STOP. Output exactly: `Attendee ID [ID] could not be loaded. No changes were made.`
- Otherwise record for each attendee: all contact fields, registration type (name and ID), registration status, every contact custom field answer, and every registration question answer.

If Step 2 returned zero attendees, DO NOT make this call. Add this line to `notes`: `No update context gathered because no attendee matched.`

If `update_context` is `false`, DO NOT make this call.

## Library Output Template (REQUIRED IN LIBRARY MODE — COPY EXACTLY)

```
event:
  id: [event ID or null]
  title: [title or null]
  status: [status or null]
  candidates: [empty, or the candidate rows from Step 1]
attendees:
  - id: [attendee ID]
    firstName: [value]
    lastName: [value]
    email: [value]
    company: [value]
    registrationType: [value, only when update_context = true]
    registrationStatus: [value, only when update_context = true]
    contact: [all contact fields, only when update_context = true]
    customFields: [all answers, only when update_context = true]
by_company:
  [company string]: [list of attendee IDs]   (omit this block when fewer than 2 attendees)
next_cursor: [the last nextCursor value when the page limit was reached, otherwise null]
notes:
  - [each note line produced above, verbatim; write "none" when there are no notes]
tool_calls_made:
  - [tool name]: [one-line summary of parameters]   (one row per call actually executed)
```

DO NOT add fields. DO NOT reorder fields. DO NOT summarize the attendees in prose. Every row in `tool_calls_made` MUST correspond to a tool call that actually executed in this run.

## Direct mode

### Intent detection (REQUIRED before any tool call)

Match the user's prompt against this table. Use the first row that matches.

| Prompt contains | Pattern |
| --- | --- |
| "update", "change", "fix", "edit", "correct" + a field, contact detail, title, company, registration type, or question response | Pattern 1 — Update attendee |
| "add to", "register for", "enroll in", "put in" + a session | Pattern 2 — Session add |
| "remove from", "unregister from", "drop from", "take out of" + a session | Pattern 2 — Session remove |
| "who", "find", "look up", "show", "list", "is/are ... registered", "is/are ... attending", "did ... register", "anyone from" + a name, email, or company, AND none of the wording in the three rows above | Pattern 0 — Lookup |
| Any other wording, or a prompt that matches more than one row | Ask, using the Intent Clarification Template. DO NOT call any tool first. |

Intent Clarification Template (COPY EXACTLY):

```
I can do one of three things for [attendee name or "this attendee"]:
1. Look up their registration and show what is on record.
2. Update a field on their attendee record (contact details, title, company, registration type, or a question response).
3. Add them to or remove them from a session.
Which one do you want?
```

### Pattern 0: Lookup (READ-ONLY)

**Step P0-1.** Extract the attendee filter from the prompt: any combination of `company`, `name`, `email`, `title`. If NONE of these can be extracted (the user asked for everyone in the event) → STOP. DO NOT call `Cvent_MCP:find_attendees`. Output exactly: `This skill looks up specific attendees. Give me a name, email, or company to search for in [event]. For a full roster or registrant counts, use a reporting skill.`

**Step P0-2.** Run Resolution Steps 1–3 with `update_context = false`. Apply every STOP condition exactly as written, including the zero-result diagnostic in Step 2.

**Step P0-2b: Detail enrichment check.** Fields available from `find_attendees` are: firstName, lastName, email, company, registrationType, registrationStatus, checkedIn. If the user's prompt requests any field NOT in that set (examples: phone, title, address, pronouns, custom field answers, registration question answers), AND Step 2 returned 20 or fewer attendees → call `Cvent_MCP:attendee_details` with `attendees = [<every attendee ID from Step 3>]` and merge the result into the record set. If Step 2 returned more than 20 attendees and enrichment is needed → STOP. Output exactly: `I found [N] attendees matching [filter]. Showing full details for groups over 20 is not supported — narrow your search by name or email and I will show the full record.` DO NOT make the call. If the user's prompt does not request any field outside the `find_attendees` set → skip this step entirely. DO NOT call `Cvent_MCP:attendee_details` speculatively.

**Step P0-3.** Output the Lookup Result Template. When 2 or more companies are present, sort rows by company, then last name. Otherwise sort by last name. DO NOT call any write tool. When Step P0-2b ran, include each requested enrichment field as an additional column in the table; use "(empty)" for any value not present.

Lookup Result Template (COPY EXACTLY):

```
[N] attendee(s) in [event title] match [filter as given, e.g. company "Summit Ridge Technologies"]:
| # | Name | Email | Company |
| --- | --- | --- | --- |
| 1 | [first last] | [email] | [company] |
```

If Step 2 produced any `notes` lines (fuzzy event match, near-duplicate companies, page limit), output each one verbatim on its own line after the table. DO NOT add commentary beyond that.

### Pattern 1: Update attendee

**Step P1-1.** Run Resolution Steps 1–4 with `update_context = true`. Apply every STOP condition exactly as written. If Step 2 returned 2 or more attendees → STOP and output the Attendee Candidate Template. DO NOT pick one.

Attendee Candidate Template (COPY EXACTLY):

```
More than one attendee in [event title] matches. Which one do you mean?
| # | Name | Email | Company |
| --- | --- | --- | --- |
| 1 | [first last] | [email] | [company] |
```

**Step P1-2.** Identify every field the user wants to change and its new value. If any new value is missing → ask for it with one question listing the missing fields. DO NOT build a payload with missing values. DO NOT infer a value.

**Step P1-3.** Assign each field to exactly one category using this table. Field names are the exact `Cvent_MCP:update_attendee` parameter names.

| Category | Fields this skill may write |
| --- | --- |
| `contact` | `firstName`, `lastName`, `middleName`, `nickname`, `prefix`, `email`, `ccEmail`, `company`, `title`, `designation`, `workPhone`, `mobilePhone`, `homePhone`, `workAddress`, `homeAddress`, `pronouns`, `biography`, `headline` |
| `registration` | `registrationType` (as `{ id }`), `status`, `note`, `referenceId`, `answers` (registration question responses) |
| `customFields` | one contact custom field: `{ id, value: [..] }` |

Forbidden fields (NEVER write, even if asked): `dateOfBirth`, `socialSecurityNumber`, `nationalIdentificationNumber`, `passport`, `passportNumber`, `npi`, `compliance`, `optOut`, `deleted`, `purged`, `gender`, `emailConfirmation`. If the user asks to change one of these → STOP. Output exactly: `This skill cannot change [field]. That field must be updated in Cvent directly.`

Registration type rule: `registrationType` requires the type's ID. Take it from the Step 4 `attendee_details` response or the Step 1 `event_details` response. If neither response contains the ID for the requested type name → STOP. Output exactly: `I could not find the ID for registration type "[name]" in this event. Provide the registration type ID or update it in Cvent directly.` DO NOT guess an ID.

Custom field rule: each `customFields` entry fully replaces the answer set for that field. The preview MUST show the complete current answer set and the complete new answer set, not a delta.

If the changes span all three categories → split into two calls: Call A covers `contact` + `registration`; Call B covers `customFields`. Each call gets its own preview (Step P1-4) and its own confirmation (Step P1-5). NEVER fold Call B into Call A's confirmation.

**Step P1-4.** Output the Before/After Preview Template. Current values MUST come from the Step 4 `attendee_details` response. DO NOT write anything yet.

Before/After Preview Template (COPY EXACTLY):

```
Attendee: [first last] ([email]) — Event: [event title]
| Field | Current value | New value |
| --- | --- | --- |
| [field] | [current value, or "(empty)"] | [new value] |
Reply "yes" to apply [N] change(s), or tell me what to adjust. Nothing has been changed yet.
```

**Step P1-5 — Confirmation gate (REQUIRED).** Evaluate the user's next reply with these rules in order:

1. If the reply changes any value or adds a field → return to Step P1-2. The previous preview is void.
2. If the reply is not a reply to the preview shown in the immediately preceding turn (the user asked something else, or the preview is from an earlier exchange) → re-output the preview. DO NOT write.
3. If N = 1 and the reply is any affirmative ("yes", "ok", "sure", "sounds good", "go ahead", "confirm", "apply", "do it") → proceed to Step P1-6.
4. If N is 2 or more and the reply is one of "yes", "confirm", "apply", "apply all", or "go ahead" → proceed to Step P1-6.
5. If N is 2 or more and the reply is a softer affirmative ("ok", "sure", "sounds good", "looks fine") → output exactly: `To confirm, apply all [N] changes listed above? Reply "yes" to apply all, or name the fields to apply.` Then re-evaluate the next reply with these same rules.
6. Anything else → DO NOT write. Output exactly: `No changes made. Reply "yes" to apply the preview above, or tell me what to adjust.`

NEVER treat a confirmation given before the current `attendee_details` fetch as valid. NEVER write on a reply that predates the preview.

**Step P1-6.** Call: `Cvent_MCP:update_attendee`
Parameters: `id = <attendee ID>`, plus ONLY the category objects and ONLY the fields confirmed in Step P1-5. NEVER send unchanged fields. NEVER send a full record. NEVER set `registration.emailConfirmation`.

- If the attendee ID appears in `notFound` → STOP. Output exactly: `The update failed: attendee ID [ID] was not found. No changes were made.`
- If the tool returns an error → STOP. Output the error text verbatim inside a code block, then: `No changes were made.` DO NOT retry.
- If the call succeeds → Step P1-7.

**Step P1-7.** Output the Update Result Template.

Update Result Template (COPY EXACTLY):

```
Updated [first last] ([email]) in [event title]:
| Field | Old value | New value |
| --- | --- | --- |
| [field] | [old] | [new] |
```

If a second call (Call B) is pending, return to Step P1-4 for it. DO NOT add commentary.

### Pattern 2: Session management

**Step P2-0 — Tool availability check (NON-SKIPPABLE).** Confirm `Cvent_MCP:find_session`, `Cvent_MCP:add_session_registration`, and `Cvent_MCP:remove_session_registration` are present in the available tool list. If any is absent → STOP. Output exactly: `Session management is not available on this Cvent MCP server yet. I can still update the attendee's record fields if you need that.` DO NOT simulate the session flow. DO NOT describe what would have happened.

**Step P2-1.** Sub-intent is fixed by the Intent detection table (add or remove). If the prompt matched neither add nor remove wording (for example "change [name]'s session") → ask, using the Intent Clarification Template. DO NOT call any tool first.

**Step P2-2.** Run Resolution Steps 1–3 with `update_context = false`. Apply every STOP condition. If Step 2 returned 2 or more attendees → STOP and output the Attendee Candidate Template.

**Step P2-3.** Call: `Cvent_MCP:find_session`
Parameters: `event = { id: <event ID> }`, `title = <session name exactly as the user gave it>`

- If 0 results → STOP. Output exactly: `No session named "[session name]" was found in [event title]. Check the session name and try again.` DO NOT loosen the search. DO NOT retry.
- If 2 or more results → STOP. Output the Session Candidate Template. DO NOT pick one.
- If 1 result → Step P2-4.

Session Candidate Template (COPY EXACTLY):

```
More than one session in [event title] matches "[session name]". Which one do you mean?
| # | Session | Start | Capacity |
| --- | --- | --- | --- |
| 1 | [session title] | [start] | [capacity or "n/a"] |
```

**Step P2-4.** Output the Session Confirmation Template. DO NOT write yet.

Session Confirmation Template (COPY EXACTLY):

```
[Add | Remove] [first last] ([email]) [to | from] "[session title]" in [event title]?
Reply "yes" to proceed. Nothing has been changed yet.
```

**Step P2-5 — Confirmation gate.** Any affirmative ("yes", "ok", "sure", "sounds good", "go ahead", "confirm") given as the immediate reply to the template above → Step P2-6. Any other reply → DO NOT write. Output exactly: `No changes made. Reply "yes" to proceed, or tell me what to adjust.`

**Step P2-6 — Write.**

- Add: Call `Cvent_MCP:add_session_registration` with `attendee = <attendee ID>`, `session = <session ID>`.
- Remove: Call `Cvent_MCP:remove_session_registration` with `attendee = <attendee ID>`, `session = <session ID>`.

If the tool returns an error (already registered, at capacity, not registered) → STOP. Output the error text verbatim inside a code block, then: `No changes were made.` DO NOT retry. DO NOT switch branches.

**Step P2-7.** Output exactly: `[Added | Removed] [first last] ([email]) [to | from] "[session title]" in [event title].`

## What you MUST NOT do

- DO NOT report a tool call you did not make. Every trace line, `tool_calls_made` row, and "I looked up…" statement MUST correspond to a call that actually executed. If you could not call a tool, write `Not called: [tool name] — [reason]`.
- DO NOT describe a hypothetical flow as a completed one. If any step was simulated or assumed, label it `SIMULATED` on the same line.
- DO NOT skip a tool call and substitute reasoning. If a tool returns nothing, report the empty result.
- DO NOT fabricate an event, attendee, session, field value, or ID.
- DO NOT pick a candidate when 2 or more events, attendees, or sessions match.
- DO NOT call `Cvent_MCP:update_attendee`, `Cvent_MCP:add_session_registration`, or `Cvent_MCP:remove_session_registration` in library mode, or before the confirmation gate passed in direct mode.
- DO NOT send fields the user did not confirm changing.
- DO NOT fetch more than 5 pages of `find_attendees` in one batch without the pause in Step 2, and DO NOT paginate by re-querying on `lastModifiedAfter`.
- DO NOT write any field in the forbidden list in Step P1-3, and DO NOT trigger a confirmation email.
- DO NOT loosen a session search or make more than three event searches (S1, S2, S3).
- DO NOT add sections, commentary, or advice beyond the templates. DO NOT reword template text.
- DO NOT enrich attendees with Salesforce or any other CRM data. That capability is intentionally out of scope.

## Final verification checklist (MANDATORY — COMPLETE BEFORE ANY OUTPUT)

- ☐ Step 1 ran and produced exactly one event ID, or stopped with a candidate list or the fixed zero-result message.
- ☐ Step 2 ran with the `event` parameter, or the run stopped before it.
- ☐ Every tool call I am about to report actually executed in this run.
- ☐ No candidate was auto-selected at any step.
- ☐ In library mode: no write tool was called, and the Library Output Template is filled with no added or reordered fields.
- ☐ In direct mode, Pattern 0: an attendee filter was extracted, no write tool was called, the Lookup Result Template was used, and `attendee_details` was called only when the user requested a field outside the `find_attendees` set and the result set was 20 or fewer attendees.
- ☐ In direct mode, Patterns 1 and 2: the preview template was shown, the confirmation gate rules were applied in order, and the write payload contains only confirmed fields.
- ☐ Every fixed output string was copied exactly, not reworded.
- ☐ No section exists in my output that a template did not call for.

If any box is unchecked, DO NOT deliver. Output which step failed and why.

🛠️ Generated by AI - edited and modified by a human
