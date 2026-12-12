# Record of AI prompts used

Tool: Claude (Anthropic), used through a chat interface with read access to the assignment folder.

> TODO (Allen): review, edit and add any further prompts you use before submitting.

## Prompts (original wording, Traditional Chinese, with English translation)
1. 「這是一個面試的回家作業，解釋一下這個作業的內容」: "This is an interview take-home; explain what the assignment is about."
2. 「VTD 跟 LTV 是什麼」: "What are VTD and LTV?"
3. 「這邊是分群嗎，各自是什麼意思」: "Are these segments? What does each one mean?"
4. 「這樣的題目的標準解法是什麼」: "What is the standard way to solve a problem like this?"
5. 「好 先用你的建議方法幫我做一版」: "OK, build a first version using your suggested approach."

## How the AI output was checked
- Recomputed FTD counts per horizon independently and confirmed the `days_observed >= n` filter excludes immature users (15,217 users carry a D360 value without being observed to D360).
- Traced the most influential users across horizons to confirm the extreme values are persistent user paths, not single-cell glitches.
- Back-tested the extrapolation methods on mature A/B curves before deciding how much weight to give the reference markets.
- Added assertions in the notebook: curves are non-decreasing, and no value labelled "C observed" has fewer than 500 FTDs.
- TODO: note anything you changed or rejected from the AI's suggestions.
