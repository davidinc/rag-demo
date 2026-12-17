# Code Your First RAG Chatbot From Scratch

| Notebook | What you learn |
|---|---|
| `01_simple_rag_full_context.ipynb` | Simplest "RAG": put a whole document in the system prompt |
| `02_keyword_search_rag.ipynb` | Retrieve relevant rows from a CSV with plain-Python keyword search |
| `03_vector_db_rag_qdrant.ipynb` | Full pipeline: 5 PDFs → chunks → embeddings → Qdrant → LLM, plus a Gradio chat UI |

## Setup (with [uv](https://docs.astral.sh/uv/))

```bash
# 1. Install uv (if you don't have it)
curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. Install all dependencies into .venv
uv sync

# 3. Add your OpenRouter API key (get one at https://openrouter.ai/keys)
cp .env.example .env
# then edit .env and paste your key
```

Open the notebooks in VS Code and select the `.venv` kernel,
or run `uv run --with jupyter jupyter lab`.

## Data

All data is fictional ("The AI Bit"), so the LLM can't know it in advance:

- `data/the_ai_bit_employee_handbook.txt` – used in notebook 1
- `data/it_helpdesk_faq.csv` – used in notebook 2
- `data/policies/*.pdf` – 5 policy manuals used in notebook 3
