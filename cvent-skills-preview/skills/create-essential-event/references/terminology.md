# Terminology

Cvent-specific terms used in this skill. Read if a term's meaning is unclear
during execution.

---

## Tools

**list_custom_fields** — Universal Custom Fields Service. Takes `category:
"Event"`, optional `ids`, `limit` (default 200), or a `cursor` alone for the
next page. Returns `data` as a list of custom field definitions and
`nextCursor` when more exist. Each field has `id`, `name`, `code`, `type`,
`required`, `active`, `order`, `helpText`, `details`, `pageVisibility`. Not
filtered to Essentials; the skill filters on `pageVisibility`. Scope:
`event/custom-fields:read`. Errors: `VALIDATION_FAILED`, `PERMISSION_DENIED`,
`TOOL_ERROR`.

**list_templates** — Stateless. Takes `eventType`, `category` (one per call),
and optional `customFieldAnswers`. Returns `templates` as a list of `{id,
name}`. No draft handle. Pass the answers saved on the draft. Call before the
first save to resolve template names the user gave upfront. Scope:
`event/essentials:read`.

**save_event_draft** — Creates or updates a draft. Without `draftId`: creates,
requires `draftEventType`. With `draftId`: updates. Accepts `event`, `customFieldAnswers`, and
`templateSelections` in one call. Returns an Event Draft Response. Scope:
`event/essentials:write`.

**get_event_draft** — Reads a draft. Takes `draftId`. Returns an Event Draft
Response with findings computed fresh on each call. Used for the summary and
for polling after finalize. Scope: `event/essentials:read`.

**finalize_event_draft** — Starts event creation. Takes `draftId` only.
Safe to retry: a draft already PUBLISHING or CREATED returns its current state.
Returns an Event Draft Response with `status: PUBLISHING` on
acceptance, or findings if the draft isn't READY. Scope:
`event/essentials:write`.

**mcp__Cvent__event_details** — Reads an existing event by id. Takes `ids`. Used
once after creation, with `created.event.id`, to read `_links.summary.href`, which
is the website link. The `_links` object also carries invitation, agenda, and
registration links. Not part of the draft flow.

**places_search** — Google Places lookup. Used only to resolve a named venue
into address fields and a timezone. Results are Google data: fill fields from
them and show the address as plain text. Never show ratings, reviews, or hours.

**list_event_templates** — Not used by this skill. It lists templates for an
event that already exists and takes an event id, not a draft id.

---

## Event Draft Response

The shape every draft tool returns. Fields: `draftId`, `status`,
`draftEventType`, `event`, `customFieldAnswers`, `templateSelections`,
`validation`, and `created` (only when status is CREATED). It never carries
custom field definitions or template options.

---

## Identifiers

**draftId** — UUID for the draft. The only handle the draft tools accept.
Never shown to the user. Distinct from `created.event.id`.

**created.event.id** — UUID of the real Cvent event. Present only when status
is CREATED. Passed to `mcp__Cvent__event_details` to get the website link.

**created.event.url** — Link to the event summary in Cvent. Present only when
status is CREATED. This is the manage link. The skill shows it exactly as
returned and never builds a link of its own.

---

## Draft status

| Status | Meaning |
|---|---|
| DRAFT | At least one ERROR or INCOMPLETE finding remains |
| READY | No ERROR or INCOMPLETE findings. Finalize is allowed |
| PUBLISHING | Finalize accepted. Creation running asynchronously |
| CREATED | The event exists. `created.event.id` and `url` are populated |
| FAILED | Terminal. Draft is readable but can't be saved or finalized. Start a new draft |

---

## Validation findings

Each has `code`, `path`, `message`, `severity`. Branch on `code`, not on
`message` wording. Unknown codes: handle by severity.

| Code | Severity | Path | Meaning |
|---|---|---|---|
| EVENT_FIELD_REQUIRED | INCOMPLETE | `event.<field>` | Title or timezone missing |
| EVENT_FIELD_INVALID | ERROR | `event.<field>` | End before start, unknown country or state code |
| CUSTOM_FIELD_REQUIRED | INCOMPLETE | `customFieldAnswers.<fieldId>` | Required field has no answer |
| CUSTOM_FIELD_ANSWER_INVALID | ERROR | `customFieldAnswers.<fieldId>` | Answer isn't one of the field's choices |
| TEMPLATE_SELECTION_REQUIRED | INCOMPLETE | `templateSelections` or `templateSelections.<CATEGORY>` | One or more categories need a choice. The path names the category when present. The first save may return a bare path |
| TEMPLATE_SELECTION_INVALID | ERROR | `templateSelections` or `templateSelections.<CATEGORY>` | A stored selection no longer fits the current answers |
| DRAFT_NOT_EDITABLE | ERROR | none | Draft is FAILED |
| TIMEZONE_INVALID | ERROR | `event.timezone` | The value is not an IANA timezone name. Abbreviations like SGT are rejected |
| EVENT_DATES_IN_PAST | WARNING | `event.startDate` | The start date has passed. The server moves the dates and suggests a new one. Ask the user instead |
| TEMPLATE_AUTO_SELECTED | WARNING | `templateSelections` | Names the categories the server filled in because they had one option |
| TIMEZONE_DEFAULT_APPLIED | WARNING | `event.timezone` | No timezone was sent. The server will use the planner's profile timezone at execution and does not say which. The skill always sends one, so this should not appear |

**Severities**
- ERROR: input is invalid. Save rejected in full. Draft unchanged.
- WARNING: advisory, reports a change the server made. Save persisted.
- INCOMPLETE: nothing wrong, but an input is still needed. Save persisted.

Template findings are withheld until no required custom field is unanswered.
`message` carries the human readable label. Use it when talking to the user.

---

## Custom Event Fields

Account level fields configured by Program Administrators. Capture
organization-specific data such as region, cost center, campaign ID, business
unit. Definitions come from `list_custom_fields`. Answers are saved on the
draft via `save_event_draft`.

**pageVisibility** — Object on each field definition. `essentialEventCreationForm`
true means the field appears when creating an Essentials event. The skill uses
this to filter. The API does not.

**choices** — `details.choices` on choice fields. Each has `id` and `text`.
Show `text`. Send `text` in `customFieldAnswers`.

Answers are lists of strings. One element for single-answer fields. One or more
for multi-choice. Saving merges per field: mentioned fields are replaced,
unmentioned fields are unchanged, an empty list clears the answer.

---

## Templates

Pre-configured settings applied to enforce brand and compliance. Options depend
on custom field answers. Configured by Program Administrators.

**Categories:** BRANDING, WEBSITE, REGISTRATION, SURVEY, DATA_PRIVACY,
EMAIL_SETTINGS. "Theme" in the Cvent UI is BRANDING at the backend.

**Display names.** Users see the display name, never the backend name.

| Backend category | Display name |
|---|---|
| BRANDING | Theme |
| WEBSITE | Website |
| EMAIL_SETTINGS | Email template |
| SURVEY | Survey |
| REGISTRATION | Registration |
| DATA_PRIVACY | Data privacy |

---

## Language and locale

Not accepted on the public contract. Every event is created in English with the
United States locale. The skill shows both in the summary and never sends
either.

---

## Scopes

| Tool | Scope |
|---|---|
| list_custom_fields | `event/custom-fields:read` |
| list_templates, get_event_draft | `event/essentials:read` |
| save_event_draft, finalize_event_draft | `event/essentials:write` |

A client running this skill needs all three.

---

## Ownership

A `draftId` that doesn't exist, belongs to another account, or whose type the
caller's scopes don't cover returns 404. Never 403. Treat 404 during polling as
"draft no longer available."
