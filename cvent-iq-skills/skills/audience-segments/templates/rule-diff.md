# Rule change and member preview templates (Editor)

Written in the Output conventions (references/output-conventions.md). Every after-save and after-member-change reply links to the segment (rule 9); the links in the examples are production-shaped, so use the host for this connection. A preview has no link.

## Change preview (R5)

The order is fixed: who moves, the proof, the action (`references/editor.md`, The change preview; SE02, SE09, SE10).

One field swapped for another, both conditions still required:

```
✏️ **Change to "Sponsor Prospects" segment · nothing saved yet**

412 members now · As of 2:15 PM IST

**After this change, who moves**
- Out: Globex people whose Job Title contains "Director" but whose Job Level is blank or isn't Director, VP or C-Suite.
- In: Globex people with a Job Level of Director, VP or C-Suite whose Job Title doesn't contain "Director".
- The new count is known only after saving.

| Condition | Before | After |
| --- | --- | --- |
| Company Name (contact field) | `EQUALS` Globex | No change |
| Job Title (contact field) | `CONTAINS` Director | Removed |
| Job Level (contact field) | Not in the rule | **`INCLUDES ANY OF` Director, VP, C-Suite** |
| How they combine | All must be true | No change |

If this segment is used in an email, session rule, registration path or anywhere else in the event, this change takes effect there straight away.

Save this change?
1. Yes, save: Job Level instead of Job Title
2. Edit this draft
3. Cancel
```

A threshold raised and an alternative added, on a field whose label ends in brackets, with a description the change makes wrong:

```
✏️ **Change to "High Value Accounts" segment · nothing saved yet**

126 members now · As of 3:49 PM IST

**After this change, who moves**
- Out: anyone from 250,000 to 499,999 who isn't Platinum.
- In: Platinum contacts below 250,000 or with no Annual Contract Value.
- The new count is known only after saving.

| Condition | Before | After |
| --- | --- | --- |
| custom contact field Annual Contract Value (USD) | `GREATER THAN OR EQUAL TO` 250,000 | **`GREATER THAN OR EQUAL TO` 500,000** |
| Customer Tier (custom contact field) | Not in the rule | **`EQUALS` Platinum** |
| How they combine | Single condition | **Any one is enough** |

If this segment is used in an email, session rule, registration path or anywhere else in the event, this change takes effect there straight away.

**Also true of this change**
- The description still says "250,000 USD or more". It can't be edited here, so update it in Cvent.

Save this change?
1. Yes, save: 500,000 or more, or Platinum
2. Edit this draft
3. Cancel
```

- After `Cancel`, the whole reply is: `Nothing was changed. "Sponsor Prospects" is as it was.`

## After save (R7)

Every after-save reply, and every re-check of one, has the status line directly under the header, starting with its icon: `⏳ Evaluating since [time]`, `✅ Ready · As of [time]` or `⛔ Last evaluation failed · As of [time]` (references/output-conventions.md, rule 4, "The status line"). It is never dropped, never written as the word alone, and never moved into the header or a sentence.

Still evaluating after the one automatic re-check:

```
**Saved. "Sponsor Prospects" is working out its new members.**

⏳ Evaluating since 2:17 PM IST · 412 members before, 538 so far, not final

Evaluating means Cvent is re-checking attendees against the rule. The count can change until it shows Ready, usually within a few minutes.

[Open "Sponsor Prospects" in Cvent](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000)

If this segment is used in an email, session rule, registration path or anywhere else in the event, this change takes effect there straight away.

What next?
1. Check segment membership again now
2. I'm done
```

Ready on read-back:

```
**Saved. "Sponsor Prospects" went from 412 to 538 members (+126).**

✅ Ready · As of 2:19 PM IST

[Open "Sponsor Prospects" in Cvent](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000)

If this segment is used in an email, session rule, registration path or anywhere else in the event, this change takes effect there straight away.
```

A re-check (the planner picked `Check segment membership again now`) uses the same layouts for the status it finds, with the status line still on its own line under the header. Line 1 drops the word `Saved.`, and the downstream line (`If this segment is used in…`) is not repeated. Ready on a re-check:

```
**"Sponsor Prospects" went from 412 to 538 members (+126).**

✅ Ready · As of 2:19 PM IST

[Open "Sponsor Prospects" in Cvent](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000)
```

Still evaluating on a re-check:

```
**"Sponsor Prospects" is still working out its new members.**

⏳ Evaluating since 2:17 PM IST · 412 members before, 541 so far, not final

[Open "Sponsor Prospects" in Cvent](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000)

What next?
1. Check segment membership again now
2. I'm done
```

The last evaluation failed, on read-back or on a re-check:

```
**Saved, but "Sponsor Prospects" couldn't work out its new members.**

⛔ Last evaluation failed · As of 2:19 PM IST

Last evaluation failed means Cvent couldn't finish checking attendees against the rule, so the count may be out of date. Saving the rule again in Cvent, or changing it here, restarts the check.

[Open "Sponsor Prospects" in Cvent](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000)

If this segment is used in an email, session rule, registration path or anywhere else in the event, this change takes effect there straight away.
```

A spot check (R8) is one more sentence: `David Chen (Globex) is now in the segment.` While evaluating, add `so far`.

SE05 as a bullet under `**Also true of this change**` when it applies: `The new count is 0, so anything targeting this segment now reaches nobody.` · `It now matches every registrant.` · `The count moved by more than half. Check it before the next send.`

## Conflict and lock (R6)

```
**"Sponsor Prospects" was changed by someone else at 2:16 PM. Nothing saved.**

As of 2:17 PM IST

**The rule now**

| Field | Condition | Value |
| --- | --- | --- |
| Company Name (contact field) | `EQUALS` | Globex |
| Job Title (contact field) | `CONTAINS` | VP |

Only people who match both conditions are in.

Apply your change on top of this?
1. Yes, show me the new draft
2. Leave it as it is
```

Lock: the lock layout from `templates/common.md`.

## Member preview (M3)

```
✏️ **Remove 1 person from "Exec Lounge Access" segment · nothing changed yet**

18 members now · As of 3:02 PM IST

| Name | Email | Note |
| --- | --- | --- |
| Jordan Lee | jordan@example.com | — |

If this segment is used in an email, session rule, registration path or anywhere else in the event, this change takes effect there straight away.

Remove Jordan?
1. Yes, remove
2. Cancel
```

Line 1 has the word `segment` after the quoted name, and line 2 is the member count and the timestamp with no event name and no segment type, as on a rule change. For adds: `Yes, add` · `Cancel`. Note column words: `—` · `already a member` · `not a member`. Adds and removes in one request: two tables under the bold labels `Add (2)` and `Remove (1)`, one confirmation.

## After member change (M5)

```
**Done. "Exec Lounge Access" now has 17 members.**

1 removed · As of 3:03 PM IST

[Open "Exec Lounge Access" in Cvent](https://segments.app.cvent.com/audiencesegment?evtstub=00000000-0000-0000-0000-000000000000&attendeeSegmentId=00000000-0000-0000-0000-000000000000)
```

Variants on line 2: `2 added; 1 was already a member and was skipped` · `1 couldn't be added: Chris Lund is already in the most segments one person can be in`.
