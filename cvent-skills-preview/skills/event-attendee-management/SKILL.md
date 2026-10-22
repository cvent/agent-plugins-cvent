---
name: event-attendee-management
description: "Looks up specific Cvent attendees by name, email, or company in one event, and edits, cancels, invites, or adds them to sessions after a preview. Do NOT use for rosters, counts, or pacing."
---

# Event & Attendee Management

Version 3.1.0 · Owner: Matt Jenkins

This skill resolves a Cvent event and the attendees in it, then either returns them (lookup or library use) or changes them (contact edit, registration edit, session add or remove, invite or register) behind a preview-and-confirm gate. It is part of the Cvent IQ Skill library.

## Scope

Use this skill for:

- Lookups: "who from [company] is registered for [event]", "who from [company] attended or checked in at [event]", "did Bob register for [event]"
- Edits: "update Jane's email", "fix the company on Bob's record", "cancel Lee's registration"
- Session adds and removes: "add Sam to the keynote", "remove Priya from the roadmap session"
- New people: "add Dana to [event] as an invitee", "invite Dana to [event]", "register Dana for [event]"

Do NOT use for full-event rosters, registrant counts, or audience breakdowns (use audience-composition-snapshot), or registration pacing (use registration-pacing-check).

> **Interface note:** Wherever this skill asks the user to choose (event, attendee, contact or session candidates, intent clarification), use your client's interactive choice prompt if it has one. Otherwise present the options as a numbered list in a standalone message and wait for the reply before proceeding.

## Required tools

All tools come through the Cvent MCP connection. Tool names in this skill are bare (`find_attendees`). The connector name depends on the install, so match each tool by name under any connector.

| Use | Read tools | Write tools |
| --- | --- | --- |
| Lookups and library calls | `find_events`, `find_attendees`, `attendee_details` | none |
| Contact edits | `list_contacts` | `update_contact` |
| Registration edits | `attendee_details` | `update_attendee_registration` |
| Session adds and removes | `list_sessions`, `event_details` | `create_session_registration`, `delete_session_registration` |
| Invites and registrations | `find_attendees`, `list_contacts` | `create_contact`, `create_invitee`, `update_attendee_registration` |

A lookup or library call needs only the lookup row. A write pattern stops when a tool it needs is not in the connection (`references/writes.md`, Rules for every write). DO NOT call `update_attendee`; it is roles only.

## MCP connection check

If any Cvent tool returns a connection error, authentication failure, or no response at all (as distinct from an empty result), stop immediately and output exactly:

> "It looks like the Cvent data connection isn't active for this session. To use this skill, your administrator needs to enable the Cvent MCP integration. Once it's connected, I can pull live event data for you."

DO NOT silently skip the step, retry in a loop, or return a generic tool error to the user. A permission error on one tool is not a connection failure; report it as that step's error.

## How the files fit

Read `references/mcp-tool-map.md` in full before the first write call (Patterns 2, 3 and 4) in this conversation, and whenever a Cvent tool returns an error or a response shape this file does not describe. A Pattern 1 lookup or library call does not need it; the rules it needs are written at each step.

Stop messages and one-line outputs are written inline at the step that sends them. Multi-line output templates live in `templates/` or in the mode file.

## Choose the mode

| Who invoked the skill | Mode | Read next |
| --- | --- | --- |
| Another Cvent IQ skill, passing `event_identifier` | Library mode | `references/library-mode.md` |
| A user prompt | Direct mode | `references/direct-mode.md`, then `references/writes.md` when Intent detection picks Pattern 2, 3 or 4 |

Both modes run the Resolution steps below. The mode file says which steps to run, how to output each STOP, and which template to use.

## Resolution steps (RUN IN ORDER)

A step may be skipped ONLY under the skip rule written at that step. When a step STOPs, the mode file defines the output.

**More results exist** means the response has `nextCursor`, or `truncated: true`, or both. `find_events` and `find_attendees` return at most 100 results per response.

### Step 1: Resolve the event

**Skip rule.** Skip this step when an event ID is available, using this precedence:

1. The current prompt or the caller's `event_identifier` gives an event ID → skip; use that ID.
2. The current prompt names an event by name only → run this step, unless that name matches the event title already held in context, in which case skip and use that event's ID.
3. The current prompt names no event → skip when prior context supplies an event ID (an earlier turn, a document in context, or any other source); use that ID.

When skipping, use the event title and `status` from the same context if present; otherwise use the event ID wherever a template asks for `[event title]`, and treat `status` as unknown. Step 2 catches an ID that does not exist.

**Extract the event name.** `[input]` is the event name as the user or caller wrote it, with these removed: surrounding words ("at", "for", "the", "event") and time phrases ("this year", "last year", "next year", "this month", "next month", "this week", "next week", "upcoming", "latest", "recent"). Keep digits that are part of the name (for example "2026"). Example: "acme con this year" → `acme con`.

**Search.** Build search term S1: `[input]`, trimmed. If S1 is longer than 15 characters, truncate to the first 15 characters. If S1 is shorter than 3 characters → STOP. Stop message: `The event name "[input]" is too short to search. Provide at least 3 characters.`

Call 1: `find_events`
Parameter: `title = S1`

- If 1 result and no more results exist → proceed to Step 2. DO NOT call `event_details` to re-confirm; the `status` field in this response is the liveness signal.
- If 2 or more results, or more results exist → go to **Candidate handling** below.
- If 0 results → build S2 and make Call 2.

Build search term S2: remove all digits and punctuation from S1, collapse repeated spaces, trim, truncate to 15 characters. If S2 is identical to S1, or S2 is shorter than 3 characters → skip Call 2 and STOP with the zero-result message below.

Call 2: `find_events`
Parameter: `title = S2`

- If 1 result and no more results exist → proceed to Step 2 and add this line to `notes`: `Event resolved via fuzzy match on "[S2]" from "[input]".`
- If 2 or more results, or more results exist → go to **Candidate handling**.
- If 0 results → build S3 and make Call 3.

Build search term S3: the first 4 characters of S2. The `title` filter is a plain substring match, so a slug such as `acmecon` never matches a spaced title such as "Acme Con 2026"; the first word fragment does. If S2 is 4 characters or shorter (so S3 would equal S2) → skip Call 3 and STOP with the zero-result message below.

Call 3: `find_events`
Parameter: `title = S3`

- If 1 result and no more results exist → proceed to Step 2 and add this line to `notes`: `Event resolved via fuzzy match on "[S3]" from "[input]".`
- If 2 or more results, or more results exist → go to **Candidate handling**. A short fragment is expected to return several candidates; the candidate list is the correct outcome.
- If 0 results → STOP with the zero-result message.

Zero-result stop message (COPY EXACTLY): `No event matching "[input]" was found. Searched: "[S1]"[, "[S2]"][, "[S3]"].`

DO NOT make a fourth search call. DO NOT call `find_events` without a `title` parameter. DO NOT pick a partially matching event as a stand-in. DO NOT fetch further `find_events` pages.

**Candidate handling (2 or more results, or more results exist).**

STOP. DO NOT select a candidate. Order the candidates with this exact sort:

1. Events with `status` of `Upcoming` or `Ongoing` first; all other statuses after.
2. Within each group, keep the order the tool returned.

Every candidate in the response MUST appear. NEVER drop a candidate. If more results exist, add this line to `notes`, where `[search term]` is the S1, S2, or S3 value used in that call: `More events match "[search term]" than shown. Give a longer part of the event name to narrow the list.`

Direct mode outputs the Candidate List Template (COPY EXACTLY), then any `notes` lines:

```
More than one event matches "[input]". Which one do you mean?
| # | Event | Status | Start date |
| --- | --- | --- | --- |
| 1 | [title] | [status] | [startDate] |
| 2 | [title] | [status] | [startDate] |
```

Library mode returns the same rows in `event.candidates` and sets `event.id` to `null`.

### Step 2: Resolve the attendee(s)

Call: `find_attendees`
Parameters: `event = { id: <event ID from Step 1> }`, plus every filter the caller or user supplied, exactly as supplied.

NEVER call this tool without the `event` parameter. NEVER search across events.

If the first call returns an error saying the event does not exist → STOP. Stop message: `Event ID [ID] does not exist in this Cvent account.`

**Name rule.** `name` is a starts-with match on first name OR last name. When the user gives a full name, pass ONLY the first name as `name`, then match the last name yourself against the returned records. DO NOT pass "First Last" as one string.

**Company rule.** `company` takes one string.

- More than 5 values → STOP. DO NOT call the tool. Stop message: `This skill looks up at most 5 companies at a time. You gave [N]. Split the list and ask again.`
- 2 to 5 values → make one call per company value, in the order given. Each call gets `event`, that ONE `company` value exactly as supplied, and every other supplied filter. Merge all results into one result set and remove only exact duplicate attendee IDs. Record each company value that returned zero attendees.
- DO NOT call the tool without the `company` filter and then filter companies yourself. DO NOT match company names yourself outside the near-match rule below.

**Paging rule.** **Page limit = 5 pages** per fetch batch. This is a tunable setting; change it here only, based on test results. Every other mention says "the page limit". This rule is the same in direct mode and library mode; the mode files define only the output.

- While `nextCursor` is present, call `find_attendees` again with `event = { id: <event ID> }` and `cursor = <nextCursor>`, and no other parameters, up to the page limit. Combine all pages before applying the table below.
- If a response has `truncated: true` and no `nextCursor`, no next page can be fetched. Stop fetching and keep the records fetched.
- With 2 or more company values, each company value is its own batch, processed in the order given. If a company value's batch reaches the page limit with `nextCursor` still present, stop fetching and DO NOT start the remaining company values. Record that company value as the **cursor company** and the unstarted values as **not yet searched**.
- Resuming (the mode file's "continue" or `cursor` input) continues the cursor company from the saved cursor, then runs each not-yet-searched company value in order. Company values already finished are not called again. A resume never repeats the first filtered call.

**Result handling.** Every reference to how many attendees "Step 2 returned" means the merged, paged result set after all filters, including the last-name match. Use the first row that matches:

| Result | Action |
| --- | --- |
| `nextCursor` still present when the page limit is reached | Stop fetching and keep the records fetched. Apply the mode file's page-limit rule. |
| `truncated: true` with no `nextCursor` | Stop fetching and keep the records fetched. Apply the mode file's capped-with-no-cursor rule. |
| 1+ attendees, and no company value returned zero | Step 3. |
| 1+ attendees, and 1+ company values returned zero | Diagnostic call, then near-match rule for each zero-result value, then Step 3. |
| 0 attendees, and a `company` filter was supplied | Diagnostic call, then near-match rule for each company value. Add this line to `notes`: `Zero attendees match the filter as given. [N] attendees exist in the event with the other filters kept; company values present: [distinct company list].` Then STOP; the mode file defines the output. |
| 0 attendees, and no `company` filter | STOP. Stop message: `No attendees match this filter in [event title].` |

**Diagnostic call.** `find_attendees` with `event = { id: <event ID> }` and every supplied filter EXCEPT `company` and `name`. Make it ONLY when a `company` filter was supplied, and at most once per run, even when several company values returned zero. DO NOT page it. If more results exist in its response, add this line to `notes`: `Near-match check covered the first page of attendees only.`

**Near-match rule** (company values only). For each company value that returned zero:

1. Build the company match key for the value and for every distinct company string in the diagnostic results. To build the key: lowercase the string; remove all spaces and punctuation; then remove one trailing `inc`, `llc`, `ltd`, `corp`, or `co` if present. Example: "Crest point Energy" → `crestpointenergy`; "Crestpoint Energy, Inc." → `crestpointenergy`.
2. Every diagnostic attendee whose company key equals the value's key is a **near match**. Record it with the value as given and the stored company string.
3. If there are no near matches for the value, add this line to `notes`: `No match for "[value as given]".`

Near matches are returned in the separate near-match table (direct mode) or `near_matches` block (library mode). They come from the diagnostic response, so no extra call is needed. DO NOT merge them into the main result set. DO NOT re-query with the stored company name. DO NOT guess an alternate spelling and re-query.

### Step 3: Map identifiers (ZERO tool calls)

**Skip rule.** Skip this step when every attendee returned in Step 2 was already mapped with the same event ID earlier in this conversation. Reuse those values.

For every attendee returned in Step 2, record: event ID, attendee ID, first name, last name, email, company. All values come from the Step 2 response. DO NOT call another tool in this step.

When 2 or more attendees were returned, ALSO build the `by_company` grouping. Group on the exact company string as Cvent returned it. DO NOT merge near-duplicate company strings. If two company strings differ only by case, punctuation, or a suffix such as `Inc`, `LLC`, `Corp`, add this line to `notes`: `Near-duplicate company names present: "[A]" and "[B]". Not merged.`

### Step 4: Fetch registration context (Pattern 2 registration edits only)

Run this step ONLY when Pattern 2 in `references/writes.md` calls for it for a registration edit, and ONLY when Step 2 returned exactly 1 attendee. Contact edits use `list_contacts` instead (`references/writes.md` Step P2-4). Library mode never runs it.

Call: `attendee_details`
Parameter: `attendees = [<the attendee ID from Step 3>]`

- If the ID appears in `notFound` → STOP. Stop message: `Attendee ID [ID] could not be loaded. No changes were made.`
- Otherwise record: registration status, registration type (name and ID), admission item ID, note, reference ID and every registration question answer.

## What you MUST NOT do

- DO NOT report a tool call you did not make. Every trace line, `tool_calls_made` row, and "I looked up…" statement MUST correspond to a call that actually executed. If you could not call a tool, write `Not called: [tool name] — [reason]`.
- DO NOT output an update, invite or session result unless the write call executed and succeeded in this run.
- DO NOT describe a hypothetical flow as a completed one. If any step was simulated or assumed, label it `SIMULATED` on the same line.
- DO NOT skip a tool call and substitute reasoning, except where a step's skip rule allows it. If a tool returns nothing, report the empty result.
- DO NOT fabricate an event, attendee, contact, session, field value, or ID.
- DO NOT pick a candidate when 2 or more events, attendees, contacts, or sessions match. A wrong pick writes to the wrong person's record.
- DO NOT call a write tool (`update_contact`, `create_contact`, `create_invitee`, `update_attendee_registration`, `update_attendee`, `create_session_registration`, `delete_session_registration`) in library mode, or before its own confirmation gate passed in direct mode.
- DO NOT let one "yes" cover more than one write call. Each preview shows one change, so a "yes" says nothing about the next.
- DO NOT call `update_attendee`. It is roles only, and no pattern here uses it.
- DO NOT send `userIntent` in any payload. The platform adds it.
- DO NOT call `find_attendees` without a `company` filter to filter companies yourself, and DO NOT merge near-match attendees into the main result set.
- DO NOT fetch past the page limit in one batch without applying the page-limit rule.
- DO NOT send fields the user did not confirm changing, or write a forbidden field. Set `emailConfirmation` only from the user's answer to the cancellation-email question.
- DO NOT report an accepted session write or a `PROCESSING` registration write as done. Cvent finishes both in the background, so the change may not exist yet.
- DO NOT make more than three event searches (S1, S2, S3), or more than one broader session search after a zero-result session title search.
- DO NOT add sections, commentary, or advice beyond the templates and the lines a step tells you to output. DO NOT reword template text. Customers compare runs, so the same case must read the same.

## Final verification checklist (MANDATORY — COMPLETE BEFORE ANY OUTPUT)

- ☐ The mode file was read before the first Cvent tool call, `references/writes.md` was read before any Pattern 2, 3 or 4 tool call, and `references/mcp-tool-map.md` was read before the first write call or after an unexpected tool response.
- ☐ Step 1 ran and produced exactly one event ID, stopped with a candidate list or the fixed zero-result message, or was skipped under its skip rule and precedence.
- ☐ Step 2 ran with the `event` parameter on every call, including cursor calls, or the run stopped before it.
- ☐ With 2 or more company values: one `find_attendees` call per value, no company matching of my own outside the near-match rule, and near matches kept out of the main result set.
- ☐ Step 4 ran only for a Pattern 2 registration edit and only for exactly 1 attendee.
- ☐ Each write call had its own preview and its own "yes", and no payload contains `userIntent`.
- ☐ No update, invite or session result was output for a write that did not execute and succeed.
- ☐ Every tool call I am about to report actually executed in this run.
- ☐ No candidate was auto-selected at any step.
- ☐ Every item on the mode file's checklist is complete.
- ☐ Every fixed output string was copied exactly, not reworded.
- ☐ No section exists in my output that a template did not call for.

If any box is unchecked, DO NOT deliver. Output which step failed and why.

🛠️ Generated by AI - edited and modified by a human
