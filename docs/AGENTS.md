# Phase 1 Workspace Guide

## Purpose

`docs/` is the reference set for the current repository state.
This phase delivers a document-grounded chatbot implemented with `Python + LangChain + FAISS + Streamlit`.

## What Is Implemented Now

The current codebase already supports:

- PDF ingestion from `data/corpus/knowledge_base/`
- recursive chunking with configurable `chunk_size` and `chunk_overlap`
- embeddings through `sentence-transformers` or `OpenAI`
- persisted `FAISS` indexes with manifest-based validity checks
- retrieval with source metadata and similarity scores
- grounded answer generation through a provider-agnostic chat layer
- safe fallback when retrieval evidence is weak
- local chat history persistence by user and session
- a demo-level sliding-window chat rate limiter
- a `Streamlit` UI split into `Indexing & Review` and `Chat`
- CLI scripts for indexing, retrieval inspection, and evaluation

## Required Architectural Constraints

- `LangChain` remains required in this phase.
- Retrieved context is the only approved knowledge source for generated answers.
- Retrieval and generation stay separated in code and documentation.
- The answering layer stays provider-agnostic behind `src/llms/base.py`.
- `FAISS` is the active vector backend for the phase 1 implementation.
- Changing corpus contents, embedding provider, embedding model, `chunk_size`, or `chunk_overlap` invalidates the stored index manifest.
- The demo must prefer bounded fallback over unsupported guessing.

## Supported Providers In The Current Code

- embeddings: `sentence_transformers`, `openai`
- answering: `qwen`, `openai`, `huggingface_local`, `ollama`

`qwen` is still the default answering provider in the catalog, but local answering providers are also implemented and supported by the app.

## Out Of Scope For This Phase

- web search
- recommendation engines
- analytics dashboards
- multi-agent orchestration
- production auth and multi-tenant deployment
- automated policy engines beyond retrieval-strength fallback

## Documentation Norms

- Prefer describing the implemented system, not a hypothetical future layout.
- When docs mention UI controls, they must match the controls in [app/streamlit_app.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/app/streamlit_app.py:1).
- When docs mention runtime configuration, they must match [src/config/settings.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/config/settings.py:1) and [.env.example](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/.env.example:1).
- When docs mention metadata, they must match the normalized fields produced by [src/loaders/pdf_loader.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/loaders/pdf_loader.py:1) and [src/splitters/recursive.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/splitters/recursive.py:1).
