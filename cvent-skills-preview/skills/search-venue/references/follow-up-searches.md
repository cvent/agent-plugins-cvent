# Follow-up searches

Classify the planner's follow-up before acting. Refinement, continuation, local reordering,
selection, and restart carry different state; confusing them silently changes the event brief,
repeats results, or loses the planner's choices.

## Refinement

A refinement changes part of the existing brief. Change only what the planner changed and preserve
all other requirements and preferences. Start a fresh search with the updated inputs and no venue
exclusions.

If a requested priority can be expressed by the live tool schema only as a constraint or semantic
preference, offer that as a fresh search. Describe it as a refinement, not as a promise that the
provider will sort by that priority.

## Continuation

A request such as "show me more" keeps the entire brief unchanged. Run another venue search with
every input unchanged except the exclusions, which list exactly the venues shown to the planner so
far—every page, oldest included. Venues the tool returned but the planner never saw stay eligible.

Use the normal shortlist-size rule and preserve provider order within the new result; show the new
page as cards with `render_venues`, numbered from 1, or in text when no cards render. The returned
total is the number of matches after exclusions, so do not compare it directly with the first
search's total or describe it as a shrinking catalog.

If a completed continuation returns no venues, keep the earlier recommendations and explain that
the current brief has no additional eligible results. Suggest one useful refinement. If the shown
venue IDs no longer fit the live input contract, report a continuation limit; do not mislabel it as
an exhausted search or silently discard exclusions.

## Local reordering

Preserve provider order by default. If the planner explicitly asks to reorder the displayed
shortlist, re-render the same venues in the new order with `render_venues`, without a search, and
state the basis of the ordering without presenting it as a new provider ranking. Order by the
returned field; where a venue lacks it and you know the figure, use what you know and say so in the
basis line, as an estimate. The cards still show only returned figures. When neither source gives a
basis for a venue, say so and place it last, or offer a supported refinement.

## A named property that was not shown

When the planner asks whether a specific property fits and it is not among the venues shown, look
it up first, so the answer carries Cvent's figures for it and the property can be selected for an
RFP; what you know of the property joins the assessment once the lookup is back. Search the
property's city with its exact name as the semantic text, adding a brand or chain filter only when
the name itself contains one, and no other constraints from the brief—otherwise a constraint the
property fails would read as the property being absent.

It counts as found only when a returned venue's name and city both match. Then assess it against the
brief from its returned fields and what you know of it, in the results style guide's format for a
venue not shown before. When only a similarly named venue comes back, ask the planner whether that
is the one they mean. When nothing matches, say the property did not appear in Cvent search results
for that location, so it cannot be selected or sent an RFP from here, and still answer the planner's
question about it from what you know. The other venues this lookup returns are neither presented
nor added to the shown-venue exclusions.

## Selecting venues

When the planner picks venues—"the first two", "1, 3 and 5", "these", "add the Hilton"—resolve each
pick against the most recent shortlist, not a new search; "these" or "all of them" means every venue
in that shortlist. A pick of a named property that was not shown goes through the lookup above
first.

Keep the selection as a running list across turns: picks add to it, removals take from it, and a
restart clears it. A removal by position—"drop #2"—counts positions in the selection, not the
shortlist.

After each change, confirm the whole selection in the results style guide's selection format. The
RFP step reads each venue's ID from the search
results that returned it; if those results are no longer in the conversation, recover the ID with
the named-property lookup rather than guessing one.

The selection is complete when every pick resolves to exactly one returned venue. When a pick is
ambiguous—two venues share a name, or "the Marriott" matches several—ask which one before adding it.
Then continue with SKILL.md step 7.

## Restart

A different event starts a new brief and clears the prior result history and selection. When a
message could reasonably be either a refinement of the existing event or a new event, ask one
concise question before carrying requirements forward or discarding them.
