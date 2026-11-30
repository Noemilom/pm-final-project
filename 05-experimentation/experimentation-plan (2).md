# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | A1 Spotlight Curated Rail |
| Persona | The Wanderer: opens StreamLine once a week without a plan, mostly watches trending |
| Expected outcome | Wanderers start from a curated pick instead of scrolling, choose in minutes and watch longer |
| Primary success metric | % of Wanderer sessions with 30+ minutes of watching |
| Baseline rate | 11% |
| Guardrail metric | Power Users' weekly sessions (4.8) and churn |
| Guardrail boundary | Investigate if either worsens by more than 5% |
| Second guardrail | · |
| Minimum Detectable Effect | +4 points absolute (11% → 15%) |
| Sample size per arm | 1,110 Wanderers |
| Traffic split | 50/50 among Wanderers |
| Test duration | 8 weeks (8 weekly cycles), plus 1-month retention check |
| Significance threshold | p < 0.05, two-sided, 80% power |

## Control vs. Variant
- **Control (A):** Current homepage with endless algorithmic rows and exact-title search; the 20-minute scroll where 71% browse but only 29% press play.
- **Variant (B):** Homepage opens with one curated "tonight's pick" and a short Spotlight rail of about 10 editor-picked titles; the usual rows stay below it.
- **Held constant (isolation check):** App version, catalogue, recommendation engine for the rows below, search, notifications and digest emails, onboarding, pricing and playback. No mood entry point (A4) or curator notes (A2) in either arm.

## Hypothesis
> I believe that A1 Spotlight Curated Rail for The Wanderer: opens StreamLine once a week without a plan, mostly watches trending will result in Wanderers start from a curated pick instead of scrolling, choose in minutes and watch longer, as measured by a +4 points absolute (11% → 15%) change in % of Wanderer sessions with 30+ minutes of watching within 8 weeks (8 weekly cycles), plus 1-month retention check. We will protect Power Users' weekly sessions (4.8) and churn throughout the test.

## Shipping criteria
> We will **ship** if % of Wanderer sessions with 30+ minutes of watching improves by ≥ +4 points absolute (11% → 15%) at p < 0.05, two-sided, 80% power and Power Users' weekly sessions (4.8) and churn does not reach Investigate if either worsens by more than 5% after 8 weeks (8 weekly cycles), plus 1-month retention check.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 8 weeks (8 weekly cycles), plus 1-month retention check, no results reviewed before this date.
