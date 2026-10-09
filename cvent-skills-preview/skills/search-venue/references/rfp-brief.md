# Building the brief from an RFP draft

Read this when a new venue brief starts while an RFP draft exists in this conversation, including a
draft reopened from an earlier session. Seed the brief from the most recent draft the RFP tools
returned—it reflects every RFP edit. After the first search the brief lives in the conversation:
changes the planner makes during the venue search take precedence over the draft, so a later
refinement or "show me more" keeps them rather than reverting to draft values.

## Which values count

- **Stated values** are requirements, as in SKILL.md step 2.
- **Server defaults** count as absent: fields listed in `appliedDefaults`, and dates or event type
  the planner never gave in the conversation.
- **Server estimates**—the meeting-space sizes below—are context, not needs.
- **Flexibility the planner wrote down**, such as "budget flexible 20%" in
  `additionalInformation.internalNote`, counts as authorized flexibility.

Ask only for what the draft lacks and a search needs; the brief is seeded when every draft value is
placed in one of these groups.

## Destination

Use `additionalInformation.preferredDestination`, or a location named in the event name, disclosed
as an interpretation. Host-organization and contact addresses give the client's location, so the
destination comes only from these two sources.

When the draft has no destination, ask once, opening with a one-line summary of the RFP so the
planner sees what will be searched, for example: "Got it — a sales incentive trip for about 200
attendees in March. Which city or region should I search?" Then follow SKILL.md step 3.

## Mapping draft fields

The field names match the search's but the meanings do not always; these are the traps.

| Draft field                                              | Use it as                                                                        | Trap                                  |
| -------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------- |
| `eventSummary.attendeesPerDay`                           | Group size, in the semantic text and meeting-space phrase                        | Not largest-room capacity (note 1)    |
| `guestRooms.roomBlocks`                                  | Guest rooms for the peak night: the largest per-date sum of `details[].quantity` | Not the sum of room nights            |
| `meetingAgenda.peakMeetingRooms`                         | Minimum number of meeting rooms                                                  | Not agenda items summed across days   |
| `meetingAgenda.totalMeetingSpace`, `largestMeetingSpace` | Context in the meeting-space phrase                                              | Usually a server estimate (note 2)    |
| `meetingAgenda.agendaItems`, `audioVisualNeeds`          | Setups, session sizes, and AV needs in the meeting-space phrase                  | Seating setups have no filter         |
| `budget.budgetedRoomRate`                                | Context only                                                                     | Not the supplier-rate filter (note 3) |
| `eventSummary.dateRequirements.alternateDates`           | Event dates: the range marked `preferred`, else the first                        | Only when the planner gave dates      |
| `eventSummary.type`, name, description, decision factors | Semantic text                                                                    | Venue type only from explicit wording |

1. The schema reads a bare count as meeting capacity by default; read an RFP attendee count as
   group size instead, because attendees are not all in one room unless the draft says so.
2. These are size buckets such as `FOUR_THOUSAND_SQ_FT`, usually estimated from headcount rather
   than stated by the planner. Add an area filter only when the planner stated the figure in the
   conversation; this takes precedence over the largest-room filter's own guidance to include it
   whenever an RFP has one.
3. The supplier-rate filter means rates the planner paid before and can exclude venues with no
   history.

Guest-room check-in and check-out dates are not event dates.

## After the search

The shortlist summary names the RFP as the source of the brief and mentions any estimated value used
as context. When the planner changes a value that is also in the RFP—"make it 300 people"—search
with the new value and note that the RFP still says the old one; updating the RFP belongs to the
RFP skills.
