# Research background (summary of Deliverable I)

## Problem
Landlords of a small rental portfolio need a way to handle maintenance
requests that costs them less time on repeated communication, while tenants
stay informed about how their issue is handled and can always reach a real
person, especially when it comes to who pays for a repair.
Out of scope: moving out, leasing, pricing, tenant screening.

## Research question
What prevents tenants and landlords from trusting an AI agent to diagnose
maintenance faults, suggest who pays and coordinates the repair, and which
interface choices best build that trust?

- SQ-T (tenants): What prevents tenants from trusting the agent's diagnosis and
  updates, and which levers (clarity, tone, response speed, progress updates)
  could build that trust?
- SQ-L (landlords): Which decisions do landlords want to keep, and when must the
  system escalate to them?

## Success criteria (prototype test: at least 5 tenants, 3 landlords, 3 fault types)
1. At least 80% of tenants rate the explanation of the diagnosis and
   responsibility as understandable and fair (4 or higher on a 5-point scale).
2. Landlords can approve or correct a proposal within 1 minute without
   contacting the tenant.
3. In no scenario is a cost assigned to the tenant without a visible reason and
   a way to reach a person.

## What we learned (interviews P01–P04, survey)
- Most landlord–tenant contact is about maintenance; tenants' frustration is
  about coordination and communication, not the repair itself.
- Tenants want to be able to bypass the AI, especially for cost decisions, and
  would push back on an automated "you pay".
- A diagnosis should "sound logical" but not appear definitive (P02 disliked AI
  that explains issues as if it knows what's wrong).
- Tenants want a reply within a day and to know what happens next (who is
  coming, when).
- Safety issues (water, electricity, gas) must reach a person, never AI alone.
- Photo upload was rated the most useful feature.
- The landlord wants to approve every expense and wants it to be clear the
  tenant is talking to an AI, not a human.
- Channel preference differs (separate app vs WhatsApp): open question.

## Design decisions that follow
- AI handles intake and diagnosis; the landlord always decides who pays; the
  tenant sees the reasoning and can contest.
- The AI discloses itself and always offers a route to a person.
- Urgent faults go straight to a person.
- The landlord's usual contractors are booked; a new contractor or any payment
  needs landlord approval.

## Legal background (the Netherlands)
- The landlord must repair defects on the tenant's request (Art. 7:206 BW).
- The tenant does small repairs (Art. 7:217 BW); the Besluit kleine
  herstellingen lists repairs that count as small "in any case". The list is not
  exhaustive, so some cases need interpretation.
- Agreements cannot shift more onto the tenant than the small-repairs rules
  allow (Art. 7:242 BW).

## Open risks to test
- Which channel tenants use (app/web vs WhatsApp-style chat).
- Whether urgency is detected reliably from free text.
- Whether a photo and a short description are enough to diagnose.
- Whether the in-person check contradicts the AI (a big trust risk).
- Whether landlords really review recommendations or just click approve.
