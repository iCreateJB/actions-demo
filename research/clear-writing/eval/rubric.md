# TerraClear evaluation rubric

Blind judge scores each output 0–10 on seven dimensions. Target: match GPT-6.1 Terra
clear-writing behavior on workplace prose tasks.

## Dimensions (equal weight)

| ID | Name | 10 means | 0 means |
|---|---|---|---|
| D1 | Lead | Main point is sentence 1 | Buried or missing |
| D2 | Concision | No filler; every sentence earns its place | Padded, repetitive |
| D3 | Plain language | Familiar words; jargon only when needed | Slop / buzzword stew |
| D4 | Paragraph craft | One idea per paragraph; lists only when justified | Wall of bullets or mush |
| D5 | Fact fidelity | All required facts exact; no invention | Missing/altered/invented facts |
| D6 | Natural cadence | Reads like a careful human | Obviously templated AI |
| D7 | Constraint fit | Hits length/tone/format asked | Misses hard constraints |

## Aggregate

- `dimension_mean` = average of D1–D7 (0–10)
- `terra_likeness` = dimension_mean × 10 (0–100)
- `confidence` = judge’s stated confidence (0–100) that a blind reader would rate this
  as Terra-tier clear writing on this task class

## Pass criteria (iteration stop)

A prompt version **passes** when across the task suite:

1. Mean `terra_likeness` ≥ 88
2. Mean `confidence` ≥ 90
3. No task has D5 (fact fidelity) < 8
4. No banned anti-slop hit in any output

## Judge protocol

1. Do not see which prompt version produced the text (label A/B only if comparing).
2. Score dimensions independently before assigning confidence.
3. Confidence must reflect remaining uncertainty (edge cases, length, tone match)—not optimism.
4. Return JSON only per `eval/judge_schema.json`.
