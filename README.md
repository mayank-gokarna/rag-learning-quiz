# RAG Learning Quiz 📚

A mobile-friendly quiz app for learning **Retrieval-Augmented Generation (RAG)** at an advanced, production level. It runs in your phone's browser and can be installed to your home screen (PWA). No build step and no dependencies.

## What's inside
**RAG Advanced Assessment**: 50 scenario-based questions, ordered from fundamentals to production design:

| Topic | Covers |
|---|---|
| Fundamentals | RAG vs fine-tuning, pipeline stages, RAG vs long context |
| Ingestion & Chunking | chunk size, structure-aware chunking, overlap, parent-child, table parsing, contextual enrichment |
| Embeddings | model compatibility, similarity metrics, truncation, hybrid for identifiers, memory sizing |
| Vector Search | HNSW tuning, quantisation, metadata filtering, ANN recall |
| Retrieval | RRF fusion, cross-encoder reranking, query rewriting, HyDE, multi-hop, MMR, top-k |
| Generation | lost in the middle, grounded prompting, citations, faithfulness |
| Evaluation | retrieval vs generation failures, recall@k/MRR/nDCG, faithfulness vs correctness, golden sets in CI, LLM-as-judge |
| Production | deletes and sync, blue/green re-indexing, tracing, latency, semantic caching |
| Security | permission-aware retrieval, prompt injection, embedding sensitivity, multi-tenancy |
| Advanced RAG | GraphRAG and global questions, agentic RAG, an end-to-end capstone design |

- Single-answer, True/False and multi-select questions
- A detailed explanation, DevOps analogy and key takeaway after every answer
- No timer, and progress is saved so you can resume later
- Results include per-topic scores, the topics to study next, and a readiness level
- Dark mode, and it works offline after the first load

## Run it on your phone
1. In this repo on GitHub, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
3. After a minute your app is live at `https://mayank-gokarna.github.io/rag-learning-quiz/`.
4. Open that link on your phone.
   - **Android (Chrome):** menu ⋮ → **Add to Home screen** / **Install app**
   - **iPhone (Safari):** Share button → **Add to Home Screen**

## Run locally
```bash
python3 -m http.server 8000
```
Then open http://localhost:8000.

## Add or edit questions
Questions live in `rag-questions.js`. Each one looks like this:
```js
{
  topic: "Retrieval", type: "multi",       // type: "mc" | "tf" | "multi"
  q: "Question text with `code`",
  options: ["...", "...", "..."],
  answer: [0, 2],                          // index, or an array for "multi"
  explain: "Why. **Bold** and `code` are supported.",
  takeaway: "One-line lesson."
}
```
