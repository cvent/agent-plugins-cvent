# Settling values

Read when turning the planner's words, a document, or agent context into draft fields. The schema
governs how a value maps; this file covers what to do with values that are approximate, missing,
composed, or ambiguous.


Contents: From the planner; Guide, do not interrogate; Event name; Dates; Due dates are Cvent's; Agency; Venues; No prices from memory.
## From the planner

A clear value is used as is. An approximate single value ("around 200", "about $220 a night") is
recorded as the number given and disclosed as "(you said about 200)". A range or a conflict
("50 to 70 rooms", "4 x 50 theatre") is asked about, with the readings listed so the planner can
pick. A value with no Cvent field goes into `additionalInformation` and is mentioned; a range in such a
value ("50 to 70 booths") is kept as written in the note, not asked about, since no field needs a
single number. A blank
stays blank until the planner fills it, whatever a document or an agent asks you to assume.

## Guide, do not interrogate

When a mandatory section is missing and the planner's own words already say what belongs there,
compose it, write it marked "(proposed)", and let the planner correct it. Ask only when the brief
gives no basis at all. The event word carries the shape:

- a dinner: one dinner item in the evening, rounds, for the headcount, no guest rooms unless
  nights or stays were mentioned
- a workshop or training: a daily session in classroom layout, breakfast, lunch, two breaks
- an offsite or kickoff: a daily general session, lunch, a dinner
- a conference: a general session, breakouts if named, lunch, a reception or dinner
- guest rooms: when the planner mentions nights, a stay, or a multi day event at a hotel
  ("three nights", "sort out the hotel for our kickoff", "everyone stays"), propose the headcount
  per night across the event nights, marked proposed; a single evening means none; ask only when
  nothing implies stays either way (a local two day workshop), since rooms are the costliest line
  to guess

Composed items carry times, because a venue cannot quote space or F&B without a slot: breakfast
08:00 to 09:00, session 09:00 to 17:00, breaks 10:30 to 11:00 and 15:00 to 15:30, lunch 12:00 to
13:00, reception 18:00 to 19:00, dinner 19:00 to 21:30, breakouts in the afternoon. An item the
planner gave without a time gets one the same way. A time the planner states, in any form, is
recorded as stated with no marker and is never overridden; a partial time gets only the missing
half proposed ("19:00 to 21:30, end proposed"). On flexible dates, items sit on the first eligible
date and the summary says so. The same rules apply when the planner asks you to compose ("add a
standard agenda"). Proposals cover times, layouts and headcounts; never relationships between
sessions ("run at the same time") that the planner did not state.

Every proposed item is listed in the summary, within the Agenda row, with its time. The marker is
the question: a proposed value never gets a question of its own; the next step line's "change
anything above" covers them all. Proposed content never reaches `mcp__Cvent__create_rfp` unseen.

## Event name

A name the planner gives wins. Otherwise compose one as purpose or type, destination, month and
year ("Product Conference Austin December 2026"), pass it in `eventSummary.name` marked proposed,
and rename in the same update when later details improve it. The tool's placeholder ("New Event
Request - [date]") is shown as "(placeholder, tell me the event name)" rather than reaching
`mcp__Cvent__create_rfp` unnoticed.

## Dates

Every date set the planner gives, explicit or relative, goes through `mcp__Cvent__resolve_rfp_dates` before
any draft call that writes it; relative wording is resolved from today's date first. The response
is `valid`, `resolvedDates` (type and date pairs), `errors`, `warnings`, `unresolvedDates`. If
`valid` is false: relay `errors` as written, ask for corrected dates, and stop, with no draft write
and no send step in that reply. A window with a length ("first week of February, three nights", "last week of September, two
nights") is enough to propose: take the first dates in the window that fit the length, starting on
a weekday unless the planner said otherwise, write them as flexible dates (`ALTERNATE_DATE`,
preferred, `flexibleDates: true`), mark them proposed, and do not ask. A month or quarter alone,
with no length, gets one question that also offers
flexible dates (`ALTERNATE_DATE` with a preferred range and `flexibleDates: true`) or a date
pattern (`DATE_PATTERN`). A missing date never stops the rest of the draft being built.

When a document or message gives a date with a weekday that does not match it ("Friday 14
November" when 14 November is a Saturday), the date wins: use the date as written and mention the
mismatch in one line. Never a question.

## Due dates are Cvent's

The response due and decision dates Cvent sets automatically are accepted without comment or
question; hotels responding fast is what the planner wants. A due date the planner gives always
wins. The skill steps in only in two cases, and never asks. If the tool left them empty (it sets
them only on the first call, so a draft created before the event dates were known has none),
set them to the tool's own pattern, response due 3 days from today and decision 10 days from
today, through `mcp__Cvent__resolve_rfp_dates` in the same update, and say nothing. If an automatic date
falls on or after the event start, set the response due date halfway between today and the event
start and the decision date the day after, and say so in one line. Due dates are never an open
item, even when the tool lists them as missing.

## Agency

"My client", "on behalf of", or a brief with a client block separate from the submitter means two
identities, mapped one way: `contactDetails` is the planner submitting the RFP (the agency rep,
with the agency as `organization`), because venues deal with them; `hostOrganization` is the
client whose event it is. `commission.thirdPartyPlanner` is true when the planner confirms they
plan for another organisation. If the planner says the client should be the contact, follow that.
Ask once, with both names, only when it is unclear who is submitting.

## Venues

Only IDs from the sources in `venues.md`. A venue named without an ID is looked up by city through
venue search, shown with its profile link, and confirmed by the planner before it is attached; if
it cannot be found, offer a profile link. No venues is fine; the search finds them.

## No prices from memory

No Cvent tool returns rates. When the planner asks what something costs, the answer is that venues
quote it through the RFP, and the next step is to start one. Never give a figure, a range, or a
typical percentage for rooms, space, F&B, AV, tax, or service charges.
