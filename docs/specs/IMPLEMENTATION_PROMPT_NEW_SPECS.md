# Implementation Notes For Current Specs

This document is retained as a lightweight bridge between the planning docs and the implemented code.

## Current Implementation Targets

- Keep the chatbot grounded on the local PDF corpus.
- Keep FAISS as the persisted vector store.
- Keep provider selection split by concern.
- Embeddings belong in `Indexing & Review`.
- Answering belongs in `Chat`.
- Keep fallback behavior tied to retrieval evidence.
- Keep documentation aligned with the single-file Streamlit app and current `src/` modules.

## When Updating Code

- Update `docs/architecture/` if the RAG flow changes.
- Update `docs/provider_configuration.md` if env vars or providers change.
- Update `docs/data/data_dictionary.md` if loader or chunk metadata changes.
- Update `docs/evaluation/` if benchmark behavior changes.
