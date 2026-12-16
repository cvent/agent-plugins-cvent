# Rule read-back grammar and rule-building rules

Read this file before building or showing any rule, whether drafting one (Builder, Cohort), showing one (Explainer) or diffing one (Editor). It implements X04.

## What a rule can be

- 1 to 5 conditions. A sixth is rejected (`RULE_SHAPE`). A request that needs more: offer two segments, or ask which conditions matter most.
- One `match` for the whole rule: `ALL` (AND) or `ANY` (OR). Mixed logic ("VIPs from APAC, or any speaker") is not expressible. Say so and offer two segments.
- Every condition is `{ category, fieldId, operator, values }`, and every part must come from `list_segment_rule_fields` / `list_segment_rule_field_values` in this run. The write tools validate against current data and reject anything else with a `ConditionError`.
- The write tools store the rule exactly as the UI would, so a rule built here reads and evaluates the same as a rule built in Cvent.

## Grammar

A read-back of one segment has two parts (references/output-conventions.md, rule 3): the conditions table, then one short paragraph under it. It has no `Who's in` sentence and no `Match all of` line. A draft of several segments repeats the same two parts once per segment, under the segment's name in bold; it never combines the rules into one table. A change to an existing rule (Editor) is read back in a different order, who moves first and the table last: `references/editor.md`, The change preview. The Explainer's conditions table, shown for one attendee, has a line above it and a fourth column: see "The Explainer's conditions table" below.

**Under the table.** How the conditions combine, then how empty values behave (see "Empty values" below). Two sentences at most. It never restates a value from the table. A condition whose operator is `IsBlank` or `IsNotBlank` gets no empty-value sentence: the blank is the condition (see "When the operator is the blank check").

| Rule | Say |
| --- | --- |
| One condition | Nothing about combining; the empty-value sentence only |
| Two conditions, `match: ALL` | `Only people who match both conditions are in.` |
| Three to five conditions, `match: ALL` | `Only people who match all four conditions are in.` (the number as a word) |
| `match: ANY` | `Anyone who matches at least one of these conditions is in.` |

**The Explainer's conditions table.** When the Explainer shows a rule with two or more conditions for one attendee, the table keeps the same three columns, has a label line above it and adds a fourth column, `On [first name]'s record`. The wording of the label line, the fourth column and the sentence under the table is in SKILL.md, EX16; the layout is in `templates/membership.md`.

**A rule as a sentence.** Used only where a rule is written in plain words instead of a table: the Explainer's `To be in this segment` sentence (a one-condition rule the record can't settle) and its All segments table cell, the Editor's `Out` and `In` lines under `After this change, who moves`, a `Your call` line or a bullet. One sentence in plain words, built from the conditions and nothing else. No operator labels and no category names. Join conditions with "and" for `match: ALL` and "or" for `match: ANY`.

| Operator | Say it as |
| --- | --- |
| `Equals`, `IncludesAny` with one value | "is [value]", or the natural phrase for the field: "registered as a Speaker", "answered Yes to [question]" |
| `IncludesAny` with several values | "is [a], [b] or [c]" |
| `IncludesAll` | "has all of [a], [b] and [c]" |
| `NotEquals`, `ExcludesAny` | "is not [value]", "is none of [a], [b]" |
| `Contains`, `StartWith` | "contains [text]", "starts with [text]" |
| comparisons | "is more than [n]", "is on or after [date]" |
| `IsBlank`, `IsNotBlank` | "has no [field]", "has a [field]"; on activity fields "has not [done it]", "has [done it]"; on Registered for session "has no sessions on their agenda", "has at least one session on their agenda" |
| `IsTrue`, `IsFalse` | "has [done it]", "has not [done it]" |

Example: `anyone who is an accepted registrant and has no sessions on their agenda`. If a condition has no natural wording, use the field label and value as they are. The sentence never says more than the conditions do.

**Sessions are enrolled in, not registered for.** In a sentence, "registered" always means registered for the event. The label `Registered for session` is shown unchanged in a table and never turned into "registered", "not registered" or "did not register" in a sentence (references/output-conventions.md, rule 2).

**The conditions.** One condition per row in a conditions table. Field, operator label, value, in that order. In the Editor's before and after table the field is the row, and the operator label and value sit together in the Before and After cells (`references/editor.md`, The change preview). In a table, every field is named by its label with the kind of field in brackets after it, in every intent: `Dietary Preference (registration question)`, `Job Level (contact field)`, `Attended session (session activity)`. The wording for each category is the list SKILL.md gives in EX16; a label that itself ends in brackets takes the kind in front. The kind is never left out of a table. In a sentence, use the label alone unless two categories share it.

```
[Field (kind of field)] [OPERATOR LABEL] [value, value]
AND [Field (kind of field)] [OPERATOR LABEL] [value]
```

Use the operator's `label` from `operatorsByType`, in capitals. Lists of values: `INCLUDES ANY OF Vegetarian, Vegan`. More than three values: the first three then `+ 9 more`, full list on request. A condition with no value (`IS BLANK`, `IS TRUE`) shows the operator alone. An amount is shown with thousands separators (`GREATER THAN OR EQUAL TO` 500,000); the value sent to the tool is plain digits.

## Operator vocabulary

Operators are listed per field type in `operatorsByType`. Only the ones a type lists are allowed for a field of that type in this event. Labels are the UI's.

| operator | Label shown | takes |
| --- | --- | --- |
| `Equals` / `NotEquals` | EQUALS / DOES NOT EQUAL | one (many on multi-select) |
| `Contains` / `DoesNotContain` / `StartWith` | CONTAINS / DOES NOT CONTAIN / STARTS WITH | one |
| `GreaterThan` / `GreaterThanEqualTo` / `LessThan` / `LessThanEqualTo` | GREATER THAN / … | one |
| `IncludesAny` / `IncludesAll` | INCLUDES ANY OF / INCLUDES ALL OF | many, 1–300 |
| `ExcludesAny` / `ExcludesAll` | DOES NOT INCLUDE ANY OF / DOES NOT INCLUDE ALL OF | many, 1–300 |
| `IsBlank` / `IsNotBlank` | IS BLANK / IS NOT BLANK | none |
| `IsTrue` / `IsFalse` | IS TRUE / IS FALSE | none |

Field types and what they typically allow (always confirm against the page's `operatorsByType`):

| type | Typical fields | Note |
| --- | --- | --- |
| `text` | Company, Title, Email, open-text questions | `IncludesAny` takes many typed values; a value with a comma is split into two |
| `integer`, `decimal`, `date` | Number / currency / date questions, Membership Join Date | typed |
| `single-select`, `multi-select` | Registration Type, Invitee Status, choice questions, custom fields with choices, session and travel fields with absence targeting | `values: list` |
| `common-operators` | Session, discussion, exhibitor and lead fields without absence targeting | only Equals, IncludesAny, IsNotBlank: **no "did not"** |
| `is-true` | Appointments; logins and participant flag without the negative-activity flag | only `IsTrue`: **no "did not"** |
| `boolean-activity` | Logins and participant flag with the flag | `IsTrue`, `IsFalse` |
| `existence` / `existence-not-blank` | Air and train actuals | IsBlank only with absence targeting |
| `pricing-operators` | Amount Ordered / Paid / Due | typed decimal, no blank checks |
| `matches-any` | Discovered interests | IncludesAny only |

When a request needs an operator the field does not list, say: `"[condition]" isn't available in this event: [field] can't be checked for [absence / not-equals] here.` Never reason about which flag is off.

## AND and OR from plain language

Planners say "and" when they mean either. Resolve by what the words describe, then say which reading was used.

| Planner says | Build as | Read back with |
| --- | --- | --- |
| "speakers and VIPs", "partners and sponsors" (two groups of people) | `Registration Type INCLUDES ANY OF Speaker, VIP` (one condition) | bullet: `Either registration type qualifies.` |
| "VIPs in APAC", "partners from Australia" (one group, narrowed) | two conditions, `match: ALL` | no bullet: the sentence under the table already says both must match |
| "vegetarian or vegan" | `INCLUDES ANY OF Vegetarian, Vegan` | no note needed; the word was "or" |
| "everyone from Acme, Globex and Initech" | `Company INCLUDES ANY OF Acme, Globex, Initech` (text, many) | bullet: `Any one of these companies qualifies.` |
| "no sessions and no check-in" | two conditions, `match: ALL` | no bullet: the sentence under the table already says both must match |

The bullets go under `Also true of this rule`. The sentence under the table already says how the conditions combine, so a bullet is needed only when the planner's word and the built logic differ. When either reading would give a real, different audience ("customers and partners" where a person can be both) and the other reading can be built, it is a `Your call` line instead, with the other reading as an option. In the Editor, a change of AND/OR is carried by the last row of the before and after table, in bold (`references/editor.md`, SE02), never by a bullet.

Prefer one `IncludesAny` condition over several `Equals` conditions joined by OR: it leaves room under the 5-condition cap and keeps `match` free for AND. When the reading is not obvious, ask before drafting. Do not guess.

## Interpretation flags

A word that had to be mapped to a field and value gets a `Your call` line only when all three of these are true (references/output-conventions.md, rule 4): the planner did not name the field, the value or the way of matching; another reading would give a different audience; and that other reading can be built in this event, from a field and operator returned in this run, inside five conditions and one AND/OR. Every `Your call` line has a matching option in the closing question. When the other reading can't be built, or would not change who is in, write no line and no bullet: the table shows the field that was used and what kind of field it is. Words to test every time: executives, senior leaders, leadership, decision makers, attendees (registrants or participants?), partners, customers, prospects, first-time, returning, in-person, virtual, engaged, no-shows.

```
Job Level (contact field) INCLUDES ANY OF Director, VP, C-Suite
**Your call:** you said "executives". I used Job Level: Director, VP and C-Suite. Job Title would catch different people.
```

The matching option in the closing question names the other reading: `Use Job Title instead`. At most two `Your call` lines per reply; if a request needs more, ask before drafting.

When a word could map to two or three fields the event has, offer them with one line each on why it fits and ask (SB01). Fields are matched from the full `list_segment_rule_fields` list: look at labels, `note`, category, and `valueCount`; when a value-only phrase ("Platinum") gives no field hint, check the likeliest fields' values with `list_segment_rule_field_values(query)` one at a time, up to three, then ask.

## Empty values (confirmed behaviour)

Confirmed behaviour of the rule engine. Say it whenever it changes who is in the segment:

The Explainer's record check applies this same table to the attendee's record (`references/tool-map.md`, "Comparing a value"). It also decides the icon in the record column for an attendee with no value: `❌ Nothing on record` where a blank is not included, `✅ Nothing on record` where it is (SKILL.md, EX16).

| Operator on a field attendees can leave blank | Attendee with no value is… |
| --- | --- |
| `Equals`, `Contains`, `StartWith`, `IncludesAny`, `IncludesAll`, comparisons, `IsNotBlank`, `IsTrue` | **not** included |
| `NotEquals`, `DoesNotContain`, `ExcludesAny`, `ExcludesAll`, `IsBlank` | **included** |
| `IsFalse` on an activity field, `IsBlank` / `NotEquals` / `ExcludesAny` on session activity or travel fields (stored as "did not do") | **included**: no activity counts as "did not" |

**When the operator is the blank check.** `IsBlank` and `IsNotBlank` ask about the blank itself, so the table row already says who is in. Write no empty-value sentence or bullet for that condition, in any intent. The rows above still say how such a condition evaluates; that is for building and checking the rule, not for saying to the planner. `Registered for session IS BLANK` needs nothing under its table beyond how the conditions combine.

Wording to use. On a one-segment read-back, and in each segment's block of a several-segment draft, these go in the sentence under the table, except the sub-question line, which is always a bullet. In the Editor they go in the line they belong to under `After this change, who moves`: `Out` for a blank that keeps people out, `In` for a blank that lets people in (`references/editor.md`, SE09). Under match any, a blank in one field keeps nobody out, so it is said only when the blank is what lets people in. The sub-question line is still a bullet under `Also true of this change`. The wordings:

```
- Anyone who skipped the dietary question is out.
- Anyone with no Customer Tier is out.
- Anyone with a blank in any of these fields is out.
- Anyone with no Company is in, because the rule is "is not Acme".
- Anyone with no sessions on their agenda counts as "did not attend".
- Anyone with no sessions on their agenda is in, because the rule is "not enrolled in Keynote".
- [Sub-question] was shown only to people who answered [parent]. Everyone else has no answer, so they are in.
```

The two session wordings are for a condition that names sessions with `NotEquals` or `ExcludesAny` (`Attended session DOES NOT INCLUDE ANY OF Keynote`, `Registered for session DOES NOT EQUAL Keynote`): someone with no sessions at all is in. They are never used for an `IsBlank` or `IsNotBlank` condition, and never reworded as "did not register".

## Typed values and dates

For a field whose type has `values: text | integer | decimal | date`, the skill types the value. Send `integer` as digits, `decimal` as a plain number (no currency sign: `499.99`), `date` as `yyyy-MM-dd`.

- Relative dates ("registered in the last 30 days") become one fixed date from today. Tell the planner: `The rule keeps [date] as a fixed date; it won't move forward.` Ask when a date reads two ways ("1/3/2026").
- `text` under `IncludesAny` is split on commas by the server. A company name with a comma in it can't be matched; say so if one appears.
- The two boolean contact fields (opt-in, excluded from email) are `text` with `note` "Takes true or false": use `Equals` with the value `true` or `false`. These are values, not the `IsTrue` / `IsFalse` operators.
- A `VALUE_FORMAT` error names the expected form; fix the value, show the planner, re-confirm.
- What is sent and what is shown differ for amounts. An `integer` or `decimal` value is sent as plain digits and shown to the planner with thousands separators (`500,000`), in tables, sentences and options alike. Never add a currency sign or code: the field's label carries the currency when there is one. Text that happens to be digits (a confirmation number, a postal code) is shown as stored.

## Categories

| Code | Label | Holds |
| --- | --- | --- |
| `CONTACT` | Contact information | Company, Title, Email, Country, Membership Join Date, opt-in flags… |
| `CUSTOM_CONTACT` | Custom contact field | the account's custom contact fields |
| `REGISTRATION_INFORMATION` | Registration information | Invitee Status, Registration Type, Admission Item, registration dates |
| `REG_QUESTION` | Registration Question | registrant survey questions; matrix rows are `Question > Row` |
| `INTERNAL_INFORMATION` | Internal information | planner-only questions, event and account scope |
| `SESSION_ACTIVITY` | Session activity | Registered for session, Attended session, resource / virtual / chat / Q&A / poll fields |
| `GENERAL_EVENT_ACTIVITY` | General event activity | Marked as event participant; logged into Attendee Hub / Event App / either |
| `APPOINTMENTS` | Appointment activity | scheduled, accepted, checked in |
| `DISCUSSIONS` | Discussions | joined, posted, replied, reacted |
| `EXHIBITOR_ACTIVITY_CATEGORY`, `LEADCAPTURE_ACTIVITY` | Exhibitor activity, Captured as lead | booth and lead fields |
| `TRAVEL_FIELDS` | Travel | air / hotel / train requests and actuals |
| `PRICING` | Payment Information | Amount Ordered, Paid, Due |
| `ATTENDEE_INTERESTS` | Attendee interests | Professional interests, Discovered interests |

`categorySummary` says which are `ENABLED` for this event. An `UNAVAILABLE / FEATURE_OFF` category is "not on for this event"; `SOURCE_FAILED` is "couldn't be checked right now"; `UNAVAILABLE` with no reason is "not available for this event". Codes go in tool calls; the Label column is what the planner sees when a category is shown, in brackets after the field (`Attended session (session activity)`). Never pass a label as `category`.

## Segment naming convention

Name a segment exactly as the planner said. When they didn't name it, name it after the audience alone: `Vegetarian or Vegan`, `No Sessions`. Never put the event's name, short name or year in a segment name: segments belong to one event, so the event name adds length and nothing else. Names are unique per event (`NAME_EXISTS`); on a clash, show the existing segment and ask rather than appending a number.
