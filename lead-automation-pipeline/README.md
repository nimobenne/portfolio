# Lead Automation Pipeline

**Status:** Built and used in real outreach. Stopped when the company removed access to the contact-data API in July 2026.

**Stack:** Python, LangGraph, Claude API, Tavily search API, Apollo API, pytest

## The problem

Outreach to companies in several countries meant the same research for every lead. Is the company a fit? Who should we contact? What is their email? What should the first message say, and in which language? Done by hand, that capped us at a few companies a day.

## What I built

A LangGraph pipeline. Each step does one job:

```
Lead from a CSV
  -> research    web search for facts about the company and contact
  -> qualify     rule-based fit check; poor fits stop here
  -> contact     pick language by country and tone by seniority
  -> email       look up a verified email address
  -> write       draft the message in the contact's language
  -> output      save the draft and update the CSV
```

- **Bad fits stop early.** The fit check uses clear rules: company type, size and deal-breakers such as "distributor only". A lead that fails costs no lookup or writing calls.
- **Rules live in config, not code.** Language by country and tone by role are data files. Adding a new market doesn't touch the pipeline.
- **Messages match the reader.** Owners and executives get a question opener. Sales contacts get an observation opener.
- **A person approves every message.** Nothing is sent automatically.

## Testing

18 tests, each with the outside APIs mocked. They check the fit rules, the routing and the step order, and they run without API keys or network access.

## Result

It replaced the manual research and drafting work and led to real replies and booked meetings. The email lookup step stopped working when API access was removed, so the pipeline is not running today.
