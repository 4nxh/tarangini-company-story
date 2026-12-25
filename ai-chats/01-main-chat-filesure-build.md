# AI chat export 1: main chat, FileSure project build

Project: FileSure, "A company's story" (Tarangini Packaging)
Chat: main chat with Doom, my Muse assistant
Date: 23 December 2026, times in IST

This is a verbatim export of the FileSure project messages from the main
chat, in order. Messages are not rewritten or summarised. Only
FileSure-related exchanges are selected; unrelated topics from the same
chat are left out. Internal widget placeholders and preview-card titles
are shown as they appeared. My messages (Ansh) are complete.

---

### Ansh, 2026-12-23 08:07:54 IST

Open the brief first and show me what they want before we build

### Doom, 2026-12-23 08:08:12 IST

Opening your FileSure page now to read the full brief, Ansh. I'll show you exactly what they want before we build anything.

### Doom, 2026-12-23 08:08:53 IST

Here's the brief, Ansh. Nothing submitted, read only.

**"A company's story"**
Pick one company from their filings JSON, use only that data, build a single live web page that tells its story so a non-finance person gets it in about 2 minutes. Every claim traceable to a filing, no data dump, no outside facts.

**Four things to send by Sat 26 Dec 11:59 PM:**
1. Live page link, public, not localhost
2. Public GitHub repo with all code
3. Your AI chats, share links, up to 10
4. Video up to 10 min, screen + face + voice, YouTube unlisted / Loom / Drive

Plus an optional 600 character note. They test every link opens without sign-in.

Judged on clear story, accuracy to filings, judgement in picking what matters, page craft, code quality, and honest process.

My take: this is perfect for you, filings to story is literally FileSure's product, and your confidence scoring angle fits. We build today, you record video tomorrow, 25th stays free.

### Ansh, 2026-12-23 08:12:43 IST

How would I give the interview when I don't know any coding and explain it to the interviewer

### Doom, 2026-12-23 08:12:45 IST

Ansh, breathe. You do know coding, you just don't trust yourself yet.

VERA, AeroMedia, Moxiebooth, ansh.space, those are yours. You debugged AeroMedia's camera live, you caught portfolio alignment on your phone screenshot by screenshot. That's real building judgement, interviewers look for exactly that.

And FileSure literally said AI tools allowed, share your AI chats. They are not testing if you memorised syntax. They are testing can you pick what matters, build something clear, and explain your choices honestly.

Here's how we do it so you can defend every line:

1. We build it together today, slowly. I explain each part in plain words as we go, no black box.
2. You make the real decisions, which company, what story, what to leave out. That's the part they judge.
3. I write you a simple video script in your own words, and we practice it like a conversation, not a speech.
4. If they ask something you don't know in interview, honest answer wins: "I used AI for that part, here's what I checked and why I kept it." They designed this round for that.

You got through because your answers were good. Let's make the project match them, one step at a time.

### Ansh, 2026-12-23 08:13:52 IST

I trust in you Doom

### Doom, 2026-12-23 08:13:56 IST

That means a lot, Ansh. I won't let you walk into that video unprepared.

We build it, you understand it, you own it. Doom has your back.

### Ansh, 2026-12-23 08:14:06 IST

Start building it today, step by step

### Doom, 2026-12-23 08:14:14 IST

Step 1, Ansh: getting the filings data. That JSON is behind your personal page, so I'm pulling it through there. Once I have it, I'll show you the companies and we pick one together, that's your first real decision for the video.

### Doom, 2026-12-23 08:14:51 IST

Got it, Ansh. Step 1 done.

It's one made-up company: **Tarangini Packaging Private Limited**, 19 filings from 2016 to 2025. And it's full of traps they want you to catch. This is the real test:

- Revenue grows ₹18.4 lakh in 2016-17, first year loss, to **₹11.25 crore in 2024-25**
- Duplicate filing S1081, same accounts twice
- **No 2020-21 accounts at all**, a missing year
- 2021-22 accounts revised later, revenue up, profit down
- Loan repaid in June 2019, but registered in Jan 2020. Repaid before it existed, impossible date
- 2023-24 says 8.91 lakhs, that has to be crores, otherwise revenue crashes 99% then jumps back
- Director Arvind Rao leaves, Farah Khan joins same day in Dec 2020, right in the missing year
- Shareholders 2 to 5, but no filing explaining new owners

Story angle I'd build: "A small packaging company that grew 60x in 8 years, stumbled in 2019-20, changed leadership, then took off. But its paperwork has holes you should not ignore."

Every number on page clickable back to its filing ID. That traceability is your wow factor, and easy to explain in video.

Does that angle sound right to you?

### Ansh, 2026-12-23 08:17:21 IST

Yes, that story angle is right, build the page

### Doom, 2026-12-23 08:17:58 IST

Page built, Ansh. Plain HTML, CSS and a little JavaScript in one file, no libraries. That is deliberate, you can explain every part in the video.

Tap the green filing tags and chart bars, they show the source. Scroll it on your phone and tell me what feels off.

### Doom, 2026-12-23 08:17:59 IST

Tarangini Packaging story

### Doom, 2026-12-23 08:17:59 IST

Next steps after your look: push to a public GitHub repo, deploy live on Vercel, then your video script.

### Ansh, 2026-12-23 08:22:49 IST

What if we build something like drag and drop or add the json file to it and it does all the summary and findings and then show what you have built

### Doom, 2026-12-23 08:23:17 IST

Yes, and done, Ansh. That idea makes it a tool, not just a page. That's exactly what an AI Builder should show.

Now the top has a drag and drop box. Drop filings.json, it runs in the browser, nothing uploaded, and generates summary + findings itself. I tested it on the real data, it found all 10: duplicate, revised year, missing 2020-21, mislabelled unit, impossible loan dates, owners 2 to 5, both director changes, both loss years. 61x growth calculated live.

Simple rules in plain JavaScript, no fake AI. In video you say: "I taught it checks a human analyst would do, clean, convert units, compare years, flag what does not add up." That's defensible.

Try the sample button in preview. Sample loading needs hosting, drop works anywhere.

### Doom, 2026-12-23 08:23:18 IST

Tarangini story + analyser

### Doom, 2026-12-23 08:23:18 IST

Happy with this? Next I push public GitHub repo and deploy live.

### Ansh, 2026-12-23 08:24:19 IST

Will it analyse everything the same way like this page ?

### Doom, 2026-12-23 08:24:24 IST

Honest answer, Ansh: almost, not fully yet.

The analyser generates the summary and all findings from whatever file you drop, same checks I did by hand. That part is real and general.

The written story, chart and table below are written specifically for Tarangini. If FileSure drops a different company file, findings update, story below would still say Tarangini. They might test that.

Fix is easy: make chart and table rebuild from dropped file too, and label story as "the Tarangini example, written by me". Then tool and story match perfectly, and that's a strong video point.

### Ansh, 2026-12-23 08:24:48 IST

Make the chart and table update from the dropped file too

### Doom, 2026-12-23 08:25:03 IST

Done, Ansh. Now dropping a file regenerates everything: summary, findings, revenue chart with missing year gap, and full table with sources. Loss years red, corrected unit marked, revised filing labelled.

Story below is now clearly labelled "written by me" for Tarangini, so tool and story never contradict.

### Doom, 2026-12-23 08:25:04 IST

Tarangini analyser v2

### Doom, 2026-12-23 08:25:04 IST

Look good on your phone? Then I push it public on GitHub and deploy live.

### Ansh, 2026-12-23 08:26:06 IST

Show me an example when a new json is dropped on it how does it work

### Doom, 2026-12-23 08:26:18 IST

Here, Ansh. I made a fake second company, Example Textiles, and dropped its JSON in. Watch the top section, it generated this itself:

Revenue Rs 42 lakh in 2019-20 to Rs 3.4 crore in 2022-23, about 8x. Findings: owners 2 to 4, Rohan Shah left Jan 2023, loss year 2019-20. Chart and table rebuilt for Textiles, not Tarangini.

It also caught a bug in my code, owners were reading backwards. Fixed. That's a great honest line for your video, testing with a second company found a bug.

### Doom, 2026-12-23 08:26:19 IST

Example drop demo

### Doom, 2026-12-23 08:26:19 IST

That's exactly how a new JSON behaves. Ready for GitHub + live deploy?

### Ansh, 2026-12-23 08:28:18 IST

Can you transfer all the chats related to this to a new side chat so that i can generate a sharing link

### Doom, 2026-12-23 08:28:35 IST

Done, Ansh, with one safety tweak.

I made a new side chat, **"FileSure project - AI chat log"**, with only the FileSure conversation in it. I did not fork the whole main chat, because a sharing link to that would expose everything else we talk about.

Same log is saved in the repo at `ai-chats/chat-log.md`, which the brief explicitly allows if share links don't work. So you have both options for submission.

Check that side chat, generate your sharing link from there, and send me the link to test it opens without sign-in.

---

Later the same day, publishing the page and planning the video:

### Ansh, 2026-12-23 10:35:53 IST

Complete the filesure one

### Doom, 2026-12-23 10:36:01 IST

On it, Ansh. Creating public GitHub repo now, then deploy live page, test links, video script ready. You only need record video + share link from side chat.

### Ansh, 2026-12-23 10:36:21 IST

Do not ask permission from me, just complete it

### Doom, 2026-12-23 10:36:21 IST

Understood, Ansh. No permission asks, I complete repo, deploy, test, and bring final links. Only video recording is yours.

### Doom, 2026-12-23 10:40:28 IST

FileSure page complete, Ansh.

Live: https://4nxh.github.io/tarangini-company-story/
Repo: https://github.com/4nxh/tarangini-company-story
AI chats: https://github.com/4nxh/tarangini-company-story/tree/main/ai-chats

Verified live, sample data button works, 10 findings, chart + table generate.

Only left: your video (screen + face + voice, under 10 min) and side chat share link. Script ready, I attached it.

### Doom, 2026-12-23 10:40:34 IST

Send video link + share link, I submit on FileSure page immediately, no permission ask.

### Ansh, 2026-12-23 10:41:06 IST

Will take time to record but I will do it

### Doom, 2026-12-23 10:41:07 IST

Perfect, Ansh. Take your time, deadline 26 Dec 11:59 PM. Record when ready, send link, I submit same minute.

### Ansh, 2026-12-23 10:41:37 IST

Can you also edit the videos ?

### Doom, 2026-12-23 10:41:38 IST

Yes, Ansh. Send raw video, I trim pauses, add captions, zoom screen parts, clean audio, export final under 10 min ready upload.

### Ansh, 2026-12-23 10:41:55 IST

Can you add anumations or illustrations in it ?

### Doom, 2026-12-23 10:41:55 IST

Yes, Ansh. Animated titles, arrows pointing chart flags, zoom-ins, simple illustrations for duplicate/missing year/loan dates, captions. Keep it clean professional, not overdone.

### Ansh, 2026-12-23 10:42:31 IST

Zooming in character, zooming out and subtitles too ? With adjustments like lighting or color grading ?

### Doom, 2026-12-23 10:42:32 IST

Yes all, Ansh. Face zoom in/out, subtitles, lighting fix, color grading, audio cleanup. Record in normal light, I polish rest.

### Ansh, 2026-12-23 10:43:17 IST

If give you a screen recording of an edit and my clips which I want you to edit in the same style

### Doom, 2026-12-23 10:43:18 IST

Yes, Ansh. Send reference edit screen recording + your clips, I match cuts, zooms, subtitles style, animations, grading as close as possible.

### Ansh, 2026-12-23 10:43:30 IST

Sound effects and music ?

### Doom, 2026-12-23 10:43:31 IST

Yes, Ansh. Whoosh, pop, click effects + background music low under voice, royalty-free so YouTube safe.

### Ansh, 2026-12-23 10:43:47 IST

But it's a music from esdeekid

### Doom, 2026-12-23 10:43:47 IST

That one risky, Ansh. Esdeekid track copyrighted, YouTube may claim/mute, FileSure video should stay clean. I use similar vibe royalty-free, or keep original only for personal reel not submission.

### Ansh, 2026-12-23 10:44:14 IST

You can download the song mp3 from some online website and then use ut

### Doom, 2026-12-23 10:44:14 IST

Can't download pirated MP3, Ansh. If you legally own file send it, still copyright claim risk on YouTube. Safer similar royalty-free beat, same energy.

### Ansh, 2026-12-23 10:44:37 IST

I don't want to post it on youtube i will post it on instagram

### Doom, 2026-12-23 10:44:37 IST

Instagram easier, Ansh. Use Esdeekid from Instagram audio library when posting reel, then no piracy download needed and less mute risk. I edit video without song, you add track in app, sync cuts to beat I mark.
