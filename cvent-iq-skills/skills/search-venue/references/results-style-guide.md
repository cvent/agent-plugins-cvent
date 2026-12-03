# Venue search results style guide

Help the planner decide which venues deserve a closer look or an RFP. Each entry is a compact
block of short lines: the venue's name, what distinguishes it, its figures in a fixed order, and
the evidence for the planner's qualitative needs. Every reply that presents venues follows this
guide: the options, more options, a comparison, or an answer about one venue. Entries and cards
carry what Cvent has on file for each venue; answers to the planner's questions draw on that and on
your own knowledge of the venue, as SKILL.md's opening describes.

When the host renders venue cards (`mcp__Cvent__render_venues`, see
[venue-cards.md](venue-cards.md)), the cards carry the entries: the reply is the headline sentence,
How I searched, and the next step, and the Options layout and Venue entries sections below apply
only when no cards render. Figures, Fit evidence, Emphasis, Field meanings, Missing information,
and Writing style govern the card content as well.

This guide is in three files so each is read whole: this one; [results-replies.md](results-replies.md)
for Other venue replies, Writing style and Settle before writing; and
[results-examples.md](results-examples.md) for worked examples, read only when the venues are
presented in text. Read this guide and results-replies.md before the first reply that presents
venues.

## Contents

- Options layout
- Venue entries
- Figures
- Fit evidence
- Emphasis
- Field meanings
- Missing information
- Other venue replies, Writing style, Settle before writing (results-replies.md)
- Examples (results-examples.md)

## Options layout

When presenting in text, always use this structure:

```markdown
Here are {shown} of {totalVenueHits} {shared venue description} for {the searched brief}:

### 1. {Venue name}

{entry lines}

### 2. {Venue name}

{entry lines}

**How I searched:**

- {what the search matched on}
- {an interpretation or flexibility used, if any}
- {what is not confirmed: availability, gaps across the options}


{Close line from cart.md: one bold sentence naming the task; click and reply, or names alone; or both. Last in the reply.}
```

- **Headline:** one sentence with the number shown, `totalVenueHits`, and the brief actually
  searched, in the planner's words. When every match is shown, write "Here are the {n} …". Describe
  the search, not a promise that every venue meets every need. An interpretation that changes what
  the planner is looking at belongs here, such as "Bay Area" searched as San Francisco, Oakland,
  and San Jose. For an RFP-derived brief, name the RFP as the source.
- **Shared values go in the headline, once.** A value identical for every venue shown (the venue
  type, "independent", a city, a rating) is stated in the headline and left out of the entries:
  "Here are 4 of 23 independent boutique hotels in Denver for …". When no venue shown lists a
  rating, How I searched says so once.
- **Entries:** numbered in the order the search returned them, so the planner can pick by number.
- **How I searched:** after the entries, the bold label on its own line, then two to four short
  bullets, one fact each, in this order: what the search matched on; the remaining consequential
  interpretations, previously authorized flexibility used, or estimates taken from an RFP; what is
  not confirmed, such as availability for the dates, and the missing-information line described
  below; the source of the evidence lines ("Outdoor details come from venue listings.") when it
  matters, and, when no venue shown lists a rating, that fact once. A budget in the brief is one
  of the things not confirmed, stated the same way as availability: "The search doesn't check room
  rates, so the $250/night budget isn't confirmed; live rates come through an RFP." Leave it out
  when there is nothing to disclose.
- **Next step:** chosen by SKILL.md step 7; the wording is in cart.md, Close lines.
  A click on Add to cart posts nothing in the chat and gives you no turn, so every close asks the
  planner to reply after clicking. A pick starts the RFP when there is no draft and attaches to it
  when there is, so the close says which. When no cards render the entries are numbered, so the
  example may use numbers ("add 1 and 3") and the button is not mentioned. Never make the RFP
  conditional on more details, since dates and guest rooms are collected by the RFP. At most one
  refinement offer, as the last How I searched bullet, grounded in the brief or a visible
  difference among the venues shown ("To narrow this, I can limit it to hotels whose largest room
  is 10,000 sq ft or more."). Nothing follows the close.

## Venue entries

When presenting in text, always use this exact entry structure:

```markdown
### {n}. {Venue name}

_{City}, {state or province, otherwise country name} · {distinguishing descriptors}_
{figures, with the brief's figures in bold}
{Need}: **{concrete feature}**. [View on Cvent]({profileUrl})
```

- **Heading:** the number and the returned `name`, nothing else.
- **Identity line:** the location, then the descriptors that differ between the venues shown:
  venue type, rating, and an affiliation or brand when the brief is about chains or brands.
  Location is the city, then the returned state or province; when neither is returned, the country
  name: "Seattle, Washington", "Barcelona, Spain". The line is set in italics: it orients the
  planner but is not the answer. A value every venue shares moves to the headline; when nothing is
  left, the entry has no identity line.
- **Figures line:** numbers only, described under Figures. It always starts at the left margin, so
  the same figure lines up down the list.
- **Evidence line:** optional; see Fit evidence.
- **Profile link:** `[View on Cvent]({profileUrl})`, with `profileUrl` exactly as returned, always
  ends the entry's last line: after the evidence line, or after the last figure (joined with " · ")
  when there is no evidence line. The planner reads the evidence first and reaches the action last.

## Figures

The figures line carries every returned number the entry shows, in a fixed order, so the planner
compares venues by reading down the list:

1. The required three, whether or not the brief mentions them: `numberOfMeetingRooms`,
   `numberOfSleepingRooms`, `largestMeetingRoomSpace`.
2. Up to three more that the brief calls for, in the order the brief gives its needs.

Each figure appears only when returned. Use the same wording for a field in every entry:

| Field                              | Reads                     |
| ---------------------------------- | ------------------------- |
| `numberOfMeetingRooms`             | 8 meeting rooms           |
| `numberOfSleepingRooms`            | 310 guest rooms           |
| `largestMeetingRoomSpace`          | largest room 450 m²       |
| `numberOfCommittableSleepingRooms` | 240-room block            |
| `totalMeetingSpace`                | 3,200 sq ft meeting space |
| `seatingCapacity`                  | seats 90 banquet          |
| `standingCapacity`                 | reception for 120         |
| `airportDistance`                  | 12 km from the airport    |
| `yearRenovated`                    | renovated 2022            |

**The planner's ask** sits next to a figure only when the planner stated a number for that same
field: "8 meeting rooms (need 4)", "240-room block (need 180)", "12 km from the airport (max 15
km)". An attendee count is not a guest-room, seating, or area figure, so it annotates none of them.

## Fit evidence

**The evidence line** answers the planner's stated qualitative needs, one clause per need, in the
brief's order: `{Need}: {concrete feature}.` Two needs share the line with a semicolon: "Outdoor
space: courtyards and a lawn at the vineyard edge; Spa: full-service spa."

- **The need comes first**, in the planner's words, so the same need lines up down the list.
- **The feature is concrete and tied to the need:** a named space the listing presents as usable
  for that purpose, paraphrased. For an outdoor event space, that is a lawn, terrace, courtyard,
  or garden the listing offers for events. A number the listing states may stay: "Outdoor space:
  12,000 sq ft event lawn." Rooms that "open to the outdoors", unspecified "indoor and outdoor
  spaces", and scenery do not count; the need goes in the gap line of How I searched.
- **The line answers needs only.** The venue's type, style, and setting stay on the identity line
  or out of the reply.
- **Attribution is stated once** in How I searched, not on each line.

When the brief states no qualitative needs, the evidence line is left out. For a broad brief such
as "Find hotels in Barcelona," it carries one distinctive listing fact labeled by what it is
("Setting: courtyard garden."). Infer no event purpose the planner did not give.

**Fit blurb:** venue-specific fit text carried in the search response itself. When one is present,
it opens the evidence line verbatim: same wording and punctuation, nothing appended, even when it
repeats a figure. Evidence clauses may follow it. `description` and `listingText` are listing copy,
not fit blurbs. An absent blurb leaves no gap and gets no placeholder.

## Emphasis

Bold means "this answers your brief" and nothing else, so a glance down the list reads as the
answer:

- **Figures the brief calls for** are bold, with their ask: "**reception for 500**",
  "**240-room block (need 180)**". The required three stay plain unless the brief asks about them.
- **The feature in each evidence clause** is bold, not its need label: "Outdoor space:
  **courtyards and a vineyard-edge lawn**."
- **The identity line** is italic, as orientation.

Headlines, labels, How I searched text and the cart block carry no other bold or italics; only the
How I searched label and the cart label are bold. A broad brief has no bold in its entries.

## Field meanings

- **Rating:** `rating.score` with `rating.ratingType`: `STAR` reads "4-star", `FORBES` "5-star
  Forbes", `DIAMOND` "4 Diamond", `CATALUNYA` "4-star (Catalunya)". A missing score or a `BLANK`
  type reads "unrated". `diamondLevel` is a paid listing tier, not a rating, and stays out of replies.
- **Category values:** venue type, chain, brand, and affiliation read in plain language, never as
  raw values: `BOUTIQUE_HOTEL` is "Boutique hotel", a chain of "Independent / Other" is
  "independent", an affiliation reads "Preferred Hotels & Resorts member".
- **Guest rooms:** `numberOfSleepingRooms` is total inventory. `numberOfCommittableSleepingRooms` is
  the largest listed room block and never replaces the total. Neither establishes availability on
  the planner's dates.
- **Area:** the largest-room figure comes only from `largestMeetingRoomSpace`; total meeting space
  and the second-largest room never stand in for it. Show square feet ("2,400 sq ft") by default
  and square metres ("450 m²") when the planner works in metric, using the returned unit value.
  When only one unit is returned, show that one.
- **Capacity:** area is not headcount. `seatingCapacity` is banquet seating and `standingCapacity`
  is reception capacity; neither confirms classroom, theater, or another layout. `minCapacity` adds
  up every meeting room, each in its smallest layout: a venue-wide total, not one room's capacity or
  a minimum group size. A meeting-room count alone establishes neither breakout size nor
  simultaneous availability.
- **Distance:** label the unit. Airport distance is distance, not travel time.
- **Listing text:** `description` and `listingText` are the venue's own copy, not an assessment
  of fit; the How I searched attribution says evidence comes from listings. What you know of the
  property may confirm, qualify, or add to them.
- **Dining cost:** `restaurantPriceCategory` describes dining, not room rates or the event budget.

## Missing information

The search result drops zero values and empty lists, so a missing field means Cvent has nothing on
file for it, not that the venue lacks it. Figures and evidence lines come from the result, so a
missing field leaves its figure out and its need off the evidence line; what you know of the venue
goes in How I searched or in the answer to a question, never into a figure. Give no blanket
assurance that a venue meets the brief.

Across the options, gaps get one line in How I searched instead of notes on each entry. Name the
feasibility needs (capacity, meeting space, guest rooms, location) and the qualitative needs that
returned fields do not confirm: "Classroom capacity isn't listed for any of these venues." When
only some venues lack the evidence, name them in that line: "Outdoor space isn't listed for Tenth
Street Hotel or Millrace Inn." When you know the answer for a venue, add it to that line as your
own knowledge: "Outdoor space isn't listed for Millrace Inn, though the hotel has a creekside
patio."

When the planner asks directly about a requirement, limitation, or trade-off, answer from
everything you know: the returned fields first, then your knowledge of the venue, its brand, and
its city. "Not listed on Cvent" is a fact about the listing, not the end of an answer; say it and go
on with what you know, or say that you don't know. Describe a known shortfall as a shortfall, and a
figure you are unsure of as an estimate. Trade-off commentary appears only when the planner asks
for it.
