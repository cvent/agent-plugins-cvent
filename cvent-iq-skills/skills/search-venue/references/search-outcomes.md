# Search outcomes

Respond to what the tool actually established. Options are built only from venues the search
returned, since those are the venues the planner can put in the cart and send an RFP to from here;
a failed or empty search produces no options, and a venue you know of is never presented as a
search result. Talking about the destination, or about venues you know, is still fine when said as
your own knowledge.

A failed call carries an error `code`, or, when the input schema rejected the arguments, text
that starts `Input validation error`. Match it to an outcome below, in order:

| Code or text                                                                       | Outcome                                  |
| ---------------------------------------------------------------------------------- | ---------------------------------------- |
| `invalid_arguments`, `validation_error`, or text starting `Input validation error` | Rejected call                            |
| `upstream_error`                                                                   | Temporary service failure                |
| `unauthorized`, `forbidden`, `insufficient_scope`                                  | Access or configuration failure          |
| `internal_error`, a protocol error, or no code                                     | Undistinguished failure (last paragraph) |

## Broad or weakly differentiated results

Broad results are still useful results. Present the options honestly, then suggest exactly one
high-impact refinement grounded in the brief, a visible difference among the results, or a
capability supported by the live input schema. Prefer feasibility criteria—capacity, meeting space,
guest rooms, and geographic scope—before atmosphere or amenities. Apply no refinement without the
planner's approval unless they already granted the relevant flexibility.

## No eligible results

Zero venues is a successful completed search, not a tool failure. Say that no eligible venue results
were returned for the exact brief and summarize that brief in the planner's language. Do not claim
that no venue exists in the full catalog or the real world: the search applies eligibility rules in
addition to the planner's criteria.

Suggest the smallest promising change grounded in the brief or live search capabilities, explain
why it may help without claiming it caused the zero result, and ask the planner to approve it. If
they already authorized that flexibility, a new search may use it; state exactly what changed.

## Rejected call

A rejected call did not test the brief: the options come from the call that completes. It
searched nothing, so the corrected call is still the turn's one search, and the step is done when a
call completes or when the matching outcome calls for a reply instead of another call. Read every
issue the error lists, correct them together, and call again. Keep correcting while the error
message, the worked call or the filter shapes in venue-search-call.md make each fix unambiguous
and the correction preserves every stated need; an issue that comes back after its fix had no
unambiguous fix. Every value still comes from the brief, never from an example. If a correction
would alter or remove a need, explain the unsupported constraint in planner language and ask what
may change. Do not expose validation details, report a rejection as zero results, or retry with a
weakened brief.

## Temporary service failure

Say briefly that the search did not complete and offer to retry. Do not call it zero results, alter
the brief, or loop automatically.

## Access or configuration failure

Explain that Venue Discovery access must be restored before the search can run. Preserve the brief
unchanged and do not present venues from your own knowledge as search results.

If the error does not distinguish a temporary problem from an access or configuration problem, do
not guess. Say only that the search is unavailable, preserve the brief, and offer to retry.
