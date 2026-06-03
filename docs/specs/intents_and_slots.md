# Interaction Intents And Conversation Patterns

## Purpose

This document describes the interaction shapes the current chatbot should handle.
It is not a Rasa intent file.

## Supported Interaction Types

### `factual_question_from_docs`

Ask for a fact that should be answerable from the indexed corpus.

Examples:

- `Que es el CTR y como se interpreta dentro de una campana?`
- `Que canal conviene priorizar para awareness?`

### `summary_request`

Ask for a summary based on the retrieved passages.

Examples:

- `Resume lo mas importante del documento recuperado.`
- `Dame los puntos clave sobre ROI en este corpus.`

### `comparison_question`

Ask to compare channels, segments, strategies, or documents using retrieved evidence.

Examples:

- `Compara Instagram vs Twitter en ROI.`
- `Que diferencias hay entre los segmentos Fashion y Technology?`

### `source_trace_request`

Ask for traceability of the answer.

Examples:

- `De que documento sale eso?`
- `Muestrame la fuente.`

### `insufficient_context_or_out_of_scope`

Ask for information that is not in the corpus or not supported by the retrieved evidence.

Examples:

- `Cual sera el clima en Lima manana?`
- `Busca esto en internet.`

## Interaction Rules

- The system may answer only from retrieved context.
- If evidence is weak, the correct behavior is fallback, even if the request shape is otherwise valid.
- Source traceability should come from retrieved chunk metadata, not invented citations.
- Recent chat history may influence phrasing, but not override the retrieval guardrail.
