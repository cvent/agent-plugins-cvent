# Reading the tool response

Read with Step 4 of SKILL.md. The response contract is the authority; this file covers what the
skill does with three things the response carries.

**Account defaults reach the planner.** `appliedDefaults` lists what Cvent filled from the
profile (contact, host organisation, currency, commission) and what it set itself (due dates).
Profile fields the planner has not yet settled go in one table row, "**From your account**
(change any?)", never in a sentence under the table; a settled field gets its own row and the
label drops the question. Show and ask; never recommend a value or judge whether a default looks
right. Commission never goes out on a default the planner has not seen. Due dates are not in the
row (Step 2).

**Tool mechanics stay out of the reply.** How the tool stored a value (an agenda type, an enum,
a silent default) is never narrated. If the stored value differs from what the planner said,
correct it in the next draft call without comment and show the planner's word in the summary.
The planner hears about a tool result only when it changes a decision: a rejected venue, a date
error, a failed call.

**Arrays over templates.** Supplier tools return `suppliersAdded` and `suppliersRemoved`; the
template can claim a success the arrays do not show. Report from the arrays and name any venue
not in `suppliersAdded`.
