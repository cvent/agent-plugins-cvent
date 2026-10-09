---
name: session-performance-briefing
description: "Return session-level registration, attendance, and engagement data for a Cvent event connected via MCP, including segment x session cross-tabs. Supports single-event queries and side-by-side comparison of two named events. Use this skill whenever someone asks how individual sessions performed, which sessions were most popular, fill rates, attendance numbers, how engaged the audience was, how active attendees were, what the engagement was like, or how a specific audience segment engaged across sessions — including prompts like: \"Which sessions are people actually showing up for?\", \"How did the keynote do?\", \"How engaged was my audience?\", \"How active were attendees?\", \"What was the engagement like?\", \"Give me the engagement summary\", \"How did people interact with sessions?\", or any question about per-session registration counts, fill rates, attendance, or engagement metrics. Do not use for overall event totals, registration pacing, or audience composition."
---

This skill answers session performance questions for event planners and marketers
building post-event recaps or monitoring mid-event attendance and engagement.
Covers registration summary, attendance detail, engagement signals (chat activity,
view counts, poll counts, average watch time, document downloads), and segment x
session cross-tabs showing how each audience segment engaged across sessions.

**Note on scope:** Session attendance (who showed up to a specific session) is
distinct from event check-in (physical arrival at the venue tracked at the event
level). This skill handles session-level attendance. For overall event check-in
rate and check-in trends, use the event performance briefing.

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

- **Before:** Post one line before fetching: "Pulling session data for
  [event name]..."
- **During:** No mid-workflow updates needed for typical session counts. For
  events with 50+ sessions, post: "Retrieving all sessions — this may take
  a moment."
- **After:** Lead with the answer to the specific question asked (top session,
  specific session result, or full ranked list), then any notable signal.

## Data dictionary

Use this table to resolve alternate user phrasings to the correct Cvent object before querying. When a user's term is ambiguous, ask which they mean before proceeding. Always prefer Cvent terms when querying tools; use common equivalents when responding to the user.

| Cvent Term | Common Equivalent | Also Called | Skill relevance |
|---|---|---|---|
| Session | Session | Breakout, workshop, seminar, class | A scheduled activity within the event. The primary unit queried by this skill. |
| Enrollment | Registration (session-level) | Sign-up, booking | A registrant's confirmed spot in a specific session. Counted in fill rate calculations from `insight_registration_summary_by_session`. |
| Waitlist (session) | Session waitlist | Standby | Queue for a session at capacity. Reported separately — never folded into registered or attended counts. |
| Session Track | Track | Content track, stream | Thematic grouping of sessions (e.g., "Marketing Track"). If the user asks about a track, clarify whether they want all sessions in that track or a specific session. |
| Session Category | Category | Session type, format | Classification for sessions (e.g., "Keynote," "Panel," "Workshop"). If the user asks about "all keynotes," resolve to sessions with Session Category = Keynote. |
| Enrollment / Attendance | Attendance | Who showed up, actual attendees | In this skill: enrollment = registered for the session; attendance = actually showed up. These are separate. If a user asks "who attended," confirm whether they mean enrolled or physically present. |
| Session Tracking | Attendance tracking | Scan-in, badge scan | Recording which sessions a registrant attended via badge scanning. Source of actual attendance data in `insight_session_registrant_details`. |
| Engagement Score | Engagement score | Activity score | A metric tracking how actively an attendee participated (sessions, app activity). Returned by `insight_session_engagement_details`; requires Attendee Hub. |
| Attendee Hub | Event app | Mobile app, event portal | Cvent's attendee-facing app. Required for engagement data — `insight_session_engagement_details` needs the `FEATURE_ATTENDEE_HUB` permission. |
| Segment | Audience slice | Filter, audience group | A subset of registrants by shared attributes. Used for segment x session cross-tabs via `insight_segment_registrant_details`. Not the same as Registration Type. |
| Speaker | Speaker | Presenter, facilitator, panelist | A person assigned to present at a session. Speaker-level data (e.g., which sessions a speaker ran) is not available through this skill. |
| Capacity | Capacity | Max attendees, seat limit | The maximum enrollments allowed for a session. Used to calculate fill rate. |

**Disambiguation rules:**
- If the user says "attendance," confirm whether they mean session enrollment (registered for the session) or actual attendance (showed up). These are distinct metrics from different tools.
- If the user asks about a "track" or "category," clarify whether they want aggregate data across all sessions in that track/category, or a specific session within it.
- If the user says "engagement," confirm whether they mean fill rate / attendance (available without Attendee Hub) or engagement signals like chat and watch time (requires Attendee Hub permission).
- If the user says "guests," confirm what they mean before querying. In Cvent, "guest" has two distinct meanings: (1) a common synonym for any registrant or attendee, and (2) a Guest Registration — a secondary registrant (a +1 or companion) added by a primary registrant. Ask: "By 'guests,' do you mean all attendees, or specifically the companions that primary registrants brought with them?" Session attendance counts include guest registrations by default — flag this if the user wants a count that excludes them.

## Required Tools (IN THIS ORDER — DO NOT DEVIATE)

**Step 1 — Event resolution (always first):**
1. `insight_event_search` → resolve the event; do not proceed until one event is confirmed

**Step 2 — Data retrieval (run in parallel after event resolution, based on question type):**

*"Which sessions / how did each session do?"*
- `insight_registration_summary_by_session`

*"How many people actually attended / showed up?"*
- `insight_session_registrant_details`

*"How engaged was my audience / chat, watch time, polls?"*
- `insight_session_engagement_details`

*"Which sessions did [segment] attend?"*
- `insight_session_registrant_details` + `insight_segment_registrant_details`

*Broad question ("give me the session numbers" / "how engaged was my audience"):*
- `insight_registration_summary_by_session`
- `insight_session_registrant_details`
- `insight_session_engagement_details`

If any tool returns a connection error or authentication failure, STOP and surface the MCP connection error message. Do NOT skip to the next tool.
If `insight_session_engagement_details` returns a `FEATURE_ATTENDEE_HUB` error, degrade gracefully per Guardrails and continue with the other tools.

## Steps

1. **Resolve the event.** Call `insight_event_search` with the event name, code,
   or description the user provides. If no event is named, ask before proceeding.
   If `insight_event_search` returns more than one match, use AskUserQuestion to
   present the options (or a numbered list if AskUserQuestion is unavailable) —
   do not guess. If it returns no results, tell the user and stop.
   *(See Guardrails: Event resolution.)*

2. **Determine what the user needs.** Match to one or more question types and
   call all needed tools in parallel after event resolution.

   - **"Which sessions / how did each session do?"** Call
     `insight_registration_summary_by_session`. Returns registrations, capacity,
     and fill rate per session. Rank by fill rate to surface top and bottom
     performers.

   - **"How many people actually attended / showed up?"** Call
     `insight_session_registrant_details`. Returns actual attendance counts and
     participation metrics per session.

   - **"How engaged was my audience / which sessions kept people engaged / chat, watch time, polls?"**
     Call `insight_session_engagement_details`. Returns chat activity, view counts,
     poll and Q&A counts, average watch time, and document downloads per session.
     This is the primary tool for any question about audience engagement, activity
     level, interaction, or participation quality — not just fill rate.
     *(See Guardrails: Engagement permission.)*

   - **"Which sessions did [segment] attend / session attendance by segment?"**
     Call `insight_session_registrant_details` and `insight_segment_registrant_details`
     in parallel.

     To produce the segment x session cross-tab, both responses must share a
     common identifier for each registrant (such as registrant ID or email).
     Use that identifier to join the two datasets: for each session, count how
     many attendees appear in each segment's membership list.

     If the tool responses do not include a joinable identifier, the cross-tab
     cannot be computed accurately. In that case, present per-session attendance
     totals and per-segment membership counts as two separate tables, and note:
     "I wasn't able to cross-reference session attendance with segment membership
     directly — the data connection doesn't expose a shared identifier to join
     them. Here's what I have separately for each." Do not fabricate intersection
     counts.

     When the join succeeds, present the result as:
     Session Name | Segment | Attendee Count | % of Segment Total
     (% of Segment Total = attendees from that segment in that session divided by total
     members of that segment across all sessions)
     *(See Guardrails: Segment policy.)*

   When the question is broad ("give me the session numbers" or "how engaged was
   my audience"), call `insight_registration_summary_by_session`,
   `insight_session_registrant_details`, and `insight_session_engagement_details`
   in parallel and present a unified view.

   If the user asks about revenue by session or event check-in, redirect them.
   *(See Guardrails: Revenue scope, Revenue-session scope, Check-in scope.)*

   **Cross-event comparison:** If the user names a second event, call
   `insight_event_search` to resolve it, then run the full session tool set for
   both events in parallel. Bulk portfolio queries are not supported — decline
   and explain. *(See Guardrails: Cross-event scope.)*

3. **Synthesize in plain language.** Lead with the direct answer — top session,
   fill rate spread, or the specific session asked about. For recap requests,
   present a ranked table (top 10 sessions; add "and N more" if additional).
   Call out one notable pattern in a single sentence. *(See Guardrails: Data
   fabrication, PII policy, Waitlist.)*

4. **Offer one follow-up** matched to what was not yet shown. If engagement data
   was not included: "Want me to add engagement signals — chat activity, watch
   time, and poll counts — for these sessions?" If segment data was not shown:
   "Want me to show how each audience segment distributed across these sessions?"
   If a full session picture was delivered, offer a cross-event comparison.

## Guardrails

**Event resolution — Data quality.** Multiple event matches must be resolved by
the user — never guess which event the user means. If `insight_event_search`
returns no results, respond: "I couldn't find an event matching that name or
code — can you double-check the name or provide the event code?" Do not proceed.

**Segment policy.** Never expose segment targeting logic or membership criteria.
Return counts only. Segment x session cross-tabs present aggregate counts per
segment per session — not individual registrant details unless explicitly
requested.

**Engagement permission — Capability.** `insight_session_engagement_details`
requires `FEATURE_ATTENDEE_HUB`. If that permission returns an access error,
deliver fill rates and attendance from the other tools and note: "Engagement
signals (chat, watch time, polls) aren't available for this event — Attendee
Hub may not be enabled. Contact your Cvent account admin to confirm."
Do not hard-stop. For cross-event comparisons, degrade gracefully per event if
the permission is missing for either.

**Revenue scope.** If the user asks about revenue, ticket pricing, or how much
a session generated financially, decline and redirect: "Revenue data isn't
available through this skill. For registration revenue totals, use the event
performance briefing."

**Revenue-session scope.** If the user asks which sessions drove the most
revenue, how much a specific session earned, or how paid registrations break
down by session, respond: "Session-level revenue breakdown isn't available
through this connection. The event performance briefing can show overall
registration revenue totals."

**Check-in scope.** Overall event check-in rate and check-in trends are tracked
at the event level, not the session level. Redirect: "Overall event check-in
rate lives in the event performance briefing — would you like me to pull that
instead?"

**Cross-event scope.** Cross-event comparison is supported for one named second
event. Bulk portfolio queries (e.g., "show sessions for all Q3 events") are not
supported — decline and explain the limitation.

**Data fabrication — Data quality.** Never fabricate session counts, fill rates,
or cross-tab intersection counts. If a tool returns no data for a session, say
so: "No attendance data is available for [session name]." If a cross-tab join
is not possible, present the data separately and say so explicitly — do not
estimate intersection counts.

**PII policy.** Attendee first name, last name, email address, and company name
may be included when the user explicitly asks for a list. In summary and table
outputs, default to aggregate counts — do not surface individual details unless
asked.

**Waitlist — Data quality.** Waitlisted registrants are not counted in session
registration totals or fill rates. If waitlist data is present in a tool
response, note it separately: "The [session] is at capacity with [N] on the
waitlist." Do not fold waitlist counts into registered or attended counts.

## Output format

- Table column order: Session Name | Registered | Attended | Fill Rate |
  Engagement Score (include only if `insight_session_engagement_details`
  succeeded)
- Segment x session table: Session Name | Segment | Attendee Count | % of Segment
- Sort: fill rate descending by default
- Counts: integers ("142 attended")
- Fill rate: percentage ("89%")
- Truncation: show top 10 sessions; append "and N more sessions — ask me to
  show the full list" if there are additional
- Cross-event comparison: columns per event side by side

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

**Donut charts — segment distribution data.** When a segment x session cross-tab
is delivered and the join succeeds, always render a donut chart for each session
showing how that session's attendees break down by segment. Label each slice with
the segment name and percentage. Title the chart with the session name (e.g.,
"Keynote — Attendees by Segment"). If there are more than 8 sessions, render
donuts only for the top 5 sessions by fill rate and note: "Segment distribution
charts shown for the top 5 sessions by fill rate — ask for others by name."

Also render a donut chart for any other breakdown by a categorical dimension
returned in this skill's data — for example, session category distribution
(how many sessions are Keynotes vs. Panels vs. Workshops), or attendee mix
broken down by any available contact field across all sessions.

**No over-time line charts in this skill.** Registration and attendance data in
this skill is presented at the session level, not over time. Do not render a
time-series line chart unless the data explicitly includes a time dimension
(e.g., mid-event attendance accumulating across check-in timestamps). If such
time-series data is present, render a line chart with time on the x-axis and
cumulative attendance on the y-axis, titled with the session name.

Do not render a donut chart for a single-segment or single-category result.
Skip the chart and note: "Only one segment is represented — no distribution
chart to show."

## Before Delivering Output — Verify All Items

- [ ] Called `insight_event_search` first and resolved to a single event
- [ ] Called all tools required for the question type (fill rate, attendance, engagement)
- [ ] Did NOT fabricate session counts, fill rates, or cross-tab intersection counts
- [ ] Waitlisted registrants are NOT included in session counts or fill rates
- [ ] Published donut chart(s) via Artifact tool for segment distribution (when join succeeded)
- [ ] Did NOT render a time-series line chart unless time-dimension data was present
- [ ] Engagement data absence was noted if `FEATURE_ATTENDEE_HUB` failed
- [ ] Offered exactly one follow-up matched to what was not yet shown

DO NOT deliver output until all applicable boxes are checked.

## Few-shot examples

**Happy path**
- Input: "How did the sessions perform at the Austin Summit?"
- Resolution: `insight_event_search` returns one match — Austin Summit 2026
- Tool calls: `insight_registration_summary_by_session`,
  `insight_session_registrant_details`, `insight_session_engagement_details`
  in parallel
- Output: Ranked table of top sessions by fill rate with engagement scores.
  Lead: "The keynote led with a 97% fill rate and 381 attendees. Afternoon
  breakouts averaged 68% fill. The Product Roadmap session had the highest
  engagement score (chat activity, polls, and watch time)."
  Followed by a donut chart for session category distribution, published via Artifact tool.

**Audience engagement question**
- Input: "How engaged was my audience at the Austin Summit?"
- Resolution: `insight_event_search` returns one match — Austin Summit 2026
- Tool calls: `insight_registration_summary_by_session`,
  `insight_session_registrant_details`, `insight_session_engagement_details`
  in parallel
- Output: Lead with overall engagement picture — which sessions had the highest
  engagement scores, what the activity signals were (chat, polls, Q&A, watch
  time), and how attendance compared to registration. Flag any sessions with
  high registration but low engagement, or small sessions with unusually high
  engagement scores.

**Segment x session cross-tab**
- Input: "Which sessions did the Enterprise segment attend at the Austin Summit?"
- Tool calls: `insight_session_registrant_details` +
  `insight_segment_registrant_details` in parallel
- Join succeeds: present cross-tab table showing Enterprise attendee count and
  % of total Enterprise registrants per session. Lead with sessions where
  Enterprise participation was highest. Render a donut chart for each of the
  top sessions showing segment distribution, published via Artifact tool.
- Join fails (no shared identifier): "I wasn't able to cross-reference session
  attendance with segment membership directly — the data connection doesn't
  expose a shared identifier to join them. Here's what I have separately:"
  Present per-session totals and per-segment counts as two separate tables.

**Cross-event comparison**
- Input: "How did Austin Summit 2026 sessions compare to Austin Summit 2025?"
- Resolution: `insight_event_search` returns one match each
- Tool calls: All three session tools for both events in parallel
- Output: Side-by-side table of fill rates, attendance, and engagement by
  session for each year. Lead with the most notable shift.

**Ambiguity edge case**
- Input: "How did the keynote do at our summit?"
- `insight_event_search` returns multiple matches
- Required behavior: Use AskUserQuestion (or numbered list in Claude.ai chat)
  to list matches. Do not proceed until the user selects one.

**Event not found**
- Input: "How did sessions perform at the Denver Leadership Forum?"
- `insight_event_search` returns no results.
- Required behavior: "I couldn't find an event matching 'Denver Leadership
  Forum' — can you double-check the name or provide the event code?"

**Engagement request — permission missing**
- Input: "Which sessions kept people most engaged at the Austin Summit?"
- `insight_session_engagement_details` returns a FEATURE_ATTENDEE_HUB access
  error.
- Required behavior: Deliver fill rates and attendance from the other two
  tools, then note: "Engagement signals (chat, watch time, polls) aren't
  available for this event — Attendee Hub may not be enabled. Contact your
  Cvent account admin to confirm. Here's what I have on fill rates and
  attendance."

🛠️ Generated by AI - edited and modified by a human

