---
name: search-venue
description: "Searches the Cvent Supplier Network for business-event venues, turns the results into an evidence-backed shortlist, and helps the planner choose venues. Use when a planner wants venues, hotels, or properties for any business event — a meeting, conference, offsite, incentive trip, or similar — including informal requests that name a destination or event needs without saying \"venue\", and for follow-ups: refining a search, asking for more options, reordering or choosing from a shortlist, asking a question about a venue shown, or asking whether a specific property fits. Also use when a planner wants venues for an RFP, including one being drafted in this conversation. Not for leisure travel or personal hotel stays. Drafting, creating, and sending the RFP itself belong to the RFP skills."
---

# Venue sourcing

Find venues and help the planner choose; the planner makes the decision.

Two sources describe a venue, and you use both. The search result is what Cvent has on file for the
venue: its figures, type, rating, listing copy, and profile link. Your own knowledge of the property,
its brand, and its city is the rest. The search result is authoritative for the figures it carries,
because those are the numbers the planner will see on Cvent and that an RFP goes against; your
knowledge fills what the listing leaves out and answers the questions a listing never addresses,
such as what a hotel is like, how it compares with another, or what its neighborhood is. Name the
source only when it matters: when the two disagree, when a fact may have changed since you learned
it, or when the planner asks. Say plainly when you do not know.

## Workflow

1. **Route the message.**
   - A new event brief continues with step 2.
   - A follow-up on a prior search—refine, show more, reorder, choose venues, a different event, or
     a named property that was not shown—goes to
     [references/follow-up-searches.md](references/follow-up-searches.md).
   - A question about a venue already shown is answered without a new search, from its returned
     fields and your own knowledge of the venue together, as described under Other venue replies in
     [references/results-style-guide.md](references/results-style-guide.md). Rates and availability
     are the one thing neither source settles: share what you know of the venue's positioning or
     typical pricing when asked, and say that live rates and availability come through an RFP.
   - A new brief while an RFP draft exists in this conversation—including a draft reopened from an
     earlier session—starts from [references/rfp-brief.md](references/rfp-brief.md).
   - An RFP already created in Cvent, such as one referred to by its code, cannot be read here. Say
     so plainly and ask for the destination and key needs, or for the RFP details to be pasted in.

   Routing is done when one path applies; when two could, ask the planner which they mean.

2. **Read the whole event brief.** Carry forward relevant details from the conversation and label
   each stated need:
   - a **requirement** until the planner says it can flex;
   - a **preference** only when the planner has said it can flex;
   - a search **interpretation** when the wording is ambiguous, disclosed when it could materially
     affect the results.

   Represent each need exactly as the planner stated it, and add none they did not state. The brief
   is read when every stated need has a label.

3. **Check that the brief is searchable.** A planner-approved destination is the one required
   detail; a city, region, country, or continent counts. A destination implied rather than stated,
   such as a city in the event name, may be used and is disclosed as an interpretation. Attendee
   count, dates, event type, guest rooms, and meeting-space details improve a search but are not
   mandatory. Collect dates, and present results as matches for the brief, not as venues available
   on those dates—the search does not check availability.

   When no destination is available, ask once, conversationally—for example, "Happy to pull some
   venue options — what location should I search?"—and wait. If the reply still gives none, keep
   the brief, explain that a destination is needed to search, and search as soon as one arrives; a
   preference in that reply joins the brief. Ask one highest-impact question only when some other
   ambiguity prevents a faithful search. This step is done when a destination is known or the one
   question has been asked.

4. **Call the tool.** Call `mcp__Cvent__search_venues` (the `search_venues` tool on the Cvent
   connector). If that tool is not loaded, search your tools for `search_venues`. If it is still
   unavailable, stop and say so instead of using another tool. Before the first call, read
   [references/venue-search-call.md](references/venue-search-call.md): a worked call
   showing the argument shape, which some hosts summarize away. The live input schema is
   authoritative for field names, encodings, filter composition, limits, and value mappings. Read
   the relevant field descriptions before mapping the brief—a matching type name is not enough, and
   a bare attendee count is not automatically largest-room capacity. Pass only declared inputs,
   represent explicit constraints at full strength, and include the approved destination as the
   required non-negated location. Past bookings are not available in this search: when the planner
   asks for venues they booked before, say so and search on the rest of the brief.

   Gotchas—each one either fails silently or costs a rejected call:
   - "Hotels" means all four hotel types: an OR of `HOTEL`, `BOUTIQUE_HOTEL`, `LUXURY_HOTEL`, and
     `RESORT`.
   - `subnationalDivisions` takes full names: "California", "British Columbia".
   - AND, OR, and NOT take their child filters as an array under `expression`.

   The call is ready when every labeled need is represented.

5. **Read the result before drawing conclusions.** A completed search with venues, a completed
   search with no eligible venues, a rejected call, and a search that did not complete are different
   outcomes. If the search completed with venues, continue below. When the returned venues barely
   differ on the planner's stated needs, also apply the broad-results guidance in
   [references/search-outcomes.md](references/search-outcomes.md). For zero results, rejections, or
   failures, read that reference and respond from the matching outcome instead of producing a
   shortlist.

6. **Show the venues, then write the reply.** Before the first `render_venues` call in a
   conversation, read [references/venue-cards.md](references/venue-cards.md): it says which figures,
   evidence and needs the cards show for a brief and how a search result maps onto a card. For a
   shortlist, more results, or a comparison, call `mcp__Cvent__render_venues` (the `render_venues`
   tool on the Cvent connector, the same connector as `search_venues`) with the venues to
   present—the first five returned venues in provider order unless the planner requested a
   different count—before writing the reply. If that tool is not loaded, search your tools for
   `render_venues`. If it is still unavailable, present the venues in text as described below and
   say in one clause that the cards could not be shown; never substitute another tool. The cards
   are the venue list, so the reply opens on the headline sentence, carries How I searched when
   there is something to disclose, and closes on the next step from step 7; it repeats no venue
   entry. When the host does not render MCP Apps (Claude Code), or the planner says no cards
   appeared, present the venues in text instead, with the layout in
   [references/results-style-guide.md](references/results-style-guide.md). An answer about one
   venue or a selection confirmation is text, from that guide's Other venue replies. Either way the
   guide's Figures, Fit evidence, Field meanings, Missing information and Writing style sections
   govern what is said about a venue.

   Two cases the cards handle without changing the shortlist: a venue whose result has no
   `heroImage` and no `mainImage` leaves `imageUrl` out, and its card shows the photo-unavailable
   label; a rejected `render_venues` call lists every problem as `path: fix`, so correct all of
   them and call again with the same venues. A photo never removes a venue from the list, and the
   result names any venue whose photo will not show, which the reply states in one clause.

   Every reply names venues only: venue IDs, the relevance `score`, raw filters, schema vocabulary,
   and tool names stay out of it. The reply is complete when every item on the guide's "Settle
   before writing" list holds.

7. **Offer one optional next step.** When the planner has chosen venues or seems done choosing,
   offer the RFP step—"Want to start an RFP with these?", or "Want to add these to your RFP?" when
   a draft exists—and leave it to the RFP skills. Otherwise suggest the single most useful
   refinement or invite the planner to see more. The reply is complete when it holds its main
   content—a shortlist, an answer, or a selection confirmation—and at most one next step; explicit
   planner confirmation is not required.

## Language

Every text written for the planner is in the conversation's language: the reply, and everything
passed to `render_venues`—the headline, the three card labels, figure labels and notes, evidence
and needs.