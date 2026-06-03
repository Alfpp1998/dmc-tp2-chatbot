# Product Steering

## Product Name

AdAgent Copilot - Phase 1 RAG Chatbot

## Product Thesis

This phase delivers a bounded, explainable chatbot for marketing-campaign knowledge.
Its job is not to act like a general assistant.
Its job is to answer from the indexed document corpus and refuse when evidence is weak.

## Primary User Value

The product should help a reviewer:

- inspect a curated PDF corpus
- build or reuse a searchable local index
- ask questions in Spanish about the indexed material
- see which sources support the answer
- detect when the system does not know enough to answer safely

## User-Facing Surface

The implementation currently exposes one Streamlit app with two responsibilities:

- `Indexing & Review`
- `Chat`

This is a demo product, so the UI should optimize for explainability and reliability over feature breadth.

## Product Rules

- Answers must be grounded in retrieved context.
- The app must show enough source detail to support manual review.
- Users should be able to change embedding settings during index review.
- Users should be able to change answering provider and model during chat.
- Conversations should persist locally to support a demo narrative.
- Weak retrieval should produce fallback instead of speculation.

## Non-Goals

- live web answers
- general-purpose productivity assistant behavior
- autonomous recommendations without document support
- production-grade auth, quotas, or observability
- multi-user backend infrastructure

## Success Criteria For This Phase

- A fresh user can index the default corpus and retrieve relevant chunks.
- At least one answering provider can generate grounded answers end to end.
- The app can explain failures through visible fallback or provider-error messages.
- The documentation matches the real code paths and runtime configuration.
