# kcj-doc-search-rag

A Streamlit-based Agentic RAG application built with LangGraph, LangChain, FAISS, and OpenAI models.

## Features

- URL document ingestion and chunking
- Local vector retrieval using FAISS
- LangGraph workflow with two stages:
  - `retriever` node
  - `responder` node (ReAct agent)
- Tool-enabled answering:
  - `retriever` tool (indexed corpus)
  - `wikipedia` tool (general knowledge fallback)
- Interactive Streamlit UI with response history and source snippets

## Project Structure

```text
kcj-doc-search-rag/
├── streamlit_app.py
├── main.py
├── requirements.txt
├── pyproject.toml
└── src/
    ├── config/
    │   └── config.py
    ├── docs_ingestion/
    │   └── document_processor.py
    ├── graph_builder/
    │   └── graph_builder.py
    ├── node/
    │   └── reactnode.py
    ├── state/
    │   └── rag_state.py
    └── vectorstore/
        └── vectorstore.py
```

## Prerequisites

- Python 3.12+
- OpenAI API key

## Environment Variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
USER_AGENT=kcj-doc-search-rag/1.0
```

`USER_AGENT` is recommended to avoid warnings from web loaders.

## Installation

### Option 1: pip

```bash
pip install -r requirements.txt
```

### Option 2: uv

```bash
uv sync
```

## Run

```bash
streamlit run .\streamlit_app.py
```

Then open:

- Local: `http://localhost:8501`

## How It Works

1. Loads default URLs from `src/config/config.py`
2. Splits content into chunks
3. Builds FAISS vector store with `OpenAIEmbeddings`
4. Compiles LangGraph pipeline
5. Answers questions through a ReAct agent with retriever + wikipedia tools

## Notes

- Default model is configured in `src/config/config.py` (`openai:gpt-4o`).
- Default URLs are also defined in `src/config/config.py`.
- The app currently uses web URLs as primary data source.
