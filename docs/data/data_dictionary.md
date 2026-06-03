# Corpus Data Dictionary

## Purpose

Describe the metadata fields that the current implementation actually produces and relies on.

## Loaded Document Metadata

Fields normalized by [src/loaders/pdf_loader.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/loaders/pdf_loader.py:1):

| Field | Type | Description |
| --- | --- | --- |
| `source_path` | `str` | original PDF path reported by the loader |
| `document_name` | `str` | file name used for display and source labels |
| `document_id` | `str` | stem of the source file, used as the base for chunk IDs |
| `source_type` | `str` | currently always `pdf` |
| `corpus_group` | `str` | currently `knowledge_base` |
| `page` | `int` | page number when provided by the PDF loader |

The raw LangChain loader metadata may include additional fields and is preserved.

## Chunk Metadata

Fields added by [src/splitters/recursive.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/splitters/recursive.py:1):

| Field | Type | Description |
| --- | --- | --- |
| `chunk_index` | `int` | zero-based sequence number within a document |
| `chunk_id` | `str` | stable ID in the form `<document_id>-chunk-0000` |

Chunks also retain document-level metadata such as `document_name`, `document_id`, and `page`.

## Derived Retrieval Fields

Fields exposed logically by [src/retrievers/rag_retriever.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/retrievers/rag_retriever.py:1):

| Field | Type | Description |
| --- | --- | --- |
| `text` | `str` | chunk content returned to the caller |
| `score` | `float \| None` | raw FAISS similarity score |
| `similarity` | `float \| None` | bounded score in `[-1.0, 1.0]` |
| `source_label` | `str` | human-readable label such as `file.pdf, page 3` |
