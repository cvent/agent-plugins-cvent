# Terminology

Cvent-specific terms used in this skill. Read if a term's meaning is unclear
during execution.

---

## Custom Event Fields

Account level fields configured by Program Administrators. Capture
organization-specific data such as region, cost center, campaign ID, business
unit. Definitions come from `mcp__Cvent__list_custom_fields`. Answers are saved on the
draft via `mcp__Cvent__save_event_draft`.

**pageVisibility** — Object on each field definition. `essentialEventCreationForm`
true means the field appears when creating an Essentials event. The skill uses
this to filter. The API does not.

**choices** — `details.choices` on choice fields. Each has `id` and `text`.
Show `text`. Send `text` in `customFieldAnswers`.

Answers are lists of strings. One element for single-answer fields. One or more
for multi-choice. Saving merges per field: mentioned fields are replaced,
unmentioned fields are unchanged, an empty list clears the answer.

---

## Templates

Pre-configured settings applied to enforce brand and compliance. Options depend
on custom field answers. Configured by Program Administrators.

**Categories:** BRANDING, WEBSITE, REGISTRATION, SURVEY, DATA_PRIVACY,
EMAIL_SETTINGS. "Theme" in the Cvent UI is BRANDING at the backend.

**Display names.** Users see the display name, never the backend name.

| Backend category | Display name |
|---|---|
| BRANDING | Theme |
| WEBSITE | Website |
| EMAIL_SETTINGS | Email template |
| SURVEY | Survey |
| REGISTRATION | Registration |
| DATA_PRIVACY | Data privacy |

---

## Language and locale

Not accepted on the public contract. Every event is created in English with the
United States locale. The skill shows both in the summary and never sends
either.
