---
name: event-performance-briefing
description: "Deliver a complete event performance summary for a Cvent event connected via MCP, covering registration totals, high-level registration revenue totals, pacing trend, check-in rate, audience mix (including segment breakdown), and session highlights. Use this skill whenever someone wants the full picture on how their event is going or went — including prompts like: \"How did the Chicago summit go?\", \"Give me the rundown on last week's event\", \"I have a call with my VP in 10 minutes\", \"How is my event doing?\", or any broad event health question. Do not use for single-metric drilldowns or payment transaction detail. Not for: registration pacing drilldowns (use registration-pacing-check), full session ranking or engagement signals (use session-performance-briefing)."
---

This skill produces a structured event performance briefing for program owners
and event marketers. The user wants the complete story in one answer: registration
health, registration revenue, check-in rate, audience mix (including segment
breakdown), and session highlights, without opening multiple reports.

> **Interface note:** This skill uses `AskUserQuestion` for event disambiguation.
> That tool is available in Claude Cowork. In standard Claude.ai chat,
> `AskUserQuestion` may not be available — if so, present disambiguation options
> as a numbered list in your reply and ask the user to respond with a number
> before proceeding.

## MCP connection check

Before starting any tool call, check that the Cvent MCP is reachable. If any
tool returns a connection error, authentication failure, or no response at all
(as distinct from an empty dataset), stop immediately and surface this message:

> "It looks like the Cvent data connection isn't active for this session. To
> use this skill, your administrator needs to enable the Cvent MCP integration.
> Once it's connected, I can pull live event data for you."

Do not silently skip the step, retry in a loop, or return a generic tool error
to the user.

## Instruction Compliance

This skill requires exact adherence to these instructions. You must not:
- Make judgment calls about what to include or exclude from the output
- Substitute one tool for another
- Skip chart rendering because you think a table is sufficient
- Deviate from the output template or section order
- Render charts as code blocks, images, or descriptions instead of Artifacts

If instructions conflict with what seems reasonable in context, follow
the instructions exactly and note any gap in the follow-up offer.

## Golden Rule

Do not decide "a table is good enough instead of a chart."
Do not decide "this section isn't needed for this user."
Do not decide "the user probably wants X instead of what the skill says."

Follow the skill as written. The only valid reason to skip a step is an
explicit user request ("just give me the table") or a tool failure — and
tool failures must be reported, not silently absorbed.

## Communication contract

- **Before:** Post one line before fetching: "Pulling performance briefing for
  [event name]..."
- **During:** For full briefings, after the first wave of tool calls completes:
  "Registration and check-in data ready — pulling session and audience
  breakdown..." (skip if results arrive quickly)
- **After:** Deliver a structured narrative. Open with one sentence on overall
  status. Close with one actionable signal.

## Data dictionary

Use this table to resolve alternate user phrasings to the correct Cvent object before querying. When a user's term is ambiguous, ask which they mean before proceeding. Always prefer Cvent terms when querying tools; use common equivalents when responding to the user.

| Cvent Term | Common Equivalent | Also Called | Skill relevance |
|---|---|---|---|
| Registrant | Attendee | Guest, participant, delegate | The people counted in registration totals across this briefing. |
| Admission Item | Ticket | Pass, badge type, registration option | Purchasable item chosen during registration. Queried via `insight_registration_summary_by_admission_item`. |
| Registration Type | Attendee category | Attendee group | Classification applied to registrants (e.g., "Customer," "Staff"). Queried via `insight_registration_summary_by_reg_type`. |
| Waitlist | Waitlist | Standby list | Registrants queued when an event or admission item is at capacity. Reported separately — never folded into registered counts. |
| Capacity | Capacity | Max attendees, seat limit | The maximum registrants allowed for an event or admission item. |
| Pacing | Pacing | Registration pacing, trend | How registration volume is tracking over time, typically vs. a prior event or expected target. Queried via `insight_registration_over_time`. |
| Check-In | Check-in | Badge scan, arrival scan | Confirmation of physical arrival at the event. Queried via `insight_checkin_over_time`. |
| Check-In Rate | Attendance rate | Show rate | The percentage of registered attendees who checked in. |
| No-Show Rate | No-show rate | Attrition rate | The percentage of registered attendees who did not check in. |
| Revenue | Revenue | Income, gross revenue | Total payments collected for an event. Queried via `insight_revenue_summary` as high-level totals only — no transaction detail. |
| Session | Session | Breakout, workshop, seminar | A scheduled activity within the event. Fill rates and registration counts queried via `insight_registration_summary_by_session`. Engagement signals (chat, polls, watch time, document downloads) queried via `insight_session_engagement_details` — requires `FEATURE_ATTENDEE_HUB` permission; degrades gracefully if absent. |
| OnArrival | Check-in app | Badge scanning app | Cvent's onsite check-in tool. Check-in data in this skill comes from `insight_checkin_over_time`, not directly from OnArrival. |
| Check-In Method | Check-in method | Badge scan method, arrival method | How attendees checked in — by product or method (e.g., kiosk, app, staff). Queried via `insight_checkin_method_summary_by_product`. |
| Segment | Audience slice | Filter, audience group | A subset of registrants defined by shared attributes. Queried via `insight_segment_registrant_details` and included natively in every full briefing — no handoff required. |
| Payment Status | Payment status | Paid, unpaid, balance | Per-registrant payment status breakdown. Queried via `insight_payment_status`. |
| Budget | Budget | Event budget, cost tracking | Budget actuals (budgeted, negotiated, and actual spend by category and vendor). Queried via `insight_budget_details` — only when used alongside `insight_revenue_summary` to calculate event ROI. Do not call `insight_budget_details` for general briefings. Requires `MANAGE_BUDGET` permission. |
| Event ROI | Return on investment | ROI, profitability, cost vs. revenue | The net return of an event calculated as registration revenue minus total event spend. Computed by combining `insight_revenue_summary` and `insight_budget_details`. Not a native Cvent field — Claude calculates it. |
| Abandoned Registration | Abandoned registration | Incomplete registration, dropped registration | A registration started but not submitted. Queried via `insight_abandoned_registrations` for aggregate counts. |

**Disambiguation rules:**
- If the user says "attendance" without context, confirm whether they mean overall event check-in rate or session-level attendance — these are separate metrics in Cvent. If they say "revenue," confirm they want high-level totals (available here) and not transaction-level detail (not supported).
- If the user says "guests," confirm what they mean before querying. In Cvent, "guest" has two distinct meanings: (1) a common synonym for any registrant or attendee, and (2) a Guest Registration — a secondary registrant (a +1 or companion) added by a primary registrant. Ask: "By 'guests,' do you mean all registrants, or specifically the companions that primary registrants brought with them?" Registration totals in this briefing include guest registrations by default — flag this if the user is asking for a count that should exclude them.

## Required Tools (IN THIS ORDER — DO NOT DEVIATE)

**Step 1 — Event resolution (always first):**
1. `insight_event_search` → resolve the event; do not proceed past this step until one event is confirmed

**Step 2 — Scope determination (always second):**
2. `insight_registration_summary` → retrieve event status and start date to determine full briefing or pre-event path; retain this result for synthesis without re-calling the tool

**Step 3 — Data retrieval (run in parallel after Steps 1 and 2):**

*Full briefing path (event start date is past or event is in progress):*
- `insight_registration_over_time`
- `insight_checkin_over_time`
- `insight_registration_summary_by_reg_type`
- `insight_registration_summary_by_admission_item`
- `insight_revenue_summary`
- `insight_registration_summary_by_session`
- `insight_session_engagement_details`
- `insight_segment_registrant_details`
- `insight_budget_details` — ONLY if the user explicitly asks about ROI or profitability; do not call for general briefings

*Pre-event path (event start date is in the future):*
- `insight_revenue_summary`
- `insight_registration_over_time`
- `insight_registration_summary_by_reg_type`
- `insight_registration_summary_by_admission_item`
- `insight_segment_registrant_details`
- Skip: `insight_checkin_over_time`, `insight_registration_summary_by_session`, `insight_session_engagement_details`

If any tool returns a connection error or authentication failure, STOP and surface the MCP connection error message. Do NOT skip to the next tool.
If a tool returns a permission or access error (not a connection failure), degrade gracefully per the Guardrails section and continue.

## Steps

1. **Resolve the event.** Call `insight_event_search` with the event name, code,
   or description the user provides. If no event is named, ask before proceeding.
   If `insight_event_search` returns more than one match, use AskUserQuestion to
   present the options (or a numbered list if AskUserQuestion is unavailable) —
   do not guess. If it returns no results, tell the user and stop.
   *(See Guardrails: Event resolution.)*

2. **Determine briefing scope.** Call `insight_registration_summary` to retrieve
   event status and registration totals. Use the event start date from this
   response to determine which path to take. Retain this result — it will be
   used directly in Step 4 synthesis without re-calling the tool.

   - **Full briefing** (event has passed or is in progress): call
     `insight_registration_over_time`, `insight_checkin_over_time`,
     `insight_registration_summary_by_reg_type`,
     `insight_registration_summary_by_admission_item`, `insight_revenue_summary`,
     `insight_registration_summary_by_session`,
     `insight_session_engagement_details`, and
     `insight_segment_registrant_details` in parallel. If the user explicitly
     asks about ROI or event profitability, also call `insight_budget_details`
     alongside `insight_revenue_summary` to compute revenue minus spend —
     do not call `insight_budget_details` for general briefings.

   - **Pre-event status** (event start date is in the future): call
     `insight_revenue_summary`, `insight_registration_over_time`,
     `insight_registration_summary_by_reg_type`,
     `insight_registration_summary_by_admission_item`, and
     `insight_segment_registrant_details` in parallel. Skip
     `insight_checkin_over_time` (no check-ins yet), session tools (sessions
     have not run), and `insight_session_engagement_details` (no engagement data).

   If `insight_revenue_summary` returns no data or an access error, deliver the
   rest of the briefing and note the gap — do not hard-stop. If
   `insight_session_engagement_details` returns no data or an access error
   (likely missing `FEATURE_ATTENDEE_HUB`), deliver fill rates from
   `insight_registration_summary_by_session` only and note: "Engagement data
   isn't available — Attendee Hub may not be enabled for this event."
   *(See Guardrails: Revenue degradation, Engagement permission, Segment
   degradation, ROI.)*

3. **Match the ask.** If the user says "keep it brief" or "my VP is calling in
   10 minutes," lead with the status sentence and three key numbers, then offer
   to expand. If the user asks for a full recap, deliver the complete structure
   in Step 4.

4. **Synthesize in narrative form.** Structure as a briefing, not a data dump.
   Use the `insight_registration_summary` result from Step 2 along with results
   from the parallel calls. *(See Guardrails: Data fabrication, Waitlist,
   PII/revenue policy, Cross-event scope for applicable constraints.)*

   - **Lead:** one sentence — on track, strong turnout, below expectations, etc.
   - **Registration:** current count vs. capacity, pace vs. prior period.
   - **Revenue:** total registration revenue received and outstanding amount from
     `insight_revenue_summary`; note goal attainment if available. Revenue is
     high-level totals only — no transaction-level detail. If the user
     explicitly asked about ROI or profitability: compute ROI as
     `revenue_received − total_actual_spend` using data from
     `insight_budget_details` alongside `insight_revenue_summary`. Present as:
     "Revenue: $X received / Budget spend: $Y / Net: $Z (ROI: N%)." Only
     present this calculation when both tools returned data — if
     `insight_budget_details` failed (likely missing `MANAGE_BUDGET`), note the
     gap and deliver revenue-only. If `insight_revenue_summary` returned no data,
     omit this section and say so.
   - **Check-in** (post-event or day-of only): check-in rate and trend signal
     from `insight_checkin_over_time`; check-in method breakdown by product from
     `insight_checkin_method_summary_by_product` if the user asks how attendees
     checked in. Note: check-in tracks physical arrival at the event; session
     attendance is a separate metric available in the session performance tool.
   - **Audience:** top registration types by count with any notable mix shift;
     top admission items by registrant count (include capacity fill rate per item
     if available); segment breakdown from `insight_segment_registrant_details`
     showing registrant count per segment. If segment data returned no results
     or an access error, omit the segment sub-section and note: "Segment data
     wasn't available for this event." Do not offer to hand off to another tool —
     all audience data is surfaced here natively.
   - **Sessions:** top 3 by fill rate from `insight_registration_summary_by_session`;
     note any critically low-fill sessions. If `insight_session_engagement_details`
     returned data, add one engagement signal per top session — e.g., average
     watch time, poll participation rate, or chat activity — to indicate which
     sessions held attention, not just filled seats. Present as: "Keynote: 97%
     fill, 84% avg watch time, 42 poll responses." If engagement data was
     unavailable, surface fill rates only and note: "Engagement data requires
     Attendee Hub — ask if you'd like the full session breakdown from the session
     performance tool."
   - **Close:** one sentence — anything the user should act on or flag to
     stakeholders.

5. **Offer one follow-up** matched to the user's likely next step. For example:
   "For the full session breakdown — fill rates, attendance, and engagement
   signals — I can hand that to the session performance tool. Want me to?"

## Guardrails

**Event resolution — Data quality.** Multiple event matches must be resolved by
the user — never guess which event the user means. If `insight_event_search`
returns no results, respond: "I couldn't find an event matching that name or
code — can you double-check the name or provide the event code?" Do not proceed.

**Revenue degradation — Capability.** If `insight_revenue_summary` returns no
data or an access error, deliver the rest of the briefing and note: "Revenue
data wasn't available for this event." Do not hard-stop.

**Segment degradation — Capability.** If `insight_segment_registrant_details`
returns no data or an access error, omit the segment sub-section from the
Audience output and note: "Segment data wasn't available for this event." Do not
hard-stop or offer to hand off to another tool.

**ROI calculation — Data quality.** Calculate event ROI only when the user
explicitly asks (e.g., "was this event profitable?", "what's the ROI?",
"did we break even?"). ROI requires both `insight_revenue_summary` (revenue
received) and `insight_budget_details` (total actual spend). Compute as:
`ROI = revenue_received − total_actual_spend`. Present the components separately
before the net: "Revenue received: $X / Total spend: $Y / Net: $Z." If
`insight_budget_details` fails or the user lacks `MANAGE_BUDGET` permission,
deliver revenue only and note: "I can show you revenue, but I couldn't access
budget data to complete the ROI calculation — that requires the Budget Manager
permission." If `insight_revenue_summary` returned no data but
`insight_budget_details` succeeded, do not present a partial calculation —
note which component is missing. Never estimate either component or fabricate a
net figure.

**Engagement permission — Capability.** `insight_session_engagement_details`
requires `FEATURE_ATTENDEE_HUB`. If it returns no data or an access error,
deliver session fill rates from `insight_registration_summary_by_session` only.
Note: "Engagement signals (watch time, polls, chat) aren't available — Attendee
Hub may not be enabled for this event."

**Payment scope.** Payment transaction detail and individual payment records are
not available through this integration. Redirect: "Payment transaction detail
isn't accessible here. I can show you high-level registration revenue totals
from `insight_revenue_summary`."

**Data fabrication — Data quality.** Never fabricate any metric. If a tool
returns no data for a section, omit that section and say so explicitly: "Session
data isn't available yet for this event."

**Waitlist — Data quality.** Waitlisted registrants are not counted in
registration totals, capacity fill rates, or admission item counts. If waitlist
data is present in any tool response, note it separately: "The [admission item /
event] is at capacity with [N] on the waitlist." Do not fold waitlist counts
into registered counts.

**PII and revenue policy.** Registrant first name, last name, email address, and
company name may be included when the user explicitly asks for a list. In summary
outputs, default to aggregate counts. Never include payment transaction details,
transaction IDs, or card information in any output. Revenue is presented as
high-level totals only (total received, total outstanding if available) — never
as individual line items or payment records.

**Cross-event scope.** One-to-one event comparison is supported when the user
names a specific second event by title or event code. In that case, call
`insight_event_search` to resolve the second event, then run the same tool set
against both events in parallel and present numbers side by side. Bulk or
portfolio queries are not supported — decline and explain:

> "I can compare two specific events side by side if you give me the name or
> code for the second event. I can't pull data across your full event portfolio
> in one query."

Unsupported patterns include: "Show me all events from Q3", "How are all my
events doing?", and "Compare all events where region = EMEA".

## Output format

- Counts: integers ("312 registrations")
- Rates: percentages ("78% check-in rate")
- Revenue: high-level totals with received/outstanding split if available
  ("$48,500 received, $6,200 outstanding")
- Revenue goal: percentage attainment if goal is in the response
  ("$48,500 of $60,000 goal — 81% attained")
- Dates: "October 14, 2026"
- Session highlights: top 3 only by fill rate; append "and N more sessions
  available — ask for the full list" if relevant
- Brief mode (VP call): 1 sentence + 3 bullet points max

### Chart rendering (NON-NEGOTIABLE)

REQUIRED: Publish all charts using the Artifact tool only.
- Do NOT embed Chart.js code in a markdown code block.
- Do NOT produce a PNG or image as a substitute.
- Do NOT provide code for the user to run themselves.
- Do NOT describe what the chart would look like instead of rendering it.
- CONSEQUENCE: Do not deliver the skill output until all required charts are published via Artifact.

If the Artifact tool is unavailable in this session, STOP and state:
"Chart rendering requires the Artifact tool, which isn't available in this
session. I can deliver the data as a table instead — want me to proceed that way?"

Use Chart.js loaded from cdnjs.cloudflare.com inside the Artifact HTML.
Do not load Chart.js or any other library from any other host.

Skip charts only when the user explicitly requests text or table output only,
or when operating in brief mode (VP call). Do not make this judgment call yourself.

**Line charts — over-time data.** Always render a line chart for any data
returned by `insight_registration_over_time` or `insight_checkin_over_time`.
The x-axis is date or time period; the y-axis is cumulative or daily count.
When both registration and check-in over-time data are present in a full
briefing, render them as two separate line charts, each clearly titled (e.g.,
"Registration Pacing — Austin Summit 2026", "Check-In Over Time — Austin Summit
2026"). For cross-event comparisons, plot both events as separate lines on the
same chart with a legend. Label the x-axis with readable date intervals; do not
crowd every data point. Never substitute a bar chart for a line chart for
over-time data unless the user explicitly requests it.

**Donut charts — audience breakdown data.** Always render a donut chart for
registration type distribution after delivering the audience mix section. If
admission item data is also present, render a second donut chart for admission
item distribution. If segment data is also present, render a third donut chart
for segment distribution. Each slice represents one category, labeled with name
and percentage. Include a legend. Title each chart with the breakdown type and
event name (e.g., "Registration Type — Austin Summit 2026",
"Audience Segments — Austin Summit 2026"). For cross-event comparisons, render
one donut per event, side by side, with matching colors across the same
categories.

Do not render a donut chart for a single-category result. Skip the chart and
note: "Only one [registration type / admission item / segment] is present — no
distribution chart to show."

In brief mode (VP call), omit charts unless the user explicitly asks for them.

## Before Delivering Output — Verify All Items

- [ ] Called `insight_event_search` first and resolved to a single event
- [ ] Called `insight_registration_summary` second to determine briefing path
- [ ] Called all required tools for the correct path (full briefing or pre-event)
- [ ] Did NOT fabricate any count, rate, or metric
- [ ] Waitlisted registrants are NOT included in any count
- [ ] Revenue is presented as high-level totals only — no transaction detail
- [ ] Published line chart(s) via Artifact tool for any over-time data
- [ ] Published donut chart(s) via Artifact tool for audience breakdowns
- [ ] Offered exactly one follow-up matched to what was not yet shown
- [ ] Output did NOT skip any section without stating why

DO NOT deliver output until all applicable boxes are checked.

## Few-shot examples

**Happy path — full briefing**
- Input: "How did the Chicago summit go?"
- Resolution: `insight_event_search` returns one match — Chicago Summit 2026
- Event start date: past → full briefing path
- Tool calls: Step 2 calls `insight_registration_summary` first to confirm
  event is past; then fires `insight_registration_over_time`,
  `insight_checkin_over_time`, `insight_registration_summary_by_reg_type`,
  `insight_registration_summary_by_admission_item`, `insight_revenue_summary`,
  `insight_registration_summary_by_session`,
  `insight_session_engagement_details`, and
  `insight_segment_registrant_details` in parallel
- Output: "Chicago Summit 2026 wrapped strong. 387 of 400 registered (97% fill),
  with a 91% check-in rate on event day. Registration revenue: $48,500 received
  (81% of $60,000 goal). Registration pace ran 12% ahead of last year. Audience:
  58% customers, 38% prospects; segments: Enterprise (210), SMB (140), Partner
  (37). Top sessions: Keynote (97% fill), Product Roadmap (89%), Workshop A
  (84%). Want me to pull the full session breakdown?"
  Followed by a line chart of registration over time, a line chart of check-in
  over time, a donut chart of registration type distribution, and a donut chart
  of audience segment distribution — all published via Artifact tool.

**Event not found**
- Input: "How did the Denver Leadership Forum go?"
- `insight_event_search` returns no results.
- Required behavior: "I couldn't find an event matching 'Denver Leadership
  Forum' — can you double-check the name or provide the event code?"

**Ambiguity edge case**
- Input: "How did our summit go?"
- `insight_event_search` returns: Chicago Summit 2026, Austin Summit 2026
- Required behavior: Use AskUserQuestion (or numbered list in Claude.ai chat).
  Do not proceed until the user selects one.

**Brief mode — VP call**
- Input: "My VP is calling in 5 minutes — where do we stand on the Austin Summit?"
- Required behavior: Lead with one sentence, then 3 bullets max. Omit charts.
- Output: "Austin Summit is tracking well — 78% full with 3 weeks to go.
  • 312 of 400 registered, pace running 15% ahead of last year
  • $38,200 received so far (64% of $60,000 goal)
  • Top admission item (Full Conference Pass) at 96% capacity"

**Revenue data unavailable**
- Input: "How did the Chicago summit go?"
- `insight_revenue_summary` returns an access error or empty response.
- Required behavior: Deliver registration, check-in, audience, and session
  sections from tools that succeeded. Then: "Revenue data wasn't available
  for this event — you may need to check permissions or ask for it separately."

**Segment data unavailable**
- Input: "How did the Chicago summit go?"
- `insight_segment_registrant_details` returns no data or an access error.
- Required behavior: Deliver all other sections normally. In the Audience
  section, omit the segment sub-section and note: "Segment data wasn't available
  for this event." Do not offer to hand off to another tool.

🛠️ Generated by AI - edited and modified by a human

