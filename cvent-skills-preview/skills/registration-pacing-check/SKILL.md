---
name: registration-pacing-check
description: "Answer registration pacing questions for a Cvent event connected via MCP. Use this skill whenever someone asks if signups are on track, how registration is trending, whether they'll hit capacity, or what happened to registrations after a specific date. Not for: session attendance or fill rates (use session-performance-briefing), audience composition or segment breakdown (use audience-composition-snapshot), post-event check-in rate analysis (use event-performance-briefing — real-time day-of arrival monitoring is supported here), revenue goals and financial tracking (use event-performance-briefing)."
---

This skill answers registration pacing questions for event planners monitoring
a live registration window. The user wants a fast, calculated answer — current
count vs. capacity, trend over time, pace vs. a prior period — without exporting
data or building a manual report. Replaces a typical 15-minute manual cycle.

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

- **Before:** Post one line before fetching: "Pulling registration data for
  [event name]..."
- **During:** No mid-workflow updates — the workflow is short enough that the
  final answer covers it.
- **After:** Lead with the direct answer to the user's question. State count,
  capacity status, and pace signal in that order.

## Data dictionary

Use this table to resolve alternate user phrasings to the correct Cvent object before querying. When a user's term is ambiguous, ask which they mean before proceeding. Always prefer Cvent terms when querying tools; use common equivalents when responding to the user.

| Cvent Term | Common Equivalent | Also Called | Skill relevance |
|---|---|---|---|
| Registrant | Attendee | Guest, participant, delegate | The people counted in registration totals and pacing curves. |
| Waitlist | Waitlist | Standby list | Registrants queued when an event is at capacity. Reported separately — never folded into registered counts or pace calculations. |
| Capacity | Capacity | Max attendees, seat limit | The maximum registrants allowed for the event. Used to calculate fill rate and spots remaining. |
| Pacing | Pacing | Registration pacing, trend | How registration volume is tracking over time, typically vs. a prior event or target. Core output of `insight_registration_over_time`. |
| Partial Registration | Incomplete registration | Abandoned registration | A registration started but not submitted. Not counted in registered totals — tracked separately. If the user asks about "abandoned registrations," clarify whether they mean pacing drop-off or incomplete submissions. |
| Registration Source | Traffic source | Referral source | How a registrant reached the registration page. Not available through this skill — redirect to the Registration Source report in BYOR. |
| Check-In | Check-in | Badge scan, arrival scan | Physical arrival confirmation at the event. Queried via `insight_checkin_over_time` for day-of events where check-in pacing is relevant alongside registration pacing. |
| Email Send | Email campaign | Email blast, outreach, invitation | A batch email sent to invitees or registrants. Queried via `insight_email_summary` to surface send dates and volumes alongside the registration curve — used to identify whether a spike or slowdown correlates with an email send. Returns sent count, open count, unique click count, and undeliverable count per email type. |

**Disambiguation rules:**
- If the user asks about "abandoned" registrations, confirm whether they mean a drop in registration pace (available here via `insight_registration_over_time`) or actual incomplete/abandoned registration records (a separate report, not available through this skill). If the user asks about check-in rate or revenue, confirm those are out of scope and redirect to the event performance briefing.
- If the user says "guests," confirm what they mean before querying. In Cvent, "guest" has two distinct meanings: (1) a common synonym for any registrant or attendee, and (2) a Guest Registration — a secondary registrant (a +1 or companion) added by a primary registrant. Ask: "By 'guests,' do you mean all registrants, or specifically the companions that primary registrants brought with them?" Pacing counts include guest registrations by default — clarify if the user wants a count that excludes them.

## Required Tools (IN THIS ORDER — DO NOT DEVIATE)

**Step 1 — Event resolution (always first):**
1. `insight_event_search` → resolve the event; do not proceed until one event is confirmed

**Step 2 — Data retrieval (run in parallel after event resolution, based on question type):**

*"Are we on track / will we hit our goal?"*
- `insight_registration_over_time` + `insight_registration_summary`

*"How close are we to full / open spots remaining?"*
- `insight_registration_summary` only

*"What happened after [email / campaign]?" or "Why did registrations spike / drop?"*
- `insight_registration_over_time` + `insight_email_summary`

*"How is check-in going?" (event is live or just wrapped):*
- `insight_checkin_over_time` + `insight_registration_summary`

If any tool returns a connection error or authentication failure, STOP and surface the MCP connection error message. Do NOT skip to the next tool.
If `insight_email_summary` returns no data or an access error, deliver the registration curve only and note the gap — do not hard-stop.

## Steps

1. **Resolve the event.** Call `insight_event_search` with the event name, code,
   or description the user provides. If no event is named, ask before proceeding.
   If `insight_event_search` returns more than one match, use AskUserQuestion to
   present the options (or a numbered list if AskUserQuestion is unavailable) —
   do not guess. If it returns no results, tell the user and stop.
   *(See Guardrails: Event resolution.)*

2. **Determine what the user wants to know.** Match to one of three question
   types and call the appropriate tools. The two insight tools run in parallel
   when both are needed.

   - **"Are we on track / will we hit our goal?"** Call `insight_registration_over_time`
     and `insight_registration_summary` in parallel. Lead with current count vs.
     capacity, then pace vs. prior period.

     After receiving the `insight_registration_over_time` response, check whether
     it includes a prior-period baseline. If it does not, and the user's question
     requires a pace comparison (e.g., "are we ahead of last year?"):
     - Make a second call to `insight_registration_over_time` specifying the prior
       event or prior window as the baseline period.
     - If no prior event or window can be determined, skip the comparison and
       tell the user: "I don't have a prior-year baseline for this event — I can
       show you the trend over the current registration window if that's useful."
     - When computing the delta manually, state the assumption: "I calculated
       this by comparing the current registration count at day [N] to the count
       at the same point in the prior window — this is an approximation."

   - **"How close are we to full / do we have open spots?"** Call
     `insight_registration_summary` only. Lead with total registered, capacity,
     and open spots remaining.

   - **"What happened after [email / send / campaign]?"** Call
     `insight_registration_over_time` and `insight_email_summary` in parallel.
     Use the registration curve to identify acceleration or slowdown, then
     overlay email send dates from `insight_email_summary` to check whether
     spikes correlate with outreach. When both datasets are available, annotate
     the chart with email send dates and note the delta in daily registrations
     in the days immediately before and after each send: "An email went out on
     [date] — registrations jumped from [N] to [M] in the following 48 hours."
     If the user references a specific email or campaign, match it by name or
     date against the `insight_email_summary` results. If `insight_email_summary`
     returns no data or an access error, deliver the registration curve only and
     note: "I couldn't pull email data for this event — I can show you the
     registration trend but can't overlay send dates."
     *(See Guardrails: Email scope.)*

   - **"Why did registrations spike / drop off / slow down?"** Call
     `insight_registration_over_time` and `insight_email_summary` in parallel.
     Identify the inflection point on the curve, then check whether an email
     send preceded it. State the correlation clearly but avoid causal claims:
     "Registrations rose sharply on [date], which followed an email send on
     [date-1]. Whether the email drove the spike would need confirmation."
     If no email send aligns with the inflection, note what the data shows and
     avoid fabricating an explanation.

   - **"How is check-in going / how many have arrived so far?"** (use when the
     event is live or just wrapped — monitoring real-time arrival): Call
     `insight_checkin_over_time` alongside `insight_registration_summary` to
     show arrival count and pacing against the registered base. For post-event
     check-in rate analysis as part of a full event recap, redirect to the
     event performance briefing. *(See Guardrails: Check-in scope.)*

   If they ask about revenue goals or financial tracking, redirect them to the
   event performance briefing. *(See Guardrails: Revenue scope.)*

   **Cross-event comparison:** If the user names a second event, call
   `insight_event_search` to resolve it, then run `insight_registration_over_time`
   and `insight_registration_summary` for both events in parallel. Present count
   vs. capacity and pace figures side by side. Bulk portfolio queries are not
   supported — decline and explain. *(See Guardrails: Cross-event scope.)*

3. **Synthesize the answer.** State the direct answer first, then add supporting
   data. For pace questions, note whether the event is ahead, behind, or tracking
   similarly to the prior period. Flag one notable pattern (capacity risk, sharp
   slowdown, acceleration) in a single sentence — do not bury it. *(See
   Guardrails: Data fabrication, PII policy, Waitlist.)*

4. **Offer one follow-up** matched to what was not yet shown. If the user asked
   about capacity only, offer the trend: "Want me to show how registrations have
   trended over the registration window?" If the user asked about trend only,
   offer capacity status: "Want me to check how many spots are remaining?" If a
   full pacing picture was delivered, offer a cross-event comparison: "Want me
   to compare this pace against a prior event?"

## Guardrails

**Event resolution — Data quality.** Multiple event matches must be resolved by
the user — never guess which event the user means. If `insight_event_search`
returns no results, respond: "I couldn't find an event matching that name or
code — can you double-check the name or provide the event code?" Do not proceed.

**Check-in scope.** Day-of check-in pacing is available through this skill via
`insight_checkin_over_time` when the event is live or has just ended and the
user is monitoring real-time arrival. For full check-in rate analysis as part
of a post-event review, redirect to the event performance briefing: "For a
complete check-in and event health summary, I can pull the full event
performance briefing — want me to?"

**Revenue scope.** Revenue goals, revenue totals, and financial tracking are not
available through this skill. Redirect: "Revenue goal tracking lives in the
event performance briefing — would you like me to pull that instead?"

**Cross-event scope.** Cross-event comparison is supported for one named second
event. Bulk portfolio queries (e.g., "show pacing for all my Q3 events") are
not supported — decline and explain the limitation. If the second event cannot
be resolved, use AskUserQuestion (or a numbered list if unavailable) to clarify.

**Email correlation — Data quality.** `insight_email_summary` returns send
dates and volume counts — it does not prove causation. When annotating a
registration spike with an email send, state the correlation explicitly and
avoid causal language: say "registrations rose after this send" not "this email
drove registrations." If no email data is available, deliver the registration
curve without annotations and note the gap. If email data exists but no send
date aligns with an inflection, say so rather than inventing an explanation for
the pattern.

**Data fabrication — Data quality.** Never fabricate counts or trend data. If a
tool returns no data, say so explicitly rather than estimating.

**PII policy.** Registrant first name, last name, email address, and company
name may be included when the user explicitly asks for a list. In pacing and
trend outputs, default to aggregate counts — do not surface individual details
unless asked.

**Prior-period baseline — Capability.** If a prior-period comparison is needed
but no baseline is available (e.g., first-time event with no history), tell the
user that no comparison baseline is available and offer the current-period trend
only. Never fabricate prior-period data. See Step 2 for the detection and
second-call logic when a baseline is partially available.

**Waitlist — Data quality.** Waitlisted registrants are not counted in
registration totals or capacity fill rates. If waitlist data is present in a
tool response, note it separately: "The event is at capacity with [N] on the
waitlist." Do not fold waitlist counts into registered counts.

## Output format

- Registration count: integer ("312 registrations")
- Capacity: "312 of 400 (78% full), 88 spots remaining"
- Pace: percentage vs. prior period ("running 15% ahead of pace vs. this point
  last year")
- Do not fabricate prior-period data. If no comparable period exists, say so.
- Cross-event comparison: two columns side by side — Event A | Event B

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

Skip charts only when the user explicitly requests text or table output only.
Do not make this judgment call yourself.

After delivering any pacing or trend answer that includes data from
`insight_registration_over_time`, always render a line chart — never a bar
chart or other type, unless the user explicitly requests a different format.

The x-axis is date or time period (days, weeks, or months depending on the
registration window length). The y-axis is cumulative or daily registration
count. Label the x-axis with readable date intervals — do not crowd every data
point. Title the chart with the event name and window (e.g., "Registration
Pacing — Austin Summit 2026").

For cross-event comparisons, plot both events as separate lines on the same
chart with a distinct color per event and a legend. Align the x-axis by days
since registration opened (not calendar date) so the pace curves are directly
comparable.

When `insight_email_summary` data is available, annotate email send dates
directly on the registration curve as vertical dashed lines or markers labeled
with the email name or type (e.g., "Save the Date", "Reminder"). Place the
annotation at the date of the send, not the date of the spike — the visual
relationship between send date and subsequent curve movement is the signal.
If multiple emails were sent, annotate all of them. Do not annotate with
inferred uplift numbers — let the visual speak.

Do not render a line chart when the only data available is a single current
count with no time-series points (e.g., the capacity-only path in Step 2).

## Before Delivering Output — Verify All Items

- [ ] Called `insight_event_search` first and resolved to a single event
- [ ] Called all tools required for the question type (pacing, capacity, email overlay)
- [ ] Did NOT fabricate prior-period data — if no baseline exists, stated that explicitly
- [ ] Email correlation is stated as correlation, not causation
- [ ] Waitlisted registrants are NOT included in pacing counts
- [ ] Published line chart via Artifact tool for any over-time data (unless capacity-only path)
- [ ] Email send dates annotated on chart if `insight_email_summary` succeeded
- [ ] Offered exactly one follow-up matched to what was not yet shown

DO NOT deliver output until all applicable boxes are checked.

## Few-shot examples

**Happy path**
- Input: "How are signups going for the Austin Summit?"
- Resolution: `insight_event_search` returns one match — Austin Summit 2026
- Tool calls: `insight_registration_over_time` + `insight_registration_summary`
  in parallel
- Output: "Austin Summit 2026 has 312 registrations against a capacity of 400
  (78% full, 88 spots remaining). Pace is running 15% ahead of the same point
  last year. Want me to compare this against a prior event, or check how
  registrations have trended over the window?"
  Followed by a line chart of registration over time, published via Artifact tool.

**Cross-event comparison**
- Input: "How does our registration pace for Austin Summit 2026 compare to
  Austin Summit 2025?"
- Resolution: `insight_event_search` returns one match each
- Tool calls: `insight_registration_over_time` + `insight_registration_summary`
  for both events in parallel
- Output: Side-by-side view of count vs. capacity and pace trend for each event.
  Lead with the most notable difference — e.g., "Austin Summit 2026 is running
  15% ahead of where Austin Summit 2025 was at the same point, and is 10
  percentage points closer to capacity."
  Followed by a single line chart with both events plotted, aligned by days
  since registration opened, published via Artifact tool.

**Ambiguity edge case**
- Input: "How are signups going for our summit?"
- `insight_event_search` returns: Austin Summit 2026, Denver Summit 2025,
  Houston Summit 2026
- Required behavior: Use AskUserQuestion (or numbered list in Claude.ai chat) —
  "I found 3 events with 'summit' in the name. Which one?" Do not proceed until
  the user selects one.

**Event not found**
- Input: "How are signups going for the Denver Leadership Forum?"
- `insight_event_search` returns no results.
- Required behavior: "I couldn't find an event matching 'Denver Leadership
  Forum' — can you double-check the name or provide the event code?"

**No prior-period baseline**
- Input: "Are we ahead of pace for the Austin Summit?"
- `insight_registration_over_time` returns current-window data only — this is
  the event's first run with no historical comparison.
- Required behavior: "Austin Summit 2026 has 312 registrations (78% of
  capacity). I don't have a prior-year baseline for this event — I can show
  you the trend over the current registration window if that's useful."
  Followed by a line chart of the current registration window trend, published via Artifact tool.

**Day-of check-in monitoring**
- Input: "How is check-in going at the Austin Summit right now?"
- Event is live (event date is today or just wrapped)
- Tool calls: `insight_checkin_over_time` + `insight_registration_summary`
  in parallel
- Output: "287 attendees have checked in out of 312 registered (92% check-in
  rate). Pace peaked mid-morning and has slowed — 25 registered attendees
  haven't arrived yet." Followed by a line chart of check-in arrivals over time,
  published via Artifact tool.

**Post-event check-in rate analysis — redirect**
- Input: "What was our check-in rate for the Austin Summit last month?"
- User is asking retrospectively as part of an event recap, not monitoring
  live arrival
- Required behavior: "For a full check-in breakdown with pacing trend and
  overall event performance, I can pull the complete event performance briefing
  — want me to?"

**Revenue goal request**
- Input: "Are we on track for our revenue goal for the Austin Summit?"
- Required behavior: "Revenue goal tracking lives in the event performance
  briefing — would you like me to pull that instead?"

🛠️ Generated by AI - edited and modified by a human

