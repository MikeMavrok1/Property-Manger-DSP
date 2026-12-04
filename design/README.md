# Design files

The screens in `design/screens/` were made on a design canvas. They are the
visual source of truth for the app.

## How to read the .dc.html files

They are HTML files written for the design canvas. They do **not** run on their
own in a browser (they expect the canvas runtime, `support.js`). Read them as a
precise blueprint:

- Everything inside `<x-dc> … </x-dc>` is the screen. The outer `<div>` is the
  phone frame (390×844); the rest is the real layout.
- All styling is inline (`style="…"`). Those values are the exact values to use.
- `<helmet>` holds the font link (Inter from Google Fonts) and a few base styles.
- `{{ name }}` is a value computed in the `<script type="text/x-dc">` block at
  the bottom of the file (`renderVals()`).
- `<sc-for list="{{ items }}" as="item">` repeats its content for each item.
- `<sc-if value="{{ cond }}">` shows its content only when `cond` is true.
- `<a href="Something.dc.html">` is a link to the next screen in the flow. The
  files were renamed with a number prefix for this repo, so `Diagnosis.dc.html`
  inside a link means `03-Diagnosis.dc.html`, and so on.
- The script block holds the small bits of state in the design: the time-slot
  toggles (04) and the yes/no answer (06).

## Screen map

| File | Screen | Suggested route / place in the app |
| --- | --- | --- |
| `00-Home.dc.html` | Home | `/` |
| `01-Main.dc.html` | Start of chat | `/report` (first moment of the chat) |
| `02-FollowUp.dc.html` | Follow-up questions | same chat, later moment |
| `03-Diagnosis.dc.html` | Diagnosis card (landlord pays) | same chat, inline card |
| `03b-DiagnosisDIY.dc.html` | Diagnosis card (small repair, fix-it tip) | same chat, inline card |
| `04-Availability.dc.html` | Availability picker | same chat, inline card |
| `05-Status.dc.html` | Status tracker | `/case/[id]` |
| `05b-StatusStalled.dc.html` | Status: no reply after 48 hours | `/case/[id]`, stalled state |
| `06-Fixed.dc.html` | "Is it fixed?" | same chat, inline card |

Important: screens 01, 02, 03/03b, 04 and 06 are **moments in one chat
thread**, not separate pages. The diagnosis card, the availability picker and
the "Is it fixed?" card are special message types shown inline in the chat.

## Flow (happy path, as linked in the design)

Home → "Report a problem" → chat → "No heating" → follow-up questions →
"Yes, it still shows E28" → diagnosis card → "Makes sense" → availability
picker → "Share 4 times" → status tracker → "Visit done? Tell me" →
"Is it fixed?"

## Shared parts (build once, reuse everywhere)

- App header: wrench avatar, "Maintenance", address, icon button on the right
- AI bar: "You're talking to an AI" (Home: "Run by an AI assistant") +
  "Talk to a person" button. Present on every tenant screen.
- Composer: round photo button, text field, send button (chat screens only)
- AI bubble, tenant bubble, system pill, quick-reply buttons
- Cards: diagnosis card, who-pays box, fix-it box, availability grid,
  timeline step, next-steps list, contest row, "is it fixed" card
- Home: report button, emergency strip, "How this works", issue row, status tag

## Not designed yet (build in the same visual language, keep minimal)

- Landlord: case list and the approval card (approve, or change who pays /
  contractor with a short note to the tenant)
- Tenant: the "I don't agree" form (reason field), the "Talk to a person"
  handoff view, the urgent/emergency message in the chat
- Facilitator panel (desktop, internal only)

## Demo data used in the design

Tenant Sam (Kastanjelaan 12, Apt 14), landlord Henk Bakker, contractor Pieter
from Noordzij Installaties, case #0142, boiler code E28 (main) and E10 at
0.6 bar (small-repair variant), dates Mon 7 – Thu 10 Dec. All fictional. Use
them as seed data for the demo scenario.

## Screenshots

Put a PNG of each screen in `design/screenshots/` with the same number as the
screen file (for example `03-Diagnosis.png`). Claude Code can look at images,
which makes visual comparison much easier.
