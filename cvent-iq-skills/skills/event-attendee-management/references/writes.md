# Writes (direct mode)

A user asks to change one attendee's contact or registration fields (Pattern 2), add or remove an attendee from a session (Pattern 3), invite or register a person who isn't in the event yet (Pattern 4), or add or remove an attendee's role (Pattern 5, in `references/roles.md`, which reuses this file's rules, gate and flows). Read this file when `references/direct-mode.md` Intent detection picks Pattern 2, 3, 4 or 5. SKILL.md defines the Resolution steps; `references/direct-mode.md` defines how to output each Resolution STOP.

## Contents

- Rules for every write
- Pattern 2: Update attendee
- Pattern 3: Session management
- Pattern 4: Invite or register a new person
- Checklist (writes)

## Rules for every write

- **Tool availability.** Before a pattern's first write, confirm the write tool is in the available tool list, under any connector name. If it is absent → STOP. Output: `[tool name] isn't available in your Cvent connection, so I can't make this change. No changes were made.` Pattern 3 has its own check (Step P3-1).
- Read `references/mcp-tool-map.md` in full before the first write call in this conversation.
- One write call = one preview = one "yes". When a request needs 2 or more write calls, each call gets its own preview and its own "yes". One "yes" NEVER covers more than one write call. If a later call is no longer needed, skip it without asking.
- Send only the fields the user confirmed. NEVER send `userIntent`.
- A tool error stops the flow. Output the error text verbatim inside a code block, then `No changes were made.` unless the step's error table says otherwise. DO NOT retry unless that table says so. DO NOT switch to another write tool.
- If the user asks to try again after an error, show the preview again and make ONE more call with the same payload after their affirmative. If that call fails too, stop. DO NOT retry an error the table marks as not retryable. NEVER change the payload shape or ID format to get around an error.
- Report only what the error text and tool results show. DO NOT guess at the cause or describe a tool's schema.

Attendee Candidate Template (required content), used by Patterns 2, 3 and 5 when Step 2 returned 2 or more attendees:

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
| Contact edit: contact standard fields and contact custom fields | `update_contact` | `list_contacts` |
| Registration edit: status, registration type, admission item, note, reference ID, visibility, registration question answers | `update_attendee_registration` | `attendee_details` (SKILL.md Step 4) |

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

- Cancel: always `false`. Cvent does not send a cancellation email through this tool, and `true` on a change to `Cancelled` is rejected with `VALIDATION_FAILED`. If the user asks for a cancellation email, say it has to be sent from Cvent directly.
- Register (Pattern 4, No Response → Accepted): the user chooses. `true` sends Cvent's registration confirmation email; `false` sends none. Step P4-7 asks.
- Every other status change: leave it out. No email is sent.

Registration type and admission item rule: send `{ id }` when the ID is known (the user gave it, or it is in the Step P2-4 `attendee_details` response for the attendee's current value). Otherwise send `{ name }` with the name exactly as the user gave it; Cvent resolves it. When the user names no admission item and none is on the record, leave `admissionItem` out; Cvent uses the event's default. If the tool returns a list of registration types or admission items instead of a result, nothing was written → output the Option List Template and wait. On the user's pick, return to Step P2-4 (Step P4-8 for a register) with that name; the earlier preview is void. DO NOT pick one. DO NOT guess an ID.

Option List Template (required content):

```
Cvent could not pick a [registration type | admission item] for [event title]. Which one should [first last] have?
| # | [Registration type | Admission item] |
| --- | --- |
| 1 | [name from the tool's list] |
No changes were made.
```

Custom field rule: each `customFields` entry fully replaces the answer for that field. The preview MUST show the complete current answer and the complete new answer, not a delta. Text, number, date and single-select fields take exactly one value.

Split rule: if the request has both contact fields and registration fields → split it by tool. Call A is `update_contact` (standard fields and custom fields together). Call B is `update_attendee_registration`. Run Call A first. Each call gets its own preview (Step P2-4) and its own confirmation (Step P2-5). NEVER fold Call B into Call A's confirmation.

**Step P2-4: Fetch current values, then preview.**

For a contact edit (Call A):

1. Call `list_contacts` with `email = <the attendee's email from Step 3>` and `match = 'exact'`. Add `include = ['customFields']` when a custom field is in the request.
2. 0 contacts → STOP. Output: `I could not find the contact record for [email]. No changes were made.` 2 or more contacts → STOP and list them (name, email, company) and ask which one. DO NOT pick one.
3. Custom field: find the field by name in the response's `customFields`. If no field with that name exists → STOP. Output: `I could not find a contact custom field named "[name]". No changes were made.`
4. Record `contact.id` and the current value of every field in the request. Current values MUST come from this call, not from earlier turns or from `attendee_details`.

For a registration edit (Call B): run SKILL.md Step 4 (`attendee_details`) and record the current status, registration type (name and ID), admission item ID, note, reference ID and the answers being changed.

Status rules (registration edit with a new `status`):

- `status` `No Response` or `Waitlisted` → STOP. Output: `This skill cannot set a registration to [status]. Change it in Cvent directly.`
- New status `Cancelled` and current status is not `Accepted` or `Pending Approval` → STOP. Output: `[first last]'s registration is [current status], so it can't be cancelled. Only Accepted or Pending Approval registrations can be cancelled. No changes were made.`
- New status `Accepted`, `Cancelled`, `Pending Approval` or `Denied Approval` → the payload needs `admissionItem`. Use the admission item the user named (`{ id }` or `{ name }`), or the current `admissionItem.id` from Step 4. If neither exists → leave it out; Cvent uses the event's default (registration type and admission item rule above). The preview shows `Event default` as the new value.

Then output the Before/After Preview Template. DO NOT write anything yet.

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
| Contact edit (`update_contact`) | `This changes [first last]'s contact record, so it applies in every event they are part of, and the old values can't be recovered.` |
| New `status` is `Cancelled` or `Declined` | `Warning: this sets the registration status to [status]. Confirm this is intended before you reply "yes".` |
| New `status` is `Cancelled` | `Cancelling may refund the attendee or charge a cancellation fee.` |
| New `status` is `Accepted` | `Accepting this registration may charge the attendee.` |
| `registrationType` changes | `Changing the registration type may change what the attendee pays.` |
| New `status` is `Cancelled` | `Cvent will not send [first last] a cancellation email from here. To notify them, send it from Cvent after the change.` |

A cancel keeps the standard `Reply "yes"` line; there is no cancellation-email question.

**Step P2-5 — Confirmation gate (REQUIRED).** Write ONLY on an unambiguous affirmative reply to the preview shown in the immediately preceding turn. A pre-approval in the original request ("just do it", "no need to check with me") never counts. Evaluate the user's next reply with these rules in order:

1. If the reply changes any value or adds a field → return to Step P2-2. The previous preview is void.
2. If the reply is not a reply to the preview shown in the immediately preceding turn (the user asked something else, or the preview is from an earlier exchange) → re-output the preview. DO NOT write.
3. Cancel preview: a reply that asks for the cancellation email to be sent ("yes, send the email", "yes and email her") is not an affirmative. DO NOT write. Output: `Cvent can't send the cancellation email from here. Reply "yes" to cancel the registration without an email, and send the notice from Cvent afterwards, or "no" to leave it.` Then re-evaluate the next reply with these same rules.
4. If N = 1 and the reply is any affirmative ("yes", "ok", "sure", "sounds good", "go ahead", "confirm", "apply", "do it") → proceed to Step P2-6.
5. If N is 2 or more and the reply is one of "yes", "confirm", "apply", "apply all", or "go ahead" → proceed to Step P2-6.
6. If N is 2 or more and the reply is a softer affirmative ("ok", "sure", "sounds good", "looks fine") → output: `To confirm, apply all [N] changes listed above? Reply "yes" to apply all, or name the fields to apply.` Then re-evaluate the next reply with these same rules.
7. A clear decline ("no", "leave it", "hold off", "don't") → DO NOT write. Say that no changes were made. DO NOT ask for a "yes" again.
8. Anything else → DO NOT write. Output: `No changes made. Reply "yes" to apply the preview above, or tell me what to adjust.`

NEVER treat a confirmation given before the current Step P2-4 fetch as valid. NEVER write on a reply that predates the preview.

**Step P2-6: Write.** Read `references/mcp-tool-map.md` now if it has not been read in this conversation. Then make the call for this preview. Payloads contain ONLY the fields confirmed in Step P2-5. NEVER send unchanged fields, a full record or `userIntent`.

- Contact edit: `update_contact` with `{ contact: { id: <contact.id> }, standardFields?: { <confirmed fields> }, customFields?: [ { id, value: [..] } ] }`.
- Registration edit: `update_attendee_registration` with `{ attendee: { id: <attendee ID> }, event: { id: <event ID> }, registration: { <confirmed fields> } }`. For a cancel, `registration` holds exactly `status: "Cancelled"`, `admissionItem: { id }` and `emailConfirmation: false`; any other field on a cancel is rejected with `VALIDATION_FAILED`.

Error handling:

| Result | Action |
| --- | --- |
| `update_contact` returns `CONFLICT` | Call `list_contacts` again with the same email and `match = 'exact'`. Output: `The update failed: [new email] already belongs to another contact. No changes were made.` DO NOT retry with the same values. |
| `update_contact` succeeds, but `updated` lists only some confirmed fields | Output the Update Result Template for the fields in `updated` only, then: `These changes were not saved: [field list].` |
| `update_attendee_registration` returns a list of registration types or admission items | Nothing was written. Output the Option List Template (Step P2-3). DO NOT retry until the user picks one. |
| `update_attendee_registration` returns `Cannot convert value to Uuid` | Not retryable. Output the error text verbatim inside a code block, then: `Cvent's connection could not process this change, so make it in Cvent directly. No changes were made.` If the user asks to try again, say the same request will fail the same way. DO NOT call the tool again. |
| `update_attendee_registration` returns `state = FAILED` or an error | Output the error text verbatim inside a code block, then: `No changes were made.` |
| `update_attendee_registration` returns `CONFLICT` | Run SKILL.md Step 4 again and return to Step P2-4 with the fresh values. DO NOT retry on the old preview. |
| `update_attendee_registration` returns `state = PROCESSING` | Run SKILL.md Step 4 once. If the re-read shows every new value → Step P2-7. Otherwise output: `The change to [first last]'s registration is still processing. It may take a moment to show in Cvent. Check again before you rely on it.` DO NOT output the Update Result Template. |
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

If Call B is pending, return to Step P2-4 for it. DO NOT add commentary.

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
- 0 sessions from a `title` search → make at most ONE broader call: `list_sessions` with `event = { id }` and `openForRegistration = true`. From its results, take up to 5 sessions whose title shares a word of 4 or more letters with the user's session name. Output: `No session named "[session name]" was found in [event title].` If any sessions were taken, follow with the Session Candidate Template's table under the line `Closest sessions open for registration:`, then `Which one do you mean?` If none were taken, follow with `No similar sessions are open for registration. Check the session name and try again.` DO NOT pick an alternative. DO NOT make a third call.
- 0 sessions from a time search → STOP. Output: `No session in [event title] starts between [window start] and [window end] ([timezone]). Check the time and try again.` DO NOT widen the window.
- 0 sessions from a location search → STOP. Output: `No session in [event title] is in a location matching "[location]". Check the room name and try again.`

Session Candidate Template (required content):

```
More than one session in [event title] matches "[search]". Which one do you mean?
| # | Session | Start | Location | Open for registration |
| --- | --- | --- | --- | --- |
| 1 | [session title] | [start, in the event timezone] | [location or "n/a"] | [Yes / No] |
```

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

- No email → ask for it. DO NOT call any tool first.
- A forbidden field from Step P2-3 is given → STOP with the Step P2-3 forbidden-field message.

**Step P4-2.** Run SKILL.md Step 1 only. Then make both checks:

1. `find_attendees` with `event = { id }` and `email = <email>`. If it returns the person → call `attendee_details` for that attendee ID, then STOP. Output: `[first last] ([email]) is already in [event title] with registration status [status]. No changes were made.` For a register request, add: `To change their registration, ask me to update their registration status.`
2. `list_contacts` with `email = <email>` and `match = 'exact'`.
   - 0 contacts → a new contact will be created. If the first or last name is missing → ask for both in one question. DO NOT continue without them.
   - 1 contact → use its `contact.id`. The existing contact is used as it is; the names given never change it.
   - 2 or more contacts → STOP. List them (name, email, company) and ask which one. DO NOT pick one.

Extra contact fields (company, title or other fields beyond email and names):

- New contact → output: `Inviting saves only the email and name on a new contact. To save [field list] too, I can first create the contact with those fields (a separate step with its own confirmation). Reply "create contact first" or "name and email only".` On "create contact first" → preview `create_contact` with email, names and the extra fields; it needs its own "yes". On `CONTACT_ALREADY_EXISTS`, use `existingContact.id`. On `TOOL_ERROR`, call `list_contacts` with the email and `match = 'exact'` before anything else. Then continue with `contact.id`. NEVER drop a given field without telling the user.
- Existing contact → add this line to the invite preview: `[field list] won't change. The existing contact is used as it is. To change those fields, ask me to update the contact.`

**Step P4-3: Register plan (register requests only).** Before the invite preview, output:

```
[first last] is not in [event title] yet. Registering takes two steps, each with its own confirmation:
1. Add them as an invitee.
2. Set their registration to Accepted as [registration type | the event's default registration type]. This step can also send them a registration confirmation email; I'll ask before it.
```

Use `the event's default registration type` when the user named none.

**Step P4-4: Invite preview.** Output the Invite Preview Template. DO NOT write yet.

Invite Preview Template (required content):

```
Add [first last] ([email]) to [event title] as an invitee?
- Status: No Response. This does not register them.
- Contact: [uses the existing contact | creates a new contact with this name and email]
Reply "yes" to proceed. Nothing has been changed yet.
```

The Step P2-5 confirmation gate rules apply, with N = 1.

**Step P4-5: Write the invite.** Read `references/mcp-tool-map.md` now if it has not been read in this conversation. Call `create_invitee` with `event = { id }` and `contact = { id: <contact.id> }` when a contact was found or created, otherwise `contact = { email, firstName, lastName }`. Send `invitationList = { id }` only when the user named a list. NEVER send a status or `userIntent`.

| Result | Action |
| --- | --- |
| Success | Output: `Added [first last] ([email]) to [event title] as an invitee. Status: No Response. [A new contact was created. \| The existing contact was used.]` Use `contact.created` from the response. DO NOT say the person is registered. For a register request → Step P4-6 with the returned `attendee.id`. |
| `ATTENDEE_ALREADY_EXISTS` | Output: `[first last] is already in [event title] (attendee ID [existingAttendee.id]). No new invitee was added.` DO NOT retry. For a register request → Step P4-6 with `existingAttendee.id`. |
| `CONTACT_AMBIGUOUS` | List the `errorDetails` candidates (name, email, company) and ask which one. On the user's choice, return to Step P4-4 with that `contact.id`. NEVER pick one. |
| `TOOL_ERROR` | Output the error text verbatim inside a code block, then: `A new contact may have been created. Reply "retry" to try again.` Retry only on "retry". |
| Any other error | Output the error text verbatim inside a code block, then: `No changes were made.` DO NOT retry. |

**Step P4-6: Register (register requests only).** Apply the Step P2-3 registration type and admission item rule: send what the user named (`{ id }` or `{ name }`), and leave out what they didn't, so Cvent uses the event's default. DO NOT copy an ID or name from another attendee's record. → Step P4-7.

**Step P4-7: Confirmation email (register requests only).** If the request already says whether to email the person ("and send the confirmation", "don't email them") → use that answer and go to Step P4-8. Otherwise ask, before the preview (required content):

```
Should Cvent send [first last] a registration confirmation email when they are registered? Reply "send email" or "no email".
```

DO NOT output the preview until the user answers. A reply that is neither → ask again. NEVER default to either answer.

**Step P4-8: Register preview and write.** Output the Before/After Preview Template with rows for `status` (No Response → Accepted), `registrationType` and `admissionItem` (the name or ID given, or `Event default`), and `Confirmation email` (`(none)` → `Send` or `Don't send`), and the `Accepted` money line from Step P2-4. Then apply Steps P2-5 to P2-7 for one `update_attendee_registration` call with `{ attendee: { id }, event: { id }, registration: { status: 'Accepted', registrationType?: { id } | { name }, admissionItem?: { id } | { name }, emailConfirmation: <true for Send, false for Don't send> } }`. In the Update Result Template, show the registration type and admission item from the response; if the response doesn't name them, show `Event default`. A reply to the preview that changes the email choice is a changed value: return to Step P4-8 with the new choice.

## Checklist (writes)

- ☐ This file and `references/mcp-tool-map.md` were read before the first write call.
- ☐ Pattern 2: contact edits used `list_contacts` then `update_contact`; registration edits used Step 4 then `update_attendee_registration`; no `update_attendee` call was made.
- ☐ Pattern 2: the preview lines for account-wide contact edits, status warnings, money effects and the no-cancellation-email notice were added where they apply; no cancel payload carried `emailConfirmation: true`.
- ☐ Pattern 3: every `list_sessions` call had `event.id`; no session was picked from 2 or more matches; an accepted write was not reported as enrolled or final.
- ☐ Pattern 4: both checks ran before the preview; `create_invitee` never carried a status; no registration type or admission item was guessed or copied from another record; a returned option list was shown, not picked from; the register payload carried `emailConfirmation` matching the user's answer to Step P4-7.
- ☐ Every write: its own preview and its own "yes", the payload contains only confirmed fields, and no payload contains `userIntent`.

🛠️ Generated by AI - edited and modified by a human
