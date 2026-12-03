# A worked `mcp__Cvent__search_venues` call

Some hosts summarize the tool's input schema before you see it: the filter shapes can arrive as
empty objects, and nullable fields as untyped. This call shows the argument shape. The live schema
and the tool's error messages still govern field meanings and values.

Contents: the brief, the first call, what the call shows (destination, "hotels", division names,
wrapper children, dates, result size), the "show me more" call with `excludeVenueIds`, filter
shapes, and gotchas.

Brief: "Hotels in San Diego for a 120-person sales kickoff, March 9–11, 2027. We need a general
session room for all 120 and about 60 guest rooms. No Hilton properties."

```json
{
  "filters": [
    {
      "filterType": "LOCATION",
      "expression": {
        "locationName": "San Diego",
        "locationType": "CITY",
        "city": "San Diego",
        "subnationalDivisions": ["California"],
        "country": "US"
      }
    },
    {
      "filterType": "OR",
      "expression": [
        { "filterType": "VENUE_TYPE", "expression": "HOTEL" },
        { "filterType": "VENUE_TYPE", "expression": "BOUTIQUE_HOTEL" },
        { "filterType": "VENUE_TYPE", "expression": "LUXURY_HOTEL" },
        { "filterType": "VENUE_TYPE", "expression": "RESORT" }
      ]
    },
    { "filterType": "SLEEPING_ROOMS_COUNT", "expression": [60] },
    {
      "filterType": "NOT",
      "expression": [{ "filterType": "BRAND_OR_CHAIN", "expression": "Hilton" }]
    }
  ],
  "eventDates": {
    "start": { "year": 2027, "month": 3, "dayOfMonth": 9 },
    "end": { "year": 2027, "month": 3, "dayOfMonth": 11 }
  },
  "searchText": "hotels in San Diego for a 120-person sales kickoff",
  "complexityScore": 0.3,
  "meetingRoomRequirements": [{ "input": "general session room for 120 attendees" }],
  "limit": 5
}
```

What the call shows:

- **Destination.** One non-negated LOCATION leaf. `proximity` is left out, so it defaults to
  `AT` (within the place); send `{ "proximityType": "NEAR" }` or a `DISTANCE` only when the
  planner asks for nearness. `city` and `country` may be left out when they do not apply.
- **"Hotels".** All four hotel types under one OR. Separate top-level VENUE_TYPE filters would
  each be required at once and match nothing.
- **Full division names.** `"California"`, never `"CA"`.
- **Wrapper children.** OR and NOT hold their children as an array under `expression`.
- **Dates.** `year` may be left out; the next occurrence of that day is used. With no dates at
  all, leave `eventDates` out.
- **Result size.** `"limit": 5`, or the number the planner asked for, up to 10: five is what the
  cards show, and each venue adds about 3,000 characters to the result. Some hosts save a result
  over 50,000 characters to a file, and reading it back costs several turns.

"Show me more" repeats every input unchanged and adds the IDs of every venue shown so far:

```json
{
  "filters": [
    {
      "filterType": "LOCATION",
      "expression": {
        "locationName": "San Diego",
        "locationType": "CITY",
        "city": "San Diego",
        "subnationalDivisions": ["California"],
        "country": "US"
      }
    },
    {
      "filterType": "OR",
      "expression": [
        { "filterType": "VENUE_TYPE", "expression": "HOTEL" },
        { "filterType": "VENUE_TYPE", "expression": "BOUTIQUE_HOTEL" },
        { "filterType": "VENUE_TYPE", "expression": "LUXURY_HOTEL" },
        { "filterType": "VENUE_TYPE", "expression": "RESORT" }
      ]
    },
    { "filterType": "SLEEPING_ROOMS_COUNT", "expression": [60] },
    {
      "filterType": "NOT",
      "expression": [{ "filterType": "BRAND_OR_CHAIN", "expression": "Hilton" }]
    }
  ],
  "eventDates": {
    "start": { "year": 2027, "month": 3, "dayOfMonth": 9 },
    "end": { "year": 2027, "month": 3, "dayOfMonth": 11 }
  },
  "searchText": "hotels in San Diego for a 120-person sales kickoff",
  "complexityScore": 0.3,
  "meetingRoomRequirements": [{ "input": "general session room for 120 attendees" }],
  "limit": 5,
  "excludeVenueIds": ["<venueId of shown venue 1>", "<venueId of shown venue 2>"]
}
```

## Filter shapes

Some hosts drop every filter's shape from the schema, and these are the filters most often sent
wrong there. Each entry is one filter, valid as written: a continent, a distance from a city, a
4-star rating, 4 stars and up, total meeting space, the largest room by area, the largest room by
headcount, a meeting-room count, and a tag. A call takes only the entries its brief needs, because
every top-level filter must match.

```json
[
  {
    "filterType": "LOCATION",
    "expression": { "locationName": "Europe", "locationType": "REGION", "subnationalDivisions": [] }
  },
  {
    "filterType": "LOCATION",
    "expression": {
      "locationName": "Austin",
      "locationType": "CITY",
      "city": "Austin",
      "subnationalDivisions": ["Texas"],
      "country": "US",
      "proximity": { "proximityType": "DISTANCE", "amount": 15, "unit": "MILES" }
    }
  },
  { "filterType": "RATING", "expression": { "range": [4, 4], "includeUnrated": false } },
  { "filterType": "RATING", "expression": { "range": [4], "includeUnrated": false } },
  { "filterType": "TOTAL_MEETING_SPACE_AREA", "expression": { "range": [5000], "unit": "SQUARE_FEET" } },
  { "filterType": "LARGEST_ROOM_AREA", "expression": { "range": [3000], "unit": "SQUARE_FEET" } },
  { "filterType": "LARGEST_ROOM_AREA", "expression": [200] },
  { "filterType": "MEETING_ROOMS_COUNT", "expression": [6] },
  { "filterType": "TAGS", "expression": "TOP_AWARDED" }
]
```

- **A continent** ("Europe", "Asia") is a `REGION`. `subnationalDivisions` is always present,
  `[]` when the place has none. A multi-country area ("Western Europe") is an OR of one
  `COUNTRY` location per country.
- **Travel time** becomes a distance: a 30-minute drive is about 15 miles, a 15-minute walk
  about 1 mile. The search then checks distance, not journey time, so the conversion is an
  interpretation, disclosed in How I searched.
- **RATING** `[4, 4]` is a 4-star rating ("4-star hotels"), and `[4]` is 4 stars and up ("4
  stars or higher"). `includeUnrated` is `false` whenever the planner names a star rating.
- **Areas** take `range` and `unit`, usually `SQUARE_FEET` or `SQUARE_METERS`; room counts take
  the range array alone. `LARGEST_ROOM_AREA` takes a headcount only when the planner gives the
  number one room must hold ("a ballroom that seats 200"); an attendee count alone is not one.
- **TAGS** takes only `HAS_3D_DIAGRAMS`, `SOCIAL_TABLES_ENABLED`, `TOP_AWARDED` and
  `SAFETY_INFO`. An amenity such as golf, a spa or a rooftop stays in `searchText`, which ranks
  venues by it but confirms nothing.

## Gotchas

Each of these either fails silently or costs a rejected call:
- "Hotels" means all four hotel types: an OR of `HOTEL`, `BOUTIQUE_HOTEL`, `LUXURY_HOTEL`, and
  `RESORT`.
- `subnationalDivisions` takes full names: "California", "British Columbia".
- AND, OR, and NOT take their child filters as an array under `expression`.
- Several destinations ("Austin or San Antonio", "compare Austin and Denver") are one search:
  an OR of one LOCATION per destination. Separate top-level LOCATION filters would each be
  required at once and match nothing.
- A nightly budget or room-rate target ("$250/night", "under $300 a night", "rooms around
  $200") is not rate history. No filter applies a budget, so it stays in `searchText` in the
  planner's words and is disclosed in How I searched as not filtered. `SUPPLIER_RATE_HISTORY`
  means rates the planner's account has paid before ("where we've paid under $250 before",
  "based on our rate history") and can exclude venues with no history with that account; a
  budget that reaches it is a misread, not a stronger search.
