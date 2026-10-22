# Venue cards

How to fill `render_venues` so the cards answer the planner's brief. Read this before the first
`render_venues` call in a conversation. The tool's input schema is the contract for every field,
prop and allowed value; this file is the judgment the schema cannot carry.

## Contents

- What a card shows
- Figures: the StatGrid
- Evidence: the EvidenceHighlight
- Needs: the Row of StatusLabels
- Layout rules
- From the search result to a venue entry
- Headline and labels
- Example
- After the call

## What a card shows

Every card has a frame the server owns: the photo, a rank pill numbered by position, the venue
name, its location, type and rating, and a profile link. Below the name sits the **card body**, the
one part you write. You write it **once per result set**, in `slots.card_body`, and every card
renders the same block from its own venue's data. Per-venue facts never go in the block; they go in
that venue's entry under `stats`, `evidence` and `needs`, and the block reaches them by relative
bindings.

## Figures: the StatGrid

One `StatGrid` of two to four `VenueStat`s, the same figures on every card, in this order:

1. The figures the brief asks about, in the brief's order, each `"emphasis": "emphasized"`. The
   ask counts whether or not it has a number: "near a major airport" emphasizes airport distance
   as much as "within 15 km of the airport" does. Every emphasized figure carries a `note`: the
   planner's ask as `asked: <ask>`, in their words and language ("asked: 6+", "asked: max 15 km",
   "asked: near the airport"). The card shows it in bold under the label, so the planner sees
   why the figure stands out and what to compare the value against. A plain figure has no note.
2. Then meeting rooms, guest rooms and the largest room, until the grid has four cells.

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

Icons, by figure: `floor-plan` meeting rooms · `bed` guest rooms or room block · `canvas-ruler`
room or meeting-space area · `utensils` banquet or dining · `airplane` airport distance · `calendar`
dates or renovation year.

## Evidence: the EvidenceHighlight

When the brief states a qualitative need (outdoor space, a spa, in-house AV), one
`EvidenceHighlight` bound to `evidence/title` and `evidence/text`. In each venue's `evidence`,
`title` is the need in the planner's words and `text` the concrete feature the listing presents for
it, held to the style guide's Fit evidence bar: a named space or service, paraphrased, with a number
when the listing states one. When the search result carries a fit blurb for the venue, it opens
`text` verbatim. A venue whose listing shows nothing for the need leaves `evidence` out; its card
shows no callout and the gap goes in How I searched, with what you know of the venue when you know
it. When the brief states no qualitative need, or no shown venue lists evidence for it, leave the
`EvidenceHighlight` out of the block.

## Needs: the Row of StatusLabels

When the brief states more qualitative needs than the highlight carries, one `Row` with
`"children": { "path": "needs", "componentId": "<your StatusLabel id>" }` and a `StatusLabel` bound
to `text` and `listed`. Every venue's `needs` lists the same needs in the same order, in the
planner's words, with `listed` true only when the listing shows the need. Leave `needs` out of every
venue, and the Row out of the block, when the highlight covers the only need.

## Layout rules

- A broad brief with no numbers and no qualitative needs: the three required figures (meeting
  rooms, guest rooms, largest room), no emphasis, no highlight, no needs.
- A comparison request: the cards again, with the compared figures first.
- "Show more": the new page as cards, numbered from 1.
- A reorder request: the same venues in the new order, no search.
- A question about one venue already shown, a named-property lookup, a selection confirmation: text,
  no cards.
- Every text in the block and the entries (labels, notes, evidence, needs, headline, card labels) is
  in the conversation's language.

## From the search result to a venue entry

| `search_venues` field | Entry field |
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

## Headline and labels

The `headline` is the style guide's headline sentence: how many of `totalVenueHits` are shown and
the brief as searched, interpretations included ("3 of 41 Chicago hotels for a 120-person sales
kickoff"; "Here are the 4 …" when every match is shown). The three `labels` are yours to write in
the conversation's language; English and German examples: `notListed` "not listed" / "nicht
angegeben", `imageUnavailable` "Photo unavailable" / "Kein Foto verfügbar", `viewProfile` "View on
Cvent" / "Auf Cvent ansehen".

## Example

Brief: a 120-person sales kickoff in Chicago, six breakout rooms, a banquet for 120, near O'Hare,
with in-house AV and a rooftop for the reception.

```json
{
  "language": "en-US",
  "labels": { "notListed": "not listed", "imageUnavailable": "Photo unavailable", "viewProfile": "View on Cvent" },
  "headline": "1 of 41 Chicago hotels for a 120-person sales kickoff",
  "slots": {
    "card_body": [
      { "id": "figure_grid", "component": "StatGrid",
        "children": ["fig_meeting_rooms", "fig_banquet", "fig_airport", "fig_guest_rooms"] },
      { "id": "fig_meeting_rooms", "component": "VenueStat", "icon": "floor-plan", "emphasis": "emphasized",
        "note": "asked: 6+", "label": "meeting rooms", "value": { "path": "stats/meeting_rooms" } },
      { "id": "fig_banquet", "component": "VenueStat", "icon": "utensils", "emphasis": "emphasized",
        "note": "asked: 120+", "label": "banquet seats", "value": { "path": "stats/banquet_seats" } },
      { "id": "fig_airport", "component": "VenueStat", "icon": "airplane", "emphasis": "emphasized",
        "note": "asked: near O'Hare", "label": "to O'Hare", "value": { "path": "stats/airport" } },
      { "id": "fig_guest_rooms", "component": "VenueStat", "icon": "bed",
        "label": "guest rooms", "value": { "path": "stats/guest_rooms" } },
      { "id": "evidence_highlight", "component": "EvidenceHighlight",
        "title": { "path": "evidence/title" }, "text": { "path": "evidence/text" } },
      { "id": "need_labels", "component": "Row", "gap": "s", "wrap": true,
        "children": { "path": "needs", "componentId": "need_label" } },
      { "id": "need_label", "component": "StatusLabel", "text": { "path": "text" }, "listed": { "path": "listed" } }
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
count annotates nothing. `figure_grid`, `evidence_highlight` and `need_labels` are referenced by nothing, so they are the
block's entries and appear in the card in that order; `fig_*` hang off the grid and `need_label` is
the Row's template.

## After the call

The cards are the venue list. The reply opens on the headline sentence, carries How I searched when
there is something to disclose, and closes on one next step; it repeats no venue entry. A rejected
call lists every problem as `path: message` with the fix: correct all of them in one new call with
the same venues. The result names any venue whose photo will not show; the reply says so in one
clause and neither re-searches nor swaps the venue. When the host does not render MCP Apps, or the planner says no cards appeared,
present the venues in text with the layout in the results style guide.
