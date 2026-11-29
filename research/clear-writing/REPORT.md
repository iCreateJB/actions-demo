# Human-centric clear writing: GPT-6.1 Terra peers

**Research question:** Which Anthropic, Gemini, and open-source models (including small ones) are comparable to GPT-6.1 Terra for clear, concise workplace writing—and what pre/post/alignment steps let Haiku or Sonnet approach Terra’s prose quality?

**Primary visual:** [GPT Terra Clear Writing Comparables](https://cursor.com/canvas/store-6a8dcb5b-d4f1-4f41-906a-a24fffc9a7b9/3464ca3c-07f7-41af-886d-ef2e47b0c428) (Venn + WritingBench + clear-affinity charts).

---

## 1. What Terra is optimizing for

OpenAI positions **GPT-6.1 Terra** as a fast, efficient model for visual reasoning, computer use, and **clearer, more natural writing** (proposals, emails, reports). Relative to GPT-5.6 Terra it also cuts factual error rates sharply on OpenAI’s internal error-inducing benchmark (53.6% → 16.7% at low effort; 4.3% at max). That combination—natural prose + higher factuality + speed—is the target “Terra-like” writing profile for this study.

Terra is **not yet** on the public WritingBench leaderboard (cutoff ~Claude Opus 4.5 / Nov 2025 board). We therefore treat WritingBench as the best public **generative writing strength** axis, and add a researcher **clear-writing affinity** composite (concision, anti-slop, lead-with-point, natural cadence) for human-centric clarity.

---

## 2. Comparable models

### Anthropic (closest practical substitutes)

| Model | WritingBench | Clear affinity | Role vs Terra |
|---|---:|---:|---|
| **Claude Sonnet 4.5** | 80.71 | 88 | Best default match for multi-paragraph clear prose |
| **Claude Haiku 4.5** | 77.09 | 90 | Closest on **concision**; ideal ≤150-word messages |
| Claude Opus 4.5 | 79.78 | 84 | Strong judge / polish pass; can over-elaborate alone |

Stylometric work (Writing Twin, 2026) finds Haiku produces the shortest sentences in the Claude family (punchy, Slack-like), while Sonnet is the balanced professional default. That maps well onto Terra’s “clear and natural” workplace niche if you add style constraints.

### Google

| Model | WritingBench | Clear affinity | Notes |
|---|---:|---:|---|
| Gemini 2.5 Pro | 79.26 | 82 | Near Sonnet on WritingBench; constrain verbosity |
| Gemini 3 Pro Preview | 78.50 | ~81 | Similar band |
| **Gemini 2.0 Flash** | 66.80 | 78 | Small/fast; needs TerraClear-style scaffolding |

### Open source (including small)

| Model | WritingBench | Clear affinity | Notes |
|---|---:|---:|---|
| **Qwen3-235B-Thinking** | 82.34 | 80 | Top OSS WritingBench (ahead of Sonnet) |
| Kimi K2 Instruct | 81.26 | 79 | Within ~1–2 pts of Sonnet |
| Qwen3-Max / Instruct-235B | 80.26 | ~79 | Peer band |
| DeepSeek R1 | 78.92 | ~78 | Competitive with thinking |
| **Nanbeige4-3B-Thinking** | **79.03** | 76 | **3B** proof that alignment > raw size |
| Qwen2.5-7B base | 49.46 | ~55 | Weak out of the box |
| Qwen2.5-7B / Qwen3-8B + writing SFT/RL (R2-Write) | ~80–84 | ~81 | Edit-reward / writing SFT closes the gap |
| Llama 4 Scout / Maverick | ~52 | ~62 | Far behind for clear writing without heavy tuning |
| Llama 3.3 70B | 48.04 | ~58 | Same story |

**Takeaway:** For *clear concise* writing specifically, **Haiku 4.5** and **Sonnet 4.5** are the Anthropic peers; **Gemini 2.5 Pro** is the Google peer; **Qwen3-235B / Kimi K2** lead open weights on WritingBench; **Nanbeige4-3B** and **writing-aligned 7B–8B** show small models can reach the high-70s/80s with the right post-training.

---

## 3. Venn (capabilities)

Shared core (all three families when prompted well): clear paragraphs, instruction following, audience adaptation.

- **Anthropic alone:** edit judgment, voice mimicry, Haiku’s native terseness.
- **Google alone:** multimodal brief grounding, Flash volume.
- **Open source alone:** you can *train* the style (SFT + edit rewards); 3B–8B can leapfrog larger untuned models.

Full diagram: see canvas.

---

## 4. Graphs (accuracy / writing strength)

1. **WritingBench overall** — public generative writing strength (GPT-5 83.87 … Llama 3.3 70B 48.04). Sonnet 4.5 marked as Anthropic reference line.
2. **Dual series** — WritingBench/proxy vs clear-writing affinity, with a **90** “Terra-like clear” target line. Terra leads affinity (94); Haiku (90) and Sonnet (88) are the nearest Anthropic points.

---

## 5. What to do to get Haiku / Sonnet to Terra’s clear-writing level

### Pre-generation (highest ROI)

1. **Task card:** audience, purpose, length budget, must-keep facts, tone.
2. **TerraClear PREFIX:** lead with point; one idea per paragraph; lists only when parallel; active plain language; anti-slop ban list (from OpenAI GPT-6 clear-prose guidance).
3. **Few-shot:** 1 short gold exemplar for emails/status (optional).
4. **Routing:** Haiku for ≤150 words; Sonnet for mid-form.

### Post-generation

1. **SUFFIX revise pass** (especially Haiku): checklist for sentence-1 thesis, filler cut, ban-list scrub, fact check, length.
2. **Test-time compute:** sample N=3–5, rank with a writing-quality judge (Sonnet/Opus or a WQRM-style reward model); pick the best.
3. **Runtime filter:** regex reject on banned stock phrases → re-prompt.

### Alignment / training (if you own the stack)

1. **SFT on edit pairs** (AI-slop → polished) — WritingBench paper and R2-Write / WQRM literature show 7B–8B can surpass much larger bases.
2. **RL / RLAIF with edit-based writing rewards** (not just preference chat).
3. **Constitutional / style policy** baked into system prompt + preference data.
4. Keep a **critic model** for online evaluation (instance-specific rubrics à la WritingBench).

You will **not** get Terra’s multimodal computer-use stack from prompt alone. You *can* get very close on **clear workplace prose** with PREFIX + SUFFIX + optional rank-and-select—especially on Haiku for short form and Sonnet for longer briefs.

---

## 6. Artifacts

| Path | Contents |
|---|---|
| `prompts/terraclear_v1.md` | Initial prefix/suffix/few-shot |
| `prompts/terraclear_final.md` | Passing prompt after eval loop |
| `eval/rubric.md` | 7-dimension Terra-likeness rubric |
| `eval/tasks.json` | 5 workplace writing tasks |
| `results/` | Blind scores, drafts, summary |

### Eval outcome (hardened TerraClear)

| Metric | Baseline | TerraClear final |
|---|---:|---:|
| Mean terra_likeness | 69.2 | **94.0** |
| Mean confidence | 61.0 | **91.6** |
| Min per-task confidence | — | **91** (all tasks ≥90) |
| Min D5 | 9 | 9 |
| Anti-slop hits | 0 | 0 |

**PASS.** Prompt: `prompts/terraclear_final.md`. Full scores: `results/eval_report.json`.
