# Market C VTD curves: take-home analysis

| File | Contents |
|---|---|
| `market_c_vtd_analysis.ipynb` | Reproducible notebook: data checks, maturity and sample size, extreme values, A/B back-test, recommendations |
| `market_c_recommended_vtd.csv` | Recommended VTD per segment × horizon, with source, confidence, raw-mean alternative and range |
| `SUMMARY.md` | Written summary: approach by segment, risks and assumptions |
| `AI_PROMPTS.md` | Record of AI prompts used |

To reproduce, place `market_c_user_level.parquet` and `markets_ab_reference_curves.parquet` in this folder (they are not committed), then run the notebook with pandas, pyarrow, numpy and matplotlib installed.
