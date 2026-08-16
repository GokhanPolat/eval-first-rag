# Knowledge RAG Assistant
![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

A simple knowledge assistant that answers questions using a searchable knowledge base. Think of it as a smart search tool that can find and summarize information from a collection of documents.

## Demo

![Streaming demo](docs/demo.gif)

---

## Architecture

```
  ┌─────────────────────────────────────────────────────┐
  │                    Client (HTTP)                    │
  └─────────────────────────┬───────────────────────────┘
                            │
             ┌──────────────┴─────────────┐
             │                            │
  ┌──────────▼──────────────┐  ┌──────────▼───────────────────┐
  │   POST /api/v1/chat     │  │   POST /api/v1/agent         │
  │      (Custom RAG)       │  │   POST /api/v1/agent/graph   │
  └──────────┬──────────────┘  └──────────┬───────────────────┘
             │                            │
             └──────────────┬─────────────┘
                            │
  ┌─────────────────────────▼───────────────────────────┐
  │                      RAG Core                       │
  │      Retriever → PromptBuilder → LLMClient          │
  └───────────────────┬─────────────────┬───────────────┘
                      │                 │
           ┌──────────▼──┐     ┌────────▼──────┐
           │   Qdrant    │     │     DAPI      │
           │  (vectors)  │     │  (live API)   │
           └─────────────┘     └───────────────┘

  LangGraph Corrective RAG flow:
  retrieve → grade → generate
                └──→ rewrite → retrieve (max 2 loops)

  Observability: Langfuse traces all LLM calls and retrievals
  Caching:       Redis caches /chat responses by query + filters
```
## What it does

This tool lets you ask questions about a knowledge base and gets accurate answers. It's useful for:
- Looking up information about topics in your data
- Getting quick summaries without reading everything
- Finding related information across multiple sources

**Example domain**: Digimon characters and their details (names, levels, skills, evolutions).

## How to use it

1. **Start the service**: Follow the quick start steps below to set everything up
2. **Ask a question**: Send a question to the chat endpoint
3. **Get an answer**: The system will search the knowledge base and return an answer

### Quick start (for developers)

```bash
# Clone the repo
git clone https://github.com/gokhanpolat/eval-first-rag.git
cd eval-first-rag

# Set up the environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Copy environment config
cp .env.example .env
# Add your API keys to .env

# Start services (Qdrant, Redis, PostgreSQL)
make services

# Load the data
make ingest

# Start the API
make run
```

The API will be available at `http://localhost:8000`.

## Asking questions

You can ask questions via HTTP requests or use the interactive documentation.

**Example - basic question**:
```bash
curl -X POST http://localhost:8000/api/v1/chat \
  -H "Content-Type: application/json" \
  -d '{"query": "Tell me about Agumon"}'
```

**Example - with follow-up**:
```bash
# First question
curl -X POST http://localhost:8000/api/v1/chat \
  -H "Content-Type: application/json" \
  -d '{"query": "Tell me about Agumon"}'

# Follow-up using conversation ID
curl -X POST http://localhost:8000/api/v1/chat \
  -H "Content-Type: application/json" \
  -d '{"query": "What are its digivolutions?", "conversation_id": "<id from above>"}'
```

## Tech overview

The system uses modern Python tools to provide searchable knowledge:

- **API**: FastAPI (Python web framework)
- **LLM**: Anthropic Claude for generating answers
- **Search**: Voyage AI for understanding questions and finding relevant information
- **Storage**: Qdrant for vector search, PostgreSQL for metadata, Redis for caching
- **Observability**: Langfuse for tracking how the system works
- **Agent patterns**: Different ways of building AI agents (custom, PydanticAI, LangGraph)

## Why this project exists

This demonstrates how to build a practical AI-powered search tool from scratch. It shows:
- How retrieval-augmented generation (RAG) works under the hood
- Different approaches to building AI agents
- How to make AI systems observable and reliable
- Cost-saving techniques like caching

## Running tests

```bash
# Activate your virtual environment
source venv/bin/activate

# Run unit tests (no external services needed)
make test

# With coverage
pytest tests/ -v --ignore=tests/test_ingestion.py --cov=app --cov-report=term-missing
```

## License

MIT — see the [LICENSE](LICENSE) file for details.

---

*Built with modern LLM backend practices. Questions? Check the interactive docs at `http://localhost:8000/docs` after starting the service.*
