# Cursor Bench

This plot only includes models I'm currently using. Hover or tap a point for the model name and effort. Numbers are from [CursorBench 4.1](https://cursor.com/cursorbench) (snapshot 6 Dec 2026 for GPT-6.1, GPT-6.2, and GPT-6 Luna; 24 Nov 2026 for the other measured models), except for DeepSeek V4.1 Flash 1017, GLM 5.3, GLM 5.3 Flash, GPT-5.6 Terra, and GPT-5.6 Luna (retained from the 18 Nov 2026 CursorBench 4.0 snapshot) and Gemini 3.8 Flash (retained from the 4 Nov 2026 snapshot). Hollow dots and dashed lines (`(est.)`) mark Codex's GPT-6 Astra, GPT-6 Sol, and GPT-6.3 Astra, estimated from [Terminal-Bench](https://www.tbench.ai/leaderboard) via linear fit on overlapping CursorBench 4.1 models (CB = 0.4917 × TB + 28.39) and a 0.98× Codex per-trial cost ratio. The table checks that fit on Codex models CursorBench has since scored.

![CursorBench 4.1 score versus average cost per task](/uses/cursor-bench.svg)

## Terminal-Bench fit vs CursorBench

Codex models that used this fit and now have a CursorBench 4.1 score. Estimated score is `0.4917 × Terminal-Bench + 28.39`, rounded to 0.1. Estimated cost is the per-task cost from that fit. Δ is CursorBench minus the estimate. Score Δ is percentage points.

| Model | Terminal-Bench | Est. score | CursorBench | Δ score | Est. $/task | CursorBench $/task | Δ cost |
| --- | --- | --- | --- | --- | --- | --- | --- |
| GPT-6.2 Astra Max | 62.1% | 58.9% | 65.2% | +6.3 | $4.18 | $8.12 | +$3.94 |
| GPT-6.2 Sol Max | 61.5% | 58.6% | 57.3% | -1.3 | $1.04 | $1.67 | +$0.63 |
| GPT-6.1 Terra Max | 53.3% | 54.6% | 54.6% | 0.0 | $2.60 | $1.56 | -$1.04 |
| GPT-6.1 Sol Max | 60.9% | 58.3% | 45.2% | -13.1 | $1.88 | $1.13 | -$0.75 |
| GPT-6 Luna Max | 15.2% | 35.9% | 32.8% | -3.1 | $0.22 | $0.15 | -$0.07 |
