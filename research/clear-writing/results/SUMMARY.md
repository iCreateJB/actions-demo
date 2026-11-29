# TerraClear eval summary

## Verdict

**PASS** on `terraclear_v1_hardened` (PREFIX harden of v1; no full-suite v2). Copied to `prompts/terraclear_final.md`.

| Metric | Baseline | TerraClear v1 | Hardened | Delta (base→hard) |
|---|---:|---:|---:|---:|
| Mean terra_likeness | 69.16 | 93.44 | 94.0 | +24.84 |
| Mean confidence | 61.0 | 91.0 | 91.6 | +30.6 |
| Min D5 | 9 | 9 | 9 | — |
| Min confidence (per task) | 50 | 88 | **91** | — |
| Anti-slop hits | 0 | 0 | 0 | — |

Pass gates: mean terra ≥ 88, mean confidence ≥ 90, min D5 ≥ 8, zero anti-slop — all met. Every task now has confidence ≥ 90.

## What the prompt changed vs baseline

Baseline drafts were competent but soft-led (hope-you’re-well, “solid progress”), padded, and template-cadenced. TerraClear PREFIX forced sentence-1 point, length budgets, anti-slop bans, and plain active prose; SUFFIX cut restatement and re-checked facts. Harden added: jargon-once-with-plain-frame STYLE rule; soft-lead bans (“I hope this finds you”, “Just circling back”, “Hope you're doing well”).

## Weakest cell (resolved)

`T4_slop_rewrite` was confidence **88** on v1 (required “transformative value” / “north-star metrics”). Harden: roadmap fact first, each jargon phrase once with a plain gloss, cut residual AI cadence → confidence **91**, terra_likeness **95.7**, D5 **10**, zero anti-slop.

## Haiku vs Sonnet

- **Haiku + PREFIX + SUFFIX (+ few-shot for email):** short-form T1/T2/T4 — highest native concision.
- **Sonnet + PREFIX (SUFFIX if long):** T3/T5 multi-paragraph briefs.
