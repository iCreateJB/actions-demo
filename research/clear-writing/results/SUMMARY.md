# TerraClear eval summary

## Verdict

**PASS** on `terraclear_v1` (no v2/final rewrite needed). Copied to `prompts/terraclear_final.md`.

| Metric | Baseline | TerraClear v1 | Delta |
|---|---:|---:|---:|
| Mean terra_likeness | 69.16 | 93.44 | +24.28 |
| Mean confidence | 61.0 | 91.0 | +30.00 |
| Min D5 | 9 | 9 | — |
| Anti-slop hits | 0 | 0 | — |

Pass gates: mean terra ≥ 88, mean confidence ≥ 90, min D5 ≥ 8, zero anti-slop — all met.

## What the prompt changed vs baseline

Baseline drafts were competent but soft-led (hope-you’re-well, “solid progress”), padded, and template-cadenced. TerraClear PREFIX forced sentence-1 point, length budgets, anti-slop bans, and plain active prose; SUFFIX cut restatement and re-checked facts. Largest lifts: T1/T2 on D1–D2–D6.

## Weakest cell

`T4_slop_rewrite` confidence **88** (below 90 individually, suite mean still 91). Source required keeping “transformative value” and “north-star metrics,” which caps plain-language/cadence. If hardening later: instruct “keep facts; if a required phrase is jargon, keep it once and surround with plain framing.”

## Haiku vs Sonnet

- **Haiku + PREFIX + SUFFIX (+ few-shot for email):** short-form T1/T2/T4 — highest native concision.
- **Sonnet + PREFIX (SUFFIX if long):** T3/T5 multi-paragraph briefs.
