# Team Task Allocation

## Ingestion And Indexing Owner

Responsibilities:

- maintain PDF loading and metadata normalization
- maintain chunking behavior and chunk metadata
- maintain embedding provider support
- maintain FAISS persistence and manifest logic
- keep indexing docs aligned with real paths and defaults

## Retrieval And Answering Owner

Responsibilities:

- maintain retrieval ranking and evidence scoring
- maintain grounded prompt construction
- maintain provider adapters and provider catalog defaults
- maintain fallback behavior for weak evidence

## Demo Experience Owner

Responsibilities:

- maintain the Streamlit flow
- maintain chat history persistence and session handling
- maintain rate-limit behavior
- keep source rendering understandable for demos

## Evaluation And Docs Owner

Responsibilities:

- maintain benchmark cases
- maintain evaluation script docs and expected outputs
- keep `README.md` and `docs/` synchronized with the implemented code
