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
dinner", "roadshow event", "in-person event".

## Trigger phrases that mean a different skill

**Webinar:** "webinar", "virtual event", "virtual session", "online event",
"live-streamed", "online training", "remote panel", "virtual broadcast",
"hosted online", "live stream".

**Standard:** "conference", "summit", "annual event", "hybrid event",
"multi-day conference", "standard event".

Say this skill covers Essentials only and a separate skill handles their request.

---

## Event details

| Field | Required | Default if not provided | Notes |
|---|---|---|---|
| Title | Yes | None. Ask. | Max 300 characters, enforced by the API |
| Start date | No | 30 days from today | Ask once before defaulting |
| Start time | No | 8:00 AM | Ask once before defaulting |
| End time | No | 8:30 AM | Ask once before defaulting |
| Timezone | Asked if unknown | None. Ask | The user's, then the venue's, then ask. IANA name in `event.timezone`. Required before READY. Shown in every summary |
| Language | No | Not sent | English applies. Optional `language` on `EventDetails` is a follow up |
| Locale | No | Not sent | United States applies. Optional `locale` on `EventDetails` is a follow up |
| Capacity | No | Omitted | 1 to 999999. Pass only if the user gives a number. Never ask |
| Location | No | Omitted | Only if the user mentions a venue or address |
| Description | No | Omitted | Only if the user provides. Max 20000 characters |
| Dress code | No | Omitted | Only if the user provides |
| Internal note | No | Omitted | Only if the user provides. Max 300 characters |

Every applied default appears in the summary so the user can change it before
the event is created.

---

## Dates and times

`startDate` and `endDate` carry the local date and time the user gave, written
with a Z suffix. The tool reads them as local to `event.timezone`. Do not convert
to UTC and do not apply daylight saving offsets. Send the timezone separately in
`event.timezone` as an IANA name.

| Local time the user gave | Timezone | Sent as |
|---|---|---|
| Nov 3 2026, 9:00 AM | `America/Los_Angeles` | `2026-11-03T09:00:00.000Z` |
| Oct 30 2026, 9:00 AM | `America/Los_Angeles` | `2026-10-30T09:00:00.000Z` |
| Nov 12 2026, 6:00 PM | `America/Chicago` | `2026-11-12T18:00:00.000Z` |
| Dec 8 2026, 9:00 AM | `Asia/Singapore` | `2026-12-08T09:00:00.000Z` |
| Aug 23 2027, 9:00 AM | `Europe/London` | `2027-08-23T09:00:00.000Z` |

Timezone, in order: the one the user states, then the venue's, then ask. A city
that appears only in the event title is not a venue. The tool rejects anything
that is not an IANA name, so map first. Maps without a question: Eastern, EST,
or EDT to `America/New_York`; Central (US) to `America/Chicago`; Pacific to
`America/Los_Angeles`; SGT to `Asia/Singapore`. Abbreviations that fit more than
one zone get a question: CST, IST, BST. A venue that is only a country with
several zones (US, Canada, Australia, Brazil) gets a question for the city.

If the user doesn't know their timezone, ask which city they are in. If they
still can't say, tell them the event needs a timezone and do not save. Leaving
`event.timezone` out is not an option: the server would apply the planner's
profile timezone at execution, which the skill cannot know, so the times would be
wrong.

The tool does not read the timezone from the venue. The skill does that.

The draft returns start and end exactly as sent. Read them as local times in the
event's timezone for the summary. `2026-11-03T09:00:00.000Z` for a Pacific event
is 9:00 AM.

A date before today returns `EVENT_DATES_IN_PAST`, and the server moves the dates.
Ask for a future date instead. Never accept the suggested date without asking.

End before start returns `EVENT_FIELD_INVALID`.

---

## Location

Set whenever the user names a venue. Look it up with `places_search` and fill every address field below. If the user gives a full address, use it as given. Fields available:

| Field | Max | Format |
|---|---|---|
| `locationName` | 300 | Venue name |
| `address1` | 40 | Street |
| `address2` | 40 | Suite or floor |
| `city` | 40 | |
| `state` | 10 | ISO 3166-2 subdivision code, e.g. `US-TX` |
| `postalCode` | 25 | |
| `countryCode` | 2 | ISO 3166-1 alpha-2, e.g. `US` |
| `phone` | 50 | |
| `showVenueLocation` | | Boolean, defaults true |
| `latitude`, `longitude` | | Decimal degrees |

If a country or state can't be resolved to a valid ISO code, ask the user to
clarify. Don't guess. An unknown code returns `EVENT_FIELD_INVALID`.

A city or venue given here also answers the timezone question. See Dates and
times.

---

## Custom fields

`list_custom_fields` with `category: "Event"` returns every event custom field
in the account. The skill filters to the ones that apply here:

- `pageVisibility.essentialEventCreationForm` is true

Ignore `active`. Discard everything else. Follow `nextCursor` until it's absent.

For choice fields (`type` is "Choice - Single Answer" or "Choice - Multiple
Answers"), `details.choices` lists the only valid answers as `{id, text}`.
Show the user `text`. Send `text` in `customFieldAnswers`.

`required` is returned for Event fields. Required fields must be answered
before the save. Optional fields are offered, marked optional, and can be skipped. Required
fields can't be skipped. If no fields remain after filtering, continue without
custom fields.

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
the server filled in (for example "Survey, Registration"). Use the display names
from SKILL.md: BRANDING is shown as Theme and EMAIL_SETTINGS as Email template.

---

## Fields that do not apply

Don't ask for or submit these. The server rejects them:

- Attending format (locked to IN_PERSON)
- Event category (locked to MEETING)
- Features (fixed for Essentials)
- Virtual capacity (Webinar only)
- Planner info (Standard only)
