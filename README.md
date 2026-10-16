# 🎌 Anime Recommender System (LLMOps)

An **LLM-powered anime recommendation system** that understands natural-language preferences
("light-hearted anime with school settings") and returns grounded recommendations with plot
summaries and explanations — built as a two-stage pipeline: an **offline index builder** and an
**online RetrievalQA serving layer**, designed to grow into a full LLMOps deployment
(Docker → Kubernetes).

---

## 📌 Project Overview

Instead of keyword matching, the system converts anime titles, synopses, and genres into
vector embeddings and retrieves semantically similar titles for a user's query. A Groq-hosted
LLM then turns those retrieved titles into structured, human-readable recommendations — with
an explicit instruction to never fabricate information.

---

## ✨ Features

- Natural-language preference queries ("dark fantasy with great world-building")
- Semantic search over anime synopses using ChromaDB
- Grounded LLM recommendations — retrieved context only, no hallucinated titles
- Modular pipeline: `data_loader` → `vector_store` → `recommender` → `prompt_template`
- Streamlit web UI with a cached pipeline for fast repeat queries
- Structured logging and custom exception handling throughout

---

## 🏗️ System Architecture

### Stage 1 — Offline index build (`pipeline/build_pipeline.py`)

```
anime_with_synopsis.csv
        ↓
AnimeDataLoader (pandas)
  - validates columns: Name, Genres, sypnopsis
  - merges into "Title: ... Overview: ... Genres: ..." (combined_info)
        ↓
anime_updated.csv
        ↓
CSVLoader → CharacterTextSplitter (chunk_size=1000)
        ↓
HuggingFaceEmbeddings (all-MiniLM-L6-v2)
        ↓
Chroma (persisted to chroma_db/)
```

### Stage 2 — Online serving (`pipeline/pipeline.py` + `app/app.py`)

```
User query (Streamlit)
        ↓
Chroma retriever (loads persisted chroma_db)
        ↓
LangChain RetrievalQA ("stuff" chain)
  + custom anime prompt template
  + ChatGroq (llama-3.1-8b-instant, temperature=0)
        ↓
Exactly 3 recommendations:
  1. Title
  2. Plot summary (2–3 sentences)
  3. Why it matches your preferences
```

---

## 🛠️ Tech Stack

| Component | Technology |
| --- | --- |
| Data processing | pandas |
| Document loading | LangChain `CSVLoader` |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` (HuggingFace) |
| Vector store | ChromaDB (persistent) |
| RAG framework | LangChain `RetrievalQA` |
| LLM | Groq `llama-3.1-8b-instant` |
| UI | Streamlit |
| Configuration | python-dotenv |
| Logging / Errors | Custom logger + `CustomException` |

---

## 📁 Project Structure

```
ANIME-RECOMMENDER-SYSTEM-LLMOPS/
├── app/
│   └── app.py                  # Streamlit UI (cached pipeline, query input)
├── pipeline/
│   ├── build_pipeline.py       # One-time index builder (data → Chroma)
│   └── pipeline.py             # AnimeRecommendationPipeline (serving)
├── src/
│   ├── data_loader.py          # AnimeDataLoader: CSV validation + combined_info
│   ├── vector_store.py         # VectorStoreBuilder: embed + persist to Chroma
│   ├── recommender.py          # AnimeRecommender: RetrievalQA + Groq LLM
│   └── prompt_template.py      # Custom prompt (3 titles, no fabrication)
├── config/
│   └── config.py               # GROQ_API_KEY, MODEL_NAME
├── utils/
│   ├── logger.py               # Structured logging
│   └── custom_exception.py     # Custom exception wrapper
├── data/                       # anime_with_synopsis.csv, anime_updated.csv
├── chroma_db/                  # Built vector index (generated — see note below)
├── requirements.txt
├── setup.py
├── Dockerfile                  # ⏳ LLMOps roadmap
└── llmops-k8s.yaml             # ⏳ LLMOps roadmap
```

> ⚠️ **Repo hygiene note:** `chroma_db/`, `__pycache__/`, and the empty `Dockerfile` /
> `llmops-k8s.yaml` placeholders are currently committed. Recommended cleanup: rebuild the
> index in CI/on first run, add these to `.gitignore`, and implement the Docker + K8s
> manifests per the roadmap below.

---

## ⚙️ Environment Variables

Create a `.env` file in the root directory:

```
GROQ_API_KEY=<redacted>
```

Get a free key at [console.groq.com](https://console.groq.com).

---

## 🚀 Setup & Installation

### 1. Clone the repository

```
git clone https://github.com/zainsardar0/ANIME-RECOMMENDER-SYSTEM-LLMOPS.git
cd ANIME-RECOMMENDER-SYSTEM-LLMOPS
```

### 2. Create a virtual environment and install dependencies

```
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

pip install -r requirements.txt
pip install -e .
```

### 3. Add your API key

Create the `.env` file as shown above.

### 4. Build the vector index (one-time)

```
python pipeline/build_pipeline.py
```

This processes the CSV and persists the Chroma index to `chroma_db/`.

### 5. Run the app

```
streamlit run app/app.py
```

Open the app at `http://localhost:8501` and describe the anime you're in the mood for.

---

## 🔍 How Recommendations Work

1. **Preprocessing** — pandas merges each anime's title, synopsis, and genres into a single
   `combined_info` text field.
2. **Embedding** — the text is chunked and embedded with `all-MiniLM-L6-v2`, then stored in
   a persistent ChromaDB collection.
3. **Retrieval** — at query time, Chroma returns the most semantically similar anime entries.
4. **Generation** — a `RetrievalQA` chain feeds the retrieved context and the user's query
   into Groq's LLaMA 3.1 8B with a custom prompt template.
5. **Structured output** — the prompt enforces exactly 3 titles, each with a plot summary and
   a "why this matches" explanation, and instructs the model to say "I don't know" rather
   than invent titles.

---

## 🧠 What I Learned

- Designing a two-stage ML pipeline (offline build vs. online serving)
- Semantic search with embeddings + ChromaDB instead of keyword matching
- Prompt engineering for constrained, structured LLM output
- Building a clean, modular project layout (`src/`, `pipeline/`, `config/`, `utils/`)
- The LLMOps mindset: separating data pipelines from serving pipelines

---

## 🚧 LLMOps Roadmap

- [ ] Real `Dockerfile` + `llmops-k8s.yaml` (containerize & deploy to Kubernetes)
- [ ] Remove `chroma_db/` from git; rebuild index in CI or on first run
- [ ] CI pipeline (GitHub Actions): lint, index-build smoke test
- [ ] Recommendation quality eval: precision@k on held-out user preference sets
- [ ] Hybrid search (keyword + semantic) and reranking
- [ ] Feedback loop: 👍/👎 on recommendations → re-rank and personalize
- [ ] User profiles and watch-history-aware recommendations

---

## 👤 Author

**Muhammad Zain Ul Abideen**

- GitHub: [@zainsardar0](https://github.com/zainsardar0)
- LinkedIn: [Muhammad Zain](https://www.linkedin.com/in/muhammad-zain-ul-abideen-5a3b3b29b/)

---

## 📄 License

This project is open source and available under the MIT License.
