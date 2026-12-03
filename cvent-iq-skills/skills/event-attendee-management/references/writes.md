# Writes (direct mode)

A user asks to change one attendee's contact or registration fields (Pattern 2), add or remove an attendee from a session (Pattern 3), invite or register a person who isn't in the event yet (Pattern 4), add or remove an attendee's role (Pattern 5, in `references/roles.md`, which reuses this file's rules, gate and flows), remove an invitee from the event (Pattern 6), record a check-in, check-out or no-show (Pattern 7), or transfer a registration to a substitute (Pattern 8). Read this file when `references/direct-mode.md` Intent detection picks Pattern 2, 3, 4, 5, 6, 7 or 8. SKILL.md defines the Resolution steps; `references/direct-mode.md` defines how to output each Resolution STOP.

## Contents

- Rules for every write
- Pattern 2: Update attendee
- Pattern 3: Session management
- Pattern 4: Invite or register a new person
- Registration chains
- Pattern 6: Remove an invitee from the event
- Pattern 7: Check-in, check-out and no-show
- Pattern 8: Transfer a registration to a substitute
- Checklist (writes)

## Rules for every write

- **Tool availability.** Before a pattern's first write, confirm the write tool is in the available tool list, under any connector name. If it is absent → STOP. Output: `[tool name] isn't available in your Cvent connection, so I can't make this change. No changes were made.` Pattern 3 has its own check (Step P3-1).
- Read `references/mcp-tool-map.md` in full before the first write call in this conversation.
- One write call = one preview = one "yes", except in a registration chain (Registration chains, after Pattern 4), where one Chain Preview and one affirmative cover every step. Any other request that needs 2 or more write calls gives each call its own preview and its own "yes". If a later call is no longer needed, skip it without asking.
- Send only the fields the user confirmed. NEVER send `userIntent`.
- Send every write argument as native JSON objects (`references/mcp-tool-map.md`, Argument format).
- A tool error stops the flow. Output the error text verbatim inside a code block, then `No changes were made.` unless the step's error table says otherwise. DO NOT retry unless that table says so. DO NOT switch to another write tool.
- If the user asks to try again after an error, show the preview again and make ONE more call with the same payload after their affirmative. If that call fails too, stop. DO NOT retry an error the table marks as not retryable. NEVER change the payload shape or ID format to get around an error. The one exception is the create-to-update switch in a registration chain. In a registration chain, a failed step is retried once without asking (Registration chains); this rule applies only after the chain has stopped.
- Report only what the error text and tool results show. DO NOT guess at the cause or describe a tool's schema.
- **"Check" replies.** After any line that ends `Reply "check" and I'll read the record again` (or `read it again`), treat "check", "yes", "ok", "check again", "try again", "go ahead" and "refresh" as "check": run the read that line promises. It is a read, so no confirmation is needed. NEVER treat these as permission to call the write again; "retry" is the only word that repeats a write, and only where a step offers it.
- **`NOT_FOUND` on a found attendee.** When `update_attendee_registration`, `update_attendee` or `delete_attendee` returns `NOT_FOUND` for an attendee id that Step 2 returned in this conversation, the attendee is a guest (Cvent hides guests from these tools by design, and `attendee_details` doesn't flag them). Output the SKILL.md guest stop message. DO NOT retry, and DO NOT say the attendee is no longer in the event. If Step 2 didn't return that id in this conversation, use the step's own `NOT_FOUND` line.
- **Processing re-read rule.** When `update_attendee_registration` returns `state = PROCESSING`, re-read with `attendee_details` (SKILL.md Step 4, run fresh). If the first re-read doesn't show every new value, re-read once more. A change to `Cancelled` often needs the second read: a cancel can still show `Accepted` on the first re-read and show `Cancelled` about a minute later, while registers usually show on the first re-read. Make at most 2 re-reads per write. Mark these reads as `PROCESSING` re-reads; SKILL.md Step 4 never reuses them.

Attendee Candidate Template (required content), used by Patterns 2, 3, 5, 6, 7 and 8 when Step 2 returned 2 or more attendees:

```
More than one attendee in [event title] matches. Which one do you mean?
| # | Name | Email | Company |
| --- | --- | --- | --- |
| 1 | [first last] | [email] | [company] |
```

## Pattern 2: Update attendee

Pattern 2 has two kinds of edit, and each goes to a different tool:

| Kind | Tool | Current values come from |
| --- | --- | --- |
| Contact edit: contact standard fields and contact custom fields | `update_contact`, written to the attendee's `contact.id` | `list_contacts` by that id, after SKILL.md Step 4 supplies it |
| Registration edit: status, registration type, admission item, note, reference ID, visibility, registration question answers | `update_attendee_registration` | `attendee_details` (SKILL.md Step 4) |

**Contact Snapshot rule (contact edits).** Some events keep their own copy of each invitee's contact (Contact Snapshot). On such an event the attendee's `contact.id` from `attendee_details` is the event's copy, not the address-book record; on any other event it is the address-book record. Either way, writing to `attendee_details.contact.id` changes what the planner sees on that event, which is what a planner working on an event means. To tell the two apart, compare that id with the id `list_contacts` returns for the same email: different ids → snapshot event; the same id → ordinary event. The comparison is silent; never show it to the user. It decides one preview line (Step P2-4). Don't claim the event copy and the address-book record are always separate: a new contact registering on a snapshot event starts with the same data in both.

**Step P2-1.** Run SKILL.md Resolution Steps 1–3. Apply every skip rule and STOP condition exactly as written. If Step 2 returned 2 or more attendees → STOP and output the Attendee Candidate Template. DO NOT pick one.

**Step P2-2.** Identify every field the user wants to change and its new value. If any new value is missing → ask for it with one question listing the missing fields. DO NOT build a payload with missing values. DO NOT infer a value.

**Step P2-3.** Assign each field to exactly one category with this table. Field names are the exact tool parameter names.

| Category | Fields this skill may write | Tool |
| --- | --- | --- |
| Contact standard field | `firstName`, `lastName`, `middleName`, `nickname`, `salutation`, `email`, `ccEmail`, `company`, `title`, `designation`, `pronouns`, `workPhone`, `homePhone`, `mobilePhone`, `workFax`, `homeFax`, `pager`, `workAddress`, `homeAddress`, `primaryAddressType`, `personalWebsite`, `linkedInUrl`, `facebookUrl`, `twitterUrl` | `update_contact` (`standardFields`) |
| Contact custom field | a contact custom field: `{ id, value: [..] }` | `update_contact` (`customFields`) |
| Registration field | `status`, `registrationType` (as `{ id }` or `{ name }`), `admissionItem` (as `{ id }` or `{ name }`), `note`, `referenceId`, `visibility`, `answers` (registration question responses) | `update_attendee_registration` (`registration`) |

A user who says "prefix" or "honorific" means `salutation`. A request to add or remove an attendee's role (moderator, check-in staff, video host, speaker) is not a field edit → Pattern 5 (`references/roles.md`).

Forbidden fields (NEVER write, even if asked): `dateOfBirth`, `socialSecurityNumber`, `nationalIdentificationNumber`, `passport`, `passportNumber`, `npi`, `compliance`, `optOut`, `deleted`, `purged`, `gender`, `sourceId`. If the user asks to change one of these → STOP before any tool call in this step or later. Output: `This skill cannot change [field]. That field must be updated in Cvent directly.`

`emailConfirmation` is set by status, never as a field edit:

- Cancel (Accepted or Pending Approval → Cancelled): the user chooses. `true` sends Cvent's cancellation email, if the cancellation email is active on the event; `false` sends none. Unless the request already says whether to email the person ("and send confirmation", "don't email them"), ask before the preview (required content):

  ```
  Should Cvent send [first last] a cancellation email? Reply "send email" or "no email".
  ```

  DO NOT output the preview until the user answers. A reply that is neither → ask again. NEVER default to either answer. Add the `Cancellation email` row to the preview (`(none)` → `Send (if enabled for this event)` or `Don't send`) and send the answer.
- Register (No Response → Accepted, in Pattern 4 or in a Pattern 2 registration edit): the user chooses. `true` sends Cvent's registration confirmation email; `false` sends none. Ask the Step P4-3 question before the preview, add the `Confirmation email` row to the preview, and send the answer.
- Every other status change (Pending Approval, Denied Approval, Declined, Visited): leave it out. No email is sent.

Registration type and admission item rule: send `{ id }` when the ID is known (the user gave it, or it is in the Step P2-4 `attendee_details` response for the attendee's current value). Otherwise send `{ name }` or `{ code }` with the value exactly as the user gave it; Cvent resolves it, case-insensitively. When the user names no admission item and none is on the record, leave `admissionItem` out; Cvent keeps the attendee's current one or uses the event's only one. If the tool returns `AMBIGUOUS_REFERENCE`, nothing was written: the name or code matched more than one item, or the field was left out when the attendee has none and the event has several. Its `errorDetails` list each candidate's name, code and id → output the Option List Template from them and wait. On the user's pick, return to Step P2-4 (Step P4-4 for a register, as a new Chain Preview) with that candidate's `{ id }`; the earlier preview is void. DO NOT pick one. DO NOT guess an ID. `REFERENCE_NOT_FOUND` means the name or code matched nothing in the event → STOP. Output: `No [registration type | admission item] named "[value]" exists in [event title]. No changes were made.` then ask for the right name.

Option List Template (required content):

```
Cvent could not pick a [registration type | admission item] for [event title]. Which one should [first last] have?
| # | [Registration type | Admission item] | Code |
| --- | --- | --- |
| 1 | [name from errorDetails] | [code or "(none)"] |
No changes were made.
```

Custom field rule: each `customFields` entry fully replaces the answer for that field. The preview MUST show the complete current answer and the complete new answer, not a delta. Text, number, date and single-select fields take exactly one value.

Split rule: if the request has both contact fields and registration fields → split it by tool. Call A is `update_contact` (standard fields and custom fields together). Call B is `update_attendee_registration`. Run Call A first. The two calls are a registration chain: run both Step P2-4 fetches, then show one Chain Preview and take one affirmative (Registration chains).

**Step P2-4: Fetch current values, then preview.**

For a contact edit (Call A):

1. Run SKILL.md Step 4 (`attendee_details`), or reuse it under its skip rule, and take the attendee's `contact.id`. This is the id the write goes to (Contact Snapshot rule).
2. Call `list_contacts` with `contact = { id: <that contact.id> }`. Add `include = ['customFields']` when a custom field is in the request. Skip the call only when `list_contacts` already returned this id earlier in this conversation (with `customFields` when the request has a custom field) and no contact write for it has run since; reuse that response. 0 contacts → STOP. Output: `I could not load the contact record behind [first last]'s registration. No changes were made.`
3. Snapshot check (silent). Call `list_contacts` with `email = <the attendee's email from Step 3>` and `match = 'exact'`, or reuse an earlier result for that email with no contact merge since. If none of the returned ids equals the attendee's `contact.id` → the event keeps its own copy: use the **event-only** preview line. Otherwise → use the **account-wide** preview line. 0 or 2 or more results from this email call change nothing about the write target; they only decide the line (0 → event-only). DO NOT show this check, its ids or its result to the user, and DO NOT stop on it.
4. Custom field: find the field by name in the item 2 response's `customFields`; if it isn't answered yet, resolve it with `list_custom_fields` (`category = 'Contact'`) when that tool is in the connection. If no field with that name exists → STOP. Output: `I could not find a contact custom field named "[name]". No changes were made.` Choice fields take the choice text, date/time fields take ISO 8601 with an offset (ask the timezone when unknown), comment boxes drop line breaks (join with `; ` and say so in the preview).
5. Record the current value of every field in the request. Current values MUST come from the item 2 `list_contacts` response, never from `attendee_details`, whose contact copy can lag.

For a registration edit (Call B): run SKILL.md Step 4 (`attendee_details`), or reuse its values under its skip rule, and record the current status, registration type (name and ID), admission item ID, note, reference ID and the answers being changed.

Status rules (registration edit with a new `status`):

- `status` `No Response` or `Waitlisted` → STOP. Output: `This skill cannot set a registration to [status]. Change it in Cvent directly.`
- New status `Cancelled` and current status is not `Accepted` or `Pending Approval` → STOP. Output: `[first last]'s registration is [current status], so it can't be cancelled. Only Accepted or Pending Approval registrations can be cancelled. No changes were made.`
- New status `Accepted`, `Cancelled`, `Pending Approval` or `Denied Approval` → the payload needs `admissionItem`. Use the admission item the user named (`{ id }` or `{ name }`), or the current `admissionItem.id` from Step 4. If neither exists → leave it out; Cvent keeps the current one or uses the event's only one, and returns `AMBIGUOUS_REFERENCE` when the event has several (registration type and admission item rule above). The preview row for it follows the **Register row rule** (Step P4-3). NEVER show `Cvent decides` or `Event default`.

Then output the Before/After Preview Template, or for a split request the Chain Preview (Registration chains). DO NOT write anything yet.

Before/After Preview Template (required content):

```
Attendee: [first last] ([email]) — Event: [event title]
| Field | Current value | New value |
| --- | --- | --- |
| [field] | [current value, or "(empty)"] | [new value] |
Reply "yes" to apply [N] change(s), or tell me what to adjust. Nothing has been changed yet.
```

Add these lines directly above the `Reply "yes"` line, in this order, when they apply (required content):

| When | Line |
| --- | --- |
| Contact edit, ordinary event (Step P2-4 item 3 found the same id) | `This updates [first last]'s contact record, which is used across all your events. The old values can't be recovered.` |
| Contact edit, snapshot event (Step P2-4 item 3 found a different id or none) | `This updates [first last]'s details for [event title] only. Their address-book contact record is not changed.` |
| New `status` is `Cancelled` or `Declined` | `Warning: this sets the registration status to [status]. Confirm this is intended before you reply "yes".` |
| New `status` is `Cancelled` | `Cancelling may refund the attendee or charge a cancellation fee.` |
| New `status` is `Accepted` | `Accepting this registration may charge the attendee.` |
| `registrationType` changes | `Changing the registration type may change what the attendee pays.` |
| New `status` is `Cancelled`, or `registrationType` changes, on an event that is not Essentials or Webinar, and `list_attendee_orders` is in the connection | Call it once (`limit = 1`, or reuse the guest check's result) and add: `Latest order [number]: ordered [amount], paid [amount], due [amount].` with each value as returned (`(not returned)` when missing). No order → `No orders on record.` DO NOT predict a refund, fee or new price. |

A cancel keeps the standard `Reply "yes"` line. Its cancellation email question is asked before the preview (`emailConfirmation` rules, Step P2-3), and its answer shows as the `Cancellation email` row.

**Step P2-5 — Confirmation gate (REQUIRED).** Write ONLY on an unambiguous affirmative reply to the preview shown in the immediately preceding turn. A pre-approval in the original request ("just do it", "no need to check with me") never counts. Evaluate the user's next reply with these rules in order:

1. If the reply changes any value or adds a field → return to Step P2-2. The previous preview is void. A reply that changes the email choice (for example "yes, but send the email" on a `Don't send` preview) is a changed value.
2. If the reply is not a reply to the preview shown in the immediately preceding turn (the user asked something else, or the preview is from an earlier exchange) → re-output the preview. DO NOT write.
3. If N = 1 and the reply is any affirmative ("yes", "ok", "sure", "sounds good", "go ahead", "confirm", "apply", "do it") → proceed to Step P2-6.
4. If N is 2 or more and the reply is one of "yes", "confirm", "apply", "apply all", or "go ahead" → proceed to Step P2-6.
5. If N is 2 or more and the reply is a softer affirmative ("ok", "sure", "sounds good", "looks fine") → output: `To confirm, apply all [N] changes listed above? Reply "yes" to apply all, or name the fields to apply.` Then re-evaluate the next reply with these same rules.
6. A clear decline ("no", "leave it", "hold off", "don't") → DO NOT write. Say that no changes were made. DO NOT ask for a "yes" again.
7. Anything else → DO NOT write. Output: `No changes made. Reply "yes" to apply the preview above, or tell me what to adjust.`

NEVER treat a confirmation given before the current Step P2-4 fetch as valid. NEVER write on a reply that predates the preview.

**Step P2-6: Write.** Read `references/mcp-tool-map.md` now if it has not been read in this conversation. Then make the call for this preview. Payloads contain ONLY the fields confirmed in Step P2-5. NEVER send unchanged fields, a full record or `userIntent`.

- Contact edit: `update_contact` with `{ contact: { id: <contact.id> }, standardFields?: { <confirmed fields> }, customFields?: [ { id, value: [..] } ] }`.
- Registration edit: `update_attendee_registration` with `{ attendee: { id: <attendee ID> }, event: { id: <event ID> }, registration: { <confirmed fields> } }`. A No Response → Accepted change also carries `emailConfirmation` with the user's answer. For a cancel, `registration` holds `status: "Cancelled"` and `emailConfirmation` with the user's answer (`true` for Send, `false` for Don't send), plus `admissionItem: { id }` when the fresh Step 4 read shows one. Leave `admissionItem` out only when the fresh read has none. Any other field on a cancel is rejected with `VALIDATION_FAILED`.

Error handling:

| Result | Action |
| --- | --- |
| `update_contact` returns `CONFLICT` | Call `list_contacts` again with the same email and `match = 'exact'`. Output: `The update failed: [new email] already belongs to another contact. No changes were made.` DO NOT retry with the same values. |
| `update_contact` succeeds, but `updated` lists only some confirmed fields | Output the Update Result Template for the fields in `updated` only, then: `These changes were not saved: [field list].` |
| `update_attendee_registration` returns `AMBIGUOUS_REFERENCE` | Nothing was written. Output the Option List Template (Step P2-3) from `errorDetails`. DO NOT retry until the user picks one; then retry with that `{ id }`. |
| `update_attendee_registration` returns `REFERENCE_NOT_FOUND` | Nothing was written. Output the Step P2-3 `REFERENCE_NOT_FOUND` line and ask for the right name. DO NOT retry with the same value. |
| `update_attendee_registration` returns `REGISTRATION_CLOSED` | Nothing was written. Output: `Registration for [event title] (or for the [registration type] type) is closed, so Cvent won't accept this change. No changes were made. It can be made in Cvent by a planner with registration override rights.` DO NOT retry. |
| `update_attendee_registration` returns `PAYMENT_REQUIRED` | Nothing was written. Output: `This change needs a payment that can't be taken through this connection. No changes were made. Complete it in Cvent, where payment can be collected.` DO NOT retry, and DO NOT suggest a different admission item or type to avoid the charge. |
| `update_attendee_registration` returns `Cannot convert value to Uuid` | Not retryable. Output the error text verbatim inside a code block, then: `Cvent's connection could not process this change, so make it in Cvent directly. No changes were made.` If the user asks to try again, say the same request will fail the same way. DO NOT call the tool again. |
| `update_attendee_registration` returns `state = FAILED` or an error | Read the `message` before reporting. On an update that keeps an `Accepted` attendee at `Accepted`, `note` and `referenceId` are written before processing, so a `FAILED` can leave them saved and the message says so. If it does → output the error text verbatim inside a code block, then: `Cvent rejected the change, but it had already saved [note / reference ID]. These were not saved: [other fields].` and run SKILL.md Step 4 fresh so the next preview is right. Otherwise → output the error text verbatim inside a code block, then: `No changes were made.` |
| `update_attendee_registration` returns `CONFLICT` | Run SKILL.md Step 4 again and return to Step P2-4 with the fresh values. DO NOT retry on the old preview. |
| `update_attendee_registration` returns `NOT_FOUND` | Apply the `NOT_FOUND` on a found attendee rule (Rules for every write). |
| `update_attendee_registration` returns `state = PROCESSING` | Apply the Processing re-read rule. A re-read shows every new value → Step P2-7. Both re-reads show the old values → output: `Cvent accepted the change to [first last]'s registration and is still applying it. Changes like this usually show within about a minute. Reply "check" and I'll read the record again.` DO NOT output the Update Result Template, and DO NOT call the write again. On "check" → run SKILL.md Step 4 fresh. It shows every new value → Step P2-7. Otherwise repeat the line above. |
| Any other error | Output the error text verbatim inside a code block, then: `No changes were made.` DO NOT retry. |
| Success (`update_contact` returns `contact.id`, or `state = COMPLETED`) | Step P2-7. |

**Step P2-7.** Output the Update Result Template ONLY if the Step P2-6 call actually executed in this run and succeeded. If the call was not made for any reason (including a test harness that blocks writes) → DO NOT output the Update Result Template, and DO NOT say the record was updated.

Update Result Template (required content):

```
Updated [first last] ([email]) in [event title]:
| Field | Old value | New value |
| --- | --- | --- |
| [field] | [old] | [new] |
```

After a contact edit, add the same line the preview carried: `This applies across all your events.` (ordinary event) or `This applies to [event title] only.` (snapshot event). A contact edit's New value column comes from a `list_contacts` read-back by `contact.id` after the write (`update_contact` returns field names, not values); if a value isn't shown yet, read once more, then report it as `Saved by Cvent, not visible yet`.

When the user chose Send on a register or a cancel, add: `Any eligible email will have been sent.` NEVER say an email was sent: the tool doesn't report it, and when the event's email is inactive, Cvent ignores the request without an error.

DO NOT add commentary.

## Pattern 3: Session management

**Step P3-1 — Tool availability check.** Confirm `list_sessions`, `create_session_registration` and `delete_session_registration` are in the available tool list, under any connector name. If the tool this request needs (`list_sessions` plus the add or remove tool) is absent → STOP. Output: `Session management isn't available in your Cvent connection. I can still update the attendee's record fields if you need that.` DO NOT simulate the session flow. DO NOT describe what would have happened.

**Step P3-2.** Sub-intent is fixed by the Intent detection table in `references/direct-mode.md` (add or remove). If the prompt matched neither add nor remove wording (for example "change [name]'s session") → ask, using the Intent Clarification Template in `references/direct-mode.md`. DO NOT call any tool first.

Remove limits: if the request is to remove from a waitlist, to remove from "all sessions", or to cancel the whole registration → STOP. Output: `This skill removes one attendee from one session at a time. It can't do waitlist or all-session removals. To cancel the whole registration, ask me to cancel [first last]'s registration.`

**Step P3-3.** Run SKILL.md Resolution Steps 1–3. Apply every skip rule and STOP condition. If Step 2 returned 2 or more attendees → STOP and output the Attendee Candidate Template.

**Step P3-4: Find the session.** Call `list_sessions` with `event = { id: <event ID> }` on every call, plus ONE search filter chosen by what the user gave. NEVER send `userIntent`.

| User gave | Filter |
| --- | --- |
| A session name or part of one | `title` = the name from the user's words, with a leading "the" and a trailing "session" or "sessions" removed. Example: "the roadmap session" → `roadmap`. |
| A start time ("the session at 2 PM") | `startAfter` and `startBefore`. First call `event_details` with `ids = [<event ID>]` to get the event's timezone. Set the window from 10 minutes before to 10 minutes after the requested time, in the event timezone, as ISO 8601 with the offset. If the event timezone isn't in the response, ask the user which timezone they mean. DO NOT assume UTC. DO NOT add a `title` filter. |
| A room or location ("the session in Ballroom A") | `location` = the room name as given. DO NOT put it in `title`. |

Result handling:

- 1 session → Step P3-5.
- 2 or more sessions → STOP. Output the Session Candidate Template. DO NOT pick one, not even the next upcoming one.
- `truncated` is true → STOP. Output: `More sessions in [event title] match "[search]" than I can show. Give a more specific session name, time or room.` DO NOT pick from a partial list.
- 0 sessions from a `title` search → make at most ONE broader call: `list_sessions` with `event = { id }` and `openForRegistration = true`. From its results, take up to 5 sessions whose title shares a word with the user's session name: a word of 4 or more letters, or an all-caps word of 2 or 3 letters as the user typed it or as it appears in the title ("SQL", "AI", "API"), compared case-insensitively. Output: `No session named "[session name]" was found in [event title].` If any sessions were taken, follow with the Session Candidate Template's table under the line `Closest sessions open for registration:`, then `Which one do you mean?` If none were taken, follow with `No similar sessions are open for registration. Check the session name and try again.` DO NOT pick an alternative. DO NOT make a third call.
- 0 sessions from a time search → STOP. Output: `No session in [event title] starts between [window start] and [window end] ([timezone]). Check the time and try again.` DO NOT widen the window.
- 0 sessions from a location search → STOP. Output: `No session in [event title] is in a location matching "[location]". Check the room name and try again.`

Session Candidate Template (required content):

```
More than one session in [event title] matches "[search]". Which one do you mean?
| # | Session | Start | Location | Open for registration |
| --- | --- | --- | --- | --- |
| 1 | [session title] | [start, in the event timezone] | [location or "n/a"] | [Yes / No] |
```

**Step P3-4b: What the attendee holds (when `list_attendee_registered_products` is in the connection, and the event is not Essentials or Webinar).** Call it with `productType = "SESSION"` and find the session id.

- Remove, and the session is `INCLUDED` → STOP: `"[session title]" is included with [first last]'s registration, so it can't be removed on its own. Cancelling the registration or changing the admission item are separate changes you can ask for. No changes were made.`
- Remove, and the session isn't listed → STOP: `[first last] isn't registered for "[session title]", so there is nothing to remove. No changes were made.`
- Add, and the session is listed (`REGISTERED`, `INCLUDED` or `WAITLISTED`) → STOP: `[first last] already holds "[session title]" ([status]). No changes were made.`
- Otherwise → Step P3-5. Tool absent → skip this step; the write's own error decides, as before.

**Step P3-5.** Output the Session Confirmation Template. DO NOT write yet.

Session Confirmation Template (required content):

```
[Add | Remove] [first last] ([email]) [to | from] "[session title]" ([start], [location]) in [event title]?
Reply "yes" to proceed. Nothing has been changed yet.
```

For a remove, add this line directly above the `Reply "yes"` line (required content): `Warning: [first last] may lose their seat in this session and may not be able to register for it again.`

**Step P3-6 — Confirmation gate.** Any affirmative ("yes", "ok", "sure", "sounds good", "go ahead", "confirm") given as the immediate reply to the template above → Step P3-7. A clear decline ("no", "leave it", "hold off") → DO NOT write. Say that no changes were made. Any other reply → DO NOT write. Output: `No changes made. Reply "yes" to proceed, or tell me what to adjust.`

**Step P3-7 — Write.** Read `references/mcp-tool-map.md` now if it has not been read in this conversation.

- Add: call `create_session_registration` with `{ session: { id: <session ID> }, attendee: { id: <attendee ID> } }`.
- Remove: call `delete_session_registration` with `{ session: { id: <session ID> }, attendee: { id: <attendee ID> } }`.

If the tool returns an error → STOP. When the error text states a reason, explain it in one plain sentence (for example: `This session is limited to other registration types.` or `This session is included with the registration, so it can't be removed on its own.`). When it does not, say `Cvent did not give a reason.` DO NOT infer one. Then output the error text verbatim inside a code block, then `No changes were made.` DO NOT retry. DO NOT switch to another write tool, and DO NOT suggest changing the registration type. When the error says the session is included or restricted, add this line (required content): `Cancelling the registration or changing the admission item are separate changes you can ask for.`

**Step P3-8.** ONLY if the Step P3-7 write call actually executed in this run and succeeded (otherwise output nothing for this step), output exactly one line:

- Add, `accepted = true`: `Cvent accepted the request to add [first last] ([email]) to "[session title]" in [event title]. It is processed in the background, so it may take a moment to show. It is not confirmed yet.`
- Remove: `Cvent accepted the request to remove [first last] ([email]) from "[session title]" in [event title]. It may take a moment to show in Cvent.`

NEVER say the attendee is enrolled or removed. NEVER retry an accepted request.

## Pattern 4: Invite or register a new person

`create_invitee` adds a person to the event's invitation list with status No Response. It never registers anyone. Registering a person who isn't in the event takes two writes: `create_invitee`, then `update_attendee_registration`.

**Step P4-1.** Extract the person's email, first name and last name, any other contact fields given (company, title, phone), and, for a register request, the registration type and admission item (name or ID) if given.

- No email, register request that names a person → look in the event by name first. Run SKILL.md Steps 1–3 (Step 2 with the name rule only). Then use the first row that matches:
  - 1 attendee → run SKILL.md Step 4 for that ID (its skip rule applies). Status `Accepted` → STOP with the Step P4-2 "already in" message. Any other status → run Pattern 2 as a registration edit with `status` = `Accepted`, from Step P2-4, reusing those `attendee_details` values (its status, admission item and confirmation email rules apply). No `create_invitee` call.
  - 2 or more attendees → STOP and output the Attendee Candidate Template. DO NOT pick one.
  - 0 attendees → ask for the email.
- No email, any other request (invite, or the roles.md role flow) → ask for it. DO NOT call any tool first.
- A forbidden field from Step P2-3 is given → STOP with the Step P2-3 forbidden-field message.

**Step P4-2.** Run SKILL.md Step 1 only. Then make both checks:

1. `find_attendees` with `event = { id }` and `email = <email>`. If it returns the person → run SKILL.md Step 4 for that attendee ID (its skip rule applies), then use the first row that matches:
   - **Role flow** (this step was reached from `references/roles.md` Register, then assign) → DO NOT stop. Status `Accepted` → apply the `Accepted` row of `references/roles.md` Step P5-4 with that attendee ID, with no plan line. Any other status → output the plan line in its "is [status] in [event title]" form, then run the "In the event, not `Accepted`" branch of Register, then assign.
   - **Role flow, no attendee found by email** → output the `references/roles.md` plan line now, in its "isn't in [event title] yet" form, then continue with check 2.
   - **Otherwise** → STOP. Output: `[first last] ([email]) is already in [event title] with registration status [status]. No changes were made.` For a register request, add: `To change their registration, ask me to update their registration status.`
2. `list_contacts` with `email = <email>` and `match = 'exact'`.
   - 0 contacts → a new contact will be created. If the first or last name is missing → ask for both in one question. DO NOT continue without them.
   - 1 contact → use its `contact.id` and record its current values for the fields the user gave. The contact step rules below decide whether it changes.
   - 2 or more contacts → STOP. List them (name, email, company) and ask which one. DO NOT pick one.

Contact step. To the user, the contact comes from the attendee details they gave, so DO NOT ask a separate "create contact first" question. Use the first row that matches:

| Case | Contact step |
| --- | --- |
| New contact, only email and names given | None. `create_invitee` creates the contact. |
| New contact, other fields given (company, title, phone or another Step P2-3 contact field) | `create_contact` with the email, names and every given field. |
| Existing contact, names or other contact fields given | Compare each given value with the `list_contacts` record. Differing fields → `update_contact` with only those fields. No differing fields → none. The email is the match key and never changes here. |
| Existing contact, nothing beyond the email given | None. The contact is used as it is. |

NEVER drop a given field without telling the user. A given field that isn't in the Step P2-3 contact field list → ask what the user means. DO NOT guess a field.

**Step P4-3: Register inputs (register requests only).** Apply the Step P2-3 registration type and admission item rule: send what the user named (`{ id }` or `{ name }`). DO NOT copy an ID or name from another attendee's record.

**Event type.** Call `event_details` with `ids = [<event ID>]` (or reuse it from this conversation) for `type`.

**Register row rule** (every register or status-change preview and result):

- **Essentials event** (`type` = `CventEssentials`) → leave the `registrationType` and `admissionItem` rows out of the preview and the result, and skip the lookup and question below. An Essentials event has one of each, so the preview shows only `status` and `Confirmation email` (same rule as `references/roles.md` Register, then assign). The payload is unchanged: both fields stay out of it.
- **Any other event**, value the user named or picked → show that name.
- **Any other event**, lookup below returned exactly 1 option → show that option's name (for example `Full Day Conference Pass`). Still leave the field out of the payload.
- **Any other event**, no lookup possible (tool absent or error) → leave the row out and let `AMBIGUOUS_REFERENCE` handle it.

**Ask before any write when the user named no admission item or no registration type** (not on Essentials events). The invitee step runs before the register step, so a question that only `AMBIGUOUS_REFERENCE` raises comes after a write. Ask first instead:

1. If `search_registration_fields` is in the connection, call it once per missing field with `request = { eventId, searchKeyword: "admission", fieldType: "admissionItem" }` and/or `{ eventId, searchKeyword: "registration type", fieldType: "registrationType" }`. Read `options` (and, for registration types, `codes`).
2. 2 or more options → ask in one question before the email question (required content):

   ```
   Which [admission item | registration type] should [first last] have in [event title]?
   | # | [Admission item | Registration type] |
   | --- | --- |
   | 1 | [option] |
   ```

   Ask both in the same message when both are missing. List "No Registration Type" only if Cvent returns it, as its own row; DO NOT pick it as a default. Send the pick as `{ name }` (admission item) or `{ code }` (registration type, from `codes`). DO NOT pick one.
3. 1 option → no question; show its name in the preview (Register row rule) and leave the field out of the payload. 0 options, an error, or the tool isn't in the connection → leave the field out and let `AMBIGUOUS_REFERENCE` (registration chains) handle it. Then ask the confirmation email question, unless the request already says whether to email the person ("and send the confirmation", "don't email them"). Ask it before the preview (required content):

```
Should Cvent send [first last] a registration confirmation email when they are registered? Reply "send email" or "no email".
```

DO NOT output the preview until the user answers. A reply that is neither → ask again. NEVER default to either answer.

**Step P4-4: Preview.** Count the writes: the contact step (if any), `create_invitee`, `update_attendee_registration` (register requests), and `update_attendee` (when `references/roles.md` Register, then assign runs this pattern).

- 1 write (an invite with no contact step) → output the Invite Preview Template below, apply the Step P2-5 gate with N = 1, then go to Step P4-5.
- 2 or more writes → a registration chain. Go to Registration chains, step 2.

Invite Preview Template (required content):

```
Add [first last] ([email]) to [event title] as an invitee?
- Status: No Response. This does not register them.
- Contact: [uses the existing contact | creates a new contact with this name and email]
Reply "yes" to proceed. Nothing has been changed yet.
```

**Step P4-5: Write calls.** Read `references/mcp-tool-map.md` now if it has not been read in this conversation. Payloads:

- Create contact: `create_contact` with the email, names and the given fields.
- Update contact: `update_contact` with `{ contact: { id: <contact.id> }, standardFields: { <differing fields> } }`. If `updated` lists only some fields, note the unsaved fields in the step's result and continue.
- Invite: `create_invitee` with `event = { id }` and `contact = { id: <contact.id> }` when a contact was found or created, otherwise `contact = { email, firstName, lastName }`. Send `invitationList = { id }` only when the user named a list. NEVER send a status or `userIntent`.
- Register: `update_attendee_registration` with `{ attendee: { id }, event: { id }, registration: { status: 'Accepted', registrationType?: { id } | { name }, admissionItem?: { id } | { name }, emailConfirmation: <true for Send, false for Don't send> } }`.

In a chain, results follow the Registration chains result table. For a single invite, use this table:

| Result | Action |
| --- | --- |
| Success | Output: `Added [first last] ([email]) to [event title] as an invitee. Status: No Response. [A new contact was created. \| The existing contact was used.]` Use `contact.created` from the response. DO NOT say the person is registered. Then output: `Cvent has not sent an invitation email. To send one, open [event title] in Cvent and send it from the event's invitations page.` |
| `ATTENDEE_ALREADY_EXISTS` | Output: `[first last] is already in [event title] (attendee ID [existingAttendee.id]). No new invitee was added.` DO NOT retry. |
| `CONTACT_AMBIGUOUS` | List the `errorDetails` candidates (name, email, company) and ask which one. On the user's choice, return to Step P4-4 with that `contact.id`. NEVER pick one. |
| `TOOL_ERROR` | Output the error text verbatim inside a code block, then: `A new contact may have been created. Reply "retry" to try again.` Retry only on "retry". |
| Any other error | Output the error text verbatim inside a code block, then: `No changes were made.` DO NOT retry. |

For what a register step error means, see the Step P2-6 error table.

## Registration chains

A registration chain is the set of writes one request needs for one person in one event: getting them in, registered and given a role, or editing their contact and registration together. One Chain Preview and one affirmative cover every step.

| Flow | Steps, in this order |
| --- | --- |
| Pattern 4, invite or register | contact step (when needed), `create_invitee`, `update_attendee_registration` (register only) |
| Pattern 5, Register, then assign (`references/roles.md`) | the Pattern 4 steps, or `update_attendee_registration` alone, then `update_attendee` |
| Pattern 2, split rule | `update_contact`, then `update_attendee_registration` |

A flow with only 1 write (for example an invite with no contact step) is not a chain; it uses its own preview and the Step P2-5 gate. Every other multi-write request is not a chain.

1. **Inputs first.** Collect every input every step needs: email, names, contact fields, registration type, admission item, the Step P4-3 email answer, for a role the Steps P5-2, P5-5 and P5-6 role, sessions and OnArrival permissions, and for a Pattern 2 split both Step P2-4 fetches (`list_contacts` and SKILL.md Step 4), each run or reused under its skip rule. A step that would stop or ask a question (a candidate list, a missing value, a forbidden field) does so now. The Chain Preview is the last question before any write.
2. **Chain Preview.** Output the Chain Preview Template with one step body per step. Keep every warning, money line and permission line that applies.
3. **Gate.** Apply Step P2-5 with N = 1: any affirmative runs the whole chain. A reply that changes a value or adds a field → collect it, then output a new Chain Preview.
4. **Run.** Make the calls in order with each step's payload (Step P2-6, Step P4-5, Step P5-8). Feed IDs forward: `contact.id` from the contact step to `create_invitee`, and `attendee.id` from `create_invitee` (or `existingAttendee.id`) to the later steps. Output nothing between steps.
5. **Results.** Match each step's result to the first row that fits:

| Result | Action |
| --- | --- |
| `AMBIGUOUS_REFERENCE` | Stop, no retry. Output the Option List Template from `errorDetails`. |
| `REFERENCE_NOT_FOUND`, `REGISTRATION_CLOSED`, `PAYMENT_REQUIRED` | Stop, no retry. Output that code's Step P2-6 line. |
| `CONTACT_AMBIGUOUS` | Stop, no retry. List the `errorDetails` candidates (name, email, company) and ask which one. |
| `Cannot convert value to Uuid` | Stop, no retry. |
| `CONFLICT` | Stop, no retry. For a registration step, re-read with SKILL.md Step 4 so the new Chain Preview uses fresh values. |
| `PROCESSING` | Apply the Processing re-read rule. A re-read shows `Accepted` → continue. Both show the old values → stop, no retry, and report the step as `Accepted by Cvent, not visible yet`. |
| `CONTACT_ALREADY_EXISTS` from `create_contact` | Create-to-update switch. |
| `TOOL_ERROR` from `create_contact` or `create_invitee` | Call `list_contacts` with the email and `match = 'exact'` first. The contact exists → create-to-update switch. Otherwise retry once with the same payload. |
| `ATTENDEE_ALREADY_EXISTS` | Use `existingAttendee.id` and continue. Note it in the step's result. |
| Any other error, or `state = FAILED` | Retry once with the same payload, without asking. The retry succeeds → continue. It fails → stop. |
| Success | Next step. |

6. **Stop.** Output the error text verbatim inside a code block (or the row's message), then the Chain Result Template. NEVER run a later step after a stop. When the user asks to go on or try again, output a new Chain Preview for the steps not done and wait for a new affirmative. When only 1 step is left, output that step's own preview (Before/After, Invite or Role Preview Template) instead, and apply Step P2-5 with N = 1 whatever its row count.

**Create-to-update switch.** The only payload change allowed between a call and its retry. It applies when a create step's error or `list_contacts` check shows the record already exists:

- `create_contact`: the step is done with that contact's ID (`existingContact.id`, or the `list_contacts` match). Call `list_contacts` with the email and `match = 'exact'` for its current values if you don't have them. Any given field that differs → call `update_contact` with only those fields, then continue. Report the step as `Done (existing contact updated)`, with the Update Result Template rows.
- `create_invitee`: retry once with `contact = { id: <contact.id> }` in place of the email and names.

Chain Preview Template (required content):

```
[plan line]
Step 1: [Create contact | Update contact | Edit contact | Add as invitee | Register | Edit registration | Assign role]
[step body]
Step 2: ...
If a step fails, I retry it once. If it fails again, I stop there, show you the error and list which steps were done.
Reply "yes" to run all [N] steps, or tell me what to adjust. Nothing has been changed yet.
```

Plan line: the `references/roles.md` plan line when that flow runs. Pattern 2 split: `[first last] ([email]) — Event: [event title]. This makes [N] changes, run in order on one confirmation:` Otherwise: `[first last] ([email]) is not in [event title] yet. This takes [N] steps, run in order on one confirmation:`

Step bodies (required content):

- **Create contact:** `Creates a contact for [first last] with: [field = value, one per line].`
- **Update contact:** the Before/After Preview Template rows for the differing fields, then: `Warning: existing data may be overwritten. [first last] already has a contact record, and these values replace what is on it in every event they are part of. The old values can't be recovered.`
- **Add as invitee:** `Status: No Response. Contact: [uses the existing contact | uses the contact from step 1 | creates a new contact with this name and email].`
- **Register (new invitee):** the Before/After Preview Template rows for `status` (No Response → Accepted), `registrationType` and `admissionItem` (per the Step P4-3 Register row rule: left out on Essentials events, otherwise the name given, picked or found as the only option), and `Confirmation email` (`(none)` → `Send (if enabled for this event)` or `Don't send`), then the `Accepted` money line from Step P2-4.
- **Register on an Essentials event (Pattern 4, Pattern 2, or `references/roles.md` Register, then assign):** leave out the `registrationType` and `admissionItem` rows (Step P4-3 Register row rule).
- **Edit contact (Pattern 2 split):** the Before/After Preview Template rows for the contact fields, then the Step P2-4 contact edit line.
- **Register or Edit registration (already in the event):** the Pattern 2 Before/After rows with every Step P2-4 line that applies (status warnings, money lines, registration type line, `Cancellation email` row). A change to `Accepted` from `Pending Approval` → add: `Warning: [first last]'s registration is Pending Approval. Registering them approves it. Confirm this is intended before you reply "yes".`
- **Assign role:** the `references/roles.md` Step P5-7 role rows and their lines.

Chain Result Template (required content), output ONLY for calls that actually executed in this run:

```
[first last] ([email]) in [event title]:
| Step | Result |
| --- | --- |
| [1. step name] | [Done | Done after 1 retry | Done (existing contact updated) | Accepted by Cvent, not visible yet | Failed after 1 retry | Stopped: [reason] | Not run] |
```

After the table, output only these lines, for done steps only. Add no other lines:

- Contact step (update or Pattern 2 edit) → the Update Result Template rows.
- Invite step → `Added [first last] ([email]) to [event title] as an invitee. Status: No Response. [A new contact was created. | The existing contact was used.]` Only when the request was invite-only (no register step), add the Step P4-5 invitation email line. A register request never gets the invitation email line. Never say an invitation was sent.
- Register or registration edit step → the Update Result Template, with the registration type and admission item as the re-read shows them. NEVER write `Event default` or `Cvent decides`. On an Essentials event, leave both rows out (Step P4-3 Register row rule).
  - The re-read has `registeredAt` but no value for the field → `(none)` (a register with no type sent can leave the record with no registration type).
  - The re-read has the new status but no `registeredAt` → Cvent is still filling the record in: show `Not visible yet` for any missing field, never `(none)`. (On an Essentials register, `admissionItem` and `registeredAt` were still missing 2 reads after the status showed, while an older registrant on the same event had both.) When the user chose Send, add: `Any eligible email will have been sent.` This is the only email line, because the tool can't tell whether the event's confirmation email is turned on.
- Role step → the Role Result Template (Step P5-9).

If the chain stopped, add: `Steps [numbers] were done and can't be undone from here. Steps [numbers] did not run.`

## Pattern 6: Remove an invitee from the event

`delete_attendee` removes one attendee record from one event. It is for invitees who never responded: Cvent allows it only for status **No Response** or **Visited**. Anyone who registered, including someone who registered and then cancelled, is not removed this way; their registration is cancelled instead (Pattern 2). The address-book contact is kept; removing it is `contact-management`'s job. A removal cannot be undone.

Planners say "remove the invitee" or "delete the invitee"; the tool is named `delete_attendee`. Use the planner's words in every line to the user.

**Step P6-1: Tool availability.** Confirm `delete_attendee` is in the connection (Rules for every write). A request to remove more than one person → STOP with the SKILL.md Scope bulk decline line.

**Step P6-2: Resolve.** Run SKILL.md Resolution Steps 1 to 3. 2 or more attendees → STOP with the Attendee Candidate Template; DO NOT pick one (two invitees can share a name; the email tells them apart). 0 → the Step 2 zero-result stop. Then run SKILL.md Step 4 **fresh** (never reuse: the status decides everything here). Apply the Guest rule.

**Step P6-3: Status gate** (ZERO tool calls). Use the first row that matches the current status:

| Status | Action |
| --- | --- |
| `No Response`, `Visited` | Continue to Step P6-4. |
| `Declined` | STOP. Output: `[first last] declined the invitation to [event title], so Cvent won't remove them in this state. A declined invitee has to be set back to No Response in Cvent first (Invitee Management, change status); then ask me again and I'll remove them. No changes were made.` This skill can't make that status change: `update_attendee_registration` can't set No Response. |
| `Accepted`, `Pending Approval`, `Waitlisted` | STOP. Output: `[first last] has a registration in [event title] (status [status]), so they can't be removed from the event. To take them out, cancel their registration instead; say "cancel [first last]'s registration" and I'll preview it. No changes were made.` DO NOT start the cancel without a new request. |
| `Cancelled`, `Denied Approval` | STOP. Output: `[first last]'s registration in [event title] is [status]. Cvent keeps the record of people who registered, even after a cancellation, so they can't be removed from the event. No changes were made.` |

**Step P6-4: Preview.** Output the Remove Preview Template. DO NOT write yet. The email row is required content: when the attendee was found by name, it is the identity check.

Remove Preview Template (required content):

```
Remove this invitee from [event title]?
| Field | Value |
| --- | --- |
| Name | [first last] |
| Email | [email or "(none)"] |
| Company | [company or "(none)"] |
| Status in this event | [No Response | Visited] |
Warning: this removes [first last] from [event title]'s invitation list and can't be undone. Their address-book contact record is kept, and any other event they are in is not affected.
Reply "yes" to remove them, or "no" to stop. Nothing has been changed yet.
```

**Step P6-5: Gate.** Only "yes", "confirm" or "remove" count. A softer affirmative ("ok", "sure", "go ahead", "fine") → output: `This can't be undone. Reply "yes" to remove [first last] from [event title], or "no" to stop.` and re-evaluate. A clear decline → no write; say nothing was changed. A reply that names a different person or event → return to Step P6-2. Anything else → `No changes made. Reply "yes" to remove them, or tell me what to adjust.` NEVER write on a reply that predates the preview, and NEVER treat a pre-approval in the request as the yes.

**Step P6-6: Write.** Read `references/mcp-tool-map.md` now if it has not been read in this conversation. Call `delete_attendee` with `{ event: { id: <event ID> }, attendee: { id: <attendee ID> } }` and nothing else. NEVER send name or email filters; the tool's search mode is not used by this skill.

| Result | Action |
| --- | --- |
| `state = DELETED` | Step P6-7. |
| `FAILED`, `NOT_DELETABLE` | The status changed between the read and the write. Output: `Cvent didn't remove [first last]: they have responded to the invitation since I checked. Nothing was changed.` Then run SKILL.md Step 4 fresh and apply Step P6-3 again. |
| `FAILED`, `NOT_FOUND` | Apply the `NOT_FOUND` on a found attendee rule (Rules for every write): a guest. Only when Step 2 didn't return this id in this conversation → `[first last] is no longer in [event title]. Nothing was changed.` |
| `FAILED`, `PERMISSION_DENIED`, or an authentication error | Apply the SKILL.md authorization rule ("remove invitees"). DO NOT retry. |
| `FAILED`, `TOOL_ERROR` | The removal may have happened. Call `find_attendees` with `event = { id }` and `email = <email>`. Not found → treat as removed and go to Step P6-7, adding: `Cvent reported an error, but [first last] is no longer in the event, so the removal went through.` Still found → output the error text verbatim inside a code block, then: `Reply "retry" to try again.` Retry once, only on "retry". |
| Any state with `candidates` (`CONFIRMATION_REQUIRED`, `MULTIPLE_MATCHES`, `TOO_MANY_MATCHES`, `NO_MATCHES`) | Should not occur with `attendee.id`. Nothing was removed. Output: `Cvent returned a search result instead of removing the invitee. No changes were made.` DO NOT retry. |
| Any other error | Output the error text verbatim inside a code block, then: `Nothing was changed.` DO NOT retry. |

**Step P6-7: Result.** Output ONLY if the Step P6-6 call executed in this run and returned `DELETED` (or the `TOOL_ERROR` re-check found the attendee gone).

```
Removed [first last] ([email]) from [event title]. Their address-book contact record was not changed.
```

DO NOT offer to delete the contact. If the user asks, output the SKILL.md Scope contact decline line.

## Pattern 7: Check-in, check-out and no-show

`update_participation_status` records attendance for one attendee on the event or on one session: checked in (`participated: true`, with an optional `checkIn` time and, for the event only, a `checkOut` time) or no-show (`participated: false`, which removes any check-in). Participation is a check-in state, so **undo a check-in** is the no-show call for the same scope, and it is a confirmed action like any other write. This skill sends one attendee per call. Session check-ins aren't supported on Essentials or Webinar events.

**Step P7-1: Tool availability and sub-intent.** Confirm `update_participation_status` is in the connection (Rules for every write). More than one attendee → STOP with the SKILL.md Scope bulk decline line. Fix the sub-intent from the user's words:

| Words | Sub-intent | Payload |
| --- | --- | --- |
| "check in", "mark as attended", "mark as participated", "record attendance", "badge didn't scan", "showed up" | Check-in | `participated: true`, `checkIn` only when the user gave a time |
| "check out", "checked out at", "left at" | Check-out (event only) | `participated: true`, `checkIn` = the recorded check-in time, `checkOut` = the time given |
| "undo the check-in", "wasn't actually there", "mark as a no-show", "didn't attend", "reverse the check-in" | No-show (undo) | `participated: false` |

Then fix the scope: a session named ("the keynote", "Tuesday's workshop") → session scope; otherwise event scope. "Check Emma in" with no session → event scope; DO NOT ask. A check-out with a session → STOP with the SKILL.md Scope session check-out decline line.

**Scope rule for undo.** An undo changes only the scope the user named. "Undo Sam's check-in" undoes the event check-in and leaves every session check-in as it is. "Undo Sam's check-in to the keynote" undoes that session only and leaves the event check-in as it is. NEVER touch a session the user didn't name, and NEVER cascade from the event to its sessions or back.

**Step P7-2: Resolve.** Run SKILL.md Resolution Steps 1 to 3. 2 or more attendees → STOP with the Attendee Candidate Template. 0 → the Step 2 zero-result stop. Run SKILL.md Step 4 **fresh** and apply the Guest rule. Record `status`, `checkedIn`, `checkIn` and `checkOut`.

**Step P7-3: Eligibility** (ZERO tool calls).

- Status is not `Accepted` → STOP. Output: `[first last] isn't registered for [event title] (status [status]), so attendance can't be recorded for them. Register them first, then ask me again. No changes were made.` For a no-show on a non-registered attendee, the same line applies: there is nothing to undo.
- Check-in, event scope, and `checkedIn` is already `true` → STOP. Output: `[first last] is already checked in to [event title] (at [checkIn, in the event timezone]). Checking them in again changes nothing. No changes were made.` If the recorded `checkIn` is later than now, add: `The recorded check-in time is in the future, so it may have been entered by mistake. Check it in Cvent.`
- Check-out, event scope, and `checkedIn` is `false` or `checkIn` is absent → STOP. Output: `[first last] hasn't been checked in to [event title], so there is no check-in to check out from. No changes were made.`
- No-show, event scope, and `checkedIn` is `false` → STOP. Output: `[first last] isn't checked in to [event title], so there is nothing to undo. No changes were made.`
- Session scope: `attendee_details` doesn't show session attendance, so none of these three checks apply; the tool's own result decides (a repeat check-in changes nothing and keeps the original time). The attendee must be enrolled in the session. When `list_attendee_registered_products` is in the connection, check it at Step P7-4 (session found → call it with `productType = "SESSION"`): not listed → STOP with the Step P7-8 `NOT_ALLOWED` line before the preview; `WAITLISTED` → STOP: `[first last] is on the waitlist for "[session title]", not registered, so Cvent won't record a check-in for it. No changes were made.`; `REGISTERED` or `INCLUDED` → continue. Tool absent → Cvent's `NOT_ALLOWED` result is the check (Step P7-8).

**Step P7-4: Event type and session.** Call `event_details` with `ids = [<event ID>]` (or reuse it from this conversation) for `type` and `timezone`.

- Session scope on an event whose `type` is `CventEssentials` or `CventWebinar` → STOP. Output: `[event title] is a Cvent [Essentials | Webinar] event, and Cvent records attendance at the event level for those. Say "check [first last] in to [event title]" and I'll record the event check-in. No changes were made.`
- Session scope → find the session with Pattern 3 Step P3-4 (same filters, candidate template and stop messages). 1 session → record its id, title and start.
- Event scope → no session call.

**Step P7-5: Time.** When the user gave a time ("at 9:15", "yesterday at 2pm"), convert it to ISO 8601 with an offset in the event's `timezone`. Resolve relative dates ("today", "yesterday") in the event's timezone too, and show the resolved date and timezone in the preview ("9:15 AM, 30 Nov 2026, ET"), because the planner's own date can differ from the event's; if `event_details` has no timezone → ask which timezone before the preview. DO NOT assume UTC. A time in the future (after now) → STOP. Output: `[time] is in the future. Check-in times have to be in the past. No changes were made.` When the user gave no time → leave `checkIn` out; Cvent records now. The preview says so.

**Step P7-6: Preview.** Output the Participation Preview Template. DO NOT write yet.

Participation Preview Template (required content):

```
[Check in | Check out | Undo the check-in for] [first last] ([email]) [to | from | on] [event title | "session title" (start) in event title]?
| Field | Value |
| --- | --- |
| Registration status | Accepted |
| Scope | [Event | Session: "session title"] |
| Current state | [Checked in at [time] | Not checked in | Unknown for this session] |
| New state | [Checked in at [given time, in the event timezone] | Checked in at the current time | Checked out at [time] | No-show (check-in removed)] |
Reply "yes" to record this, or "no" to stop. Nothing has been changed yet.
```

Add these lines directly above the `Reply "yes"` line when they apply (required content):

| When | Line |
| --- | --- |
| No-show (undo), event scope | `This removes [first last]'s check-in for [event title] only. Their session check-ins, if any, are not changed.` |
| No-show (undo), session scope | `This removes [first last]'s check-in for "[session title]" only. Their event check-in and other sessions are not changed.` |
| Check-in with a given time | `Recorded with the time you gave, [time], for reconciliation.` |
| Check-in with no time | `Recorded at the current time.` |
| Check-out | `Keeps the original check-in at [checkIn] and adds the check-out.` |
| Check-in, session scope | `This records "[session title]" only. [first last]'s event check-in is not changed.` (The Cvent planner UI also checks the attendee in to the event when it records a session check-in; this tool does not.) |

**Step P7-7: Gate.** Apply the Step P2-5 gate with N = 1 for a check-in or check-out (any affirmative). For a no-show (undo), only "yes", "confirm" or "undo" count; a softer affirmative → output: `This removes a recorded check-in. Reply "yes" to undo it, or "no" to stop.` and re-evaluate. A reply that changes the time, scope or person → return to Step P7-1.

**Step P7-8: Write.** Read `references/mcp-tool-map.md` now if it has not been read in this conversation. Call `update_participation_status` with `{ eventId: <event ID>, sessionId?: <session ID, session scope only>, attendees: [ { id: <attendee ID>, participated: <true | false>, checkIn?: <ISO time>, checkOut?: <ISO time> } ] }`. Exactly one entry in `attendees`. NEVER send `checkOut` with a `sessionId`. NEVER send `userIntent`.

| Result | Action |
| --- | --- |
| `COMPLETED` with a message that the attendee was already checked in and left unchanged | Nothing changed. Output: `[first last] was already checked in to [event title | "session title"]. Cvent kept the original check-in time. No changes were made.` |
| `COMPLETED` (or a success with no `failedAttendees`) | Step P7-9. |
| `FAILED` with `errorCode` `NOT_ALLOWED` (session scope: the attendee isn't enrolled in the session) | Nothing changed. Output: `[first last] isn't registered for "[session title]", so Cvent won't record a check-in for it. To add them to the session first, say "add [first last] to [session title]". No changes were made.` DO NOT start the session add without a new request. DO NOT retry. |
| `PARTIALLY_COMPLETED` or `FAILED` with the attendee in `failedAttendees` | Nothing changed for them. Output the entry's message verbatim inside a code block, then: `No changes were made.` DO NOT retry with the same payload. |
| `FAILED`, `VALIDATION_FAILED` | Output the error text verbatim inside a code block, then: `No changes were made.` DO NOT retry. |
| `FAILED`, `UNSUPPORTED_EVENT_TYPE` | Output the Step P7-4 Essentials/Webinar line. DO NOT retry. |
| `FAILED`, `UPDATE_FAILED` | Output the error text verbatim inside a code block, then: `Cvent couldn't record this. No changes were made.` DO NOT retry. |
| `FAILED`, `CONFLICT` | A session check-out, or a state Cvent won't accept. Output the error text verbatim inside a code block, then: `No changes were made.` DO NOT retry. |
| `FAILED`, `PERMISSION_DENIED`, or an authentication error | Apply the SKILL.md authorization rule ("record check-ins"). DO NOT retry. |
| `OUTCOME_UNKNOWN` | The change may have been applied. Run SKILL.md Step 4 fresh. Event scope and `checkedIn` matches the new state → Step P7-9 with: `Cvent reported an uncertain outcome, but the record now shows the change.` Otherwise → output: `Cvent couldn't confirm whether the change was recorded. Reply "check" and I'll read the record again, or "retry" to send it again.` Session scope → the same line without the read (session attendance isn't readable here). Retry only on "retry". |
| `TOOL_ERROR` | Nothing was changed. Output the error text verbatim inside a code block, then: `Reply "retry" to try again.` Retry once, only on "retry". |
| Any other error | Output the error text verbatim inside a code block, then: `No changes were made.` DO NOT retry. |

**Step P7-9: Result.** Output ONLY if the Step P7-8 call executed in this run and succeeded.

- **Event check-in or no-show: read back with the Participation re-read rule.** Run SKILL.md Step 4 fresh. The new state is visible only when every field agrees: a check-in needs `checkedIn: true` and a `checkIn`; a no-show (undo) needs `checkedIn: false` **and** no `checkIn`. If not, re-read once more. At most 2 re-reads per write; mark them as re-reads that SKILL.md Step 4 never reuses. The first read after a check-in or undo often still shows the old state, and an undo's first read can show `checkedIn: false` with the old `checkIn` still present. Both reads stale → output: `Cvent accepted the change to [first last]'s check-in and is still applying it. Reply "check" and I'll read the record again.` DO NOT output the result table and DO NOT call the write again. On "check" → run Step 4 fresh; it shows the new state → the result table; otherwise repeat the line.
- **Event check-out: read back with the same rule.** `attendee_details` returns event-level `checkOut` (it carries no session-level attendance). Visible = `checkOut` equals the time sent and `checkIn` is unchanged. Not visible after 2 re-reads → output: `Cvent accepted [first last]'s check-out at [time], but it doesn't show on their record yet. Reply "check" and I'll read it again.` DO NOT output the result table until a read shows it. **At most one "check" for a check-out:** still not visible → output `Cvent accepted [first last]'s check-out at [time], but it isn't on their record. It may not have saved; check [first last]'s record in Cvent.` and stop offering "check". (A `COMPLETED` check-out has been seen not to appear on the record; this wording stays honest either way.)
- **Session scope: report from the tool response.** DO NOT verify with `get_attendee_session_attendance` or any other attendance report: it shows attendance history and still reported the attendee as attended after a confirmed session undo.

```
Recorded for [first last] ([email]) in [event title]:
| Scope | Before | After |
| --- | --- | --- |
| [Event | Session "title"] | [Checked in at [time] | Not checked in | Unknown] | [Checked in at [time] | Checked out at [time] | No-show] |
```

DO NOT say the check-in was recorded "with method API" or that an audit entry was written; the tool doesn't report either. DO NOT claim a session change for a session the user didn't name.

## Pattern 8: Transfer a registration to a substitute

`transfer_registration` gives one attendee's registration to a new person (the substitute), who is created as an invitee from the details sent. The original attendee loses the registration, and it **can't be undone**. The transfer finishes in the background. Not supported on Essentials or Webinar events.

**Contract (read before calling).** Arguments: `eventId`, `attendee { id, contactId }` (both required), `substitute { firstName, lastName, emailAddress }` (all required). Note `emailAddress` here, where every contact and invitee tool says `email`. Send `attendee` and `substitute` as JSON objects. If the connection lists this tool with no argument schema (`{"type":"object"}` and no properties), a client may send the objects as text and the call is rejected before it reaches Cvent ("string found, object expected"); nothing is transferred. Output the error verbatim, `No changes were made.`, and `Transfers aren't working in this Cvent connection yet; make this change in Cvent.` DO NOT retry. If Cvent returns `VALIDATION_FAILED` and `errorDetails[].field` (a dot path such as `substitute.emailAddress`, sometimes omitted) names a field, output the message verbatim and stop. DO NOT rename fields, retry with another shape or guess a field name; that is a payload-shape change (Rules for every write).

**Step P8-1: Tool availability and scope.** `transfer_registration` absent → the Rules for every write tool line. More than one original attendee or more than one substitute → the SKILL.md Scope bulk decline line.

**Step P8-2: Resolve the original attendee.** Run SKILL.md Resolution Steps 1 to 3 for the person giving up the place. 2 or more → Attendee Candidate Template. Run SKILL.md Step 4 **fresh**; record `status`, `contact.id`, registration type and admission item. Then:

- `event_details` `type` is `CventEssentials` or `CventWebinar` → STOP: `Cvent doesn't support transfers on [Essentials | Webinar] events. To swap people, cancel [first last]'s registration and register the new person. No changes were made.`
- Status `Pending Approval` → STOP: `[first last]'s registration is Pending Approval. Approve or deny it before transferring it. No changes were made.`
- Status not `Accepted` (and not Pending Approval) → STOP: `[first last] isn't registered for [event title] (status [status]), so there is no registration to transfer. No changes were made.`
- Run the SKILL.md guest check. A guest → the guest stop message.

**Step P8-3: The substitute.** Needs first name, last name and email. Ask for any that's missing in one question. DO NOT reuse the original attendee's details. Then call `find_attendees` with `event = { id }` and `email = <substitute email>`: found → STOP: `[sub first last] ([email]) is already in [event title] (status [status]). A transfer needs someone who isn't in the event yet. No changes were made.` (An existing invitee can be registered instead: Pattern 4.) A forbidden field given → the Step P2-3 forbidden-field line.

**Step P8-4: Preview** (required content):

```
Transfer [first last] ([email])'s registration in [event title] to [sub first last] ([sub email])?
| Field | Value |
| --- | --- |
| Giving up the place | [first last] ([email]), [registration type or "(none)"], [admission item or "(none)"] |
| Taking the place | [sub first last] ([sub email]), added as a new invitee |
Warning: [first last] loses their registration in [event title]. This can't be undone.
Reply "yes" to transfer, or "no" to stop. Nothing has been changed yet.
```

DO NOT promise what the substitute's registration type, admission item, sessions or orders will be, or that any email is sent; the tool doesn't say. When the user mentions money, add the Scope money decline line under the preview.

**Step P8-5: Gate.** Only "yes", "confirm" or "transfer" count. A softer affirmative → `This can't be undone. Reply "yes" to transfer [first last]'s registration to [sub first last], or "no" to stop.` A reply that changes either person → return to Step P8-2. A clear decline → no write. NEVER treat a pre-approval in the request as the yes.

**Step P8-6: Write.** Read `references/mcp-tool-map.md` now if not read in this conversation. Call `transfer_registration` once:

```json
{
  "eventId": "<event ID>",
  "attendee": { "id": "<original attendee ID>", "contactId": "<contact.id from Step P8-2>" },
  "substitute": { "firstName": "<first>", "lastName": "<last>", "emailAddress": "<email>" }
}
```

| Result | Action |
| --- | --- |
| `state = PROCESSING` | Step P8-7. DO NOT call again. |
| `FAILED`, `NOT_ALLOWED` | Nothing was transferred. Output `errorDetails` messages verbatim in a code block (for example the substitute's email domain isn't allowed), then: `Cvent won't make this transfer. No changes were made.` DO NOT retry with the same people. |
| `FAILED`, `VALIDATION_FAILED` | Verbatim in a code block, then `No changes were made.` If it names a field, add: `The transfer tool's arguments may have changed; this needs the current tool definition.` DO NOT retry with another shape. |
| `FAILED`, `NOT_FOUND` | Apply the `NOT_FOUND` on a found attendee rule (Rules for every write). |
| `FAILED`, `UNSUPPORTED_EVENT_TYPE` | The Step P8-2 Essentials/Webinar line. |
| `FAILED`, `CONFLICT` | Run SKILL.md Step 4 fresh and repeat Steps P8-2 to P8-4 with the fresh values. DO NOT retry on the old preview. |
| `FAILED`, `UPDATE_FAILED` | Verbatim in a code block, then `Cvent couldn't complete the transfer. No changes were made.` DO NOT retry. |
| `FAILED`, `OUTCOME_UNKNOWN` | The transfer may have happened. Run the Step P8-7 reads first. Done → Step P8-7 result with `Cvent reported an uncertain outcome, but the transfer went through.` Not done → `Cvent couldn't confirm the transfer, and the records don't show it. Reply "retry" to send it once more, or "check" to read again.` Retry once, only on "retry". |
| `FAILED`, `TOOL_ERROR` | Nothing was submitted. Verbatim in a code block, then `Reply "retry" to try again.` Retry once, only on "retry". |
| `PERMISSION_DENIED` or an authentication error | SKILL.md authorization rule ("transfer registrations"). |
| Any other error | Verbatim in a code block, then `No changes were made.` DO NOT retry. |

**Step P8-7: Read back.** Done when **both** show: `find_attendees` with `email = <substitute email>` returns the substitute, and `attendee_details` on the original attendee no longer shows `Accepted`. Read up to 2 times. Both stale → `Cvent accepted the transfer of [first last]'s registration to [sub first last] and is still applying it. Reply "check" and I'll read the records again.` DO NOT output the result and DO NOT call the write again.

Result (required content), only after the reads show it:

```
Transferred [first last]'s registration in [event title] to [sub first last] ([sub email]):
| Person | Before | After |
| --- | --- | --- |
| [first last] | Accepted | [status from the re-read] |
| [sub first last] | Not in the event | [status from the re-read], [registration type or "Not visible yet"], [admission item or "Not visible yet"] |
```

Show what the reads hold, using `Not visible yet` for a field missing while the substitute's record has no `registeredAt`. DO NOT say any email was sent.

## Checklist (writes)

- ☐ Every `PROCESSING` result followed the Processing re-read rule (at most 2 re-reads, no repeat write), and no `PROCESSING` re-read was reused for a later preview.
- ☐ Every status change preview (cancel, approve, deny, register) used a fresh `attendee_details` read.
- ☐ This file and `references/mcp-tool-map.md` were read before the first write call.
- ☐ Pattern 2: contact edits took `contact.id` from `attendee_details` (Step 4), read current values with `list_contacts` by that id, ran the silent snapshot check, and wrote with `update_contact` to that id; registration edits used Step 4 then `update_attendee_registration`; no `update_attendee` call was made.
- ☐ Pattern 2: an `AMBIGUOUS_REFERENCE` result was shown as an option list and retried only with the id the user picked; `REFERENCE_NOT_FOUND`, `REGISTRATION_CLOSED` and `PAYMENT_REQUIRED` stopped with their lines; a `FAILED` on an Accepted edit was followed by a re-read before reporting.
- ☐ Pattern 6: Step 4 ran fresh; the status gate ran before the preview (Declined → Cvent, registered → offer cancel, Cancelled/Denied → stop); the gate accepted only "yes", "confirm" or "remove"; `delete_attendee` carried only `event.id` and `attendee.id`; a `TOOL_ERROR` was checked with `find_attendees` before any retry; no contact delete was offered.
- ☐ Pattern 7: the sub-intent and scope were fixed from the user's words; status was `Accepted`; event type and timezone came from `event_details`; a session was resolved with Step P3-4 and never picked from 2 or more; the preview showed current and new state and the undo scope line; an undo accepted only "yes", "confirm" or "undo"; `attendees` had one entry; no `checkOut` went with a `sessionId`; an `OUTCOME_UNKNOWN` was re-read before reporting; an event check-in, no-show or check-out was read back under the Participation re-read rule (at most 2 reads, every field agreeing, undo = `checkedIn: false` and no `checkIn`); a check-out not visible after 2 reads got the not-visible-yet line; a session result came from the tool response only; `NOT_ALLOWED` got its enrollment line; the result claimed no method or audit entry.
- ☐ Pattern 2 split: both fetches ran before one Chain Preview that kept the contact edit line and every registration line; the contact call ran first.
- ☐ Pattern 2: the preview lines for account-wide contact edits, status warnings and money effects were added where they apply; a cancel asked the cancellation email question before the preview, showed the `Cancellation email` row, and its payload carried `emailConfirmation` matching the user's answer.
- ☐ Pattern 3: every `list_sessions` call had `event.id`; no session was picked from 2 or more matches; an accepted write was not reported as enrolled or final.
- ☐ Register previews and results followed the Register row rule: no `registrationType` or `admissionItem` rows on Essentials events, an only option shown by name, no `Cvent decides` or `Event default`, `Not visible yet` when `registeredAt` was missing.
- ☐ Pattern 4: both checks ran before the preview; a missing admission item or registration type was asked with the `search_registration_fields` options before any write (when the tool exists and returned 2 or more); `create_invitee` never carried a status; no registration type or admission item was guessed or copied from another record; a returned option list was shown, not picked from; the register payload carried `emailConfirmation` matching the user's answer to Step P4-3.
- ☐ Pattern 4: an invite-only result told the user that Cvent has not sent an invitation email; a register result with Send reported the email as "Any eligible email will have been sent".
- ☐ Pattern 4: no "create contact first" question was asked; given contact fields went into a `create_contact` step (new contact) or an `update_contact` step with only the differing fields and the "existing data may be overwritten" warning (existing contact).
- ☐ Registration chain: every input was collected before one Chain Preview that kept every step's rows and warning lines; any affirmative ran it; each result was matched to the result table; a failed step was retried once, then the chain stopped with the error verbatim and the Chain Result Template; no step ran after a stop; the only payload change was a create-to-update switch.
- ☐ Pattern 3: when `list_attendee_registered_products` was present, an included, missing or already-held session stopped before the preview.
- ☐ Pattern 7: when `list_attendee_registered_products` was present, a session the attendee doesn't hold or is waitlisted for stopped before the preview.
- ☐ Pattern 8: not Essentials or Webinar; original `Accepted` and not a guest; substitute complete and not already in the event; strict gate; one call with the documented payload and no shape changes; `PROCESSING` and `OUTCOME_UNKNOWN` read back before any report or retry.
- ☐ Cancel and type-change previews showed the latest order's values as returned, with no predicted refund, fee or price.
- ☐ Every write outside a registration chain: its own preview and its own "yes". Every write: the payload contains only confirmed fields, and no payload contains `userIntent`.
- ☐ Every write: arguments were sent as native JSON objects.

🛠️ Generated by AI - edited and modified by a human
