# Tool Contracts — cvent-rfp-create

All tools are served by the `rfp-sourcing-and-management` MCP server. Read the
section-to-tool routing table first, then the relevant tool entry for field shapes
and required inputs.

---

## Section-to-tool routing

| What the planner wants to change | Tool to call |
|----------------------------------|-------------|
| Resolve relative or ambiguous dates | `rfp_date_resolution_tool` |
| Start a new RFP from provided details | `create_draft_rfp` |
| View or resume a draft in the builder | `get_rfp_build_app` |
| Event name, dates, due dates, additional info | `update_draft_rfp_event_details` |
| Meeting space summary or agenda sessions | `update_draft_rfp_meeting_agenda` |
| Guest room blocks, check-in/out, occupancy | `update_draft_rfp_guest_rooms` |
| Budget, currency, billing details | `update_draft_rfp_budget` |
| Host organization name, address, industry | `update_draft_rfp_host_organization` |
| Planner contact info (name, email, phone) | `update_draft_rfp_contact_details` |
| Commission rate or applicability | `update_draft_rfp_commission` |
| Convert confirmed draft to final RFP | `create_rfp` |

---

## `rfp_date_resolution_tool`

**When:** Before any draft tool call that involves dates.

**Request envelope:** `{ "dateResolutionToolRequest": { ...date fields... } }`

**Key resolution rules:**
- `"next Tuesday"` → next Tuesday after today
- `"next March"` → March of the following year if today is past March, else this year
- `"end of month"` → last day of current month
- `"Q2"` → April 1 – June 30 of the current year
- `"10/11/2028"` → November 10, 2028 (day/month/year)
- `"30 days from now"` → today + 30 days
- If a date category is not provided, keep that field `null` — do not assume it

**Key response fields:**
- `resolvedDates` — ISO `YYYY-MM-DD` values keyed by field name (e.g. `eventStartDate`,
  `eventEndDate`, `responseDueDate`). Map each to the corresponding draft section field.
- `isValid` — if false, surface errors and stop; do not call a draft tool this turn
- `unresolvedInputs` — if non-empty, surface each item and stop

Do not pass the `dateResolutionToolRequest` wrapper into an update tool — extract only
the `resolvedDates` values.

---

## `create_draft_rfp`

**When:** First turn where the planner provides RFP information and no draft exists.

**Request envelope:** `{ "draftRfpRequest": { ...all sections... } }`

**Sections and key fields:**

- `eventSummary`: `name`, `type` (default: `BUSINESS_MEETING`), `format` (`IN_PERSON` |
  `HYBRID` | `VIRTUAL`), `attendeesPerDay`, `virtualAttendeesPerDay`, `flexibleDates`,
  `datesNote`, `dateRequirements`
- `dueDates`: `responseDueDate`, `decisionDate`
- `additionalInformation`: `description`, `preferredDestination`, `decisionFactors`,
  `internalNote`
- `guestRooms`: `checkInDate`, `checkOutDate`, `roomOccupancyPerRoomType`, `roomBlocks`
  (each block: `date`, `dayNumber`, `details` where each detail requires `type` and
  `quantity`, with optional integer `rate`)
- `meetingAgenda`: `totalMeetingSpace`, `largestMeetingSpace`, `peakMeetingRooms`,
  `audioVisualNeeds`, `agendaItems` (each requires `name`, `type`, `setup`, `days`)
- `budget`: `total`, `budgetedRoomRate`, `currency`, `foodBeverageBudget`,
  `billingInformation`, `concessionsContractualInformation`
- `hostOrganization`: `name`, `type`, `industry`, `address` (`country`, `city`,
  `stateProvince`). Do not infer — populate only from explicit input.
- `contactDetails`: `firstName`, `lastName`, `email`, `phone`, `organization`, `address`.
  Do not infer — populate only from explicit input.
- `commission`: `commissionable`, `rate`, `thirdPartyPlanner`, `applicableFor`. Do not
  decide commission status without explicit planner evidence.

Populate only fields the planner has explicitly provided. Omitting a field is correct;
guessing is not.

**Key response fields:**
- `draftRfpId` — extract immediately; required for all subsequent calls
- `draftRfp`, `nextAction`, `responseTemplate`, `missingMandatoryFields` — follow
  response contract (Step 4 in SKILL.md)

---

## Update tools — shared rules

**UI auto-sync:** After every `create_draft_rfp` and `update_draft_rfp_*` call, MCP App
clients automatically render the latest draft state from the tool response — no
additional `get_rfp_build_app` call is needed to keep the UI in sync. Only call
`get_rfp_build_app` when the planner explicitly requests a view or reports the UI is
stale or not updating.

**`requestContext` (optional):** When the host environment supplies a `requestContext`,
preserve it inside the correct nested request object for each tool call. Never invent
`requestContext`, user metadata, or page metadata.

- All update tools use envelope: `{ "request": { "draftRfpId": "...", ...changed fields... } }`
- Pass only the changed fields plus `draftRfpId` — omitted fields retain their current values
- To clear a field, pass an empty string or the field's default value
- Never re-call `create_draft_rfp` to apply an edit — always use the specific update tool

### `update_draft_rfp_event_details`
Updates `eventSummary`, `dueDates`, and `additionalInformation` sections.

### `update_draft_rfp_meeting_agenda`
Updates meeting space summary and agenda items. Supports partial updates.

To add items: include in `addAgendaItems`. To remove: include in `deleteAgendaItems`.
To modify an existing item: place the old item in `deleteAgendaItems` and the replacement
in `addAgendaItems` in the same call.

### `update_draft_rfp_guest_rooms`
Updates room block requirements by date and room type.

To modify existing blocks: place old blocks in `deleteRoomBlocks` and updated blocks in
`addRoomBlocks` in the same call.

### `update_draft_rfp_budget`
Updates `currency`, budget totals, and billing details.

### `update_draft_rfp_host_organization`
Updates company name, address, industry, and other org-level fields.

### `update_draft_rfp_contact_details`
Updates planner contact information.

### `update_draft_rfp_commission`
Updates commission rate and applicability. `applicableFor` is an array of strings.

---

## `get_rfp_build_app`

**When:** The planner says "show me the RFP", "open the builder", or reports the UI is
stale — AND a `draftRfpId` already exists in session AND the client supports `ui://`
rendering.

Do not create a new draft merely to satisfy a view request.

---

## `create_rfp`

**When:** Planner has confirmed (Step 6 confirmation gate is satisfied) and
`missingMandatoryFields` is empty.

**Request envelope:** `{ "request": { "draftRfpId": "..." } }`

**Key response fields:**
- `rfpId` — distinct from `draftRfpId`; preserve for the send sibling skill
- Manage URL — direct the planner here for any post-creation edits

NEVER call any `update_draft_rfp_*` tool in the same turn as `create_rfp`.
