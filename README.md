# Salar Waleed Ahmad

AI Engineer building LLM pipelines, evals, LLM-as-a-judge and agent systems.

I design, build and run LLM pipelines and agent systems with AI coding agents (Claude Code). At an EdTech company (client engagement, 2024 to now) I own the specifications, the live runs and every push on an LLM question-generation pipeline: one model writes each item to a written specification, models from other vendors judge it, and quality gates check each stage before the next.

## Client work (private)

- Built a cross-vendor LLM-as-a-judge layer (integrity and blind difficulty checks), with versioned prompts and judge models from a different vendor than the generator.
- Built quality gates so that no stage runs until the one before passes its set checks, with an independent recount that verifies the run reports.
- Built a macOS sandbox that confines AI-written programs to approved paths, with a built-in test that confirms the limits hold.
- Ran a pre-registered A/B experiment (bootstrap statistics) and accepted an inconclusive result when a judge-reliability check set in advance failed.

## Featured projects

**[aoe2-replay-coach](https://github.com/salarwaleed/aoe2-replay-coach) (Teletron, Jun to Jul 2026)**: a game-replay coaching Discord bot for Age of Empires II.

[![CI](https://github.com/salarwaleed/aoe2-replay-coach/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/salarwaleed/aoe2-replay-coach/actions/workflows/ci.yml)

- Built a two-tier LLM pipeline: local Ollama for overnight processing and Gemini for interactive questions, grounded in match data stored in ChromaDB.
- Wrote a parser for a replay format that the standard mgz library reader fails on.
- Captured and transcribed encrypted Discord voice-channel audio (330 of 333 frames decrypted cleanly in testing).
- Measured how much unit production could be attributed to a player across the full replay corpus, and reported the lower true figure: about 9%, not the early 18 to 22% estimate.
- Containerised with Docker, with a deployment guide for a free cloud VM and a pytest suite in CI.

**Multi-agent engineering team** (private tooling, in daily use since Jul 2026)

- Built a team of AI specialist agents, each with a written role contract, a tool list and a journal; a coordinating agent hands each task to the matching specialist.
- Built a runner for AI agents on the Claude Agent SDK: read-only by default, limited to one working folder, with per-run and total spend caps and a log line for every run.
- Built a safety lock, enforced by scripted checks rather than permission prompts, that blocks agents from editing their own settings and safety scripts.

**Invoice hybrid-RAG assistant** (built Jul 2026; repo private for now)

- Extraction with PyMuPDF for text PDFs and Gemini vision for scans, to schema-guided JSON.
- Hybrid retrieval (ChromaDB dense search plus BM25, combined with reciprocal rank fusion) behind a FastAPI chat backend with SQLite memory, query rewriting and streaming.
- Evals harness (precision and recall, RAGAS, LLM-as-a-judge task success); Slack and Gmail connected through an MCP server.

## Stack

- **LLMs and agents:** Claude Code, Claude Agent SDK, multi-agent orchestration, MCP, Anthropic Claude and Google Gemini APIs, Ollama, structured JSON outputs
- **RAG and retrieval:** ChromaDB, hybrid search (BM25, reciprocal rank fusion), query rewriting, document extraction (PyMuPDF, Gemini vision)
- **Evaluation:** LLM-as-a-judge (cross-vendor), evals (precision and recall, RAGAS), synthetic data generation, quality gates, pre-registered A/B experiments, bootstrap statistics
- **Safety and reliability:** guardrails (tool-permission hooks), sandboxing AI-written code, spend caps and run logs
- **Engineering:** Python, FastAPI, SQLite, Docker, pytest and CI

## Now building

**LLM judge calibration kit**: a reproducible judge-reliability experiment. How far do LLM judges agree with a human on a pass/fail faithfulness rubric? Blind human labels, then Cohen's kappa, position-swap and test-retest checks. No results yet.

## Contact

[LinkedIn](https://www.linkedin.com/in/salar-waleed-67288433) · salarwaleed@hotmail.com
