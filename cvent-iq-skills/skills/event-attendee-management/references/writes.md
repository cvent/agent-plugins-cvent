# Writes (direct mode)

A user asks to change one attendee's contact or registration fields (Pattern 2), add or remove an attendee from a session (Pattern 3), invite or register a person who isn't in the event yet (Pattern 4), or add or remove an attendee's role (Pattern 5, in `references/roles.md`, which reuses this file's rules, gate and flows). Read this file when `references/direct-mode.md` Intent detection picks Pattern 2, 3, 4 or 5. SKILL.md defines the Resolution steps; `references/direct-mode.md` defines how to output each Resolution STOP.

## Contents

- Rules for every write
- Pattern 2: Update attendee
- Pattern 3: Session management
- Pattern 4: Invite or register a new person
- Registration chains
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
- **Processing re-read rule.** When `update_attendee_registration` returns `state = PROCESSING`, re-read with `attendee_details` (SKILL.md Step 4, run fresh). If the first re-read doesn't show every new value, re-read once more. A change to `Cancelled` usually needs the second read: on staging, 3 of 3 cancels still showed `Accepted` on the first re-read and showed `Cancelled` about a minute later, while 2 of 2 registers showed `Accepted` on the first re-read. Make at most 2 re-reads per write. Mark these reads as `PROCESSING` re-reads; SKILL.md Step 4 never reuses them.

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

- Cancel (Accepted or Pending Approval → Cancelled): the user chooses. `true` sends Cvent's cancellation email, if the cancellation email is active on the event; `false` sends none. Unless the request already says whether to email the person ("and send confirmation", "don't email them"), ask before the preview (required content):

  ```
  Should Cvent send [first last] a cancellation email? Reply "send email" or "no email".
  ```

  DO NOT output the preview until the user answers. A reply that is neither → ask again. NEVER default to either answer. Add the `Cancellation email` row to the preview (`(none)` → `Send (if enabled for this event)` or `Don't send`) and send the answer.
- Register (No Response → Accepted, in Pattern 4 or in a Pattern 2 registration edit): the user chooses. `true` sends Cvent's registration confirmation email; `false` sends none. Ask the Step P4-3 question before the preview, add the `Confirmation email` row to the preview, and send the answer.
- Every other status change (Pending Approval, Denied Approval, Declined, Visited): leave it out. No email is sent.

Registration type and admission item rule: send `{ id }` when the ID is known (the user gave it, or it is in the Step P2-4 `attendee_details` response for the attendee's current value). Otherwise send `{ name }` with the name exactly as the user gave it; Cvent resolves it. When the user names no admission item and none is on the record, leave `admissionItem` out; Cvent uses the event's default. If the tool returns a list of registration types or admission items instead of a result, nothing was written → output the Option List Template and wait. On the user's pick, return to Step P2-4 (Step P4-4 for a register, as a new Chain Preview) with that name; the earlier preview is void. DO NOT pick one. DO NOT guess an ID.

Option List Template (required content):

```
Cvent could not pick a [registration type | admission item] for [event title]. Which one should [first last] have?
| # | [Registration type | Admission item] |
| --- | --- |
| 1 | [name from the tool's list] |
No changes were made.
```

Custom field rule: each `customFields` entry fully replaces the answer for that field. The preview MUST show the complete current answer and the complete new answer, not a delta. Text, number, date and single-select fields take exactly one value.

Split rule: if the request has both contact fields and registration fields → split it by tool. Call A is `update_contact` (standard fields and custom fields together). Call B is `update_attendee_registration`. Run Call A first. The two calls are a registration chain: run both Step P2-4 fetches, then show one Chain Preview and take one affirmative (Registration chains).

**Step P2-4: Fetch current values, then preview.**

For a contact edit (Call A):

1. Call `list_contacts` with `email = <the attendee's email from Step 3>` and `match = 'exact'`. Add `include = ['customFields']` when a custom field is in the request. Skip the call only when `list_contacts` already returned this email earlier in this conversation (with `customFields` when the request has a custom field) and no contact write for it has run since; reuse that response.
2. 0 contacts → STOP. Output: `I could not find the contact record for [email]. No changes were made.` 2 or more contacts → STOP and list them (name, email, company) and ask which one. DO NOT pick one.
3. Custom field: find the field by name in the response's `customFields`. If no field with that name exists → STOP. Output: `I could not find a contact custom field named "[name]". No changes were made.`
4. Record `contact.id` and the current value of every field in the request. Current values MUST come from a `list_contacts` response (this call, or the one item 1 reuses), never from `attendee_details`. A contact edit overwrites the record in every event, and the `attendee_details` copy can lag behind the contact record.

For a registration edit (Call B): run SKILL.md Step 4 (`attendee_details`), or reuse its values under its skip rule, and record the current status, registration type (name and ID), admission item ID, note, reference ID and the answers being changed.

Status rules (registration edit with a new `status`):

- `status` `No Response` or `Waitlisted` → STOP. Output: `This skill cannot set a registration to [status]. Change it in Cvent directly.`
- New status `Cancelled` and current status is not `Accepted` or `Pending Approval` → STOP. Output: `[first last]'s registration is [current status], so it can't be cancelled. Only Accepted or Pending Approval registrations can be cancelled. No changes were made.`
- New status `Accepted`, `Cancelled`, `Pending Approval` or `Denied Approval` → the payload needs `admissionItem`. Use the admission item the user named (`{ id }` or `{ name }`), or the current `admissionItem.id` from Step 4. If neither exists → leave it out; Cvent uses the event's default (registration type and admission item rule above). The preview shows `Event default` as the new value.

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
| Contact edit (`update_contact`) | `This changes [first last]'s contact record, so it applies in every event they are part of, and the old values can't be recovered.` |
| New `status` is `Cancelled` or `Declined` | `Warning: this sets the registration status to [status]. Confirm this is intended before you reply "yes".` |
| New `status` is `Cancelled` | `Cancelling may refund the attendee or charge a cancellation fee.` |
| New `status` is `Accepted` | `Accepting this registration may charge the attendee.` |
| `registrationType` changes | `Changing the registration type may change what the attendee pays.` |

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
| `update_attendee_registration` returns a list of registration types or admission items | Nothing was written. Output the Option List Template (Step P2-3). DO NOT retry until the user picks one. |
| `update_attendee_registration` returns `Cannot convert value to Uuid` | Not retryable. Output the error text verbatim inside a code block, then: `Cvent's connection could not process this change, so make it in Cvent directly. No changes were made.` If the user asks to try again, say the same request will fail the same way. DO NOT call the tool again. |
| `update_attendee_registration` returns `state = FAILED` or an error | Output the error text verbatim inside a code block, then: `No changes were made.` |
| `update_attendee_registration` returns `CONFLICT` | Run SKILL.md Step 4 again and return to Step P2-4 with the fresh values. DO NOT retry on the old preview. |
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

**Step P4-3: Register inputs (register requests only).** Apply the Step P2-3 registration type and admission item rule: send what the user named (`{ id }` or `{ name }`), and leave out what they didn't, so Cvent uses the event's default. DO NOT copy an ID or name from another attendee's record. Then ask the confirmation email question, unless the request already says whether to email the person ("and send the confirmation", "don't email them"). Ask it before the preview (required content):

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
| An option list | Stop, no retry. Output the Option List Template. |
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
- **Register (new invitee):** the Before/After Preview Template rows for `status` (No Response → Accepted), `registrationType` and `admissionItem` (the name or ID given, or `Event default`), and `Confirmation email` (`(none)` → `Send (if enabled for this event)` or `Don't send`), then the `Accepted` money line from Step P2-4.
- **Register on an Essentials event (`references/roles.md` Register, then assign):** leave out the `registrationType` and `admissionItem` rows. That file's Essentials rule sets which rows remain.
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
- Register or registration edit step → the Update Result Template, with the registration type and admission item from the response, or `Event default` when the response doesn't name them. On an Essentials event in the roles flow, leave both rows out (`references/roles.md` Register, then assign). When the user chose Send, add: `Any eligible email will have been sent.` This is the only email line, because the tool can't tell whether the event's confirmation email is turned on.
- Role step → the Role Result Template (Step P5-9).

If the chain stopped, add: `Steps [numbers] were done and can't be undone from here. Steps [numbers] did not run.`

## Checklist (writes)

- ☐ Every `PROCESSING` result followed the Processing re-read rule (at most 2 re-reads, no repeat write), and no `PROCESSING` re-read was reused for a later preview.
- ☐ Every status change preview (cancel, approve, deny, register) used a fresh `attendee_details` read.
- ☐ This file and `references/mcp-tool-map.md` were read before the first write call.
- ☐ Pattern 2: contact edits used `list_contacts` then `update_contact`; registration edits used Step 4 then `update_attendee_registration`; no `update_attendee` call was made.
- ☐ Pattern 2 split: both fetches ran before one Chain Preview that kept the contact edit line and every registration line; the contact call ran first.
- ☐ Pattern 2: the preview lines for account-wide contact edits, status warnings and money effects were added where they apply; a cancel asked the cancellation email question before the preview, showed the `Cancellation email` row, and its payload carried `emailConfirmation` matching the user's answer.
- ☐ Pattern 3: every `list_sessions` call had `event.id`; no session was picked from 2 or more matches; an accepted write was not reported as enrolled or final.
- ☐ Pattern 4: both checks ran before the preview; `create_invitee` never carried a status; no registration type or admission item was guessed or copied from another record; a returned option list was shown, not picked from; the register payload carried `emailConfirmation` matching the user's answer to Step P4-3.
- ☐ Pattern 4: an invite-only result told the user that Cvent has not sent an invitation email; a register result with Send reported the email as "Any eligible email will have been sent".
- ☐ Pattern 4: no "create contact first" question was asked; given contact fields went into a `create_contact` step (new contact) or an `update_contact` step with only the differing fields and the "existing data may be overwritten" warning (existing contact).
- ☐ Registration chain: every input was collected before one Chain Preview that kept every step's rows and warning lines; any affirmative ran it; each result was matched to the result table; a failed step was retried once, then the chain stopped with the error verbatim and the Chain Result Template; no step ran after a stop; the only payload change was a create-to-update switch.
- ☐ Every write outside a registration chain: its own preview and its own "yes". Every write: the payload contains only confirmed fields, and no payload contains `userIntent`.
- ☐ Every write: arguments were sent as native JSON objects.

🛠️ Generated by AI - edited and modified by a human
