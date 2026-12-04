# Build playbook: prompts to paste into Claude Code

This file is for us, the team. Each milestone is one Claude Code session (or
a few). Paste the prompt, review the plan, approve, review the changes, test,
commit.

## Before milestone 1 (once)

1. Create a GitHub repo, copy this folder in, commit.
2. Export a PNG of each screen into `design/screenshots/`, named like the
   screen files (`00-Home.png`, `01-Main.png`, …).
3. Open the folder in VS Code, open Claude Code, switch the mode to **Plan**.
4. Get a Claude API key from the Claude Console for the app's AI features and
   put it in `.env.local` as `ANTHROPIC_API_KEY=…` (never commit it).

## After every milestone (checklist)

- [ ] Read the plan before approving; push back on anything bigger than needed
- [ ] Review every changed file (Manual mode shows each diff)
- [ ] Run the app and open it on a real phone
- [ ] Compare each touched screen with its design screenshot
- [ ] Run the tests
- [ ] Commit with a clear message
- [ ] Add new decisions to the Decisions log in CLAUDE.md

---

## M0 · Plan the project

```
Read @CLAUDE.md, @docs/research.md, @docs/ai-diagnosis.md, @docs/prompts.md
and look at the files in @design/screens/ and @design/screenshots/.

Propose:
1. A tech stack for a mobile-first web prototype for a small usability study
   (my suggestion: Next.js with TypeScript, a simple EU-hosted database,
   deployed on Vercel). Explain any change you'd make.
2. The folder structure and the shared components you'd create from the design.
3. How you will reproduce the design exactly (styling approach, fonts, icons).
4. Any gaps or contradictions you see between the spec and the design.

Don't write any code yet.
```

## M1 · Scaffold, tokens and shared parts

```
Set up the project as agreed in the plan. Then:
- Put every value from @design/tokens.md into one theme file (CSS variables
  or the styling system we chose). No other colours or font sizes are allowed.
- Load Inter (400, 500, 600, 700).
- Build the shared parts listed in @design/README.md: app header, AI bar with
  "Talk to a person", composer, AI bubble, tenant bubble, system pill,
  quick-reply button. Copy the markup and inline styles from the design files
  1:1 before refactoring.
- A page at /dev/components that shows all of them.
Fill in the Commands section of CLAUDE.md.
```

## M2 · Tenant screens with fake data (no backend yet)

Do one or two screens per prompt. Example for the first:

```
Build the Home screen at / from @design/screens/00-Home.dc.html, as close to
the design as possible: same structure, spacing, colours, sizes and text. Use
seed data for Sam, the address and the two issues. Then compare it at 390×844
with @design/screenshots/00-Home.png and list every difference you see.
```

Then: chat thread with screens 01 + 02, the diagnosis card (03 and 03b as two
variants of one component), availability picker (04), status tracker (05 and
05b), "Is it fixed?" (06). The chat must be ONE thread; the cards are message
types.

Tip: if Playwright is set up, ask Claude Code to take a screenshot of each page
at 390×844 and compare it side by side with the design screenshot.

## M3 · Data and the case state machine

```
Add the database and the data model from the spec. Implement the case state
machine from section 3 of the spec as a pure, tested module. Every transition
writes a StatusEvent. Make the status tracker render only from StatusEvents.
Replace the fake data in the tenant screens with real data, seeded with the
demo scenario (case #0142, boiler E28).
```

## M4 · Landlord side

```
Design and build the landlord case list and approval card. They are not in
the design yet: use the same visual language and tokens, keep them minimal,
and show me the screens before wiring them up. Approve must be one tap. Change
lets the landlord set who pays, pick another contractor and write a short note
for the tenant. Record openedAt and decidedAt. Approving books the first free
slot from the tenant's times and updates the tenant's tracker automatically.
```

## M5 · AI follow-ups and diagnosis

```
Implement the AI pipeline exactly as described in @docs/ai-diagnosis.md:
urgency check first (code), then follow-up questions, then the diagnosis with
structured JSON, then validation against the rules list. Keep the prompt in
prompts/diagnosis.md. Add unit tests for the urgency check and the validation.
Then write a script that runs the 7 test scenarios 5 times each and writes the
results to docs/ai-test-results.md.
```

## M6 · Urgent path, "Talk to a person", contest

```
Build the emergency message in the chat, the "Talk to a person" handoff view,
and the "I don't agree" reason form. Keep them in the same visual language and
show them to me before wiring them up. A contest sends the case back to
reviewing with the reason visible to the landlord.
```

## M7 · Facilitator panel and study logging

```
Build the facilitator panel and logging from sections 6 and 7 of the spec:
load a scenario per participant, act as the contractor, reply as "Person",
override the AI diagnosis, fast-forward time for the stalled state, reset a
participant, and export all log events as CSV.
```

## M8 · Deploy and dry run

```
Prepare deployment to an EU region. Add a short README with how to run it
locally and how to reset the study data. Then list everything that could go
wrong in a live session and how the facilitator recovers from it.
```

Then do a full dry run with a team member as tenant and one as landlord before
the real participants.
