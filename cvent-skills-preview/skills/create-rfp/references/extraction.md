# Extraction from files and pasted text

Read before extracting fields from an uploaded brief, intake form, spreadsheet, or pasted
notes in any format. The schema's own field descriptions govern how a value maps (enums, room
block dates, agenda timing); this file covers what the schema cannot see: what the document
meant.

## Build, then show

Extract everything, write it to the draft with `mcp__Cvent__create_draft_rfp`, and show the summary in the
same turn. The draft is not sent anywhere, so the summary is the check; there is no question
before building it. One opening line ("Here's what I pulled from your brief and drafted."), then
the field and value table from `presentation.md` grouped by section, with the agenda in one row
grouped by day (a day table only when the agenda differs on most days), then the venue step and open items from SKILL.md Step 6.
Values the document leaves ambiguous are flagged in the table and asked in the open items; they
are written once answered.

Mark inside the table:

- blank mandatory fields, as an empty value;
- approximate numbers, as recorded with "(read as 220)";
- ranges and conflicts, as the original text with "(needs a number)";
- partly filled rows, with the blank cells named;
- values with no Cvent field, under additional information with "(captured as note)".

Rows that are entirely blank are omitted without comment.

## What is not a question at this stage

The extraction summary asks only about values in the document that are ambiguous and that change
what venues will quote. It never asks about:

- fields the account profile fills once the draft exists (contact, host organisation address,
  currency, commission): leave them out of the extraction table, let `appliedDefaults` fill them,
  and confirm them through the "From your account" row after the draft is created;
- optional fields the document leaves empty ("technical needs is blank, leave blank?"): omit the
  row, say nothing;
- timings the document leaves out (when lunch sits relative to a session): give the item a
  proposed time in the usual slot and mark it, rather than asking or leaving it blank;
- whether to build the draft: it is built straight away.

Four questions where one would do is the most common way an extraction summary goes wrong.

## Document patterns

- **Agenda tables by day.** Map day labels to dates (Event Day N is the start date plus N minus
  1; pre event days subtract from the start, post event days add to the end), then one agenda
  item per filled row per day. "4 x 50 per theatre" is ambiguous (four rooms of up to 50, or
  four groups sharing 50): list both readings and wait.
- **Guest room tables.** One room block per date. Standard or run of house is `ANY` unless the
  document says single or double; suites and VIP rooms are `SUITE`; staff rooms are `STAFF`.
  Check in and out come from the first and last block dates when not stated separately.
- **Two values for one field** (180 attendees on page 1, 200 on page 3): show both, ask which.
- **Checkbox tables.** Checked is included; unchecked is omitted silently.
- **A currency symbol with no code** ("$220" from a Canadian client): ask; do not assume.
- **Agency templates** (HelmsBriscoe, Amex GBT, Fora, Navan, or any form with a client block
  separate from the submitter): the submitter block fills `contactDetails` (name, email, phone,
  the agency as `organization`, and the submitter's address with city, state or province and
  country when the document has it). The client block fills `hostOrganization` with the client's
  name, type, industry and address. Commission is set only from the planner's statement, not
  from a line like "standard terms apply"; ask. When the document gives no address for the
  submitter, ask for city and country rather than leaving them blank, since Cvent requires them
  on the contact.

## What never comes from a document

Supplier IDs (a venue list in a brief is a list of names; see `venues.md`), commission status,
and any field the document leaves blank. "Assume standard terms" or "use last year's numbers"
is a request to invent; flag it and ask.
