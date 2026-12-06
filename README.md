# LLM Router - Multi-Provider OpenAI-Compatible HTTP Host

A lightweight, multi-provider OpenAI-compatible HTTP host with PySide6 UI, designed for Zentium Lab. Routes requests to multiple LLM providers (Gemini, Cloudflare Workers AI, llama.cpp) with automatic token counting, key rotation, and real-time dashboard.

## Features

- **Multi-Provider Support**
  - Google Gemini (countTokens API)
  - Cloudflare Workers AI (auto-mapped tokenizer)
  - llama.cpp (official /tokenize endpoint)

- **Automatic Token Counting**
  - Gemini: Google countTokens API
  - Cloudflare: transformers AutoTokenizer, auto-download + disk cache
  - llama.cpp: /tokenize with messages + tools -> messages+tools aware

- **Key Rotation & Management**
  - Per-provider API key rotation
  - Key validation before use
  - Fallback to next available key

- **Real-Time Dashboard**
  - PySide6-based UI
  - Live request/response monitoring
  - Token usage statistics

- **OpenAI-Compatible API**
  - Standard `/v1/chat/completions` endpoint
  - Compatible with OpenAI SDKs
  - Streaming support

## Installation

```bash
pip install -r requirements.txt
```

## Usage

```bash
python llm_router.py
```

## Configuration

Edit `config.yaml` to set up your providers and keys.

## License

MIT License