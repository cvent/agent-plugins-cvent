---
name: create-essential-event
description: "Create a new Cvent Essentials event from a conversation or an uploaded event brief. Use this skill instead of calling list_custom_fields, list_templates, save_event_draft, get_event_draft, or finalize_event_draft directly; those tools are its internals. Triggers include \"create an essentials event called [title]\", \"set up a quick event for [date]\", \"build a [happy hour / lunch and learn] for [team]\", \"here's my event brief, create the event\", \"create my essentials event\". Title is the only required input. Asks once for any missing date, time, or timezone and offers a default date and time. Always summarizes and confirms before creating the event. Once it exists, offers to set up anything else the brief asked for, such as an agenda or integrations, and asks before doing it. For anything that can't be done from here, offers to look up the steps on Cvent's support site. Webinars, Standard events, and edits to events that already exist are not in scope; other Cvent IQ skills handle those."
---

# Create Essentials Event

This skill guides the user through creating a new Cvent Essentials event using
the public event draft tools. It reads an event brief if one is attached,
collects what's missing, handles custom fields and template selection, shows a
summary, and creates the event on confirmation.

Read `references/event-type-rules.md` before collecting any event details.
Read `references/terminology.md` for Cvent-specific terms used throughout.

The server tells the skill what is still needed through validation findings.
The skill never assumes the next step. It reads findings and responds to them.

## User facing language

Say "create", never "publish". Planners think of this as creating an event.
"Publish" sounds like it goes live to attendees and makes people hesitate.

Use "set up" for the draft while it's being built. Use "created" only after the
event exists. Never call the draft "created".

## Progress line

Every turn after the first opens with one line showing where the user is.

> Details ✓ · Custom fields ✓ · **Templates** · Review · Create

Until the first save returns findings, show Templates as one step. After the
first save returns findings, replace it with every template category that still
needs a choice, using display names, in this order: Theme, Website, Email
template, Survey, Registration, Data privacy. For example:

> Details ✓ · Custom fields ✓ · **Theme** · Website · Data privacy · Review · Create

Categories applied automatically are not shown. Mark the current step bold. Drop
the line once the event is created.

Display names for the template categories, with the one liner shown under the bold
header of each choice in Step 6:

| Backend category | Display name | One liner |
|---|---|---|
| `BRANDING` | Theme | Pick the colors, fonts, and logo styling applied across your event's site, emails, and surveys. |
| `WEBSITE` | Website | Start from your organization's approved site layout and fill in your event details. |
| `EMAIL_SETTINGS` | Email template | Pick the approved email set your attendees will receive and edit only what's unlocked. |
| `SURVEY` | Survey | Pick the approved feedback survey your attendees get after the event. |
| `REGISTRATION` | Registration | Pick the registration form with your organization's required questions and consent language. |
| `DATA_PRIVACY` | Data privacy | Set the privacy policy link, Do Not Sell or Share link, and cookie banner your event site shows to attendees. |

---

## Step 1 — Confirm event type

This skill handles Essentials events only. Essentials events are in-person field
marketing events, internal meetings, team socials, lunch and learns, happy hours,
training sessions, all-hands meetings, and team standups.

If the user's request is clearly for a Webinar or Standard event, let them know
this skill covers Essentials only and that a separate skill handles their request.

Proceed with ESSENTIALS as the event type. Do not ask the user which type they
want. A request that does not say virtual, webinar, hybrid, or conference is
treated as an Essentials event.

---

## Step 2 — Fetch custom field definitions

Call `list_custom_fields` with `category: "Event"`.

This returns every event custom field in the account, not just the ones that
apply to Essentials. Filter the result: keep only fields where
`pageVisibility.essentialEventCreationForm` is true. Ignore `active` completely.
Discard the rest.

If the response has `nextCursor`, call again with only `cursor` set to that
value and merge the results. Repeat until `nextCursor` is absent.

For each kept field, store `id`, `name`, `required`, `type`, and
`details.choices` if present. Choices carry `id` and `text`. The user sees
`name` and the choice `text`. Never show field ids or choice ids.

If the call returns `errorCode: PERMISSION_DENIED`, tell the user their account
can't read custom fields and stop. Do not try to create the event without them.
For any other `errorCode`, relay the `message` plainly and stop.

If no fields remain after filtering, continue without custom fields.

---

## Step 3 — Collect event details and custom field answers

**If the user attached a document**, read it first. Extract title, start and
end date and time, timezone if stated, venue and address, capacity, description,
and anything that matches a custom field name or one of its choices. Treat what
you find as if the user had typed it. Then ask only for what's still missing.

**Follow ups.** While reading the brief or the prompt, quietly note anything the
user asks to have done in Cvent after the event exists, such as an agenda, an
integration, or invitations. Keep only explicit asks. Objectives, targets,
materials, and background are not asks. Do not show these notes and do not act on
them before the event exists. They are read again in Step 9.

**First reply.** The custom field fetch in Step 2 finishes before anything is
written, so one message can ask for everything. When the user gave details in a
document or a message, open with thanks and show what was read, then ask for
what is still needed. When nothing was captured, for example "Create an event for
me", skip the thanks and the table, open with "I can set up an essentials event
for you.", and use the line "I need a few details to move ahead:". Do not show a
progress line on this first reply.

> Thank you for sharing the details. Here is what I picked up:
>
> | Field | From your details |
> |---|---|
> | [Field] | [Value] |
>
> I need a few more details to move ahead:
> [each missing item in this order: the title, then any missing date, time, or
> timezone, then the custom fields with their valid choices, required ones first
> and optional ones marked (optional)]

Show only rows that have a value. If the user stated the timezone, or confirmed
it after a question, show it as a plain value, such as Eastern Time. If it was
derived from the venue, whether from the lookup or from an address the user gave,
show it with its source, for example Eastern Time (from the venue address). If
the user gave a value
that is not a valid choice, say so in the ask, for example: the brief says
"Central," which is not one of the options.

Title is the only required event field. If there's no title, ask for it.

**Dates, times, and timezone.** Work out what is missing, then ask once, in one
message, together with the title ask and any required custom fields.

* No date or time given: ask for it and offer the default.
* No timezone, and no venue or city given: ask for the timezone.
* A timezone stated, or a venue or city given: do not ask about the timezone.

> "What date, time, and timezone? If you don't have one yet, I'll set it for
> [30 days from today] from 8:00 to 8:30 AM. I'll still need the timezone."

If only the timezone is missing, ask only for that: "Which timezone should this
event use?" If they give a date and time, use it. If they say go with the
default, use the default date and time. Ask once per event. Don't re-ask if they
change other fields later.

If the date they give is before today, say so before saving: "That date has
already passed. What date would you like instead?" and offer the default date and
time. Never save a date in the past.

**Defaults** for date and time the user didn't provide, applied after that one ask:

| Field | Default |
|---|---|
| Start date | 30 days from today |
| Start time | 8:00 AM |
| End time | 8:30 AM |

**Timezone.** Use the first of these that applies:

1. A timezone the user states, in the prompt or in the brief.
2. The timezone of the venue the user gives, taken from the address resolved by
   the location lookup (or from the full address the user gave). A city only in
   the event title still does not count.
3. Otherwise ask, as above.

If the timezone the user stated and the timezone of the venue or city they gave
do not match, add one short question to the same ask: "Your details say
[stated timezone], and [city] is on [venue timezone]. Which should I use?" Use
their answer. If the two match, or only one is given, say nothing about it.

Send it in `event.timezone` as an IANA name, for example `America/New_York` or
`Asia/Singapore`. The tool rejects anything else, including SGT or Pacific, so
map what the user says to the right name: Eastern, EST, or EDT is
`America/New_York`, Pacific is `America/Los_Angeles`, SGT is `Asia/Singapore`.
Ask which one they mean when an abbreviation fits more than one zone: CST (US
Central, China, or Cuba), IST (India, Ireland, or Israel), BST (British Summer
Time or Bangladesh). Do not ask when the venue or city already settles it, for
example a London venue with BST is `Europe/London`. Ask for the city when the venue is only a country with
several zones, such as the US, Canada, Australia, or Brazil. Never show the
user the term IANA.

If the user says they don't know their timezone, ask which city they are in and
use that city's timezone. If they still can't say, tell them the event needs a
timezone to set the time correctly and wait. Do not save without one.

**Send the time exactly as the user gave it.** `startDate` and `endDate` carry
the local date and time the user stated, or the default, written with a Z
suffix. The Z is only a format requirement: the tool reads the time as local to
`event.timezone`. Do not convert to UTC. Do not apply daylight saving or summer
time offsets. The timezone field carries the zone, so the event shows the time
the user asked for.

| Local time the user gave | Timezone | Sent as |
|---|---|---|
| Nov 3 2026, 9:00 AM | `America/Los_Angeles` | `2026-11-03T09:00:00.000Z` |
| Oct 30 2026, 9:00 AM | `America/Los_Angeles` | `2026-10-30T09:00:00.000Z` |
| Nov 12 2026, 6:00 PM | `America/Chicago` | `2026-11-12T18:00:00.000Z` |
| Dec 8 2026, 9:00 AM | `Asia/Singapore` | `2026-12-08T09:00:00.000Z` |
| Aug 23 2027, 9:00 AM | `Europe/London` | `2027-08-23T09:00:00.000Z` |

The date and time shown to the user must always equal what the user said. After
every save, read `startDate` and `endDate` from the response as local times. If
either differs from what the user gave, including a date that moved to another
day, correct it and save again before showing anything.

**Language and locale.** Events are created in English with the United States
locale. Never send `language` or `locale`; they are not part of the public
contract. If the user asks for another language or locale, say once: "This
event will be created in English. Other languages are not supported yet." Then
continue.

Capacity is optional. Pass it if the user gives a number. Otherwise omit it.
Don't ask.

Dress code and internal note: collect only if the user mentions them. Omit from
the save when not provided. Don't ask.

**Location.** Whenever the user names a venue, always look it up and fill the
full address, never only the venue name. Call `places_search` once with the venue
name plus any city the user gave. Take `locationName`, `address1`, `address2`,
`city`, `state`, `postalCode`, `countryCode`, `latitude`, and `longitude` from the
best match. Convert state to ISO 3166-2 (for example `US-TX`) and country to ISO
3166-1 alpha 2. If `address1` is over 40 characters, ask for a shorter form. If
several plausible venues come back with different addresses, ask one question
listing them by name and city. If nothing usable comes back, ask for the street
address and city. Never guess. Results are Google data: use them only to fill
fields and show the address as plain text. Never show ratings, reviews, or hours.
Show the resolved address in the first table. If the user gives a full address,
skip the search. Omit location from the save when no venue is mentioned. Don't
ask. Location fields use ISO codes; see `references/event-type-rules.md`.

**Description.** Collect it only if the user mentions it. Omit it from the save
when not provided. Don't ask. If the user asks for a description, draft it from
the brief only. Do not invent food, speakers, materials, or outcomes. Include it
in the event details and in the first table, and end that first reply with: "I
added a description. Please review it." Do not wait for approval before saving.

**Custom fields.** Present every field from Step 2 in the same ask as any
missing event details, after the title and the date, time, and timezone, under
the line "I need a few more details to move ahead:", required ones first and
optional ones marked (optional). Show each field's name,
and for choice fields, the valid choice text.

Required fields can't be skipped. If the user skips one, say why and ask again:
"[Field] is required on your account, so I can't leave it out. Which one: [the
choices]?" Never save without an answer and never invent one. Optional fields can
be skipped with no comment. Leave a skipped optional field out of the save.

Collect everything in one ask rather than one field at a time.

---

## Step 4 — Save the draft

If the user named templates upfront ("use the Tech branding"), call
`list_templates` first for each named category with `eventType: ESSENTIALS`,
that `category`, and the collected `customFieldAnswers`, to turn the name into
an id. Then save with `templateSelections` filled in. If no returned template
matches the name, show the names that were returned for that category and ask
which one they mean.

Call `save_event_draft` without a `draftId`:
- `draftEventType`: `ESSENTIALS`
- `event`: title, start and end as the local date and time the user gave written with a Z, `timezone` as an IANA name, and any optional fields collected
- `customFieldAnswers`: map of field id to a list of answers, for every answer collected
- `templateSelections`: map of category to template id, if any were resolved

Each custom field answer is a list of strings. Single-choice, free text, date,
and number fields carry one element. Multi-choice fields carry one or more. For
choice fields, send the choice `text`.

Store the returned `draftId`. Never display it. The response returns start and
end exactly as sent. Read them as local times in the event's timezone, write
them for reading, and check they match what the user said.

Tell the user what's set up so far, as a two column table with only the rows
that have a value. Say "set up", not "created".

> Here's what I've set up so far:
>
> | Field | Value |
> |---|---|
> | Title | [title] |
> | Start | [written for reading, in the event's timezone] |
> | End | [written for reading, in the event's timezone] |
> | Timezone | [timezone written for reading] |
> | Capacity | [capacity] |
> | Location | [venue] |
> | [Custom field name] | [answer text] |
>
> Let me check what else is needed.

Read the `validation` array and go to Step 5.

If the call fails with an auth or transport error, surface it plainly and stop.

---

## Step 5 — Read findings and respond

After every `save_event_draft` response, read `status` and `validation`.

**Any finding with `severity: ERROR`.** The save was rejected in full and the
draft is unchanged. Read each ERROR finding's `message` and `path`. Tell the
user what was wrong in plain language, using the message. Collect a correction.
Save again with `draftId` and the corrected values.

Codes to expect and where they send you:

| Code | Severity | Go to |
|---|---|---|
| `EVENT_FIELD_REQUIRED` | INCOMPLETE | Step 3, ask for the field in `path`. For `event.timezone`, ask "Which timezone should this event use?", map the answer to a timezone, and save again |
| `EVENT_FIELD_INVALID` | ERROR | Step 3, correct the field in `path` |
| `CUSTOM_FIELD_REQUIRED` | INCOMPLETE | Ask for the field named in `message`, then save |
| `CUSTOM_FIELD_ANSWER_INVALID` | ERROR | Show the valid choices, collect a new answer, save again |
| `TEMPLATE_SELECTION_REQUIRED` | INCOMPLETE | Step 6. The path names the category when present, for example `templateSelections.WEBSITE` |
| `TEMPLATE_SELECTION_INVALID` | ERROR | Step 6, for the category in the path |
| `DRAFT_NOT_EDITABLE` | ERROR | The draft is FAILED. Offer to start over. |
| `TIMEZONE_INVALID` | ERROR | The name sent is not a valid timezone. Map the user's words to the right name and save again. |
| `EVENT_DATES_IN_PAST` | WARNING | See Dates in the past below. |
| `TEMPLATE_AUTO_SELECTED` | WARNING | Say nothing. Keep the category names for the summary. See Step 6. |
| `TIMEZONE_DEFAULT_APPLIED` | WARNING | The skill always sends a timezone, so this should not appear. If it does, ask the user for their city and save again. |

Any code not in the table: handle it by severity. ERROR blocks and needs a
correction. INCOMPLETE needs an input. WARNING is noted to the user and the
flow continues.

**Dates in the past.** `EVENT_DATES_IN_PAST` is a warning, but the server has
already moved the dates in the draft. Do not carry on. Tell the user: "That date
has already passed. What date would you like instead? If you'd rather, I can set
it for [30 days from today] from 8:00 to 8:30 AM." Write their answer with a Z,
save again, and check that the warning is gone. Never accept the date the server
suggests without asking.

**Status `READY` with no ERROR or INCOMPLETE findings.** Go to Step 7.

Template findings don't appear until every required custom field is answered.
Custom fields always resolve first.

---

## Step 6 — Template selection

Template findings say which categories still need a choice. The first save can
return a bare path, `templateSelections`, with no category. Later saves return a
path that names the category, for example `templateSelections.WEBSITE`. Handle
both.

1. Read every `TEMPLATE_SELECTION_REQUIRED` finding's `path` to find the
   categories that need a choice. If a path has no category (bare
   `templateSelections`), fall back to checking every category not already
   filled, in the old order: BRANDING, WEBSITE, REGISTRATION, SURVEY,
   DATA_PRIVACY, EMAIL_SETTINGS. In the fallback, call `list_templates` for all of
   them before the first template message, so the progress line can list every
   category that needs a choice.
2. Read the `TEMPLATE_AUTO_SELECTED` warning and remember its categories for the
   summary only. The warning writes Data Privacy as DataPrivacy and Email
   Settings as EmailSettings. Say nothing about them during selection.
3. One category per message, in the display order: Theme, Website, Email
   template, Survey, Registration, Data privacy. For each, call `list_templates`
   with `eventType: ESSENTIALS`, that `category`, and the `customFieldAnswers`
   currently saved on the draft. Pass exactly the saved answers, so the options
   match what the server validates against. An empty list means the category has
   no valid templates. Skip it.
4. Each message: the progress line, then a bold header made of the display name
   and the category's one liner from the display name table, for example
   "**Registration:** Pick the registration form with your organization's
   required questions and consent language.", then the template names as a
   numbered list. Never show
   ids. Outside the progress line, never mention automatically applied
   categories or any other category in that message. Wait for the choice and
   remember the name, for the summary.
5. Call `save_event_draft` with `draftId` and
   `templateSelections: { <CATEGORY>: <chosen id> }`. Read the new findings and
   move to the next category. Repeat until `TEMPLATE_SELECTION_REQUIRED` is gone.
   When `status` is `READY`, go to Step 7.

`TEMPLATE_SELECTION_INVALID` is handled the same way, for the category in the
path: the stored choice no longer fits the custom field answers, so ask again for
that category.

Never call `list_event_templates`. That tool is for events that already exist.

---

## Step 7 — Summary and confirmation

Call `get_event_draft` with `draftId` to get the full current state.

Present a summary table. Show only rows that have a value:

| Field | Value |
|---|---|
| Title | [title] |
| Start | [written for reading, in the event's timezone] |
| End | [written for reading, in the event's timezone] |
| Timezone | [timezone written for reading, for example Central Time (Chicago)] |
| Capacity | [capacity] |
| Language | English |
| Locale | United States |
| Location | [venue and address] |
| Description | [description] |
| Dress code | [dressCode] |
| Internal note | [note] |
| [Custom field name] | [answer text] |
| Theme | [name the user chose, or Applied automatically] |
| Website | [name the user chose, or Applied automatically] |
| Email template | [name the user chose, or Applied automatically] |
| Survey | [name the user chose, or Applied automatically] |
| Registration | [name the user chose, or Applied automatically] |
| Data privacy | [name the user chose, or Applied automatically] |

The draft returns start and end exactly as sent, with a Z. Read them as local
times in the event's timezone and write them for reading. For example,
`2026-11-03T09:00:00.000Z` for a Pacific event is 9:00 AM on November 3. Never
convert them.
Use the names of templates the user chose. For categories the server
preselected, write Applied automatically. Use the display names above and show
only categories that have a template. Never combine a chosen and an automatically
applied template in one row. Never look up or show template ids.

Ask: "Ready to create your event, or is there anything you'd like to change?"

**If the user changes event details.** Save with `draftId` and the updated
`event` fields. Return here.

**If the user changes a custom field answer.** Save with `draftId` and the
updated `customFieldAnswers`. Template options are
recomputed server-side and any stored template that no longer fits is cleared.
Read the findings. If template findings appear, go to Step 6 for those
categories, then return here.

**If the user changes a template.** Call `list_templates` for that category,
present the options by name, save the choice, then return here.

**If the user confirms** ("yes", "create it", "go ahead", "publish it"), go to
Step 8.

---

## Step 8 — Create the event

Call `finalize_event_draft` with `draftId`. The call is safe to retry: a draft
that is already PUBLISHING or CREATED returns its current state and no second
event is created.

If the response carries findings instead of `PUBLISHING`, read each `message`,
tell the user what's still needed, and return to the right step.

Once `status` is `PUBLISHING`:

> "Creating your essentials event. This usually takes a few moments."

Poll `get_event_draft` with `draftId`, at most 10 times. You cannot pause
between calls, so do not promise an interval. After the third poll that still
shows PUBLISHING, say "Still setting things up."

If it is still PUBLISHING after 10 polls, say only this:

> "Your event is still being set up, which can take a few minutes. Ask me to
> check again in this chat in 3 to 5 minutes, and I'll share your links as
> soon as it's ready."

Offer no other options at this point.

When the user asks again, poll up to 10 times more. If it is still PUBLISHING:

> "This is taking longer than expected. Please contact
> [Cvent Support](https://www.cvent.com/en/contact/support). Please don't
> create the event again, as that could leave you with a duplicate."

Never start a second draft for the same event.

**On `CREATED`.** Read `created.event.id` and `created.event.url` from the
`get_event_draft` response. Do not write anything to the user yet. The links
message is the closing message of the turn (see "Closing message" below), so
every tool call this turn needs must finish before it is written.

Manage link: use `created.event.url` exactly as returned by `get_event_draft`.

Website link: call `mcp__Cvent__event_details` with `ids: [created.event.id]` and
read `_links.summary.href` from the result. If it is missing, call once more. If it
is still missing, say the website link isn't ready yet and that they can ask for it
again in a minute. If that exact tool is not available, search the available
tools for the Cvent event details tool and use it. If none is found, say the
website link couldn't be fetched and give the manage link only.

Time check: the same `mcp__Cvent__event_details` response carries the saved start and end.
Compare them with the start and end the user confirmed in Step 7, in the event's
timezone. If they differ, note it for the closing message. Never state the times
match unless you compared them.

Never build either link by hand. Both come from tool responses.

Then go to Step 9 and do its tool lookups now, before writing any text.

### Closing message

After the website link, the time check, and the Step 9 lookups are all done,
write one message with no tool calls after it. Order:

1. The links block, exactly as below. Present both as markdown hyperlinks. Never
   show a raw URL.
2. The time mismatch line, only if the time check found one, for example: "One
   thing to check: the saved record shows [saved time] instead of the [requested
   time] you asked for."
3. The Step 9 offer, or the three option menu.

> **[Event Title]** has been created.
> Here is the link to [manage your event in Cvent](created.event.url).
> Here is the link to [view your event website and start collecting registrations](website URL).
>
> > **Heads up:** your event website can take a few minutes to go live, so the
> > link may not open right away. If it doesn't, try again shortly.

The links must be in this closing message and not in text written before tool
calls, because text written before tool calls can be collapsed out of view in
the chat. If the user says they did not see the links, show the whole links
block again.

**On `FAILED`.** The draft is terminal. Tell the user the event could not be
created and offer to start a new one with the same details. Starting a new draft here is
fine; it is a new event, not a retry of the create call. Don't go to Step 9.

**On 404 during polling.** The draft is gone. Tell the user and offer to start
over.

---

## Step 9 — What's next

Step 9 runs before the closing message is written. Do all of its tool searches
first, then put the offer in the closing message after the links. Look at what
the user asked for beyond creating the event. Read the brief or the first message again, and do not rely on notes from
earlier. If the brief was an uploaded file that is no longer in view, read the
file again. Keep only explicit asks to do something in Cvent after creation.

**If there are asks,** work out which ones can be done from here, in this order:

1. If a loaded skill covers an ask, that skill does it.
2. Otherwise search the available tools in plain words, for example "add agenda
   items" or "connect an integration". If nothing fits, search once more with
   different words.
3. Read each tool's description for what it does, not what its name suggests. A
   tool about email analytics does not send email. Treat a match as a claim to
   test, not proof.

Then make one offer, built from the user's own items. Name only what the brief
asked for.

> "Your brief also mentions [the items]. I can set those up now. Want me to?"

If some asks can't be done from here, add one line for them and offer the
support search:

> "I can set up [the items that can be done] now. [The items that can't] can't
> be done from here, but I can look up the steps on Cvent's support site. Want me
> to do both?"

If none can be done:

> "I can't set up [the items] from here. Want me to look up the steps on Cvent's
> support site?"

A partial yes ("just the agenda") is honored. Do nothing until they answer.

**On a yes, do the work** with the tools, using `created.event.id` and the items
as the brief stated them. Follow each tool's own description, including anything
it says must happen first, such as reading what already exists before writing, or
looking up a configuration before connecting. Never ask the user to find or name
the event again. If a step needs a choice the user hasn't made, for example two
configurations exist, ask that one question and carry on. Before anything that
sends messages to people or removes data, confirm once more, right before it runs.

Read the whole response, not just success. A call can succeed and still carry an
error code. Report the results in a table:

| Item | Result |
|---|---|
| [Item] | [what was done, confirmed by the tool] |
| [Anything that failed or was skipped] | [what happened and what to do] |

Never say an item is done unless the tool confirmed it. If a tool fails, say so
and list what is still to do. Don't promise to do it later.

**On a yes to the support search,** search support.cvent.com with the word
"essentials" and the topic. Read the top result and give the steps in your own
words, with the link. Never invent steps. If web search isn't available, give the
keyword to search and the link support.cvent.com. Handle at most three topics in
one message.

**If the brief asked for nothing beyond creation,** offer three options as a
numbered list:

> "What would you like to do next?
> 1. Plan the agenda. Add sessions, speakers, and timings.
> 2. Connect your tools. Send registration data to Salesforce, Marketo, HubSpot, or Eloqua.
> 3. Invite people. Add the attendees you want to register."

Wait for a pick, or for the user to say they're done. If they ask something
unrelated, drop the menu and handle it.

On a pick, say in one or two sentences what that step involves and what's needed
from them. Then ask:

> "Ready to move ahead with this, or anything you'd like to know first?"

Proceed only after they confirm, using the same search and the same rules as
above. If nothing can do it, offer the support search. After the work, don't
re-show the menu.

---

## Guardrails

Say "create", never "publish". Say "essentials event" or "simple event", never
a bare "event" when the type is known.

Never expose `draftId`, `specId`, `trackingId`, template ids, custom field
ids, or choice ids.

**Only present a custom field for which `pageVisibility.essentialEventCreationForm`
is true.** Ignore `active`. Everything else returned by `list_custom_fields` is
discarded in Step 2 and never shown.

**Every summary is a two column table.** Interim after the first save, final
before create, and after every change. Never prose. Only rows with a value.

**Findings are the source of truth.** Read `status` and `validation` after every
`save_event_draft` and `finalize_event_draft`. Never assume the next step.

**Three severities.** `ERROR` rejects the save and leaves the draft unchanged.
`WARNING` is advisory and the save persisted. `INCOMPLETE` means the save
persisted but an input is still needed. `READY` only when no ERROR or
INCOMPLETE remains. Unknown codes are handled by severity.

**No concurrency control.** `save_event_draft` is last write wins. Do not
retry a create; a second call without `draftId` makes a second draft. On any
doubt about current state, call `get_event_draft` before saving again.

**Timezone.** Never assume one. Use the one the user states, then the venue's,
then ask, and ask for a city if they don't know. Send it as an IANA name in
`event.timezone`. Send start and end as the local time the user gave, written
with a Z, with no conversion to UTC. Read the values the tool returns as local
times in the event's timezone. Always show the timezone in the summary table.

**Never send `language` or `locale`.** They are not part of the public contract.
Events are created in English with the United States locale.

**Always fill the full address.** When a venue is named, look it up and send every
address field you can resolve, not only the venue name.

**Stateless discovery must match the draft.** When calling `list_templates`,
pass the `customFieldAnswers` that are saved on the draft, not what you're
about to save.

**Three scopes.** `list_custom_fields` needs `event/custom-fields:read`. The draft
tools need `event/essentials:read` and `event/essentials:write`. A permission
error on either is surfaced plainly and stops the flow. If `mcp__Cvent__event_details`
returns a permission error, say the website link couldn't be fetched and give the
manage link only. If that exact tool is not available, search the available tools
for the Cvent event details tool and use it. If none is found, say the website
link couldn't be fetched and give the manage link only.

**Event type is immutable.** Don't try to change it after the draft exists.
Offer to start over.

**Create only when READY.** Never call `finalize_event_draft` unless the last
response showed `status: READY`.

**FAILED is terminal.** Start a new draft. That is a new event, not a retry of the create call.

**Polling discipline.** At most 10 polls per check, then stop. Say "Still
setting things up." after the third. After 10 polls, ask the user to check again
in this chat in 3 to 5 minutes. If a second round of polls also ends in
PUBLISHING, direct them to Cvent Support and do not start a second draft.

**No raw URLs.** Every link is a markdown hyperlink with readable text.

**Validation messages, not skill rules.** Don't pre-validate lengths or formats.
Let the API return findings and relay the `message`.

**Never call `list_event_templates`.** It's for existing events.

**One template per message.** Never ask for two template choices in one message,
and never combine an applied template with a request to choose another.

**Follow ups need consent.** Nothing in Step 9 happens until the user says yes.
Read the brief again at Step 9 for what was asked. Never say you will do something
unless you do it in this conversation. Never finish with an explicit ask
unmentioned.

**Links come last.** After `CREATED`, finish every tool call first, including
the website link lookup and the Step 9 tool searches. Then write one closing
message that starts with the links. Never write the links and then make more
tool calls in the same turn.

**Never imply registration opens.** Creating the event does not open
registration. Do not say or suggest that it does.

**Scope.** Essentials creation, plus the Step 9 offer for anything the user's
brief asked for after creation that a tool can do. Webinar and Standard are other
skills.

Never proceed past a failed tool call. Surface the error plainly and stop.
