# Extraction Rules — File Upload and Paste (UC10, UC11)

Read this before extracting fields from any uploaded file or pasted raw text.
Applies to: PDF, Word, Excel, text, Markdown, and any other file format.

---

## Pre-extraction confirmation (required)

After extracting all fields from the source, show the planner a structured summary of
what you extracted and ask them to confirm before calling any draft tool. Flag every
ambiguous value and every blank mandatory field in this summary. Do not proceed to
`create_draft_rfp` until the planner has confirmed.

Format the confirmation summary as a readable list grouped by RFP section. Example:

> Here's what I extracted from your brief:
> **Event:** Canadian Outdoor Hospitality Conference & Expo
> **Dates:** November 5–8, 2028 (flexible within Nov 1–10)
> **Attendees:** 250
> **Guest rooms:** [details]
> ⚠️ Guestroom budget: "220ish" — I read this as approximately $220/night. Correct?
> ⚠️ Tuesday booth count: "50-70" — what number should I use?
> ⚠️ Meeting space for Days 2–3: blank in the source — do you need space on those days?
>
> Does this look right, or would you like to change anything before I create the draft?

---

## Agenda table parsing (day-by-day)

When the source has a table of meeting space or breakout room requirements by day:

1. Map each "Event Day N" label to a calendar date:
   - Event Day 1 = `eventStartDate`
   - Event Day N = `eventStartDate` + (N − 1) days
   See `terminology.md` for pre/post event day mapping.

2. For each day that has at least one filled cell in the main meeting table, create one
   `agendaItem`:
   - `name`: use the label from the source (e.g. "General Session", "Main Meeting"), or
     "General Session" if no label is given
   - `type`: map to server enum (`GENERAL_SESSION`, `BREAKOUT`, `BREAK`, etc.)
   - `setup`: map source language to enum (see `terminology.md` setup style enums)
   - `days`: `[ISO date for that event day]`
   - `expectedNumberOfPeople`: from the "# People" column if present

3. For breakout room entries, expressions like "4 x 50 per Theatre" are ambiguous: it
   could mean 4 rooms each holding a maximum of 50 people, or 4 groups sharing 50 total.
   **Always surface this in the confirmation summary and ask the planner to clarify**
   before mapping to agenda items. Example prompt:
   *"The brief shows '4 x 50 per Theatre' for Monday breakouts — does that mean 4 rooms
   of up to 50 people each, or 4 groups with 50 people total?"*
   Once clarified, create one `agendaItem` per breakout room with the confirmed
   `expectedNumberOfPeople` and `setup: THEATRE`.

4. Rows where ALL cells are blank: treat as "not needed for that day" — omit silently.
   Rows with some cells filled and some blank: flag the blank cells in the confirmation
   summary.

---

## Guest room block mapping (pre/post event nights)

When a source table has pre-event and post-event rows:

| Source label | How to map |
|-------------|-----------|
| "2 Days Pre Event" | `checkInDate` relative: `eventStartDate` − 2; add room block for that date |
| "1 Day Pre Event" | `checkInDate` relative: `eventStartDate` − 1 |
| "Event Day N" | Room block for `eventStartDate` + (N − 1) |
| "1 Day Post Event" | Room block for `eventEndDate` + 1 |
| "2 Days Post Event" | Room block for `eventEndDate` + 2 |

Each room block entry requires `date`, `dayNumber`, and `details` (array of `{type, quantity}`).

**Special room types** (from "Details about suites/VIP's/staff" or equivalent field):
- Staff rooms → `type: STAFF`
- VIP rooms → `type: SUITE`
- Hospitality suites → `type: SUITE`
- If a count is a range (e.g. "4-6 Staff rooms"), flag it — see Ambiguous Values below.

---

## Ambiguous value handling

Never pick a value silently when the source is ambiguous. Always surface it in the
confirmation summary and ask for a specific value.

| Pattern | Example | What to do |
|---------|---------|-----------|
| Approximate number | "220ish" | Extract numeric portion (220); surface: *"I read the guestroom budget as approximately $220/night — confirm or correct?"* |
| Range | "50-70 booths", "4-6 Staff rooms" | Surface the range; ask: *"The brief shows 50–70 booths for Tuesday — what number should I use?"* |
| Qualitative note | "Lots of unknowns for me here" | Capture as `additionalInformation.internalNote`; do not attempt to extract a structured value |
| Checked vs. unchecked | Checkbox table (F&B, suites) | Checked = include; unchecked/blank = omit silently |
| Partially blank row | Only Day 1 has meeting space data | Flag: *"Meeting space for Days 2–3 was blank — do you need space on those days?"* |
| Empty rows (all cells blank) | Event Days 4–7 in all tables | Treat as "not needed" — omit silently, do not flag |

---

## Agency / client identity split

When the source document is from an agency or TPM (e.g. HelmsBriscoe, Amex, Fora,
Navan) on behalf of a client:

- The agency submitter is the **agent runner** — their name and email appear in the
  document footer, instructions, or submission metadata.
- The event client is the **contact** — their name, organization, and email appear in
  the "Client Details" or equivalent section of the brief.

Always populate `contactDetails` with the event client's information, and
`hostOrganization` with the event client's organization. Do not use the agency's
contact details for these fields unless the planner explicitly instructs you to.

If both identities are present but ambiguous, ask: *"Should I use [event client name]
as the primary contact, or someone else?"*

---

## Fields not mappable to Cvent RFP sections

Some source documents contain fields with no direct mapping in the Cvent RFP schema
(e.g. exhibit space booth count, approval status, tier preference). Handle as follows:

- Place them in `additionalInformation.description` or `additionalInformation.internalNote`
  as a plain-text summary.
- Flag in the confirmation summary that these fields were captured as notes rather than
  structured fields.
- Do not silently discard them.
