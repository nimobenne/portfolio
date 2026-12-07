# Technical Documentation System

**Status:** The standard format for the company's hardware service guides.

**Stack:** HTML and CSS (print layout), ffmpeg, headless Chromium

## The problem

Hardware maintenance and warranty steps lived in informal notes, or nowhere. There was no standard format for guides partners could use.

## What I built

A reusable HTML template, not a one-off document.

- **One starting file.** The template carries the brand fonts, colours taken from the logo and an A4 print layout. Every new guide starts from it, so guides look the same.
- **Tested on real hardware.** I wrote the first guides while doing the repairs myself, with my own photos. A step I haven't done on real hardware stays marked as a draft.
- **It works for more than guides.** I converted an old spec-sheet PDF into the same format to check the template works for other documents.

## Problems I fixed

- **Huge files.** One guide grew to 93 MB because of full-size 4K photos. Every photo now gets shrunk first (`ffmpeg -i in.png -vf scale=1600:-1 -q:v 3 out.jpg`), and the originals are kept in a separate folder.
- **Cut-off PDFs.** Printing to PDF cut off content at the edges. I printed the page with headless Chromium to test the CSS outside the browser's print window. That showed a real CSS fault, plus one print setting (Margins: None) that had been hiding it.

## Result

The template is now used for every new hardware service guide. The finished guides also feed the [knowledge base](../kb-rag-knowledgebase) as source documents.
