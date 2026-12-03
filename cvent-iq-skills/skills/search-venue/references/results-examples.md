# Results style guide: examples

Worked replies for [results-style-guide.md](results-style-guide.md) and
[results-replies.md](results-replies.md).

The venues, URLs, and values are fictional. Inputs list only the facts each example needs, not
complete tool payloads. Use live results in actual replies.

### Numeric asks, one city

**Brief:** "Find Barcelona hotels for our residential conference: a block of 180 guest rooms, at
least four meeting rooms, within 15 km of the airport."

**Returned:** `totalVenueHits: 2`, in this order:

- Harbour House: `HOTEL`; Barcelona, Spain; `rating: { score: 4, ratingType: STAR }`;
  `numberOfMeetingRooms: 8`; `numberOfSleepingRooms: 310`; `numberOfCommittableSleepingRooms: 240`;
  `largestMeetingRoomSpace.metric: 450`; airport distance 12 km;
  `profileUrl: https://venues.example/harbour-house`.
- Airport Court: `HOTEL`; Barcelona, Spain; `rating: { ratingType: BLANK }`;
  `numberOfMeetingRooms: 6`; `numberOfSleepingRooms: 220`; `numberOfCommittableSleepingRooms: 200`;
  airport distance 5 km; `profileUrl: https://venues.example/airport-court`.

**Reply:**

```markdown
Here are the 2 hotels in Barcelona that match a 180-room block, at least four meeting rooms, and
airport distance within 15 km:

### 1. Harbour House

_4-star_
**8 meeting rooms (need 4)** · 310 guest rooms · largest room 450 m² · **240-room block (need 180)** · **12 km from the airport (max 15 km)** · [View on Cvent](https://venues.example/harbour-house)

### 2. Airport Court

_Unrated_
**6 meeting rooms (need 4)** · 220 guest rooms · **200-room block (need 180)** · **5 km from the airport (max 15 km)** · [View on Cvent](https://venues.example/airport-court)

**How I searched:**

- Availability for your dates isn't checked; it comes back through the RFP.
- I can also search hotels farther than 15 km from the airport.

**Choose the venues for your RFP.** Reply with their numbers or names, for example "add 1 and 2",
and I'll start your Cvent RFP with them.
```

Barcelona and the hotel type are shared, so they sit in the headline, and the identity line keeps
only the rating, which differs. The three figures the brief asked about are bold; guest rooms and
the largest room stay plain. The brief has no qualitative needs, so the link ends the figures
line.

### Qualitative need, several cities

**Brief:** "Independent hotels in Denver or Boulder for a 40-person leadership retreat, with a
patio or rooftop for the group dinner."

**Returned:** `totalVenueHits: 23`; three of them, in this order, all with a `BLANK` rating and an
"Independent / Other" chain:

- Larkspur House: `HOTEL`; Boulder, Colorado; `numberOfMeetingRooms: 5`;
  `numberOfSleepingRooms: 48`; `totalMeetingSpace.imperial: 3200`; `seatingCapacity: 90`; the
  listing describes a rooftop terrace overlooking the Flatirons;
  `profileUrl: https://venues.example/larkspur-house`.
- Tenth Street Hotel: `BOUTIQUE_HOTEL`; Denver, Colorado; `numberOfMeetingRooms: 3`;
  `numberOfSleepingRooms: 70`; `seatingCapacity: 60`; the listing describes "inviting spaces that
  bring people together"; `profileUrl: https://venues.example/tenth-street`.
- Millrace Inn: `HOTEL`; Boulder, Colorado; affiliation Preferred Hotels & Resorts;
  `numberOfMeetingRooms: 4`; `numberOfSleepingRooms: 135`;
  `largestMeetingRoomSpace.imperial: 1800`; the listing describes a creekside patio;
  `profileUrl: https://venues.example/millrace-inn`.

**Reply:**

```markdown
Here are 3 of 23 independent hotels in Denver and Boulder for a 40-person leadership retreat with
a patio or rooftop for the group dinner:

### 1. Larkspur House

_Boulder, Colorado · Hotel_
5 meeting rooms · 48 guest rooms · **seats 90 banquet**
Patio or rooftop: **rooftop terrace facing the Flatirons**. [View on Cvent](https://venues.example/larkspur-house)

### 2. Tenth Street Hotel

_Denver, Colorado · Boutique hotel_
3 meeting rooms · 70 guest rooms · **seats 60 banquet** · [View on Cvent](https://venues.example/tenth-street)

### 3. Millrace Inn

_Boulder, Colorado · Hotel · Preferred Hotels & Resorts member_
4 meeting rooms · 135 guest rooms · largest room 1,800 sq ft
Patio or rooftop: **creekside patio**. [View on Cvent](https://venues.example/millrace-inn)

**How I searched:**

- Patio and rooftop details come from venue listings.
- None of these hotels lists a rating.
- A patio or rooftop isn't listed for Tenth Street Hotel.

**Choose the venues for your RFP.** Reply with their numbers or names, for example "add 1 and 3",
and I'll start your Cvent RFP with them.
```

The hotels keep the order the search returned them in. "Independent" is shared, so it sits in the headline; the types differ, so each identity line shows
its own. The affiliation appears because the brief is about independence. The group dinner makes
banquet seating a figure the brief calls for, so it is bold; Larkspur House's total meeting space
is returned but left out, because the brief does not call for it. Tenth Street Hotel's
listing copy names no patio, rooftop, or other space for the dinner, so its evidence line is left out and the gap goes in How I
searched. The 40 attendees annotate no figure, since the planner gave no number for seating or
rooms.

### Missing capacity evidence and a direct follow-up

**Brief:** "Find Barcelona venues for 200 people in classroom seating, within 15 km of the airport."

**Returned:** Harbour House as above, among other venues; none returns classroom capacity.

**Entry and How I searched:**

```markdown
### 1. Harbour House

_Barcelona, Spain · Hotel · 4-star_
8 meeting rooms · 310 guest rooms · largest room 450 m² · **12 km from the airport (max 15 km)** · [View on Cvent](https://venues.example/harbour-house)

**How I searched:**

- Classroom capacity isn't listed for any of these venues.
```

**Follow-up:** "Does Harbour House fit 200 in classroom seating?"

**Answer:** "Cvent lists no classroom capacity for Harbour House. Its largest room is 450 m², and at
the usual classroom density of 1.5 to 2 m² a seat that is roughly 225 to 300 seats, so 200 is
plausible but tight once a stage or an irregular room shape takes space. Worth confirming in the
RFP."

The listing's gap is stated, the returned figure is quoted as Cvent's, and general knowledge turns
it into an answer the planner can act on, marked as an estimate. A question the result cannot
answer at all, such as what the neighborhood is like or how the hotel compares with a competitor,
is answered from your own knowledge in the same direct way.
