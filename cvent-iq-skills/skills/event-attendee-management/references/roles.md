# Roles (direct mode, Pattern 5)

A user asks to add or remove an attendee's role, or to add a person as a team member. Read this file when `references/direct-mode.md` Intent detection picks Pattern 5. `references/writes.md` holds the Rules for every write, the Step P2-5 confirmation gate, the Step P3-4 session search and the register flows this file reuses; read it first.

`update_attendee` adds and removes attendee roles. It changes nothing else. A role can only be assigned to a **registered** attendee: registration status `Accepted`.

## Contents

- Steps P5-1 to P5-9
- Register, then assign
- Checklist (roles)

**Step P5-1 — Tool check.** Confirm `update_attendee` is in the available tool list, under any connector name, AND its schema has `rolesToAdd`. If either fails → STOP. Output: `Role changes aren't available in your Cvent connection. No changes were made.` Some connectors show an older schema for this tool, with `contact` and `registration` objects; that schema fails this check.

**Step P5-2 — Map the request to a role (ZERO tool calls).** Map the user's words with this table. Use the first row that matches.

| User says | Role | Display name |
| --- | --- | --- |
| "speaker room moderator", "speaker ready room" | `SPEAKER_ROOM_MODERATOR` | Speaker room moderator |
| "speaker", "presenter" | none | STOP: speaker rule below |
| "check-in staff", "check-in", "OnArrival user", "OnArrival access" | `OA_USER` | Check-in staff (OnArrival) |
| "global moderator", "event moderator", "moderator for all sessions" | `GLOBAL_MODERATOR` | Global moderator |
| "session moderator", "moderator of / for [session]" | `SESSION_MODERATOR` | Session moderator |
| "audience engagement global moderator" | `AUDIENCE_ENGAGEMENT_GLOBAL_MODERATOR` | Audience engagement global moderator |
| "audience engagement moderator", "Q&A moderator", "polls moderator" | `AUDIENCE_ENGAGEMENT_MODERATOR` | Audience engagement moderator |
| "video host" | `VIDEO_HOST_MODERATOR` | Video host |
| "moderator" with no other role word | ambiguous | Ask with the Role Clarification Template |

Any other role word, or a team-member request with no role named → ask with the Role Clarification Template. For a team-member request, the first line is `Which role should [first last or "this person"] have as a team member?`

Role Clarification Template (required content):

```
Which role do you want for [first last or "this attendee"]?
1. Session moderator (specific sessions)
2. Global moderator (all sessions)
3. Audience engagement moderator
4. Audience engagement global moderator
5. Speaker room moderator
6. Video host
7. Check-in staff (OnArrival)
```

Speaker rule: this tool has no speaker role and no speaker profile fields → STOP with no tool call. Output: `This skill can't add speakers or edit speaker profiles. Add [first last] as a speaker in Cvent directly.`

Sub-intent: "add", "make", "assign", "set as", "give" → add (`rolesToAdd`). "remove", "revoke", "take off", "no longer" → remove (`rolesToRemove`). Neither → ask: `Do you want to add or remove the [display name] role for [first last]?`

A **team member** is a registered attendee with a role; Cvent has no separate team-member record. A team-member request, or a request to register a person and give them a role ("register Dana and make her check-in staff"), is a **register-then-assign** request. It is always an add.

**Step P5-3 — Resolve.** Run SKILL.md Resolution Steps 1–3. Apply every skip rule and STOP condition. If Step 2 returned 2 or more attendees → STOP and output the Attendee Candidate Template from `references/writes.md`. DO NOT pick one. If Step 2 returned 0 attendees and this is a register-then-assign request → Register, then assign (the person isn't in the event).

**Step P5-4 — Registered gate (adds only).** Run SKILL.md Step 4 (`attendee_details`). A remove skips this gate.

- Status `Accepted` → Step P5-5. For a team-member request, first output: `In Cvent, a team member is a registered attendee with a role. [first last] is registered, so this assigns the [display name] role.`
- Not `Accepted`, register-then-assign request → Register, then assign.
- Not `Accepted`, any other request → STOP. Output: `[first last] is [status] in [event title]. Roles can only be assigned to registered attendees. No changes were made.`

**Step P5-5 — Sessions.** `GLOBAL_MODERATOR`, `AUDIENCE_ENGAGEMENT_GLOBAL_MODERATOR` and `OA_USER` cover the whole event and get no `sessionIds`. If the user named sessions for one of them, say: `[display name] covers the whole event, not single sessions.` and keep the role without sessions. For every other role, when the user named a session or the role is `SESSION_MODERATOR`:

1. **Single-session check.** Call `list_sessions` with `event = { id }` and no other filter. An Essentials event has one platform-created session; its agenda entries are program items, not sessions.
2. Exactly 1 session and no more results → use that session's ID, whatever session or agenda item the user named. If the user named a different title, add this line to the preview: `[event title] has one session, "[session title]". The role applies to it; agenda items such as "[name given]" can't be targeted on their own.`
3. 2 or more sessions, or more results exist:
   - Sessions named → find each with the Step P3-4 `list_sessions` logic and result handling. NEVER pick from 2 or more matches.
   - `SESSION_MODERATOR` with no session named → ask: `Which session(s) should [first last] moderate in [event title]? Name up to 10.`
   - Any other role with no session named → send no `sessionIds`.
4. More than 10 sessions named → STOP. Output: `A role can cover at most 10 sessions in one change. You gave [N]. Split the list and ask again.`
5. 0 sessions → STOP. Output: `[event title] has no sessions, so I can't assign [display name]. No changes were made.`

**Step P5-6 — OnArrival permissions (`OA_USER` adds only).** Send `oaPermissions` only for permissions the user named, with the access level they gave. The fields are `OnArrivalLogin`, `OnArrivalCheckIn`, `OnArrivalCheckInNewReg`, `OnArrivalNewReg`, `OnArrivalAttendeeList`, `OnArrivalAttendeeDetails`, `OnArrivalManageTeamMembers`, `OnArrivalAttendeeHubNotifications`, `OnArrivalPremiumLaunch` and `AttendeeHub`. Levels are `FULL_ACCESS` and `NO_ACCESS`; `READ_ONLY` is valid only for `OnArrivalAttendeeDetails` and `OnArrivalManageTeamMembers`. A permission that matches no field, or a level the field doesn't accept → ask which field and level the user means.

**Step P5-7 — Preview.** No read tool returns an attendee's current roles, so the preview shows only the requested change. Output the Role Preview Template. DO NOT write yet.

Role Preview Template (required content):

```
Attendee: [first last] ([email]) — Event: [event title]
| Role | Change | Sessions |
| --- | --- | --- |
| [display name] | [Add | Remove] | [session titles, or "Whole event"] |
Reply "yes" to apply [N] change(s), or tell me what to adjust. Nothing has been changed yet.
```

Add these lines directly above the `Reply "yes"` line when they apply (required content):

| When | Line |
| --- | --- |
| `OA_USER` add with permissions | `OnArrival permissions: [field = level, one per line].` |
| `OA_USER` add with no permissions named | `This change sets no OnArrival permissions. To set them, name each permission and its access level.` |
| `OA_USER` remove | `Warning: removing check-in staff access revokes all of [first last]'s OnArrival permissions. They are not restored if the role is added back; each one must be set again.` |

Confirmation: apply the Step P2-5 gate rules, where N is the number of rows in the preview. All rows go in ONE `update_attendee` call.

**Step P5-8 — Write.** Read `references/mcp-tool-map.md` now if it has not been read in this conversation. Call `update_attendee` with `{ attendee: { id: <attendee ID> }, event: { id: <event ID> }, rolesToAdd?: [ { role, sessionIds?, oaPermissions? } ], rolesToRemove?: [ { role, sessionIds? } ] }`, holding only the confirmed rows. Omit `rolesToAdd` or `rolesToRemove` when it would be empty. NEVER send contact or registration fields to this tool.

| Result | Action |
| --- | --- |
| `NOT_FOUND`, `VALIDATION_FAILED` or any other error | Output the error text verbatim inside a code block, then: `No changes were made.` DO NOT retry or change the payload. |
| Success | Step P5-9. |

**Step P5-9 — Result.** Output ONLY if the Step P5-8 call actually executed in this run and succeeded. The response is the only source of role state: `updated.roles` for what changed, `current.roles` for the roles after the write.

Role Result Template (required content):

```
Updated roles for [first last] ([email]) in [event title]:
- Added: [display names from updated.roles, or "none"]
- Removed: [display names from updated.roles, or "none"]
- Roles now: [display names from current.roles, or "none"]
```

If `updated.roles` is empty → output instead: `No change: [first last] [already had | did not have] the [display name] role. Roles now: [current.roles display names, or "none"].`

## Register, then assign

Reached from Step P5-3 (the person isn't in the event) or Step P5-4 (in the event, not `Accepted`), for a register-then-assign request only. Each write keeps its own preview and its own "yes".

1. **Plan line.** Output: `[In Cvent, a team member is a registered attendee with a role. ][first last or the email] isn't registered for [event title] yet, so this registers them first, then assigns the [display name] role. Each step has its own confirmation.` The first sentence is for team-member requests only.
2. **Register.**
   - Not in the event → run Pattern 4 in `references/writes.md` as a register request, from Step P4-1 (it asks for the email if none was given).
   - In the event, not `Accepted` → run Pattern 2 in `references/writes.md` as a registration edit with `status` = `Accepted`, from Step P2-4 (its status and admission item rules apply).
3. **Assign.** Go to Step P5-5 with the attendee ID only after the registration write returns `state = COMPLETED`, or a `PROCESSING` re-read shows `Accepted`. If the registration stopped or is still processing → output: `[first last] isn't registered yet, so I didn't assign the [display name] role. Roles can only be assigned to registered attendees.`

## Checklist (roles)

- ☐ `references/writes.md` and `references/mcp-tool-map.md` were read before the first write call.
- ☐ The `rolesToAdd` schema check passed, and the role came from the Step P5-2 table or the user's choice.
- ☐ A speaker request was declined with no tool call.
- ☐ Every add ran the registered gate. A register-then-assign request registered the person first when needed, and showed the plan line.
- ☐ `sessionIds` and `oaPermissions` hold only what the user named, or the one session of a single-session event.
- ☐ The preview showed only the requested change, and an `OA_USER` remove showed the revoke warning.
- ☐ The result came from `updated.roles` and `current.roles`.

🛠️ Generated by AI - edited and modified by a human
