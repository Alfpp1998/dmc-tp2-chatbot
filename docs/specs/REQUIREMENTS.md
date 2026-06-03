# Phase 1 Requirements

## Functional Requirements

### Ingestion

- The system must load PDFs recursively from the configured corpus directory.
- The loader must preserve source metadata for each loaded page.

### Chunking

- The system must split documents with configurable `chunk_size` and `chunk_overlap`.
- Each chunk must receive a stable `chunk_id` and `chunk_index`.

### Indexing

- The system must build a local `FAISS` index from chunk embeddings.
- The system must persist the index to disk.
- The system must save a manifest that captures the indexing configuration.
- The system must reuse an existing index only when the manifest still matches the current configuration.

### Retrieval

- The system must return the top `k` retrieved chunks for a query.
- Retrieved chunks must expose source labels and similarity information.
- The system must compute an evidence summary using similarity thresholds and supporting-chunk counts.

### Grounded Answering

- The system must generate an answer only from retrieved context.
- The system must inject recent conversation history when available.
- The system must return a fallback answer when retrieval evidence is missing or weak.

### Chat Experience

- The app must allow local conversation persistence by user and session.
- The app must support opening previous saved conversations.
- The app must apply a demo-level sliding-window rate limit to chat submissions.
- The app must allow provider and model selection inside the chat tab.

### Evaluation

- The repository must provide a runnable benchmark script.
- The benchmark script must support retrieval-only evaluation.
- The benchmark script must optionally support generation evaluation for a selected provider/model pair.

## Non-Functional Requirements

- The codebase must remain runnable locally on a developer laptop.
- The default path must work without cloud infrastructure other than optional provider APIs.
- Failures should be visible and understandable in the demo UI.
- Documentation must match actual paths, settings, and providers.

## Current Defaults

- corpus path: `data/corpus/knowledge_base`
- index path: `data/indexes/faiss/knowledge_base`
- default embedding provider/model: `sentence_transformers` + `BAAI/bge-m3`
- default retrieval settings: `top_k=4`, `min_similarity=0.35`, `min_supporting_chunks=1`
- default answering provider/model catalog default: `qwen` + `qwen-plus`
