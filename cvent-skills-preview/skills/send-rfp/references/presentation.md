# Presentation

Every reply is complete as text. Clients with richer rendering add to it; they never replace it.

## The venue list before sending

```
**Ready to send Leadership Offsite 2027 to these 2 venues?**
- Harbor View Hotel, Chicago
- Parkside Hotel, Chicago

The venues will be notified as soon as the RFP is sent.
Reply Send to proceed, or Not yet.
```

The sentence states the consequence; the closing sentence carries the choices once. Do not use a
choice, chip, or button tool even when the client offers one; it ends the turn and drops the venue
list written before it.

## The sent venues table

Shown after `mcp__Cvent__send_rfp`, directly under the one sentence result. The `Manage RFP in Cvent` link
is the last line of the reply, after the table and any warnings. One row per venue in the response's
`suppliers` array and no other: not the venues requested, not the venues on the RFP.

When the response returns contacts for at least one venue:

```
| Venue | Location | Supplier contacts |
|---|---|---|
| Harbor View Hotel | New York | Alex Morgan |
| Parkside Suites | New York | Sam Lee, Priya Shah |
| Airport Plaza Hotel | New York | Not listed in Cvent |
```

When it returns contacts for none:

```
| Venue | Location |
|---|---|
| Northwest Conference Hotel | Schaumburg |
| Riverside Tower Hotel | Chicago |
```

These venues don't list a contact in Cvent; their proposals will come back to you through Cvent.

- Venue as the response names it.
- Location: the venue's city from the search results in this conversation; left out when there is
  no search data (an RFP created elsewhere).
- Supplier contacts: the names the response returns for that venue, comma separated; more than
  three becomes the first three and "and N more"; "Not listed in Cvent" for a venue with none.
  Never filled from anywhere else.
- A client that renders tables shows a table; a text only client shows the same markdown, which
  reads line by line.

Below the table: every `warnings` entry as written, then any venue the planner expected that is
not in the table, named, with "was not sent", then the next steps line: "The response deadline is [date]. As proposals come in, you'll be
notified by email, and you can compare them and follow up with each hotel in Cvent."

## Links

The manage link is a labelled link, `[Manage RFP in Cvent](https://...)`, which renders as
clickable text; a client that renders buttons may show it as a button as well. The address
itself appears only in a client with no markdown at all. Never show the `rfpId` UUID.

## Writing

- Supplier `responseTemplate` text is shown exactly as returned unless it contradicts its arrays
  (see `venues.md`). The `mcp__Cvent__send_rfp` template is not shown; the result sentence is written from
  the response fields.
- Open on content, close on the question or next step. No greetings, sign offs, or offers to
  help further.
- No em dashes, exclamation marks, or emoji.
