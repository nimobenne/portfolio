# Portfolio

Write-ups of systems I built on the job in technical sales at an edge-computing hardware company. I built each one alone, with real limits: fixed hardware, no budget and no team.

Each write-up covers the problem, what I built, what went wrong and how I fixed it, and where it stands now. Product names and internal details are left out.

| Project | What it is |
|---|---|
| [Lead Automation Pipeline](./lead-automation-pipeline) | Researches B2B leads, checks the fit and drafts outreach in the contact's language. A person approves every send. |
| [Self-Hosted RAG Knowledgebase](./kb-rag-knowledgebase) | A private knowledge base that answers questions with sources, on a machine with no GPU. |
| [Technical Documentation System](./technical-documentation-system) | A print-ready, on-brand template for hardware service guides. |
| [Satellite Cybersecurity Testbed](./satellite-cybersecurity-testbed) | Whitepaper: an AI-run satellite cybersecurity lab on one box, using real NASA flight software. One AI attacks, sensors detect, a second AI reports. Demoed live at BEST Defence 2026. |

Code for these stays private because it was built for an employer. This repo holds the write-ups only.

## AI projects with public code

I built these on my own time. Each README has the test results, the limits and what broke.

| Project | What it is | Key result |
|---|---|---|
| [WidgetAI](https://github.com/nimobenne/widgetai) | A site assistant that answers only from the site's own pages. [Live demo](https://chat-bot-widget-two.vercel.app/docs-demo) | Passed 48 of 55 test questions with vector search and 31 with keyword search. |
| [Lead Agent](https://github.com/nimobenne/lead-agent) | An agent that decides if a company is a good fit, quotes its evidence and drafts a message for a person to approve. | Got all 30 invented companies right. Keyword rules got 14. The pages were short and easy. |
| [Clip Finder](https://github.com/nimobenne/clip-finder) | Finds the best moments in a long video and makes captioned vertical clips. | In a blind test I would have posted 6 of its 10 picks and 2 of 10 random clips. The test is too small to prove it works. |
