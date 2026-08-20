# Lead Automation Pipeline

**Type:** Solo build, shipped and ran in production — Apollo API access was later removed 2026-07-27 (company decision), so it's not running today
**Stack:** Python, LangGraph, Anthropic Claude API, Tavily search API, Apollo API, pytest

## Problem

International B2B outreach (across multiple countries and languages) requires the same repeated research cycle per company: is this company a fit, who's the right contact, what's their verified email, and what should the opening message say — before a single email gets sent. Done manually per lead, this doesn't scale past a handful of companies a day.

## Architecture

A LangGraph state graph, each node a discrete agent with a single responsibility:

```
CSV row (missing email)
    -> research_node    (Tavily web search: company + contact facts)
    -> qualify_node      (rule-based fit check: type, vertical, disqualifying signals)
    -> contact_node       (role-based routing: language by country, tone by seniority)   [qualified only]
    -> apollo_node          (Apollo API verified-email lookup)                            [qualified only]
    -> email_writer_node      (personalized email in the contact's language)              [qualified only]
    -> output/ draft + updated CSV
```

- **Qualification is a real gate, not a formality** — the graph short-circuits unqualified leads before spending an API call on email lookup or writing, keyed off explicit rules (company type, employee-count band, hard disqualifiers like distributor-only or software-only signals) rather than a vague LLM judgment call.
- **Routing logic lives in config, not code** — country-to-language mapping and seniority-to-tone rules (`config/criteria.py`, `config/templates.py`) are data the pipeline reads, so extending to a new market or adjusting a rule doesn't require touching agent logic.
- **Deterministic contact-selection and copy rules** — proof lines rotate per successful contact rather than repeating, and message structure/tone is picked by role (question-opener for owner/C-suite vs. observation-hook for sales/BD contacts) rather than one generic template for everyone.
- **Every external call isolated behind its own agent module** (`agents/research.py`, `agents/apollo.py`, `agents/email_writer.py`) — makes the graph easy to test node-by-node with mocks instead of needing live API calls to verify logic.

## Testing

18 passing tests, every agent mocked — the qualification rules, routing logic, and graph wiring are verified independently of the live search/email APIs, so the test suite runs without API keys or network access and catches logic regressions before they cost an API call.

## Outcome

Ran in production, replacing what was previously a fully manual per-company research and drafting workflow, and produced real results — genuine replies and booked meetings from leads it qualified and drafted outreach for, not just technically-correct output with no business impact. Read a live pipeline CSV, wrote qualified leads' drafts to `output/`, updated status in place. Apollo API access was later removed 2026-07-27 (company decision, unrelated to the pipeline itself), cutting off the `apollo_node` email-lookup step — not running today, but built and proven end to end.

## Skills demonstrated

- Agentic workflow design with LangGraph — modeling a real business process as a directed graph of single-responsibility nodes rather than one monolithic script
- API integration across three separate external services (LLM, web search, contact-data enrichment) composed into one pipeline
- Test design for agentic systems — mocking LLM/API-backed nodes to get fast, deterministic coverage of the actual decision logic
- Config-driven extensibility — separating business rules (which change often) from pipeline structure (which shouldn't)
