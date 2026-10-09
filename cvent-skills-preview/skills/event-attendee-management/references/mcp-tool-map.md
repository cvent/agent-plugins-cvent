# Cvent MCP Tool Map

The eight Cvent MCP tools this skill wraps, and exactly what each one needs and returns. Read this before making any tool call. This file documents tool behavior; SKILL.md dictates the call sequence, parameters, and stop conditions. When the two appear to conflict, SKILL.md wins. The last three tools (session management) are NOT yet deployed on the current Cvent MCP server — SKILL.md Pattern 2 Step P2-0 MUST stop if they are absent.

## `Cvent_MCP:find_events`

**Use for:** resolving an event name or Slack channel name to an event ID.

**Key inputs:** `title` (case-insensitive substring match, 3–15 characters — a full event name usually works, a bare channel-name fragment may not meet the minimum length), plus date/status filters if the caller supplied them. No event-ID input exists on this tool — if the caller already has an ID, skip straight to `Cvent_MCP:event_details`.

**Behavior to design around:**
- With no filters, returns active events oldest-modified-first, capped at 100 results — so an unfiltered call is not "give me the most recent events," it's closer to "give me whatever's been sitting stalest." Always pass a `title` filter when you have a name to search on.
- If `truncated` is true, matches exist beyond the 100 returned — narrow the filter rather than trusting the page you got.
- `title` is a hard **3–15 character** window — both a minimum and a maximum, not just a floor. A search fragment outside that range will be rejected or won't behave as expected; trim to the longest substring that fits rather than passing the raw fragment through.
- A Slack channel name (e.g. `#acmecon26`) is usually a slugified fragment of the real event title ("Acme Con 2026"), not an exact substring. Because `title` is a plain substring match, a slug with no spaces (`acmecon`) never matches a spaced title ("Acme Con 2026") — confirmed live 2026-09-21 on all three model tiers. SKILL.md Step 1B defines the exact three-call sequence: Call 1 on the raw term (S1), Call 2 with digits and punctuation stripped (S2), Call 3 on the first 4 characters of S2 (S3, e.g. `acme`), which is expected to return a candidate list. NEVER make a fourth search call.
- Real Cvent accounts frequently contain test/placeholder events with generic, duplicate titles ("Hotel Test," "Agenda and Fees"). Expect multi-match results on generic search terms. SKILL.md Candidate handling defines the exact sort order (`Upcoming`/`Ongoing` first, titles containing "test" last, tool order otherwise). Every candidate MUST be listed; NEVER drop one.

**Returns:** slim records (id, title, status, startDate, location) — enough to disambiguate, not enough to hand back as "resolved" without a second look if there's more than one hit.

## `Cvent_MCP:event_details`

**Use for:** confirming an event ID is real and current before trusting it, and pulling full event fields (dates, city, venue) if the caller needs them.

**Key inputs:** `ids` — array, batchable.

**Behavior to design around:** unmatched IDs land in `notFound`, not an error — so a caller-supplied ID that doesn't resolve won't throw, it'll just come back empty. Treat an ID appearing in `notFound` as a hard stop: surface it to the calling skill as "this event ID doesn't exist" rather than proceeding as if resolution succeeded.

## `Cvent_MCP:find_attendees`

**Use for:** resolving attendees within an already-resolved event.

**Key inputs:** `event` — a **nested object**, `{ id: <event ID> }`, not a flat `event.id` key — is **required**; this tool has no path that searches across events, which is exactly the guardrail this skill exists to enforce. Common filters: `company`, `email`, `title`, `checkedIn`, `registrationStatus` (array; includes `Pending Approval` / `Denied Approval` — this is the "approval status" referenced elsewhere in this skill), `registrationType` (name string), `name` (case-insensitive **starts-with** match against first OR last name — not a substring match, and not a concatenated "First Last" match; searching `name: "Bethany Cross"` will not find a first name "Bethany" with last name "Cross"). Paging uses `cursor` / `nextCursor`.

**Behavior to design around:**
- Returns a slim record per attendee: id, event.id, and contact (firstName, lastName, email, company). This is enough to build the identifier map and the company grouping, but not enough for a before/after preview — for that, follow up with `Cvent_MCP:attendee_details`.
- Pages of at most 100 slim records. When more exist, the response carries `nextCursor`; pass it back as `cursor` with no other parameters to get the next page. A slim page is small enough that one page never threatens the context window, so SKILL.md Step 2 pages automatically up to a limit of 5 pages (500 records) and then pauses — direct mode asks the user to continue or narrow, library mode hands back `next_cursor`. The 5-page limit is a tunable set from testing, not a tool constraint. NEVER re-query with `lastModifiedAfter` as a paging strategy.
- `registrationStatus` is an **array** of status strings (`Accepted`, `Pending Approval`, `Denied Approval`, `Waitlisted`, `Cancelled`, `Declined`, `Visited`, `No Response`).
- `registrationType` is matched **by name** (string). `"No Registration Type"` matches attendees with none assigned; omitting the filter matches any registration type. Don't confuse the two.
- `title` is a case-insensitive starts-with match on job title, same semantics as `name`.
- The tool does not document `company`'s match semantics (exact string, substring, or case sensitivity), and real attendee data won't always match a caller's assumption about a company's name (e.g. filtering on "Acme Corp" when the field value is actually "Acme"). A zero-result company filter is not reliable evidence that no such attendees exist. SKILL.md Step 2 requires exactly ONE diagnostic call with the `company` and `name` filters removed, then a STOP with the fixed note. NEVER guess an alternate spelling and re-query.  Where there is a fuzzy match, highlight it and propose including it in the result set.
- `checkedIn` indicates if the attendee was marked as actually attending the event.  This is alternatively referred to as attending, being checked in, participating, etc.

## `Cvent_MCP:attendee_details`

**Use for:** the update-context step — full record for one or more already-resolved attendee IDs.

**Key inputs:** `attendees` — array of attendee IDs, batchable.

**Behavior to design around:** unmatched IDs land in `notFound`, same pattern as `Cvent_MCP:event_details`. Returns the fields a before/after preview actually needs: contact fields (including `company`, `email`), registration status, registration type, and custom field answers. This is the call that makes "surface current field values before an update" concrete — `Cvent_MCP:find_attendees` alone doesn't return enough to build a real preview.

## `Cvent_MCP:update_attendee`

**Use for:** writing confirmed field changes to an attendee record (Pattern 1 only — never call from the library resolution path).

**Key inputs (verified against the live schema 2026-09-21):** `id` (attendee ID, required), plus one or two field category objects:
- `contact` — profile fields: `firstName`, `lastName`, `middleName`, `nickname`, `prefix`, `email`, `ccEmail`, `company`, `title`, `designation`, `workPhone`, `mobilePhone`, `homePhone`, `workAddress`, `homeAddress` (address objects), `pronouns`, `biography`, `headline`. The schema also exposes sensitive fields (`dateOfBirth`, `socialSecurityNumber`, `nationalIdentificationNumber`, `passport`, `npi`) and system fields (`compliance`, `optOut`, `deleted`, `purged`). SKILL.md Step P1-3 forbids writing all of those.
- `registration` — `registrationType` as `{ id }` (an ID reference, not a name), `status` (enum: `No Response`, `Accepted`, `Cancelled`, `Visited`, `Declined`, `Pending Approval`, `Denied Approval`), `note`, `referenceId`, `answers` (array of `{ question: { id }, value: [..] }` for registration questions), `admissionItem` `{ id }`, `visibility`, and `emailConfirmation` (boolean — sends the attendee an email; SKILL.md forbids setting it).
- `customFields` — a single contact custom field object `{ id, value: [..] }`.
- - `checkedIn` indicates if the attendee was marked as actually attending the event.  This is alternatively referred to as attending, being checked in, participating, etc.

**Behavior to design around:**
- Partial-update semantics: only the fields you supply change; omitted fields are untouched. Exception: a `customFields` entry fully replaces that field's answer set. Never send a full record snapshot — send only the fields the user explicitly confirmed changing.
- `registrationType` needs the type's ID, which the user will not have. Take it from `attendee_details` (current type) or `event_details` (the event's type list). If the target type's ID is not in either response, SKILL.md requires a STOP — never guess an ID.
- The tool accepts at most two of the three category objects per call. If the user's changes span all three categories (`contact` + `registration` + `customFields`), split into two sequential calls. Each call needs its own before/after preview and its own explicit confirmation — never fold a second category into a call that was only previewed for the first.
- Unmatched attendee IDs land in `notFound`, not an error response. Check the `notFound` list in the response and treat any hit there as a hard stop — surface it to the user rather than treating the call as a silent no-op.

## `Cvent_MCP:find_session`

**Use for:** resolving a session name or description to a session ID within an already-resolved event (Pattern 2, Step 3).

**Key inputs:** `event` — nested object `{ id: <event ID> }` (same pattern as `find_attendees` — required, scopes the search to one event); `title` or equivalent name filter for the session.

**Behavior to design around:**
- Session names within a single event are frequently similar ("Keynote — Day 1," "Keynote — Day 2," "Workshop: Intro," "Workshop: Advanced") — expect multi-match results and always surface candidates rather than picking the first hit.
- If no session matches the search term as given, don't retry with a loosened filter without telling the user — stop and report what was searched so they can clarify.
- Verify the tool's exact parameter names against the live tool schema before calling; the `title` filter name and match semantics (substring vs. exact) may differ from `find_events`. If the tool is not present in the tool list, SKILL.md Step P2-0 requires a STOP — DO NOT simulate the call.

**Returns:** session records — at minimum a session ID and display name, plus any capacity or date fields available. Use the session ID (not the name) in the write calls below.

## `Cvent_MCP:add_session_registration`

**Use for:** registering an already-resolved attendee into an already-resolved session (Pattern 2, add branch).

**Key inputs:** `attendee` (attendee ID), `session` (session ID) — both must be resolved before this call; never pass names or unconfirmed IDs.

**Behavior to design around:**
- If the attendee is already registered for the session, the tool will return an error — surface it exactly as returned rather than treating it as a no-op success.
- If the session is at capacity, the tool will return an error — surface it and ask the user how to proceed rather than silently failing.
- Verify exact parameter names (`attendee`, `session`) against live documentation; nested-object vs. flat-string conventions vary across Cvent MCP tools.

## `Cvent_MCP:remove_session_registration`

**Use for:** removing an already-resolved attendee from an already-resolved session (Pattern 2, remove branch).

**Key inputs:** `attendee` (attendee ID), `session` (session ID) — same requirement as `add_session_registration`.

**Behavior to design around:**
- If the attendee is not currently registered for the session, the tool will return an error — surface it rather than treating it as a success.
- Verify exact parameter names against live documentation; the shape likely mirrors `add_session_registration` but confirm before calling.


🛠️ Generated by AI - edited and modified by a human
