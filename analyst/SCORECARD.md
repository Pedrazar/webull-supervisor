# Analyst scorecard (shadow mode)

The analyst makes one call per agent each trading day around 10:15am ET and controls nothing. 27 days graded since 2026-11-16. Following its calls would have added **$6600** across the three long-only agents.

_A two-to-three-week record is a small sample: still check it against a longer backtest before trusting it._

## Totals

| Agent | Days | Calls (buy / short / sit out) | Direction right | Agent actual | If followed | Value added | Agent P&L on buy days | on sit-out/short days |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SPY 0DTE calls (paper) | 27 | 0 / 11 / 16 | 6 of 11 | -$1215 | $0 | +$1215 | $0 | -$1215 |
| SPX 0DTE calls | 27 | 0 / 10 / 17 | 6 of 10 | -$5140 | $0 | +$5140 | $0 | -$5140 |
| Stock day trader (webull-agent) | 27 | 3 / 10 / 14 | 7 of 13 | -$329 | -$84 | +$245 | -$84 | -$245 |
| NVDA wheel (webull-options-agent) | 27 | 0 / 22 / 5 | 9 of 22 | $0 | n/a | n/a | $0 | $0 |

Direction right: buy and short calls only, SPY (NVDA for the wheel) from the price at the call to the close. If followed: buy = the agent's real result, sit out or short = $0 (the agents can only buy). The wheel holds for weeks, so it gets a direction grade only.

## Against always-buy and always-short

| Agent | Analyst direction right | Always buy right | Always short right | Always buy P&L (agent actual) | Always sit out |
| --- | --- | --- | --- | --- | --- |
| SPY 0DTE calls (paper) | 6 of 11 (55%) | 13 of 27 (48%) | 12 of 27 (44%) | -$1215 | $0 |
| SPX 0DTE calls | 6 of 10 (60%) | 13 of 27 (48%) | 12 of 27 (44%) | -$5140 | $0 |
| Stock day trader (webull-agent) | 7 of 13 (54%) | 13 of 27 (48%) | 12 of 27 (44%) | -$329 | $0 |
| NVDA wheel (webull-options-agent) | 9 of 22 (41%) | 14 of 27 (52%) | 11 of 27 (41%) | n/a | n/a |

Always buy / always short: the same direction grade applied to every graded day, as if the call never changed (a flat close counts for neither). If the analyst's rate sits next to one of these and its calls are nearly all one way, it is following the trend, not reading the day.

## Day by day (newest first)

| Date | Regime | SPY after call | SPY 0DTE | SPX 0DTE | Stocks | Wheel (NVDA after call) |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-23 | high_vol | +0.57% | sit out, actual -$5 (call saved $5) | sit out, actual -$390 (call saved $390) | buy ✓, actual -$84 | sit out (+3.27%) |
| 2026-12-22 | high_vol | +0.25% | sit out, actual +$1 (call missed $1) | sit out, actual -$460 (call saved $460) | sit out, actual +$3 (call missed $3) | sit out (-0.30%) |
| 2026-12-21 | high_vol | +0.12% | sit out, actual +$81 (call missed $81) | sit out, actual +$940 (call missed $940) | sit out, actual -$54 (call saved $54) | sit out (-0.85%) |
| 2026-12-18 | high_vol | +1.15% | sit out, actual -$16 (call saved $16) | sit out, actual -$610 (call saved $610) | buy ✓, actual $0 | sit out (+4.37%) |
| 2026-12-17 | high_vol | +0.92% | sit out, actual +$51 (call missed $51) | sit out, actual +$2170 (call missed $2170) | sit out, actual $0 | short ✗ (+3.17%) |
| 2026-12-16 | high_vol | +0.66% | sit out, actual +$21 (call missed $21) | sit out, actual -$780 (call saved $780) | sit out, actual $0 | short ✗ (+1.26%) |
| 2026-12-15 | high_vol | -0.87% | short ✓, actual -$85 (call saved $85) | short ✓, actual -$720 (call saved $720) | short ✓, actual $0 | short ✓ (-0.90%) |
| 2026-12-14 | high_vol | -1.70% | sit out, actual -$1 (call saved $1) | sit out, actual -$590 (call saved $590) | sit out, actual $0 | short ✓ (-2.86%) |
| 2026-12-11 | high_vol | +0.21% | sit out, actual +$36 (call missed $36) | sit out, actual +$330 (call missed $330) | sit out, actual +$51 (call missed $51) | short ✗ (+1.76%) |
| 2026-12-10 | high_vol | -2.01% | sit out, actual -$169 (call saved $169) | sit out, actual -$1550 (call saved $1550) | sit out, actual -$42 (call saved $42) | short ✓ (-2.58%) |
| 2026-12-09 | high_vol | -0.32% | sit out, actual -$236 (call saved $236) | sit out, actual -$2030 (call saved $2030) | buy ✗, actual $0 | short ✗ (+0.28%) |
| 2026-12-08 | high_vol | +0.32% | sit out, actual +$7 (call missed $7) | sit out, actual +$450 (call missed $450) | sit out, actual -$246 (call saved $246) | short ✓ (-0.71%) |
| 2026-12-07 | high_vol | -0.24% | sit out, actual -$25 (call saved $25) | sit out, actual -$1150 (call saved $1150) | sit out, actual -$44 (call saved $44) | short ✗ (+0.51%) |
| 2026-12-04 | high_vol | -0.36% | sit out, actual -$183 (call saved $183) | sit out, actual -$790 (call saved $790) | sit out, actual +$99 (call missed $99) | sit out (+0.69%) |
| 2026-12-03 | high_vol | +0.60% | sit out, actual +$112 (call missed $112) | sit out, actual -$1060 (call saved $1060) | sit out, actual -$114 (call saved $114) | short ✗ (+2.02%) |
| 2026-12-02 | high_vol | -0.03% | sit out, actual +$115 (call missed $115) | sit out, actual +$1410 (call missed $1410) | sit out, actual +$15 (call missed $15) | short ✗ (+0.59%) |
| 2026-12-01 | high_vol | +0.70% | short ✗, actual +$171 (call missed $171) | short ✗, actual +$1580 (call missed $1580) | short ✗, actual -$45 (call saved $45) | short ✗ (+0.08%) |
| 2026-11-30 | high_vol | +0.41% | short ✗, actual +$209 (call missed $209) | short ✗, actual +$2240 (call missed $2240) | short ✗, actual -$60 (call saved $60) | short ✗ (+3.10%) |
| 2026-11-27 | high_vol | +0.85% | short ✗, actual +$105 (call missed $105) | short ✗, actual +$1400 (call missed $1400) | short ✗, actual $0 | short ✗ (+2.23%) |
| 2026-11-25 | high_vol | +2.03% | short ✗, actual +$373 (call missed $373) | sit out, actual +$1770 (call missed $1770) | short ✗, actual +$93 (call missed $93) | short ✗ (+3.29%) |
| 2026-11-24 | high_vol | -0.11% | sit out, actual -$69 (call saved $69) | sit out, actual -$1530 (call saved $1530) | sit out, actual +$3 (call missed $3) | short ✗ (+0.01%) |
| 2026-11-23 | high_vol | -0.04% | short ✗, actual -$384 (call saved $384) | short ✗, actual -$1130 (call saved $1130) | short ✗, actual $0 | short ✓ (-0.87%) |
| 2026-11-20 | trend_down | -3.36% | short ✓, actual -$390 (call saved $390) | short ✓, actual -$1070 (call saved $1070) | sit out, actual -$42 (call saved $42) | short ✓ (-10.55%) |
| 2026-11-19 | trend_down | -2.49% | short ✓, actual -$379 (call saved $379) | short ✓, actual -$1040 (call saved $1040) | short ✓, actual +$96 (call missed $96) | short ✓ (-5.84%) |
| 2026-11-18 | trend_down | -0.30% | short ✓, actual -$296 (call saved $296) | short ✓, actual -$1540 (call saved $1540) | short ✓, actual $0 | short ✓ (-2.45%) |
| 2026-11-17 | trend_down | -0.66% | short ✓, actual -$291 (call saved $291) | short ✓, actual -$1400 (call saved $1400) | short ✓, actual $0 | short ✗ (+0.67%) |
| 2026-11-16 | trend_down | -0.68% | short ✓, actual +$32 (call missed $32) | short ✓, actual +$410 (call missed $410) | short ✓, actual +$42 (call missed $42) | short ✓ (-2.30%) |

Not graded yet: 2026-12-24 (waiting for the close or the agents' logs).

Calls and their reasons: [analyst/calls.jsonl](calls.jsonl). Grades: [analyst/scores.jsonl](scores.jsonl). Rules: [analystRules.ts](../analystRules.ts).
