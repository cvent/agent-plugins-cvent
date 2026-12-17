# Membership templates (Explainer, Member count)

Written in the Output conventions (references/output-conventions.md). An Explainer reply has no header and no timestamp: the first reply about an attendee opens with an identification sentence (name and company from `find_attendees`, no email), and later replies about the same attendee go straight to the answer (EX15). The only values from an attendee's record that an Explainer reply shows are the ones the record check allows (EX13, X10). The Member count reply keeps the two-line header.

## All segments ("what segments is X in")

```
I found **Jordan Lee** (matched from "Jordan") from Acme. Jordan is in 12 segments, listed below.

| Segment | To be in this segment |
| --- | --- |
| All Registered | Invitee status is Accepted |
| APAC Partners | Registration Type is APAC Partner |
| Director and Above | Title contains Director, VP or Chief |
| Full Conference Pass Holders | Admission item is Full Conference Pass |
| Gold and Platinum Customers | Customer Tier is Gold or Platinum |
| High Value Accounts | Annual Contract Value (USD) is 250,000 or more |
| Networking Reception Yes | Answered Yes to Networking Reception |
| Security Track | Track Interests includes Security |
| Small Business | Company Size is 1-50 or 51-200 |
| Speakers and VIPs | Registration Type is Speaker or VIP |
| T-Shirt Medium | T-Shirt Size is M |
| Workshop Sign-ups | Registered for any workshop session |

Cvent added Jordan to all 12 automatically today, between 2:07 and 2:08 PM, right after mrivera saved each rule. Nothing has been removed or added by hand since.

I can also show why Jordan is in these segments. Do you want to start with a particular one?
```

When the adds were not all the same kind, or are more than an hour apart, the table is the same two columns and only the sentence under it changes:

```
I found **Jordan Lee** from Acme. Jordan is in 3 segments, listed below.

| Segment | To be in this segment |
| --- | --- |
| APAC Partners | Registration Type is APAC Partner |
| Director and Above | Title contains Director, VP or Chief |
| Exec Lounge Access | Manual: people are added by hand |

Jordan joined these between Oct 2 and Oct 9: 2 automatically by their rules and 1 added by hand. Nothing has been removed since.

I can also show why Jordan is in these segments. Do you want to start with a particular one?
```

This layout is fixed, because it is the most common lookup and has to read the same every time (EX01, EX07, EX14, EX15 and EX18 in references/explainer.md):

- **The table always has exactly two columns, `Segment` and `To be in this segment`, with a cell filled for every segment, and never a third column**, whatever the history shows. A manual segment reads `Manual: people are added by hand`. A rule that could not be read has `Couldn't read`, and one line under the table says how many: `I couldn't read 2 of these. Ask me again for those.` A history that could not be read is left out of the sentence under the table, which adds `I couldn't read the history for 2 of these.`
- One segment reads `Jordan is in 1 segment, shown below.` When the attendee was already identified in this conversation, the reply opens `Jordan Lee is in 12 segments, listed below.`
- The provenance sentence (EX14) sits directly under the table, in one of the two forms above. A member with no history entry gets `There's no record of when Jordan joined 1 of them.` It says what the history shows about removals and hand edits, and nothing it does not show. There is no `How I know` label in this layout.
- Rows in the order the tool returned them. `To be in this segment` is the rule as one sentence, with no operator labels; more than three values are the first three then `+ [n] more`.
- The reply ends with the one closing question (EX18). It never offers a change, and never asks which segment the person shouldn't be in (EX12).
- These are left out: any value from the attendee's record, or a line saying their values can't be seen; a bare list of names in place of the table; remarks on overlapping segments, unusual combinations or what a name suggests about a rule; the attendee's email; a timestamp; per-segment dates, times or who added the attendee (that is a follow-up about one segment).

Zero: `I found **Jordan Lee** from Acme. Jordan isn't in any segment in Annual Summit 2026.` and no closing question (X06). A later page of the list that could not be read after one retry: directly under the table, `Showing 10 of 14 segments; I couldn't read the rest.`

## One segment ("is X in Y")

First reply about this attendee in the conversation:

```
I found **Priya Nair** from Acme.

Priya is in "Speakers and VIPs" because Registration Type (registration information) on Priya's record is Speaker.

Want me to show when and how Priya was added?
```

A later reply about the same attendee has no identification sentence, so the lead uses the full name:

```
Priya Nair is in "Speakers and VIPs" because Registration Type (registration information) on Priya's record is Speaker.

Want me to show when and how Priya was added?
```

Not a member:

```
Priya Nair isn't in "Speakers and VIPs" because Registration Type (registration information) on Priya's record is Attendee, and the segment needs Speaker or VIP.

Want me to check whether Priya was ever in it?
```

A rule on a custom contact field or a registration question reads the same way, with its own kind in brackets. A comparison gets the clause that connects the value to the rule, because the value alone doesn't show it. This label already ends in brackets, so the kind goes in front:

```
Kimberly Taylor is in "High Value Accounts" because the custom contact field Annual Contract Value (USD) on Kimberly's record is 553,000, above the 250,000 the segment needs.

Want me to show when and how Kimberly was added?
```

- No history and no history table: that is a How question.
- A rule with two or more conditions: the lead, the label line, the conditions table with its record column and the result sentence, as the next section shows.
- Manual segment: `Priya Nair is in "Exec Lounge Access". It's a manual segment, so Priya was added by hand.` then the closing question. No rule sentence and no record.
- A one-condition rule with no checkable field: `Priya Nair is in "Workshop Sign-ups".` then the `**To be in this segment:**` sentence with the kind in brackets (`**To be in this segment:** Registered for any workshop session (session activity).`), then `I can't see [fields] on Priya's record from here, so I can't say which condition applies.`
- If the segment is evaluating: the lead stays, and `"Speakers and VIPs" is still working out its members as of 9:42 AM IST, so this isn't final.` follows it on its own line, then the Evaluating sentence (Output conventions, rule 4), and the reply ends with the `Check segment membership again now` / `I'm done` choice instead of the closing question.

## The lead and the record column (EX13, EX16)

One condition: the lead alone, as above. It states the value on the record, with the kind of field in brackets after the label, and does not restate the rule when the value is the value the rule names. No label line, no table and no icon.

Two or more conditions: four parts in a fixed order. The lead, the label line, the conditions table with a fourth column, then the result sentence. The lead names the value that settles it wherever one value does. The kind of field is shown in the `Field` column only; the lead and the result sentence use the label alone.

A member, where matching any one condition is enough:

```
Kimberly Taylor is in "C-Level and VPs" because Title on Kimberly's record is Director of Engineering, which contains "Director".

**The segment has the below rules set up.** Matching any one of them is enough to be in.

| Field | Condition | Value | On Kimberly's record |
| --- | --- | --- | --- |
| Title (contact field) | `CONTAINS` | Chief | ❌ Director of Engineering |
| Title (contact field) | `CONTAINS` | VP | ❌ Director of Engineering |
| Title (contact field) | `CONTAINS` | Vice President | ❌ Director of Engineering |
| Title (contact field) | `CONTAINS` | Director | ✅ Director of Engineering |

Only the Director condition matches Kimberly's title.

Want me to show when and how Kimberly was added?
```

Not a member, where every condition must match and one can't be seen:

```
Priya Nair isn't in "Speakers and VIPs" because Registration Type on Priya's record is Attendee, and the segment needs VIP.

**The segment has the below rules set up.** All three must match to be in.

| Field | Condition | Value | On Priya's record |
| --- | --- | --- | --- |
| Invitee status (registration information) | `EQUALS` | Accepted | ✅ Accepted |
| Registration Type (registration information) | `EQUALS` | VIP | ❌ Attendee |
| Logged into Attendee Hub (event activity) | `IS TRUE` | — | Can't see from here |

The Registration Type condition doesn't match, and that alone keeps Priya out. I can't see Attendee Hub logins from here.

Want me to check whether Priya was ever in it?
```

Both examples are the One segment shape. The How shape adds the history after the table (see "How, a member").

- **The lead, the label line, the record column and the result sentence** are worded as references/explainer.md, EX13 and EX16, give for each case. Forms the two examples don't show: every condition must match and the attendee is a member, `Priya Nair is in "Speakers and VIPs" because Priya's record meets all 3 conditions below.` (two conditions: `both conditions below`); any one is enough and the attendee isn't a member, `because Priya's record meets none of the 4 conditions below`. In both, the lead already says the whole result, so there is no result sentence.
- **An icon is about one condition, not about the membership.** Where any one condition is enough, a member's table can show several ❌ and one ✅, as in the first example. The label line and the result sentence are what tell the planner nothing is wrong.
- A record cell with no value reads `❌ Nothing on record`, or `✅ Nothing on record` when the empty-value table in `references/rule-readback.md` says a blank is included. A phone number, street address line or postal code is not shown: the cell reads `✅ On file` or `❌ On file`. A condition that can't be seen (EX13g) reads `Can't see from here`, with no icon.
- When the checkable conditions don't settle it (match all, every checkable condition matches, and another condition can't be seen), there is no "because". The lead reads: `Invitee status and Registration Type on Priya's record match. I can't see whether Priya has logged into Attendee Hub from here, so I can't say whether Priya matches the whole rule.` The label line and the table follow (`✅ Accepted`, `✅ VIP`, `Can't see from here`), with no result sentence.
- No registration type on the record: the cell reads `❌ Nothing on record` or `✅ Nothing on record`, and where the lead names it, `Priya has no registration type`, then whether that matches, from the empty-value table in `references/rule-readback.md`.
- Record and membership disagree (EX13e): the lead reads `Registration Type (registration information) on Priya's record is VIP, which matches, but Priya isn't in the segment.` (two or more conditions: `Priya's record meets all 3 conditions below, but Priya isn't in the segment.`) and the first `Check this` bullet is the EX13(e) line. Each cell keeps the icon the record gives it; an icon is never changed to fit the membership.
- The record check could not run (EX13f), or the rule has no checkable field: no "because", no fourth column and no icon. With two or more conditions, the label line and the three-column table follow the lead, then one sentence: `I can't see these values on Priya's record from here, so I can't say which condition applies.` The first `Check this` bullet is `Open Priya's record in Cvent and look at Registration Type. I can't see the values on it from here.` Name the rule's field in place of Registration Type.

## How, a member

```
Kimberly Taylor is in "Cloud & Infrastructure Track" because Track Interests (registration question) on Kimberly's record includes Cloud & Infrastructure, along with AI & Data and Product & Design.

Cvent added Kimberly automatically at 2:07 PM today, right after mrivera saved the rule. Nothing has changed for Kimberly in this segment since.

Want me to check why Kimberly is in another segment?
```

- The lead comes first and the history second. A single entry is a sentence, never a table, and carries no `How I know` label (EX17).
- The identification sentence is added above the lead only when this is the first reply about the attendee in the conversation (EX15); the lead then uses the first name.
- A segment with two or more history entries keeps one sentence on the most recent entry and adds a `When | What | How` table after it. The lead then says `now` (EX13d).

A rule with two or more conditions puts the history after the table, in the paragraph the result sentence starts. When there is no result sentence, the history stands alone under the table. The match-any example in "The lead and the record column" is then the same down to its table, and ends:

```
Only the Director condition matches Kimberly's title. mrivera changed the rule at 4:16 PM today, and Cvent added Kimberly automatically six seconds later. Nothing has changed for Kimberly in this segment since.

Want me to check why Kimberly is in another segment?
```

## How, removed and the rule did not change (EX10 case a)

```
Jordan Lee isn't in "Speakers and VIPs" because Registration Type (registration information) on Jordan's record is Attendee now, and the segment needs Speaker or VIP.

Jordan dropped out on Oct 9, most likely because the record stopped matching the rule.

**How I know:** the rule hasn't changed since Sep 28. Jordan was added on Oct 2 and removed on Oct 9, both automatically, so the rule didn't cause it.

**Check this**
- If Attendee is wrong for Jordan, correct it on Jordan's record in Cvent. Jordan rejoins the segment automatically.

| When | What | How |
| --- | --- | --- |
| Oct 2, 11:04 AM | Added | Rule evaluation |
| Oct 9, 3:17 PM | Removed | Rule evaluation |

Want me to look at another of Jordan's segments?
```

## How, removed and the rule changed (EX10 case b)

```
Jordan Lee isn't in "Speakers and VIPs" because Registration Type (registration information) on Jordan's record is Attendee now, and the segment needs Speaker or VIP.

Jordan dropped out on Oct 9. mrivera changed the rule at 3:15 PM, and Jordan was removed automatically two minutes later.

| When | What | How |
| --- | --- | --- |
| Oct 2, 11:04 AM | Added | Rule evaluation |
| Oct 9, 3:17 PM | Removed | Rule changed by mrivera |

Want me to look at another of Jordan's segments?
```

The dates are stated as the history shows them, in a plain sentence. Only case (a), which infers a cause, carries a `How I know` line.

## How, no cause to state (EX10 case c)

Same layout without a `How I know` line. The history sentence states only what happened: `Jordan was removed on Oct 9 by rule evaluation.` The lead still shows what is on the record now.

## How, never a member

```
Jordan Lee has never been in "All Registered" because Invitee status (registration information) on Jordan's record is No Response, and the segment needs Accepted.

Want me to look at another of Jordan's segments?
```

Manual segment, never a member: `Jordan Lee has never been in "Exec Lounge Access". It's a manual segment, and nobody has added Jordan.` then the closing question.

## How, when the planner said the membership is wrong (EX12)

Only when the planner's own words say the person should or shouldn't be in the segment ("Jordan should be in Speakers and VIPs, why isn't he?"). The layout is the same, with two differences: `Check this` gains the rule bullet, and the reply ends with a choice, because there is something to decide.

```
**Check this**
- If Attendee is wrong for Jordan, correct it on Jordan's record in Cvent. Jordan rejoins the segment automatically.
- If the record is right, the rule doesn't cover Jordan, and I can change it.

| When | What | How |
| --- | --- | --- |
| Oct 2, 11:04 AM | Added | Rule evaluation |
| Oct 9, 3:17 PM | Removed | Rule evaluation |

What next?
1. Change the rule
2. Show Jordan's other segments
```

For someone the planner says shouldn't be in, the rule bullet reads `If the record is right, the rule is wider than you want, and I can change it.` Manual segment: there is no rule to change, so there is no rule bullet, and the first option is the member change that matches what the planner said, `Add Jordan to the segment` or `Remove Jordan from the segment`, followed by `Show Jordan's other segments`. Picking the member change hands off to the member preview in `templates/rule-diff.md`, which waits for its own "yes".

## Member count (MC2)

```
**"VIP Guests" has 18 members.**

Manual segment · Annual Summit 2026 · As of 3:02 PM IST

I can't list the names here. To see them, [open "VIP Guests" in Cvent](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000).

What I can do
1. Check whether a specific person is in it
2. Show how someone got in or out
```

Rule-based segment: line 2 starts `Rule-based segment`, and a third option is added: `Show its rule`. Evaluating: `**"VIP Guests" has 18 members so far; it's still working out the rest.**` line 2 starts `⏳ Evaluating since [time]`, icon first, and the Evaluating sentence (Output conventions, rule 4) follows it on its own line. Last evaluation failed: `**"VIP Guests" shows 18 members, but its last evaluation failed.**` line 2 starts `⛔ Last evaluation failed · As of [time]`, and the sentence saying what that means follows it on its own line. The icon is never dropped from either line (Output conventions, rule 4, "The status line"). The link is the segment link from rule 9; without two valid ids, fall back to `open VIP Guests under Audience Segments in Cvent`.

## Wording the examples don't show

The rules for every block are in references/explainer.md (EX08 to EX18). This section adds only wording.

- History table (EX17), for two or more entries: a `When | What | How` table after any `Check this`. A `Skipped` row carries the plain-language reason in `What`: `Skipped: already at segment limit`. If `truncated`: add `Showing the most recent entries; the full history is on the attendee's page in Cvent.`
- The `How` column of that table (the How shape only; the All segments table never has one), worded from `sourceType`, `actor` and `associationReason`: `Rule evaluation`, `Rule changed by mrivera`, `Added by M. Torres`, `API`, `Payment event`. Show a planner's name or login, never their email address (EX09).
- `How I know`: only EX10 case (a), where the reply infers a cause. It lists the dates the inference rests on, and the history sentence keeps "most likely".
- `Check this` (EX11): up to three bullets, not numbered. Bullets name the attendee, or say "the record", and never use a pronoun. The rule bullet appears only under EX12.
- EX08, as a bullet under `Check this`: `The rule changed on Oct 12, after Jordan's last history entry. The rule shown is the current one, not necessarily the one that applied then.`
- A rule with a negative operator carries its empty-value line as a bullet under `Check this`: `"DOES NOT EQUAL" includes attendees with no value.`
- `To be in this segment` as a labelled sentence: only for a one-condition rule the record can't settle, never above a conditions table.

