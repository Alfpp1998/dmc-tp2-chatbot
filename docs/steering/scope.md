# Scope Steering

## In Scope

- local PDF corpus ingestion from `data/corpus/knowledge_base/`
- chunking with adjustable size and overlap
- embeddings through local or API-based providers
- local FAISS persistence and manifest validation
- retrieval inspection in the UI
- grounded answering through selectable providers
- local session persistence and rate limiting
- notebook and CLI support for demo and evaluation

## Out Of Scope

- ingestion of arbitrary remote URLs
- non-PDF loaders in the main phase 1 path
- production deployment hardening
- external database backends
- agentic workflows
- marketing optimization engines
- automated source ingestion pipelines

## Scope Notes

- `data/corpus/guidelines/` exists in the repository but is not the default indexing path.
- The app is single-user and local-first by design.
- Evaluation exists as a script and benchmark file, not as a full automated test suite.
