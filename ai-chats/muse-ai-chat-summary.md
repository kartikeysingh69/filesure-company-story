# AI chat summary — FileSure take-home project ("A company's story")

## Important note about this file

This project was built with Muse (Meta AI) in a chat that does not provide a public share link. Muse also does not offer a chat-export button that produces a Markdown transcript. So this file is an honest, structured summary of that chat — what Kartikey asked, what the AI did, what went wrong, and how it was corrected. It is deliberately NOT presented as a verbatim export, because fabricating a transcript would be dishonest. Everything below describes real steps in the work; wording is summarised, not quoted word for word.

## User request

Kartikey is a final-year BTech CSE student from Lucknow applying to FileSure. The take-home project, "A company's story", asked him to read the project brief on the FileSure careers site, work with the company's filings data (provided as filings.json), and build a single web page that tells the company's story from that data. He asked the AI to:

- Read the brief carefully and follow exactly what it asked for, nothing more and nothing less.
- Analyse filings.json: what years are covered, what figures exist, and what is missing or inconsistent.
- Build index.html (HTML, CSS and JavaScript in one page) presenting the company's story with charts and explanations a non-accountant can follow.
- Only use numbers that are actually in the filings data, and clearly say so where data is missing or unreliable instead of guessing.
- Add an "Ask AI" section on the page that answers questions only from the filings data and refuses to guess beyond it.
- Keep the page honest about uncertainty: show gaps, revisions and unit problems rather than smoothing them over.

## What AI did

- AI wrote most of the HTML/CSS/JS for index.html: page layout, styling, charts, tables, and the interactive elements, iterating with Kartikey on design and wording.
- AI helped analyse filings.json: listing the years present, the fields available for each year, and spotting where values jumped in ways that suggested unit changes rather than real growth or decline.
- AI drafted explanations of financial terms in plain language so the page reads like a story, not a balance sheet.
- AI built the "Ask AI" section logic so that answers are drawn only from the filings data on the page, and so that it says it will not guess when a question goes beyond the data.
- AI helped prepare the repository structure, including this ai-chats folder, and checked that links (live page, repository, video) open publicly.

## Data problems found

Working through filings.json surfaced several data-quality problems, which the page handles explicitly instead of hiding:

1. Changing units — figures across years are recorded in different units (rupees, lakh and crore). Comparing raw numbers year to year would be meaningless, so values had to be normalised to one unit before charting, and the page explains this.
2. Duplicate 2018-19 — the same financial year appears more than once, so one record had to be chosen and the duplication noted rather than double-counted.
3. Revised 2021-22 — this year exists in a revised form; the revised figures are the ones that should be used, and the page says a revision happened.
4. Missing 2020-21 — there is no filing for this year in the data, so the page shows a gap instead of interpolating or inventing a value.
5. Untrustworthy 2023-24 unit — the unit recorded for 2023-24 does not look reliable compared with neighbouring years, so figures for that year are flagged as uncertain rather than presented as fact.
6. Loan date before registration — a loan in the data is dated before the company was registered, which is impossible as stated; the page flags this inconsistency instead of silently "fixing" the date.

In each case the rule Kartikey set was: show the problem, explain it in plain words, and never quietly invent a cleaner number.

## Mistake caught by Kartikey

Early in the chat, the AI invented details about the brief that were not on the page. Specifically, it talked as if the brief mentioned a CSV file, a CIN (company identification number) requirement, and a "100 crore" figure. None of those were in the actual brief. Kartikey caught this, pointed out that the AI was hallucinating requirements, and made the AI go back and re-read the brief as written before doing anything else.

This mattered because building to invented requirements would have produced the wrong deliverable: wrong data format assumptions, and claims on the page that the source data does not support.

## Corrections

After Kartikey caught the invented details, the work was corrected as follows:

- The AI re-read the brief and worked only from what it actually says: the filings data provided, the story the page should tell, and the submission requirements (live page, public GitHub repository, AI chats, and a video).
- Every claim and figure drafted for the page was re-checked against filings.json; anything that came from the AI's imagination rather than the data was removed.
- Unit handling was made explicit: normalised values for charts, original units acknowledged in the text, and the doubtful 2023-24 unit flagged.
- The duplicate 2018-19 and revised 2021-22 records were handled deliberately (one record used, revision preferred) and disclosed on the page.
- The missing 2020-21 year is shown as a gap, and the loan-dated-before-registration inconsistency is called out rather than corrected silently.
- The "Ask AI" section was constrained to answer only from the filings data and to say it will not guess — a direct response to the earlier hallucination.

## Final checks

Before submission, Kartikey and the AI checked:

- The live page loads publicly (GitHub Pages) without signing in.
- The GitHub repository is public and contains the full code, including index.html, filings.json and this ai-chats folder.
- The video link (Google Drive) opens for anyone with the link and shows Kartikey's screen, face and voice explaining the work.
- Every number on the page traces back to filings.json, with unit conversions done consistently.
- Gaps and problems (missing 2020-21, duplicate 2018-19, revised 2021-22, untrustworthy 2023-24 unit, loan date before registration) are visible on the page, not hidden.
- The "Ask AI" section refuses to answer beyond the data instead of guessing.

## How Kartikey verified figures

Kartikey checked every figure against filings.json himself. That means: for each number shown on the page, he opened the source data, found the corresponding record and field, confirmed the value and its unit, and confirmed any conversion (rupees/lakh/crore) was applied correctly before the number was charted or quoted. Where the AI's draft disagreed with the source — or where the source itself was inconsistent, as with the 2023-24 unit and the loan date — Kartikey's reading of the data won, and the page was changed to match or to flag the uncertainty. He did not accept AI-generated numbers on trust at any point.

## Summary of roles

- Kartikey: set the task and the honesty rules, caught the AI inventing brief details, verified every figure against filings.json himself, made the final calls on how data problems are presented, recorded the video, and submitted the work.
- Muse AI: wrote most of the code for index.html, helped analyse filings.json, drafted plain-language explanations, and built the data-bound "Ask AI" section — under Kartikey's checking throughout.

Again: Muse does not provide a public share link or a Markdown chat export for this conversation, so this summary is the honest record of how AI was used, in place of a fabricated transcript.
