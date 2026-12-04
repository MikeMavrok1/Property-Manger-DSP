# Functional spec

## 1. Scope

A clickable, working prototype for one usability study. Three roles:

| Role | Device | What they do |
| --- | --- | --- |
| Tenant (participant) | Phone browser | Reports a fault, answers questions, sees the diagnosis, shares times, follows status, confirms the fix |
| Landlord (participant) | Phone or laptop browser | Approves or corrects the recommendation, answers contests |
| Facilitator (team member) | Laptop | Loads scenarios, plays the contractor and the "person", watches the logs |

**Real:** tenant screens, landlord approval, AI follow-up questions and
diagnosis, urgency check, event-driven status timeline, study logging.

**Faked / manual:** contractor booking (automatic, using seed contractors),
the contractor visit (facilitator clicks "visit done"), payments (none), the
"person" behind "Talk to a person" (a facilitator replies from the panel).

**Not in scope:** real accounts and passwords, payments, real contractor
integration, push notifications, app-store builds.

Access: each participant gets a short access code (e.g. `T01-7KQ`) that opens
their role. No passwords.

## 2. Routes

| Route | Role | Design |
| --- | --- | --- |
| `/` | Tenant home | 00 |
| `/chat/[caseId]` | Tenant chat (one thread per case) | 01, 02, 03, 03b, 04, 06 |
| `/case/[caseId]` | Tenant status tracker | 05, 05b |
| `/landlord` | Landlord case list | not designed |
| `/landlord/case/[caseId]` | Landlord approval card | not designed |
| `/facilitator` | Facilitator panel | not designed |

## 3. Case lifecycle

```
draft ──report──▶ reported ──(urgent)──▶ escalated (person takes over)
                     │
                     ▼ follow-ups done, diagnosis shown
                  reviewing ◀───────────── contested
                     │  landlord approves / changes        ▲
                     ▼                                     │
                  approved ──auto-book first free slot──▶ booked
                                                           │ facilitator: visit done
                                                           ▼
                                                       visit_done
                                                      │          │
                                              tenant: yes    tenant: no
                                                      ▼          ▼
                                                    fixed     reopened ──▶ reviewing
```

- A tenant can contest from `reviewing`, `approved` or `booked`; the case
  returns to `reviewing` with the tenant's reason.
- Every transition writes a **StatusEvent** with a timestamp. The status
  tracker (05) is rendered only from these events.
- **Stalled:** if a case stays in `reviewing` longer than `STALL_AFTER`
  (48 hours; 2 minutes in study mode), the tracker shows the delay card (05b) and
  the system logs a reminder to the landlord.
- **Small repair with fix-it tip (03b):** if the tenant taps "Didn't work? I'll
  ask Henk to send someone", the case goes to `reviewing` like any other.

## 4. Data model (TypeScript sketch)

```ts
type Role = 'tenant' | 'landlord' | 'facilitator';
type Payer = 'landlord' | 'tenant' | 'unsure';
type Urgency = 'emergency' | 'priority' | 'normal';
type CaseState = 'draft' | 'reported' | 'escalated' | 'reviewing' | 'approved'
  | 'booked' | 'visit_done' | 'fixed' | 'reopened' | 'contested';

interface Participant { id: string; role: Role; displayName: string; unit?: string }
// displayName is demo data ("Sam", "Henk"), never a participant's real name.

interface Case {
  id: string; number: string; tenantId: string; landlordId: string;
  category: 'water' | 'heating' | 'electricity' | 'other';
  title: string; urgency: Urgency; state: CaseState; createdAt: string;
}

interface Message {
  id: string; caseId: string; author: 'ai' | 'tenant' | 'system' | 'person' | 'landlord';
  kind: 'text' | 'photo' | 'question' | 'diagnosis' | 'availability'
      | 'fixed_check' | 'pill' | 'emergency';
  body?: string; payload?: unknown; createdAt: string;
}

interface Diagnosis {         // produced by the AI, validated by code (see docs/ai-diagnosis.md)
  caseId: string; mostLikely: string; lessLikely?: string;
  confidence: 'fairly_sure' | 'not_sure';
  evidence: { photoIds: string[]; quotes: string[] };
  ruleId: string | null; ruleText: string; recommendedPayer: Payer;
  diy?: { minutes: number; steps: string[] };
}

interface Decision {
  caseId: string; payer: Exclude<Payer, 'unsure'>; contractorId: string;
  noteToTenant?: string; openedAt: string; decidedAt: string;
  agreedWithRecommendation: boolean;
}

interface Slot { caseId: string; day: string; period: 'am' | 'pm' | 'eve' }
interface Booking { caseId: string; contractorId: string; start: string; end: string; canLetThemselvesIn: boolean }
interface Contest { caseId: string; reason: string; createdAt: string }
interface StatusEvent { caseId: string; type: CaseState | 'reminder_sent'; at: string; detail?: string }
interface LogEvent { participantId: string; caseId?: string; name: string; at: string; data?: unknown }
```

## 5. Behaviour per screen (acceptance criteria)

**All tenant screens**
- Header + AI bar with "Talk to a person" visible at all times.
- "Talk to a person" opens a handoff view; the facilitator sees it in the panel
  and can reply as "Person". Log `handoff_requested`.

**00 Home**
- "Report a problem" creates a draft case and opens its chat.
- Emergency strip "Call now" shows the emergency number (placeholder in study).
- "Your issues" lists the tenant's cases with a status tag
  (Pending = warning colours, Fixed = success colours) and opens the tracker.

**01 Start of chat**
- Quick chips: Water leak, No heating, Electricity, Something else. A photo can
  be added at any time; free text is always allowed.
- The urgency check runs on every tenant message (see docs/ai-diagnosis.md). If
  urgent: show the emergency message, set state `escalated`, notify the
  facilitator, no diagnosis.

**02 Follow-up questions**
- One question at a time, at most 3, with tap-to-answer options where possible.
- "Question n of 3, at most" label.
- Non-urgent priority (e.g. no heating in winter) shows the orange priority pill.

**03 / 03b Diagnosis card**
- Shows: MOST LIKELY + confidence, most likely cause, less likely cause (if any),
  evidence (photo thumbnail + quoted tenant words), rule applied with source and
  "Read the rule", who usually pays + "Recommendation · Henk decides".
- 03b additionally shows the fix-it box when the rule says tenant and a safe DIY
  fix exists.
- Buttons: "Makes sense" (→ availability), "I don't agree" (→ reason form →
  `contested`), "Talk to a person".
- Showing the card sets the case to `reviewing` and notifies the landlord.

**04 Availability picker**
- 3 days × 3 periods (Morning 8:00–12:00, Afternoon 12:00–17:00,
  Evening 17:00–20:00), toggles with `aria-pressed`, counter on the button.
- Checkbox "They can let themselves in if I'm out".
- "None of these work for me" asks for a free-text alternative.

**05 / 05b Status tracker**
- Timeline steps: Reported → Landlord reviewing → Approved (who pays + landlord
  note) → Contractor booked (date, time, contractor) → Fixed?
- Next steps list derived from state; contest row "Don't agree with who pays?".
- 05b: delay card with "Talk to a person" and "Call Henk" when stalled.

**06 Is it fixed?**
- Shown after the facilitator marks the visit done. Yes → `fixed`.
  No → `reopened`, landlord notified, tenant asked for details.

**Landlord approval card (to design)**
- Shows the tenant's report and photo, the AI diagnosis with reasoning, the
  recommended payer and the pre-selected usual contractor.
- Approve (one tap) or Change (payer, contractor, short note to the tenant).
- Record `openedAt` when the card is first shown and `decidedAt` on decision.

## 6. Study logging

Log every meaningful action as a `LogEvent`: screen views, button taps
(makes_sense, dont_agree, talk_to_person, contest), AI calls (latency, valid or
not), landlord card opened/decided, state changes. The facilitator panel can
export all logs as CSV.

Metrics the logs must support:
- Landlord time to decision = `decidedAt − openedAt` (criterion 2).
- For every case where the tenant pays: was a rule shown, and was "Talk to a
  person" visible (criterion 3)?
- Tenant ratings (criterion 1) are collected in the post-task questionnaire,
  outside the app; store only the participant ID to link them.

## 7. Facilitator panel (desktop)

- Load a scenario for a participant: boiler E28 (landlord pays), low pressure
  E10 (tenant, DIY), water through the ceiling (urgent), mould (ambiguous).
- Act as contractor: confirm booking, mark visit done.
- Reply as "Person" in handoff conversations.
- Override or edit the AI diagnosis before the tenant sees it (Wizard-of-Oz).
- Fast-forward time to trigger the stalled state.
- Reset a participant's data. Export logs.

## 8. Privacy

- Pseudonymous IDs only; demo names are fixed seed data.
- Do not send participant IDs to the AI API.
- EU-region hosting and database.
- A "delete all study data" action for the end of the retention period
  (4 months after collection, as in the consent form).
