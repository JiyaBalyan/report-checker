# Report Checker

Checks a Word or PowerPoint report before you send it.

**[Open it: reportchecker.web.app](https://reportchecker.web.app)**

Free, with no sign-in. Press **Try an example** to see it on a made-up report.

![The first page](pictures/first-page.png)

## The problem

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

## Decisions behind it

- **The report stays on the device.** It is read inside the browser. Only the text of each reference is sent, to look it up in Crossref, DOI.org, DataCite, Open Library and OpenAlex.
- **"Not found" does not mean "made up".** Company reports, laws and news are often missing from these lists, so the app says to search the web before removing a source.
- **Written rules only.** The same report always gets the same checks, and every finding says why it is there. It finds mistakes that follow a clear rule, not every mistake.

## How it is made

A website written in plain JavaScript, with no server and no outside libraries. 85 automatic tests check the rules.

It reads .docx and .pptx files and pasted text. It does not read PDFs yet.

The code is private. If you are an employer or a teacher, write to jiyabalyan.jb@gmail.com to see it.

## Rights

Copyright 2026 Jiya Balyan. All rights reserved.
