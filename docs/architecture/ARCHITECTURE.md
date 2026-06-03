# System Architecture

## Main Flow

`User -> Streamlit UI -> Retrieval -> Evidence Check -> Grounded Answering -> Provider -> Answer`

## Diagram

```mermaid
flowchart TD
    subgraph Indexing[Indexing Flow]
        A[PDF corpus] --> B[PyPDFDirectoryLoader]
        B --> C[Recursive splitter]
        C --> D[Embedding factory]
        D --> E[FAISS index + manifest]
    end

    subgraph Query[Chat Flow]
        F[User prompt] --> G[Streamlit app]
        G --> H[Session history + rate limiter]
        H --> I[Retriever]
        I --> E
        I --> J[Evidence summary]
        J -->|weak or missing| K[Fallback answer]
        J -->|sufficient| L[Grounded prompt builder]
        L --> M[Provider adapter]
        M --> N[Answer + stored sources]
    end
```

## Implemented Components

### UI Layer

[app/streamlit_app.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/app/streamlit_app.py:1) is the only UI entry point.
It exposes:

- `Indexing & Review` for embeddings, chunking, index build, and retrieval inspection
- `Chat` for conversation state, provider/model selection, and grounded answering

### Indexing Pipeline

[src/pipeline.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/pipeline.py:1) orchestrates:

1. create embeddings
2. reuse a valid persisted index if possible
3. otherwise load PDFs, split them, and build FAISS

### Loader

[src/loaders/pdf_loader.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/loaders/pdf_loader.py:1) currently supports one corpus ingestion mode:

- recursive PDF loading from `data/corpus/knowledge_base/`

It normalizes metadata such as `source_path`, `document_name`, `document_id`, `source_type`, and `corpus_group`.

### Chunking

[src/splitters/recursive.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/splitters/recursive.py:1) uses `RecursiveCharacterTextSplitter` and adds:

- `chunk_index`
- `chunk_id`

### Embeddings

[src/embeddings/factory.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/embeddings/factory.py:1) supports:

- local `sentence-transformers` embeddings with normalized vectors
- `OpenAIEmbeddings`

### Vector Store

[src/vectorstores/faiss_store.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/vectorstores/faiss_store.py:1) persists:

- the FAISS index
- a `manifest.json` containing corpus hash and indexing parameters

The manifest is the guardrail that decides whether an index can be reused.

### Retrieval

[src/retrievers/rag_retriever.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/retrievers/rag_retriever.py:1) performs:

- `similarity_search_with_score`
- score normalization into a cosine-like `similarity`
- evidence summarization using `min_similarity` and `min_supporting_chunks`

### Grounded Answering

[src/chains/grounded_qa.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/chains/grounded_qa.py:1) generates answers only when evidence is sufficient.
Otherwise it returns an explicit fallback.

The grounded prompt is built from:

- recent conversation history
- current user question
- retrieved passages with source labels
- system style instructions from [src/prompts/templates.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/prompts/templates.py:1)

### Provider Layer

[src/llms/factory.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/llms/factory.py:1) dispatches to:

- `qwen`
- `openai`
- `huggingface_local`
- `ollama`

All providers implement the common interface in [src/llms/base.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/llms/base.py:1).

### Chat State

[src/chat/session.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/chat/session.py:1) handles:

- session ID generation
- user-name slugification
- conversation persistence as JSON
- recent history extraction for prompts
- local sliding-window rate limiting

## Architectural Principles

- Keep indexing and query-time execution clearly separated.
- Keep the retriever independent from the answer provider.
- Prefer explicit fallback over speculative answers.
- Preserve source metadata end to end so the UI can expose traceability.
- Keep the demo operational with either API-based or local answering providers.
