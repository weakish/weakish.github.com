# Cursor Bench

This plot only includes models I'm currently using. Hover or tap a point for the model name and effort. Numbers are from [CursorBench 4.1](https://cursor.com/cursorbench) (15 Dec 2026 snapshot), except for DeepSeek V4.1 Flash 1017, GPT-5.6 Terra, and GPT-5.6 Luna (retained from the 18 Nov 2026 CursorBench 4.0 snapshot). Hollow dots (`(est.)`) mark DeepSeek V4.1 Flash 1214 and Hy4 Flash, estimated from [Terminal-Bench](https://www.tbench.ai/leaderboard) via linear fit on overlapping CursorBench 4.1 models (CB = 0.4917 × TB + 28.39) and a 0.98× Terminal-Bench per-trial cost ratio (for DeepSeek V4.1 Flash 1214, using Pareto-chart Terminal-Bench 4.1 scores of 47.6% Low, 51.3% High, and 61.1% Max, with Max matching the published score, and carrying over the matching 1017 effort costs of $0.60, $0.77, and $0.98 at comparable output length and unchanged pricing), plus SubQ Savant 1.4, estimated from its 66.4% DeepSWE v1.1 score via linear fit on GPT-6 Luna, Sonnet 5.5, and GPT-6.1 Sol (CB = 2.3117 × DeepSWE − 118.30) with GPT-6 Luna Max's $0.15/task cost. The table checks the Terminal-Bench fit on Codex models CursorBench has since scored.

![CursorBench 4.1 score versus average cost per task](/uses/cursor-bench.svg)

## Terminal-Bench fit vs CursorBench

Codex models that used this fit and now have a CursorBench 4.1 score. Estimated score is `0.4917 × Terminal-Bench + 28.39`, rounded to 0.1. Estimated cost is the per-task cost from that fit. Δ is CursorBench minus the estimate. Score Δ is percentage points.

| Model | Terminal-Bench | Est. score | CursorBench | Δ score | Est. $/task | CursorBench $/task | Δ cost |
| --- | --- | --- | --- | --- | --- | --- | --- |
| GPT-6.3 Astra Max | 68.2% | 61.9% | 67.7% | +5.8 | $4.91 | $11.36 | +$6.45 |
| GPT-6.2 Astra Max | 62.1% | 58.9% | 65.2% | +6.3 | $4.18 | $8.12 | +$3.94 |
| GPT-6.2 Sol Max | 61.5% | 58.6% | 57.3% | -1.3 | $1.04 | $1.67 | +$0.63 |
| GPT-6.1 Terra Max | 53.3% | 54.6% | 54.6% | 0.0 | $2.60 | $1.56 | -$1.04 |
| GPT-6.1 Sol Max | 60.9% | 58.3% | 45.2% | -13.1 | $1.88 | $1.13 | -$0.75 |
| GPT-6 Luna Max | 15.2% | 35.9% | 32.8% | -3.1 | $0.22 | $0.15 | -$0.07 |
