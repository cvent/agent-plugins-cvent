# The cart

Read this file once per conversation, with the results style guide, before the first reply that
shows options: every such reply ends on a close line from here. SKILL.md's The cart section holds
the rules that must never break; this file holds the detail.

## Contents

- What the cart is and how picks arrive
- When to read it
- What the cart is made of
- A pick goes to the RFP
- Event details
- The cart block
- Close lines

## What the cart is and how picks arrive

The cart is the venues the planner has picked for an RFP. Planners also call it their shortlist or
their picks; use their word back to them. The options are what you show; the cart is what they
choose from the options, and it lasts for the whole conversation.

Picks arrive two ways. The planner types one ("add 1 and 3", "the Hilton", "drop the Hilton"),
which Selecting venues in follow-up-searches.md resolves against the options. Or the planner clicks
**Add to cart** on a card. A click posts nothing in the chat: the cards hand the cart to the host,
which keeps it as widget context that you read with a tool (`read_widget_context` in Claude
Desktop; when it is not loaded, search your tools for "widget context"). Every set of cards in the
conversation shares one cart, so one read returns every button pick, and the note names the
venues. Because a click gives you no turn, the planner learns nothing until they send a message;
every close line therefore asks them to reply after clicking (Close lines below), and the reply
after the read is the acknowledgment.

## When to read it

Read before any reply that answers a cart question, changes the cart (a typed pick or removal), or
hands it over (a pick turn). An options turn (the first options, more options, a refinement, a
reorder), a question about one venue, and a cost question read nothing: no block and no handoff
happen there, and the cards the planner clicked keep saying Remove from cart until a cart turn
carries the picks on. The planner hears about neither the tool nor "widget context".

**When no read tool exists**, the cart is what the transcript says, and button picks are not in the
transcript. So when the planner's message refers to picks the transcript does not show ("I've
added two hotels", "attach", "done", "these", "send them") and names no venue, ask once, as the
whole reply: "Which venues did you add? Tell me by name, for example "add the Fairmont and the
Driskill"." When it also names venues, hand the named ones over; the RFP skill asks about the rest.
Never treat such a message as an empty cart, and never hand an empty cart to the RFP skill.

**Typed names and clicks together.** "Attach and add the Hilton" is a read plus a typed pick:
read first, merge, and hand both over in one go. When the read tool is not loaded, search your
tools for "widget context" before deciding there is none. A name used as an example in a close line
is never a pick. The fallback question never explains itself ("I can't see the clicks").

**Short replies after options are cart turns.** "Attach", "done", "these", "go ahead", "send",
"create the RFP", "I've added them" all start with the read, then end as A pick goes to the RFP
says.

## What the cart is made of

The cart is this turn's read plus the planner's typed picks, and nothing else:

- The read is the truth for every button pick. Every card set shares one cart, so the read holds
  each venue clicked in and drops each venue clicked out: a venue in the previous read and missing
  from this one was removed on its card.
- Typed picks are handed over the turn they arrive, so their record is the RFP skill's last
  venue list; a venue on that list is in the cart whether or not the read holds it. A typed
  removal holds while the card still says Remove from cart, until the planner picks the venue
  again; say so in one clause.
- Cards keep saying Remove from cart after a handoff, so a later read still holds venues already
  on the RFP. Only venues not yet on it are handed over again; a read with nothing new is not a
  pick.
- The cart is per conversation, not per brief: a different event keeps it.

## A pick goes to the RFP

A pick is a decision, whether or not an RFP draft exists. "Done" or "Attach" after clicking, a
typed pick ("add 1 and 3", "add the Fairmont"), or both in one message: read the cart, merge the
typed names, and in the same turn load the create-rfp skill and give it the venue selection
with every picked venue not yet on the draft, each with its ID, plus the brief. With no draft it
creates one from the brief with the venues in the same call; with a draft it attaches them; once the RFP
has been created in this conversation, the send-rfp skill takes them and attaches them to it. The
RFP skill's reply is the whole reply: it reports the venues and what comes next, and nothing from
this skill precedes or follows it.

- **Fit note:** when a picked venue is outside the brief's destination, pass one plain line with
  the handoff ("Courtyard by Riverside is in Jersey City, NJ, not New York City."). Test records
  are not commented on.
- A read that holds nothing new and an "Attach" or "Done" that names no venue gets one line
  saying every venue in the cart is already on the RFP, then the close line, or the fallback
  question when no read tool exists. A yes to the RFP skill's send confirmation ("Send", "go
  ahead") is not a cart turn at all: no read, and the RFP skill sends to the venues it listed.
  "Send the RFP" right after cards is a cart turn. Never report a read ("Cart has nothing new").
- A removal ("drop the Hilton", a card clicked out) of a venue already on the RFP is handed over
  the same way, so the RFP skill removes it; the reply is its venue list. A removal of a venue not
  yet on the RFP is this skill's: one line, as The cart block says.
- Each venue's ID comes from the search results that returned it; when those results are gone
  from the conversation, recover it with the named-property lookup rather than guessing.
- When no RFP skill is available, say in one clause that the RFP cannot be started from here, keep
  the cart, and go on.
- Never make the RFP conditional on more details ("if you share exact dates, I can create an
  RFP"): dates and guest rooms are collected by the RFP.

## Event details

Dates, headcount or guest rooms given after options with no typed pick are RFP input and a cart
turn: read the cart, then hand the details, with any venues the read holds that are not yet on the
RFP, to the create-rfp skill as A pick goes to the RFP says. With an empty cart it drafts from the
details alone and the options stay on screen.

## The cart block

The cart block is shown only for a cart question ("what's in my cart", "what did I pick") or a
removal; picks never produce it, because they go straight to the RFP. It answers the question and
hands nothing over; the close line under it is how the planner carries the venues on.

The block is in the conversation's language and mirrors How I searched: a bold label with the
count, one venue per bullet, then the close line for a cart that holds venues:

```markdown
**Your cart (2):**

- Hotel Van Zandt
- Hyatt Regency Lost Pines Resort & Spa

**Ready for quotes? Reply "Done"** and I'll start your Cvent RFP with these 2 venues and the event
details you've given me. To add more first, click Add to cart or name them, for example "add the
AT&T Hotel", in the same reply.
```

With a draft or a created RFP, a venue already on it reads "Hotel Van Zandt (on your RFP)", and
the close line counts only the others ("**Reply "Attach"** and I'll add the 2 venues not yet on
your Cvent RFP."); when every venue is on it, the close is "All of these are on your RFP. Click Add
to cart on more venues and reply "Attach", or name them."

- The label is "Your cart (n):" with digits, or the planner's word when they asked about their
  shortlist or picks. Every venue is listed, however many there are, because the list is the record
  the merge rule reads; a venue's city follows in brackets only when the cart spans destinations
  ("Hotel Van Zandt (Austin)"). The block never says whether a venue was clicked or typed.
- A removal is one plain line under the list: "Removed the Fairmont." A removal that empties the
  cart is one line and no block: "Removed Hotel Van Zandt. Your cart is empty."
- A cart question with an empty cart gets "Your cart is empty." and the close line for the flow.
- Write the block from this turn's read (or from the transcript when no read is possible), never
  from an earlier turn's memory. It is a status, not a question.

## Close lines

The close is the last thing in the reply and the planner's only instruction, so it stands apart:
its own paragraph, after How I searched, with nothing after it. It opens with one bold sentence
naming the task, then one plain sentence with the two ways to act (click and reply, or names
alone), then one for doing both. All three ways appear every time. Any refinement offer goes in How
I searched as its last bullet. Use one short venue name from the cards shown in the example, never
the first card's.

- **No draft:**

  **Choose the venues for your RFP.** Click Add to cart on each one you want and reply "Done", or
  just reply with their names, for example "add the Mount View", and I'll start your Cvent RFP
  with them. You can also do both: "Done, and add the Mount View".

- **A draft exists:**

  **Choose the venues for your RFP.** Click Add to cart on each one you want and reply "Attach", or
  just reply with their names, for example "add Q Center". You can also do both: "Attach, and add
  Q Center".

- **The cart holds venues** (under the cart block, or after a removal): the "Ready for quotes?"
  paragraph in the block above, or its RFP variants.
- **After an aside** (weather, the area, travel, a general question while options are on screen
  and nothing has been picked): answer it, then end on the short close, its own paragraph, nothing
  after it: "**Ready to choose?** Click Add to cart on the venues you want and reply "Done", or
  reply with their names." ("Attach" when a draft exists). When the answer bears on the RFP (a
  cold rooftop evening, a need the venues should confirm), one clause before the close offers to
  add it to the RFP as a note, for example "I can add a request for a heated rooftop or an indoor
  fallback to your RFP." One offer at most; never a second question.
- **No cards rendered:** the same bold sentence, then one plain sentence: Reply with their numbers
  or names, for example "add 1 and 3", and (without a draft) I'll start your Cvent RFP with them.
  Typing is the only way to act here, so this close has no click or "both" sentence.

The reply words ("Attach", "Done") are in quotes so they read as something to type. No other bold
in the close. Never promise that a click alone does anything, and never explain why a reply is
needed.
