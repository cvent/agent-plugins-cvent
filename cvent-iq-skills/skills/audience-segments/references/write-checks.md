# Write-intent checks (Builder, Cohort, Editor)

Read this file with the intent's reference file, before the first draft. These add to the DO NOT list and the final checklist in SKILL.md: run both before any output.

## DO NOT (Builder, Cohort, Editor)

- DO NOT put a `category`, `fieldId`, operator or value id in a rule that `list_segment_rule_fields` or `list_segment_rule_field_values` did not return in this run. Never type a value for a `values: list` field; never pass a value id for a typed field.
- DO NOT use an operator a field's type does not list in `operatorsByType`. If the operator a request needs is missing (`IsBlank`, `IsFalse`), say that condition is not available in this event. Never reason about feature flags.
- DO NOT build a rule on past-event attendance, prior registrations, or any "first-time attendee" notion (`references/builder.md`, SB08).
- DO NOT build more than 5 conditions, or mix AND and OR, in one segment. Say so and offer a split (`references/rule-readback.md`).
- DO NOT tell the planner, in a Builder draft or result, that the rule doesn't check registration status or that people of every status are in, and DO NOT offer `Accepted registrants only` there unless the planner asked about status (SB09).
- DO NOT show the event's registrant total, or a segment's share of it, on a Builder or Editor draft or result, and DO NOT explain why it is missing.
- DO NOT put a `Who's in` sentence or a `Match all of` line above a conditions table in a draft of a new segment, DO NOT put several segments' rules into one combined table, and DO NOT leave the kind of field out of any table that lists conditions.
- DO NOT write a `Your call` line that has no option in the closing question, and DO NOT put a note in its place when the other reading can't be built.
- DO NOT call `get_registration_summary` before the planner has confirmed a draft or chosen to reuse a segment, DO NOT say on a draft how many invitees are registered, have not responded or hold any other status, and DO NOT add a `Your call` line or an option that drops the Accepted condition from a Cohort draft (CB07, CB08).
- DO NOT read `totalNoResponse`, `totalNoShows` or any other status count in the registration summary as the number of registrants. Accepted registrants are `registrationCount`, and the other counts are separate groups of invitees (`references/tool-map.md`).
- DO NOT say a new segment is live for anything that targets it, and DO NOT offer `Change the name` for a segment that already exists.
- DO NOT show a change to an existing rule as struck-through text or with a line break inside a table cell, lead it with the table, restate the new rule in a sentence or bullets above the table, or leave out the `After this change, who moves` block or the `Cancel` option.
- DO NOT put the event's name in the header of a change to an existing segment, and DO NOT leave the word `segment` out after the quoted name on line 1 of that header unless the name already ends with it.
- DO NOT put a count of people, a percentage or an attendee's name in an `Out` or `In` line of the `After this change, who moves` block (the rule's own values, such as a threshold, belong there), and DO NOT call any tool to estimate who moves: it is worked out from the current rule and the new one alone (SE09).

## Final verification checklist (Builder, Cohort, Editor)

- ☐ Every rule shown follows the read-back grammar: the conditions table first, the kind of field on every condition, then the sentence saying how the conditions combine and how empty values behave (Explainer: the lead, then the label line and the conditions table with its record column for a rule with two or more conditions, the `To be in this segment` sentence for a one-condition rule the record can't settle, or the All segments table cell, as EX14 and EX16 give; Editor: the `After this change, who moves` block, then the before and after table, as SE02 and SE09 give). No `Who's in` sentence or `Match all of` line sits above the table in a draft of a new segment, and a draft of several segments has one block per segment, not a combined table.
- ☐ Editor rule change: line 1 reads `Change to "[segment]" segment · nothing saved yet` (the word `segment` left out only when the name ends with it) and line 2 has no event name. The preview runs who moves, table, action, and the new rule is not restated above the table. `After this change, who moves` has an `Out` line, an `In` line and the count line, with no count of people or attendee name in it and no tool call behind it. The table is `Condition | Before | After` with no strikethrough, the kind of field on every condition (in front when the label ends in brackets) and a last row for how they combine. A description the change makes wrong has its bullet. The options are the named "yes", any fixes, `Edit this draft` and `Cancel`.
- ☐ Every `Your call` line passes all three tests in rule 4 and has its own option in the closing question; a reading that can't be built has no line and no note in its place.
- ☐ A draft of a new segment has the `Once you approve, I'll create…` sentence on line 2 with the name and event in bold, ends with `Create this segment?` (the availability and member-count sentences on the first such draft only), and offers `Change the name` and `Edit conditions`. No bullet says the new segment is live.
- ☐ A create or rule save that read back `EVALUATING` got exactly one automatic re-check before the reply (rule 6); the reply was written from that second read and says nothing about the re-check.
- ☐ No Builder or Editor draft or result shows the event's registrant total or a share of it.
- ☐ No Builder draft or result carries a note about registration status or an unprompted `Accepted registrants only` option (SB09).
- ☐ `get_registration_summary` was not called before the planner confirmed a draft or chose to reuse a segment, and the accepted-registrant count was read from `registrationCount`. A Cohort draft has no `Your call` line, bullet or option about registration status and no invitee counts by status (CB07, CB08).
- ☐ Every condition's category, fieldId, operator and value ids came from `list_segment_rule_fields` / `list_segment_rule_field_values` in this run.
- ☐ The checklist in SKILL.md was run as well.
