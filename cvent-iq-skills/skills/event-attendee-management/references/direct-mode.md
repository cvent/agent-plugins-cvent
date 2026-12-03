# Direct mode

A user asks to look up attendees or their segments (Pattern 1), change one attendee's contact or registration fields (Pattern 2), add or remove an attendee from a session (Pattern 3), invite or register a person who isn't in the event yet (Pattern 4), add or remove an attendee's role (Pattern 5), remove an invitee from the event (Pattern 6), record a check-in, check-out or no-show (Pattern 7), or transfer a registration to a substitute (Pattern 8). Pattern 1 also covers an attendee's orders and the sessions and add-ons they hold. Read this file when a user prompt invokes the skill. SKILL.md defines the Resolution steps; this file defines intent detection, Pattern 1, the lookup output and how to output each STOP. Patterns 2 to 8 live in `references/writes.md`.

## Contents

- Output rules for Resolution steps
- Intent detection
- Pattern 1: Lookup (read-only), including segment membership
- Patterns 2 to 8: writes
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
| A request (not a question) with "remove from [event]", "take off the invitation list", "delete the invitee", "remove the invitee", "delete [name] from [event]", "delete the attendee", "they were invited by mistake", "get [name] out of [event]" + a person + an event (no session named) | Pattern 6 — Remove from event |
| A request (not a question) with "check in", "check [name] in", "mark as attended", "mark as participated", "record attendance", "badge didn't scan", "check out", "undo the check-in", "mark as a no-show", "didn't show up, fix the record" + a person + an event or a session | Pattern 7 — Check-in or no-show |
| "who", "find", "look up", "show", "list", "is/are ... registered", "is/are ... attending", "did ... register", "did ... attend", "anyone from" + a name, email, or company | Pattern 1 — Lookup |
| A request (not a question) with "substitute", "transfer [name]'s registration", "send [new person] in [name]'s place", "replace [name] with [new person]", "give [name]'s spot to" + a registered person + an event | Pattern 8 — Transfer |
| "what did [name] pay", "how much does [name] owe", "balance", "amount due", "what did [name] buy", "[name]'s orders", "payment method", "was [name] charged" + a person + an event | Pattern 1 — Lookup, orders |
| "what sessions is [name] registered for", "is [name] in / registered for [session]", "[name]'s agenda", "which add-ons / extras / optional items did [name] pick" + a person + an event | Pattern 1 — Lookup, products |
| "is [name] in the [segment] segment", "is [name] a VIP", "which segments is [name] in", "what groups is [name] in", "is [name] part of [segment]" + a person + an event | Pattern 1 — Lookup, segment membership |

A prompt can match both Pattern 2 rows (for example a title change and a registration note). That is one Pattern 2 request; Step P2-3 splits it.

"Remove [name]" with no object, and no session or event wording to decide it → ask: `Do you want to remove [first last] from a session, remove them from [event] altogether, or cancel their registration?` A session named → Pattern 3 remove. "Cancel" → Pattern 2 cancel. "Remove [name]'s contact" or "delete [name]'s contact" with no event → the SKILL.md Scope contact decline line, no tool call.

"Check-in staff" is a role (Pattern 5); "check [name] in" is attendance (Pattern 7). "Did [name] check in" is a question → Pattern 1.

"Transfer" is Pattern 8 only when a new person takes the place. "Move Sam to the Tuesday workshop" is a session change (Pattern 3, ask add or remove); "change Sam's registration type" is Pattern 2. A refund, charge or order change mentioned with a transfer → run Pattern 8; the Scope money line applies to the money part.

The Pattern 5 row wins over the Pattern 3 and Pattern 4 rows. "Add Utkarsh as a session moderator for the keynote" is Pattern 5, and the session it names is the role's session, not a session registration. "Register Dana and make her check-in staff" is Pattern 5; `references/roles.md` runs the registration first.

A question such as "did Bob register for the Tuesday workshop" or "is Sam registered for the keynote" is a lookup, not a session add; it matches the Pattern 1 products row (Step P1-7).

Intent Clarification Template (required content):

```
I can do one of these things for [attendee name or "this attendee"]:
1. Look up their registration and show what is on record.
2. Update a field on their attendee record (contact details, title, company, registration type, or a question response).
3. Add them to or remove them from a session.
4. Invite or register them for the event.
5. Add or remove a role (moderator, check-in staff, video host).
6. Remove them from the event (invitees who never responded only).
7. Record a check-in, check-out or no-show for the event or a session.
8. Transfer their registration to someone else (they lose their place).
Which one do you want?
```

Use the attendee's name if the prompt gives one; otherwise use "this attendee". If the reply to this template picks none of the options (for example "yes") → output: `Reply 1 to 8 to choose what to do.` DO NOT call any tool.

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

- Upcoming event guard: after Step 1 resolves the event, if the table mapped to `true` or `false` AND the event `status` is `Upcoming` → omit the filter and add this line to `notes`: `[event title] has not started, so the check-in filter was not applied. Showing registrants; the Checked in column shows any check-ins already recorded.` DO NOT say that no one is checked in: an Upcoming event can already have check-ins recorded. If Step 1 was skipped and `status` is unknown → skip this guard and keep the mapped filter.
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

**Step P1-5: Segment membership (segment questions only).** Run this step only when Intent detection matched the segment row. It is read-only and replaces Steps P1-3 and P1-4 for that question. Tool availability: if `list_attendee_segments` is not in the connection → STOP. Output: `Segment lookups aren't available in your Cvent connection.` DO NOT fall back to another tool.

1. **One attendee.** Step 2 must return exactly 1 attendee. 2 or more → STOP with the Attendee Candidate Template from `references/writes.md`. 0 → the Step 2 zero-result stop.
2. **Resolve the segment** (when the question names one). Call `search_segments_by_name` with `request = { eventId: <event ID>, segmentName: <the name as the user said it, with "segment" and "the" removed> }`. Planners shorten names ("VIP" may be "VIP Guests (Manual)"), so a partial match is expected.
   - 1 segment → use its id.
   - 2 or more → STOP. Output: `More than one segment in [event title] matches "[name]". Which one do you mean?` then a numbered list of `name (type)`. DO NOT pick one. Follow `nextCursor` (including an empty string) up to 3 pages before listing.
   - 0 segments → STOP. Output: `No active segment in [event title] matches "[name]". Check the segment name, or ask me which segments [first last] is in.` DO NOT say the segment doesn't exist; it may be inactive or named differently.
3. **Membership.** Call `list_attendee_segments` with `request = { eventId, attendeeId, segmentId }` for a yes/no question, or `{ eventId, attendeeId }` for "which segments". Follow `nextCursor` (including an empty string) until absent, up to 5 pages; if more remain, add this line to `notes`: `Showing the first [N] segments; more exist.`
4. **Output** (required content):
   - Yes/no, member: `Yes. [first last] is in "[segment name]" ([type]) in [event title].`
   - Yes/no, not a member: `No. [first last] is not in "[segment name]" in [event title].`
   - Which segments, 1 or more: `[first last] is in [N] segment(s) in [event title]:` then one line per segment, `[name] ([type])`, ordered as returned.
   - Which segments, none: `[first last] is not in any active segment in [event title].`
   - Always add: `Registration status: [status]` when `attendee_details` was already read for this attendee in this conversation; otherwise DO NOT make an extra call for it.
   - An `error` object in either response → output its `message` verbatim inside a code block, then the `suggestedNextStep` as a plain sentence. DO NOT retry.

DO NOT explain why the attendee is in a segment, DO NOT list a segment's members, and DO NOT offer to add or remove them; those are the Segments skill's. If asked, output the SKILL.md Scope segment decline line.

**Step P1-6: Orders (orders questions only).** Read-only; replaces Steps P1-3 and P1-4 for that question.

1. Tool availability: `list_attendee_orders` absent → STOP: `Order lookups aren't available in your Cvent connection.`
2. Step 2 must return exactly 1 attendee (2 or more → the Attendee Candidate Template; 0 → the Step 2 zero-result stop).
3. Event type (`event_details`, or reuse): `CventEssentials` or `CventWebinar` → STOP: `Cvent doesn't list orders for [Essentials | Webinar] events through this connection. Check [first last]'s registration in Cvent.`
4. Call `list_attendee_orders` with `eventId`, `attendeeId`, and `limit = 20`. Add `type` only when the user asked for one kind ("refunds" → `Online Refund` and, in a second call, `Offline Refund`; "charges" likewise). Add `startDate`/`endDate` only when the user gave a window, converted from the event timezone to UTC. Page with `nextCursor` (same eventId, attendeeId and filters) up to 3 pages; if more remain add to `notes`: `Showing the newest [N] of [totalCount] orders.`
5. Results:
   - `GUEST_ATTENDEE` → `errorDetails[0].message` is the primary attendee's id. Resolve it with `attendee_details` and output: `[first last] is a guest of [primary first last] in [event title]. Guests' orders sit on the primary registrant's record. Ask me for [primary first last]'s orders to see them.` DO NOT fetch the primary's orders unasked.
   - `NOT_FOUND` → `No orders could be loaded for [first last] in [event title].` (Access failures also return NOT_FOUND.)
   - `UNSUPPORTED_EVENT_TYPE` → the step 3 line.
   - `VALIDATION_FAILED`, `INVALID_CURSOR`, `TOOL_ERROR` → the error text verbatim in a code block, then `No orders were loaded.` Retry once only on "retry".
   - Empty `data` → `[first last] has no orders in [event title].`
6. Output (required content): `[first last] ([email]) has [totalCount] order(s) in [event title]:` then a table, newest first, one row per order: `Order` (`orderNumber`), `Invoice` (`invoiceNumber`), `Date` (`orderDate`, converted from UTC to the event timezone; say so), `Type` (`type`), `Ordered` (`amountOrdered`), `Paid` (`amountPaid`), `Due` (`amountDue`), `Payment method` (`paymentMethod`). A field the response doesn't carry → `(not returned)`; `type` and `paymentMethod` can be missing on some orders. Mark an order with `cancelled: true` as `(cancelled)` after its number. Show `discounts` only when non-empty. Show amounts exactly as returned, with the event `currency` when known. DO NOT add amounts across orders, net charges against refunds, or say what the attendee "owes" unless a `due` value is returned; then say `Due on order [number]: [amount]`.
7. DO NOT offer a refund, charge or order change. If asked, output the SKILL.md Scope money decline line.

**Step P1-7: Sessions and add-ons held (products questions only).** Read-only; replaces Steps P1-3 and P1-4 for that question.

1. Tool availability: `list_attendee_registered_products` absent → STOP: `Looking up which sessions or add-ons [first last] holds isn't available in your Cvent connection yet.` DO NOT fall back to `list_session_registrants` or attendance reports; they don't answer this.
2. Step 2 must return exactly 1 attendee; event type `CventEssentials` or `CventWebinar` → STOP: `Cvent doesn't list sessions or add-ons per attendee for [Essentials | Webinar] events through this connection.`
3. Call `list_attendee_registered_products` with `eventId`, `attendeeId` and `productType = "SESSION"` (sessions, agenda, "is [name] in [session]") or `"OPTIONAL_ITEM"` (add-ons, extras). Page with `nextCursor` up to 3 pages.
4. Output (required content):
   - Sessions: `[first last] holds [totalCount] session(s) in [event title]:` then `Session`, `Start` (event timezone), `Status` (`Included with registration` for INCLUDED, `Registered`, `Waitlisted`). Cancelled sessions are not returned; say so in one line when the user asked about a specific session that isn't listed: `[first last] doesn't hold "[session]" (cancelled sessions aren't listed).`
   - "Is [name] in [session]": resolve the session with Pattern 3 Step P3-4 first, then answer `Yes, [status]` or `No` from the list by session id.
   - Add-ons: `[first last] picked [totalCount] add-on(s):` then `Item`, `Code`, `Type`, and `Quantity` or `Amount paid` as returned. A guest always has none: say `Guests don't hold add-ons; check the primary registrant.` when the list is empty and the record is a guest (when known).
   - Errors: `NOT_FOUND` → `No sessions or add-ons could be loaded for [first last].`; others → verbatim in a code block, no retry.

## Patterns 2 to 8: writes

When Intent detection picks Pattern 2, 3, 4, 5, 6, 7 or 8 → read `references/writes.md` now, before any tool call, and follow it. For Pattern 5, also read `references/roles.md` and follow it. A lookup never reads that file.

## Checklist (direct mode)

- ☐ The Out of scope table was checked before intent detection, and a decline made no tool call.
- ☐ Pattern 1: an attendee filter was extracted, the Step P1-1 check-in wording table was applied, the Upcoming event guard was applied, no write tool was called, and `templates/lookup-result.md` was used.
- ☐ Pattern 1: `attendee_details` was called at most once per result set, only in Step P1-3, only within the detail limit.
- ☐ Pattern 1: the `Checked in` column is populated or the over-limit note was emitted, and near matches appear only in the near-match table.
- ☐ Pattern 1 orders and products: event type checked first; one attendee; amounts shown as returned, never summed or netted; `GUEST_ATTENDEE` named the primary; a missing tool stopped with its line, with no fallback.
- ☐ Pattern 1 segment question: exactly 1 attendee; the segment was resolved with `search_segments_by_name` and never picked from 2 or more matches; a yes/no used `segmentId`; no explanation, member list or segment change was offered.
- ☐ Patterns 2 to 8: `references/writes.md` (and `references/roles.md` for Pattern 5) was read before the first tool call, and every item on its checklist is complete.

🛠️ Generated by AI - edited and modified by a human
