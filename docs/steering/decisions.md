# Decisions

## Active Technical Decisions

### `FAISS` Is The Phase 1 Vector Store

Reason:

- simple local setup
- good fit for demo use
- already integrated with the current code

### PDF Directory Loading Is The Default Ingestion Mode

Reason:

- the current corpus is PDF-based
- the implementation uses `PyPDFDirectoryLoader`
- page-level metadata is useful for traceability

### Manifest-Based Index Reuse Is Required

Reason:

- avoids stale retrieval after embedding or chunking changes
- keeps the rebuild decision explainable

Manifest fields currently used:

- `corpus_path`
- `corpus_hash`
- `embedding_provider`
- `embedding_model`
- `chunk_size`
- `chunk_overlap`
- `vector_backend`
- `distance_strategy`

### Retrieval Strength Gates Generation

Reason:

- weak retrieval is the main hallucination risk in this project
- the current implementation already computes evidence strength

### Streamlit Remains The Main Demo Surface

Reason:

- fast to demo
- easy to inspect sources and settings
- already aligned with the repo state

### Provider-Agnostic Answering Interface Is Kept

Reason:

- allows Qwen, OpenAI, Ollama, and local Hugging Face models behind one contract
- keeps the RAG flow independent from any single vendor
