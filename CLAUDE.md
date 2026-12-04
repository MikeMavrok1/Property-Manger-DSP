# Maintenance agent prototype (UvA group project)

## What this is
A **test prototype** of an AI maintenance assistant for small rental buildings.
It will be used in a usability study with about 5 tenants and 3 landlords.
It is NOT a production app: prefer simple, readable code over scalable architecture.

Background, research question and success criteria: `docs/research.md`
(read it when you need to know *why* something is designed a certain way).

## Sources of truth
- Functional spec: @docs/spec.md
- Visual design: @design/README.md and @design/tokens.md
- AI, urgency and cost rules: `docs/ai-diagnosis.md`. Read it before touching
  anything related to the AI, urgency detection or who pays.
- Step-by-step build plan: `docs/prompts.md` (the milestones we follow)

## Product rules (never break these)
1. The assistant always says it is an AI. The bar "You're talking to an AI ·
   Talk to a person" is visible on every tenant screen.
2. The AI never decides who pays. It recommends; the landlord decides; the
   tenant can contest, which sends the case back to the landlord.
3. Every cost recommendation shows its reason: the evidence and the rule applied.
   If no rule from the rules list matches, the recommendation is
   "unsure, landlord decides".
4. Urgent faults (water pouring in, gas smell, sparks, smoke, fire) skip the
   diagnosis and go to a person. The urgency check is plain code that runs
   BEFORE any AI call, so it still works if the AI fails.
5. Never give do-it-yourself advice for gas, electricity or anything unsafe.
6. The status timeline is driven by events (landlord approves, contractor
   confirms, visit done). Nobody updates it by hand.

## Design fidelity
- Match the screens in `design/screens/` as closely as possible: same layout,
  spacing, colours, font sizes, radii, icons and copy. Use the exact values in
  `design/tokens.md`; do not invent new colours or sizes.
- Port each screen 1:1 first. Extract shared components only once it matches.
- Copy all text verbatim from the design. Names such as Sam, Henk, Pieter,
  Noordzij Installaties and Kastanjelaan 12 are demo seed data: put them in
  seed data, not hard-coded in components.
- Mobile first. The design width is 390px. On wider screens, centre a 390px column.
- Screens that are not designed yet (listed in design/README.md): build them in
  the same visual language, keep them minimal, and tell us they are new so we can
  review them.
- After building or changing a screen, compare it at 390×844 with the design
  (and its screenshot in `design/screenshots/` if there is one). List any
  differences you could not fix.

## Data and privacy
- Participants are pseudonymous (tenants T01–T05, landlords L01–L03).
  Never store real names, e-mail addresses or phone numbers of participants.
- Never send participant IDs to the AI API; send only the case content.
- API keys live in `.env.local`, which is git-ignored. Call the Claude API only
  from the server, never from the browser.
- Store data in an EU region.

## How we work
- Plan before coding. For anything bigger than a small fix, propose a plan and
  wait for approval.
- One milestone from `docs/prompts.md` at a time. Each milestone must leave the
  app running, and ends with a commit.
- Write automated tests for: the urgency check, the rule validation, and the
  case state machine.
- Don't add libraries, auth providers, payment or notification services unless
  we agreed on them in a plan.
- When we make a decision in a session, add one line to the Decisions log below.
- Keep this file under 200 lines.

## Commands
<!-- Fill in after scaffolding: dev, build, test, lint -->

## Decisions log
- 2026-12-04: Project started from the design canvas "Maintenance agent – tenant screens".
- 2026-12-04: Code hosted in a public GitHub repo on the MikeMavrok1 account; never commit study data or `.env*` files.
