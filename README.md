# Portfolio

Solo technical writeups of systems I designed and built while working as a technical sales specialist at a portable edge-computing hardware company. I'm not a formally trained engineer — these were built out of necessity, learned hands-on, under real constraints (hardware limits, no team, no budget, ambiguous scope).

Each folder is a standalone writeup: problem, architecture, real decisions made (including the ones that didn't work out and had to change), outcome, and what it demonstrates.

## Projects

| Project | What it is |
|---|---|
| [`satellite-cybersecurity-testbed/`](./satellite-cybersecurity-testbed) | Turning a portable edge server into an open-source satellite cybersecurity testbed (flatsat) — NASA's cFS, host-based intrusion detection, a real detected attack against the satellite command bus |
| [`kb-rag-knowledgebase/`](./kb-rag-knowledgebase) | Self-hosted RAG knowledgebase (Ollama + AnythingLLM), CPU-only hardware, includes a real platform-migration story after hitting an unresolved upstream bug |
| [`lead-automation-pipeline/`](./lead-automation-pipeline) | LangGraph agent pipeline automating B2B lead research, qualification, and personalized outreach drafting — 18 passing tests, ran in production |
| [`technical-documentation-system/`](./technical-documentation-system) | Reusable, print-ready HTML documentation template system, shipped across 8 real hardware guides |

## Why these

Each one required picking a stack under a real constraint (hardware ceiling, no budget, solo/no team), hitting a real problem mid-build, and making a documented decision about it rather than a quiet workaround. None of these are tutorials or greenfield toy projects — they replaced a real manual process or shipped to real users.
