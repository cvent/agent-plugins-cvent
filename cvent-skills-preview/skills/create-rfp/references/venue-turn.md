# The venue turn

Read with SKILL.md Step 6 when the planner accepts the next step line (go, find venues, compare,
add more). The search runs in its own turn, after the draft is complete, never in the draft turn.
Venue ID sourcing and attachment are in `venues.md`.

## States

Runs only when the planner accepts the next step line (go, find venues, compare, add more), in
its own turn, after the draft is complete:

| State | Do |
|---|---|
| Destination known | Load the venue search skill and run its search seeded from the draft. The reply is the shortlist under the venue skill's rules, with attached venues excluded. |
| Venues named or linked in the brief | Looked up in the draft turn and shown as a card to confirm (an open item). Attached on the planner's yes. Nothing else is searched until the planner asks to compare or add more. |
| No destination | Ask for it as an open item in the draft turn; the next action appears once it is known. |
| Venue search not available in this session | Say so in one line and give the routes: enable the Cvent venue search connector, or paste Cvent venue profile links. Never substitute a web search. If the planner asks for ideas anyway, label any web results as not Cvent venues, which cannot be attached or sent to from here, and offer no add or send on them. |
| Search returns nothing | Say so and offer to widen it or carry on with the brief. No loop. |
| Any reply after the shortlist ("add 1 and 3", "attach", "done", "I've added two", "send") | Read the cart first, per `venues.md` The cart, then attach and continue with SKILL.md Step 6. A click alone never reaches the conversation, so a short reply is how the planner hands over their clicks. |
