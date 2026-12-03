# Cvent MCP Tool Map

The Cvent MCP tools this skill wraps, and how to use them. This file covers tool behavior the skill must design around. Field limits and allowed values live in each tool's own definition; read them there. SKILL.md and the mode files set the call order, parameters and stop conditions. When this file and SKILL.md or a mode file seem to conflict, SKILL.md and the mode files win.

Tool names are bare. All tools come through one Cvent MCP connection, and its name depends on the install. Match each tool by name under any connector.

## Contents

- Tools by job
- Rules for every tool
- Paging
- Events and attendees: `find_events`, `event_details`, `find_attendees`, `attendee_details`
- Sessions: `list_sessions`, `create_session_registration`, `delete_session_registration`
- Registrations and invites: `create_invitee`, `update_attendee_registration`, `update_attendee`
- Contacts: `list_contacts`, `create_contact`, `update_contact`

## Tools by job

| Job | Read tools | Write tools |
| --- | --- | --- |
| Events and attendees | `find_events`, `event_details`, `find_attendees`, `attendee_details` | none |
| Sessions | `list_sessions` | `create_session_registration`, `delete_session_registration` |
| Registrations and invites | none | `create_invitee`, `update_attendee_registration` |
| Roles | `event_details` (event type), `attendee_details` (registered check), `list_sessions` | `update_attendee` |
| Contacts | `list_contacts` | `create_contact`, `update_contact` |

A write tool may be missing from the user's Cvent connection. The tool availability rule in `references/writes.md` handles that.

## Rules for every tool

- **Never send `userIntent`.** Some schemas list it as optional. The platform adds it.
- **PII.** `attendee_details` and `list_contacts` return phones and addresses. Output only the fields the user asked for or the preview needs.
- **Errors.** A tool error stops the flow. Report it in plain words. DO NOT retry unless the mode file's error rule for that tool says so. DO NOT change a payload's shape or ID format to get around an error, and DO NOT describe a schema that no tool result shows.

## Paging

- `find_events` and `find_attendees` return at most 100 results per response. When more exist, the response has `truncated: true`, `nextCursor`, or both. Treat either one as "more results exist". To get the next page, pass `nextCursor` back as `cursor`. If `truncated` is true and there is no `nextCursor`, no next page can be fetched; SKILL.md Step 2 handles this.
- `list_sessions` returns at most 100 sessions and a `truncated` flag. It has no cursor. When `truncated` is true, the list is not complete.
- `list_contacts` returns at most 10 contacts per page. When more exist, it returns `nextCursor`. Send the cursor alone; the first call's filters are bound to it. An expired cursor returns `VALIDATION_FAILED`.
- `event_details` and `attendee_details` take an ID list and return every ID asked for, or list it in `notFound`. They don't page.

## Events and attendees

### `find_events`

**Use for:** resolving an event name to an event ID.

**Key inputs:** `title` (case-insensitive substring match, 3–15 characters), plus status and date filters if the caller gave them. There is no event-ID input. When an ID is already known, SKILL.md skips Step 1.

**Behavior to design around:**

- With no filters, it returns active events oldest-modified first. It is not a "most recent events" call. Always pass `title` when you have a name.
- Slugs such as `acmecon26` are a compressed form of the real title ("Acme Con 2026"). Because `title` is a plain substring match, `acmecon` never matches a spaced title. SKILL.md Step 1 sets the three-call sequence (S1, S2, S3). NEVER make a fourth search call.
- More results than one response on a title search means more events match. SKILL.md treats this as a candidate list and asks for a longer name. It does not page.

**Returns:** `id`, `title`, `status`, `startDate` (optional) and `location` `{ city, venueName }` per event.

### `event_details`

**Use for:** the event timezone before a time-based session search (`references/writes.md` Step P3-4), and the event `type` before a role is mapped (`references/roles.md` Step P5-3). The skill doesn't call it to check an event ID; Step 2 catches an ID that doesn't exist.

**Behavior to design around:**

- Unmatched IDs land in `notFound`, not an error. A malformed ID fails the whole call.
- `type` holds the event category and the product tier in one enum. Essentials events return `CventEssentials`, and Cvent Webinar events return `CventWebinar`. Standard events return their category, such as `Conference`, `Meeting`, `OtherGeneral` or `Webinar`. `Webinar` is a Standard category, not the Cvent Webinar product.

### `find_attendees`

**Use for:** resolving attendees in an event that is already resolved.

**Key inputs:** `event` is a **nested object**, `{ id: <event ID> }`, not a flat `event.id` key. It is **required** on every call, including cursor calls. The tool has no path that searches across events, which is the guardrail this skill enforces. Pass only the filters the user or caller gives.

**Behavior to design around:**

- Returns a slim record per attendee: `id`, `event.id` and `contact` (firstName, lastName, email, company). Enough for the identifier map and the company grouping, not enough for a preview.
- Paging: pass `nextCursor` back as `cursor` together with `event = { id }` and no other filters. A cursor-only call is rejected because `event` is required. The page limit is set once in SKILL.md Step 2; it is a tuning setting, not a tool limit.
- `name` is a case-insensitive **starts-with** match on first OR last name. `name: "Bethany Cross"` does not find first name "Bethany" with last name "Cross".
- `registrationStatus` is an **array**, not one string.
- `registrationType` matches **by name**, not ID.
- `checkedIn` (boolean filter) means the attendee was marked as at the event. It is NOT in the slim record; read it from `attendee_details`. The wording that maps to it is in `references/direct-mode.md` Step P1-1.

#### Company matching

- **Match type:** `company` is a case-insensitive **starts-with** match. `company: "Summit"` returns every "Summit Ridge Technologies" attendee. A short value can return other companies with the same prefix, so every output uses the stored company string, not the value as given.
- **One string per call.** SKILL.md Step 2's company rule makes one call per company value. Never drop the `company` filter to filter companies yourself.
- **Near matches are common.** Stored strings often differ from what a user types by spacing or a legal suffix (for example "Terra Nova Foods" vs stored "TerraNova Foods"). A zero-result company filter is not proof that no such attendees exist. SKILL.md Step 2's diagnostic call and near-match rule handle this.

### `attendee_details`

**Use for:** the full record of 1–50 attendees already resolved: Pattern 1 enrichment, the Pattern 2 registration-edit context and the Pattern 5 registered check (SKILL.md Step 4).

**Behavior to design around:**

- Unmatched IDs land in `notFound`.
- Returns contact fields, registration status, registration type (name and ID), admission item, check-in status, notes, registration question answers and contact custom field answers.
- Fields with no value are often left out rather than returned as null. Treat `false` or a missing `checkedIn` as not checked in.
- Current values for a **contact** edit come from `list_contacts`, not from this tool. Contact data is account-wide, and `list_contacts` returns the `contact.id` that `update_contact` needs.

## Sessions

### `list_sessions`

**Use for:** finding a session ID in an event that is already resolved (Pattern 3).

**Key inputs:** `event = { id: <event ID> }` on every call. `references/writes.md` Step P3-4 picks one search filter (`title`, `location`, or `startAfter` / `startBefore`).

**Behavior to design around:**

- Session names in one event are often alike ("Keynote — Day 1", "Keynote — Day 2"). Expect several matches and list them; never pick the first.
- There is no cursor. When `truncated` is true, ask the user to narrow the search.
- Time filters are date-times. Build them in the event's timezone (from `event_details`), not UTC by default.

**Returns:** each session's `id`, `title`, start and end times, `location`, `status` and `openForRegistration`. It returns no capacity. Use the session `id`, not the title, in the write calls.

### Session write tools

`create_session_registration` and `delete_session_registration`:

- Take `{ session: { id }, attendee: { id } }`. Both IDs must be resolved and confirmed first. Never pass names.
- Need the event's registration path to allow registration changes. Without it, the call fails.
- Have no documented error code for a full session or an existing enrollment.
- Are eventually consistent. A read right after the write may not show the change.

**`create_session_registration`** (Pattern 3, add). Returns `accepted`. `accepted: true` means the request was accepted for processing. It does NOT mean the attendee is enrolled. Never report the attendee as enrolled from this response. Never retry an accepted request. Known rejection: Cvent rejects a session limited to other registration types. Report the error; don't retry and don't change the registration type.

**`delete_session_registration`** (Pattern 3, remove). Returns no `accepted` flag.

- Destructive. The attendee may lose a seat in a capacity-limited session and may not be able to register again.
- Admin only. Other planners and attendees get a permission error.
- Not for waitlist requests, "all sessions" requests or cancelling the whole registration (that is `update_attendee_registration`).
- Known rejection: an included session comes with the registration and can't be removed by itself. Report it; don't fall back to another write.

## Registrations and invites

### `create_invitee`

**Use for:** adding a person to an event's invitation list (Pattern 4). It never registers anyone.

**Key inputs:** `event = { id }`; `contact` as either `{ id }` or `{ email, firstName, lastName }` (when `id` is given, it wins); `invitationList = { id }` only when the user names a list, otherwise the event's default list is used.

**Behavior to design around:**

- With `email`, `firstName` and `lastName`, the tool resolves the contact by exact email, narrowed by name. One match: that contact is used as it is, and the names sent never change it. No match: a new contact is created with only email, firstName and lastName. Company, title and other fields are not saved.
- It takes no status, registration type, admission item, answers or email flag. Nothing this tool does can complete a registration or create a fee.
- Returns `attendee.id` (an attendee ID, not a contact ID), `contact { id, created }` and status `No Response`. `contact.created` says whether this call created the contact.

**Errors:**

| Error | What the skill does |
| --- | --- |
| `ATTENDEE_ALREADY_EXISTS` | Report it with `existingAttendee.id`. Don't retry. For a register request, use that ID for the registration step. |
| `CONTACT_AMBIGUOUS` | List the `errorDetails` candidates and ask which one. Retry with that `contact.id`. Never pick. |
| `TOOL_ERROR` | Say a contact may have been created. Retry only after the user says yes. |
| Any other error | Report it. Don't retry. |

Nothing is written on any error except `TOOL_ERROR`, which may leave a new contact.

### `update_attendee_registration`

**Use for:** registration edits on an existing attendee: status (including cancel and register), registration type, admission item, note, reference ID, visibility and registration question answers (Patterns 2 and 4).

**Key inputs:** `attendee = { id }`, `event = { id }` (must match the attendee's event), and `registration`, a partial update. Send all three as native JSON objects (Argument format, below).

**Argument format (every write tool).** Send every write argument as native JSON objects: objects and arrays are JSON values, and each ID is a plain string inside its object. This holds even when a tool's schema arrives with no properties. It applies to `update_attendee_registration`, `create_invitee`, `update_attendee` (`rolesToAdd`, `rolesToRemove`, `sessionIds`) and the session tools. The `{ id } | { name }` notation in `references/writes.md` describes the shape only. Arguments sent as text have returned `Cannot convert value to Uuid`. A register call looks like this:

```json
{
  "attendee": { "id": "3f2b9c1e-7a4d-4e8b-9f0a-1c2d3e4f5a6b" },
  "event": { "id": "8a7b6c5d-4e3f-4a1b-8c9d-0e1f2a3b4c5d" },
  "registration": {
    "status": "Accepted",
    "registrationType": { "name": "General Attendee" },
    "emailConfirmation": true
  }
}
```

**Behavior to design around:**

- **Registration type and admission item.** Each takes `{ id }` or `{ name }`. When one is left out where it is needed (for example `admissionItem` on a change to `Accepted`, `Cancelled`, `Pending Approval` or `Denied Approval`), Cvent uses the event's default. When the event has no default, nothing is written and the tool returns a list of the event's registration types or admission items to choose from. This works on both register and update.
- **Status the skill can't set.** `No Response` and `Waitlisted` can't be set.
- **Allowed status changes.** A disallowed change returns `INVALID_STATE_TRANSITION`. The skill checks the main case before the preview: `Cancelled` is allowed only from `Accepted` or `Pending Approval`.
- **Email.** `emailConfirmation` is off unless set, and a change with no status change never sends email. `true` on a change to `Accepted` sends the registration confirmation email. `true` on a change to `Cancelled` sends the cancellation email (verified on staging from Accepted and Pending Approval, on free and paid admission items, on Essentials and Flex events; a paid cancel also recorded the refund). Either email is sent only if it is active on the event: when it is inactive, `true` is silently ignored, the write still succeeds, and the response does not say so. This skill sends the user's choice on a register (`references/writes.md` Step P4-3) and on a cancel (`references/writes.md` Step P2-3), and leaves the field out of every other write.
- **Money effects.** `Accepted` may charge, a registration type change may reprice, and `Cancelled` may refund or add a fee. The preview must say so.
- **Direct writes.** A change to `Visited`, or one that leaves the attendee at `No Response`, `Visited`, `Declined`, `Cancelled` or `Waitlisted`, accepts only `status`, `note` and `referenceId`.
- **Result `state`:**
  - `COMPLETED`: the change is written.
  - `PROCESSING`: processing continues after the call returns. The attendee may still show the old values, and the first re-read can also omit fields such as `admissionItem`. Re-read with `attendee_details` up to twice (`references/writes.md`, Processing re-read rule) and don't report the change as done until a re-read shows it. On staging, cancels typically take about a minute to show; registers usually show on the first re-read.
  - `FAILED`: nothing was written. `errorCode` says why.
- **`CONFLICT`:** nothing was written. Re-read the attendee and show the user before any retry.
- **IDs.** The attendee's current registration type and admission item IDs come from `attendee_details`. For any other value, send the name the user gave, or leave the field out for the event default. Never guess an ID, and never pick from a returned list.

### `update_attendee`

**Use for:** adding and removing attendee roles (Pattern 5 in `references/roles.md`). Roles only. Contact edits go to `update_contact`, and registration edits go to `update_attendee_registration`.

**Key inputs:** `attendee = { id }`, `event = { id }` (must be the attendee's own event), and `rolesToAdd` and/or `rolesToRemove`. Each entry has `role`, optional `sessionIds` (1–10 session UUIDs) and, on adds, optional `oaPermissions`. Omit a list when it would be empty.

**Behavior to design around:**

- **Old schema.** Some connectors still show an older schema for this tool, with `contact` and `registration` objects and no `rolesToAdd`. Don't call it in that case (Step P5-1).
- **Roles.** `GLOBAL_MODERATOR`, `SESSION_MODERATOR`, `AUDIENCE_ENGAGEMENT_GLOBAL_MODERATOR`, `AUDIENCE_ENGAGEMENT_MODERATOR`, `SPEAKER_ROOM_MODERATOR`, `VIDEO_HOST_MODERATOR`, `OA_USER`. There is no speaker role. Exception: on Essentials events (`type` = `CventEssentials`), `SPEAKER_ROOM_MODERATOR` is shown as Speaker (`references/roles.md` Step P5-2).
- **Registered only.** Roles can only be assigned to registered attendees (status `Accepted`). See the Role rule in `references/roles.md`.
- **Team members.** No tool adds a team member as its own record. A team member is a registered attendee with a role.
- **Single-session events.** An event with one session may list its agenda entries as program items, not sessions. Every Essentials event (`type` = `CventEssentials`) has exactly one platform-created session. `references/roles.md` Step P5-5 sets how roles use it.
- **No current-roles read.** No read tool returns an attendee's roles. The response is the only source: `updated.roles` lists what was added and removed, and `current.roles` lists all roles after the write.
- **No-ops.** Adding a role already held, or removing one not held, changes nothing and is not an error.
- **`OA_USER` remove.** Removing it revokes every OnArrival permission. The old values are not kept; adding the role back needs each permission set again. Never send `oaPermissions` on a remove.
- **`oaPermissions`.** The schema marks it optional, but an `OA_USER` add with no `oaPermissions` has returned an empty result with no error. Always send it on an `OA_USER` add (`references/roles.md` Step P5-6). Only the fields sent are set. `READ_ONLY` is valid only for `OnArrivalAttendeeDetails` and `OnArrivalManageTeamMembers`.
- **Errors.** An unknown attendee ID returns `NOT_FOUND`. An event that isn't the attendee's own returns `VALIDATION_FAILED`, and nothing is written.

## Contacts

All 3 tools work on address-book contacts, not event registrations. **A contact is account-wide: one edit changes the contact in every event.** They accept and return only a standard-field allowlist; the fields this skill writes are listed in `references/writes.md` Step P2-3. Date of birth, SSN, passport and national ID are never accepted or returned.

### `list_contacts`

**Use for:** getting `contact.id` and the current values before `update_contact`, and checking whether a contact exists before `create_invitee`.

**Key inputs:** at least one filter; filters combine with AND.

- `email` with `match = 'exact'`. This is the skill's standard lookup. `match` defaults to `startsWith`, which can return other contacts.
- `contact = { id }`: direct lookup. Other filters are ignored. An unknown ID returns an empty list, not an error.
- `include = ['customFields']`: adds custom field answers `{ id, name, value[] }`. Send it when the request touches a custom field.

**Behavior to design around:**

- No free-text search. Custom fields and groups can't be filters.
- An exact email can still return 2 or more contacts when the account allows duplicate emails. List them and ask which one; never pick.

### `create_contact`

**Use for:** creating a contact with more than email and names, before `create_invitee` (Pattern 4, extra fields).

**Behavior to design around:**

- Email is the duplicate key. If the email exists, nothing is created and the tool returns `CONTACT_ALREADY_EXISTS` with `existingContact.id`. Use that ID; don't retry. If `existingContact` is missing, call `list_contacts` with the email and `match = 'exact'`.
- On `TOOL_ERROR`, call `list_contacts` with the email and `match = 'exact'` before any retry, because the contact may have been created.
- It doesn't add the contact to an event. That is `create_invitee`.

### `update_contact`

**Use for:** contact field edits: standard fields and contact custom fields (Pattern 2), and the Pattern 4 contact step when an existing contact's given fields differ.

**Key inputs:** `contact = { id }` (from `list_contacts`), plus `standardFields`, `customFields[]` (`{ id, value[] }`), or both in one call.

**Behavior to design around:**

- Partial update. Omitted fields don't change. Send only the fields the user confirmed.
- A `customFields` entry replaces that field's whole answer. `value: []` clears it.
- To clear a standard field, send `null`. `email`, `firstName` and `lastName` can't be cleared.
- **Can't be undone.** Overwritten values can't be recovered, and the change applies in every event.
- If both sections are sent and the custom-field write fails, the standard fields stay saved. Report which part was written from the `updated` list.
- **`CONFLICT`** means the new email belongs to another contact. Re-read with `list_contacts` and tell the user. Don't retry with the same values.

**Returns:** `contact.id` and `updated { standardFields[] names, customFields[] ids }`.

🛠️ Generated by AI - edited and modified by a human
