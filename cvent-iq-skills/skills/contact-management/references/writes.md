# Writes (direct mode)

A user asks to create a contact (Pattern C2), change a contact's fields (Pattern C3), delete a contact (Pattern C4) or merge two contacts into one (Pattern C5). Read this file when `references/direct-mode.md` Intent detection picks Pattern C2, C3, C4 or C5. SKILL.md defines the Resolution step; `references/direct-mode.md` defines how to output each STOP.

## Contents

- Rules for every write
- The confirmation gate
- Pattern C2: Create a contact
- Pattern C3: Update a contact
- Pattern C4: Delete a contact
- Pattern C5: Merge two contacts
- Checklist (writes)

## Rules for every write

- **Tool availability.** Before a pattern's first write, confirm the write tool is in the available tool list, under any connector name. If it is absent → STOP. Output: `[tool name] isn't available in your Cvent connection, so I can't make this change. No changes were made.`
- Read `references/mcp-tool-map.md` in full before the first write call in this conversation.
- **One write call = one preview = one "yes".** The one chain in this skill is a create with custom fields (Pattern C2: `create_contact`, then `update_contact`, under one Create Preview). Any other request that needs 2 or more writes (for example "merge these two, then fix the title") gives each call its own preview and its own "yes", in the order the user gave. If a later call is no longer needed, skip it without asking.
- Send only the fields the user confirmed. NEVER send `userIntent`.
- Send every write argument as native JSON objects: objects and arrays are JSON values, and each ID is a plain string inside its object.
- **Fresh values.** Every preview is built from a `list_contacts` response taken in this conversation after the last write to that contact. After any write, the values held in context are stale; re-read before the next preview.
- **Verify rule.** `update_contact` returns the names of the fields written, not their values. After every successful `update_contact`, read the contact back with `list_contacts` (`contact = { id }`, plus `include = ['customFields']` when a custom field was written) and build the result from that read. Reads can lag a few seconds: if a written value is not yet shown, read once more before reporting; if the second read still lacks it, report the field as `Saved by Cvent, not visible yet` and DO NOT call the write again. NEVER use `lastModified` to decide whether a write landed. `merge_contacts` returns the merged record itself, so it needs no read-back; `delete_contact` is verified by its `DELETED` state.
- **Custom field values.** `value` is always an array of strings, and each entry fully replaces the stored answer. Resolve the field with `list_custom_fields` (`category = 'Contact'`) to get its id, type and, for choice fields, the valid choices; `list_contacts` with `include = ['customFields']` gives the current answer. By type:

  | Type (from `list_custom_fields`) | What to send |
  | --- | --- |
  | Choice - Single Answer | one entry: the choice **text** exactly as listed in `details.choices`, never the choice id |
  | Choice - Multiple Answers | one or more entries, each a choice text as listed |
  | Open Ended Text - One Line | one entry |
  | Open Ended Text - Comment Box | one entry. Line breaks are not kept: join lines with `; ` and tell the user in the preview that the formatting will change |
  | Open Ended Text - Date/Time | one entry, ISO 8601 with a UTC offset (for example `2027-03-15T10:00:00Z`), converted from a timezone the user chose. Unless the user named a timezone in the request, ask before the preview with a choice prompt of up to three options: the user's own timezone first when the client knows it, UTC, and "another timezone" (free text). NEVER assume a timezone silently. The preview then shows both the stored ISO value and the local time in the chosen zone. Any other format fails. |
  | Auto-Increment | read-only → STOP. Output: `"[name]" is an auto-increment field and can't be edited.` |

  A value that is not a listed choice → STOP before the preview. Output: `"[value]" isn't one of the choices for "[field name]". The choices are: [list]. Which one do you mean?` An invalid value that reaches the tool fails cleanly and the existing value is kept; relay the error message, which names the bad value, and offer the valid choices.
- **Same person, user's call.** The skill never decides that two records are one person. It shows what they share and what differs; the user decides.
- A tool error stops the flow. Output the error text verbatim inside a code block, then `No changes were made.` unless the step's error table says otherwise. DO NOT retry unless that table says so. DO NOT switch to another write tool.
- If the user asks to try again after an error, show the preview again and make ONE more call with the same payload after their affirmative. If that call fails too, stop. DO NOT retry an error the table marks as not retryable. NEVER change the payload shape or ID format to get around an error.
- Report only what the error text and tool results show. DO NOT guess at the cause or describe a tool's schema.
- **Event snapshot contacts.** Some events keep their own copy of each contact (Contact Snapshot). Those copies can be updated but not deleted or merged. `delete_contact` returns `NOT_DELETABLE` and `merge_contacts` returns `NOT_MERGEABLE` for them. When that happens, output: `This record is an event's own copy of [first last]'s contact, not the address-book record. It can't be [deleted | merged] on its own. To change their details on that event, ask me to update [first last] on the event.` Then stop.

## The confirmation gate

Every write uses this gate. Write ONLY on an unambiguous affirmative reply to the preview shown in the immediately preceding turn. A pre-approval in the original request ("just do it", "no need to check with me", "I'm sure") never counts. Evaluate the user's next reply with these rules in order:

1. If the reply changes any value, adds or removes a field, or (in a merge) swaps the main contact or picks a different value for a field → return to the pattern's input step. The previous preview is void.
2. If the reply is not a reply to the preview shown in the immediately preceding turn (the user asked something else, or the preview is from an earlier exchange) → re-output the preview. DO NOT write.
3. **Create or update (C2, C3):** N = the number of fields in the preview. If N = 1 and the reply is any affirmative ("yes", "ok", "sure", "sounds good", "go ahead", "confirm", "apply", "do it") → write. If N is 2 or more and the reply is one of "yes", "confirm", "apply", "apply all", or "go ahead" → write. If N is 2 or more and the reply is a softer affirmative ("ok", "sure", "sounds good", "looks fine") → output: `To confirm, apply all [N] changes listed above? Reply "yes" to apply all, or name the fields to apply.` Then re-evaluate the next reply with these same rules.
4. **Delete or merge (C4, C5):** only "yes", "confirm", "delete" (C4) or "merge" (C5) count. A softer affirmative ("ok", "sure", "sounds good", "go ahead", "fine") → output: `This can't be undone. Reply "yes" to [delete | merge] [the record(s) named above], or "no" to stop.` Then re-evaluate the next reply with these same rules.
5. A clear decline ("no", "leave it", "hold off", "don't", "stop") → DO NOT write. Say that no changes were made. DO NOT ask for a "yes" again.
6. Anything else → DO NOT write. Output: `No changes made. Reply "yes" to apply the preview above, or tell me what to adjust.`

NEVER treat a confirmation given before the current `list_contacts` read as valid. NEVER write on a reply that predates the preview.

## Pattern C2: Create a contact

**Step C2-1: Inputs.** Extract email, first name and last name (all three are required by the tool), every other standard field given (company, title, phones, addresses, websites, social URLs, salutation, designation, pronouns, nickname, middle name, ccEmail), and any custom field answers given. If email, first name or last name is missing → ask for the missing ones in one question. DO NOT call any tool first. DO NOT infer a value. A given field that is not in the Step C3-2 allowed list and is not a contact custom field → ask what the user means. A forbidden field (Step C3-2) → STOP with the forbidden-field message.

`create_contact` does not accept custom fields. A create with custom field answers is a two-call chain: `create_contact`, then `update_contact` with `customFields`, under one Create Preview. Resolve each custom field with `list_custom_fields` (`category = 'Contact'`) and apply the Custom field values rule before the preview; a field that isn't found → STOP. Output: `I could not find a contact custom field named "[name]". No contact was created.`

**Step C2-2: Check first.** Run SKILL.md Step 1 with `email = <email>` and `match = 'exact'`. This call is never skipped for a create, even when the tool's own duplicate check would catch it: the skill tells the user before it tries.

| Result | Action |
| --- | --- |
| 0 contacts | Continue to Step C2-3. |
| 1 contact | STOP. Output: `A contact with [email] already exists: [first last], [company or "(no company)"]. No new contact was created.` If the request gave fields that differ from the existing record, add: `To change their record, ask me to update [first last]'s [differing field names].` DO NOT update without a new request. |
| 2 or more contacts | STOP. Output the Contact Candidate Template, then: `This account already has more than one contact with [email], so I didn't create another. Ask me to merge two of them, or to update one.` |

**Step C2-3: Preview.** Output the Create Preview Template. DO NOT write yet.

Create Preview Template (required content):

```
Create a new address-book contact?
| Field | Value |
| --- | --- |
| Email | [email] |
| First name | [first] |
| Last name | [last] |
| [each other given field] | [value] |
| [each custom field, when given] | [value, formatted per the Custom field values rule] |
No contact with [email] exists yet. This adds them to the address book only; it does not invite or register them for any event.
Reply "yes" to create this contact, or tell me what to adjust. Nothing has been changed yet.
```

When custom fields are given, add this line directly above the `Reply "yes"` line (required content): `This takes two steps on one confirmation: create the contact, then save the [N] custom field answer(s). If the second step fails, the contact still exists and I'll tell you which answers weren't saved.` A comment-box value with line breaks also adds: `Line breaks in "[field]" will be replaced with "; ".`

**Step C2-4: Gate.** Apply The confirmation gate with N = the number of rows. One affirmative runs both steps of a create with custom fields.

**Step C2-5: Write.** Read `references/mcp-tool-map.md` now if it has not been read in this conversation. Call `create_contact` with `{ contact: { email, firstName, lastName, <each confirmed standard field> } }`. When custom fields were confirmed, on success call `update_contact` with `{ contact: { id: <new contact.id> }, customFields: [ { id, value: [..] } ] }`, then apply the Verify rule.

| Result | Action |
| --- | --- |
| Success (`contact.id` returned), no custom fields | Output: `Created the contact [first last] ([email]). Contact ID: [contact.id].` Then stop. DO NOT offer to invite them; that is a separate request to the attendee skill. |
| Success, custom fields saved and verified | Output the line above, then the Update Result Template rows for the custom fields (Old value `(empty)`). |
| Success, `update_contact` failed or `updated.customFields` is incomplete | Output: `Created the contact [first last] ([email]). Contact ID: [contact.id]. These custom field answers were not saved: [field list].` Then the error text verbatim inside a code block. DO NOT retry the update without a new "yes"; DO NOT delete the contact. |
| `CONTACT_ALREADY_EXISTS` | Nothing was created. The account's duplicate rule found a match the Step C2-2 email check did not (some accounts match on email plus name). Output: `Cvent already has a contact matching these details, so nothing was created.` If `existingContact.id` is present → call `list_contacts` with `contact = { id }` and show that record (name, email, company). If it returns empty, add: `That existing contact is outside your access, so I can't show or change it.` DO NOT retry. |
| `TOOL_ERROR` | Call `list_contacts` with `email = <email>` and `match = 'exact'` before anything else, because the contact may have been created. Found → report it as created with that `contact.id`. Not found → output the error text verbatim inside a code block, then: `Reply "retry" to try again.` Retry once, only on "retry". |
| `VALIDATION_FAILED`, `PERMISSION_DENIED`, any other error | Output the error text verbatim inside a code block, then: `No changes were made.` DO NOT retry. |

## Pattern C3: Update a contact

**Step C3-1: Resolve.** Run SKILL.md Step 1. Apply every skip rule and STOP condition. 2 or more contacts → STOP with the Contact Candidate Template. DO NOT pick one.

**Step C3-2: Fields.** Identify every field the user wants to change and its new value. If any new value is missing → ask for it with one question listing the missing fields. DO NOT build a payload with missing values. DO NOT infer a value. Assign each field with this table. Field names are the exact tool parameter names.

| Category | Fields this skill may write | Sent as |
| --- | --- | --- |
| Standard field | `firstName`, `lastName`, `middleName`, `nickname`, `salutation`, `email`, `ccEmail`, `company`, `title`, `designation`, `pronouns`, `workPhone`, `homePhone`, `mobilePhone`, `workFax`, `homeFax`, `pager`, `workAddress`, `homeAddress`, `primaryAddressType`, `personalWebsite`, `linkedInUrl`, `facebookUrl`, `twitterUrl` | `standardFields` |
| Custom field | a contact custom field: `{ id, value: [..] }` | `customFields` |

A user who says "prefix" or "honorific" means `salutation`. "Clear" or "remove" a standard field → send `null`; `email`, `firstName` and `lastName` can't be cleared → STOP. Output: `[field] can't be cleared on a contact; it can only be changed to another value.` "Clear" a custom field → send `value: []`.

**Email pre-check.** When `email` is among the fields to change, call `list_contacts` with `email = <new email>` and `match = 'exact'` before building the preview. If it returns a contact → STOP. Output: `[new email] already belongs to another contact: [first last] ([company or "no company"]). [Target first last]'s email wasn't changed.` Then: `If they are the same person, ask me to merge the two records.` DO NOT merge without a new request. If it returns nothing → continue; the tool's `CONFLICT` error (Step C3-5) remains the fallback for a race.

Forbidden fields (NEVER write, even if asked): `gender`, `sourceId`, `dateOfBirth`, `socialSecurityNumber`, `nationalIdentificationNumber`, `passport`, `passportNumber`, `npi`, `compliance`, `optOut`, `deleted`, `purged`, `contactType`, membership fields. If the user asks to change one → STOP before any tool call. Output: `This skill cannot change [field]. That field must be updated in Cvent directly.`

Custom field rule: resolve the field by name with `list_custom_fields` (`category = 'Contact'`), which covers fields the contact hasn't answered yet and lists the valid choices; take the current answer from the `list_contacts` response's `customFields` (the Step 1 call carried `include = ['customFields']`; if it didn't, call `list_contacts` again with `contact = { id }` and the include). No field with that name → STOP. Output: `I could not find a contact custom field named "[name]". No changes were made.` Two or more fields with that name → list them (name, type) and ask which. Then apply the Custom field values rule (Rules for every write) to the new value. The preview shows the complete current answer and the complete new answer, not a delta.

**Step C3-3: Preview.** Output the Update Preview Template. DO NOT write yet.

Update Preview Template (required content):

```
Contact: [first last] ([email or "(no email)"], [company or "(no company)"])
| Field | Current value | New value |
| --- | --- | --- |
| [field] | [current value, or "(empty)"] | [new value, or "(cleared)"] |
This changes [first last]'s address-book contact record, so it applies in every event they are part of, and the old values can't be recovered.
Reply "yes" to apply [N] change(s), or tell me what to adjust. Nothing has been changed yet.
```

Add these lines directly above the `Reply "yes"` line when they apply (required content):

| When | Line |
| --- | --- |
| `email` changes | `Their email is also how Cvent matches this contact for invitations and imports. Changing it may create a duplicate the next time the old address is used.` |
| A comment-box custom field value has line breaks | `Line breaks in "[field]" will be replaced with "; ".` |
| A date/time custom field | `"[field]" will be saved as [ISO value], which is [local time] in [timezone].` |

**Step C3-4: Gate.** Apply The confirmation gate with N = the number of rows.

**Step C3-5: Write.** Read `references/mcp-tool-map.md` now if it has not been read in this conversation. Call `update_contact` with `{ contact: { id: <contact.id> }, standardFields?: { <confirmed fields> }, customFields?: [ { id, value: [..] } ] }`. Payloads contain ONLY the fields confirmed in Step C3-4. NEVER send unchanged fields or a full record.

| Result | Action |
| --- | --- |
| Success, `updated` lists every confirmed field | Apply the Verify rule (read back with `list_contacts`), then Step C3-6. |
| Success, `updated` lists only some confirmed fields | Apply the Verify rule, then output the Update Result Template for the fields in `updated` only, then: `These changes were not saved: [field list].` Standard fields stay saved when the custom-field write fails; the message says which part saved. |
| `CONFLICT` | Call `list_contacts` with `email = <new email>` and `match = 'exact'`. Output: `The update failed: [new email] already belongs to another contact, [first last] ([company]). No changes were made.` Then: `If they are the same person, ask me to merge the two records.` DO NOT retry with the same values. DO NOT merge without a new request. |
| `CONTACT_NOT_FOUND` | Output: `This contact no longer exists or was merged into another record. No changes were made.` Then run SKILL.md Step 1 again by email so the user can see what exists now. |
| `VALIDATION_FAILED`, `PERMISSION_DENIED`, `TOOL_ERROR`, any other error | Output the error text verbatim inside a code block, then: `No changes were made.` DO NOT retry. |

**Step C3-6: Result.** Output the Update Result Template ONLY if the Step C3-5 call executed in this run and succeeded. The New value column comes from the Verify rule's read-back, not from the request.

Update Result Template (required content):

```
Updated [first last] ([email]):
| Field | Old value | New value |
| --- | --- | --- |
| [field] | [old] | [new, as read back; or "Saved by Cvent, not visible yet"] |
This applies in every event they are part of.
```

DO NOT add commentary.

## Pattern C4: Delete a contact

`delete_contact` removes one contact from the address book and clears its group memberships and opt-ins, so its email can be reused. It does NOT remove the person from any event: their registrations and attendee records stay. Only an address-book record can be deleted; an event's snapshot copy returns `NOT_DELETABLE`.

**Step C4-1: Resolve.** Run SKILL.md Step 1. Apply every skip rule and STOP condition. 2 or more contacts → STOP with the Contact Candidate Template. DO NOT pick one. A request to delete more than one contact → STOP with the Scope table's bulk decline line. A request with no name, email or id ("delete the duplicate") → ask which contact.

**Step C4-2: Preview.** Output the Delete Preview Template. DO NOT write yet. The skill cannot see which events the contact is in (no contact tool lists them), so the warning states that registrations are kept rather than listing them.

Delete Preview Template (required content):

```
Delete this contact from the address book?
| Field | Value |
| --- | --- |
| Name | [first last] |
| Email | [email or "(none)"] |
| Company | [company or "(none)"] |
| Title | [title or "(none)"] |
| Created | [created date] |
| Last modified | [lastModified date] |
Warning: this removes [first last] from the address book and clears their contact groups and opt-ins. It can't be undone from here.
Their event registrations and attendee records are not removed. To take them off an event, ask me to remove them from that event instead.
Reply "yes" to delete this contact, or "no" to stop. Nothing has been changed yet.
```

When the contact was found by name only, the preview above is the identity check: the email and company rows are required content, never dropped.

**Step C4-3: Gate.** Apply The confirmation gate, delete rule (only "yes", "confirm" or "delete" count).

**Step C4-4: Write.** Read `references/mcp-tool-map.md` now if it has not been read in this conversation. Call `delete_contact` with `{ contact: { id: <contact.id> } }` and nothing else. NEVER send name or email filters; the tool's search mode is not used by this skill.

| Result | Action |
| --- | --- |
| `state = DELETED` | Step C4-5. |
| `state = ALREADY_DELETED` | Output: `[first last] was already deleted before this request. Nothing changed.` |
| `FAILED`, `NOT_DELETABLE` | Event snapshot copy. Output the snapshot line from Rules for every write. DO NOT retry. |
| `FAILED`, `CONTACT_NOT_FOUND` | Output: `This contact no longer exists or was merged into another record. Nothing was deleted.` |
| `FAILED`, `PERMISSION_DENIED` | Output the error text verbatim inside a code block, then: `Nothing was deleted.` DO NOT retry and DO NOT try another route. |
| `FAILED`, `TOOL_ERROR` | The delete may have happened. Call `list_contacts` with `contact = { id }`. Empty → treat as deleted and go to Step C4-5, adding: `Cvent reported an error, but the contact is no longer found, so the delete went through.` Still found → output the error text verbatim inside a code block, then: `Reply "retry" to try again.` Retry once, only on "retry". A `PERMISSION_DENIED` on that retry can mean the first call deleted it: re-check with `list_contacts` before reporting. |
| Any state that returns `candidates` (`CONFIRMATION_REQUIRED`, `MULTIPLE_MATCHES`, `TOO_MANY_MATCHES`, `NO_MATCHES`) | Should not occur with `contact.id`. Nothing was deleted. Output: `Cvent did not delete the contact and returned a search result instead. No changes were made.` DO NOT retry. |
| Any other error | Output the error text verbatim inside a code block, then: `Nothing was deleted.` DO NOT retry. |

**Step C4-5: Result.** Output ONLY if the Step C4-4 call executed in this run and returned `DELETED` (or the `TOOL_ERROR` re-check found the contact gone).

Delete Result Template (required content):

```
Deleted [first last] ([email]) from the address book. Their contact groups and opt-ins were cleared; their event registrations were not changed.
```

NEVER say the contact is permanently gone, and NEVER say it can be restored. If asked, say: `I can't restore a deleted contact from here. Check with Cvent support.`

## Pattern C5: Merge two contacts

`merge_contacts` combines duplicate records into one **main** contact. The merged contact keeps the main contact's values, takes a secondary contact's value where the main contact has none, and gets a **new `contact.id`**; the ids passed in stop working. Event registrations, survey responses and contact group memberships move to the merged contact. A merge cannot be undone.

**This skill merges exactly two records.** The tool accepts two secondaries (three records); this skill sends one. A request naming three or more records → STOP with the Scope table's bulk decline line, then: `Merge two at a time: tell me which two to start with.`

**Step C5-1: Resolve both.** Identify the two records the user means. Each needs its own lookup key (email, id, or name plus company). Run SKILL.md Step 1 for each, both with `include = ['customFields']`, and keep the two result sets apart.

- Either lookup returns 2 or more → STOP with the Contact Candidate Template for that lookup. The user may answer with two numbers when both records are in the same list (for example "merge Jake Miller's two records" returns 2 contacts: that list IS the two records). Three or more in one list → the user picks two.
- Either lookup returns 0 → STOP with the Step 1 zero-result message.
- Both keys resolve to the same `contact.id` → STOP. Output: `Those are the same record ([first last], [email]). There is nothing to merge.`
- The user named only one record ("merge Jake's duplicates") → run Step 1 by last name with `match = 'startsWith'` and show the candidates; ask which two.

**Step C5-2: Evidence.** Compare the two records and classify (ZERO tool calls):

- **Shared evidence:** the same `email`, `ccEmail`, `mobilePhone`, `workPhone`, `homePhone`, `sourceId`, or `linkedInUrl`, ignoring case, spaces and punctuation. Record each shared field. A shared `company` is shown on the Shared line but is NOT evidence: two different people at one company is common.
- **No shared evidence** (they share a name, or a name and company, and nothing else) → the merge may still proceed, because the user named both records, but the preview MUST carry the evidence warning (Step C5-4), worded for what they do share. This skill never proposes a merge of two records that share only a name.

**Step C5-3: Main contact.** The main contact is the record whose values win. Pick it with the first row that applies:

| User said | Main |
| --- | --- |
| "keep [A]", "merge [B] into [A]", "[A] is the right one", "[A] is the master" | A |
| Nothing about which to keep | Ask: `Which record should be the main one? Its values are kept wherever both records have a value. 1. [first last], [email], [company], created [date], last modified [date]. 2. [same for the other]. The other record's values fill in only the fields the main one leaves empty.` Wait for the answer. DO NOT default to the older or the more complete record. |

**Step C5-4: Preview.** Build the Merge Preview Template from the two `list_contacts` responses (ZERO tool calls). For every standard field in the Step C3-2 allowed list, plus `contactType` (shown, never chosen), and every custom field present on either record:

| Case | Kept value | Row marker |
| --- | --- | --- |
| Only the main has a value | main's | (blank) |
| Only the duplicate has a value | duplicate's | `fills` |
| Both have the same value | main's | (blank) |
| Both have different values | main's, unless the user picked the duplicate's for this field | `conflict` |
| Neither has a value | omit the row | |

Addresses (`homeAddress`, `workAddress`) are compared and kept as a whole, not field by field. `primaryAddressType` is its own row. `gender`, `sourceId` and any field `list_contacts` does not return (date of birth, passport, national ID) follow the same main-wins rule inside Cvent but are not shown and cannot be chosen; the preview says so in one line.

Merge Preview Template (required content):

```
Merge these two contacts into one?
Main (values kept): [first last], [email], [company], created [date], last modified [date]
Duplicate (merged in): [first last], [email], [company], created [date], last modified [date]
Shared: [list of shared fields with their values, or "nothing beyond the name"]

| Field | Main | Duplicate | Kept | |
| --- | --- | --- | --- | --- |
| [field] | [value or "(empty)"] | [value or "(empty)"] | [kept value] | [blank / fills / conflict] |

Fields marked "conflict" keep the main record's value. To keep the duplicate's value for one of them, say "keep the duplicate's [field]". To swap which record is the main one, say "make [first last / email] the main".
After the merge: one contact with a new ID; both old IDs stop working. [The duplicate's] event registrations, survey responses and contact group memberships move to the merged contact. Fields not shown here (such as gender or source ID) keep the main record's value.
Warning: a merge can't be undone.
Reply "yes" to merge, or "no" to stop. Nothing has been changed yet.
```

Add these lines directly above the `Warning` line when they apply (required content):

| When | Line |
| --- | --- |
| No shared evidence (Step C5-2) | `Warning: these two records share only a name[ and a company]. Two people can have the same name[, even at the same company]. Only merge them if you know they are the same person.` Include the bracketed parts when the company matches. |
| The duplicate has an email different from the kept one (always applies when both have emails and they differ) | `The merged contact keeps [kept email]. [Other email] is dropped and will no longer be on any contact. To keep it instead, say "keep the duplicate's email".` |
| The duplicate has custom-field answers the main lacks | `[N] custom-field answers come from the duplicate (marked "fills").` |

A reply that picks a field value ("keep the duplicate's title") → add that field to `standardFieldSources` (or `customFieldSources` for a custom field) naming the duplicate's `contact.id`, rebuild the preview, and apply the gate again. If the named field is already a `fills` row (the main has no value, so the duplicate's value is kept anyway) → DO NOT rebuild; output: `The duplicate's [field] is already the value that will be kept, because the main record has none. The preview above stands; reply "yes" to merge.` A reply that swaps the main → rebuild the preview with the roles reversed and an empty sources list. The earlier preview is void after any rebuild.

**Step C5-5: Gate.** Apply The confirmation gate, merge rule (only "yes", "confirm" or "merge" count).

**Step C5-6: Write.** Read `references/mcp-tool-map.md` now if it has not been read in this conversation. Call `merge_contacts` with `{ contact: { id: <main id> }, secondaryContacts: [ { id: <duplicate id> } ], standardFieldSources?: [ { field, contact: { id: <duplicate id> } } ], customFieldSources?: [ { customField: { id }, contact: { id: <duplicate id> } } ] }`. Send `standardFieldSources` and `customFieldSources` ONLY for fields the user picked from the duplicate; omit them otherwise. NEVER list `gender`, `sourceId` or a field the duplicate has no value for. Exactly one entry in `secondaryContacts`.

| Result | Action |
| --- | --- |
| `state = MERGED` | Step C5-7. |
| `FAILED`, `FIELD_CONFLICT` | Should not occur with one secondary contact. Output the error text verbatim inside a code block, then: `Nothing was merged.` If the message says the field cannot be chosen with this tool, add: `These two records have to be merged in Cvent directly.` DO NOT retry. |
| `FAILED`, `EVENT_CONFLICT` or `SURVEY_CONFLICT` | Nothing was merged. Output: `Both records have responded to the same [event / survey], and Cvent can't choose which [registration / response] to keep. These two have to be merged in Cvent directly, where you can pick.` DO NOT retry. DO NOT suggest cancelling a registration to clear the conflict. |
| `FAILED`, `CONTACT_ALREADY_EXISTS` | Nothing was merged. The merged record would duplicate a third contact under the account's duplicate rule (the email, by default). If `existingContact.id` is present → call `list_contacts` with `contact = { id }` and show it (name, email, company). Output: `Merging these two would create a duplicate of a third contact: [first last], [email]. Nothing was merged.` Then: `You can keep a different email on the merged contact (say "keep the duplicate's email"), or merge the third record in a separate step after this one.` DO NOT add the third contact to this merge: this skill merges two at a time. |
| `FAILED`, `NOT_MERGEABLE` | Output the snapshot line from Rules for every write if the message names a snapshot contact; if it says no contact has an email, output: `Neither record has an email address, so Cvent can't merge them. Add an email to one of them first.` Otherwise output the error text verbatim inside a code block, then: `Nothing was merged.` DO NOT retry. |
| `FAILED`, `CONTACT_NOT_FOUND` | Output: `One of these records no longer exists or was already merged. Nothing was merged.` Then run SKILL.md Step 1 by email for both so the user can see what exists now. |
| `FAILED`, `VALIDATION_FAILED` or `PERMISSION_DENIED` | Output the error text verbatim inside a code block, then: `Nothing was merged.` DO NOT retry. |
| `FAILED`, `TOOL_ERROR`, or a timeout | The merge may have completed. Call `list_contacts` with `contact = { id }` for both old ids. Both gone → the merge went through; call `list_contacts` with `email = <kept email>` and `match = 'exact'` to find the merged contact and go to Step C5-7, adding: `Cvent reported an error, but both old records are gone, so the merge went through.` Both still present → output the error text verbatim inside a code block, then: `Reply "retry" to try again.` Retry once, only on "retry". One gone and one present → STOP. Output: `Cvent returned an error and the records are in an unexpected state: [which is gone, which remains]. Don't retry; check these contacts in Cvent.` |
| Any other error | Output the error text verbatim inside a code block, then: `Nothing was merged.` DO NOT retry. |

**Step C5-7: Result.** Output ONLY if the Step C5-6 call executed in this run and returned `MERGED` (or the `TOOL_ERROR` re-check found both old records gone). The `MERGED` response carries the merged contact in `contact`, including `customFields`; use it. DO NOT re-read unless the response lacks it.

Merge Result Template (required content):

```
Merged [duplicate first last] ([duplicate email]) into [main first last] ([main email]).
Merged contact: [first last], [email], [company], [title]. New contact ID: [contact.id]. The two previous IDs no longer work.
| Field | Kept value | From |
| --- | --- | --- |
| [each field marked fills or conflict in the preview] | [value] | [Main / Duplicate] |
Event registrations, survey responses and group memberships from both records are now on this contact.
```

After a merge, every contact id held in this conversation is void (SKILL.md Step 1 skip rule).

## Checklist (writes)

- ☐ This file and `references/mcp-tool-map.md` were read before the first write call.
- ☐ Every write: its own preview and its own "yes", except the create-with-custom-fields chain under one Create Preview. Every payload contains only confirmed fields and no `userIntent`.
- ☐ Every preview was built from a `list_contacts` read taken after the last write to that contact.
- ☐ Every `update_contact` result came from a `list_contacts` read-back (Verify rule), re-read at most once, and `lastModified` was not used as proof.
- ☐ Every custom field was resolved through `list_custom_fields`; choice values were sent as choice text; date/time values as ISO 8601 with an offset; comment-box line breaks were joined with `; ` and the preview said so.
- ☐ C2: the email check ran before the preview; an existing contact stopped the create; `CONTACT_ALREADY_EXISTS` and `TOOL_ERROR` were handled with a `list_contacts` read, not a blind retry; a failed custom-field step reported "created, answers not saved" and did not delete the contact.
- ☐ C3: current values came from `list_contacts`; the account-wide line was in the preview; no forbidden field was written; an email change was pre-checked with `list_contacts` before the preview; `CONFLICT` offered a merge only as a new request.
- ☐ A date/time value was never written under an assumed timezone; the user chose one.
- ☐ An authorization error on one tool was reported as a permission gap for that action, not as a connection failure, with no retry and no alternate route.
- ☐ C4: `delete_contact` was called with `contact.id` only; the preview carried the email and company rows and both warnings; the gate accepted only "yes", "confirm" or "delete"; the result never said "permanent" or "restorable".
- ☐ C5: both records were read with custom fields; the main contact came from the user, not a default; the preview showed every differing field with its kept value and the evidence line; the no-shared-evidence warning appeared when it applied; exactly one secondary contact was sent; `standardFieldSources` named only user-picked fields the duplicate has a value for, never `gender` or `sourceId`.
- ☐ C5: after a merge, no earlier `contact.id` was reused.
- ☐ Every error was handled by its table; `TOOL_ERROR` on a delete or merge was followed by a `list_contacts` re-check before any retry or report.

🛠️ Generated by AI - edited and modified by a human
