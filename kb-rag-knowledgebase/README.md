# Self-Hosted RAG Knowledgebase

**Status:** Running on a self-hosted VM.

**Stack:** Ollama, Open WebUI, Docker Compose, Python, Qwen2.5 7B

## The problem

Product facts and internal workflows (quoting, invoicing, shipping) were spread across many folders. To get an answer you had to know which file to open. The goal was to ask a question and get an answer that names its source.

## Limits

- **Self-hosted only.** Some content is business-sensitive, so no cloud AI service.
- **No GPU.** It runs on a CPU-only virtual machine with 16 GB of RAM, so the model had to be small.
- **Personal accounts.** Each person needs their own login and chat history.

## How it works

```
Approved source files (markdown)
  -> ingest.py     uploads files, skips any that haven't changed
  -> Open WebUI    stores the collection, handles logins and chat
  -> Ollama        runs the language model locally
  -> Users         ask questions in the browser, on the office network only
```

- **I chose what goes in.** Only approved files are added. Drafts, unchecked manuals and anything with personal or contact data stay out. Answers can only be as good as the files behind them.
- **Answers cite their source.** The system prompt tells the model to name the file it used, and to say so when it is answering from general knowledge instead.
- **Daily refresh.** A nightly job re-uploads only the files that changed.

## What went wrong

**A bug in the first tool.** Open WebUI would not search the knowledge collection automatically. It only worked when you attached files by hand to each message. I tried the documented workaround and a clean downgrade, and neither worked. It turned out to be a known open bug. I moved to AnythingLLM and rewrote the upload script for its API. Once Open WebUI fixed the bug, I moved back to it on a fresh VM, because it fit the setup better.

**A setting that silently breaks search.** Open WebUI ignores a knowledge link if one field is missing. Search looks set up but never returns anything. The upload script now always writes that field.

**A renamed volume looked like data loss.** Docker Compose names storage volumes after the config entry. When one name changed, Docker started a new empty install with no warning. The old data was still there, just not attached. The setup notes now say to check existing volumes before renaming anything.

## Result

A private search assistant that answers from approved company documents, cites its sources and costs nothing per user.
