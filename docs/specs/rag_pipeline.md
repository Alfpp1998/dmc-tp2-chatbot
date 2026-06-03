# RAG Pipeline Specification

## Purpose

Describe the concrete RAG flow implemented in the repository.

## Indexing Sequence

1. Read indexing settings from [src/config/settings.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/config/settings.py:1).
2. Create embeddings through [src/embeddings/factory.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/embeddings/factory.py:1).
3. If the current manifest matches, load the persisted FAISS index.
4. Otherwise load PDFs, split documents, and build a new index.
5. Save both FAISS artifacts and `manifest.json`.

## Retrieval Sequence

1. Run `similarity_search_with_score`.
2. Convert raw results into `RetrievedChunk` objects.
3. Expose `source_label` and normalized `similarity`.
4. Compute evidence summary for gating.

## Generation Sequence

1. If no chunks are retrieved, return insufficient-context fallback.
2. If chunks are retrieved but evidence is weak, return weak-evidence fallback.
3. Otherwise format the retrieved context and recent chat history.
4. Call the selected chat provider.
5. Return answer plus source metadata.

## Guardrail Contract

Generation is allowed only when:

- there is at least one retrieved similarity score
- `max_similarity >= min_similarity`
- `supporting_chunks >= min_supporting_chunks`

## Current Implementation References

- pipeline: [src/pipeline.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/pipeline.py:1)
- retrieval: [src/retrievers/rag_retriever.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/retrievers/rag_retriever.py:1)
- answer chain: [src/chains/grounded_qa.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/chains/grounded_qa.py:1)
