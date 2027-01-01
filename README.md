# Report Checker

**So that you do not have to embarrass yourself in a last-minute meeting.** Check any kind of report before you present it: PDF, Word or PowerPoint.

**[Open it: reportchecker.web.app](https://reportchecker.web.app)**

Free, with no sign-in. Press **Try an example** to see it on a made-up report.

![A short look at the app](pictures/demo.gif)

[Download the full video](https://github.com/JiyaBalyan/report-checker/raw/main/report-checker-demo.mp4) (77 seconds)

The report in the video is made up.

![The first page](pictures/first-page.png)

## The problem

You have worked on the report for weeks. You are ten minutes into presenting it, and someone asks, "Why is this number different on page 9?" It is a small slip, but it is hard to catch on your own. After the tenth reading, your eyes see what you meant to write, not what is on the page. A colleague could check it, but it is late and the meeting is in the morning.

Report Checker is the second pair of eyes you never have time to ask for.

A long report is often written by several people over many days. A number is updated on one page and not on another. The shares in a table add up to 105%. A source copied from an AI answer does not exist. Spelling checkers do not look for any of this, and one such mistake can make a reader doubt the whole report.

## What it checks

**Sources.** It looks up every reference in public lists of papers and books. It says if a source was not found, if its DOI does not exist, or if the year or authors are different. It also finds sources that are cited in the text but missing from the list.

![Sources](pictures/sources.png)

**Percentages and totals.** It works out the sums again: "27 of 60 people (54%)" should be 45%.

![Percentages](pictures/percentages.png)

**Figures.** It finds the same figure written differently in two places.

![Figures](pictures/figures.png)

Each finding shows the page and the exact words. The reader decides: open it in the report, or mark it as fine. The list can be saved as a PDF.

It also works on a phone.

<img src="pictures/phone.png" width="640" alt="Report Checker on a phone">

## Tested

By people, on real reports.

## Decisions behind it

- **The report stays on the device.** It is read inside the browser. Only the text of each reference is sent, to look it up in Crossref, DOI.org, DataCite, Open Library and OpenAlex.
- **"Not found" does not mean "made up".** Company reports, laws and news are often missing from these lists, so the app says to search the web before removing a source.
- **It says when it is not certain.** If one of the public lists does not answer, the app says so instead of "not found".
- **Written rules only.** The same report always gets the same checks, and every finding says why it is there. It finds mistakes that follow a clear rule, not every mistake.

## How it is made

A website written in plain JavaScript, with no server. 125 automatic tests check the rules and the reading of files.

It reads PDF, .docx and .pptx files and pasted text. A PDF only stores where each letter stands, so the app puts the paragraphs, tables, columns and reference lists back together itself. The letters are read with Mozilla's [pdf.js](https://mozilla.github.io/pdf.js/). Scanned PDFs cannot be read, because their pages are pictures.

The code is private. If you are an employer or a teacher, write to jiyabalyan.jb@gmail.com to see it.

## Rights

Copyright 2026 Jiya Balyan. All rights reserved.
