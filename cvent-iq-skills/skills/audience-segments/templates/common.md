# Common templates

The output conventions every reply follows are in references/output-conventions.md. They are not repeated here. This file holds the shared layouts: candidate lists, clarifying questions, lock lines and the line for optional tools.

## Candidate list (Common Step 1, several events)

```
I found 2 events matching "Summit". Which one?
| # | Event | Starts | Status |
| --- | --- | --- | --- |
| 1 | Annual Summit 2026 | Nov 10, 2026 | Upcoming |
| 2 | Partner Summit 2026 | Mar 3, 2026 | Completed |
```

As a choice prompt: label = event title, description = `Starts [date] · [status]`.

## Segment candidates (Common Step 2, several segments)

```
3 segments in Annual Summit 2026 match "VIP". Which one?
| # | Segment | Type |
| --- | --- | --- |
| 1 | Speakers and VIPs | Rule-based |
| 2 | VIP Guests | Manual |
| 3 | Exec Lounge Access | Manual |
```

As a choice prompt: label = segment name, description = type.

## Attendee candidates (Common Step 3, several attendees)

```
I found 2 people in Annual Summit 2026 who could be "Jordan Lee". Which one?
| # | Name | Email | Company |
| --- | --- | --- | --- |
| 1 | Jordan Lee | jordan@example.com | Acme |
| 2 | Jordan Lee-Park | j.leepark@example.org | Globex |
```

As a choice prompt: label = name, description = `email · company`.

## Field candidates (Builder SB01, Editor R3)

```
"Executives" could mean a few things in this event. Which one?
1. Job Level (contact field): Director, VP, C-Suite, Manager, Individual Contributor
2. Job Title (contact field): free text; I'd match "Director", "VP", "Chief" as contains
3. Registration Type: Attendee, Speaker, VIP, Sponsor, APAC Partners
```

As a choice prompt: label = the field, with its category in brackets when it helps, description = the values or the matching approach. Never more than three options plus Other.

When one brief has two or more unclear words, ask about them together in one prompt, up to four questions, one per word (Output conventions, rule 10):

```
Two words in your brief could mean more than one thing in this event.

"Executives"
1. Job Level (contact field): Director, VP, C-Suite
2. Job Title (contact field): contains "Director", "VP" or "Chief"
3. Registration Type: VIP

"Partners"
1. Registration Type: APAC Partners
2. Company Type (contact field): Partner
```

Without a choice prompt the planner answers with one number per word, in order ("1, 2"). This is the only layout with more than one numbered list, and it is only ever a question.

## Intent clarification (router, 0 or 2+ matches)

```
I can help with segments in Annual Summit 2026 in a few ways. Which do you mean?
1. Find out which segments Jordan is in, and why
2. Create a new segment
3. Create a segment from activity (no sessions, not attended, participants and no-shows)
4. Change an existing segment's rules
```

Keep the event and any person or segment named in the prompt for the chosen intent. Option 4 reads `Change an existing segment's rules or members` only when `update_segment_members` is in the connection.

## Segment for an email or content (Explainer E4)

```
Which segment does the VIP reception email target? I can't tell that from the email's name.
1. Speakers and VIPs (rule-based)
2. VIP Guests (manual)
3. Exec Lounge Access (manual)
```

Options are the segments whose names share a word with the planner's phrase, from `search_segments_by_name`; at most three, plus Other.

## Lock and busy lines

The lock and busy lines are sentences in planner words, not a status, so they take no icon.

```
"Sponsor Prospects" is working out its members right now (started 2:17 PM IST). Its rules can't change until that finishes, usually within a few minutes.

Try again?
1. Try again now
2. I'll come back later
```

```
An earlier change to "Board Dinner" is still being applied.

Try again?
1. Try again now
2. I'll come back later
```

Read the segment again only when the planner picks the first option. Never loop.

## Line for optional tools

```
Adding or removing specific people in a segment isn't available here yet. You can do it in Cvent under Audience Segments. If a rule can describe these people (a company, a registration type, an answer), tell me and I'll build a rule-based segment instead.
```

This is the whole reply to a people-list or member-edit request while `update_segment_members` is not in the connection. While `list_segment_members` is not in the connection, a cohort reply leaves the member table out and puts no line in its place.
