# Call or put: analyst direction reads (shadow mode)

For each 0DTE trade slot the analyst records whether it would buy a call, a put, or nothing: morning at ~10:15am ET, midday at ~12:15pm ET (a fresh read that may flip the morning). The agents still buy calls only; nothing here reaches them.

29 days graded.

## Ready to switch on?

- **SPY 0DTE (paper)**: not yet: call hit rate 45% < 55%, 1/5 midday flips
- **SPX 0DTE**: not yet: 6/8 call reads, call hit rate 33% < 55%, 0/5 midday flips

Bar (design doc): 20+ graded days, 8+ call and 8+ put reads, each side right 55%+ of the time, positive side edge, 5+ midday flips with at least half right.

## Totals

| Agent | Slot | Reads (call / put / none) | Calls right | Puts right | Midday flips right | Picked side, hold to close | Side edge vs always-call |
| --- | --- | --- | --- | --- | --- | --- | --- |
| spy-0dte | morning | 2 / 8 / 19 | 1/2 | 3/8 | n/a | +$2572 | +$2151 |
| spy-0dte | midday | 9 / 8 / 12 | 4/9 | 6/8 | 1/1 | +$3003 | +$3309 |
| spy-0dte | all | 11 / 16 / 31 | 5/11 | 9/16 | 1/1 | +$5575 | +$5460 |
| spx-0dte | morning | 2 / 7 / 20 | 1/2 | 3/7 | n/a | +$3000 | +$2579 |
| spx-0dte | midday | 4 / 7 / 18 | 1/4 | 6/7 | - | +$2170 | +$2476 |
| spx-0dte | all | 6 / 14 / 38 | 2/6 | 9/14 | - | +$5170 | +$5055 |

Hold to close: one SPY contract $1 in the money, bought at the ask at the read, valued at intrinsic at the 4pm close. The agents really use stops, trails and an earlier exit, so this grades the side choice, not the P&L the agent would have made. SPX is graded on the same SPY read and prices (about 10x the dollars).

## Day by day (newest first)

| Date | SPY close | Slot | SPY read | Pick (SPY / SPX) | Call / put hold P&L | Put vs call spread at read | Agent did |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-31 | 723.41 | morning | 726.63 | none / none | -$198 / +$186 | 0.4% vs 0.5% | SPY no entry, SPX no entry |
| 2026-12-31 | 723.41 | midday | 720.44 | put ✗ / put ✗ | +$216 / -$159 | 0.6% vs 0.4% | SPY no entry, SPX no entry |
| 2026-12-30 | 729.61 | morning | 736.11 | none / none | -$161 / +$606 | 0.8% vs 0.6% | SPY no entry, SPX call -$380 |
| 2026-12-30 | 729.61 | midday | 731.45 | put ✓ / put ✓ | -$186 / +$129 | 0.9% vs 1.1% | SPY no entry, SPX no entry |
| 2026-12-29 | 736.27 | morning | 736.94 | none / none | -$131 / +$28 | 1.4% vs 0.6% | SPY no entry, SPX call -$380 |
| 2026-12-29 | 736.27 | midday | 736.03 | none / none | -$2 / -$55 | 1.6% vs 0.8% | SPY no entry, SPX no entry |
| 2026-12-28 | 738.58 | morning | 737.53 | call ✓ / call ✓ | +$20 / -$161 | 1.0% vs 1.5% | SPY no entry, SPX call -$400 |
| 2026-12-28 | 738.58 | midday | 737.38 | call ✓ / call ✓ | +$93 / -$99 | 1.0% vs 1.2% | SPY no entry, SPX no entry |
| 2026-12-24 | 740.23 | morning | 739.86 | call ✗ / call ✗ | -$3 / -$66 | 1.4% vs 0.8% | SPY call -$4, SPX call -$370 |
| 2026-12-24 | 740.23 | midday | 739.74 | call ✗ / call ✗ | +$21 / -$45 | 1.7% vs 2.0% | SPY call -$1, SPX no entry |
| 2026-12-23 | 734.44 | morning | 730.29 | none / none | +$356 / -$179 | 0.6% vs 0.5% | SPY call -$19, SPX call -$390 |
| 2026-12-23 | 734.44 | midday | 730.29 | call ✓ / none | +$384 / -$112 | 0.9% vs 1.9% | SPY call +$14, SPX no entry |
| 2026-12-22 | 728.70 | morning | 726.91 | none / none | +$56 / -$177 | 0.6% vs 0.5% | SPY call -$16, SPX call -$460 |
| 2026-12-22 | 728.70 | midday | 725.63 | none / none | +$244 / -$171 | 1.8% vs 1.6% | SPY call +$17, SPX no entry |
| 2026-12-21 | 731.48 | morning | 730.61 | none / none | -$18 / -$194 | 0.8% vs 0.6% | SPY call +$34, SPX call +$940 |
| 2026-12-21 | 731.48 | midday | 728.57 | put ✗ / none | +$212 / -$191 | 1.6% vs 1.5% | SPY call +$47, SPX no entry |
| 2026-12-18 | 727.39 | morning | 719.14 | none / none | +$674 / -$210 | 1.0% vs 0.4% | SPY call +$1, SPX call -$610 |
| 2026-12-18 | 727.39 | midday | 727.75 | call ✗ / call ✗ | -$126 / -$36 | 1.0% vs 0.6% | SPY call -$17, SPX no entry |
| 2026-12-17 | 719.14 | morning | 712.60 | none / none | +$504 / -$270 | 0.4% vs 0.5% | SPY call +$25, SPX call +$2170 |
| 2026-12-17 | 719.14 | midday | 715.26 | call ✓ / none | +$308 / -$198 | 0.5% vs 0.5% | SPY call +$26, SPX no entry |
| 2026-12-16 | 696.15 | morning | 691.58 | none / none | +$251 / -$274 | 0.7% vs 0.4% | SPY call -$45, SPX call -$780 |
| 2026-12-16 | 696.15 | midday | 693.11 | none / none | +$213 / -$228 | 0.9% vs 0.5% | SPY call +$66, SPX no entry |
| 2026-12-15 | 688.57 | morning | 694.62 | put ✓ / put ✓ | -$299 / +$394 | 0.3% vs 0.3% | SPY call -$57, SPX call -$720 |
| 2026-12-15 | 688.57 | midday | 693.54 | put ✓ / put ✓ | -$201 / +$414 | 0.4% vs 0.5% | SPY call -$28, SPX no entry |
| 2026-12-14 | 697.43 | morning | 709.49 | none / none | -$252 / +$1041 | 0.5% vs 0.4% | SPY call -$32, SPX call -$590 |
| 2026-12-14 | 697.43 | midday | 702.75 | put ✓ / put ✓ | -$221 / +$441 | 0.9% vs 0.4% | SPY call +$31, SPX no entry |
| 2026-12-11 | 705.29 | morning | 703.83 | none / none | -$71 / -$352 | 0.3% vs 0.3% | SPY call +$65, SPX call +$330 |
| 2026-12-11 | 705.29 | midday | 709.65 | call ✗ / none | -$213 / +$316 | 0.4% vs 0.5% | SPY call -$29, SPX no entry |
| 2026-12-10 | 703.50 | morning | 717.90 | none / none | -$311 / +$1179 | 0.3% vs 0.7% | SPY call -$105, SPX call -$880 |
| 2026-12-10 | 703.50 | midday | 709.75 | put ✓ / put ✓ | -$266 / +$468 | 0.7% vs 0.4% | SPY call -$64, SPX call -$670 |
| 2026-12-09 | 724.75 | morning | 727.07 | none / none | -$355 / +$16 | 0.3% vs 0.3% | SPY call -$104, SPX call -$890 |
| 2026-12-09 | 724.75 | midday | 722.83 | none / none | -$48 / -$321 | 0.3% vs 0.6% | SPY call -$132, SPX call -$1140 |
| 2026-12-08 | 724.36 | morning | 722.06 | none / none | +$95 / -$240 | 0.8% vs 0.4% | SPY call -$105, SPX call -$600 |
| 2026-12-08 | 724.36 | midday | 722.38 | none / none | +$153 / -$161 | 0.6% vs 1.1% | SPY call +$112, SPX call +$1050 |
| 2026-12-07 | 721.14 | morning | 722.88 | none / none | -$250 / +$22 | 1.1% vs 0.4% | SPY call -$78, SPX call -$600 |
| 2026-12-07 | 721.14 | midday | 722.06 | none / none | -$166 / -$22 | 1.0% vs 0.6% | SPY call +$53, SPX call -$550 |
| 2026-12-04 | 728.08 | morning | 730.70 | none / none | -$249 / +$61 | 0.6% vs 0.4% | SPY call -$116, SPX call -$790 |
| 2026-12-04 | 728.08 | midday | 731.61 | none / none | -$167 / +$268 | 0.9% vs 0.6% | SPY call -$67, SPX no entry |
| 2026-12-03 | 739.18 | morning | 734.74 | none / none | +$283 / -$246 | 0.8% vs 0.4% | SPY call +$183, SPX call -$590 |
| 2026-12-03 | 739.18 | midday | 739.61 | call ✗ / call ✗ | -$134 / -$6 | 1.1% vs 0.7% | SPY call -$71, SPX call -$470 |
| 2026-12-02 | 738.86 | morning | 739.06 | none / none | -$154 / -$70 | 0.5% vs 0.8% | SPY call +$66, SPX call +$750 |
| 2026-12-02 | 738.86 | midday | 738.71 | none / none | -$56 / -$58 | 1.8% vs 1.4% | SPY call +$49, SPX call +$660 |
| 2026-12-01 | 739.05 | morning | 733.90 | put ✗ / put ✗ | +$355 / -$284 | 0.7% vs 0.8% | SPY call +$133, SPX call +$2000 |
| 2026-12-01 | 739.05 | midday | 737.70 | none / none | +$50 / -$202 | 0.5% vs 0.7% | SPY call +$38, SPX call -$420 |
| 2026-11-30 | 732.92 | morning | 729.95 | put ✗ / put ✗ | +$115 / -$276 | 0.4% vs 1.1% | SPY call +$66, SPX call +$1040 |
| 2026-11-30 | 732.92 | midday | 733.07 | none / none | -$120 / -$80 | 1.1% vs 0.9% | SPY call +$143, SPX call +$1200 |
| 2026-11-27 | 728.32 | morning | 722.21 | put ✗ / put ✗ | +$442 / -$217 | 0.9% vs 0.4% | SPY call +$102, SPX call +$1400 |
| 2026-11-27 | 728.32 | midday | 725.97 | none / none | +$162 / -$130 | 2.3% vs 2.4% | SPY call +$3, SPX no entry |
| 2026-11-25 | 716.70 | morning | 702.43 | put ✗ / none | +$1143 / -$428 | 0.5% vs 0.7% | SPY call +$129, SPX call +$980 |
| 2026-11-25 | 716.70 | midday | 707.21 | call ✓ (flip) / none | +$651 / -$314 | 0.6% vs 1.0% | SPY call +$244, SPX call +$790 |
| 2026-11-24 | 718.78 | morning | 719.58 | none / none | -$312 / -$213 | 0.5% vs 0.6% | SPY call +$83, SPX call -$810 |
| 2026-11-24 | 718.78 | midday | 718.20 | call ✗ / none | -$106 / -$250 | 0.4% vs 0.4% | SPY call -$152, SPX call -$720 |
| 2026-11-23 | 722.29 | morning | 722.55 | put ✗ / put ✗ | -$351 / -$276 | 0.7% vs 0.5% | SPY call -$228, SPX call -$1130 |
| 2026-11-23 | 722.29 | midday | 723.96 | none / none | -$303 / -$14 | 0.7% vs 0.3% | SPY call -$156, SPX no entry |
| 2026-11-20 | 689.81 | morning | 713.81 | put ✓ / put ✓ | -$409 / +$2113 | 0.3% vs 0.2% | SPY call -$210, SPX call -$1070 |
| 2026-11-20 | 689.81 | midday | 701.64 | put ✓ / put ✓ | -$340 / +$919 | 0.3% vs 0.9% | SPY call -$180, SPX no entry |
| 2026-11-19 | 715.87 | morning | 734.14 | put ✓ / put ✓ | -$349 / +$1529 | 0.5% vs 0.6% | SPY call -$179, SPX call -$1040 |
| 2026-11-19 | 715.87 | midday | 719.62 | put ✓ / put ✓ | -$358 / +$104 | 0.7% vs 0.6% | SPY call -$200, SPX no entry |

Reads: [analyst/direction.jsonl](direction.jsonl). Grades: [analyst/direction-scores.jsonl](direction-scores.jsonl). Rules: [analystDirection.ts](../analystDirection.ts).
