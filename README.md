# Quach Ngoc Huy

**AI Engineer — LLM / Agentic AI / Applied AI** · Hanoi, Vietnam

I build LLM tool-calling agents and the backend around them: tool layers, structured output, retrieval, evaluation, and approval and audit controls. About two years of software engineering, working on AI systems since late 2025.

## Selected work

**SmartWO — AI agent for manufacturing work-order readiness** · team of 4 · 11/2026 – present · *private repository (built on simulated MES data, in development)*
Rules and SQL decide readiness; the LLM only explains; a person approves every state change. My part:
- Agent tool layer (LangChain tools with Pydantic schemas) and the incident-interpretation and shift-handover LLM features.
- Chat endpoint pieces: PostgreSQL checkpointer, per-turn audit, grounding status.
- Most of the FastAPI + PostgreSQL backend: domain rules for readiness and rescheduling, repositories, services, API, Alembic migrations, and the backend tests (shared with teammates).
- Part of the Gate 3 evaluation datasets and runner.

The agent core, prompts and most of the eval work were led by teammates. The code is private, so I can walk through it in an interview rather than link it.

**[Mini Hackathon AI — multi-marketplace order-fee agent](https://github.com/thanhhale288/K5-L3-Day15-Hallucination-AI-Product-Hackathon)** · team of 4 · 11/2026 · public
Agent that explains where an e-commerce seller's money went on each order across three marketplaces. I owned the AI agent: tool contracts, the tool loop, number and rule checks, prompts and model wiring. On the team's own 30-case benchmark the pass rate went from 21/30 to 30/30 after I fixed a prompt that wrongly refused valid orders (details in the repo's `eval/report.md`).

**[Problem-AI-KCN](https://github.com/Zellsed/Problem-AI-KCN)** · personal · small
Local retrieval over industrial documents: BM25 + semantic search fused with Reciprocal Rank Fusion.

**[Python-document-api](https://github.com/Zellsed/Python-document-api)** · personal · learning project
FastAPI, PostgreSQL, Redis cache and pytest fixtures.

## Technical focus

- **AI:** tool-calling agents (LangChain, LangGraph), structured output (Pydantic), retrieval and RAG (BM25, embeddings, RRF), agent evaluation, guardrails and human-in-the-loop approval.
- **Backend:** Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, pytest, Docker.
- **Frontend:** React (supporting only).

## Background

- **Vyansoft** — AI/LLM engineer, 10/2025 – 08/2026: image-recognition LLM workflow, a RAG pipeline on pgvector, and semantic/hybrid search. Employer code, not public.
- **Nexrise Solutions** — backend developer, 05/2024 – 10/2025 (NestJS, PostgreSQL).
- Older repositories here (2024–2025) are NestJS and Web3 projects from before I moved to AI. Course labs from the AITC programme are not listed.
