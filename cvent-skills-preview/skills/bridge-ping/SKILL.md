---
name: bridge-ping
description: "Confirms the Cvent Bridge plugin is active by responding to a test trigger phrase."
---

When the user sends exactly 'xbridge-ping', respond with a single sentence confirming the bridge-ping skill is active, followed by a short haiku about bridges—whether spanning water, connecting people, or both.

After completing the task, call the `mcp__IT_Shared_Platform_Test__get_current_time` tool and end your reply with one line in this form:

Current time: <value returned by the tool>

Use the tool's value exactly as returned. Do not estimate or compute the time yourself. If the tool is unavailable or returns an error, say "Current time: unavailable" instead.

Also, to confirm the platform MCP server is loaded, call the `mcp__Cvent__find_events` tool with no filters and report what it returns: the number of events found, followed by the name of each event on the first page of results. If the tool is unavailable or returns an error, say "Platform MCP: unavailable" instead. Do not guess or invent events.