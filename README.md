# RAG Chat: chat with your documents, locally

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C)
![Chroma](https://img.shields.io/badge/Chroma-vector_store-orange)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-local-black)

Upload PDF, Word or text files, build a vector index, and ask questions that are answered **only from your documents**, with the source passages cited under every answer. Everything runs locally through [Ollama](https://ollama.com). No data leaves your machine and no API keys are needed.

## Demo

<!-- Add a short GIF: upload a PDF, ask a question, expand Sources. -->
<!-- ![RAG Chat demo](docs/demo.gif) -->

## Highlights

- **Retrieval-augmented generation** with LangChain: chunk, embed, store in Chroma, retrieve top-k, answer.
- **Grounded answers:** the prompt tells the model to answer only from the retrieved context, or say it doesn't have enough information.
- **Citations on every answer:** file name, page and snippet for each source passage.
- **Swap models from the sidebar:** choose the LLM, the embedding model and top-k without restarting.
- **Persistent index:** the Chroma store survives restarts, with a one-click reset.

## How it works

```
PDF / DOCX / TXT ──► loaders ──► split (~800 chars, 100 overlap)
                                        │
                                        ▼
                    Ollama embeddings (nomic-embed-text) ──► Chroma (persistent)
                                                                  │
question ──► retrieve top-k chunks ◄──────────────────────────────┘
                     │
                     ▼
        Ollama LLM (answers only from context) ──► streamed answer + sources
```

## Stack

| Layer | Tech |
|---|---|
| LLM | Ollama · `llama3.2:3b` by default (any pulled model, e.g. `mistral-small3.2:24b`) |
| Embeddings | Ollama · `nomic-embed-text` |
| Orchestration | LangChain (loaders, text splitter, prompt chain) |
| Vector store | Chroma, persisted to `./chroma_db` |
| UI | Streamlit |

## Run it

**You need:** Python 3.10+ and [Ollama](https://ollama.com) running.

```bash
ollama pull llama3.2:3b
ollama pull nomic-embed-text

git clone https://github.com/Nanthu-FS/rag_app.git
cd rag_app
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
streamlit run app.py            # http://localhost:8501
```

On Windows you can also double-click `run.bat`.

## Using it

1. In the sidebar, pick the LLM, the embedding model and how many chunks to retrieve (top-k).
2. Upload one or more documents and click **Ingest Documents**.
3. Ask questions in the chat box.
4. Expand **Sources** under any answer to see the passages it used.

**Clear chat** resets the conversation. **Reset index** deletes the vector store.

## Limits and next steps

- Fixed-size chunking can split tables and headings. Structure-aware chunking would improve answers on long reports.
- Next: hybrid search (BM25 + vectors), a re-ranker, and a small evaluation set to measure answer quality.

## What I learned

<!-- Optional: 2 or 3 lines in your own words. -->
