---
name: search-venue
description: "Searches the Cvent Supplier Network for business-event venues, turns the results into an evidence-backed shortlist, and helps the planner choose venues. Use when a planner wants venues, hotels, or properties for any business event — a meeting, conference, offsite, incentive trip, or similar — including informal requests that name a destination or event needs without saying \"venue\", and for follow-ups: refining a search, asking for more options, reordering or choosing from a shortlist, or asking whether a specific property fits. Also use when a planner wants venues for an RFP, including one being drafted in this conversation. Not for leisure travel or personal hotel stays. Drafting, creating, and sending the RFP itself belong to the RFP skills."
---

# Venue sourcing

Find venues and help the planner choose; the planner makes the decision. Ground every venue fact in
the live search result and disclose material unknowns. Drafting, creating, and sending the RFP
belong to the RFP skills: offer that step when the planner is ready (step 7) and leave it to them.

## Workflow

1. **Route the message.**
   - A new event brief continues with step 2.
   - A follow-up on a prior search—refine, show more, reorder, choose venues, a different event, or
     a named property that was not shown—goes to
     [references/follow-up-searches.md](references/follow-up-searches.md).
   - A question about a venue already shown is answered from the fields already returned for it,
     without a new search. For pricing or availability, say this search carries no live rates or
     availability and that an RFP is how the planner gets quotes.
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

4. **Call the tool.** Use `venue_search` from the Cvent Venue Discovery mcp server. Its live input
   schema is authoritative for field names, encodings, filter composition, limits, and value
   mappings. Read the relevant field descriptions before mapping the brief—a matching type name is
   not enough, and a bare attendee count is not automatically largest-room capacity. Pass only
   declared inputs, represent explicit constraints at full strength, and include the approved
   destination as the required non-negated location. Leave out the RFP-history filter; when the
   planner asks for venues they booked before, say past-booking history is not available in this
   search and search without it. The call is ready when every labeled need is represented.

5. **Read the result before drawing conclusions.** A completed search with venues, a completed
   search with no eligible venues, a rejected call, and a search that did not complete are different
   outcomes. If the search completed with venues, continue below. When the returned venues barely
   differ on the planner's stated needs, also apply the broad-results guidance in
   [references/search-outcomes.md](references/search-outcomes.md). For zero results, rejections, or
   failures, read that reference and respond from the matching outcome instead of producing a
   shortlist.

6. **Present an auditable shortlist.** Unless the planner requested a different count, present the
   first five returned venues in provider order, and say this is a shortlist of the
   `totalVenueHits` matches. Each entry has two parts.

   A fact line:

   ```text
   **{name}** — {city}, {state or province when present}, {country name} · {rating} ·
   {meeting rooms} meeting rooms · {guest rooms} guest rooms · largest room {area} ·
   [View on Cvent]({profileUrl})
   ```

   - The rating comes from `rating` alone: its score and type, such as "4-star", "4 Diamond", or
     "5-star Forbes". A `BLANK` type or missing score reads "unrated". `diamondLevel` is a paid
     listing tier, not a rating, and stays out of the response.
   - Show area in square feet, or square metres when the planner works in metric; area is never a
     headcount.
   - Link `profileUrl` exactly as returned.
   - A value the result lacks reads "not listed".

   A fit note of one or two sentences pairing each stated need with the returned field that bears
   on it—total meeting space, committable guest rooms, year renovated, and so on. Each feasibility
   requirement—capacity, meeting space, guest rooms, location—that no returned field confirms gets
   a short "{need}: not listed". Character and amenities may be paraphrased from `description` or
   `listingText`, attributed to the listing. Every claim traces to a returned field; add trade-off
   commentary only when the planner asks.

   After the entries, summarize the brief actually searched in the planner's language and disclose
   consequential search interpretations and any previously authorized flexibility used. Present
   entries in provider order without ranking rationale. Every reply names venues only: venue IDs,
   the relevance `score`, raw filters, schema vocabulary, and tool names stay out of it.

   The shortlist is complete when every entry has a fact line and a fit note and the searched-brief
   summary follows them.

7. **Offer one optional next step.** When the planner has chosen venues or seems done choosing,
   offer the RFP step—"Want to start an RFP with these?", or "Want to add these to your RFP?" when
   a draft exists—and leave it to the RFP skills. Otherwise suggest the single most useful
   refinement or invite the planner to see more. The reply is complete when it holds its main
   content—a shortlist, an answer, or a selection confirmation—and at most one next step; explicit
   planner confirmation is not required.