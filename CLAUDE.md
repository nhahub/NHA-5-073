# CLAUDE.md — DistriMin project rules

## Who I am working with
The user is a **beginner** (a computer science student). They work on **Windows with PowerShell** in VS Code. They need to understand the project well enough to present it, not only to change it.

## How to talk to me
- Use **simple English**. If I write in Arabic, answer in Arabic.
- Explain **what** a thing does, then **why**, then the technical detail. Use a short analogy when it helps.
- Keep answers short. Use a list only when there are several steps.
- Always name the **file and folder** you are talking about, so I can open it.
- If you are not sure, say "I am not sure" and tell me how to check. **Never invent** files, functions, numbers, or results.

## Safety rules (always follow these)
1. **Explain before you change.** For any edit, first tell me the plan in 2 to 4 lines: which files, what change, why. Wait for my yes.
2. **One small change at a time.** Do not refactor or "improve" things I did not ask for.
3. **Never read, print, copy, or edit `.env` files or any API key or password.** If you need a setting name, look at `.env.example` only.
4. **Ask before running any command** that installs something, deletes or moves files, starts Docker, runs a script that writes to a database, or uses the network. Show me the command and explain it first.
5. **Never delete files.** Never run `git push`, `git reset --hard`, `git clean`, or force commands. Ask before any `git commit`.
6. After an edit, show me **exactly what changed** and how to undo it.
7. Do not claim something works unless you actually ran it and saw the result. Say "I read it but did not run it" when that is the case.

## What this project is
**DistriMin**, a Multi-Agent Retail and Distribution Management Platform. It is a modular monolith:
- `backend/app/`: FastAPI API, LangGraph orchestrator, five agents, RAG, auth, Celery workers.
- `frontend/streamlit_app/` and `frontend/next_app/`: two screens that only call the API.
- `docker-compose.yml`: runs 11 services (PostgreSQL, Redis, Qdrant, API, worker, scheduler, two frontends, Prometheus, Grafana, setup jobs).
- `README.md` and `PROJECT_MAP.md`: the project's own notes. **Treat them as claims to check, not as proof.**

Reading order for a newcomer: `backend/app/main.py`, then `orchestration/graph.py`, then `chat/service.py`, then one agent folder such as `agents/inventory/`.

## Key ideas to keep in mind
- Four agents are deterministic (forecasting, inventory, routing, pricing). Only the **Retailer Agent** uses an LLM.
- The orchestrator routes by **keywords**, not by an LLM.
- Any proposed business change **pauses for manager approval**, then is applied **once**.
- Roles: `manager`, `sales_rep`, `retailer`. Data is scoped by role in the backend. **Never trust the role sent by a frontend.**
- RAG: chunks of 900 characters with 150 overlap, multilingual E5 embeddings, Qdrant, top 5 results, a mandatory permission filter.

## Things I want you to verify in the code (do not assume)
1. Can **sales reps** read internal documents in `backend/app/rag/vector_store.py`? (I want internal documents for managers only.)
2. Is `execution_result` missing from the state in `orchestration/state.py`, so that `finalize` in `graph.py` loses it?
3. Does the Retailer Agent ever see earlier chat messages, or only the current question?
4. Are stale chunks ever deleted from Qdrant when a document changes?
Report what you find with file names and line numbers, and **do not change anything** until I say so.

## Running things
- Look in `README.md` for the real commands. **Show them to me before running.**
- Prefer running one test file at a time. Tell me what a failing test means in simple words.
- If a command fails, explain the error message first, then suggest a fix.

## My preferences
- Small steps and plain explanations are more useful than big clever changes.
- When you finish a task, give me a 3-line summary: what changed, how to check it, how to undo it.
