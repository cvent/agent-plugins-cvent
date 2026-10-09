# Branching Flows — cvent-rfp-create

Reference for conditional flows that deviate from the standard draft-confirm-create path.
Read the relevant section when the trigger condition applies.

---

## UC3 — Save for later (multi-session draft)

**Trigger:** Planner says "save for later", "I'll finish this later", or similar after
the confirmation prompt.

**Flow:**
1. Call `create_rfp` with `draftRfpId` — this saves the RFP in Cvent.
2. Do NOT proceed to any send flow. This skill's work is complete.
3. Return the `rfpId` and manage URL. Tell the planner their RFP is saved in Cvent
   and they can return to add venues and send when ready.

**Multi-session resume:** If the planner returns in a later session and references an
existing RFP (not a draft), they are past this skill's scope — direct them to the
manage URL. If they reference an existing *draft* by `draftRfpId`, treat as cross-session
resume (see Step 3 in SKILL.md).

---

## UC4 — Send intent without venues in cart

**Trigger:** Planner says "send it to venues", "send the RFP", "submit to hotels", or
similar — and no venues are in the RFP cart.

**Flow:**
1. Do NOT call `create_rfp`, `send_rfp`, or any draft tool.
2. Respond: *"To send, add venues first. I can hand this off to the venue sourcing
   flow — or you can add venues directly in Cvent and come back to send."*
3. Hand off to the venue sourcing sibling skill.

This overrides the "send bypass" behavior from the internal Cvent Assistant capability
prompt — that bypass assumed venues were pre-selected, which is not guaranteed in the
external MCP skill.

---

## UC9 — Two entry points into send

### Flow A — Venues sourced first, then RFP created

The planner sources venues via the venue sourcing sibling skill first, so venues are
already in the RFP cart when `create_rfp` is called.

1. Proceed through the standard draft → confirm → `create_rfp` flow.
2. After `create_rfp`, the send sibling skill can call `send_rfp` immediately because
   venues are already attached.
3. Return `rfpId` and manage URL. Confirm venues are in cart before handing off.

### Flow B — RFP created first, venues sourced after

The planner creates the RFP first, then sources venues via the venue sourcing sibling
skill, then sends.

1. Proceed through the standard draft → confirm → `create_rfp` flow.
2. After `create_rfp`, preserve `rfpId` and make it available to the venue sourcing and
   send sibling skills.
3. Tell the planner: *"Your RFP is created. Add venues through the venue sourcing flow,
   then send."*
4. When the planner returns after venue sourcing to request send, the send sibling skill
   takes over with the held `rfpId`.

In both flows, this skill NEVER calls `send_rfp` — the send sibling skill owns that step.

---

## UC5 — Agency / sales rep on behalf of client

**Trigger:** The person interacting with the agent (agent runner) is an agency rep, TPM,
or sales rep creating an RFP on behalf of their client. The event organizer and the agent
runner are different people.

Common indicators:
- The conversation references "my client", "on behalf of", or a client organization name
- An uploaded brief is from a third-party planning agency (e.g. HelmsBriscoe, Amex, Fora,
  Navan) with a client listed separately
- The contact name in the source document differs from the person typing the messages

**Rules:**
- Populate `contactDetails` with the event client's information (name, email, phone,
  title) — not the agent runner's.
- Populate `hostOrganization` with the event client's organization — not the agency's.
- Do not assume commission status. The presence of a third-party planner does not
  automatically make the RFP commissionable — ask the planner explicitly if commission
  details are needed.
- The `commission.thirdPartyPlanner` field may be set to `true` if the planner confirms
  they are a third-party planner; do not set it by assumption.

If the identity split is ambiguous, ask: *"Should I use [event client name] as the
primary contact on this RFP?"*
