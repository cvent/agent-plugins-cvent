# Event Type Rules

Reference for Steps 1 through 3. Read before collecting any event details.

---

## Essentials events

In-person field marketing events and internal meetings. The server locks
attending format to IN_PERSON, category to MEETING, and the feature set.
Submitting any of those as inputs returns a validation finding. All six
template categories are resolved.

Common types: team meetings, lunch and learns, happy hours, training sessions,
all-hands meetings, team standups, office socials, field marketing events,
customer dinners, roadshow stops.

---

## Trigger phrases that indicate Essentials

"essentials event", "simple event", "basic event", "quick event", "internal
event", "field marketing event", "lunch and learn", "happy hour", "all-hands",
"team meeting", "office social", "team standup", "training session", "customer
dinner", "roadshow event", "in-person event", "offsite", "workshop".

## Trigger phrases that mean a different skill

**Webinar:** "webinar", "virtual event", "virtual session", "online event",
"live-streamed", "online training", "remote panel", "virtual broadcast",
"hosted online", "live stream".

**Standard:** "conference", "summit", "annual event", "hybrid event",
"standard event".

Only when the user explicitly asks for one of these, say that Webinar and Standard
events are not supported. Otherwise say nothing about other event types.

---

## Event details

| Field | Required | Default if not provided | Notes |
|---|---|---|---|
| Title | Yes | None. Ask. | |
| Start date | No | 30 days from today | Ask once before defaulting |
| Start time | No | 8:00 AM | Ask once before defaulting |
| End date | No | Same day as the start date | Multi day: the user's range or day count (start date plus count minus 1) |
| End time | No | 30 minutes after the start time | Ask once before defaulting. The user's end time or duration wins. See End time in SKILL.md |
| Multi day times | No | 8:00 AM on the first day to 5:00 PM on the last day | Ask once before defaulting |
| Timezone | Asked if unknown | None. Ask | The user's, then the venue's, then ask. IANA name in `event.timezone`. Required before READY. Shown in every summary |
| Language | No | Not sent | English applies. Optional `language` on `EventDetails` is a follow up |
| Locale | No | Not sent | United States applies. Optional `locale` on `EventDetails` is a follow up |
| Capacity | No | Omitted | Pass only if the user gives a number. Never ask |
| Location | No | Omitted | Set when the user names a venue or gives an address. Use only what they gave |
| Description | No | Omitted | Only if the user provides it or asks for one, drafted from the brief |
| Dress code | No | Omitted | Only if the user provides |
| Internal note | No | Omitted | Only if the user provides |

Every applied default appears in the summary so the user can change it before
the event is created.

---

## Dates and times

Send the timezone in `event.timezone` as an IANA name.

Timezone, in order: the one the user states, then the venue's, then ask. A city
that appears only in the event title is not a venue. The tool rejects anything
that is not an IANA name, so map first. Maps without a question: Eastern, EST,
or EDT to `America/New_York`; Central (US) to `America/Chicago`; Pacific to
`America/Los_Angeles`; SGT to `Asia/Singapore`. Abbreviations that fit more than
one zone get a question: CST (US Central, China, or Cuba), IST (India, Ireland, or
Israel), BST (British Summer Time or Bangladesh). A venue that is only a country with
several zones (US, Canada, Australia, Brazil) gets a question for the city.

If the user doesn't know their timezone, ask which city they are in. If they
still can't say, tell them the event needs a timezone and do not save. Leaving
`event.timezone` out is not an option: the server would apply the planner's
profile timezone at execution, which the skill cannot know, so the times would be
wrong.

The tool does not read the timezone from the venue. The skill does that.

A venue or city the user gives settles the timezone, so do not ask: a London venue
with BST is `Europe/London`. Never show the user the term IANA.

A date before today returns `EVENT_DATES_IN_PAST`, and the server moves the dates.
Ask for a future date instead. This covers the end date too. Never accept the
suggested date without asking.

End before start is rejected with an ERROR finding. The skill checks it before
saving and asks which dates to use.

---

## Location

Set when the user names a venue or gives an address. Use only the fields they gave. Fields available:

| Field | Format |
|---|---|
| `locationName` | Venue name |
| `address1` | Street |
| `address2` | Suite or floor |
| `city` | |
| `state` | ISO 3166-2 subdivision code, e.g. `US-TX` |
| `postalCode` | |
| `countryCode` | ISO 3166-1 alpha-2, e.g. `US` |
| `phone` | |
| `showVenueLocation` | Boolean, defaults true |
| `latitude`, `longitude` | Decimal degrees |

If a country or state can't be resolved to a valid ISO code, ask the user to
clarify. Don't guess. An unknown code returns `EVENT_FIELD_INVALID`.

A city or venue given here also answers the timezone question. See Dates and
times.

---

## Template categories

All six resolve for Essentials: BRANDING, WEBSITE, REGISTRATION, SURVEY,
DATA_PRIVACY, EMAIL_SETTINGS.

Server behavior per category:
- No valid options: skipped silently
- One valid option: preselected, no finding
- Multiple valid options: `TEMPLATE_SELECTION_REQUIRED` until one is stored

Options depend on custom field answers. Changing an answer recomputes options
and clears any stored selection that no longer fits.

The finding path names the category when present, for example
`templateSelections.WEBSITE`. The first save may return a bare path, in which
case probe every unfilled category. `TEMPLATE_AUTO_SELECTED` names the categories
the server filled in (for example "Survey, Registration"). Do not list templates
for those categories while the user is choosing. Use the display names
from SKILL.md: BRANDING is shown as Theme and EMAIL_SETTINGS as Email template.

---

## Fields that do not apply

Don't ask for or submit these. The server rejects them:

- Attending format (locked to IN_PERSON)
- Event category (locked to MEETING)
- Features (fixed for Essentials)
- Virtual capacity (Webinar only)
- Planner info (Standard only)
