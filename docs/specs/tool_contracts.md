# Tool Contracts

## Purpose

These contracts describe the logical operations implemented by the current codebase.
They are conceptual interfaces, not a separate API server.

## `load_pdf_directory`

Implemented by [src/loaders/pdf_loader.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/loaders/pdf_loader.py:1).

Output metadata per loaded page includes:

- `source_path`
- `document_name`
- `document_id`
- `source_type`
- `corpus_group`
- loader-provided PDF metadata such as `page`

## `split_documents`

Implemented by [src/splitters/recursive.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/splitters/recursive.py:1).

Adds per chunk:

- `chunk_index`
- `chunk_id`

## `build_or_load_index`

Implemented by [src/pipeline.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/pipeline.py:1).

Behavior:

- create the embedding backend
- reuse FAISS when the manifest matches
- rebuild otherwise

Manifest match conditions are defined in [src/vectorstores/faiss_store.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/vectorstores/faiss_store.py:1).

## `retrieve_context`

Implemented by [src/retrievers/rag_retriever.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/retrievers/rag_retriever.py:1).

Logical output fields per result:

- `text`
- `score`
- `similarity`
- `metadata`
- derived `source_label`

## `evidence_summary`

Implemented by [src/retrievers/rag_retriever.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/retrievers/rag_retriever.py:1).

Logical output:

```json
{
  "has_sufficient_evidence": true,
  "max_similarity": 0.72,
  "supporting_chunks": 2
}
```

## `answer_with_context`

Implemented by [src/chains/grounded_qa.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/chains/grounded_qa.py:1).

Logical output:

```json
{
  "answer": "Respuesta grounded",
  "sources": [
    {
      "document_name": "archivo.pdf",
      "chunk_id": "archivo-chunk-0001",
      "source": "archivo.pdf, page 3"
    }
  ],
  "insufficient_context": false
}
```

If no chunks or weak evidence are present, `insufficient_context` becomes `true` and `sources` is empty.
