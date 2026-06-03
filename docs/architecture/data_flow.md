# End-To-End Data Flow

## Indexing Flow

### 1. Load PDFs

The app and CLI scripts read the default corpus from `data/corpus/knowledge_base/`.
[src/loaders/pdf_loader.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/loaders/pdf_loader.py:1) uses `PyPDFDirectoryLoader` recursively and normalizes metadata per page.

### 2. Split Into Chunks

[src/splitters/recursive.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/splitters/recursive.py:1) splits loaded pages with configurable:

- `chunk_size`
- `chunk_overlap`

Each chunk receives a stable `chunk_id` derived from the parent `document_id`.

### 3. Embed

[src/embeddings/factory.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/embeddings/factory.py:1) creates the selected embedding backend.

Current options:

- `sentence_transformers`
- `openai`

### 4. Build And Persist FAISS

[src/vectorstores/faiss_store.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/vectorstores/faiss_store.py:1) writes:

- FAISS index files under `data/indexes/faiss/knowledge_base/`
- `manifest.json` with corpus hash and indexing configuration

### 5. Reuse When Valid

Before rebuilding, the pipeline compares the current settings to the stored manifest.
The index is reused only when all relevant inputs still match:

- `corpus_path`
- `corpus_hash`
- `embedding_provider`
- `embedding_model`
- `chunk_size`
- `chunk_overlap`

## Query Flow

### 1. Capture User Input

The `Chat` tab stores the user turn in session state and persisted conversation history.

### 2. Apply Local Session Controls

Before provider generation, the app checks:

- the sliding-window rate limit
- recent history to inject into the prompt

### 3. Retrieve Chunks

The query is run against the FAISS index with `top_k` retrieval.
The current chat flow uses a fresh `IndexingSettings()` instance and `RetrievalSettings(top_k=4)`.

### 4. Score Evidence

[src/retrievers/rag_retriever.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/retrievers/rag_retriever.py:1) computes:

- `max_similarity`
- `supporting_chunks`
- `has_sufficient_evidence`

This is the gating step before answer generation.

### 5. Build Grounded Prompt

If evidence is sufficient, the app formats:

- conversation history lines
- the user question
- retrieved context blocks labeled by source
- system instructions in Spanish

### 6. Generate Or Fallback

- If evidence is insufficient, the system returns a bounded fallback.
- If evidence is sufficient, the selected provider generates the answer.
- If the provider call fails, the app returns the error as an assistant message.

### 7. Persist Response

The assistant turn is stored with metadata including:

- `sources`
- `insufficient_context`
- `selected_provider`
- `selected_model`
- optional `provider_error`

## Guardrails

- Retrieval evidence gates generation.
- Answers are instructed to use only retrieved context.
- Stored index reuse is blocked when the manifest no longer matches.
- The UI can display raw retrieved chunks for manual inspection.
