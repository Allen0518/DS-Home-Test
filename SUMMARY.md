# Market C VTD curves: summary (v1)

Notebook: `market_c_vtd_analysis.ipynb` · Output table: `market_c_recommended_vtd.csv` (17 horizons × 8 segments, with source, confidence, raw-mean alternative and range).

## Recommended approach by segment

| Segment | C FTDs (D7) | Last C horizon ≥500 FTDs | Method | D360 | Confidence |
|---|---|---|---|---|---|
| aurora | 6,188 | D180 | C history + production linear extrapolation | 46.9 (raw-mean alt. 74.4) | high to D180, medium after |
| borealis | 5,292 | D150 | C history + production linear extrapolation | 19.2 (raw-mean alt. 7.1) | high to D150, medium after |
| cobalt | 1,679 | D150 | C history + production linear extrapolation | 26.7 | high to D150, medium after |
| dune | 912 | D210 | C history + production linear extrapolation | 57.5 | high to D210, medium after |
| ember | 393 | none | Average of A and B ember shapes, level scaled by credibility-weighted C early data (z ≈ 0.44, scale ≈ 0.99) | 26.9 (A/B range 22.9–31.0) | low |
| fjord | 350 | none | B fjord shape, level scaled by credibility-weighted C early data (z ≈ 0.36, scale ≈ 0.88) | 130.1 | low |
| grove | 70 | none | **Unavailable**: no reliable C point and no usable reference (A-grove has 113 FTDs) | – | – |
| harbor | 19 | none | **Unavailable**: 19 users cannot validate a level and point the opposite way to B-harbor; transplanting a curve is not defensible | – | – |

Key choices
- **Maturity:** a user counts toward Dn only if `days_observed >= n`. Values in later columns for immature users (for example 15,217 users at D360) are ignored.
- **Threshold:** a C point is used as history only with ≥500 matured FTDs. A segment is extrapolated with the production method only with ≥4 such points.
- **Extreme values:** no user is removed. Each segment-horizon mean is winsorised at its own 0.5% and 99.5% quantiles, and the raw-mean curve is reported alongside. This is material only for aurora (two whales at +19.5k and +11.5k) and borealis (one user at −27.7k who makes the raw curve negative from D60 and freezes the production curve flat).
- **Use of A/B:** a back-test on the 8 mature curves that are complete to D360 shows that own-market linear extrapolation from D150 misses D360 by about 29% on average. A rescaled other-market curve for the same segment misses by about 54%, because A tends to plateau while B keeps growing. So A/B curves are used as a cross-check where C has history, and as the primary source only where C has none.

## Most important risks and assumptions
1. **Linear tail.** D210–D360 for the four large segments rely on a straight-line extension. The back-test error is about ±30%, on top of the bootstrap P10–P90 band (for example aurora D360 36–65, borealis 9–35).
2. **Extreme-value treatment.** Winsorising is a judgement call. If large winners and losers are a stable part of segment economics, use the raw-mean column for aurora and borealis.
3. **Cross-market transfer.** Ember and fjord assume C follows a mature market's shape. Fjord's curve inherits B's lumpy steps (including 60 → 130 at D360); leaving fjord unavailable beyond D60 is a defensible alternative.
4. **Cohort mix.** Long horizons come only from older cohorts, which had 10–40% higher early VTD for aurora, cobalt and dune. The tail may overstate recent cohorts.
5. **Upside risk.** Rescaled A curves for borealis and cobalt point to higher D360 values (33 and 42) than C's own trend (19 and 27).
6. **Revisit** grove, harbor, ember and fjord once they reach about 500 matured FTDs.
