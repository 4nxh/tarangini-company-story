# AI chat log, FileSure project "A company's story"

How I used AI (Doom, my Muse assistant) to build this project on 23 December 2026.
This is a faithful summary of the working conversation, in order. Decisions marked
"Ansh" were mine. Code and analysis marked "Doom" were produced by the AI and
reviewed by me before use.

## 1. Reading the brief first

Ansh: "Open the brief first and show me what they want before we build"

Doom read the project page and summarised: one made-up company's filings,
a single live page telling its story for a non-finance reader in about two
minutes, every claim traceable to a filing, plus a public GitHub repo,
shared AI chats, and a video with screen, face and voice. Deadline
Saturday 26 December, 11:59 pm IST.

Ansh worried about explaining the work in an interview. Doom's plan, which
I accepted: build step by step, I make the real decisions, understand each
part in plain words, and be honest in the video about what AI did and what
I checked.

## 2. Getting and reading the data

Doom downloaded filings.json from the project page. One company,
Tarangini Packaging Private Limited, 19 filing records, 2016 to 2025,
with a note that the company and every figure are made up.

Doom analysed it and showed me the traps before building anything:
revenue Rs 18.4 lakh in 2016-17 to Rs 11.25 crore in 2024-25, a duplicate
filing S1081, no 2020-21 accounts, revised 2021-22 accounts, a loan repaid
before it was registered, a likely mislabelled unit in 2023-24, a director
change in December 2020, and shareholders rising from 2 to 5 with no
explanation in the filings.

Proposed story angle: "A small packaging company that grew about 60 times
in eight years, stumbled in 2019-20, changed leadership, then took off.
But its paperwork has holes you should not ignore."

Ansh: "Yes, that story angle is right, build the page"

## 3. First version of the page

Doom built a single index.html, plain HTML, CSS and JavaScript, no
libraries, deliberately, so I can explain every part. Written story,
revenue bar chart, timeline, five paperwork flags, full numbers table,
and green filing tags that show the source filing when tapped.

Data decisions, all shown on the page itself: convert everything to lakh
rupees, count the duplicate once, use revised 2021-22 figures, read
2023-24 as crores but mark it as a reading, leave 2020-21 as a visible
gap, show loan dates exactly as filed.

## 4. My idea: make it a tool, not just a page

Ansh: "What if we build something like drag and drop or add the json file
to it and it does all the summary and findings and then show what you
have built"

Doom added a drag and drop analyser at the top of the page. Drop
filings.json and plain JavaScript rules clean duplicates, convert units,
and generate the summary and findings in the browser. Nothing is uploaded.
Tested on the real data, it found all ten items: duplicate, revised year,
missing year, mislabelled unit, impossible loan dates, owners 2 to 5,
both director changes, both loss years, and calculated 61x growth live.

Ansh: "Will it analyse everything the same way like this page?"

Doom answered honestly: findings yes, but the written story, chart and
table below were specific to Tarangini, so a different file would update
the findings and contradict the story.

Ansh: "Make the chart and table update from the dropped file too"

Doom made the chart and table rebuild from the dropped file as well, and
labelled the written section "The Tarangini story, written by me", so the
tool and the story can never contradict each other.

## 5. Testing with a second company

Ansh: "Show me an example when a new json is dropped on it how does it work"

Doom created a made-up Example Textiles JSON and ran it through the
analyser. It generated its own summary (Rs 42 lakh to Rs 3.4 crore, about
8x), its own findings, chart and table. Testing also caught a real bug:
shareholders were reading backwards, 4 to 2 instead of 2 to 4, because
annual returns were not sorted by year. Doom fixed it. That test is why
the analyser sorts annual returns before comparing them.

## 6. What is mine and what is AI

Mine: choosing to read the brief before building, approving the story
angle, the drag and drop analyser idea, insisting the chart and table
update from the file, and asking for a second-company test.
AI: data analysis, page code, analyser rules, story draft, this log.
Checked by me: the story angle, the page on my phone, and the example
drop, before anything was published or submitted.
