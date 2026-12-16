# Direct mode

A user asks to look up contacts (Pattern C1), create a contact (Pattern C2), update a contact's fields (Pattern C3), delete a contact (Pattern C4) or merge two contacts (Pattern C5). Read this file when a user prompt invokes the skill. SKILL.md defines the Resolution step; this file defines the boundary check, intent detection, Pattern C1, the lookup output and how to output each STOP. Patterns C2 to C5 live in `references/writes.md`.

## Contents

- Output rules for the Resolution step
- Boundary check and intent detection
- Pattern C1: Lookup (read-only)
- Patterns C2 to C5: writes
- Checklist (direct mode)

## Output rules for the Resolution step

- **STOP** → output the stop message, then each `notes` line verbatim on its own line. Nothing else.
- **Step 1 candidates** → output the Contact Candidate Template from SKILL.md, then any `notes` lines.
- **Step 1 page limit reached** → output the SKILL.md page-limit stop message.

## Boundary check and intent detection (REQUIRED before any tool call)

**1. Boundary check.** Apply the SKILL.md boundary table. If the request belongs to `event-attendee-management` → output the Scope table's decline line for "a person on an event" and stop. DO NOT call any tool. If the boundary is unclear → ask with the Boundary Clarification Template. DO NOT call any tool first.

Boundary Clarification Template (required content):

```
Do you want to change [first last]'s contact record in the address book (it applies everywhere they appear), or their details on [event / a specific event] only?
1. The address-book contact record.
2. Their record on an event.
```

On 1 → continue here. On 2 → output the Scope decline line for "a person on an event", naming the event if the user gave one.

**2. Out of scope.** Apply the SKILL.md Out of scope table. If the request is out of scope → output its decline line and stop. DO NOT call any tool.

**3. Intent detection.** Match the prompt against every row of this table. If exactly one row matches, use it. If 2 or more rows match, or no row matches → ask with the Intent Clarification Template. DO NOT call any tool first. Vague verbs such as "handle", "deal with", "sort out", "clean up", "fix up" + a contact match no row; they always go to the Intent Clarification Template.

| Prompt contains | Pattern |
| --- | --- |
| "find", "look up", "show", "search", "do we have", "is there a contact", "how many records", "more than one record", "which contacts" + a name, email or company | C1 — Lookup |
| "create", "add", "new contact", "save" + a person's details, with no event | C2 — Create |
| "update", "change", "fix", "edit", "correct", "set" + a contact field (name, email, title, company, phone, address, pronouns, designation, salutation, website, social URL) or a custom field, with no event | C3 — Update |
| "delete", "remove from the address book", "get rid of", "purge" + a contact, with no event | C4 — Delete |
| "merge", "combine", "same person", "duplicate(s) of", "dedupe", "consolidate" + two contacts | C5 — Merge |

"Remove [name]" with no object → ask: `Do you want to delete [first last]'s contact record from the address book, or remove them from an event?` On "event" → Scope decline line.

"Update [name]'s email" when the new email belongs to another contact the user also names ("Jake's two records, keep the work email") is a merge, not an update → C5.

Intent Clarification Template (required content):

```
I can do one of these things for [contact name or "this contact"]:
1. Look up the contact record and show what is on it.
2. Create a new contact.
3. Update a field on the contact record (name, email, title, company, phone, address, or a custom field).
4. Delete the contact record.
5. Merge two duplicate records into one.
Which one do you want?
```

Use the contact's name if the prompt gives one; otherwise use "this contact". If the reply picks none of the options (for example "yes") → output: `Reply 1, 2, 3, 4 or 5 to choose what to do.` DO NOT call any tool.

When the user picks an option, keep every detail from the original prompt (names, email, field and value) and continue with that pattern. DO NOT ask again for anything the original prompt gave.

## Pattern C1: Lookup (READ-ONLY)

**Step C1-1.** Extract the lookup key from the prompt: contact id, email, first and last name, one name, or company, plus any extra filter the user gave (`contactType`, created or modified dates). If none can be extracted (the user asked for "all contacts" or "the address book") → STOP. DO NOT call `list_contacts`. Output: `This skill looks up specific contacts. Give me a name, email or company to search for. For the full address book, use Cvent's contact export.`

Extract any extra fields the user asked to see (phone, address, pronouns, custom field answers). A request that names a custom field adds `include = ['customFields']` to the call.

**Step C1-2.** Run SKILL.md Step 1. Apply its skip rule, paging rule and STOP conditions exactly as written. A C1 lookup with 2 or more results is not a STOP: list them all with `templates/lookup-result.md` (the candidate table is for writes).

**Step C1-3.** Output `templates/lookup-result.md`. This step makes no tool calls. DO NOT call any write tool.

- Row order: sort by last name, then first name.
- Default columns: Name, Email, Company, Title.
- Extra columns: add one per field the user asked for; use "(empty)" for a value not present. Phones and addresses appear ONLY when asked for.
- Duplicate hint: when 2 or more results share an email, a mobile phone, a work phone or a `sourceId`, add this line to `notes`: `[N] of these records share [an email / a phone number / a source ID] and may be the same person. Say "merge" and name the two records to compare them.` DO NOT add the hint for a shared name alone. DO NOT propose a merge yourself.

## Patterns C2 to C5: writes

When Intent detection picks Pattern C2, C3, C4 or C5 → read `references/writes.md` now, before any tool call, and follow it. A lookup never reads that file.

## Checklist (direct mode)

- ☐ The boundary check ran first; an event-scoped request was declined or clarified with no tool call.
- ☐ The Out of scope table was checked before intent detection, and a decline made no tool call.
- ☐ Pattern C1: a lookup key was extracted, no write tool was called, `templates/lookup-result.md` was used, and phones or addresses appear only because the user asked.
- ☐ Pattern C1: the duplicate hint appeared only for a shared email, phone or source ID, never for a shared name.
- ☐ Patterns C2 to C5: `references/writes.md` was read before the first tool call, and every item on its checklist is complete.

🛠️ Generated by AI - edited and modified by a human
