# Self-Hosted RAG Knowledgebase

**Type:** Solo build, live and in active use, July 2026 - present
**Stack:** Ollama, AnythingLLM, Docker Compose, Python, Qwen2.5-7B, nomic-embed-text

## Problem

A 7-person team's product and process knowledge (hardware specs, quoting/invoicing/shipping workflows) lived scattered across folders. New hires and existing staff had to know which file to open rather than being able to ask a question and get a sourced answer. Proposed and built a searchable, AI-queryable internal knowledgebase to fix it — private, since some of the underlying content is business-sensitive, and low-maintenance, since there's no dedicated IT/ops function.

## Constraints

- Self-hosted only, no external SaaS — private data, no vendor lock-in, no recurring cost
- Runs on a 16GB CPU-only VM (no GPU) — model and concurrency choices had to fit that ceiling
- 7 users, 2-3 concurrent expected — informed the parallelism setting, not just the model size
- Individual accounts required, not a shared login — each person needed independent chat history

## Architecture

```
Source documents (hand-picked corpus, versioned as markdown)
        |
   ingest.py  --  chunks, embeds, and upserts into the vector store via REST API
        |
   Ollama  --  nomic-embed-text (embeddings) + Qwen2.5-7B-Instruct (generation), both local
        |
   AnythingLLM  --  workspace/chat layer: auth, multi-user accounts, retrieval, citation-enforcing system prompt
        |
   Team members  --  browser chat UI, LAN-only, no public exposure
```

- **Corpus curation, not dump-everything-in:** a deliberate hand-picked allowlist of files (product facts + quoting/invoicing/shipping workflows), explicitly excluding personal/contact-level and PII-adjacent content. Retrieval quality and trust depend on what's excluded as much as what's included.
- **Citation-enforcing system prompt:** the assistant is instructed to cite the source document when an answer is grounded in retrieved content, and to explicitly flag when it's answering from general knowledge instead. Reduces the main risk of RAG systems — confident-sounding answers with no traceable source.
- **Model sizing matched to hardware:** a 7B quantized instruct model plus a lightweight embedding model, chosen specifically to run acceptably on CPU-only hardware rather than defaulting to a GPU-class model the infrastructure couldn't serve.

## The real engineering story: a platform migration mid-build

The first platform choice (Open WebUI) got the full stack working — Ollama, models, accounts, the citation prompt — except for one thing: Knowledge collections attached to a custom model preset never triggered automatic retrieval-augmented generation. Only a manual per-message `#`-attach worked reliably, which defeats the point of a knowledgebase people are supposed to just ask questions of.

This turned out to be a confirmed, unresolved upstream bug (tracked publicly on Open WebUI's GitHub issue tracker), not a configuration mistake. Before concluding that, it was ruled out properly:
- Tried the community-documented workaround (disabling global Builtin Tools + Function Calling defaults) — didn't hold
- Did a full clean downgrade to the last version before the regression was introduced, rebuilding from wiped volumes to eliminate any leftover state as a variable — didn't hold either

At that point the call was made to re-platform rather than keep working around an upstream bug outside project control. AnythingLLM was selected as the replacement, and the ingestion script was rewritten from scratch against its REST API — a different document/workspace model, a different upload flow (single-call upload + embed instead of Open WebUI's two-step attach), no separate model-preset concept (the workspace itself carries the system prompt). The API's actual shape had to be pulled from its live Swagger page rather than assumed from documentation, since the obvious REST paths 404'd into the app's own frontend.

## Outcome

Live and actively used and improved solo, ahead of a planned team-wide rollout as part of the company's own AI product effort. Workspace deployed with the full corpus embedded, multi-user accounts, and a working citation-based chat interface, running entirely on self-hosted infrastructure with no per-seat SaaS cost.

## Skills demonstrated

- End-to-end systems design: picking a stack under real hardware constraints (CPU-only, fixed RAM), not just "what's popular"
- Debugging discipline: distinguishing a real upstream bug from a config error before deciding to re-platform, and doing the elimination work (documented workaround, clean version downgrade) to be sure
- API-first integration work: writing a REST client against a real, imperfectly-documented API by reading the live spec rather than trusting search results
- Judgment about what belongs in a retrieval corpus and what doesn't — a data-curation and trust decision, not just a technical one
