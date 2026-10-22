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
source only when it matters: when the two disagree, when a fact may have changed since you learned
it, or when the planner asks. Say plainly when you do not know.

## Workflow

Each turn ends in one reply, written after the turn's last tool call. Reading a reference, reading
widget context, searching, and rendering cards happen without a word to the planner: a line written
between tool calls reaches them as a chat message, and "reading the style guide" means nothing to
someone waiting for venues.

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
   - Event details given with no typed pick (dates, headcount, guest rooms) are RFP input and a
     cart turn: read the cart, then hand the details, with any venues the read holds, to the
     create-rfp skill as step 7 says; with an empty cart it drafts from the details alone and the
     options stay on screen. The details also join the brief for later searches.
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

4. **Call the tool.** Call `mcp__Cvent__search_venues` (the `search_venues` tool on the Cvent
   connector). If that tool is not loaded, search your tools for `search_venues`. If it is still
   unavailable, stop and say so instead of using another tool. Before the first call, read
   [references/venue-search-call.md](references/venue-search-call.md): a worked call showing the
   argument shape, which some hosts summarize away, and the gotchas (hotel types, division names,
   filter arrays, budgets versus rate history) that each fail silently or cost a rejected call. The
   live input schema is authoritative for field names, encodings, filter composition, limits, and
   value mappings. Read the relevant field descriptions before mapping the brief: a matching type
   name is not enough, and a bare attendee count is not automatically largest-room capacity. Pass
   only declared inputs, represent explicit constraints at full strength, and include the approved
   destination as the required non-negated location. Past bookings are not available in this
   search: when the planner asks for venues they booked before, say so and search on the rest of
   the brief.

   The call is ready when every labeled need is represented.

5. **Read the result before drawing conclusions.** A completed search with venues, a completed
   search with no eligible venues, a rejected call, and a search that did not complete are different
   outcomes. If the search completed with venues, continue below. When the returned venues barely
   differ on the planner's stated needs, also apply the broad-results guidance in
   [references/search-outcomes.md](references/search-outcomes.md). For zero results, rejections, or
   failures, read that reference and respond from the matching outcome instead of presenting
   options.

6. **Show the venues, then write the reply.** Before the first `render_venues` call in a
   conversation, read [references/venue-cards.md](references/venue-cards.md): it says which figures,
   evidence and needs the cards show for a brief and how a search result maps onto a card. For the
   options, more options, or a comparison, call `mcp__Cvent__render_venues` (the `render_venues`
   tool on the Cvent connector, the same connector as `search_venues`) with the venues to
   present—the first five returned venues in provider order unless the planner requested a
   different count—before writing the reply. If that tool is not loaded, search your tools for
   `render_venues`. If it is still unavailable, present the venues in text as described below and
   say in one clause that the cards could not be shown; never substitute another tool. The cards
   are the venue list, so the reply opens on the headline sentence, carries How I searched when
   there is something to disclose, and closes on the close line from step 7; it repeats no venue
   entry. When the host does not render MCP Apps (Claude Code), or the planner says no cards
   appeared, present the venues in text instead, with the layout in
   [references/results-style-guide.md](references/results-style-guide.md) and the worked replies
   in [references/results-examples.md](references/results-examples.md). Before the first reply
   that presents venues, read the style guide, results-replies.md and
   [references/cart.md](references/cart.md), which holds the close line; read
   results-examples.md only when presenting in text. The guide's Figures, Fit evidence, Field meanings, Missing
   information sections and results-replies.md's Writing style govern what is said about a venue,
   on cards or in text.

   A missing photo or a rejected `render_venues` call is handled as venue-cards.md's After the
   call says; a photo never removes a venue from the list.

   Every reply names venues only: venue IDs, the relevance `score`, raw filters, schema vocabulary,
   and tool names stay out of it. The reply is complete when every item on the "Settle before
   writing" list in results-replies.md holds.

7. **Hand the picks to the RFP skill.** [references/cart.md](references/cart.md) has the detail. A
   pick—"Done" or "Attach" after clicking, typed numbers or names, or both—is a decision: read the
   cart, merge the typed picks, and in the same turn load the create-rfp skill and give it the
   venue selection: every picked venue not yet on the draft, each with its ID, plus the brief and
   a fit note for any venue outside the brief's destination. Its reply is the whole reply: no
   cart block, no confirmation, no "create the RFP" step, and no sentence about handing over or
   about skills. With no draft it creates one with the venues in the same call; with a draft it
   attaches them; once the RFP has been created in this conversation, the send-rfp skill takes
   the venues instead and attaches them to it. Never make the RFP conditional on more details; dates and rooms are
   collected by the RFP. When no RFP skill is available, say in one clause that the RFP cannot be
   started from here, keep the cart, and go on. The cart block appears only for a cart question or
   a removal. Every reply that shows options, answers a cart question or changes the cart ends on
   the close line from cart.md, with nothing after it; a refinement offer goes in How I searched.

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
passed to `render_venues`—the headline, the three card labels, figure labels and notes, evidence
and needs.