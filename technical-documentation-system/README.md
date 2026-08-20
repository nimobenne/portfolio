# Partner-Facing Technical Documentation System

**Type:** Solo build, in production use
**Stack:** HTML/CSS (print-optimized), ffmpeg, headless Chromium (PDF verification)

## Problem

Hardware maintenance and warranty guides for a physical product line existed only as informal notes, if they existed at all. There was no consistent, brand-accurate format for partner-facing documentation, and no repeatable process for turning a hands-on repair procedure into a shippable document.

## What was built

A reusable HTML template system, not a one-off document:

- **A blank starting template** (`_TEMPLATE.html`) carrying the actual brand system — correct fonts, exact brand colors sampled from the logo, A4 print layout via CSS `@page` rules — so every new guide starts from a real, brand-correct base instead of being rebuilt from scratch or drifting from the last one.
- **8 guides shipped in this format**, two (PDU and PSU replacement) built end-to-end from live hands-on hardware work: real photography, procedure verified by physically performing the repair, not written from assumption. The remaining guides are explicitly marked as drafts wherever a step hasn't been physically verified yet — no invented steps presented as confirmed.
- **A documented photo pipeline** — a recurring file-size problem (one guide hit 93MB from unscaled 4K source photos) was traced and fixed with a standard downscale step (`ffmpeg -i in.png -vf scale=1600:-1 -q:v 3 out.jpg`, full-resolution originals kept in a separate archive folder), turned into a documented rule so the same mistake doesn't recur in future guides.
- **A real print-output bug, root-caused, not worked around** — PDF export was clipping content at the margins. Rather than accepting a manual workaround each time, the CSS was diagnosed and fixed by rendering the page standalone through headless Chromium (`--headless --print-to-pdf`) to confirm the fix independent of the browser's interactive print dialog, then confirming the actual dialog setting (Margins: None, not Default) that had been masking the underlying CSS issue.
- **Proven generalization** — the same template was used to convert an unrelated legacy PDF (a hardware spec sheet) into the new format, confirming it works as a general documentation system and not just a repair-guide format.

## Outcome

The gold-standard format for all future partner-facing hardware documentation at the company. The same 16-file guide set also became the seed content for a separate RAG knowledgebase project — one build feeding directly into another.

## Skills demonstrated

- Building reusable systems instead of one-off documents — a template that encodes brand and layout decisions once, applied consistently after
- Root-cause debugging of a real production defect (print margin bug) rather than accepting a manual workaround
- Process discipline: turning a one-time mistake (the 93MB file) into a documented, repeatable fix
- Honest representation of incomplete work — drafts marked as drafts, no fabricated verification steps
