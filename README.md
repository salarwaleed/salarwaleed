# Salar Waleed Ahmad

AI Engineer focused on LLM and agent systems: LLM pipelines, evals, LLM-as-a-judge and agents.

I design, build and run LLM pipelines and agent systems with AI coding agents (Claude Code). At an EdTech company (client engagement, 2024 to now) I own the specifications, the live runs and every push on an LLM question-generation pipeline: one model writes each item to a written specification, models from other vendors judge it, and quality gates check each stage before the next.

## Featured projects

**[aoe2-replay-coach](https://github.com/salarwaleed/aoe2-replay-coach) (Teletron)**: a game-replay coaching Discord bot for Age of Empires II.

[![CI](https://github.com/salarwaleed/aoe2-replay-coach/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/salarwaleed/aoe2-replay-coach/actions/workflows/ci.yml)

- Built a two-tier LLM pipeline: local Ollama for overnight processing and Gemini for live questions, grounded in match data stored in ChromaDB.
- Parsed a replay format that the usual replay-parsing library, mgz, could not read with its standard reader.
- Captured and transcribed Discord voice-channel audio (330 of 333 frames clean in live testing).
- Measured attribution coverage across the full corpus and reported the lower true figure: about 9%, not the early 18 to 22% estimate.
- Containerised with Docker, with a deployment guide for a free cloud VM and a pytest suite in CI.

**Multi-agent engineering team** (private tooling; write-up coming soon)

- Built a team of AI specialist agents, each with a written role contract, a tool list and a journal; a coordinating agent hands each task to the matching specialist.
- Built a runner for AI agents on the Claude Agent SDK: read-only by default, limited to one working folder, with per-run and total spend caps and a log line for every run.
- Built a safety lock that stops agents from editing their own settings and safety scripts, enforced by scripted checks rather than permission prompts.

**Invoice hybrid-RAG assistant** (coming soon)

- Extraction with PyMuPDF for text PDFs and Gemini vision for scans, to schema-guided JSON.
- Hybrid retrieval (ChromaDB dense search plus BM25, combined with reciprocal rank fusion) behind a FastAPI chat backend with SQLite memory, query rewriting and streaming.
- Evals harness (precision and recall, RAGAS, LLM-as-a-judge task success); Slack and Gmail wired in through an MCP server.

**LLM judge calibration kit** (in progress, no results yet)

- A reproducible judge-reliability experiment: how far do LLM judges agree with a human on a pass/fail faithfulness rubric? Blind human labels, then Cohen's kappa, position-swap and test-retest checks.

## Stack

- **LLMs and agents:** Claude Code, Claude Agent SDK, multi-agent orchestration, MCP, Anthropic Claude and Google Gemini APIs, Ollama, structured JSON outputs
- **RAG and retrieval:** ChromaDB, hybrid search (BM25, reciprocal rank fusion), query rewriting, document extraction (PyMuPDF, Gemini vision)
- **Evaluation:** LLM-as-a-judge (cross-vendor), evals (precision and recall, RAGAS), synthetic data generation, quality gates, pre-registered A/B experiments, bootstrap statistics
- **Safety and reliability:** guardrails (tool-permission hooks), sandboxing AI-written code, spend caps and run logs
- **Engineering:** Python, FastAPI, SQLite, Docker, pytest and CI

## Contact

[LinkedIn](https://www.linkedin.com/in/salar-waleed-67288433) · salarwaleed@hotmail.com
