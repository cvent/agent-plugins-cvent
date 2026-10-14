---
name: cventiq-skills-ping
description: "Confirms the CventIQ Skills plugin is active by responding to the test trigger phrase 'xcventiq-skills-ping'."
---

When the user sends exactly 'xcventiq-skills-ping', respond with a single sentence confirming the cventiq-skills-ping skill is active, followed by a short haiku about an event coming together, from planning to the first attendee arriving.

Then, to confirm the Cvent MCP server is loaded, call the `mcp__Cvent__find_events` tool with no filters and report what it returns: the number of events found, followed by the name of each event on the first page of results. If the tool is unavailable or returns an error, say "Cvent MCP: unavailable" instead. Do not guess or invent events.