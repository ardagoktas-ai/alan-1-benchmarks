# ALAN — ALAN-1 Blind Evaluation Report

Evaluation seed: `20261214` (all parameterized items are regenerated from this seed; no item comes from a public benchmark).

## Models

| Model | Parameters | Layer pattern |
|---|---|---|
| ALAN-1 (current) | 370.51M | `LLLALLLALLLALLLA` |
| ALAN-1 (pre-distill) | 370.51M | `LLLALLLALLLALLLA` |
| Transformer baseline | 370.31M | `AAAAAAAAAAAAAAAA` |

## Benchmark scores

| Benchmark | ALAN-1 (current) | ALAN-1 (pre-distill) | Transformer baseline |
|---|---|---|---|
| GSM8K-style math (exact accuracy %) | 2.0 | 0.0 | 0.0 |
| HumanEval-style Python (pass@1 %) | 0.0 | 0.0 | 0.0 |
| CFQ-style compositional reasoning (%) | 6.7 | 0.0 | 3.3 |
| CFG / JSON compliance (%) | 0.0 | 0.0 | 0.0 |
| Multiple-choice log-likelihood (acc_norm %) | 46.7 | 41.7 | 43.3 |
| Needle-in-a-Haystack (mean %) | 0.0 | 0.0 | 0.0 |

### Multiple-choice breakdown

| Category | ALAN-1 (current) | ALAN-1 (pre-distill) | Transformer baseline |
|---|---|---|---|
| science | 70.0 | 65.0 | 60.0 |
| logic | 25.0 | 15.0 | 25.0 |
| commonsense | 45.0 | 45.0 | 45.0 |

### Needle-in-a-Haystack by context length

| Context | ALAN-1 (current) acc % / peak VRAM MB | ALAN-1 (pre-distill) acc % / peak VRAM MB | Transformer baseline acc % / peak VRAM MB |
|---|---|---|---|
| 1024 | 0 / 821 | 0 / 821 | 0 / 817 |
| 2048 | 0 / 876 | 0 / 875 | 0 / 872 |
| 4096 | 0 / 985 | 0 / 984 | 0 / 983 |
| 8192 | 0 / 1,203 | 0 / 1,202 | 0 / 1,202 |

## Contamination check

Method: word-level 8-gram overlap of every evaluation prompt against all records of `data/alan_distill_10k.jsonl` (items shorter than 8 words: whole-text containment).

| Benchmark | Candidates generated | Overlapping (discarded) | Final items |
|---|---|---|---|
| gsm8k | 150 | 3 | 50 |
| humaneval | 90 | 0 | 30 |
| cfq | 90 | 0 | 30 |
| cfg | 90 | 11 | 30 |
| mc | 100 | 0 | 60 |
| judge | 34 | 0 | 30 |

Raw candidate overlap before filtering: 14/554.
**Final training-test contamination: 0.0% (0/230 items).**

Notes: greedy decoding (repetition penalty 1.0), chat-formatted prompts (`User: ...\nAssistant:`). Code is executed in an isolated subprocess with a 10 s timeout. The 8192-token needle prompt reserves 24 tokens for the answer.

![ALAN-1 evaluation chart](alan_1_eval_chart.png)

© ALAN
