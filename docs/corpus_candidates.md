# Corpus Notes

## Purpose

The repository already contains a concrete corpus.
This document now records what is present and how it is used.

## Active Default Corpus

The chatbot indexes PDFs from:

- `data/corpus/knowledge_base/`

This folder contains the main Spanish-language marketing knowledge base used by:

- [app/streamlit_app.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/app/streamlit_app.py:1)
- [scripts/index_knowledge_base.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/scripts/index_knowledge_base.py:1)
- [scripts/query_knowledge_base.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/scripts/query_knowledge_base.py:1)
- [scripts/evaluate_chatbot.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/scripts/evaluate_chatbot.py:1)

Representative files include:

- `A01_Instagram_vs_Twitter_¿Cuál_Canal_Genera.pdf`
- `A09_Cómo_Distribuir_el_Presupuesto_en_una_Ca.pdf`
- `A19_Diccionario_de_Métricas_Glosario_de_KPI.pdf`
- `M1_Analisis_Segmento_Fashion.pdf`
- `L1_Guia_Estrategica_Canales.pdf`

## Additional Corpus Material In Repo

The repository also contains:

- `data/corpus/guidelines/`
- `data/corpus/Social_Media_Advertising.csv`

These assets are not part of the default indexing path in the current implementation.

## Selection Guidance

- Keep the default corpus PDF-based unless the loader layer is expanded.
- If the default corpus path changes, update `IndexingSettings` and this document together.
- Add benchmark cases whenever new documents become important to demos or grading.
