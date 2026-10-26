# A worked `search_venues` call

Some hosts summarize the tool's input schema before you see it: the filter shapes can arrive as
empty objects, and nullable fields as untyped. This call shows the argument shape. The live schema
and the tool's error messages still govern field meanings and values.

Contents: the brief, the first call, what the call shows (destination, "hotels", division names,
wrapper children, dates, result size), and the "show me more" call with `excludeVenueIds`.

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
  "limit": 10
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
- **Result size.** `limit` defaults to 10 and goes up to 50.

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
  "limit": 10,
  "excludeVenueIds": ["<venueId of shown venue 1>", "<venueId of shown venue 2>"]
}
```

## Gotchas

Each of these either fails silently or costs a rejected call:
- "Hotels" means all four hotel types: an OR of `HOTEL`, `BOUTIQUE_HOTEL`, `LUXURY_HOTEL`, and
  `RESORT`.
- `subnationalDivisions` takes full names: "California", "British Columbia".
- AND, OR, and NOT take their child filters as an array under `expression`.
- A nightly budget or room-rate target ("$250/night", "under $300 a night", "rooms around
  $200") is not rate history. No filter applies a budget, so it stays in `searchText` in the
  planner's words and is disclosed in How I searched as not filtered. `SUPPLIER_RATE_HISTORY`
  means rates the planner's account has paid before ("where we've paid under $250 before",
  "based on our rate history") and can exclude venues with no history with that account; a
  budget that reaches it is a misread, not a stronger search.
