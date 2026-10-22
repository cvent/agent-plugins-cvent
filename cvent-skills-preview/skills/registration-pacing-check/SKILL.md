---
name: registration-pacing-check
description: "Answer registration pacing questions for a Cvent event connected via MCP. Use this skill whenever someone asks if signups are on track, how registration is trending, whether they'll hit capacity, or what happened to registrations after a specific date. Works for upcoming, ongoing and completed events. Not for: check-in questions (ongoing events use live-monitoring-engagement-attendee-hub; completed events use event-performance-briefing), session attendance or fill rates (use session-performance-briefing), audience composition or segment breakdown (use audience-composition-snapshot), revenue goals and financial tracking (use event-performance-briefing)."
---

Handoff protocol version: 2026-10-13.1

This skill answers registration pacing questions for event planners monitoring
a registration window. The user wants a fast, calculated answer: current
count vs. capacity, trend over time, pace vs. a prior period, without exporting
data or building a manual report. Replaces a typical 15-minute manual cycle.

> **Interface note:** Wherever this skill asks the user to choose (event disambiguation, chart delivery), use your client's interactive choice prompt if it has one. Otherwise present the options as a numbered list in a standalone message and wait for the reply before proceeding.

## Handoff intake

When invoked from the live monitoring skill, or after the user replies yes to its detailed-review line, reuse the event ID, event name, timezones and permission results already in the conversation. Do not call `find_events` again and do not ask which event. Do not repeat metrics already shown; start from what was not covered. Skip the Event status gate. The chart delivery question still applies.

## MCP connection check

Before starting any tool call, check that the Cvent MCP is reachable. If any
tool returns a connection error, authentication failure, or no response at all
(as distinct from an empty dataset), stop immediately and surface this message:

> "It looks like the Cvent data connection isn't active for this session. To
> use this skill, your administrator needs to enable the Cvent MCP integration.
> Once it's connected, I can pull live event data for you."

Do not silently skip the step, retry in a loop, or return a generic tool error
to the user.

**Exception:** If only `find_events` fails with an authentication or scope error and the user supplied an event ID (UUID), do not stop. Proceed with that event ID for the remaining tools, and say the event name could not be confirmed. If any other tool fails with an authentication error, stop and surface the message above.

## Instruction Compliance

This skill requires exact adherence to these instructions. You must not:
- Make judgment calls about what to include or exclude from the output
- Substitute one tool for another
- Skip chart rendering because you think a table is sufficient
- Deviate from the output template or section order
- Render charts as code blocks, images, or descriptions instead of a real rendered visual (inline or shareable page)
- Skip asking the user, on every run that will render a chart and before writing any results, whether they want charts inline in the chat or as a shareable page
- Put the chart delivery question at the end of a narrative or inside a follow-up offer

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
- **Chart delivery question:** After data is retrieved and before any results are written, ask how charts should be delivered (see "Ask before rendering"). Standalone message, every run that will render a chart.
- **After:** Lead with the direct answer to the user's question. State count,
  capacity status, and pace signal in that order.

## Event status gate (run right after event resolution)

Skip this gate if the user named this skill or asked for a "full report".

1. **Determine status.** Read the event start and end dates from the
   `find_events` result. If the end date is not returned, use the
   start date from `get_registration_summary` and ask the user whether the
   event is still running before assuming it is complete.
   - Upcoming: now is before start.
   - Ongoing: now is between start and end (event timezone).
   - Completed: now is after end.
2. **Pacing and capacity questions** (anything this skill's
   Step 2 answers other than check-in): continue as written for upcoming,
   ongoing and completed events. The live monitoring skill does not cover
   registration pacing, so there is no handoff. For an ongoing event, add one
   line: "This event is in progress, so these numbers are as of now."
3. **Check-in questions** ("how is check-in going", "how many have arrived"):
   - Ongoing event: do not answer here. Invoke
     `live-monitoring-engagement-attendee-hub`, deliver its answer. That
     answer already ends with the inline detailed-review offer, so do not ask
     a second question. If the user replies yes, pick the skill by context:
     pacing or registration trend stays
     here, who is coming or ticket mix goes to `audience-composition-snapshot`,
     sessions or engagement goes to `session-performance-briefing`,
     general health goes to `event-performance-briefing`. If the
     context does not make the choice clear, ask which of the four.
   - Completed event: redirect to `event-performance-briefing`.
   - Upcoming event: say there are no check-ins yet and offer the pacing view.
4. If the live monitoring skill fails on permissions (it needs Manage Invitee
   and Attendee Hub), say so and offer the event performance briefing instead.

## Data dictionary

Use this table to resolve alternate user phrasings to the correct Cvent object before querying. When a user's term is ambiguous, ask which they mean before proceeding. Always prefer Cvent terms when querying tools; use common equivalents when responding to the user.

| Cvent Term | Common Equivalent | Also Called | Skill relevance |
|---|---|---|---|
| Registrant | Attendee | Guest, participant, delegate | The people counted in registration totals and pacing curves. |
| Waitlist | Waitlist | Standby list | Registrants queued when an event is at capacity. Reported separately — never folded into registered counts or pace calculations. |
| Capacity | Capacity | Max attendees, seat limit | The maximum registrants allowed for the event. Used to calculate fill rate and spots remaining. |
| Pacing | Pacing | Registration pacing, trend | How registration volume is tracking over time, typically vs. a prior event or target. Core output of `get_registration_over_time`. |
| Partial Registration | Incomplete registration | Abandoned registration | A registration started but not submitted. Not counted in registered totals — tracked separately. If the user asks about "abandoned registrations," clarify whether they mean pacing drop-off or incomplete submissions. |
| Registration Source | Traffic source | Referral source | How a registrant reached the registration page. Not available through this skill — redirect to the Registration Source report in BYOR. |
| Check-In | Check-in | Badge scan, arrival scan | Physical arrival confirmation at the event. Not answered by this skill. See the Event status gate. |

**Disambiguation rules:**
- If the user asks about "abandoned" registrations, confirm whether they mean a drop in registration pace (available here via `get_registration_over_time`) or actual incomplete/abandoned registration records (a separate report, not available through this skill). If the user asks about check-in rate or revenue, confirm those are out of scope and route them per the Event status gate (check-in) or to the event performance briefing (revenue).
- If the user says "guests," confirm what they mean before querying. In Cvent, "guest" has two distinct meanings: (1) a common synonym for any registrant or attendee, and (2) a Guest Registration — a secondary registrant (a +1 or companion) added by a primary registrant. Ask: "By 'guests,' do you mean all registrants, or specifically the companions that primary registrants brought with them?" Pacing counts include guest registrations by default — clarify if the user wants a count that excludes them.
- Cvent's official definition of "Attendee" is broader than "Registrant" alone: it can also cover an invitee who hasn't yet completed registration. This skill treats Attendee = Registrant for query resolution, which is correct for reporting purposes, but if a user's question implies invitee-level activity, confirm they mean registrants before running registration-based tools.

## Required Tools (IN THIS ORDER — DO NOT DEVIATE)

**Step 1 — Event resolution (always first):**
1. `find_events` → resolve the event; do not proceed until one event is confirmed (or, if the lookup fails with an authentication or scope error and the user supplied an event ID, proceed with that ID)

**Step 2 — Data retrieval (run in parallel after event resolution and the Event status gate, based on question type):**

*"Are we on track / will we hit our goal?"*
- `get_registration_over_time` + `get_registration_summary`

*"How close are we to full / open spots remaining?"*
- `get_registration_summary` only

*"Why did registrations spike / drop?"*
- `get_registration_over_time` only

*Check-in questions:* not answered here. Follow the Event status gate.

If any tool returns a connection error or authentication failure, STOP and surface the MCP connection error message (except the `find_events` exception above). Do NOT skip to the next tool.

## Steps

1. **Resolve the event.** Call `find_events` with the event name, code,
   or description the user provides. If no event is named, ask before proceeding.
   If `find_events` returns more than one match, ask the user to choose using your client's interactive choice prompt
   (or a numbered list if none is available) —
   do not guess. If it returns no results, tell the user and stop.
   *(See Guardrails: Event resolution.)*

   Then run the **Event status gate** above.

2. **Determine what the user wants to know.** Match to one of three question
   types and call the appropriate tools. The two insight tools run in parallel
   when both are needed.

   - **"Are we on track / will we hit our goal?"** Call `get_registration_over_time`
     and `get_registration_summary` in parallel. Lead with current count vs.
     capacity, then pace vs. prior period.

     After receiving the `get_registration_over_time` response, check whether
     it includes a prior-period baseline. If it does not, and the user's question
     requires a pace comparison (e.g., "are we ahead of last year?"):
     - Make a second call to `get_registration_over_time` specifying the prior
       event or prior window as the baseline period.
     - If no prior event or window can be determined, skip the comparison and
       tell the user: "I don't have a prior-year baseline for this event — I can
       show you the trend over the current registration window if that's useful."
     - When computing the delta manually, state the assumption: "I calculated
       this by comparing the current registration count at day [N] to the count
       at the same point in the prior window — this is an approximation."

   - **"How close are we to full / do we have open spots?"** Call
     `get_registration_summary` only. Lead with total registered, capacity,
     and open spots remaining.

   - **"Why did registrations spike / drop off / slow down?"** Call
     `get_registration_over_time`. Identify the inflection point on the curve
     and report when it happened and how large the change was: "Registrations
     rose from [N] to [M] per day starting [date]." Do not offer a cause.
     This skill shows when the pattern changed, not why.

   - **Check-in questions.** Handled by the Event status gate, not here.

   If they ask about revenue goals or financial tracking, redirect them to the
   event performance briefing. *(See Guardrails: Revenue scope.)*

   **Cross-event comparison:** If the user names a second event, call
   `find_events` to resolve it, then run `get_registration_over_time`
   and `get_registration_summary` for both events in parallel. Present count
   vs. capacity and pace figures side by side. Bulk portfolio queries are not
   supported — decline and explain. *(See Guardrails: Cross-event scope.)*

3. **Chart delivery gate.** If the answer will include a chart (any answer that uses `get_registration_over_time` data), follow "Ask before rendering: inline or shareable page" below now, before writing any results. Do not continue until the user answers. Skip this gate only on the capacity-only path or when the user asked for text or tables only.

4. **Synthesize the answer.** State the direct answer first, then add supporting
   data. For pace questions, note whether the event is ahead, behind, or tracking
   similarly to the prior period. Flag one notable pattern (capacity risk, sharp
   slowdown, acceleration) in a single sentence — do not bury it. *(See
   Guardrails: Data fabrication, PII policy, Waitlist.)*

5. **Offer one follow-up** matched to what was not yet shown. If the user asked
   about capacity only, offer the trend: "Want me to show how registrations have
   trended over the registration window?" If the user asked about trend only,
   offer capacity status: "Want me to check how many spots are remaining?" If a
   full pacing picture was delivered, offer a cross-event comparison: "Want me
   to compare this pace against a prior event?"

## Guardrails

**Event resolution — Data quality.** Multiple event matches must be resolved by
the user — never guess which event the user means. If `find_events`
returns no results, respond: "I couldn't find an event matching that name or
code — can you double-check the name or provide the event code?" Do not proceed.

**Check-in scope.** This skill does not answer check-in questions. For an
ongoing event, invoke `live-monitoring-engagement-attendee-hub`. For a completed
event, redirect: "For a complete check-in and event health summary, I can pull
the full event performance briefing — want me to?"

**Revenue scope.** Revenue goals, revenue totals, and financial tracking are not
available through this skill. Redirect: "Revenue goal tracking lives in the
event performance briefing — would you like me to pull that instead?"

**Cross-event scope.** Cross-event comparison is supported for one named second
event. Bulk portfolio queries (e.g., "show pacing for all my Q3 events") are
not supported — decline and explain the limitation. If the second event cannot
be resolved, use your client's interactive choice prompt (or a numbered list if none is available) to clarify.

**Out of scope: emails and campaigns.** Email and campaign analysis is not
covered by this skill, by design. If the user asks about email sends, open
rates, campaign impact, or "what happened after [email / campaign]", say:
"Email and campaign questions aren't covered by this skill." Do not call any
email tool, do not infer email effects from the registration curve, and do not
suggest where else to look. Continue to answer any pacing or capacity part of
the same question.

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

### Ask before rendering: inline or shareable page (mandatory, every run)

Whenever the response will include at least one chart, you MUST ask the user how to deliver the charts before writing any results. This applies on every run of this skill, including repeat runs in the same session. Never reuse an earlier answer without asking again.

1. Retrieve the data first, but do not write the narrative, tables, or charts yet.
2. Ask using your client's interactive choice prompt if available, as its own standalone message. Question: "How do you want the charts delivered?" Options: "Shareable page (Recommended)" (a published page you can revisit and share) and "Inline in chat" (rendered in the conversation, no shareable link). If the user already chose a method earlier in this session, list that choice first and mark it "(Recommended)" instead.
3. Never bury the question at the end of the narrative or inside a follow-up offer. If no interactive choice prompt is available, send the question as a short standalone text message and stop until the user replies.
4. After the answer, deliver the results and render every chart with the chosen method.
5. If the user has no preference ("you decide", "whatever is easiest"), default to a shareable page.
6. No question is needed when no chart will be rendered (capacity-only path, or the user asked for text or tables only).

- **Inline in chat:** render using your client's built-in chart or visualization capability so the
  chart appears directly in the conversation with no separate shareable link.
- **Shareable page:** publish a hosted page, document or equivalent shareable output, per the Chart rendering
  section below — produces a shareable, revisitable page.

### Chart rendering (NON-NEGOTIABLE)

REQUIRED: Publish all charts using the delivery method confirmed with the user
above — inline via your client's built-in chart or visualization capability, or a shareable page.
- Do NOT embed Chart.js code in a markdown code block.
- Do NOT produce a PNG or image as a substitute.
- Do NOT provide code for the user to run themselves.
- Do NOT describe what the chart would look like instead of rendering it.
- CONSEQUENCE: Do not deliver the skill output until all required charts are rendered via the confirmed method.

If the confirmed method is a shareable page and no way to publish one is available in
this session, STOP and state:
"Chart rendering requires a way to publish a shareable page, which isn't available in this
session. I can deliver the data as a table instead — want me to proceed that way?"

The Chart.js loading instructions below apply to the shareable page path only. For
the inline path, follow your client's chart guidance for its built-in visualization capability.

Load Chart.js from cdnjs.cloudflare.com inside the shareable page's HTML using this exact, verified script tag:
`<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>`
Do not load Chart.js or any other library from any other host, and do not substitute a different version number or change the path casing without first confirming the exact URL resolves (open it, or check the library's page on cdnjs.com). cdnjs paths are case-sensitive: the library folder is `Chart.js` (capital C), not `chart.js`. An invalid version number or wrong casing 404s silently — the script never loads, `Chart` stays undefined, and the canvas renders blank with no visible error to the assistant or the user. If unsure whether a version exists, use the pinned 4.4.1 build above rather than guessing a newer one. Before telling the user a chart was published, confirm the page's HTML contains this exact script tag.

Skip charts only when the user explicitly requests text or table output only.
Do not make this judgment call yourself.

After delivering any pacing or trend answer that includes data from
`get_registration_over_time`, always render a line chart — never a bar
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

Do not render a line chart when the only data available is a single current
count with no time-series points (e.g., the capacity-only path in Step 2).

## Before Delivering Output — Verify All Items

- [ ] Called `find_events` first and resolved to a single event (or proceeded on the supplied event ID after an auth or scope failure, and said the name was unconfirmed)
- [ ] Ran the Event status gate and routed any check-in question correctly
- [ ] Called all tools required for the question type (pacing, capacity)
- [ ] Did NOT fabricate prior-period data — if no baseline exists, stated that explicitly
- [ ] Did not answer or speculate on email or campaign questions; stated they are not covered
- [ ] Waitlisted registrants are NOT included in pacing counts
- [ ] Asked the user (inline vs. shareable page) in a standalone message BEFORE writing any results, on this run, whenever a chart was to be rendered
- [ ] Published line chart via the confirmed delivery method for any over-time data (unless capacity-only path)
- [ ] Offered exactly one follow-up matched to what was not yet shown

DO NOT deliver output until all applicable boxes are checked.

## Few-shot examples

**Happy path**
- Input: "How are signups going for the Austin Summit?"
- Resolution: `find_events` returns one match — Austin Summit 2026
- Tool calls: `get_registration_over_time` + `get_registration_summary`
  in parallel
- Chart delivery question asked as a standalone message; user picks a method.
- Output: "Austin Summit 2026 has 312 registrations against a capacity of 400
  (78% full, 88 spots remaining). Pace is running 15% ahead of the same point
  last year. Want me to compare this against a prior event, or check how
  registrations have trended over the window?"
  Followed by a line chart of registration over time, published via the confirmed delivery method.

**Cross-event comparison**
- Input: "How does our registration pace for Austin Summit 2026 compare to
  Austin Summit 2025?"
- Resolution: `find_events` returns one match each
- Tool calls: `get_registration_over_time` + `get_registration_summary`
  for both events in parallel
- Output: Side-by-side view of count vs. capacity and pace trend for each event.
  Lead with the most notable difference — e.g., "Austin Summit 2026 is running
  15% ahead of where Austin Summit 2025 was at the same point, and is 10
  percentage points closer to capacity."
  Followed by a single line chart with both events plotted, aligned by days
  since registration opened, published via the confirmed delivery method.

**Ambiguity edge case**
- Input: "How are signups going for our summit?"
- `find_events` returns: Austin Summit 2026, Denver Summit 2025,
  Houston Summit 2026
- Required behavior: Use an interactive choice prompt (or a numbered list if none is available) —
  "I found 3 events with 'summit' in the name. Which one?" Do not proceed until
  the user selects one.

**Event not found**
- Input: "How are signups going for the Denver Leadership Forum?"
- `find_events` returns no results.
- Required behavior: "I couldn't find an event matching 'Denver Leadership
  Forum' — can you double-check the name or provide the event code?"

**No prior-period baseline**
- Input: "Are we ahead of pace for the Austin Summit?"
- `get_registration_over_time` returns current-window data only — this is
  the event's first run with no historical comparison.
- Required behavior: "Austin Summit 2026 has 312 registrations (78% of
  capacity). I don't have a prior-year baseline for this event — I can show
  you the trend over the current registration window if that's useful."
  Followed by a line chart of the current registration window trend, published via the confirmed delivery method.

**Ongoing event, check-in question**
- Input: "How is check-in going at the Austin Summit right now?"
- Event is in progress.
- Required behavior: Do not call `get_checkin_over_time` here. Invoke
  `live-monitoring-engagement-attendee-hub`, deliver its answer, which ends with the inline detailed-review offer, so do not ask a second question. On yes, route by context.

**Ongoing event, pacing question**
- Input: "Are registrations still coming in for the Austin Summit?" (event in progress)
- Required behavior: Answer here with the registration curve and capacity, plus
  the one-line "in progress, as of now" note. No handoff.

**Completed event, check-in question**
- Input: "What was our check-in rate for the Austin Summit last month?"
- Required behavior: "For a full check-in breakdown with pacing trend and
  overall event performance, I can pull the complete event performance briefing
  — want me to?"

**Revenue goal request**
- Input: "Are we on track for our revenue goal for the Austin Summit?"
- Required behavior: "Revenue goal tracking lives in the event performance
  briefing — would you like me to pull that instead?"

🛠️ Generated by AI - edited and modified by a human

