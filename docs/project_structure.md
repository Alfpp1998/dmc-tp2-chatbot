# Current Project Structure

## Purpose

This document reflects the structure that exists in the repository today.
It is not a proposed redesign.

## Current Structure

```text
dmc-tp2-chatbot/
├── README.md
├── requirements.txt
├── .env.example
├── app/
│   └── streamlit_app.py
├── data/
│   └── corpus/
│       ├── guidelines/
│       ├── knowledge_base/
│       └── Social_Media_Advertising.csv
├── docs/
│   ├── architecture/
│   ├── data/
│   ├── evaluation/
│   ├── presentation/
│   ├── specs/
│   └── steering/
├── notebooks/
│   └── 01_rag_pipeline_walkthrough.ipynb
├── scripts/
│   ├── evaluate_chatbot.py
│   ├── generate_presentation_pptx.py
│   ├── index_knowledge_base.py
│   └── query_knowledge_base.py
├── src/
│   ├── chains/
│   ├── chat/
│   ├── config/
│   ├── embeddings/
│   ├── llms/
│   ├── loaders/
│   ├── prompts/
│   ├── retrievers/
│   ├── splitters/
│   └── vectorstores/
├── example/
│   └── TallerLCH/
└── archive/
```

## Folder Intent

### `app/`

Contains the demo UI in [streamlit_app.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/app/streamlit_app.py:1).
The app is a single-file Streamlit surface with two tabs:

- `Indexing & Review`
- `Chat`

### `src/`

Contains the application core:

- `config/`: typed settings and provider/model catalogs
- `loaders/`: PDF ingestion and metadata normalization
- `splitters/`: chunk generation
- `embeddings/`: embedding factory and wrappers
- `vectorstores/`: FAISS persistence and manifest validation
- `retrievers/`: retrieval and evidence scoring
- `prompts/`: grounded prompt templates
- `chains/`: answer generation over retrieved context
- `llms/`: provider interface plus provider adapters
- `chat/`: local conversation persistence and rate limiting

### `scripts/`

Operational helpers:

- `index_knowledge_base.py`: build or refresh the FAISS index
- `query_knowledge_base.py`: inspect retrieval from the CLI
- `evaluate_chatbot.py`: run retrieval and optional generation benchmarks
- `generate_presentation_pptx.py`: presentation artifact generation

### `data/`

Runtime and corpus assets:

- `data/corpus/knowledge_base/`: main indexed PDF corpus for the chatbot
- `data/corpus/guidelines/`: additional PDF set kept separately from the default corpus path
- `data/indexes/`: persisted FAISS artifacts created at runtime
- `data/conversations/`: chat history storage created at runtime
- `data/processed/`: evaluation outputs created at runtime

### `notebooks/`

Manual walkthroughs and inspection flows.
The main notebook is [01_rag_pipeline_walkthrough.ipynb](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/notebooks/01_rag_pipeline_walkthrough.ipynb:1).

### `docs/`

Product, architecture, specs, evaluation, and presentation support material for the current phase.

## Structural Rules

- Keep `app/` thin and push business logic into `src/`.
- Treat `data/indexes/`, `data/conversations/`, and `data/processed/` as generated artifacts.
- Do not document folders that do not exist unless they are explicitly planned and marked as future work.
- If the app remains single-file, docs should say so instead of describing a split UI module layout that has not been implemented.
