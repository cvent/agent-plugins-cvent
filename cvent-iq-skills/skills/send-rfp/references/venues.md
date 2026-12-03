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
4. **The cart: Add to cart clicks on venue cards.** See The cart below. Each venue in it is
   resolved against the search results that returned it, by ID where the read gives one, by name
   otherwise.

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

**An email address or a venue outside Cvent** ("send it to events@venue.example", "my local
banquet hall") cannot receive an RFP from here: RFPs go only to venues in the Cvent Supplier
Network, by ID. Say so in one sentence, then offer the lookup when a property name is given or
implied ("I can look up the Example Hotel in Boston in Cvent."), or adding the venue in Cvent when
it is not listed. Never attach, send or store the address, and never send outside Cvent.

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

## The cart

A click on Add to cart posts nothing in the chat and gives no turn, so the planner gets no
acknowledgment until they send a message, and the transcript never shows the click. The cards keep
the picks as widget context, read with `read_widget_context` (when not loaded, search your tools
for "widget context").

- **When to read.** On every turn after a venue turn, before replying: a pick, "attach", "done",
  "send" or "go ahead" right after cards, or any message about venues. Never on a yes to the send
  confirmation: that yes approves the list it showed, so the send goes ahead with no read. One read, before any supplier call, including
  when the planner also types names ("attach and add the Hilton"): the typed names add to the
  read, never replace it, and both go in one supplier call.
- **Finding the tool.** When `read_widget_context` is not loaded, search your tools for "widget
  context" before anything else. Only when that search finds nothing is there no read tool.
- **What counts as a pick.** Venues in this turn's read, and venues the planner typed. A name you
  used as an example in a close line ("for example "add the Fairmont"") is never a pick.
- **What to do with it.** Venues in the read that are not on the draft or RFP are attached with the
  supplier tool for the state, then reported from `suppliersAdded` with the full venue list. A venue
  in the previous read and missing from this one was removed on its card: remove it if it is
  attached and unsent. The reply after the read is the planner's acknowledgment of their clicks.
- **No read tool.** When the planner's message refers to venues the transcript does not show
  ("I've added two hotels", "attach", "send them"), attach any venues they typed, then ask once:
  "Which venues did you add? Tell me by name, for example "add the Fairmont and the
  Driskill"." Do not explain why you are asking (no "I can't see the clicks"). Never treat such a
  message as an empty cart, never call a supplier tool with an empty
  list, and never send.
- **Before a send.** The send confirmation is built from a read in that turn, so it lists every
  click. Venues clicked after it are not part of the yes; they wait for the next "attach".

## Venue search

When the venue search skill hands a selection back, the IDs enter through source 1 above.

**Venue first handoff.** When the planner picked venues before any draft existed ("Done" after
clicking, or names typed), the handoff carries the venues and the brief. In one turn: call
`mcp__Cvent__create_draft_rfp` once with the brief and every venue in `supplierIds` (no supplier
call in that turn), and reply with the full table, the Venues row listing the draft's venues. A fit note the venue skill passes (a
venue outside the brief's destination) is one plain line under the table, for example "Courtyard
by Riverside is in Jersey City, NJ, not New York City." Missing dates, rooms or other mandatory
values become open items as usual; with none open, the send confirmation follows the table. This is
the first time the planner sees the RFP, so the confirmation's last line invites changes in the
same reply: "Reply Send to proceed, or tell me what to change first, for example meeting times, a
dinner or breakout rooms. You can also add more venues." No
venue turn is offered, since the venues are chosen; "add more" runs one with attached venues
excluded.

**Removal handoff.** When the venue skill hands over a removal ("drop the Hilton", a card clicked
out) of a venue already on the draft, remove it with `mcp__Cvent__update_draft_rfp_suppliers` and reply with
the venue list from `suppliersRemoved` and the venues left. Removing the last venue leaves the
draft with none, and the next step returns to choosing venues. After `mcp__Cvent__create_rfp`, send-rfp handles
the removal: only venues not yet sent can be removed. If the
venue search is not available in the session, say so and offer profile links; never substitute a
web search. Each skill's own file says when it runs the search.
