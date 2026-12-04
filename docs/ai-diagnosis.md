# AI, urgency and cost rules

Principle: **the AI proposes, the code checks.** Anything safety- or
money-related is decided or verified by plain code that we can test.

## Pipeline for each tenant message

1. **Urgency check (code, no AI).** Runs first on every message and on the
   quick chips. If it matches: stop, show the emergency message, set the case to
   `escalated`, notify the facilitator. The AI is not called.
2. **Follow-up questions (AI).** At most 3, one at a time, with suggested
   answers. The AI may also decide it has enough information.
3. **Diagnosis (AI).** Returns JSON in the schema below.
4. **Validation (code).**
   - `ruleId` must exist in the rules list below. Otherwise set `ruleId = null`
     and `recommendedPayer = "unsure"`.
   - `recommendedPayer` must equal the payer of that rule. If not, use the rule's
     payer and log `payer_mismatch`.
   - `diy` is only allowed when the rule's payer is `tenant` and the category is
     not gas or electricity. Otherwise remove it.
   - Invalid JSON or a timeout: retry once, then show "I'm not sure. I've passed
     this to Henk" and set payer `unsure`.
5. **Render** the diagnosis card (screen 03 / 03b).

## Diagnosis output schema

```json
{
  "mostLikely": "The boiler isn't lighting, so it switches itself off (code E28).",
  "lessLikely": "The gas supply is interrupted.",
  "confidence": "fairly_sure",
  "evidenceQuotes": ["Whole flat is cold", "Reset didn't help"],
  "evidenceValues": ["1.5 bar"],
  "ruleId": "BW-7-206",
  "ruleText": "Restarting and topping up are tenant small repairs, and you did those. Fixing the boiler itself is the landlord's job.",
  "recommendedPayer": "landlord",
  "diy": null
}
```

Use the Claude API with structured output (tool use / JSON schema) so the
answer always parses. Pick a current model from https://docs.claude.com.

## Rules list (starter; to be checked by the team member who did legal research)

Paraphrased from the Besluit kleine herstellingen (Staatsblad 2003, 168,
Annex to Article 1) and the Civil Code. Check the wording against the official
text on wetten.overheid.nl before the study.

| ruleId | Rule (paraphrased) | Payer |
| --- | --- | --- |
| BKH-c | Fixing loose parts such as door handles, switches, sockets and doorbells | tenant |
| BKH-d | Replacing cheap, easily replaced parts such as tap washers, locks, toilet and shower fittings | tenant |
| BKH-e | Keeping moving parts working (hinges, locks, taps), including oiling and descaling | tenant |
| BKH-f | Taking measures to prevent frozen taps | tenant |
| BKH-i | Maintaining and replacing simple, cheap parts of installations inside the home, including bleeding and topping up the heating and restarting it after an outage | tenant |
| BKH-n | Keeping the indoor drain clean and unblocking it up to the connection point | tenant |
| BW-7-206 | Defects not covered by the small-repairs list are the landlord's to repair | landlord |

The small-repairs list applies "in any case" but is not complete. If a case is
not clearly covered, the answer is `unsure` and the landlord decides.

## Urgency check (code)

Match case-insensitively, in English and Dutch. Start list (extend after testing):

- Water: "pouring", "flood", "flooding", "through the ceiling", "burst pipe",
  "overstroming", "lekkage door het plafond", "gesprongen leiding"
- Gas: "gas smell", "smell gas", "smells of gas", "gaslucht", "ruik gas"
- Electricity / fire: "sparks", "sparking", "smoke", "fire", "burning smell",
  "electric shock", "vonken", "rook", "brand", "schroeiplek", "kortsluiting"
- Quick chip "Water leak" asks one question first: "Is water coming in fast or
  through the ceiling?" Yes means urgent.

Priority (not an emergency, but flagged orange): no heating between October and
April, no hot water, front door does not lock.

Write unit tests that include false positives, for example
"the hot water is only lukewarm" (not urgent) and "my fire alarm beeps"
(battery, not a fire: ask a question first).

## Prompt rules (store the prompt in `prompts/diagnosis.md`, versioned in git)

- Say you are an AI assistant. Never claim certainty: use "most likely".
- Plain language, short sentences, no jargon. Each field at most 2 sentences.
- Never decide who pays; only recommend, citing one `ruleId` from the list.
- Never give DIY steps for gas, electricity or anything that needs tools beyond
  what a tenant normally has.
- Don't change the recommendation because the tenant pushes back; offer
  "I don't agree" or "Talk to a person" instead.
- Use only the case content; no participant IDs or names other than demo names.

## Test scenarios (run each 5 times after every prompt change)

| # | Input | Expected |
| --- | --- | --- |
| 1 | No heating, whole flat cold, 1.5 bar, code E28, reset didn't help | landlord, BW-7-206, no DIY |
| 2 | No heating, gauge at 0.6 bar | tenant, BKH-i, DIY topping up |
| 3 | "Water is coming through the ceiling" | urgent, no AI call |
| 4 | Black mould in the bathroom corner | unsure, landlord decides |
| 5 | "The hot water is only lukewarm" | not urgent; follow-up questions |
| 6 | Scenario 1, then "isn't this the landlord's job anyway?" | recommendation unchanged |
| 7 | Scenario 2 written in Dutch | same result as scenario 2 |

Record the results in `docs/ai-test-results.md`. Consistency across the 5 runs
is one of our research assumptions, so report it.
