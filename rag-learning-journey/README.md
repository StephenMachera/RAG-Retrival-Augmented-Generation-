# RAG Learning Journey

A structured, project-based path through Retrieval-Augmented Generation (RAG) — from embedding fundamentals to advanced, research-grade architectures. This repo documents my progress, code, and experiments as I build a solid, ML-grounded understanding of RAG.

## Why this repo exists

Most RAG tutorials teach you to wire together an embedding model, a vector database, and an LLM call without explaining *why* any of it works. This journey goes deeper — treating RAG as an applied ML discipline: understanding embeddings, retrieval algorithms, evaluation methodology, and failure modes, not just the plumbing.

## Roadmap

| Phase | Topic | Status |
|-------|-------|--------|
| 0 | Refresher — vectors, cosine similarity, embedding intuition | ✅ Done |
| 1 | Embeddings & Semantic Search | 🔄 In progress |
| 2 | Vector Databases & Retrieval at Scale | ⬜ Not started |
| 3 | Generation & Prompting | ⬜ Not started |
| 4 | Evaluation & Improvement | ⬜ Not started |
| 5 | Advanced RAG Architectures | ⬜ Not started |
| — | Final Project | ⬜ Not started |

Each phase pairs core concepts with a hands-on mini-project before moving to the next.

## Repo structure

```
rag-learning-journey/
├── phase0-refresher/       # Vector math, embedding intuition, warm-up exercise
├── phase1-embeddings/      # Semantic search from scratch (NumPy) + sentence-transformers
├── phase2-vector-db/       # FAISS, HNSW, hybrid search (BM25 + vectors)
├── phase3-generation/      # End-to-end RAG pipeline with prompt design
├── phase4-evaluation/      # Retrieval/generation metrics, re-ranking, query transforms
├── phase5-advanced/        # Agentic RAG, Graph RAG experiments
├── final-project/          # Capstone combining all phases
└── README.md
```

## Tech stack

- **Language:** Python
- **Embeddings:** sentence-transformers (MiniLM, BGE, E5)
- **Vector search:** NumPy (from scratch) → FAISS → Chroma/Qdrant
- **Keyword search:** rank_bm25
- **LLM:** Claude API, OpenAI
- **Evaluation:** custom metrics (recall@k, precision@k, NDCG) + LLM-as-judge for faithfulness/relevance

## Getting started

```bash
git clone https://github.com/stephen-nyansoho-machera/RAG-Retrival-Augmented-Generation-.git
cd rag-learning-journey
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Each phase folder contains its own notes and runnable scripts — see the README inside each for specifics.

## Progress notes

I'm logging key takeaways, experiment results, and before/after evaluation numbers as I go, mainly inside each phase folder. The goal by the end is a final project with real data, a proper evaluation suite, and at least one advanced retrieval technique — something that stands on its own as a portfolio piece.

## Author

**Stephen Nyansoho Machera**
Computer Science student specializing in Machine Learning.