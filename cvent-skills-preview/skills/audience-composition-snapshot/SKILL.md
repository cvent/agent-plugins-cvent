---
name: audience-composition-snapshot
description: "Return a breakdown of who is registered for a Cvent event connected via MCP, covering registration type, admission items/tickets, and audience segments. Use this skill whenever someone asks who is coming to their event, what the attendee mix looks like, which tickets people picked, whether they're getting the right audience, or prompts like: \"Who's actually coming to this event?\", \"Show me a breakdown of who's registered\", \"What are people signing up for most?\", \"How many people picked the workshop option?\", \"Are we getting more customers or prospects?\", \"What does the attendee mix look like?\", or any question about audience composition, segment breakdown, or admission item distribution. Works for upcoming, ongoing and completed events (the live monitoring skill does not cover audience mix, so ongoing events are answered here directly). Do not use for registration pacing, session attendance, or check-in data."
---

Handoff protocol version: 2026-10-13.1

This skill answers audience composition questions for event planners and program
owners preparing logistics, communications, or stakeholder reports. The user
wants to understand who is registered, by registration type, ticket/package
choice, and audience segment, without building a manual report.

Required tools: `find_events`, `get_registration_summary`, `get_segment_registrant_summary`.

## Handoff intake

When invoked from the live monitoring skill, or after the user replies yes to its detailed-review line, reuse the event ID, event name, timezones and permission results already in the conversation. Do not call `find_events` again and do not ask which event. Do not repeat metrics already shown; start from what was not covered. Skip the Event status gate. The chart delivery question still applies.

## Communication contract

- **Before:** Post one line before fetching: "Pulling audience breakdown for
  [event name]..."
- **During:** No mid-workflow updates needed.
- **Chart delivery question:** After the data is retrieved and before any results are written, ask how charts should be delivered (see "Ask before rendering" below). This is a standalone message.
- **After:** Lead with registration type breakdown, then admission items, then
  segments. One notable signal at the close.

## Event status note (ongoing events)

The live monitoring skill (`live-monitoring-engagement-attendee-hub`) does not
cover audience composition, so this skill answers audience questions for
upcoming, ongoing and completed events directly, with no handoff and no
"detailed review" question.

After resolving the event, if `find_events` shows the event is in
progress (start date has passed, end date has not), add one line before the
results: "This event is in progress, so these counts are as of now."

If the user instead asks a check-in, app login, session attendance, Q&A or
polling question about an ongoing event, do not answer it here. Invoke
`live-monitoring-engagement-attendee-hub`. For those same questions on a
completed event, use `event-performance-briefing` (check-in) or
`session-performance-briefing` (sessions).

## Steps

1. **Resolve the event.** Call `find_events` with the event name, code, or
   description the user provides. If no event is named, ask before proceeding.
   If `find_events` returns more than one match, ask the user to choose using your client's interactive choice prompt (or a numbered list if none is available) and present
   the options. Do not guess. *(Data quality guardrail: multiple matches must
   be resolved by the user.)*
   If `find_events` fails with an authentication or scope error but the user supplied an event ID (UUID), proceed using that ID for the remaining tools and mention that the event name could not be confirmed.

2. **Determine what breakdown the user wants.** Match to one or more question
   types. When the question is broad ("who's coming?"), call all three tools
   in parallel.

   - **"Who's coming / what's the mix?"** → call `get_registration_summary`.
     Lead with registrant counts by registration type.

   - **"Which tickets / packages / admission items?"** → call
     `get_registration_summary` with breakdownBy "Admission Item".
     Lead with counts per item sorted by
     volume descending, including capacity fill rate per item if available.

   - **"What segment: customers vs. prospects, etc.?"** → call
     `get_segment_registrant_summary`. Lead with segment-level counts and percentages.
     Do not expose internal segment definitions or targeting configurations.
     *(Policy guardrail: segment membership counts only, no internal logic.)*

3. **Ask how charts should be delivered.** Once data is back and at least one chart will be rendered (see Chart rendering), follow "Ask before rendering: inline or shareable page" below. Do not write results until the user answers.

4. **Synthesize in plain language.** Lead with the direct answer. State counts
   and percentages. Flag one notable pattern (a sold-out admission item,
   a disproportionate segment, an unexpected type skew) in a single sentence.
   *(Capability guardrail: if `MANAGE_AGENDA_AND_FEES` returns an access error,
   stop and tell the user which permission is missing.)*

5. **Render charts** per the Chart rendering section, using the confirmed delivery method.

6. **Offer one follow-up.** E.g., "Want me to pull the registration trend to
   see if the mix has shifted over time?" or "I can show you session sign-ups
   by registration type if you need logistics headcounts."

## Output format

- Counts as integers with percentages: "180 customers (58%), 120 prospects
  (38%), 12 staff (4%)"
- Admission items: sorted by registrant count descending
- Segments: count + percentage, sorted by count descending
- Table column order for multi-row output: Name | Count | % of Total

### Ask before rendering: inline or shareable page (mandatory, every run)

Whenever the response will include at least one chart, you MUST ask the user how to deliver the charts before writing any results. This applies on every run of this skill, including repeat runs in the same session. Never reuse an earlier answer without asking again.

1. Retrieve the data first, but do not write the narrative, tables, or charts yet.
2. Ask using your client's interactive choice prompt if available, as its own standalone message. Question: "How do you want the charts delivered?" Options: "Shareable page (Recommended)" (a published page you can revisit and share) and "Inline in chat" (rendered in the conversation, no shareable link). If the user already chose a method earlier in this session, list that choice first and mark it "(Recommended)" instead.
3. Never bury the question at the end of the narrative or inside a follow-up offer. If no interactive choice prompt is available, send the question as a short standalone text message and stop until the user replies.
4. After the answer, deliver the results and render every chart with the chosen method.
5. If the user has no preference ("you decide", "whatever is easiest"), default to a shareable page.
6. No question is needed when no chart will be rendered (user asked for text or tables only, or the single-category rule below skips every chart).

### Chart rendering

- **Inline in chat:** render using your client's built-in chart or visualization capability.
- **Shareable page:** publish a hosted page, document or equivalent shareable output. Load Chart.js from cdnjs.cloudflare.com using exactly: `<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>`. Wrap every canvas in its own div with an explicit height and `position:relative`, set `maintainAspectRatio: false`, and visually check the rendered result before saying it published.
- Never embed chart code in a markdown code block, substitute an image, or describe a chart instead of rendering it.

Charts to render after the audience mix is delivered:

- Registration type distribution (donut), titled "Registration Type, [event name]".
- Admission item distribution (donut) when admission item data is present.
- Segment distribution (donut) when segment data is present.

Each slice is labeled with name and percentage, with a legend. If the user has a standing preference against pie or donut charts, use a horizontal bar chart of the same categories and counts, and say in one line that you substituted it. Do not render a chart for a single-category result; note "Only one [registration type / admission item / segment] is present, no distribution chart to show."

## Few-shot examples

**Happy path**
- Input: "Who's coming to the Austin Summit?"
- Resolution: `find_events` returns one match: Austin Summit 2026
- Tool calls: `get_registration_summary`,
  `get_segment_registrant_summary` in parallel
- Chart delivery question asked as a standalone message; user picks a method.
- Output: "312 registered. By type: 180 customers (58%), 120 prospects (38%),
  12 staff (4%). Top admission item: Full Conference Pass, 245 registrations
  (96% of capacity). By segment: Enterprise 162 (52%), Mid-Market 97 (31%),
  SMB 53 (17%). Notably, the VIP Workshop is at 100% capacity with a 6-person
  waitlist." Followed by the charts via the chosen method.

**Ambiguity edge case**
- Input: "Show me who's registered for our summit"
- `find_events` returns multiple matches
- Required behavior: Use an interactive choice prompt (or a numbered list if none is available) to list matches. Do not proceed until
  the user selects one.

**Ongoing event, audience question**
- Input: "Who's in the building at the Austin Summit right now?" (event in progress)
- Required behavior: Answer here, with the one-line "in progress, as of now" note.
  If the user meant who has physically arrived, that is check-in: invoke
  `live-monitoring-engagement-attendee-hub` instead.

## Guardrails

| Step | Type | Constraint |
|---|---|---|
| Step 1 | Data quality | Multiple event matches must be resolved by the user, never guess |
| Step 2 | Policy | Never expose segment definitions, targeting logic, or internal audience configurations |
| Step 4 | Policy | Never include individual registrant names, email addresses, or personal details |
| Step 4 | Capability | If `MANAGE_AGENDA_AND_FEES` returns an access error, stop and name the missing permission |
| Step 4 | Policy | Revenue and financial data are out of scope: decline and explain |
| Step 3 | Process | Always ask the chart delivery question before writing results whenever a chart will render |
| Status | Routing | Ongoing-event check-in, app login, session attendance, Q&A and polling questions go to the live monitoring skill, not this one |

🛠️ Generated by AI - edited and modified by a human

