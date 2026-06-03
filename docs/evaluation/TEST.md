# Acceptance Tests

## Indexing

- The app or CLI can load PDFs from `data/corpus/knowledge_base/`.
- Loaded pages preserve source metadata such as `document_name`, `document_id`, and `page`.
- The splitter produces `chunk_id` and `chunk_index`.
- A FAISS index can be built and saved locally.
- A matching manifest allows the index to be reused on the next run.

## Retrieval

- A representative benchmark question returns relevant chunks in the top `k`.
- Retrieved chunks expose a readable `source_label`.
- Evidence summary reports `max_similarity`, `supporting_chunks`, and `has_sufficient_evidence`.

## Grounded Answering

- With sufficient evidence, the answer is generated through the selected provider.
- With sufficient evidence, the answer stores source metadata in the assistant turn.
- Recent conversation history is injected into the prompt when prior turns exist.

## Safety And Failure Handling

- With no retrieved chunks, the chain returns insufficient-context fallback.
- With weak evidence, the chain returns weak-evidence fallback.
- If a provider call fails, the app surfaces the provider error in chat instead of crashing silently.
- The rate limiter blocks requests after the configured local threshold.

## Demo Readiness

- `Indexing & Review` can inspect corpus and retrieval behavior.
- `Chat` can open previous local conversations.
- At least one configured provider/model path works end to end.

See [docs/evaluation/LLM_EVALUATION.md](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/docs/evaluation/LLM_EVALUATION.md:1) for metric design.
