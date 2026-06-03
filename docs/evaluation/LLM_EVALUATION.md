# LLM Evaluation Design

## Purpose

The repository already includes a runnable evaluator.
This document explains what it measures and how to interpret the outputs.

## Script

Main entry point:

- [scripts/evaluate_chatbot.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/scripts/evaluate_chatbot.py:1)

Benchmark cases:

- [docs/evaluation/benchmark_cases.json](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/docs/evaluation/benchmark_cases.json:1)

## What The Script Measures

### Retrieval Metrics

Per case:

- `hit_at_k`
- `recall_at_k`
- `max_similarity`
- `supporting_chunks`
- `has_sufficient_evidence`

Aggregated:

- `retrieval_hit_rate`
- `retrieval_mean_recall_at_k`

### Fallback Behavior

Per case:

- `expects_fallback`
- `fallback_flags`

Aggregated:

- `fallback_recall`

### Optional Generation Stability

When `--provider` and `--model` are supplied, the script also records:

- `generated_answers`
- `semantic_consistency`
- `source_consistency`
- `provider_errors`

Aggregated:

- `mean_semantic_consistency`
- `mean_source_consistency`

## Recommended Usage

### Retrieval Only

```bash
python scripts/evaluate_chatbot.py
```

### Retrieval Plus Generation

```bash
python scripts/evaluate_chatbot.py \
  --provider openai \
  --model gpt-4o-mini \
  --repeats 5
```

### Useful Flags

- `--top-k`
- `--min-similarity`
- `--min-supporting-chunks`
- `--force-rebuild-index`
- `--output-json`
- `--output-csv`

## Output Artifacts

By default the script writes:

- `data/processed/evaluation_report.json`
- `data/processed/evaluation_report.csv`

## Interpretation Notes

- Retrieval should be analyzed before blaming generation quality.
- A fallback on weak evidence is often a success condition, not a failure.
- Embedding changes create a new retrieval baseline and should not be compared casually with older runs.
