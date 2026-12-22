# Tarangini Packaging — A Company's Story

FileSure AI Builder Intern project. A single web page telling the story of the sample company in `filings.json`, for a reader who knows nothing about it.

## Run it
Open `index.html` in any browser. No build step, no dependencies. It is also hosted live via GitHub Pages.

## Honesty note
AI (Muse) wrote most of the code and helped analyse the data. I checked every figure against `filings.json` myself, questioned the AI's first summary of the brief (it had invented details that were not on the page), and made it re-read the brief. Data problems found and handled on the page:
- Units change between filings (rupees / lakhs / crores) — converted to ₹ lakh.
- 2023–24 unit looks wrong (₹8.91 lakh between ₹638 L and ₹1,124.6 L) — shown with a warning, excluded from growth claims.
- 2018–19 duplicated — counted once.
- 2021–22 revised — revised figures used and labelled.
- 2020–21 accounts missing — gap shown, not guessed.
- Loan repaid date is before its registration date — not claimed as repaid.

## Files
- `index.html` — the page (HTML/CSS/JS, no framework)
- `filings.json` — dataset as provided
- `ai-chats/` — exported AI chat used for this project
