# Venues

Used by `create-rfp` and `send-rfp`. Each skill carries its own copy; keep them identical. This file holds only what both skills use.

Read before the first supplier call. The RFP tools take Cvent supplier IDs (UUIDs), never
names, and a well formed ID that does not exist in CSN does not fail the call.
Getting a trustworthy ID is the whole job here.

## Where an ID can come from

1. **Venue search results in this conversation.** The venue search skill returns each venue with
   its ID. Resolve the planner's pick ("the first two", "the Hilton", "all of them") against the
   most recent shortlist and keep the venue name beside the ID for replies.
2. **A Cvent venue profile link** pasted by the planner. The UUID after `venue-` at the end of the
   path is the supplier ID. Read it from the link; do not ask the planner to extract it.
3. **An ID passed by an orchestrating agent** as structured context.

A venue named with none of these ("add the Marriott Marquis", "I want to host at the Hilton
Garden Inn") is looked up, never guessed:

1. Get the city. Use the draft's destination if it has one; otherwise ask once, without
   suggesting cities: never list where a chain or brand has properties.
2. If the venue search skill is available in this conversation, search that city with the venue
   name as the search text and look for the named property in the results. The search ranks by
   meaning and has no exact name filter, so a similar name can come back, and a property with no
   images is not eligible to be returned at all.
3. If the property comes back, show it so the planner can check it is the right one: render it
   as a card with `mcp__Cvent__render_venues` (that venue alone, or with any close name matches the search
   returned), then ask under the cards: "Is this the one?" Where the client does not render
   cards, the text fallback is the venue name as a link to its Cvent profile, its city, and the
   guest rooms and meeting rooms the search returned. On a yes, treat it as source 1 and attach
   it. Never attach on a name match the planner has not confirmed.
4. If it does not come back, say so in one sentence and offer a Cvent profile link for that
   property or adding it in Cvent.

A chain with no specific property ("a Marriott in Chicago") is a shortlist, not a lookup. Do not
search the web, do not reuse an ID from another conversation, do not create a placeholder.

## Which tool

| State | Tool |
|---|---|
| No draft yet, IDs in hand | `mcp__Cvent__create_draft_rfp` with `supplierIds` |
| Draft exists | `mcp__Cvent__update_draft_rfp_suppliers` with `draftRfpId` (`addSuppliers`, `removeSuppliers`, up to 50 each) |
| RFP created, venue unsent | `mcp__Cvent__update_rfp_suppliers` with `rfpId` (only `NOT_SENT` venues can be removed) |
| Venue already sent | Nothing here; say sent venues are managed in Cvent |

Never call a supplier tool in the same turn as `mcp__Cvent__create_draft_rfp` or `mcp__Cvent__create_rfp`.

## Reading the result

Supplier tools return `status`, `suppliersAdded`, `suppliersRemoved`, and `responseTemplate`.
The `responseTemplate` can report a success the arrays do not show. When it disagrees with the
arrays, do not show it; state the result from the arrays instead. Report from the arrays: name each venue in `suppliersAdded`, and for any requested venue that is missing, say it
could not be attached. Then show the full current venue list by name, not just the change. A
removal by position ("drop number 2") counts positions in the current venue list, not in the
search shortlist.

## Venue search

When the venue search skill hands a selection back, the IDs enter through source 1 above. If the
venue search is not available in the session, say so and offer profile links; never substitute a
web search. Each skill's own file says when it runs the search.
