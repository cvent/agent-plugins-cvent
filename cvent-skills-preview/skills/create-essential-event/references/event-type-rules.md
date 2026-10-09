# Event Type Rules

Reference for Steps 1 and 3. Read before collecting any event details.

---

## Essentials events

In-person field marketing events and internal meetings. Attending format is
always IN_PERSON and internal event type is always MEETING. The server locks
both. Submitting either as an input returns a validation finding.

Common types: team meetings, lunch and learns, happy hours, training sessions,
all-hands meetings, team standups, office socials, field marketing events,
customer dinners, roadshow stops.

---

## Trigger phrases that indicate Essentials

"essentials event", "simple event", "basic event", "quick event", "internal
event", "field marketing event", "lunch and learn", "happy hour", "all-hands",
"team meeting", "office social", "team standup", "training session", "customer
dinner", "roadshow event", "in-person event".

---

## Trigger phrases that indicate a different skill

**Webinar:** "webinar", "virtual event", "virtual session", "online event",
"live-streamed", "online training", "remote panel", "virtual broadcast",
"virtual presentation", "hosted online", "live stream".

**Standard:** "conference", "summit", "annual event", "hybrid event",
"multi-day conference", "standard event".

Let the user know this skill covers Essentials only and a separate skill handles
their request.

---

## Event details for Essentials

| Field | Required | Default if not provided | Notes |
|---|---|---|---|
| Title | Yes | None. Ask if missing | Only required field |
| Start Date | No | 30 days from today | ISO 8601 in tool call |
| Start Time | No | 8:00 AM | |
| End Time | No | 8:30 AM | |
| Timezone | No | Account timezone | IANA in tool call, abbreviation in summary |
| Language | No | English | |
| Locale | No | USA | |
| Capacity | No | Omitted (unlimited) | Pass only if the user gives a number. Never ask |
| Location | No | Omitted | Only set if the user explicitly mentions one |
| Description | No | Omitted | Only collect if the user provides |
| Internal Note | No | Omitted | Only collect if the user provides. The API enforces length limits |

Every applied default is surfaced in the summary so the user can change it before
publishing. Multi-turn corrections are never about missing fields. Defaults fill
every gap.

---

## Fields that do not apply to Essentials

Do not ask for or submit any of these. The server returns a validation finding
if they are sent:

- Attending format (server locks to IN_PERSON)
- Event category (server locks to MEETING)
- Virtual capacity (Webinar and Standard only)
- Planner info (Standard only)
- Features (Essentials has a fixed feature set, returned read-only)

---

## Location codes

Country: ISO 3166-1 alpha-2, two letters (US, GB, AU).
State or province: ISO 3166-2 subdivision code (US-TX, US-CA, GB-ENG).

If a location cannot be resolved to a valid ISO code, ask the user to clarify.
Do not guess or approximate.

---

## Template categories resolved for Essentials

All six: BRANDING, WEBSITE, REGISTRATION, EMAIL_SETTINGS, SURVEY, DATA_PRIVACY.

The server resolves each category automatically:
- No valid options: skipped silently
- One valid option: preselected and persisted without user input
- Multiple valid options: TEMPLATE_SELECTION_REQUIRED finding until one is stored

Template options depend on custom field answers. Changing an answer recomputes
the options and revalidates any stored selections.
