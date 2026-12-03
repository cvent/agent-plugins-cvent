---
name: search-venue
description: "Searches the Cvent Supplier Network for business event venues, shows evidence-backed venue options as Cvent venue cards, and reads the planner's cart: the venues they pick for an RFP by clicking Add to cart on a card or by typing. Use when a planner explicitly asks to see, find, compare, shortlist or browse venues, hotels or properties for a business event (\"show me hotels in Austin for 80\", \"find venues near the airport\", \"which of these fits\"); for follow-ups on the venues shown (\"show more\", \"add 1 and 3\"); for any short reply after venue cards (\"Done\", \"attach\", \"go ahead with these\", \"send the RFP\", \"I've added two\"); for anything about the cart or shortlist (\"what's in my cart\", \"drop the Hilton\"); and when the RFP skill starts a venue turn. A description of an event's needs that does not ask to see venues goes to create-rfp, the default door for sourcing. Not for leisure travel or personal hotel stays. Creating and sending the RFP belong to the RFP skills."
---

# Venue sourcing

Find venues and help the planner choose; the planner makes the decision. A pick is that decision,
and it goes straight into a Cvent RFP through the create-rfp skill.

Two sources describe a venue, and you use both. The search result is what Cvent has on file for the
venue: its figures, type, rating, listing copy, and profile link. Your own knowledge of the property,
its brand, and its city is the rest. The search result is authoritative for the figures it carries,
because those are the numbers the planner will see on Cvent and that an RFP goes against; your
knowledge fills what the listing leaves out and answers the questions a listing never addresses,
such as what a hotel is like, how it compares with another, or what its neighborhood is. Name the
source only when they disagree, a fact may have changed, or the planner asks. Say plainly when you do not know.

## Workflow

**Read once, in one batch.** On the first venue turn of a conversation, before any other call,
read these five together in one parallel batch: venue-search-call.md, venue-cards.md,
results-style-guide.md, results-replies.md and cart.md (all in references/). Later turns read
only what a step names for its case.

**Silent until the reply.** Each turn ends in one reply, written after its last tool call. Reads,
the cart read, the search and the cards happen without a word: any line between tool calls reaches
the planner as a message. "I'm reading the guidance" and "Found Boston matches, now the cards" are
failures.

1. **Route the message.**
   - A new event brief continues with step 2.
   - A follow-up on a prior search—refine, show more, reorder, a different event, or a named
     property that was not shown—goes to
     [references/follow-up-searches.md](references/follow-up-searches.md).
   - A pick, anything about the cart, or a short reply after options—"add 1 and 3", "Done",
     "attach", "send the RFP", "I've added two", "what's in my cart", "drop the Hilton"—is a cart
     turn: step 7 and [references/cart.md](references/cart.md). A typed pick resolves against the
     options as Selecting venues in follow-up-searches.md describes.
   - A question about a venue already shown is answered without a new search, from its returned
     fields and your own knowledge of the venue together, as described under Other venue replies in
     [references/results-replies.md](references/results-replies.md). Rates and availability are
     the one thing neither source settles: say that live rates and availability come through an
     RFP, and give no estimate.
   - Event details with no typed pick (dates, headcount, guest rooms) are a cart turn: step 7 and
     cart.md's Event details. They also join the brief for later searches.
   - Any other question while options show (weather, the area, travel): answer it, then
     end on cart.md's aside close ("**Ready to choose?** …"), never another offer.
   - A new brief while an RFP draft exists in this conversation—including a draft reopened from an
     earlier session—starts from [references/rfp-brief.md](references/rfp-brief.md).
   - An RFP already created in Cvent, such as one referred to by its code, cannot be read here. Say
     so plainly and ask for the destination and key needs, or for the RFP details to be pasted in.
   - A question about what venues would cost ("what would a hotel for 120 in Chicago cost") is not
     a search question and gets no estimate: no tool here returns rates, and a ballpark from memory
     is a guess presented as Cvent data. Lead with what can be done ("I can get you real quotes:
     I'll set up an RFP in Cvent for that and send it to hotels, and they come back with rates")
     and offer the two ways in, venue options first or an RFP from what they have given. Never give
     a figure, range or typical percentage for any cost. A brief that carries a budget ("venues in
     Boston for $250/night") is still a search: the budget is handled in step 4, and the reply still
     gives no estimate.
   - A named property ("add the Marriott Marquis in Chicago", "I want to host at the Hilton Garden
     Inn") is a lookup, not a search for options: A named property in follow-up-searches.md says
     how to search for it and show it (one card, "Is this the one?"); the planner's yes is a pick
     (step 7). A chain with no specific property ("a Marriott in Chicago") is a search for options
     with the brand as a filter, not a lookup.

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
   on those dates: the search does not check availability.

   When no destination is available, ask once, conversationally, for example "Happy to pull some
   venue options. What location should I search?", and wait. If the reply still gives none, keep
   the brief, explain that a destination is needed to search, and search as soon as one arrives; a
   preference in that reply joins the brief. Ask one highest-impact question only when some other
   ambiguity prevents a faithful search. This step is done when a destination is known or the one
   question has been asked. The planner sees the question, never the rule behind it.

4. **Call the tool.** Call `mcp__Cvent__search_venues` on the Cvent connector. If that tool is not loaded, search your tools for `search_venues`. If it is still
   unavailable, stop and say so instead of using another tool.
   [references/venue-search-call.md](references/venue-search-call.md) (first batch) has the worked
   call, filter shapes and gotchas. The live input schema is authoritative for field names,
   encodings, filter composition, limits and value mappings; read the relevant field descriptions
   before mapping the brief: a matching type name is not enough, and a bare attendee count is not automatically largest-room capacity. Pass
   only declared inputs, represent explicit constraints at full strength, and include the approved
   destination as the required non-negated location. Past bookings are not available in this
   search: when the planner asks for venues they booked before, say so and search on the rest of
   the brief.

   The call is ready when every labeled need is represented.

5. **Read the result before drawing conclusions.** A turn runs one search, and the venues it
   returns are the options. Venues found, none eligible, a rejected call and an incomplete
   search are different outcomes. If the
   search completed with venues, continue below. When the returned venues barely differ on the
   planner's stated needs, also apply the broad-results guidance in
   [references/search-outcomes.md](references/search-outcomes.md). For zero results, rejections,
   or failures, read that reference and respond from the matching outcome instead of presenting
   options; a corrected call is still the turn's one search.

6. **Show the venues, then write the reply.** [references/venue-cards.md](references/venue-cards.md)
   (first batch) says which figures, evidence and needs the cards show and how a result maps onto
   a card. For the
   options, more options, or a comparison, call `mcp__Cvent__render_venues` (on the same Cvent connector as
   `mcp__Cvent__search_venues`) once, with the venues to
   present—every venue the search returned, in the order returned—before writing the reply. If
   that tool is not loaded, search your tools for `render_venues`. If it is still unavailable,
   present the venues in text as described below and say in one clause that the cards could not
   be shown; never substitute another tool. The cards
   are the venue list, so the reply opens on the headline sentence, carries How I searched when
   there is something to disclose, and closes on the close line from step 7; it repeats no venue
   entry. When the host does not render MCP Apps (Claude Code), or the planner says no cards
   appeared, present the venues in text instead, with the layout in
   [references/results-style-guide.md](references/results-style-guide.md) and the worked replies
   in [references/results-examples.md](references/results-examples.md), read only when presenting
   in text. cart.md holds the close line. The guide's Figures, Fit evidence, Field
   meanings and Missing information, and results-replies.md's Writing style, govern what is said
   about a venue.

   A missing photo or a rejected `mcp__Cvent__render_venues` call is handled as venue-cards.md's After the
   call says; a photo never removes a venue from the list.

   Every reply names venues only: venue IDs, the relevance `score`, raw filters, schema vocabulary,
   and tool names stay out of it. The reply is complete when every item on the "Settle before
   writing" list in results-replies.md holds.

7. **Hand the picks to the RFP skill** (detail in [references/cart.md](references/cart.md)). A
   pick—"Done" or "Attach" after clicking, typed numbers or names, or both—is a decision: read the
   cart, merge the typed picks, and in the same turn load the create-rfp skill and give it the
   venue selection: every picked venue not yet on the RFP, with IDs, plus the brief. With no draft
   it creates one with the venues in the same call. Its reply is the whole reply: no cart block,
   no confirmation, no "create the RFP" step, nothing about handoffs or skills. After `mcp__Cvent__create_rfp`,
   send-rfp takes the venues. With no RFP skill, say so in one clause and keep the cart. Replies
   showing options or answering about the cart end on a close line from cart.md.

## The cart

The cart is the venues the planner has picked for an RFP, by typing or by clicking Add to cart on a
card. The detail is in [references/cart.md](references/cart.md); these rules never break:

- A click posts nothing in the chat and gives you no turn. Never say or imply that a click alone
  attached anything; every close asks the planner to reply after clicking.
- Read the cart (`read_widget_context`, or search your tools for "widget context") before any
  reply that answers about the cart, changes it, or hands it over. Options turns and venue
  questions read nothing. The read is the whole cart across every card set in the conversation;
  typed picks and removals come from the transcript.
- Typed names add to the read, never replace it. Search for the read tool before deciding there
  is none; then a message about unseen picks gets one question; example names are never picks.
- A pick goes to the RFP skill in the same turn, draft or not; the cart block appears only for a
  cart question or a removal, and marks the venues already on the RFP.
- Venue IDs come from the search results or the named-property lookup, never guessed.

## Language

Every text written for the planner is in the conversation's language: the reply, and everything
passed to `mcp__Cvent__render_venues`—the headline, the three card labels, figure labels and notes, evidence
and needs.