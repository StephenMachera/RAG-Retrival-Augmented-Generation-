# 🚀 Retrieval-Augmented Generation (RAG) Learning Journey

Welcome to my step-by-step engineering roadmap to mastering Retrieval-Augmented Generation (RAG). This repository documents my progression from core mathematical and machine learning prerequisites up to production-grade architectures.

The goal of this project is to move past treating AI frameworks as "black boxes" and instead deeply understand data ingestion, vector geometry, semantic retrieval, and prompt orchestration.

---

## 🛠️ Tech Stack & Workspace

- **IDE:** VS Code
- **Language:** Python 3.11+
- **Environment Management:** Pipenv (`Pipfile`, `Pipfile.lock`)
- **Core ML Libraries:** PyTorch, Transformers (Hugging Face)
- **Orchestration & Storage:** (To be populated in later phases—e.g., LlamaIndex/LangChain, ChromaDB)

---

## 🗺️ The Roadmap Scorecard

### 🟩 Phase 0: Foundations & Vector Refresher (Current Phase)
*Focus: Removing friction by cementing the core mathematical and spatial concepts behind semantic search.*
- [ ] Understand dot products, vector norms, and the **Cosine Similarity** formula.
- [ ] Develop spatial intuition for high-dimensional text embeddings.
- [ ] Understand how transformer layers create contextualized token representations.
- [ ] Apply **Mean Pooling** manually to extract sentence-level tensors.
- [ ] **Exercise:** Write a raw PyTorch script to extract embeddings using Hugging Face models and manually compute cosine similarity scores between similar and unrelated sentences.

### ⬜ Phase 1: Ingestion, Chunking, & Parsing
*Focus: Building robust pipelines to handle messy real-world documents.*
- [ ] Learn document parsing strategies for different file types (PDF, Markdown, TXT).
- [ ] Master text chunking mechanics: sliding windows, token-based chunking, and semantic chunking.
- [ ] Abstract the raw pooling layer code into a reusable embedding module.

### ⬜ Phase 2: Vector Databases & Storage
*Focus: Managing memory at scale.*
- [ ] Transition from memory-resident lists to specialized vector stores (e.g., ChromaDB, FAISS).
- [ ] Understand vector indexing methodologies (HNSW, IVF) and metadata filtering.
- [ ] Implement CRUD operations inside a local vector database.

### ⬜ Phase 3: Retrieval Optimization & Reranking
*Focus: Maximizing context quality before it hits the LLM.*
- [ ] Isolate and debug retrieval accuracy using similarity scoring thresholds.
- [ ] Implement advanced retrieval techniques (e.g., Query Rewriting, Cross-Encoder Reranking).

### ⬜ Phase 4: Prompt Augmentation & Generation
*Focus: The final synthesis.*
- [ ] Connect the dynamic retrieval pipeline to a Large Language Model (local via Ollama or cloud via OpenAI/Anthropic APIs).
- [ ] Design robust system prompts that strictly constrain the model to the retrieved context (preventing hallucinations).

### ⬜ Phase 5: Evaluation & Production Engineering
*Focus: Testing and scaling.*
- [ ] Quantify RAG performance using validation frameworks (e.g., Ragas, TruLens).
- [ ] Set up clean logging, error handling, and latency optimizations.