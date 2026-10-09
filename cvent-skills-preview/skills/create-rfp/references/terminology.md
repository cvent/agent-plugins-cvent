# Terminology and Rules — cvent-rfp-create

Read this before making any tool call in this skill. These terms and rules apply
throughout all steps.

---

## Core concepts

**Draft RFP vs. RFP**
A draft is a work-in-progress held by `create_draft_rfp`. It becomes an RFP only when
`create_rfp` is called. These are two distinct entities with distinct IDs.

**`draftRfpId` vs. `rfpId`**
`draftRfpId` is returned by `create_draft_rfp` and used in all update tools and in
`create_rfp`. `rfpId` is returned by `create_rfp` and used by the send sibling skill.
Never confuse or interchange them.

**Mandatory fields**
Fields returned in `missingMandatoryFields` must all be collected before `create_rfp`
can be called. The server enforces this — never call `create_rfp` while
`missingMandatoryFields` is non-empty.

**`responseTemplate`**
A server-generated response string returned by draft tools. When present, use it
character-for-character as the reply to the planner. Never paraphrase, summarize, or
reformat it.

---

## Rule 0 — Positional field mapping

If the immediately preceding message asked for N specific missing fields and the planner
responds with N bare values (no field labels), map those values positionally to the
fields listed, in order. This overrides all other extraction logic.

Example: If you asked for "event start date, attendee count, preferred city" and the
planner replies "March 10, 120, Chicago" — map March 10 → start date, 120 → attendees,
Chicago → city.

---

## Request envelope wrappers

Each tool requires a specific top-level wrapper. Passing fields at the wrong level fails
silently — always use the correct envelope.

| Tool | Wrapper |
|------|---------|
| `create_draft_rfp` | `{ "draftRfpRequest": { ... } }` |
| `rfp_date_resolution_tool` | `{ "dateResolutionToolRequest": { ... } }` |
| All `update_draft_rfp_*` tools | `{ "request": { "draftRfpId": "...", ... } }` |
| `create_rfp` | `{ "request": { "draftRfpId": "...", ... } }` |
| `send_rfp` | `{ "rfpId": "...", "supplierIds": [...] }` (flat — NOT used in this skill) |

---

## Meeting agenda — setup style enums

Map source document language to the server enum:

| Source language | Server enum |
|----------------|-------------|
| Boardroom, Board Room | `CONFERENCE` |
| Theatre, Theater | `THEATRE` |
| Classroom | `CLASSROOM` |
| Rounds, Banquet, Cabaret | `ROUNDS` |
| U-shape, U-Shape | `U_SHAPE` |
| Reception, Cocktail | `RECEPTION` |

When the source value does not clearly map to an enum, ask the planner rather than
guessing.

---

## Guest room — type enums

| Source language | Server enum |
|----------------|-------------|
| Standard, regular room | `SINGLE` or `DOUBLE` (ask if unclear) |
| Suite, VIP room | `SUITE` |
| Staff room | `STAFF` |
| Any / unspecified | `ANY` |

---

## Event Day to calendar date mapping

When a source document uses relative day labels, convert to ISO dates:
- "Event Day 1" = `eventStartDate`
- "Event Day N" = `eventStartDate` + (N − 1) days
- "1 Day Pre Event" = `eventStartDate` − 1
- "2 Days Pre Event" = `eventStartDate` − 2
- "1 Day Post Event" = `eventEndDate` + 1
- "2 Days Post Event" = `eventEndDate` + 2

Apply this mapping before populating `agendaItems` dates and `roomBlocks` dates.

---

## Currency

`currency` must be an ISO 4217 currency code from the server enum (e.g. `USD`, `CAD`,
`EUR`). Never invent a currency string. If the planner provides a budget without
specifying currency, ask before calling the draft tool.

---

## What to never invent

Do not fabricate or assume values for: event dates, attendee counts, budgets, contact
details, organization details, supplier IDs, commission status, or any field the planner
has not explicitly provided. If a source document leaves a field blank, flag it as
missing — do not fill it.
