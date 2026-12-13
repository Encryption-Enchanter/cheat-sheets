# 🤖 Generative AI Project Structure — Encryption Enchanter

A clean folder layout for a generative AI / LLM project.

```text
generative_ai_project/
├── config/
│   ├── model_config.yaml
│   └── logging_config.yaml
├── data/
│   ├── cache/
│   ├── embeddings/
│   └── vectordb/
├── src/
│   ├── core/
│   │   ├── base_llm.py
│   │   ├── gpt_client.py
│   │   ├── claude_client.py
│   │   ├── local_llm.py
│   │   └── model_factory.py
│   ├── prompts/
│   │   ├── templates.py
│   │   └── chain.py
│   ├── rag/
│   │   ├── embedder.py
│   │   ├── retriever.py
│   │   ├── vector_store.py
│   │   └── indexer.py
│   ├── processing/
│   │   ├── chunking.py
│   │   ├── tokenizer.py
│   │   └── preprocessor.py
│   └── inference/
│       ├── inference_engine.py
│       └── response_parser.py
├── docs/
│   ├── README.md
│   └── SETUP.md
├── scripts/
│   ├── setup_env.sh
│   ├── run_tests.sh
│   ├── build_embeddings.py
│   └── cleanup.py
├── .gitignore
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

## What each part does

**config/**
- `model_config.yaml` — LLM providers, models, & parameters
- `logging_config.yaml` — Logging setup and levels

**data/**
- `cache/` — Cached responses and intermediates
- `embeddings/` — Generated vector embeddings
- `vectordb/` — Vector database indexes (FAISS, Chroma, etc.)

**src/core/** — LLM abstraction and integrations
- `base_llm.py` — Common LLM interface
- `gpt_client.py` — OpenAI GPT client
- `claude_client.py` — Anthropic Claude client
- `local_llm.py` — Local/self-hosted models
- `model_factory.py` — Model selection factory

**src/prompts/**
- `templates.py` — Reusable prompt templates
- `chain.py` — Multi-step prompt chaining

**src/rag/** — Retrieval-Augmented Generation components
- `embedder.py` — Embedding generation
- `retriever.py` — Document retrieval
- `vector_store.py` — Vector DB interface
- `indexer.py` — Document indexing

**src/processing/**
- `chunking.py` — Text splitting
- `tokenizer.py` — Tokenization utilities
- `preprocessor.py` — Cleaning and normalization

**src/inference/**
- `inference_engine.py` — Inference orchestration
- `response_parser.py` — Output parsing and formatting

**docs/**
- `README.md` — Overview and usage
- `SETUP.md` — Installation and setup

**scripts/**
- `setup_env.sh` — Environment setup
- `run_tests.sh` — Test execution
- `build_embeddings.py` — Embedding generation
- `cleanup.py` — Cleanup tasks

**Root files**
- `.gitignore` — Git exclusions
- `Dockerfile` — Container configuration
- `docker-compose.yml` — Multi-service setup
- `requirements.txt` — Dependencies

---

*Compiled from study material collected by Radu; original diagram by Sivasankar Natarajan.*

Made by Encryption Enchanter — Petcu Radu Valentin
