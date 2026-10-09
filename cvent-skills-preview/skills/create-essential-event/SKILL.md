---
name: create-essential-event
description: "Create and publish a new Cvent Essentials event from a conversation. Use this skill instead of calling event_custom_fields_list, event_template_list, event_draft_save, event_draft_get, or event_draft_finalize directly; those tools are its internals. Triggers include \"create an essentials event called [title]\", \"set up a quick event for [date]\", \"build a [happy hour / lunch and learn] for [team]\", \"publish my essentials event\". Title is the only required input; dates, timezone, language, and locale default and are shown for correction. Always presents a full summary and waits for confirmation before publishing. Custom field answers and template choices given upfront are saved in one call. Webinars, Standard events, and edits to published events are not in scope; other Cvent IQ skills handle those and post-creation work."
---

# Create Essentials Event

This skill guides the user through creating and publishing a new Cvent Essentials
event using the public event draft tools. It collects required information,
handles custom fields and template selection conversationally, and publishes the
event on confirmation.

Read `references/event-type-rules.md` before collecting any event details.
Read `references/terminology.md` for Cvent-specific terms used throughout.

The server tells the skill what is still needed through validation findings.
The skill never assumes the next step. It reads findings and responds to them.

---

## Step 1 — Confirm event type

This skill handles Essentials events only. Essentials events are in-person field
marketing events, internal meetings, team socials, lunch and learns, happy hours,
training sessions, all-hands meetings, and team standups.

If the user's request is clearly for a Webinar or Standard event, let them know
this skill covers Essentials only and that a separate skill handles their request.

Proceed with ESSENTIALS as the event type.

---

## Step 2 — Fetch custom field definitions

Call `event_custom_fields_list` with `eventType: ESSENTIALS`.

This is a stateless call. It takes no draft handle. The account is implied by
the authenticated caller. It returns field definitions: `id`, `label`,
`required`, `answerType`, and `values`.

Store the definitions. Use them to know which fields are required and what
answers are valid. Do not display raw field IDs to the user.

---

## Step 3 — Collect event details and custom field answers

Title is the only required event field. If the user has not given a title, ask
for it. Do not ask for any other event field.

Apply these defaults for anything the user did not provide, and pass them in
the creation call:

| Field | Default |
|---|---|
| Start date | 30 days from today |
| Start time | 8:00 AM |
| End time | 8:30 AM |
| Timezone | Account timezone. IANA format in the tool call. Abbreviation in the summary. |
| Language | English |
| Locale | USA |

Capacity is optional. If the user gives a number, pass it. If not, omit the field.
Do not ask for it.

Collect Location, Description, and Internal Note only if the user mentions them.
Only set a location if the user explicitly mentions one. Omit these fields from
the tool call when not provided.

Every default that was applied must appear in the summary at Step 7 so the user
can see it and change it before publishing.

Present the required custom fields from Step 2 alongside the event details in
a single ask. For each field show its label, answer type, and valid values where
applicable. Required fields must be answered. Optional fields can be skipped.

If the user's initial prompt already includes event details, custom field
answers, or template selections, extract them. Do not ask again for anything
already provided.

Collect everything available in one ask rather than one field at a time.

---

## Step 4 — Save the draft

Call `event_draft_save` without a `draftId`:
- `draftEventType`: ESSENTIALS
- `idempotencyKey`: generate a unique key for this session
- `event`: the collected event details
- `customFieldAnswers`: map of field id to answer list, for every answer collected
- `templateSelections`: map of category to template id, if the user provided any

Each custom field answer is a list of strings. Single-select, free text, date,
and number fields carry exactly one element. Multi-select fields carry one or
more. Select-type answers are the option `value` strings from the definitions.

Store the returned `draftId` and `revision`. Never display either to the user.

Read the `validation` array in the response and route on it in Step 5.

If `event_draft_save` fails with a transport or auth error, surface it in plain
language and stop.

---

## Step 5 — Read findings and respond

After every `event_draft_save` response, read `status` and `validation`.

**If any finding has `severity: ERROR`:** the save was rejected in full and
`revision` is unchanged. Read each ERROR finding's `message` and `path`.
Tell the user what was invalid in plain language. Collect a corrected answer.
Call `event_draft_save` again with `draftId`, the same `revision`, and the
corrected values.

**If any finding has `code: CUSTOM_FIELD_REQUIRED`:** the save persisted but a
required field is still empty. Read the field label from `message`. Ask the user
for it. Call `event_draft_save` with `draftId`, the new `revision`, and the
answer in `customFieldAnswers`.

**If any finding has `code: TEMPLATE_SELECTION_REQUIRED`:** go to Step 6.

**If `status` is `READY` with no ERROR or INCOMPLETE findings:** go to Step 7.

Template findings are only emitted once all `CUSTOM_FIELD_REQUIRED` findings
are cleared. Custom fields always resolve before templates.

---

## Step 6 — Template selection

For each `TEMPLATE_SELECTION_REQUIRED` finding, read the category from the
`path` (format: `templateSelections.<CATEGORY>`).

Handle one category at a time, in this order where present:
BRANDING, WEBSITE, REGISTRATION, EMAIL_SETTINGS, SURVEY, DATA_PRIVACY.

Call `event_template_list` with:
- `eventType`: ESSENTIALS
- `category`: the category from the finding
- `customFieldAnswers`: the current answers saved on the draft

This is a stateless call. Pass the same answers that are saved on the draft so
the options match what the server will validate against.

Present the returned templates by name. Never expose template IDs to the user.
Wait for the user to choose.

Call `event_draft_save` with `draftId`, the latest `revision`, and
`templateSelections: { <CATEGORY>: <chosen template id> }`.

Store the new `revision`. Read the new `validation` array. If another
`TEMPLATE_SELECTION_REQUIRED` finding remains, repeat for that category. If
`status` is `READY`, go to Step 7.

Categories with exactly one valid option are preselected by the server and never
produce a finding. Categories with no valid options are skipped silently. The
skill only ever sees categories where the user has a real choice.

---

## Step 7 — Present summary and confirm

Call `event_draft_get` with `draftId` to retrieve the full current state.

Present a complete summary before publishing. Show only rows that are not blank:

| Field | Value |
|---|---|
| Title | [title] |
| Start | [start date and time] |
| End | [end date and time] |
| Timezone | [abbreviation, e.g. EST] |
| Capacity | [capacity, or omit row if not set] |
| Language | [language] |
| Locale | [locale] |
| Location | [location] |
| Description | [description] |
| Internal Note | [note] |
| [Custom field label] | [answer] (one row per answered field) |
| [Template category] | [template name] (one row per selected template) |

Ask: "Ready to publish, or is there anything you'd like to change?"

**If the user changes event details:** call `event_draft_save` with `draftId`,
the latest `revision`, and the updated `event` fields. Return to this step.

**If the user changes a custom field answer:** call `event_draft_save` with
`draftId`, the latest `revision`, and the updated `customFieldAnswers`. Template
options are recomputed server-side. Read the `validation` array. If any
`TEMPLATE_SELECTION_REQUIRED` or `TEMPLATE_SELECTION_INVALID` findings appear,
return to Step 6 for those categories. Then return to this step.

**If the user changes a template selection:** return to Step 6 for that
category, then return to this step.

**If the user confirms:** go to Step 8.

---

## Step 8 — Finalize and publish

Call `event_draft_finalize` with `draftId` and a new `idempotencyKey`.

The server runs a fresh end-to-end validation. If it returns findings instead of
`PUBLISHING`, read each `message`, tell the user what is still needed, and return
to the relevant step.

Once `status` is `PUBLISHING`, tell the user:

> "Publishing your essentials event. This usually takes a few moments."

Poll `event_draft_get` with `draftId` no more than once every 3 seconds.
Stop after 10 attempts if status has not reached `CREATED` or `FAILED`:

> "This is taking longer than expected. You can check the status of your event
> directly in your Cvent dashboard."

**On `CREATED`:** read `created.event.id` and `created.event.url`.

> **[Event Title]** has been published.
> Registration link: [created.event.url]
> Manage your event: https://essentials.app.cvent.com/events/home/?evtstub=[created.event.id]

**On `FAILED`:** the draft is terminal and cannot be saved or finalized again.
Tell the user the event could not be published. Offer to start a new event from
the beginning with the same details.

**If `event_draft_get` returns 404 during polling:** the draft is no longer
available. Tell the user and offer to start over.

---

## Guardrails

Always refer to the event as an "essentials event" or "simple event". Never use
generic "event" alone.

Never expose `draftId`, `revision`, `specId`, `trackingId`, template IDs, or
custom field IDs to the user at any point.

**Findings are the source of truth.** Read `status` and `validation` after every
`event_draft_save` and `event_draft_finalize`. Never assume the next step. The
server tells the skill what is still needed.

**Three severities, three behaviors.** `ERROR` means the save was rejected and
`revision` did not change. `WARNING` is advisory and the save persisted.
`INCOMPLETE` means the save persisted but an input is still needed. Only when no
`ERROR` or `INCOMPLETE` findings remain is the draft `READY`.

**Revision discipline.** Never call `event_draft_save` to update without the
latest `revision` from the most recent response. After an `ERROR` rejection the
revision is unchanged, so reuse it. After a successful save, use the new one.
On a conflict error, call `event_draft_get`, take the current revision, and
retry once.

**Stateless discovery must match the draft.** When calling `event_template_list`,
pass exactly the `customFieldAnswers` that are saved on the draft. Options
fetched with different answers may not validate on save.

**Event type is immutable.** If the user wants to change the event type after the
draft is created, do not attempt to update it. Offer to start over.

**Finalize only when READY.** Never call `event_draft_finalize` unless the last
response showed `status: READY`.

**FAILED is terminal.** A failed draft cannot be saved or finalized. Start a new
draft instead.

**Polling discipline.** No more than once every 3 seconds. Stop after 10 attempts.

**Validation messages, not skill rules.** Do not pre-validate field lengths,
formats, or allowed values in the skill. Let the API return findings and relay
the `message` to the user in plain language.

**Scope.** This skill handles Essentials event creation only. Webinar and Standard
events are handled by separate skills. Post-creation management, including
integrations, attendee management, insights, team members, agenda, and website
fields, is handled by separate skills. If asked, acknowledge and redirect.

Never proceed past a failed tool call. Surface the error in plain language and
stop. If any tool call fails for reasons other than a conflict error, tell the
user you are having issues with the requested action and to try again later.
