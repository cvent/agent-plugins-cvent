# Cvent MCP Tool Map (contacts)

The Cvent MCP tools this skill wraps, and how to use them. This file covers tool behavior the skill must design around. Field limits and allowed values live in each tool's own definition; read them there. SKILL.md and the mode files set the call order, parameters and stop conditions. When this file and SKILL.md or a mode file seem to conflict, SKILL.md and the mode files win.

Tool names are bare. All tools come through one Cvent MCP connection, and its name depends on the install. Match each tool by name under any connector.

Source: the public `contact-management-server` 6.x tools on the Cvent public MCP server: `list_contacts`, `create_contact`, `update_contact`, `delete_contact` and `merge_contacts`. Behaviour marked **observed** was seen in testing; everything else comes from the tool specs.

## Contents

- Tools by job
- Rules for every tool
- Address-book contacts and event snapshot contacts
- `list_contacts`
- `create_contact`
- `update_contact`
- `delete_contact`
- `merge_contacts`

## Tools by job

| Job | Read tool | Write tool |
| --- | --- | --- |
| Find a contact, get `contact.id` and current values | `list_contacts` | none |
| Resolve a custom field's id, type and valid choices | `list_custom_fields` (`category = 'Contact'`) | none |
| Create | `list_contacts` (check first), `list_custom_fields` | `create_contact`, then `update_contact` for custom fields |
| Update | `list_contacts`, `list_custom_fields` | `update_contact`, then `list_contacts` to read back |
| Delete | `list_contacts` | `delete_contact` |
| Merge | `list_contacts` (both records, with custom fields) | `merge_contacts` |

A write tool may be missing from the user's Cvent connection. The tool availability rule in `references/writes.md` handles that.

## Rules for every tool

- **Never send `userIntent`.** Some schemas list it as optional. The platform adds it.
- **PII.** `list_contacts` returns phones and addresses, and `merge_contacts` returns the full merged record. Output only the fields the user asked for or the preview needs.
- **Errors.** A tool error stops the flow. Report it in plain words. DO NOT retry unless the mode file's error rule for that tool says so. DO NOT change a payload's shape or ID format to get around an error, and DO NOT describe a schema that no tool result shows.
- **Native JSON.** Objects and arrays are JSON values; each ID is a plain string inside its object.

## Address-book contacts and event snapshot contacts

A **contact is account-wide**: one edit changes the record in every event the person is part of. An event with **Contact Snapshot** turned on keeps its own copy of each invitee's contact; edits made inside that event change the copy, not the address-book record.

How the five tools treat a snapshot copy:

| Tool | Snapshot copy |
| --- | --- |
| `list_contacts` | Found by `contact = { id }` (an attendee's `contact.id` on a snapshot event). Not found by email filters, which search the address book. |
| `create_contact` | Not applicable. |
| `update_contact` | Accepted. Writes the event copy. This skill does not do that on purpose; `event-attendee-management` does, because it knows the event. |
| `delete_contact` | `NOT_DELETABLE`. |
| `merge_contacts` | `NOT_MERGEABLE`. |

No response field says "this is a snapshot copy". The skill learns it from `NOT_DELETABLE` or `NOT_MERGEABLE`, or from `event-attendee-management` comparing the attendee's `contact.id` with the address-book id.

The tools accept and return only a standard-field allowlist. Date of birth, SSN, passport and national ID are never accepted or returned. `gender` and `sourceId` are accepted by `update_contact` and choosable in `merge_contacts`, and this skill never writes or chooses them.

## `list_contacts`

**Use for:** getting `contact.id` and current values before any write, and the Pattern C1 lookup.

**Key inputs:** at least one filter, or a cursor; filters AND together.

- `email` with `match = 'exact'`: the skill's standard lookup. `match` defaults to `startsWith`, which returns other people; `contains` also exists.
- `firstName`, `lastName`: the same `match` applies to all three text filters at once.
- `company`: always exact; `match` has no effect on it.
- `contact = { id }`: direct lookup. Other filters are ignored. An unknown, deleted or inaccessible id returns an empty list, not an error.
- `contactType = { id }`, `createdAfter/Before`, `modifiedAfter/Before`: exact filters. Used only when the user asks.
- `include = ['customFields']`: adds `customFields[] { id, name, value[] }`. Send it when the request touches a custom field, and on both lookups of a merge.
- `limit`: 1 to 10, default 10.

**Behavior to design around:**

- **10 per page.** `nextCursor` is present when more exist. Send the cursor alone; the first call's filters, match, include and limit are bound to it. An expired or foreign cursor returns `VALIDATION_FAILED`: restart from the first page. SKILL.md Step 1 sets the page limit.
- No free-text search. Custom fields and groups can't be filters.
- An exact email can return 2 or more contacts when the account allows duplicate emails. List them and ask; never pick.
- Fields with no value are left out rather than returned as null.
- `contactType` comes back as `{ id, name }` when set.

**Errors:** `VALIDATION_FAILED` (no filter, bad match or include value, bad timestamp, bad cursor), `PERMISSION_DENIED` (no contact read access, or the Contacts API is off for the account), `TOOL_ERROR` (may be retried).

**Returns:** `contacts[]` in the same shape `merge_contacts` returns, plus `nextCursor`.

**Read-back lag (observed).** A read right after a write can return the old value for a few seconds. The Verify rule in `references/writes.md` reads once more before reporting. `lastModified` is not a reliable signal that a write landed.

## `list_custom_fields`

**Use for:** resolving a contact custom field by name to its `id`, `type` and valid choices before writing it (Patterns C2 and C3), and for naming a field the contact hasn't answered yet, which `list_contacts` never returns.

**Key inputs:** `category = 'Contact'`; optional `ids` (up to 24) to fetch specific fields; `limit` 1 to 200, default 200; `cursor` for the next page (expires after one hour).

**Behavior to design around:**

- Returns every contact custom field in the account, newest `lastModified` first: `id`, `name`, `code`, `type`, `active`, `consentField`, `details`. For `Choice - Single Answer` and `Choice - Multiple Answers`, `details.choices` lists the only valid answers (`id` and `text`); `update_contact` takes the **text**.
- Types: `Open Ended Text - Date/Time`, `Open Ended Text - One Line`, `Open Ended Text - Comment Box`, `Choice - Single Answer`, `Choice - Multiple Answers`, `Auto-Increment` (read-only).
- `required` is not returned for Contact fields.
- Match the user's field name against `name` (case-insensitive, trimmed). Two fields with the same name → ask.
- A consent field (`consentField: true`) is written like any other field; the skill treats it as allowed unless the user's account rules say otherwise.

**Errors:** `VALIDATION_FAILED` (no category or cursor, bad id, expired cursor), `PERMISSION_DENIED`, `TOOL_ERROR` (may be retried).

## `create_contact`

**Use for:** creating one address-book contact (Pattern C2).

**Key inputs:** `contact` with `email`, `firstName`, `lastName` (all required) and any allowlisted standard field.

**Behavior to design around:**

- **Duplicate rule is applied on save.** The default key is the email; some accounts use email plus first and last name. On a match nothing is created and the tool returns `CONTACT_ALREADY_EXISTS` with `existingContact.id` when it could be determined, even when the caller can't access that contact. The skill checks `list_contacts` by exact email first anyway, so the user hears about a duplicate before any write is attempted.
- **`TOOL_ERROR` may have created the contact.** Call `list_contacts` by exact email before any retry.
- It does not add the contact to any event. That is `create_invitee`, in `event-attendee-management`.
- **No custom fields.** The tool takes standard fields only. Custom field answers go in a follow-up `update_contact` (Pattern C2 chain).
- Sensitive data (date of birth, government IDs) is not accepted.

**Errors:** `CONTACT_ALREADY_EXISTS`, `VALIDATION_FAILED` (missing required field, bad email, over-length value, field not in the allowlist), `PERMISSION_DENIED`, `TOOL_ERROR`.

**Returns:** `contact.id`.

## `update_contact`

**Use for:** standard-field and custom-field edits on one contact (Pattern C3).

**Key inputs:** `contact = { id }`, plus `standardFields` (only the fields that change), `customFields[]` (`{ id, value[] }`), or both.

**Behavior to design around:**

- **Partial update.** Omitted fields don't change. To clear a standard field send `null`; `email`, `firstName` and `lastName` can't be cleared. A `customFields` entry replaces the whole answer; `value: []` clears it.
- **Custom field values (observed).** `value` is an array of strings. Choice fields take the choice text, not the id. Date/time fields take ISO 8601 with a UTC offset; anything else fails. Comment-box fields drop line breaks. An invalid value fails cleanly and the stored value is kept; the message names the bad value.
- **Response has names, not values.** `updated` lists the field names and custom field ids written. Read the contact back with `list_contacts` to confirm the values (Verify rule).
- **Lookup first.** The tool takes `contact.id` only; it does not find contacts by name or email.
- **No undo, no concurrency check.** Overwritten values can't be recovered, the change applies in every event, and the last write wins. The preview must show old and new values.
- **Partial saves.** When both sections are sent and the custom-field write fails, the standard fields stay saved and the message says so. Report from the `updated` list.
- **`CONFLICT`** means the new email belongs to another contact. Re-read with `list_contacts` and tell the user. Don't retry with the same values.
- **`CONTACT_NOT_FOUND`** also covers a contact that was merged into another one (merged-away contacts are deleted).
- Accepts an event snapshot contact id. This skill never targets one on purpose.

**Returns:** `contact.id` and `updated { standardFields[] names, customFields[] ids }`.

## `delete_contact`

**Use for:** deleting one address-book contact (Pattern C4). **Destructive.**

**Key inputs:** `contact = { id }`. The tool also has a search mode (`firstName`, `lastName`, `email`, `match`) that returns `CONFIRMATION_REQUIRED`, `MULTIPLE_MATCHES`, `TOO_MANY_MATCHES` or `NO_MATCHES` and never deletes. **This skill does not use the search mode.** It resolves with `list_contacts`, previews, and calls with `contact.id` only, so there is one gate, the skill's.

**Behavior to design around:**

- **What it removes.** The contact leaves the address book; its contact group memberships and opt-ins are cleared, so the email can be reused.
- **What it keeps.** The contact's registrations and attendee records in events are kept. Removing someone from an event is `delete_attendee`, in `event-attendee-management`.
- **Reversibility.** The spec says a deleted contact can be restored later, for example when the person registers for an event again, and tells agents not to call the delete permanent. No public tool restores one. The skill says "can't be undone from here" and nothing more either way.
- **Snapshot copies** return `NOT_DELETABLE`.
- **Permissions.** `PERMISSION_DENIED` covers both a token without delete access and a contact the caller can't see (every group it belongs to is hidden). A user who sees only some groups also gets `PERMISSION_DENIED`, not `ALREADY_DELETED`, for a contact that is already deleted.
- **`TOOL_ERROR` may have deleted it.** Re-check with `list_contacts` by id before any retry; a `PERMISSION_DENIED` on the retry can mean the first call succeeded.
- Idempotent: a second delete of the same id returns `ALREADY_DELETED`.

**Returns:** `state` (`DELETED`, `ALREADY_DELETED`, `FAILED`, or a search state), `contact { id, firstName, lastName, email }` on `DELETED`, `errorCode` on `FAILED` (`CONTACT_NOT_FOUND`, `PERMISSION_DENIED`, `VALIDATION_FAILED`, `NOT_DELETABLE`, `TOOL_ERROR`), `message`.

## `merge_contacts`

**Use for:** merging duplicate address-book contacts into one main contact (Pattern C5). **Destructive, not idempotent.**

**Key inputs:** `contact = { id }` (the main), `secondaryContacts[]` (1 or 2 ids; **this skill sends exactly 1**), optional `standardFieldSources[] { field, contact: { id } }` and `customFieldSources[] { customField: { id }, contact: { id } }`.

**Behavior to design around:**

- **Value rule.** The merged contact keeps the main contact's value for every field; where the main has none, a secondary's value fills in. To keep a secondary's value where the main has one, name the field and that contact in `standardFieldSources` (or `customFieldSources`). A named contact must be in the call and must have a value for that field, or the call returns `VALIDATION_FAILED` and nothing is merged.
- **Choosable fields.** The 27 standard fields in the `field` enum, including `gender`, `sourceId`, `contactType`, `homeAddress` and `workAddress` (each address as a whole), and `primaryAddressType` (chosen on its own; taking an address does not take its type). This skill chooses only fields `list_contacts` shows the user.
- **Sensitive values** (date of birth, passport) follow the same main-wins rule and are never shown.
- **`FIELD_CONFLICT`** happens only when the main lacks a value and two secondaries both have one. With one secondary it can't occur.
- **What moves.** Event registrations, survey responses and contact group memberships move to the merged contact. Where several of the records were invited to the same event, the registration with a response is kept. `EVENT_CONFLICT` and `SURVEY_CONFLICT`: more than one has responded, or none has and the main isn't one of them; the tool won't choose, and the merge has to be done in Cvent.
- **New id.** `MERGED` returns the merged contact with a **new `contact.id`**; the ids passed in stop working. `customFields` is always included in that response.
- **`CONTACT_ALREADY_EXISTS`.** The merged record would match a third contact under the account's duplicate rule. `existingContact.id` is returned when known, even when the caller can't access it.
- **`NOT_MERGEABLE`.** A snapshot copy is involved, no record has an email, or more than one has an active membership.
- **`CONTACT_NOT_FOUND`.** An id is unknown or already deleted. A repeat of a merge that already succeeded returns this, because the merged-away record is deleted; find the merged contact by its email.
- **`TOOL_ERROR` or a timeout may have merged.** Call `list_contacts` by id for every id passed in; ids no longer returned were merged.
- Requires that at least one record has an email, and that none is deleted.

**Returns:** `state` (`MERGED` or `FAILED`), `contact` (the merged record, `list_contacts` shape, with `customFields`), `existingContact.id` on `CONTACT_ALREADY_EXISTS`, `errorCode`, `message`, `errorDetails[]` (for `FIELD_CONFLICT`, `field` names the sources argument to add to).

🛠️ Generated by AI - edited and modified by a human
