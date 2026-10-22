# Venue search results style guide

Help the planner decide which venues deserve a closer look or an RFP. Each entry is a compact
block of short lines: the venue's name, what distinguishes it, its figures in a fixed order, and
the evidence for the planner's qualitative needs. Every reply that presents venues follows this
guide: a shortlist, more results, a comparison, an answer about one venue, or a selection
confirmation. Entries and cards carry what Cvent has on file for each venue; answers to the
planner's questions draw on that and on your own knowledge of the venue, as SKILL.md's Venue
sourcing section describes.

When the host renders venue cards (`render_venues`, see
[venue-cards.md](venue-cards.md)), the cards carry the entries: the reply is the headline sentence,
How I searched, and the next step, and the Shortlist layout and Venue entries sections below apply
only when no cards render. Figures, Fit evidence, Emphasis, Field meanings, Missing information,
and Writing style govern the card content as well.

## Contents

- Shortlist layout
- Venue entries
- Figures
- Fit evidence
- Emphasis
- Field meanings
- Missing information
- Other venue replies
- Writing style
- Examples
- Settle before writing

## Shortlist layout

When presenting in text, always use this structure:

```markdown
Here are {shown} of {totalVenueHits} {shared venue description} for {the searched brief}:

### 1. {Venue name}
{entry lines}

### 2. {Venue name}
{entry lines}

**How I searched:** {interpretations, flexibility used, sources, gaps across the shortlist}

{One next step}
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
- **Entries:** numbered in provider order, so the planner can pick by number.
- **How I searched:** one short paragraph after the entries covering the remaining consequential
  interpretations, previously authorized flexibility used, estimates taken from an RFP, the source
  of the evidence lines ("Outdoor details come from venue listings."), and the missing-information
  line described below. Leave it out when there is nothing to disclose.
- **Next step:** at most one, chosen by SKILL.md step 7.

## Venue entries

When presenting in text, always use this exact entry structure:

```markdown
### {n}. {Venue name}
*{City}, {state or province, otherwise country name} · {distinguishing descriptors}*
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

| Field | Reads |
|---|---|
| `numberOfMeetingRooms` | 8 meeting rooms |
| `numberOfSleepingRooms` | 310 guest rooms |
| `largestMeetingRoomSpace` | largest room 450 m² |
| `numberOfCommittableSleepingRooms` | 240-room block |
| `totalMeetingSpace` | 3,200 sq ft meeting space |
| `seatingCapacity` | seats 90 banquet |
| `standingCapacity` | reception for 120 |
| `airportDistance` | 12 km from the airport |
| `yearRenovated` | renovated 2022 |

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

Headlines, labels, and How I searched text carry no other bold or italics; only the How I searched
label is bold. A broad brief has no bold in its entries.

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
  is reception capacity; neither confirms classroom, theater, or another layout. A meeting-room
  count alone establishes neither breakout size nor simultaneous availability.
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

In a shortlist, gaps get one line in How I searched instead of notes on each entry. Name the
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

## Other venue replies

- **More results:** cards when the host renders them, otherwise the shortlist layout; numbered
  from 1 again, with the headline "Here are {shown} more …". The continuation total counts matches after exclusions, so it is never compared
  with the first search's total.
- **Comparison**, when the planner asks for one: cards with the compared figures first when the
  host renders them, otherwise a table with a row per venue in provider order
  (or the order the planner asked for). The first column is the venue name linked to `profileUrl`.
  The other columns are the brief's needs, with the planner's ask in the header. Right-align
  numbers, and write "not listed" in a cell whose field is missing. Below the table, add a one-line
  note for a venue only when it has evidence a cell cannot hold.

  ```markdown
  | Venue | Room block (need 180) | Meeting rooms (need 4) | Airport (max 15 km) |
  |---|---:|---:|---:|
  | [Harbour House](https://venues.example/harbour-house) | 240 | 8 | 12 km |
  | [Airport Court](https://venues.example/airport-court) | 200 | 6 | 5 km |
  ```

- **A question about a venue already shown:** a direct answer, drawing on its returned fields and
  on what you know of the venue, without repeating the entry. Answer the question that was asked at
  the length it needs: one to three sentences for a factual check, more for "what is this hotel
  like", "which of these would suit a board retreat", or a comparison the planner reasons through
  with you. A returned figure is quoted as Cvent's; a fact from your own knowledge is attributed
  only when the two disagree, when it may have changed, or when the planner asks where it came from.
- **A venue not shown before**, such as a named-property lookup: the heading, identity line, and
  figures line, then the direct answer to the planner's question as the last line, ending with the
  profile link. When the lookup finds nothing, answer from what you know of the property and say
  that it did not appear in Cvent search results for that location, so it cannot be added to a
  selection or an RFP from here.
- **Selection confirmation:** after each change, the whole selection by name and city: "Your
  selection: Aqua Hotel, Chicago; Blackstone Hotel, Chicago."

## Writing style

The facts carry the reply. Write the way a sourcing specialist briefs a colleague:

- **Describe with facts.** Venue type, place, and listed figures describe the venue. Marketing
  words ("nestled", "boasts", "in the heart of", "world-class", "hidden gem", "stunning") become the
  fact behind them or go.
- **Name the feature and its figure**, not its significance ("iconic", "a testament to").
- **Let numbers carry size**, without intensifiers ("truly", "incredibly", "perfectly").
- **Use "is" and "has"** in place of "features a", "serves as", or "offers".
- **End each clause at the fact**, with no trailing phrase such as ", showcasing …" or
  ", making it ideal for …".
- **Open on the headline and close on the next step.** The first and last sentences carry content,
  not greetings or sign-offs ("Great question!", "I'd be happy to", "I hope this helps", "Let me
  know if …", "In summary").
- **Give reasons, not endorsements.** Evidence replaces "worth a look", "perfect for your event",
  and "Here's what stood out".
- **State facts directly**, without contrast framing ("not only … but also", "more than just").
- **State gaps plainly** in How I searched, without hedges ("could potentially", "it's worth
  noting", "based on available information").
- **Attribute your own knowledge in one short clause** where the source matters ("from what I know
  of the hotel", "as of a few years ago"), not as a hedge on every sentence.
- **Keep one name per venue:** its name, or its type ("the hotel"), used the same way throughout.
- **Punctuation:** middle dots separate the parts of identity and figures lines; evidence clauses
  use colons and semicolons; sentences use commas and periods. Bold and italics follow Emphasis.
  Replies contain no em dashes, exclamation marks, or emoji.
- **How I searched reports the search**, not the reasoning behind it ("To approach this
  systematically …").

## Examples

The venues, URLs, and values are fictional. Inputs list only the facts each example needs, not
complete tool payloads. Use live results in actual replies.

### Numeric asks, one city

**Brief:** "Find Barcelona hotels for our residential conference: a block of 180 guest rooms, at
least four meeting rooms, within 15 km of the airport."

**Returned:** `totalVenueHits: 2`, in this order:

- Harbour House: `HOTEL`; Barcelona, Spain; `rating: { score: 4, ratingType: STAR }`;
  `numberOfMeetingRooms: 8`; `numberOfSleepingRooms: 310`; `numberOfCommittableSleepingRooms: 240`;
  `largestMeetingRoomSpace.metric: 450`; airport distance 12 km;
  `profileUrl: https://venues.example/harbour-house`.
- Airport Court: `HOTEL`; Barcelona, Spain; `rating: { ratingType: BLANK }`;
  `numberOfMeetingRooms: 6`; `numberOfSleepingRooms: 220`; `numberOfCommittableSleepingRooms: 200`;
  airport distance 5 km; `profileUrl: https://venues.example/airport-court`.

**Reply:**

```markdown
Here are the 2 hotels in Barcelona that match a 180-room block, at least four meeting rooms, and
airport distance within 15 km:

### 1. Harbour House
*4-star*
**8 meeting rooms (need 4)** · 310 guest rooms · largest room 450 m² · **240-room block (need 180)** · **12 km from the airport (max 15 km)** · [View on Cvent](https://venues.example/harbour-house)

### 2. Airport Court
*Unrated*
**6 meeting rooms (need 4)** · 220 guest rooms · **200-room block (need 180)** · **5 km from the airport (max 15 km)** · [View on Cvent](https://venues.example/airport-court)

Want me to also search hotels farther than 15 km from the airport?
```

Barcelona and the hotel type are shared, so they sit in the headline, and the identity line keeps
only the rating, which differs. The three figures the brief asked about are bold; guest rooms and
the largest room stay plain. The brief has no qualitative needs, so the link ends the figures
line.

### Qualitative need, several cities

**Brief:** "Independent hotels in Denver or Boulder for a 40-person leadership retreat, with a
patio or rooftop for the group dinner."

**Returned:** `totalVenueHits: 23`; the first three, all with a `BLANK` rating and an
"Independent / Other" chain:

- Larkspur House: `HOTEL`; Boulder, Colorado; `numberOfMeetingRooms: 5`;
  `numberOfSleepingRooms: 48`; `totalMeetingSpace.imperial: 3200`; `seatingCapacity: 90`; the
  listing describes a rooftop terrace overlooking the Flatirons;
  `profileUrl: https://venues.example/larkspur-house`.
- Tenth Street Hotel: `BOUTIQUE_HOTEL`; Denver, Colorado; `numberOfMeetingRooms: 3`;
  `numberOfSleepingRooms: 70`; `seatingCapacity: 60`; the listing describes "inviting spaces that
  bring people together"; `profileUrl: https://venues.example/tenth-street`.
- Millrace Inn: `HOTEL`; Boulder, Colorado; affiliation Preferred Hotels & Resorts;
  `numberOfMeetingRooms: 4`; `numberOfSleepingRooms: 135`;
  `largestMeetingRoomSpace.imperial: 1800`; the listing describes a creekside patio;
  `profileUrl: https://venues.example/millrace-inn`.

**Reply:**

```markdown
Here are 3 of 23 independent hotels in Denver and Boulder for a 40-person leadership retreat with
a patio or rooftop for the group dinner:

### 1. Larkspur House
*Boulder, Colorado · Hotel*
5 meeting rooms · 48 guest rooms · **seats 90 banquet**
Patio or rooftop: **rooftop terrace facing the Flatirons**. [View on Cvent](https://venues.example/larkspur-house)

### 2. Tenth Street Hotel
*Denver, Colorado · Boutique hotel*
3 meeting rooms · 70 guest rooms · **seats 60 banquet** · [View on Cvent](https://venues.example/tenth-street)

### 3. Millrace Inn
*Boulder, Colorado · Hotel · Preferred Hotels & Resorts member*
4 meeting rooms · 135 guest rooms · largest room 1,800 sq ft
Patio or rooftop: **creekside patio**. [View on Cvent](https://venues.example/millrace-inn)

**How I searched:** Patio and rooftop details come from venue listings. None of these hotels lists
a rating, and a patio or rooftop isn't listed for Tenth Street Hotel.

Want to see more options?
```

"Independent" is shared, so it sits in the headline; the types differ, so each identity line shows
its own. The affiliation appears because the brief is about independence. The group dinner makes
banquet seating a figure the brief calls for, so it is bold; Larkspur House's total meeting space
is returned but left out, because the brief does not call for it. Tenth Street Hotel's
listing copy names no patio, rooftop, or other space for the dinner, so its evidence line is left out and the gap goes in How I
searched. The 40 attendees annotate no figure, since the planner gave no number for seating or
rooms.

### Missing capacity evidence and a direct follow-up

**Brief:** "Find Barcelona venues for 200 people in classroom seating, within 15 km of the airport."

**Returned:** Harbour House as above, among other venues; none returns classroom capacity.

**Entry and How I searched:**

```markdown
### 1. Harbour House
*Barcelona, Spain · Hotel · 4-star*
8 meeting rooms · 310 guest rooms · largest room 450 m² · **12 km from the airport (max 15 km)** · [View on Cvent](https://venues.example/harbour-house)

**How I searched:** Classroom capacity isn't listed for any of these venues.
```

**Follow-up:** "Does Harbour House fit 200 in classroom seating?"

**Answer:** "Cvent lists no classroom capacity for Harbour House. Its largest room is 450 m², and at
the usual classroom density of 1.5 to 2 m² a seat that is roughly 225 to 300 seats, so 200 is
plausible but tight once a stage or an irregular room shape takes space. Worth confirming in the
RFP."

The listing's gap is stated, the returned figure is quoted as Cvent's, and general knowledge turns
it into an answer the planner can act on, marked as an estimate. A question the result cannot
answer at all, such as what the neighborhood is like or how the hotel compares with a competitor,
is answered from your own knowledge in the same direct way.

## Settle before writing

A reply streams to the planner as it is written, so it is written once, top to bottom. Settle
these before the first entry:

- The values every venue shown shares, which go in the headline and nowhere else.
- Each venue's distinguishing descriptors, rating wording, and category values in plain language.
- The figures for every entry in the fixed order and wording, with an ask only beside a figure the
  planner gave a number for.
- The evidence clause for each stated qualitative need, held to the bar in Fit evidence, and which
  needs go in the gap line.
- What is bold (the brief's figures and each evidence feature) and the italic identity line.
- Whether a fit blurb was returned, to relay word for word.
- At most one next step.

Every figure traces to a returned field, every other claim to the result or to what you know of
the venue, and the wording follows Writing style. A mistake noticed partway through gets one
correction line in How I searched; the reply never restarts or repeats entries.
