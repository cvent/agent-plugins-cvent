# Roles (direct mode, Pattern 5)

A user asks to add or remove an attendee's role, or to add a person as a team member. Read this file when `references/direct-mode.md` Intent detection picks Pattern 5. `references/writes.md` holds the Rules for every write, the Step P2-5 confirmation gate, the Step P3-4 session search and the register flows this file reuses; read it first.

`update_attendee` adds and removes attendee roles. It changes nothing else. A role can only be assigned to a **registered** attendee: registration status `Accepted`.

**Role rule for every event.** Every role add needs a registered attendee. When the person isn't in the event, add them as an invitee with `create_invitee`, register them with `update_attendee_registration`, and only then assign the role with `update_attendee`. When the person is in the event but not `Accepted`, register them with `update_attendee_registration`, then assign the role. NEVER stop a role add only because the person isn't registered; run Register, then assign instead. Removes never register anyone.

## Contents

- Order of steps
- Steps P5-1 to P5-9
- Register, then assign
- Checklist (roles)

## Order of steps

Run the steps in this order. The step IDs are fixed because other files point to them (SKILL.md Step 4 points to Step P5-4).

1. Step P5-1: tool check.
2. Step P5-2: sub-intent only (add or remove). It needs no tool call.
3. SKILL.md Step 1: resolve the event.
4. Step P5-3a: read the event type.
5. Step P5-2: map the role with the table for that event type. A speaker STOP on a non-Essentials event happens here, after the one `event_details` read and before any write.
6. Step P5-3: resolve the attendee (SKILL.md Steps 2–3).
7. Step P5-4 (adds only), then Steps P5-5 to P5-9, or Register, then assign.

**Step P5-1: Tool check.** Confirm `update_attendee` is in the available tool list, under any connector name, AND its schema has `rolesToAdd`. If either fails → STOP. Output: `Role changes aren't available in your Cvent connection. No changes were made.` Some connectors show an older schema for this tool, with `contact` and `registration` objects; that schema fails this check.

When a role add turns into Register, then assign, also confirm the tools that path needs before its first write: `create_invitee` (only when the person isn't in the event) and `update_attendee_registration`. If one is absent → STOP. Output: `[tool name] isn't available in your Cvent connection, so I can't register [first last or the email] before assigning the role. No changes were made.`

**Step P5-2: Map the request to a role.** Map the role only after the event type is known (Step P5-3a). Sub-intent below needs no tool call and can be settled first.

Essentials events (`type` = `CventEssentials`) use this table. Use the first row that matches.

| User says | Role | Display name |
| --- | --- | --- |
| "speaker", "presenter" | `SPEAKER_ROOM_MODERATOR` | Speaker |
| "check-in staff", "check-in", "OnArrival user", "OnArrival access" | `OA_USER` | Check-in Staff |
| "moderator", "chat moderator", "Q&A moderator", "polls moderator" | `AUDIENCE_ENGAGEMENT_MODERATOR` | Moderator |

Any other role word on an Essentials event, or an Essentials team-member request with no role named → ask with the Essentials Role Clarification Template (required content):

```
Which role do you want for [first last or "this attendee"]?
1. Speaker (shares video, audio and screen during the live presentation; may be featured on the event home page)
2. Check-in Staff (OnArrival access)
3. Moderator (moderates chat, Q&A question statuses and polls)
```

For an Essentials team-member request, the first line is `Which role should [first last or "this person"] have as a team member?`

Every other event type (Webinar `CventWebinar`, and any Standard event type) uses this table. Use the first row that matches.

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

Speaker rule (every event type except Essentials): this tool has no speaker role and no speaker profile fields → STOP before any write call and before attendee resolution. The only call made is the Step P5-3a `event_details` read. Output: `This skill can't add speakers or edit speaker profiles. Add [first last] as a speaker in Cvent directly.`

Sub-intent: "add", "make", "assign", "set as", "give" → add (`rolesToAdd`). "remove", "revoke", "take off", "no longer" → remove (`rolesToRemove`). Neither → ask: `Do you want to add or remove the [display name] role for [first last]?`

A **team member** is a registered attendee with a role; Cvent has no separate team-member record. **Every role add is a register-then-assign request** when the person isn't registered: a team-member request, a request to register a person and give them a role ("register Dana and make her check-in staff"), and a plain role add ("make Dana a session moderator") for someone who isn't in the event or isn't `Accepted`. A register-then-assign request is always an add.

**Display names.** Every preview and result names a role by the display name in the table for the event's type. In results, convert each role in `updated.roles` and `current.roles` the same way. On an Essentials event, a role that isn't in the Essentials table (for example `GLOBAL_MODERATOR` set elsewhere) takes its display name from the main table. A role in no table (for example `VIRTUAL_SESSION_ACCESS_LEVEL`) is shown as its raw value.

**Step P5-3: Resolve.** Run SKILL.md Resolution Steps 2–3 (Step 1 already ran; see Order of steps). Apply every skip rule and STOP condition. If Step 2 returned 2 or more attendees → STOP and output the Attendee Candidate Template from `references/writes.md`. DO NOT pick one. If Step 2 returned 0 attendees and this is an add → Register, then assign (the person isn't in the event). If Step 2 returned 0 attendees and this is a remove → STOP. Output: `[first last or the name given] isn't in [event title], so there is no role to remove. No changes were made.`

**Step P5-3a: Event type.** Call `event_details` with `ids = [<event ID>]` once, right after SKILL.md Step 1 resolves the event (or is skipped under its skip rule). Read `type`: `CventEssentials` → Essentials table; `CventWebinar` or any other value → the main table. If `type` is missing or the call fails → use the main table and add this line to the preview: `Couldn't confirm the event type for [event title], so roles follow the Webinar and Standard list.` Then finish Step P5-2. If the event type is already known from an `event_details` call earlier in this conversation for the same event ID, reuse it and skip the call.

**Step P5-4: Registered gate (adds only).** Run SKILL.md Step 4 (`attendee_details`). A remove skips this gate.

- Status `Accepted` → Step P5-5. For a team-member request, first output: `In Cvent, a team member is a registered attendee with a role. [first last] is registered, so this assigns the [display name] role.`
- Not `Accepted` (any status: No Response, Pending Approval, Denied Approval, Cancelled, Declined, Visited, Waitlisted) → Register, then assign.

**Step P5-5: Sessions.** `GLOBAL_MODERATOR`, `AUDIENCE_ENGAGEMENT_GLOBAL_MODERATOR` and `OA_USER` cover the whole event and get no `sessionIds`. If the user named sessions for one of them, say: `[display name] covers the whole event, not single sessions.` and keep the role without sessions.

**Essentials events** (`type` = `CventEssentials`). An Essentials event has one platform-created session; its agenda entries are program items, not sessions. Every other role (Speaker, Moderator) goes to that one session, fetched automatically, on adds and removes. NEVER ask the user which session.

1. Call `list_sessions` with `event = { id }` and no other filter.
2. Exactly 1 session and no more results → send its ID as `sessionIds`. Ignore any session or agenda item the user named; it can't be targeted on its own. Add nothing about sessions to the preview.
3. 0 sessions → STOP. Output: `[event title] has no sessions, so I can't assign [display name]. No changes were made.`
4. 2 or more sessions, or more results exist (unexpected for Essentials) → follow the steps for other event types below.

**Other event types.** For every other role, when the user named a session or the role is `SESSION_MODERATOR` or `AUDIENCE_ENGAGEMENT_MODERATOR` (both require `sessionIds`; Cvent rejects an add without them):

1. **Session lookup.** Call `list_sessions` with `event = { id }` and no other filter.
2. Exactly 1 session and no more results → use that session's ID, whatever session or agenda item the user named. If the user named a different title, add this line to the preview: `[event title] has one session, "[session title]". The role applies to it; agenda items such as "[name given]" can't be targeted on their own.`
3. 2 or more sessions, or more results exist:
   - Sessions named → find each with the Step P3-4 `list_sessions` logic and result handling. NEVER pick from 2 or more matches.
   - `SESSION_MODERATOR` or `AUDIENCE_ENGAGEMENT_MODERATOR` with no session named → ask: `Which session(s) should [first last] moderate in [event title]? Name up to 10.`
   - Any other role with no session named → send no `sessionIds`.
4. More than 10 sessions named → STOP. Output: `A role can cover at most 10 sessions in one change. You gave [N]. Split the list and ask again.`
5. 0 sessions → STOP. Output: `[event title] has no sessions, so I can't assign [display name]. No changes were made.`

**Step P5-6: OnArrival permissions (`OA_USER` adds only).** An `OA_USER` add ALWAYS carries `oaPermissions`. NEVER send the add without them: Cvent rejects an `OA_USER` add with no permissions for an attendee who has none yet (`VALIDATION_FAILED`), and an add with no permissions has also returned an empty result with no error.

- The user named permissions → send exactly those, with the access level they gave. A named set replaces the default set; the two are never merged.
- The user named none → send the default set: `OnArrivalLogin`, `OnArrivalCheckIn`, `OnArrivalCheckInNewReg` and `OnArrivalAttendeeList`, each `FULL_ACCESS`. On Essentials events the preview does not list permissions, so the user's "yes" to the role add covers the default set. On every other event type the preview lists them, and the default is sent only after the user's "yes" to that preview.

The fields are `OnArrivalLogin`, `OnArrivalCheckIn`, `OnArrivalCheckInNewReg`, `OnArrivalNewReg`, `OnArrivalAttendeeList`, `OnArrivalAttendeeDetails`, `OnArrivalManageTeamMembers`, `OnArrivalAttendeeHubNotifications`, `OnArrivalPremiumLaunch` and `AttendeeHub`. Levels are `FULL_ACCESS` and `NO_ACCESS`; `READ_ONLY` is valid only for `OnArrivalAttendeeDetails` and `OnArrivalManageTeamMembers`. A permission that matches no field, or a level the field doesn't accept → ask which field and level the user means. NEVER send `oaPermissions` on a remove.

**Step P5-7: Preview.** No read tool returns an attendee's current roles, so the preview shows only the requested change. Output the Role Preview Template. DO NOT write yet.

Role Preview Template (required content):

Essentials events have no Sessions column, because the one session is implied:

```
Attendee: [first last] ([email]) — Event: [event title]
| Role | Change |
| --- | --- |
| [display name] | [Add | Remove] |
Reply "yes" to apply [N] change(s), or tell me what to adjust. Nothing has been changed yet.
```

Every other event type keeps the Sessions column:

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
| Event type could not be confirmed (Step P5-3a) | `Couldn't confirm the event type for [event title], so roles follow the Webinar and Standard list.` |
| `OA_USER` add, permissions named | `OnArrival permissions: [field = level, one per line].` |
| `OA_USER` add, none named (default set), not an Essentials event | `OnArrival permissions (default set, none named): [field = level, one per line]. Name different permissions or levels to change them.` |
| `OA_USER` remove | `Warning: removing check-in staff access revokes all of [first last]'s OnArrival permissions. They are not restored if the role is added back; each one must be set again.` |

On Essentials events, an `OA_USER` add with the default set adds no permissions line to the preview. Permissions the user named are still listed. The result (Step P5-9) never lists permissions on any event type.

Confirmation: apply the Step P2-5 gate rules, where N is the number of rows in the preview. All rows go in ONE `update_attendee` call. A reply that names permissions or levels is a changed value: return to Step P5-6 with them, and the earlier preview is void.

**Step P5-8: Write.** Read `references/mcp-tool-map.md` now if it has not been read in this conversation. Call `update_attendee` with `{ attendee: { id: <attendee ID> }, event: { id: <event ID> }, rolesToAdd?: [ { role, sessionIds?, oaPermissions? } ], rolesToRemove?: [ { role, sessionIds? } ] }`, holding only the confirmed rows. Omit `rolesToAdd` or `rolesToRemove` when it would be empty. NEVER send contact or registration fields to this tool. NEVER send `userIntent`.

| Result | Action |
| --- | --- |
| `NOT_FOUND`, `VALIDATION_FAILED` or any other error | Output the error text verbatim inside a code block, then: `No changes were made.` DO NOT retry or change the payload. |
| Success | Step P5-9. |

**Step P5-9: Result.** Output ONLY if the Step P5-8 call actually executed in this run and succeeded. The response is the only source of role state: `updated.roles` for what changed, `current.roles` for the roles after the write. Use display names (Step P5-2, Display names).

Role Result Template (required content):

```
Updated roles for [first last] ([email]) in [event title]:
- Added: [display names from updated.roles, or "none"]
- Removed: [display names from updated.roles, or "none"]
- Roles now: [display names from current.roles, or "none"]
```

If `updated.roles` is empty AND the role is in `current.roles` (add) → output instead: `No change: [first last] already had the [display name] role. Roles now: [current.roles display names, or "none"].`

If `updated.roles` is empty AND the role is NOT in `current.roles` (remove) → output instead: `No change: [first last] did not have the [display name] role. Roles now: [current.roles display names, or "none"].`

If `updated.roles` is empty AND the result contradicts the request (an add whose role is NOT in `current.roles`, or a remove whose role IS still in `current.roles`) → the change was not applied. Output: `The [display name] role was not [added | removed] for [first last]. Roles now: [current.roles display names, or "none"]. No error was returned.` DO NOT retry the same payload, and DO NOT say the person already had or did not have the role.

## Register, then assign

Reached from Step P5-3 (the person isn't in the event) or Step P5-4 (in the event, not `Accepted`), for every role add. Each write keeps its own preview and its own "yes". The order is fixed: invite (when needed), register, assign. NEVER call `update_attendee` before the registration write has succeeded.

1. **Plan line.** Output: `[In Cvent, a team member is a registered attendee with a role. ]Roles can only be assigned to registered attendees. [first last or the email] [isn't in [event title] yet | is [status] in [event title]], so this [adds them as an invitee, registers them | registers them] and then assigns the [display name] role. Each step has its own confirmation.` The first sentence is for team-member requests only. When the current status is Denied Approval, Cancelled or Declined, add: `Registering [first last] changes their status from [status] to Accepted.` This plan line replaces the Step P4-3 register plan in `references/writes.md`; DO NOT output both.
2. **Register.**
   - Not in the event → run Pattern 4 in `references/writes.md` as a register request, from Step P4-1 (it asks for the email if none was given). This calls `create_invitee`, then `update_attendee_registration` with `status` = `Accepted`.
   - **Already in the event after all.** If the Step P4-2 email check finds the person (Step 2 missed them, for example a name search with a different spelling), DO NOT stop with the Step P4-2 "already in" message. Call `attendee_details` for that attendee ID instead. `Accepted` → skip registration and go to Step P5-5 with that attendee ID. Not `Accepted` → continue with the next bullet. Say which: `[first last] is already in [event title] as [status].`
   - In the event, not `Accepted` → run Pattern 2 in `references/writes.md` as a registration edit with `status` = `Accepted`, from Step P2-4 (its status and admission item rules apply). This calls `update_attendee_registration` only; no new invitee is created. A transition Cvent doesn't allow (for example Denied Approval → Accepted, which must go through Pending Approval) returns an error; report it under the Step P2-6 error table and stop. DO NOT try another status first.
   - **Essentials events.** An Essentials event has one registration type and one admission item, so the register preview and the register result show only the `status` and `Confirmation email` rows. Leave out the `registrationType` and `admissionItem` rows. The payload is unchanged: both are still left out of it so Cvent uses the event default.
3. **Assign.** Go to Step P5-5 with the attendee ID only after the registration write returns `state = COMPLETED`, or a `PROCESSING` re-read shows `Accepted`. If the registration stopped or is still processing → output: `[first last] isn't registered yet, so I didn't assign the [display name] role. Roles can only be assigned to registered attendees.`

## Checklist (roles)

- ☐ `references/writes.md` and `references/mcp-tool-map.md` were read before the first write call.
- ☐ The `rolesToAdd` schema check passed, the register tools were checked before a Register, then assign path, and the role came from the Step P5-2 table or the user's choice.
- ☐ The event type came from `event_details` `type`, and the role came from the Essentials table only when it was `CventEssentials`.
- ☐ A speaker request outside Essentials was declined with no write call and no attendee lookup.
- ☐ Every add ran the registered gate. A person not in the event was added with `create_invitee` and registered with `update_attendee_registration`; a person in the event but not `Accepted` was registered with `update_attendee_registration`. The plan line was shown once (not alongside the Step P4-3 plan), and `update_attendee` ran only after the registration succeeded.
- ☐ No role add stopped only because the person wasn't registered, and a person found by the Step P4-2 email check was routed to the gate, not stopped.
- ☐ A remove for a person not in the event stopped with no write call.
- ☐ On Essentials, `sessionIds` came from the single session lookup for Speaker and Moderator, and the user was never asked which session. Elsewhere, `sessionIds` hold only what the user named, or the one session of a single-session event.
- ☐ Every `OA_USER` add carried `oaPermissions`: what the user named, or the default set when none were named. Outside Essentials the default set was shown in the preview first; on Essentials it was not listed. No remove carried `oaPermissions`.
- ☐ Essentials previews have no Sessions column and no permissions line for the default set. Essentials register previews and results have no `registrationType` or `admissionItem` rows. No result lists permissions.
- ☐ Roles in previews and results used display names for the event's type.
- ☐ An empty `updated.roles` was reported as "already had" or "did not have" only when `current.roles` agrees, and as "not applied" when it contradicts the request.
- ☐ The preview showed only the requested change, and an `OA_USER` remove showed the revoke warning.
- ☐ The result came from `updated.roles` and `current.roles`.

🛠️ Generated by AI - edited and modified by a human
