# Tarangini Packaging, a company's story

A single web page that tells the story of Tarangini Packaging Private Limited
using only the 19 filing records provided for the FileSure AI Builder project.
The company and every figure are made up, as the data file itself notes.

## What the page does

- Tells the growth story in plain language for a non-finance reader:
  Rs 18.4 lakh revenue and a loss in 2016-17, to Rs 11.25 crore revenue
  and over Rs 1 crore profit in 2024-25.
- Shows revenue by year as a simple bar chart drawn with plain JavaScript.
- Traces every claim to a filing ID. Tap any green tag, or any chart bar,
  to see the source filing.
- Includes a drag and drop analyser at the top. Drop filings.json and
  plain JavaScript rules clean duplicates, convert units, spot missing
  and revised years, impossible loan dates, mislabelled units, owner
  and director changes, and loss years, then generate the summary and
  findings live in the browser. Nothing is uploaded.
- Flags five paperwork problems instead of hiding them: a loan repaid
  before it was registered, a missing accounts year (2020-21), a likely
  mislabelled unit in 2023-24, a duplicate filing and a revised year,
  and new shareholders with no recorded share transfer.

## Data decisions

- All money converted to lakh rupees for comparison, because the filings
  mix rupees, lakhs and crores.
- Filing S1081 appears twice with identical figures; counted once.
- 2021-22 uses the revised filing S1171, not the original S1166.
- 2023-24 is plotted as 8.91 crore. The filing says lakhs, which would
  mean a 99 percent collapse and instant recovery. The page marks this
  clearly as a reading, not a filed fact.
- 2020-21 is shown as a visible gap. No accounts exist for that year
  in the provided set, so nothing is interpolated.
- Loan dates are shown exactly as filed, even though repayment
  (30 June 2019, S1190) predates registration (20 Jan 2020, S1102).

## Files

- `index.html` the whole page, HTML, CSS and JavaScript in one file,
  no build step and no libraries.
- `filings.json` the source data exactly as provided.
- `example-textiles.json` a second made-up company used to test that
  the analyser works on a file it has never seen. Drop it on the page
  and the summary, findings, chart and table rebuild for that company.
- `ai-chats/chat-log.md` how AI was used to build this, in order,
  with my decisions and the AI's work marked separately.

## Run it

Open `index.html` in a browser, or serve the folder with any static host.

Built by Ansh Dubey.
