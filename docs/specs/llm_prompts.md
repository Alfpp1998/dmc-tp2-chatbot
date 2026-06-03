# LLM Prompting

## Current Prompt Assets

The answer chain uses the prompt assets defined in [src/prompts/templates.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/prompts/templates.py:1):

- `GROUNDING_SYSTEM_PROMPT`
- `GUIDELINE_STYLE_PROMPT`
- `format_retrieved_context(...)`

## Prompt Intent

The current prompt strategy enforces:

- Spanish answers
- use of retrieved context only
- explicit refusal when context is insufficient
- source mention when possible
- executive and decision-oriented tone
- separation of facts from recommendations

## Prompt Structure

The user prompt built by [src/chains/grounded_qa.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/chains/grounded_qa.py:1) contains:

1. optional recent conversation history
2. the current user question
3. formatted retrieved context blocks
4. a final instruction to answer using only the supplied context

## Notes

- Retrieval quality is the main safety gate, not prompt wording alone.
- The system prompt is domain-specific to marketing campaign intelligence.
- `guidelines` documents are explicitly discouraged as user-facing knowledge sources in the style prompt.
