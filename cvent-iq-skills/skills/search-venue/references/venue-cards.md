# Venue cards

How to fill `mcp__Cvent__render_venues` so the cards answer the planner's brief. Read this before the first
`mcp__Cvent__render_venues` call in a conversation. The tool's input schema is the contract for every field,
prop and allowed value; this file is the judgment the schema cannot carry.

## Contents

- What a card shows
- Figures: the StatList
- Evidence: the FitEvidence
- Needs: the Row of StatusLabels
- Layout rules
- From the search result to a venue entry
- Headline and labels
- Example
- After the call

## What a card shows

Every card has a frame the server owns: the photo, the venue name (which opens its Cvent profile),
its location, type and rating, and an Add to cart button, which puts the venue in the planner's
cart (SKILL.md, The cart). Below the name sits the **card body**, the
one part you write. You write it **once per result set**, in `slots.card_body`, and every card
renders the same block from its own venue's data. Per-venue facts never go in the block; they go in
that venue's entry under `stats`, `evidence` and `needs`, and the block reaches them by relative
bindings.

## Figures: the StatList

One `StatList` of two to four `VenueStat`s, the same figures on every card, in this order:

1. The figures the brief asks about, in the brief's order, each `"emphasis": "emphasized"`. The
   ask counts whether or not it has a number: "near a major airport" emphasizes airport distance
   as much as "within 15 km of the airport" does. Every emphasized figure carries a `note`: the
   planner's ask as `asked: <ask>`, in their words and language ("asked: 6+", "asked: max 15 km",
   "asked: near the airport"). The card marks the row with a check and reads the note to screen
   readers beside it. A plain figure has no note.
2. Then meeting rooms, guest rooms and the largest room, until the list has four rows.

Which figure a phrase in the brief asks about:

| The brief says | Emphasized figure | `note` |
|---|---|---|
| "6 breakouts", "at least 10 meeting rooms" | `meeting_rooms` | "asked: 6+" |
| "200 guest rooms", "everyone stays on site", "a room block for 180" | `guest_rooms` (`room_block` when the brief says block) | "asked: 200+" / "asked: everyone on site" |
| "a plenary for 250", "one room that seats 300" | `largest_room` or `banquet_seats`, as the brief frames it | "asked: 250+" |
| "a seated dinner for 120", "banquet for 90" | `banquet_seats` | "asked: 120+" |
| "a reception for 300", "standing cocktail for 150" | `reception` | "asked: 300+" |
| "near the airport", "close to a major hub", "within 15 km of the airport" | `airport` | "asked: near the airport" / "asked: max 15 km" |
| "recently renovated", "renovated since 2020" | `renovated` | "asked: recent" / "asked: since 2020" |

An attendee count on its own ("a 250-person incentive trip") asks about no figure and annotates
nothing; it goes in the headline. A need with no figure behind it (a spa, beachfront, in-house AV)
is evidence or a status label, never an emphasized figure. Drop a figure no shown venue lists. Use
the wording and units of the results style guide's Figures table for `label` and the stat values
("meeting rooms", "guest rooms", "largest room"; "2,400 sq ft", "12 km"). A stat value is the
venue's pre-formatted figure with its unit; the label carries the name, so the value does not
repeat it.

Icons, by figure: `office-chair` meeting rooms · `bed` guest rooms or room block · `canvas-ruler`
room or meeting-space area · `utensils` banquet or dining · `airplane` airport distance · `calendar`
dates or renovation year.

## Evidence: the FitEvidence

When the brief states a qualitative need (outdoor space, a spa, in-house AV), one
`FitEvidence` bound to `evidence/title` and `evidence/text`. In each venue's `evidence`,
`title` is the need in the planner's words and `text` the concrete feature the listing presents for
it, held to the style guide's Fit evidence bar: a named space or service, paraphrased, with a number
when the listing states one. When the search result carries a fit blurb for the venue, it opens
`text` verbatim. A venue whose listing shows nothing for the need leaves `evidence` out; its card
shows no description and the gap goes in How I searched, with what you know of the venue when you know
it. When the brief states no qualitative need, or no shown venue lists evidence for it, leave the
`FitEvidence` out of the block.

## Needs: the Row of StatusLabels

When the brief states more qualitative needs than the evidence carries, one `Row` with
`"children": { "path": "needs", "componentId": "<your StatusLabel id>" }` and a `StatusLabel` bound
to `text` and `listed`. Every venue's `needs` lists the same needs in the same order, in the
planner's words, with `listed` true only when the listing shows the need. A card shows a label only
for a need its venue lists; a need with `listed` false shows nothing, so a card never suggests a
venue has what its listing lacks, and the gap goes in How I searched ("A spa isn't listed for
Tenth Street Hotel."). Leave `needs` out of every venue, and the Row out of the block, when the
evidence covers the only need.

## Layout rules

- A broad brief with no numbers and no qualitative needs: the three required figures (meeting
  rooms, guest rooms, largest room), no emphasis, no evidence, no needs.
- A comparison request: the cards again, with the compared figures first.
- "Show more": the new page as cards.
- A reorder request: the same venues in the new order, no search.
- A question about one venue already shown: text, no cards.
- A named-property lookup: that venue alone as one card (with any close name matches), and "Is
  this the one?" under it.
- Every text in the block and the entries (labels, notes, evidence, needs, headline, card labels) is
  in the conversation's language.

## From the search result to a venue entry

| `mcp__Cvent__search_venues` field | Entry field |
|---|---|
| `venueId`, `name`, `profileUrl` | the same, copied exactly |
| `heroImage.large`, else `heroImage.original`, else `mainImage.large`, else `mainImage.original` | `imageUrl`, copied exactly; left out when the venue has neither |
| `city` + `stateProvinceCode`, else `city` + `countryName` | `location`: "Chicago, IL", "Barcelona, Spain" |
| `venueType` | `venueType` in plain language: "Boutique hotel" |
| `rating` | `rating` per the style guide's Field meanings: "4-star", "5-star Forbes"; left out when unrated |
| `numberOfMeetingRooms` | `stats.meeting_rooms` |
| `numberOfSleepingRooms` | `stats.guest_rooms` |
| `largestMeetingRoomSpace` (`imperial` as "sq ft"; `metric` as "m²" when the planner works in metric) | `stats.largest_room` |
| `seatingCapacity` | `stats.banquet_seats` |
| `standingCapacity` | `stats.reception` |
| `airportDistance` (`imperial` as "mi"; `metric` as "km", same rule) | `stats.airport` |
| `numberOfCommittableSleepingRooms` | `stats.room_block` |
| `yearRenovated` | `stats.renovated` |

The stat keys are examples: you choose them, and the only rule is that every key a `VenueStat`
binds appears in at least one venue's `stats`. A venue that does not list a figure leaves that key
out; the card shows the `notListed` label.

Before the call, check every entry against that venue in the search result: `venueId`, `name`,
`profileUrl` and `imageUrl` each match a value the result holds, character for character. The
entries are ready when every URL in them appears in the result.

## Headline and labels

The `headline` is the style guide's headline sentence: how many of `totalVenueHits` are shown and
the brief as searched, interpretations included ("3 of 41 Chicago hotels for a 120-person sales
kickoff"; "Here are the 4 …" when every match is shown), then the action in a few words, so it sits
on the cards themselves: "Add the ones you want to your cart, then reply "Attach"." with an RFP
draft in this conversation, or "… then reply "Done"." without one; the whole headline stays under
300 characters. The three `labels` are yours to write in
the conversation's language; English and German examples: `notListed` "not listed" / "nicht
angegeben", `imageUnavailable` "Photo unavailable" / "Kein Foto verfügbar", `viewProfile` "View on
Cvent" / "Auf Cvent ansehen".

## Example

Brief: a 120-person sales kickoff in Chicago, six breakout rooms, a banquet for 120, near O'Hare,
with in-house AV and a rooftop for the reception. One venue shown here; a real call lists each venue
the reply presents.

```json
{
  "language": "en-US",
  "labels": { "notListed": "not listed", "imageUnavailable": "Photo unavailable", "viewProfile": "View on Cvent" },
  "headline": "3 of 41 Chicago hotels for a 120-person sales kickoff",
  "slots": {
    "card_body": [
      { "id": "figure_list", "component": "StatList",
        "children": ["fig_meeting_rooms", "fig_banquet", "fig_airport", "fig_guest_rooms"] },
      { "id": "fig_meeting_rooms", "component": "VenueStat", "icon": "office-chair", "emphasis": "emphasized",
        "note": "asked: 6+", "label": "meeting rooms", "value": { "path": "stats/meeting_rooms" } },
      { "id": "fig_banquet", "component": "VenueStat", "icon": "utensils", "emphasis": "emphasized",
        "note": "asked: 120+", "label": "banquet seats", "value": { "path": "stats/banquet_seats" } },
      { "id": "fig_airport", "component": "VenueStat", "icon": "airplane", "emphasis": "emphasized",
        "note": "asked: near O'Hare", "label": "to O'Hare", "value": { "path": "stats/airport" } },
      { "id": "fig_guest_rooms", "component": "VenueStat", "icon": "bed",
        "label": "guest rooms", "value": { "path": "stats/guest_rooms" } },
      { "id": "need_labels", "component": "Row", "gap": "s", "wrap": true,
        "children": { "path": "needs", "componentId": "need_label" } },
      { "id": "need_label", "component": "StatusLabel", "text": { "path": "text" }, "listed": { "path": "listed" } },
      { "id": "fit_evidence", "component": "FitEvidence",
        "title": { "path": "evidence/title" }, "text": { "path": "evidence/text" } }
    ]
  },
  "venues": [
    {
      "venueId": "3f1c9a20-0000-4000-8000-000000000001",
      "name": "Lakeshore Conference Hotel",
      "location": "Chicago, IL",
      "venueType": "Hotel",
      "rating": "4-star",
      "imageUrl": "https://images.cvent.com/CSN/3f1c9a20/images/hero_LARGE.jpg",
      "profileUrl": "https://www.cvent.com/venues/chicago/hotel/lakeshore-conference-hotel/venue-3f1c9a20-0000-4000-8000-000000000001",
      "stats": { "meeting_rooms": "18", "banquet_seats": "450", "airport": "6 mi", "guest_rooms": "512" },
      "evidence": { "title": "Breakout rooms", "text": "18 meeting rooms across two conference levels." },
      "needs": [
        { "text": "In-house AV", "listed": true },
        { "text": "Rooftop reception space", "listed": false }
      ]
    }
  ]
}
```

"Near O'Hare" names no distance, so `fig_airport`'s note repeats the ask in words; the attendee
count annotates nothing. The card labels In-house AV only; the missing rooftop goes in How I
searched. `figure_list`, `need_labels` and `fit_evidence` are referenced by nothing, so they are the
block's entries and appear in the card in that order; `fig_*` hang off the list and `need_label` is
the Row's template.

## After the call

The cards are the venue list. The reply opens on the headline sentence, carries How I searched when
there is something to disclose, and closes on the close line from SKILL.md step 7; it repeats no
venue entry. The cards a successful call shows stay in the conversation, and a later call adds a
second set beside them, so each reply makes one successful call. Calling again "to change what the
cards show", as the tool's description puts it, answers the planner's next request: a comparison, a
reorder, more options. A slip you notice after the call, such as a photo URL the result did not
hold, goes in How I searched in one clause, and the cards stay as they are. Two cases the cards handle without changing the options: a venue whose result has no
`heroImage` and no `mainImage` leaves `imageUrl` out, and its card shows the `imageUnavailable`
label; a rejected `mcp__Cvent__render_venues` call shows no cards and lists every problem as `path: message`
with the fix, so correct all of them in one new call with the same venues. A photo never removes a venue from the
list: the result names any venue whose photo will not show, and the reply says so in one clause
and neither re-searches nor swaps the venue. When the host does not render MCP Apps, or the planner
says no cards appeared, present the venues in text with the layout in the results style guide.
