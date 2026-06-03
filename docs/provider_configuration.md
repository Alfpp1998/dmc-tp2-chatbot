# Provider Configuration

## Purpose

Runtime configuration is loaded from `.env` through [src/config/settings.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/config/settings.py:1).
Start from [.env.example](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/.env.example:1) and fill only the values needed for your setup.

Do not commit `.env`.

## Supported Environment Variables

### Hugging Face

```text
HF_TOKEN=
```

Optional for public models.
Useful for smoother downloads when using `sentence-transformers` embeddings or local `transformers` chat models.

### Qwen

```text
QWEN_API_KEY=
DASHSCOPE_API_KEY=
QWEN_BASE_URL=https://dashscope-intl.aliyuncs.com/compatible-mode/v1
```

Notes:

- `QWEN_API_KEY` and `DASHSCOPE_API_KEY` are interchangeable in the current implementation.
- `QWEN_BASE_URL` is optional and defaults to DashScope's OpenAI-compatible endpoint.

### OpenAI

```text
OPENAI_API_KEY=
```

Used for:

- `openai` answering provider
- `openai` embedding provider with `text-embedding-3-small`

### Ollama

```text
OLLAMA_BASE_URL=http://localhost:11434
```

The app assumes Ollama is already installed, running, and has the selected model pulled locally.

### Chat Experience

```text
CHAT_CONVERSATIONS_PATH=
CHAT_MAX_HISTORY_TURNS=6
CHAT_RATE_LIMIT_CALLS=10
CHAT_RATE_LIMIT_WINDOW_SECONDS=60
```

These values control:

- where chat histories are saved
- how many recent turns are injected into the grounded prompt
- how many chat submissions are allowed in the local rate-limit window
- the window size in seconds

## Providers Available In The App

### Embeddings

The catalog in [src/config/catalogs.py](/Users/chperezpelaez/Documents/Github/dmc-tp2-chatbot/src/config/catalogs.py:1) currently exposes:

- `sentence_transformers` with `BAAI/bge-m3`
- `sentence_transformers` with `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`
- `openai` with `text-embedding-3-small`

Default embedding model:

```text
BAAI/bge-m3
```

### Answering

The app enables providers dynamically:

- always available in the selector: `huggingface_local`, `ollama`
- available when a key is present: `qwen`, `openai`

Curated answering models include:

- Qwen: `qwen-plus`, `qwen-turbo`
- OpenAI: `gpt-4o-mini`
- Hugging Face local: `Qwen/Qwen2.5-0.5B-Instruct`, `Qwen/Qwen2.5-1.5B-Instruct`
- Ollama: `llama3.2:3b`, `qwen2.5:3b`, `qwen3:4b`, `gemma3:4b`

The app also augments the local-provider model list with:

- locally cached Hugging Face chat models under `~/.cache/huggingface/hub`
- locally installed Ollama models under `~/.ollama/models/manifests/...`

## Operational Notes

- Embedding changes require reindexing because the FAISS manifest includes provider, model, chunk size, chunk overlap, and corpus hash.
- The chat UI may still show local providers even if no API keys are configured.
- Provider failures are surfaced back into the chat history as assistant messages instead of silently failing.
