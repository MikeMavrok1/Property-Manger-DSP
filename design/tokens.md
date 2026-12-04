# Design tokens

Exact values taken from the design files. Use these and nothing else.

## Colours

| Token | Hex | Used for |
| --- | --- | --- |
| ground | #F3F5F7 | App background, input fields, neutral chips |
| surface | #FFFFFF | Header, cards, AI bubbles, secondary buttons |
| ink | #101828 | Main text |
| ink-2 | #344054 | Strong secondary text, chip text |
| muted | #475467 | Secondary text, labels, timestamps, icons |
| line | #E4E7EC | Card and header borders |
| line-soft | #EAECF0 | Dividers inside cards |
| line-strong | #D0D5DD | Secondary button borders, inactive states |
| primary | #0E7490 | Primary buttons, tenant bubbles, selected slots, timeline done |
| primary-ink | #0E5566 | Teal text on light backgrounds, links |
| primary-ink-hover | #0A3F4B | Link hover |
| primary-tint | #E6F4F7 | Avatar and number circles, photo button background |
| primary-tint-2 | #F0F9FB | AI bar, who-pays box, booked-slot box |
| primary-border | #D5ECF1 | Borders on primary-tint-2 areas |
| primary-border-2 | #B9DDE6 | "Talk to a person" button border |
| warning | #B54708 | Urgent buttons, pending tag text, stalled state |
| warning-ink | #7A2E0E | Text on warning tint |
| warning-tint | #FEF0E6 | Emergency strip, pending tag, priority pill, delay card |
| warning-border | #F9C9A7 | Borders on warning tint |
| success | #067647 | Done ticks, "Fixed" tag text |
| success-tint | #ECFDF3 | "Fixed" tag background |
| pill | #E9ECF0 | System pills in the chat ("Visit done · …") |
| danger-icon | #B42318 | Gauge needle in the boiler photo only |

## Typography

Font: **Inter** (Google Fonts), weights 400, 500, 600, 700. Fallback: system-ui, sans-serif.

| Use | Size / line height | Weight |
| --- | --- | --- |
| Home greeting | 26 / 32, letter-spacing -0.01em | 700 |
| "Is it fixed?" question | 20 / 26 | 600 |
| Case title, report button | 18 / 24 | 600 |
| Diagnosis title, "who pays" value | 17 / 24 | 600 |
| Header title, card titles | 16 / 20–22 | 600 |
| Chat bubbles, body | 15 / 22 | 400 |
| List and timeline titles, buttons | 15 / 20 | 600 |
| Small body, rule text | 14 / 20 | 400–500 |
| Secondary text, chips | 13 / 18 | 400 |
| Labels, timestamps | 12 / 16 | 400–600 |
| Section labels (CAPS) | 12 / 16, letter-spacing 0.04em | 600 |
| "MOST LIKELY" label | 12 / 16, letter-spacing 0.06em | 700 |

## Shape and spacing

- Screen padding: 16px left and right
- Card padding: 16px (compact cards 14px vertical)
- Gaps: 6, 8, 10, 12 or 14px (see each screen)
- Radii: cards 16; AI bubble 4 16 16 16; tenant bubble 16 4 16 16; quick
  chips and emergency strip 14; buttons and inner boxes 12; small buttons and
  tags 10; pills and round buttons fully round (22 / 24)
- Touch targets: at least 44×44px. Primary buttons are 48px high.
- Header: 12px vertical padding, 1px bottom border. AI bar: 6px vertical padding.

## Icons

Inline stroke icons on a 24×24 grid, stroke width 2, round caps and joins,
colour from `currentColor`. Lucide icons (`lucide-react`) are a close match:
wrench, history, bot, user, camera, send, droplet, flame, zap, ellipsis,
triangle-alert, phone, check, x, clock, calendar, chevron-left, chevron-right,
plus, rotate-ccw. Icons are decorative (`aria-hidden`); icon-only buttons need an
`aria-label`.

## Accessibility

- Text contrast at least 4.5:1 (all token pairs above pass as used).
- Real `<button>` and `<a>` elements; inputs have labels.
- Selected slots use `aria-pressed`.
