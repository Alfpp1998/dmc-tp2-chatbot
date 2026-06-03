# AdAgent Copilot - Phase 1 RAG Chatbot

This repository contains a working phase 1 document-grounded chatbot built with `Python + LangChain + FAISS + Streamlit`.

## What It Does

- loads a local PDF corpus from `data/corpus/knowledge_base/`
- splits documents into chunks with configurable `chunk_size` and `chunk_overlap`
- generates embeddings with local `sentence-transformers` or `OpenAI`
- builds and persists a local `FAISS` index under `data/indexes/faiss/knowledge_base/`
- reuses a valid persisted index through a manifest-based validity check
- retrieves relevant chunks with source metadata and similarity scores
- generates grounded answers through multiple provider adapters
- falls back safely when retrieval evidence is missing or weak
- persists conversation history per user and session
- applies a demo-level local chat rate limit
- lets you inspect indexing, retrieval, and chat behavior from a `Streamlit` UI

## High-Level Architecture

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

More detail:

- [docs/architecture/ARCHITECTURE.md](docs/architecture/ARCHITECTURE.md)
- [docs/architecture/data_flow.md](docs/architecture/data_flow.md)

## Main Components

- [app/streamlit_app.py](app/streamlit_app.py): single-file Streamlit demo with `Indexing & Review` and `Chat`
- [src/pipeline.py](src/pipeline.py): build-or-reuse indexing pipeline
- [src/loaders/pdf_loader.py](src/loaders/pdf_loader.py): recursive PDF ingestion and metadata normalization
- [src/splitters/recursive.py](src/splitters/recursive.py): recursive chunking with `chunk_id`
- [src/embeddings/factory.py](src/embeddings/factory.py): embedding backends
- [src/vectorstores/faiss_store.py](src/vectorstores/faiss_store.py): FAISS persistence and manifest validation
- [src/retrievers/rag_retriever.py](src/retrievers/rag_retriever.py): retrieval and evidence scoring
- [src/chains/grounded_qa.py](src/chains/grounded_qa.py): grounded answer generation and fallback
- [src/chat/session.py](src/chat/session.py): chat persistence and rate limiting
- [scripts/index_knowledge_base.py](scripts/index_knowledge_base.py): build or refresh the local index
- [scripts/query_knowledge_base.py](scripts/query_knowledge_base.py): inspect retrieval from the CLI
- [scripts/evaluate_chatbot.py](scripts/evaluate_chatbot.py): run retrieval and optional generation benchmarks

## Guardrails

The current guardrail strategy is retrieval-centered:

- answers are instructed to use only retrieved context
- if no chunks are retrieved, the system returns fallback
- if chunks exist but evidence is weak, the system also returns fallback
- evidence strength is based on:
  - maximum retrieved similarity
  - number of retrieved chunks above the configured threshold
- the app rate-limits chat requests per local session

## Run The App

Recommended environment: `Python 3.10+`

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
streamlit run app/streamlit_app.py
```

Then open the local URL shown by Streamlit, usually `http://localhost:8501`.

## Provider Notes

### Embeddings

Current catalog:

- `sentence_transformers` + `BAAI/bge-m3`
- `sentence_transformers` + `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`
- `openai` + `text-embedding-3-small`

Default embedding model:

- `BAAI/bge-m3`

### Answering Providers

Current providers implemented in `src/llms/`:

- `qwen`
- `openai`
- `huggingface_local`
- `ollama`

The app enables them as follows:

- always shown: `huggingface_local`, `ollama`
- shown when configured: `qwen`, `openai`

Configuration details:

- [docs/provider_configuration.md](docs/provider_configuration.md)
- [.env.example](.env.example)

## CLI Workflows

Build or refresh the default index:

```bash
python scripts/index_knowledge_base.py --force
```

Inspect retrieval:

```bash
python scripts/query_knowledge_base.py "Que es el CTR y como se interpreta dentro de una campana?"
```

Run retrieval-only evaluation:

```bash
python scripts/evaluate_chatbot.py
```

Run retrieval plus generation evaluation:

```bash
python scripts/evaluate_chatbot.py \
  --provider openai \
  --model gpt-4o-mini \
  --repeats 5
```

By default the evaluator writes:

- `data/processed/evaluation_report.json`
- `data/processed/evaluation_report.csv`

## Repository Notes

- Default corpus path: `data/corpus/knowledge_base`
- Additional repo assets like `data/corpus/guidelines/` are not part of the default indexing path
- The app stores local conversations under `data/conversations/` unless overridden in `.env`
- Changing corpus contents, embedding provider, embedding model, `chunk_size`, or `chunk_overlap` invalidates the stored index manifest

## Key Docs

- [docs/AGENTS.md](docs/AGENTS.md)
- [docs/project_structure.md](docs/project_structure.md)
- [docs/steering/product.md](docs/steering/product.md)
- [docs/steering/scope.md](docs/steering/scope.md)
- [docs/steering/decisions.md](docs/steering/decisions.md)
- [docs/specs/REQUIREMENTS.md](docs/specs/REQUIREMENTS.md)
- [docs/specs/rag_pipeline.md](docs/specs/rag_pipeline.md)
- [docs/specs/llm_prompts.md](docs/specs/llm_prompts.md)
- [docs/evaluation/TEST.md](docs/evaluation/TEST.md)
- [docs/evaluation/LLM_EVALUATION.md](docs/evaluation/LLM_EVALUATION.md)
