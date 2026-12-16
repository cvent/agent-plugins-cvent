# Draft templates (Builder, Cohort)

Written in the Output conventions (references/output-conventions.md). A draft does not show the event's registrant total (rule 1), has no segment link (rule 9), and a Builder draft has no note about registration status (SB09). Every after-create reply links to each segment it created. The links in the examples are production-shaped; use the host for this connection.

## Draft, one segment (Builder B5, Cohort C5)

```
✏️ **Draft segment**

Once you approve, I'll create the **Vegetarian or Vegan** segment in **Annual Summit 2026**.

| Field | Condition | Value |
| --- | --- | --- |
| Dietary Preference (registration question) | `INCLUDES ANY OF` | Vegetarian, Vegan |

Anyone who skipped the dietary question is out.

Create this segment? It'll be available to use in the event right away. The member count is final once Cvent finishes checking attendees against the rule, usually within a few minutes.
1. Yes, create as drafted
2. Change the name
3. Edit conditions
```

- The layout follows references/output-conventions.md, rules 1, 3, 4 and 6. The table comes straight after line 2, and every Field cell has the kind of field in brackets after the label.
- A `**Your call:**` line goes under the paragraph below the table, with its own option in the closing question, between the "yes" and `Change the name` (see the example in references/output-conventions.md).
- The two sentences after `Create this segment?` are shown on the first draft of a new segment in a conversation. A later draft ends with the question alone.
- A Cohort draft has no preset option: planners don't know presets exist, so the closing options are the standard ones.

## Draft, activity cohort (Cohort C5)

```
✏️ **Draft segment**

Once you approve, I'll create the **No Sessions** segment in **Annual Summit 2026**.

| Field | Condition | Value |
| --- | --- | --- |
| Invitee status (registration information) | `EQUALS` | Accepted |
| Registered for session (session activity) | `IS BLANK` | — |

Only people who match both conditions are in.

Create this segment? It'll be available to use in the event right away. The member count is final once Cvent finishes checking attendees against the rule, usually within a few minutes.
1. Yes, create as drafted
2. Change the name
3. Edit conditions
```

- Under the table goes the preset's `Under the table` line and nothing else (`references/cohort-presets.md`, CB09). There is no sentence about blank values, because the blank is the condition, and no sentence that says "registered" or "did not register" about sessions.
- The Accepted condition is part of the rule, not a choice. The draft has no `Your call` line, bullet or option about registration status, and says nothing about how many invitees are registered or haven't responded (CB07). The options are the "yes", `Change the name` and `Edit conditions`.
- Nothing from the registration summary appears here: it is read only after the draft is confirmed (CB08).
- The not-attended cohort has three rows, `Only people who match all three conditions are in.` and its `**Timing:**` line under that. The participant and no-show pair uses the several-segments layout below.

## Draft, several segments (Builder B5, Cohort C5)

```
✏️ **Draft: 3 segments**

Once you approve, I'll create these 3 segments in **Annual Summit 2026**.

**Vegetarian or Vegan**

| Field | Condition | Value |
| --- | --- | --- |
| Dietary Preference (registration question) | `INCLUDES ANY OF` | Vegetarian, Vegan |

Anyone who skipped the dietary question is out.

**APAC Partners**

| Field | Condition | Value |
| --- | --- | --- |
| Registration Type (registration information) | `EQUALS` | APAC Partners |

**Speakers and VIPs**

| Field | Condition | Value |
| --- | --- | --- |
| Registration Type (registration information) | `INCLUDES ANY OF` | Speaker, VIP |

Either registration type qualifies.

Create these 3 segments? They'll be available to use in the event right away. Member counts are final once Cvent finishes checking attendees against each rule, usually within a few minutes.
1. Yes, create all three
2. Change a name
3. Drop or change one
```

- One header and one closing question for the whole batch, and between them one block per segment, in draft order, as references/output-conventions.md, rule 3, gives it: never a combined table, a `Who's in` column or a Rule cell. A segment with one condition and nothing to add has no paragraph.
- A note about one segment is one more sentence in that segment's paragraph (`Either registration type qualifies.`).
- `Change a name` and `Drop or change one` take the place of `Change the name` and `Edit conditions`.

When a proposed name matches an existing segment, add one sentence after line 2: `"VIPs" matches an existing segment, "VIP Attendees" (rule-based, 37 members).` The closing question then offers `Use "VIP Attendees"` and `Create a new one anyway`. When nothing matches, say nothing about it. A condition that can't be built is said in a bullet on a one-segment draft, and in that segment's paragraph on a draft of several: `"Not attended" can't be used in this event, so that condition is left out.` · `Travel isn't on for this event, so the hotel condition is left out.`

## Draft, manual segment (people list)

Only when `update_segment_members` is in the connection. Otherwise the reply is the member line in `templates/common.md` and nothing else.

```
✏️ **Draft manual segment**

Once you approve, I'll create the **Board Dinner** segment in **Annual Summit 2026** with these 11 people. 12 pasted, 11 found, 1 not found.

| Name | Email | Company |
| --- | --- | --- |
| Sarah Kim | s.kim@example.org | Globex |
| Marcus Webb | m.webb@example.net | Initech |
| … 9 more | | |

**Also true of this list**
- Not found (1): d.ross@example.com has no registration in this event.

Create this segment? It'll be available to use in the event right away.
1. Yes, create it with these 11
2. Add the missing person first
3. Change the name
```

A name that matches more than one attendee gets its own bullet: `"Jordan Lee" matches 2 attendees; tell me which.` Over the cap: `I looked up the first 50. Send the rest after, or import the list in Cvent.`

## Draft, company list

```
✏️ **Draft segment**

Once you approve, I'll create the **Partner Accounts** segment in **Annual Summit 2026**.

| Field | Condition | Value |
| --- | --- | --- |
| Company (contact field) | `INCLUDES ANY OF` | Acme, Globex, Initech |

**Your call:** company names are matched exactly, so "Acme" won't match "Acme Corp". Looser matching catches more spellings and may catch unrelated companies.

**Also true of this rule**
- 2 free-mail domains were dropped (gmail.com, outlook.com).

Create this segment? It'll be available to use in the event right away. The member count is final once Cvent finishes checking attendees against the rule, usually within a few minutes.
1. Yes, create as drafted
2. Match names that contain these words
3. Change the name
4. Edit conditions
```

## After create (Builder B7, Cohort C7)

```
**Created 3 segments in Annual Summit 2026.**

| Segment | Members | Status |
| --- | --- | --- |
| [Vegetarian or Vegan](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000) | 112 | ✅ Ready |
| [APAC Partners](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000) | 64 | ✅ Ready |
| [Speakers and VIPs](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000) | 37 so far | ⏳ Evaluating since 10:05 AM |

Evaluating means Cvent is still checking attendees against the rule. The count can change until it shows Ready, usually within a few minutes.

What next?
1. Check Speakers and VIPs membership again now
2. I'm done
```

Each segment name is the link to that segment in Cvent (rule 9). Every row has a Status cell, and every Status cell starts with its icon: `✅ Ready`, `⏳ Evaluating since [time]` or `⛔ Last evaluation failed` (references/output-conventions.md, rule 4, "The status line"). The icon is never dropped and the cell is never left empty or written as the word alone. A row that is evaluating already shows its time in the Status cell, so the reply has no separate `As of` line; when every row is Ready, put `As of 10:06 AM IST` on the line under the header. The Evaluating sentence is shown once, under the table, whenever a row is evaluating.

When every segment is ready, the reply ends after the table and any bullets. There is no `Next:` line and no suggestion about where to use the segments (references/output-conventions.md, rule 6).

One segment: no table.

```
**Created "Acme Executives, Veg": 4 members so far, not final.**

⏳ Evaluating since 10:05 AM IST

Evaluating means Cvent is still checking attendees against the rule. The count can change until it shows Ready, usually within a few minutes.

[Open "Acme Executives, Veg" in Cvent](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000)

What next?
1. Check segment membership again now
2. I'm done
```

Ready, on create or on a re-check:

```
**Created "Vegetarian or Vegan": 112 members.**

✅ Ready · As of 10:06 AM IST

[Open "Vegetarian or Vegan" in Cvent](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000)
```

A re-check of one segment uses the same two layouts with `Created` taken off line 1 (`**"Acme Executives, Veg" has 11 members.**`), and the status line stays on its own line under the header: `✅ Ready · As of [time]` once it is ready, never `it now shows Ready` in a sentence.

The last evaluation failed, on create or on a re-check:

```
**Created "Vegetarian or Vegan", but it couldn't work out its members.**

⛔ Last evaluation failed · As of 10:06 AM IST

Last evaluation failed means Cvent couldn't finish checking attendees against the rule, so the count may be out of date. Saving the rule again in Cvent, or changing it here, restarts the check.

[Open "Vegetarian or Vegan" in Cvent](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000)
```

In a table of several segments the failed row's Status cell is `⛔ Last evaluation failed`, and the sentence goes once under the table.

Neither layout shows the event's registrant total or the segment's share of it, and neither says why not.

A count that needs a second look gets a bullet under `**Also true of these segments**`: `Speakers and VIPs has 0 members: nobody matches this rule yet.` · `APAC Partners matches every registrant, so it isn't narrowing anything.`

## After create, cohort (Cohort C7 to C9)

```
**Created "No Sessions": 126 accepted registrants have no sessions on their agenda (23% of 548).**

✅ Ready · As of 10:05 AM IST

[Open "No Sessions" in Cvent](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000)

**First 25 of 126, by last name**
| Name | Email | Reg type | Conf # |
| --- | --- | --- | --- |
| Amy Chen | a.chen@example.org | Standard Pass | AS1102 |
| … | | | |

People leave the segment as they enroll.
```

Without `list_segment_members` in the connection, the `First 25 of 126` label and the member table are left out and nothing replaces them. The header, status line, segment link and closing line stay.

Preset 2 adds its `**Timing:**` line above the member table (or above the closing line when there is no member table). A cohort keeps the share in its header because its rule is built on accepted registrants; that is the one after-create reply that names the total. Preset 3 shows two rows in an after-create table (segment names linked, no Share column) and adds a bullet: `486 + 62 = 548: every accepted registrant is in exactly one segment.` or the gap sentence: `486 + 37 = 523 of 548 accepted registrants so far; the gap closes when Segment 2: No-shows finishes evaluating.`

## Unsupported criteria (Builder SB08)

```
**I can't build "first-time attendees" from event data: segments can't use attendance at past events.**

Annual Summit 2026

Two ways to get this segment. Which one?
1. Use a field you already track: First-Time Attendee (contact field, Yes / No). I'll build the rule on it if it's kept up to date.
2. Use a list: paste the names or emails and I'll create a manual segment with them.
```

With no matching field, option 1 is left out and the reply says `I didn't find a field that looks like it stores this.` While `update_segment_members` is not in the connection, option 2 reads `Use a list: build a manual segment from the names in Cvent under Audience Segments.`
