# Retrieval-Augmented Generation (RAG) Interview Questions & Answers

> A curated, in-depth list of Retrieval-Augmented Generation interview questions covering RAG Fundamentals, Knowledge Base & Data Ingestion, Chunking Strategies, Embeddings, Retrieval Systems, Query Transformation, Re-ranking, Vector Databases & ANN Search, Prompt Engineering & Generation, Retrieval Metrics & Evaluation, RAGAS & End-to-End Evaluation, Production RAG, and Advanced RAG & System Design — each with a clear explanation and Python code example where applicable.

---

### Table of Contents

<details open>
<summary>
Hide/Show table of contents
</summary>

| No. | Questions |
| --- | --------- |
|     | **RAG Fundamentals** |
| 1 | [What is Retrieval-Augmented Generation (RAG)?](#what-is-retrieval-augmented-generation-rag) |
| 2 | [Why do we need RAG when LLMs are already powerful?](#why-do-we-need-rag-when-llms-are-already-powerful) |
| 3 | [Is RAG still relevant in the era of long-context LLMs?](#is-rag-still-relevant-in-the-era-of-long-context-llms) |
| 4 | [Explain the Retrieval, Augmentation, and Generation stages.](#explain-the-retrieval-augmentation-and-generation-stages) |
| 5 | [Explain the end-to-end workflow of a RAG system.](#explain-the-end-to-end-workflow-of-a-rag-system) |
| 6 | [How does RAG reduce hallucinations?](#how-does-rag-reduce-hallucinations) |
| 7 | [Why can hallucinations still occur in RAG systems?](#why-can-hallucinations-still-occur-in-rag-systems) |
| 8 | [What are the major limitations of RAG?](#what-are-the-major-limitations-of-rag) |
| 9 | [Compare RAG and Fine-Tuning.](#compare-rag-and-fine-tuning) |
| 10 | [Compare RAG and Long-Context LLMs.](#compare-rag-and-long-context-llms) |
| 11 | [When would you choose RAG over fine-tuning?](#when-would-you-choose-rag-over-fine-tuning) |
| 12 | [When would you combine RAG and fine-tuning?](#when-would-you-combine-rag-and-fine-tuning) |
| 13 | [What are the major components of a production RAG system?](#what-are-the-major-components-of-a-production-rag-system) |
| 14 | [What are common failure points in a RAG pipeline?](#what-are-common-failure-points-in-a-rag-pipeline) |
| 15 | [What metrics define a successful RAG implementation?](#what-metrics-define-a-successful-rag-implementation) |
|     | **Knowledge Base & Data Ingestion** |
| 16 | [Explain the indexing process in a RAG pipeline.](#explain-the-indexing-process-in-a-rag-pipeline) |
| 17 | [How do you build a knowledge base for RAG?](#how-do-you-build-a-knowledge-base-for-rag) |
| 18 | [How do you process PDFs for RAG?](#how-do-you-process-pdfs-for-rag) |
| 19 | [How do you handle scanned PDFs and OCR?](#how-do-you-handle-scanned-pdfs-and-ocr) |
| 20 | [How do you process tables and figures during ingestion?](#how-do-you-process-tables-and-figures-during-ingestion) |
| 21 | [How do you ingest website content into a RAG system?](#how-do-you-ingest-website-content-into-a-rag-system) |
| 22 | [How do you process emails and support tickets?](#how-do-you-process-emails-and-support-tickets) |
| 23 | [What role does metadata play in retrieval?](#what-role-does-metadata-play-in-retrieval) |
| 24 | [How do you enrich documents before indexing?](#how-do-you-enrich-documents-before-indexing) |
| 25 | [How do you detect duplicate content?](#how-do-you-detect-duplicate-content) |
| 26 | [How do you maintain knowledge freshness?](#how-do-you-maintain-knowledge-freshness) |
| 27 | [What is incremental indexing?](#what-is-incremental-indexing) |
| 28 | [How do you handle document updates and deletions?](#how-do-you-handle-document-updates-and-deletions) |
| 29 | [How do you process multilingual content?](#how-do-you-process-multilingual-content) |
| 30 | [How do you validate knowledge base quality?](#how-do-you-validate-knowledge-base-quality) |
|     | **Chunking Strategies** |
| 31 | [Why is chunking important in RAG?](#why-is-chunking-important-in-rag) |
| 32 | [How do you choose chunk size?](#how-do-you-choose-chunk-size) |
| 33 | [What happens when chunks are too large?](#what-happens-when-chunks-are-too-large) |
| 34 | [What happens when chunks are too small?](#what-happens-when-chunks-are-too-small) |
| 35 | [What is chunk overlap?](#what-is-chunk-overlap) |
| 36 | [What is character overlap vs token overlap?](#what-is-character-overlap-vs-token-overlap) |
| 37 | [What is fixed-size chunking?](#what-is-fixed-size-chunking) |
| 38 | [What is recursive chunking?](#what-is-recursive-chunking) |
| 39 | [What is semantic chunking?](#what-is-semantic-chunking) |
| 40 | [What are the advantages of semantic chunking?](#what-are-the-advantages-of-semantic-chunking) |
| 41 | [What are the disadvantages of semantic chunking?](#what-are-the-disadvantages-of-semantic-chunking) |
| 42 | [What are chunk enhancement techniques?](#what-are-chunk-enhancement-techniques) |
| 43 | [What are contextual chunk headers?](#what-are-contextual-chunk-headers) |
| 44 | [How does chunking affect retrieval quality?](#how-does-chunking-affect-retrieval-quality) |
| 45 | [How would you chunk PDFs containing tables and figures?](#how-would-you-chunk-pdfs-containing-tables-and-figures) |
| 46 | [How would you chunk source code?](#how-would-you-chunk-source-code) |
| 47 | [How would you chunk legal documents?](#how-would-you-chunk-legal-documents) |
| 48 | [How do you evaluate chunking effectiveness?](#how-do-you-evaluate-chunking-effectiveness) |
|     | **Embeddings** |
| 49 | [What are embeddings?](#what-are-embeddings) |
| 50 | [How are embeddings generated?](#how-are-embeddings-generated) |
| 51 | [Why are embeddings critical in RAG?](#why-are-embeddings-critical-in-rag) |
| 52 | [What is semantic similarity?](#what-is-semantic-similarity) |
| 53 | [What are dense embeddings?](#what-are-dense-embeddings) |
| 54 | [What are sparse embeddings?](#what-are-sparse-embeddings) |
| 55 | [What is hybrid retrieval using sparse and dense vectors?](#what-is-hybrid-retrieval-using-sparse-and-dense-vectors) |
| 56 | [What is cosine similarity?](#what-is-cosine-similarity) |
| 57 | [What is Euclidean distance?](#what-is-euclidean-distance) |
| 58 | [What is dot-product similarity?](#what-is-dot-product-similarity) |
| 59 | [How do you choose an embedding model?](#how-do-you-choose-an-embedding-model) |
| 60 | [What factors influence embedding quality?](#what-factors-influence-embedding-quality) |
| 61 | [What is embedding dimensionality?](#what-is-embedding-dimensionality) |
| 62 | [What are multilingual embeddings?](#what-are-multilingual-embeddings) |
| 63 | [How do embeddings handle synonyms?](#how-do-embeddings-handle-synonyms) |
| 64 | [How can fine-tuning embedding models improve retrieval?](#how-can-fine-tuning-embedding-models-improve-retrieval) |
| 65 | [How do you evaluate embedding quality?](#how-do-you-evaluate-embedding-quality) |
| 66 | [When should you fine-tune embeddings?](#when-should-you-fine-tune-embeddings) |
|     | **Retrieval Systems** |
| 67 | [Explain the retrieval process step-by-step.](#explain-the-retrieval-process-step-by-step) |
| 68 | [What are the common retrieval approaches?](#what-are-the-common-retrieval-approaches) |
| 69 | [What is semantic retrieval?](#what-is-semantic-retrieval) |
| 70 | [What is keyword retrieval?](#what-is-keyword-retrieval) |
| 71 | [What is BM25?](#what-is-bm25) |
| 72 | [Compare BM25 and semantic search.](#compare-bm25-and-semantic-search) |
| 73 | [What is hybrid search?](#what-is-hybrid-search) |
| 74 | [When should hybrid search be used instead of semantic search?](#when-should-hybrid-search-be-used-instead-of-semantic-search) |
| 75 | [How does hybrid search work in RAG?](#how-does-hybrid-search-work-in-rag) |
| 76 | [What causes poor retrieval performance?](#what-causes-poor-retrieval-performance) |
| 77 | [What happens with a weak retriever?](#what-happens-with-a-weak-retriever) |
| 78 | [What are retrieval failures?](#what-are-retrieval-failures) |
| 79 | [How do you choose Top-K retrieval values?](#how-do-you-choose-top-k-retrieval-values) |
| 80 | [How do you balance relevance and diversity in retrieval?](#how-do-you-balance-relevance-and-diversity-in-retrieval) |
| 81 | [What is metadata filtering?](#what-is-metadata-filtering) |
| 82 | [How do sparse embeddings improve keyword matching?](#how-do-sparse-embeddings-improve-keyword-matching) |
| 83 | [How do you retrieve structured and unstructured data together?](#how-do-you-retrieve-structured-and-unstructured-data-together) |
| 84 | [How do you retrieve from Knowledge Graphs and documents simultaneously?](#how-do-you-retrieve-from-knowledge-graphs-and-documents-simultaneously) |
| 85 | [How do you retrieve from multiple data sources?](#how-do-you-retrieve-from-multiple-data-sources) |
| 86 | [How do you scale retrieval systems?](#how-do-you-scale-retrieval-systems) |
| 87 | [What are retrieval bottlenecks?](#what-are-retrieval-bottlenecks) |
| 88 | [How do you debug retrieval quality issues?](#how-do-you-debug-retrieval-quality-issues) |
| 89 | [How do you improve retrieval precision?](#how-do-you-improve-retrieval-precision) |
| 90 | [How do you improve retrieval recall?](#how-do-you-improve-retrieval-recall) |
| 91 | [How do you evaluate retrieval quality?](#how-do-you-evaluate-retrieval-quality) |
|     | **Query Transformation** |
| 92 | [How do you handle ambiguous or vague user queries?](#how-do-you-handle-ambiguous-or-vague-user-queries) |
| 93 | [What is query transformation?](#what-is-query-transformation) |
| 94 | [Why is query transformation important?](#why-is-query-transformation-important) |
| 95 | [What is query rewriting?](#what-is-query-rewriting) |
| 96 | [What is query expansion?](#what-is-query-expansion) |
| 97 | [What is query decomposition?](#what-is-query-decomposition) |
| 98 | [What is multi-query retrieval?](#what-is-multi-query-retrieval) |
| 99 | [What is self-query retrieval?](#what-is-self-query-retrieval) |
| 100 | [Explain how HyDE works.](#explain-how-hyde-works) |
| 101 | [What are the advantages of HyDE?](#what-are-the-advantages-of-hyde) |
| 102 | [What are the limitations of HyDE?](#what-are-the-limitations-of-hyde) |
| 103 | [Explain how HyPE works.](#explain-how-hype-works) |
| 104 | [Compare HyPE and HyDE.](#compare-hype-and-hyde) |
| 105 | [Which pre-retrieval enhancement technique minimises latency?](#which-pre-retrieval-enhancement-technique-minimises-latency) |
| 106 | [How do you evaluate query transformation quality?](#how-do-you-evaluate-query-transformation-quality) |
|     | **Re-ranking** |
| 107 | [Why is re-ranking important after document retrieval?](#why-is-re-ranking-important-after-document-retrieval) |
| 108 | [What is re-ranking in RAG?](#what-is-re-ranking-in-rag) |
| 109 | [How does re-ranking differ from retrieval?](#how-does-re-ranking-differ-from-retrieval) |
| 110 | [What are the advantages of re-ranking?](#what-are-the-advantages-of-re-ranking) |
| 111 | [What are the disadvantages of re-ranking?](#what-are-the-disadvantages-of-re-ranking) |
| 112 | [What are the different types of re-ranker models?](#what-are-the-different-types-of-re-ranker-models) |
| 113 | [What is a cross-encoder?](#what-is-a-cross-encoder) |
| 114 | [What is a bi-encoder?](#what-is-a-bi-encoder) |
| 115 | [Why are cross-encoders typically used for re-ranking?](#why-are-cross-encoders-typically-used-for-re-ranking) |
| 116 | [What are instruction-following re-rankers?](#what-are-instruction-following-re-rankers) |
| 117 | [How does re-ranking reduce retrieval noise?](#how-does-re-ranking-reduce-retrieval-noise) |
| 118 | [When should re-ranking be skipped?](#when-should-re-ranking-be-skipped) |
| 119 | [How do you optimise re-ranking latency?](#how-do-you-optimise-re-ranking-latency) |
| 120 | [What challenges do re-rankers face in production?](#what-challenges-do-re-rankers-face-in-production) |
| 121 | [How do you evaluate re-ranking effectiveness?](#how-do-you-evaluate-re-ranking-effectiveness) |
|     | **Vector Databases & ANN Search** |
| 122 | [What is a vector database?](#what-is-a-vector-database) |
| 123 | [Why can't traditional databases efficiently perform vector search?](#why-cant-traditional-databases-efficiently-perform-vector-search) |
| 124 | [What is Approximate Nearest Neighbour (ANN) search?](#what-is-approximate-nearest-neighbour-ann-search) |
| 125 | [Explain the role of ANN algorithms in RAG retrieval.](#explain-the-role-of-ann-algorithms-in-rag-retrieval) |
| 126 | [Explain the step-by-step working of ANN search.](#explain-the-step-by-step-working-of-ann-search) |
| 127 | [Explain HNSW indexing.](#explain-hnsw-indexing) |
| 128 | [Explain IVF indexing.](#explain-ivf-indexing) |
| 129 | [Explain Product Quantisation (PQ).](#explain-product-quantisation-pq) |
| 130 | [What is vector compression?](#what-is-vector-compression) |
| 131 | [What distance metrics are commonly used in vector databases?](#what-distance-metrics-are-commonly-used-in-vector-databases) |
| 132 | [Why is cosine similarity preferred in vector search?](#why-is-cosine-similarity-preferred-in-vector-search) |
| 133 | [What is metadata filtering in vector databases?](#what-is-metadata-filtering-in-vector-databases) |
| 134 | [How do vector databases scale to billions of vectors?](#how-do-vector-databases-scale-to-billions-of-vectors) |
| 135 | [Compare OpenSearch and dedicated vector databases.](#compare-opensearch-and-dedicated-vector-databases) |
| 136 | [How do you monitor vector database performance?](#how-do-you-monitor-vector-database-performance) |
|     | **Prompt Engineering & Generation** |
| 137 | [How is prompting different in a RAG system?](#how-is-prompting-different-in-a-rag-system) |
| 138 | [How is a RAG prompt structured?](#how-is-a-rag-prompt-structured) |
| 139 | [How do you inject retrieved context into prompts?](#how-do-you-inject-retrieved-context-into-prompts) |
| 140 | [What is prompt grounding?](#what-is-prompt-grounding) |
| 141 | [How do you reduce hallucinations using prompts?](#how-do-you-reduce-hallucinations-using-prompts) |
| 142 | [How do you handle conflicting retrieved documents?](#how-do-you-handle-conflicting-retrieved-documents) |
| 143 | [How do you handle missing information in retrieved context?](#how-do-you-handle-missing-information-in-retrieved-context) |
| 144 | [What is answer synthesis?](#what-is-answer-synthesis) |
| 145 | [What is citation-aware prompting?](#what-is-citation-aware-prompting) |
| 146 | [Compare reasoning and non-reasoning LLMs for RAG.](#compare-reasoning-and-non-reasoning-llms-for-rag) |
| 147 | [What happens with a weak generator LLM?](#what-happens-with-a-weak-generator-llm) |
| 148 | [How do you evaluate generated answer quality?](#how-do-you-evaluate-generated-answer-quality) |
|     | **Retrieval Metrics & Evaluation** |
| 149 | [What are the key metrics for evaluating retrieval quality?](#what-are-the-key-metrics-for-evaluating-retrieval-quality) |
| 150 | [What is Precision@K?](#what-is-precisionk) |
| 151 | [What is Recall@K?](#what-is-recallk) |
| 152 | [What is Mean Reciprocal Rank (MRR)?](#what-is-mean-reciprocal-rank-mrr) |
| 153 | [What is MAP (Mean Average Precision)?](#what-is-map-mean-average-precision) |
| 154 | [What is NDCG?](#what-is-ndcg) |
| 155 | [Compare Precision@K and Recall@K.](#compare-precisionk-and-recallk) |
| 156 | [Why is MRR unsuitable when multiple relevant chunks exist?](#why-is-mrr-unsuitable-when-multiple-relevant-chunks-exist) |
| 157 | [How does MAP address MRR limitations?](#how-does-map-address-mrr-limitations) |
| 158 | [Compare order-aware and order-unaware retrieval metrics.](#compare-order-aware-and-order-unaware-retrieval-metrics) |
| 159 | [What is Context Precision?](#what-is-context-precision) |
| 160 | [How does Context Precision differ from Precision@K?](#how-does-context-precision-differ-from-precisionk) |
| 161 | [What is Context Recall?](#what-is-context-recall) |
| 162 | [How does Context Recall differ from traditional Recall?](#how-does-context-recall-differ-from-traditional-recall) |
| 163 | [What is Context Relevancy?](#what-is-context-relevancy) |
| 164 | [Why is Context Relevancy considered a reference-free metric?](#why-is-context-relevancy-considered-a-reference-free-metric) |
| 165 | [What are common causes of low Context Precision?](#what-are-common-causes-of-low-context-precision) |
| 166 | [What are common causes of low Context Recall?](#what-are-common-causes-of-low-context-recall) |
| 167 | [Why optimise both Context Precision and Context Recall?](#why-optimise-both-context-precision-and-context-recall) |
| 168 | [What is Faithfulness?](#what-is-faithfulness) |
| 169 | [How does Faithfulness assess generator quality?](#how-does-faithfulness-assess-generator-quality) |
| 170 | [Compare Faithfulness and Context Precision.](#compare-faithfulness-and-context-precision) |
| 171 | [What is Response Relevancy?](#what-is-response-relevancy) |
| 172 | [How does Response Relevancy differ from Context Relevancy?](#how-does-response-relevancy-differ-from-context-relevancy) |
| 173 | [Why do you need both Faithfulness and Response Relevancy?](#why-do-you-need-both-faithfulness-and-response-relevancy) |
|     | **RAGAS & End-to-End Evaluation** |
| 174 | [What is RAGAS?](#what-is-ragas) |
| 175 | [How does RAGAS evaluate retrieval quality?](#how-does-ragas-evaluate-retrieval-quality) |
| 176 | [How does RAGAS evaluate generation quality?](#how-does-ragas-evaluate-generation-quality) |
| 177 | [What is Groundedness?](#what-is-groundedness) |
| 178 | [What is Hallucination Rate?](#what-is-hallucination-rate) |
| 179 | [What is LLM-as-Judge?](#what-is-llm-as-judge) |
| 180 | [How do you build evaluation datasets for RAG?](#how-do-you-build-evaluation-datasets-for-rag) |
| 181 | [How do you perform offline evaluation?](#how-do-you-perform-offline-evaluation) |
| 182 | [How do you perform online evaluation?](#how-do-you-perform-online-evaluation) |
| 183 | [How do you benchmark a RAG system?](#how-do-you-benchmark-a-rag-system) |
|     | **Production RAG** |
| 184 | [What strategies reduce latency in RAG systems?](#what-strategies-reduce-latency-in-rag-systems) |
| 185 | [How do you deploy a RAG system in production?](#how-do-you-deploy-a-rag-system-in-production) |
| 186 | [How do you implement document-level security?](#how-do-you-implement-document-level-security) |
| 187 | [How do you secure enterprise knowledge bases?](#how-do-you-secure-enterprise-knowledge-bases) |
| 188 | [How do you handle sensitive enterprise documents?](#how-do-you-handle-sensitive-enterprise-documents) |
| 189 | [How do you scale a RAG system?](#how-do-you-scale-a-rag-system) |
| 190 | [How do you optimise embedding costs?](#how-do-you-optimise-embedding-costs) |
| 191 | [How do you optimise LLM costs?](#how-do-you-optimise-llm-costs) |
| 192 | [What is semantic caching?](#what-is-semantic-caching) |
| 193 | [How do you support real-time document ingestion?](#how-do-you-support-real-time-document-ingestion) |
| 194 | [What are common production failures in RAG?](#what-are-common-production-failures-in-rag) |
| 195 | [How do you monitor a production RAG system?](#how-do-you-monitor-a-production-rag-system) |
|     | **Advanced RAG & System Design** |
| 196 | [What is GraphRAG and when should it be used?](#what-is-graphrag-and-when-should-it-be-used) |
| 197 | [What is Agentic RAG?](#what-is-agentic-rag) |
| 198 | [What is Corrective RAG (CRAG)?](#what-is-corrective-rag-crag) |
| 199 | [What is Self-RAG?](#what-is-self-rag) |
| 200 | [What is Contextual Retrieval?](#what-is-contextual-retrieval) |
| 201 | [Design an enterprise-grade RAG platform.](#design-an-enterprise-grade-rag-platform) |
| 202 | [How would you improve retrieval precision from 60% to 90%?](#how-would-you-improve-retrieval-precision-from-60-to-90) |
|     | **FAANG-Level Advanced Questions** |
| 203 | [Explain the complete lifecycle of a RAG query end-to-end.](#explain-the-complete-lifecycle-of-a-rag-query-end-to-end) |
| 204 | [How would you design a RAG system for 100M documents?](#how-would-you-design-a-rag-system-for-100m-documents) |
| 205 | [How do you handle multi-hop reasoning questions?](#how-do-you-handle-multi-hop-reasoning-questions) |
| 206 | [How do you prevent prompt injection through retrieved documents?](#how-do-you-prevent-prompt-injection-through-retrieved-documents) |
| 207 | [How do you implement parent-document / small-to-big retrieval?](#how-do-you-implement-parent-document--small-to-big-retrieval) |
| 208 | [How do you handle conversational / multi-turn RAG?](#how-do-you-handle-conversational--multi-turn-rag) |
| 209 | [How do you decide when NOT to retrieve (adaptive RAG)?](#how-do-you-decide-when-not-to-retrieve-adaptive-rag) |
| 210 | [What are the most common RAG production issues and how do you resolve them?](#what-are-the-most-common-rag-production-issues-and-how-do-you-resolve-them) |

</details>

---

## RAG Fundamentals

1. ### What is Retrieval-Augmented Generation (RAG)?

   **RAG** is a hybrid architecture for knowledge-intensive tasks that combines a **retriever** with a **generator (LLM)**. The retriever finds relevant documents from an external knowledge base; the generator conditions on those documents to produce a grounded answer. The workflow has three stages — **retrieval** (find candidate chunks), **augmentation** (insert chunks into the prompt), and **generation** (the LLM produces a grounded answer using the prompt).

   The key insight: instead of relying solely on parametric knowledge baked into model weights, RAG injects **non-parametric knowledge** at inference time, so the model reasons over fresh, authoritative evidence.

   ```python
   # Minimal RAG loop with sentence-transformers + an LLM client
   from sentence_transformers import SentenceTransformer
   import numpy as np

   embedder = SentenceTransformer("all-MiniLM-L6-v2")

   # 1. Index (done once, offline)
   docs = ["Kafka retains messages on disk.", "RAG grounds LLMs in external data.",
           "HNSW is an ANN graph index."]
   doc_vecs = embedder.encode(docs, normalize_embeddings=True)

   # 2. Retrieve
   query = "How does RAG reduce hallucinations?"
   q_vec = embedder.encode([query], normalize_embeddings=True)[0]
   scores = doc_vecs @ q_vec                      # cosine sim (vectors normalized)
   top_idx = scores.argsort()[::-1][:2]
   context = "\n".join(docs[i] for i in top_idx)

   # 3. Augment + Generate
   prompt = f"Answer using only this context:\n{context}\n\nQuestion: {query}"
   # answer = llm.generate(prompt)
   ```

   **[⬆ Back to Top](#table-of-contents)**

2. ### Why do we need RAG when LLMs are already powerful?

   Pretrained LLMs have **fixed knowledge frozen at their training cut-off**. They hallucinate or omit domain-specific details because they cannot access proprietary or up-to-date data. RAG lets the LLM consult an external knowledge base at runtime, producing answers grounded in **current and proprietary** information. Concretely, RAG addresses four limitations of standalone LLMs:

   - **Knowledge staleness** — a model trained in 2024 cannot know about a policy released last week; RAG retrieves the new document.
   - **Hallucination** — without evidence, models confabulate; grounding reduces this.
   - **Lack of attribution** — RAG can cite which document a claim came from, enabling verification.
   - **Proprietary data** — your internal wiki was never in the training set; RAG makes it usable without retraining.

   **[⬆ Back to Top](#table-of-contents)**

3. ### Is RAG still relevant in the era of long-context LLMs?

   Yes. Even models with 100k+ token windows struggle to **use** information spread across the whole window. The well-known *"Lost in the Middle"* finding shows performance follows a **U-shaped curve** — models attend well to the beginning (primacy) and end (recency) of the context but degrade sharply for information buried in the middle. RAG sidesteps this by retrieving only the **most relevant** chunks and placing them deliberately, rather than dumping an entire corpus into the prompt. Long context and RAG are also **complementary**: long context lets you pass more retrieved chunks; RAG lets you avoid paying for (and confusing the model with) irrelevant tokens. There are also hard economics — stuffing 100k tokens into every request is far more expensive and slower than retrieving 5 relevant chunks.

   **[⬆ Back to Top](#table-of-contents)**

4. ### Explain the Retrieval, Augmentation, and Generation stages.

   - **Retrieval** — Given a query, a retriever searches the knowledge base and returns the top-K chunks. Retrieval can use **dense** (embedding) search, **sparse** (keyword/BM25) search, or **hybrid**.
   - **Augmentation** — Retrieved chunks are concatenated into the prompt, usually with separators, metadata, and ordering by relevance. The system may summarise or re-rank chunks to fit the context window.
   - **Generation** — The LLM reads the augmented prompt and produces an answer, ideally grounding every claim in the retrieved evidence and optionally citing sources.

   ```python
   def rag_answer(query, retriever, llm, k=5):
       chunks = retriever.search(query, top_k=k)          # 1. Retrieval
       context = "\n\n".join(f"[{i+1}] {c.text}" for i, c in enumerate(chunks))
       prompt = (                                          # 2. Augmentation
           "Use ONLY the context to answer. Cite sources as [n].\n"
           f"Context:\n{context}\n\nQuestion: {query}\nAnswer:"
       )
       return llm.generate(prompt)                         # 3. Generation
   ```

   **[⬆ Back to Top](#table-of-contents)**

5. ### Explain the end-to-end workflow of a RAG system.

   A typical production pipeline has two phases — an **offline indexing** phase and an **online query** phase:

   **Offline (indexing):**
   1. **Document ingestion** — parse PDFs, websites, emails, code, etc.
   2. **Chunking** — split documents into coherent segments.
   3. **Embedding** — convert chunks into vectors.
   4. **Storage** — store vectors + metadata in a vector database; optionally keep raw text in a key-value store.

   **Online (query time):**
   5. **Query processing** — embed the user question (and optionally rewrite/expand it).
   6. **Retrieval** — nearest-neighbour search returns top-K chunks; apply metadata filters and hybrid search.
   7. **Re-ranking (optional)** — a cross-encoder reorders candidates for precision.
   8. **Prompt construction** — assemble top chunks + question + instructions.
   9. **Generation** — the LLM produces a grounded, optionally cited answer.
   10. **Evaluation & monitoring** — track context precision/recall, faithfulness, latency, and cost.

   **[⬆ Back to Top](#table-of-contents)**

6. ### How does RAG reduce hallucinations?

   Hallucinations occur when an LLM invents facts to fill gaps in its parametric knowledge. RAG reduces them by **grounding** the model in retrieved evidence: when the prompt explicitly supplies the relevant facts and instructs the model to answer only from them, the model's output aligns with the provided source rather than its (possibly faulty) memory. The reduction is not absolute — grounding only works if (a) retrieval surfaces the *correct* evidence and (b) the prompt forces the model to *use* it. A good grounding prompt pairs retrieval with an instruction like *"If the answer is not in the context, say you don't know."*

   **[⬆ Back to Top](#table-of-contents)**

7. ### Why can hallucinations still occur in RAG systems?

   Grounding is only as good as the evidence and the model's willingness to use it. Hallucinations persist when:

   - **Low context precision** — irrelevant chunks pollute the prompt and mislead the model.
   - **Low context recall** — the retriever misses the critical document, so the model has no evidence and falls back to guessing.
   - **Generator limitations** — a weak model ignores context or follows a flawed reasoning chain.
   - **Stale or wrong data** — the knowledge base itself contains outdated facts, so the answer is "faithful" to bad evidence.
   - **Conflicting sources** — when retrieved chunks disagree, the model may synthesise an unsupported middle ground.

   **[⬆ Back to Top](#table-of-contents)**

8. ### What are the major limitations of RAG?

   | Limitation | Description | Mitigation |
   | --- | --- | --- |
   | **Retrieval quality** | If the retriever misses relevant info, the LLM can't answer | Hybrid search, re-ranking, better chunking |
   | **Context window limits** | Finite tokens; excess context is truncated | Re-ranking, summarisation, compression |
   | **Latency & cost** | Retrieval + re-ranking + inference add overhead | ANN indexes, caching, smaller models |
   | **Data freshness** | KB must be re-ingested as sources change | Incremental indexing, freshness policies |
   | **Security & governance** | Internal docs need RBAC and audit | Metadata-based filtering, encryption |
   | **Garbage in, garbage out** | A messy KB yields messy answers | Cleaning, deduplication, validation |

   **[⬆ Back to Top](#table-of-contents)**

9. ### Compare RAG and Fine-Tuning.

   | Dimension | RAG | Fine-Tuning |
   | --- | --- | --- |
   | **What changes** | External knowledge base; weights fixed | Model parameters |
   | **Knowledge updates** | Edit the KB (instant) | Retrain (slow, costly) |
   | **Data needs** | Documents, no labels required | Labelled training pairs |
   | **Attribution** | Can cite sources | No native citations |
   | **Best for** | Frequently changing / proprietary facts | Stable domain skills, style, format, tone |
   | **Failure mode** | Bad retrieval → no evidence | Catastrophic forgetting; still hallucinates out-of-domain |

   **Fine-tuning** teaches the model *how* to behave (format, reasoning patterns, tone). **RAG** supplies *what* it should know (facts). They solve different problems and are frequently combined.

   **[⬆ Back to Top](#table-of-contents)**

10. ### Compare RAG and Long-Context LLMs.

    Long-context models accept tens of thousands of tokens, but performance degrades when relevant information sits in the **middle** of a long context (primacy/recency bias). RAG instead **selects** the most relevant information and presents it compactly, which:

    - Reduces token cost and latency (5 chunks vs. 100k tokens).
    - Avoids the "lost in the middle" degradation.
    - Guarantees freshness (the KB can change between requests).
    - Provides attribution (you know exactly which chunk grounded the answer).

    They are not mutually exclusive — a large context window lets a RAG system pass *more* high-quality retrieved chunks, improving recall without re-introducing noise.

    **[⬆ Back to Top](#table-of-contents)**

11. ### When would you choose RAG over fine-tuning?

    Choose RAG when:

    - **Knowledge updates frequently** (news, regulations, prices) and you need the latest facts without retraining.
    - **Data is proprietary or confidential** and cannot be baked into a shared model.
    - **Interpretability and citations** matter — RAG attaches source references, building user trust.
    - **Coverage is broad and open-ended** — RAG can retrieve diverse documents rather than specialising the model to one domain.
    - **Iteration speed matters** — fixing a wrong answer is an edit to a document, not a retraining run.

    **[⬆ Back to Top](#table-of-contents)**

12. ### When would you combine RAG and fine-tuning?

    Combine both for the best of each. **Fine-tune** the model to learn domain-specific reasoning patterns, output formats, tone, and the *behaviour* of using context faithfully; use **RAG** to supply the latest factual knowledge. Example: a support assistant is fine-tuned on past conversation transcripts so it answers gracefully and follows policy formats, while RAG retrieves the current product manuals and pricing. Another pattern is **fine-tuning the embedding model** (not the generator) on domain query-document pairs to boost retrieval quality — a high-leverage, lower-cost form of fine-tuning specific to RAG.

    **[⬆ Back to Top](#table-of-contents)**

13. ### What are the major components of a production RAG system?

    1. **Ingestion pipeline** — parse, clean, chunk, embed documents.
    2. **Vector database** — store embeddings + metadata; support filtered ANN search.
    3. **Retriever** — dense, sparse, or hybrid search.
    4. **Re-ranker** — cross-encoder to improve precision of the candidate set.
    5. **Prompt construction** — assemble query + context + instructions.
    6. **Generator (LLM)** — produce the grounded answer.
    7. **Evaluation & monitoring** — context precision/recall, faithfulness, latency, cost.
    8. **Security layer** — RBAC, encryption, audit logging.
    9. **Caching layer** — semantic cache for repeated/similar queries.

    **[⬆ Back to Top](#table-of-contents)**

14. ### What are common failure points in a RAG pipeline?

    | Failure point | Symptom | Typical fix |
    | --- | --- | --- |
    | Incorrect chunking | Irrelevant or fragmented retrievals | Tune size/overlap; semantic chunking |
    | Poor embeddings | Semantically similar text not retrieved | Better/domain-tuned embedding model |
    | Weak retrieval | Low recall or precision | Hybrid search + re-ranking |
    | Suboptimal top-K | Too small misses info; too large adds noise | Empirically tune K |
    | Weak prompt | Model ignores context | Grounding instructions, delimiters |
    | LLM misuse of context | Hallucination despite good retrieval | Stronger model; citation prompting |
    | Stale KB | Confidently wrong answers | Freshness / re-ingestion policy |

    **[⬆ Back to Top](#table-of-contents)**

15. ### What metrics define a successful RAG implementation?

    A successful system optimises across **retrieval**, **generation**, and **operational** dimensions:

    - **Answer relevancy** — does the answer address the query?
    - **Faithfulness / groundedness** — is the answer supported by retrieved context?
    - **Context precision** — are retrieved chunks relevant (low noise)?
    - **Context recall** — do retrieved chunks contain all needed information?
    - **Latency & cost** — within acceptable budgets per query.
    - **User satisfaction** — feedback, thumbs up/down, task completion.

    No single number suffices: a faithful but irrelevant answer and a relevant but hallucinated answer are both failures, so you track the pair together.

    **[⬆ Back to Top](#table-of-contents)**


## Knowledge Base & Data Ingestion

16. ### Explain the indexing process in a RAG pipeline.

    Indexing converts raw documents into searchable vectors:

    1. **Data collection** — gather from PDFs, websites, emails, databases.
    2. **Parsing & cleaning** — extract text, strip boilerplate, normalise encoding.
    3. **Chunking** — split into coherent segments.
    4. **Embedding** — convert chunks to vectors.
    5. **Metadata enrichment** — attach title, source URL, doc ID, date, security labels.
    6. **Storage** — insert vectors + metadata into a vector DB (Milvus, Pinecone, Weaviate, Qdrant).
    7. **Index building** — build an ANN index (HNSW, IVF, PQ) for fast search.

    ```python
    from sentence_transformers import SentenceTransformer
    import chromadb

    embedder = SentenceTransformer("BAAI/bge-small-en-v1.5")
    client = chromadb.PersistentClient(path="./kb")
    coll = client.get_or_create_collection("docs", metadata={"hnsw:space": "cosine"})

    def index_documents(chunks):
        # chunks: list of dicts {id, text, source, date}
        vecs = embedder.encode([c["text"] for c in chunks], normalize_embeddings=True)
        coll.add(
            ids=[c["id"] for c in chunks],
            embeddings=vecs.tolist(),
            documents=[c["text"] for c in chunks],
            metadatas=[{"source": c["source"], "date": c["date"]} for c in chunks],
        )
    ```

    **[⬆ Back to Top](#table-of-contents)**

17. ### How do you build a knowledge base for RAG?

    Building a KB involves: **defining scope and sources** (manuals, wikis, tickets), **implementing ingestion pipelines** to crawl/parse/clean, **chunking** with appropriate strategies, **embedding** with a suitable model, **storing** vectors + metadata, **implementing freshness policies** (scheduled re-ingestion + deletion rules), and **enforcing RBAC** for sensitive documents. A practical tip: store the raw chunk text *and* a stable `document_id → vector_ids` mapping so you can update or delete cleanly later.

    **[⬆ Back to Top](#table-of-contents)**

18. ### How do you process PDFs for RAG?

    Extract text while preserving structure. Use libraries like `pdfplumber` or `PyMuPDF` (fitz) for native PDFs and OCR for scanned ones. Keep headings, tables, and footnotes distinguishable; strip repeated page numbers and footers; optionally convert tables to structured form; then pass clean text to the chunker.

    ```python
    import pdfplumber

    def extract_pdf(path):
        pages = []
        with pdfplumber.open(path) as pdf:
            for i, page in enumerate(pdf.pages):
                text = page.extract_text() or ""
                # tables extracted separately to avoid mangling layout
                tables = page.extract_tables()
                pages.append({"page": i + 1, "text": text, "tables": tables})
        return pages
    ```

    **[⬆ Back to Top](#table-of-contents)**

19. ### How do you handle scanned PDFs and OCR?

    For scanned/image PDFs, apply **OCR** (Tesseract, AWS Textract, Google Document AI) to extract text, then follow the standard parsing/cleaning path. Watch for OCR errors — set a **confidence threshold**, flag low-confidence pages for manual review, and consider spell-correction or LLM-based cleanup for noisy output.

    ```python
    import pytesseract
    from pdf2image import convert_from_path

    def ocr_pdf(path, min_conf=60):
        text_pages = []
        for img in convert_from_path(path, dpi=300):
            data = pytesseract.image_to_data(img, output_type=pytesseract.Output.DICT)
            words = [w for w, c in zip(data["text"], data["conf"])
                     if str(c).isdigit() and int(c) >= min_conf and w.strip()]
            text_pages.append(" ".join(words))
        return text_pages
    ```

    **[⬆ Back to Top](#table-of-contents)**

20. ### How do you process tables and figures during ingestion?

    Tables carry structured meaning that flattening to prose destroys. Options:

    - **Convert to text** — render as Markdown/delimited text; simple but can lose row-column semantics.
    - **Embed separately** — extract to CSV/DataFrame, store as its own chunk linked to the parent doc.
    - **Multimodal embeddings** — for figures, embed the caption (and optionally the image via CLIP-style models); store the image separately and use multimodal retrieval.

    A robust pattern is to **serialise each table row into a self-describing sentence** ("In Q3, region EU revenue was $4.2M") so semantic search can match natural-language queries.

    **[⬆ Back to Top](#table-of-contents)**

21. ### How do you ingest website content into a RAG system?

    Use a crawler that **respects `robots.txt` and rate limits**, downloads HTML, and extracts main content (BeautifulSoup, trafilatura, Newspaper3k). Remove navigation/ads/boilerplate, convert relative links to absolute, extract metadata (title, URL, date, tags), then chunk and embed.

    ```python
    import trafilatura

    def ingest_url(url):
        downloaded = trafilatura.fetch_url(url)
        text = trafilatura.extract(downloaded, include_comments=False, include_tables=True)
        meta = trafilatura.extract_metadata(downloaded)
        return {"url": url, "title": meta.title if meta else None, "text": text}
    ```

    **[⬆ Back to Top](#table-of-contents)**

22. ### How do you process emails and support tickets?

    Emails/tickets carry rich metadata and noisy bodies. Process by **normalising text** (strip signatures, quoted reply chains, HTML), **extracting metadata** (thread ID, participants, timestamps, status), and **chunking by conversation structure** (per message or per resolution step). Storing the thread ID as metadata lets you reconstruct full conversations at answer time — useful for "how was this issue resolved?" queries.

    **[⬆ Back to Top](#table-of-contents)**

23. ### What role does metadata play in retrieval?

    Metadata (type, date, language, author, category, security label) enables **filtering** and **ranking**. Filters restrict search to a subset (e.g., only `policy` docs, or `date > 2024`), boosting precision and enforcing access control. Metadata can also **boost ranking** — e.g., favour recent or authoritative documents. In practice, metadata filtering is one of the cheapest, highest-impact precision levers available.

    ```python
    results = coll.query(
        query_embeddings=[q_vec.tolist()],
        n_results=5,
        where={"$and": [{"type": "policy"}, {"year": {"$gte": 2024}}]},
    )
    ```

    **[⬆ Back to Top](#table-of-contents)**

24. ### How do you enrich documents before indexing?

    Enrichment adds signal the raw text lacks: **entity extraction** (people, orgs, dates → metadata), **keyword extraction** (for filtering and hybrid search), **summarisation** (store a summary chunk for coarse retrieval), **semantic annotation** (topic/category tags via a classifier), and **reference linking** (backlinks between related docs). An increasingly common technique is to prepend an LLM-generated **contextual summary** to each chunk so isolated chunks retain document-level context.

    **[⬆ Back to Top](#table-of-contents)**

25. ### How do you detect duplicate content?

    - **Exact duplicates** — hash the normalised text (MD5/SHA-1) and dedupe on hash collision.
    - **Near-duplicates** — compute embeddings and dedupe chunks whose cosine similarity exceeds a threshold (e.g., 0.97).
    - **Approximate text duplication** — shingling + **MinHash / LSH** for scalable near-dup detection across large corpora.

    ```python
    import numpy as np

    def dedupe(vectors, texts, threshold=0.97):
        keep, kept_vecs = [], []
        for v, t in zip(vectors, texts):
            if not kept_vecs or max(v @ kv for kv in kept_vecs) < threshold:
                keep.append(t); kept_vecs.append(v)
        return keep
    ```

    **[⬆ Back to Top](#table-of-contents)**

26. ### How do you maintain knowledge freshness?

    Run a **scheduler** that periodically polls source systems and uses **change detection** (timestamps, checksums, webhook/API events) to re-ingest only what changed. Mark superseded documents as **stale** so they are excluded from retrieval, and record ingestion/update times per chunk so you can audit and expire content. For high-velocity sources, prefer **event-driven ingestion** (e.g., a Kafka topic of document-changed events) over polling.

    **[⬆ Back to Top](#table-of-contents)**

27. ### What is incremental indexing?

    Incremental indexing updates **only the changed parts** of the KB instead of rebuilding everything. When a document changes, its new chunks/embeddings **upsert** over the old ones; deletions remove the corresponding vector IDs. Vector DBs like Milvus, Pinecone, and Qdrant support upserts natively. This minimises downtime, cost, and index churn compared to a full rebuild.

    ```python
    def reindex_document(doc_id, new_chunks):
        # remove old vectors for this document, then add new ones
        coll.delete(where={"doc_id": doc_id})
        vecs = embedder.encode([c["text"] for c in new_chunks], normalize_embeddings=True)
        coll.add(
            ids=[f"{doc_id}:{i}" for i in range(len(new_chunks))],
            embeddings=vecs.tolist(),
            documents=[c["text"] for c in new_chunks],
            metadatas=[{"doc_id": doc_id} for _ in new_chunks],
        )
    ```

    **[⬆ Back to Top](#table-of-contents)**

28. ### How do you handle document updates and deletions?

    Maintain a **`document_id → [vector_ids]` mapping**. On **update**, recompute embeddings for the new content and upsert; on **delete**, remove the mapped vector IDs. If versioning is required, keep prior versions with a `version`/`valid_until` timestamp in metadata and filter to the current version at query time. Always make the operation idempotent so retries don't create orphan vectors.

    **[⬆ Back to Top](#table-of-contents)**

29. ### How do you process multilingual content?

    Use a **multilingual embedding model** (e.g., `paraphrase-multilingual-mpnet-base-v2`, `bge-m3`, or `multilingual-e5`) so text in different languages maps into a shared vector space, enabling cross-lingual retrieval. Alternatively, **translate everything to a pivot language** (usually English) before embedding — simpler but introduces translation error. Embed queries in the same space as documents, and store a `language` metadata field for optional filtering.

    **[⬆ Back to Top](#table-of-contents)**

30. ### How do you validate knowledge base quality?

    Combine **automatic checks** (duplicate detection, missing-metadata scans, broken-link checks, embedding-outlier detection) with **manual audits** (spot-check random documents for parsing/chunking correctness). Critically, build a small **golden evaluation set** of queries with known-relevant chunks and measure context precision/recall — low scores point straight at indexing or chunking problems before they reach users.

    **[⬆ Back to Top](#table-of-contents)**


## Chunking Strategies

31. ### Why is chunking important in RAG?

    Embedding models have fixed context windows (often 512–8192 tokens). Embedding an entire document either exceeds the limit or **dilutes the signal** — a single vector averaging many topics retrieves poorly. Chunking splits documents into pieces small enough to embed precisely yet large enough to remain meaningful. Good chunking is one of the highest-ROI levers in RAG: it directly determines what the retriever *can* find.

    **[⬆ Back to Top](#table-of-contents)**

32. ### How do you choose chunk size?

    Balance four factors:

    - **Embedding model context length** — the hard upper bound.
    - **Document structure** — prefer natural boundaries (paragraphs, headings, sentences).
    - **Information density** — each chunk needs enough context to stand alone.
    - **Retrieval behaviour** — larger chunks raise recall but lower precision; smaller chunks do the reverse.

    Common starting points: **200–500 words** or **256–512 tokens** with **10–20% overlap** — but always tune empirically against an evaluation set.

    ```python
    from langchain_text_splitters import RecursiveCharacterTextSplitter

    splitter = RecursiveCharacterTextSplitter(
        chunk_size=512, chunk_overlap=64,
        separators=["\n\n", "\n", ". ", " ", ""],  # try structural boundaries first
    )
    chunks = splitter.split_text(document_text)
    ```

    **[⬆ Back to Top](#table-of-contents)**

33. ### What happens when chunks are too large?

    Large chunks span **multiple topics**, so a retrieved chunk is only partly relevant — the rest is noise that misleads the LLM and wastes precious context-window space. They also reduce the *number* of distinct chunks you can fit in the prompt, lowering effective coverage. Net effect: **lower precision** and diluted relevance.

    **[⬆ Back to Top](#table-of-contents)**

34. ### What happens when chunks are too small?

    Small chunks lack enough context to answer a question and **fragment** related information across many pieces, raising the recall burden (you now need to retrieve several fragments to cover one idea). They surface text that *mentions* a term without answering the question, and they inflate storage and index size. Net effect: **lower recall** and noisy, fragmentary retrieval.

    **[⬆ Back to Top](#table-of-contents)**

35. ### What is chunk overlap?

    Overlap means neighbouring chunks **share some text** (e.g., 10–20%). It prevents information that straddles a boundary from being lost and gives each chunk a bit of surrounding context. The trade-off: overlap increases storage and retrieval cost and can return near-duplicate chunks. A typical setting is `chunk_overlap = 0.1–0.2 × chunk_size`.

    **[⬆ Back to Top](#table-of-contents)**

36. ### What is character overlap vs token overlap?

    Overlap can be measured in **characters** (e.g., 100 chars) or **tokens** (e.g., 50 tokens). Token overlap is more **model-aligned**, because embedding models operate on tokens, not characters — a fixed character count maps to a variable token count across languages and scripts. When precision matters (or for non-Latin scripts), measure overlap and size in tokens.

    **[⬆ Back to Top](#table-of-contents)**

37. ### What is fixed-size chunking?

    Fixed-size chunking splits text into equal segments (by token or character count), optionally with overlap. It's simple, fast, and predictable — good for uniform text like logs — but it **breaks sentences and paragraphs arbitrarily**, sometimes producing semantically meaningless fragments.

    **[⬆ Back to Top](#table-of-contents)**

38. ### What is recursive chunking?

    Recursive chunking splits text using a **hierarchy of separators** and length thresholds: first by paragraphs (`\n\n`), then sentences, then words, falling back to characters only when needed. It respects document structure far better than naive fixed-size splitting while still bounding chunk size. This is the sensible default for most prose (it's what `RecursiveCharacterTextSplitter` implements).

    **[⬆ Back to Top](#table-of-contents)**

39. ### What is semantic chunking?

    Semantic chunking uses a model to detect **topic boundaries** — it splits where the meaning shifts rather than at arbitrary lengths. A common implementation embeds successive sentences and starts a new chunk when the cosine distance between consecutive sentences spikes past a threshold.

    ```python
    import numpy as np

    def semantic_chunk(sentences, embedder, threshold=0.4):
        embs = embedder.encode(sentences, normalize_embeddings=True)
        chunks, current = [], [sentences[0]]
        for i in range(1, len(sentences)):
            dist = 1 - float(embs[i] @ embs[i - 1])      # cosine distance
            if dist > threshold:                          # topic shift detected
                chunks.append(" ".join(current)); current = []
            current.append(sentences[i])
        if current:
            chunks.append(" ".join(current))
        return chunks
    ```

    **[⬆ Back to Top](#table-of-contents)**

40. ### What are the advantages of semantic chunking?

    - **Higher precision** — chunks align with topic boundaries and stay coherent.
    - **Reduced noise** — less unrelated text per chunk means fewer irrelevant retrievals.
    - **Better summarisation** — each chunk is a meaningful unit that can be summarised independently.
    - **Cleaner embeddings** — single-topic chunks produce sharper, less "averaged" vectors.

    **[⬆ Back to Top](#table-of-contents)**

41. ### What are the disadvantages of semantic chunking?

    - **Higher complexity and cost** — requires running an embedding/classification model during ingestion.
    - **Variable-length chunks** — uneven sizes complicate batching and context-budget planning.
    - **Threshold sensitivity** — boundary detection depends on a tuned similarity threshold that may not generalise across document types.

    **[⬆ Back to Top](#table-of-contents)**

42. ### What are chunk enhancement techniques?

    - **Contextual headers** — prepend the section/document title to each chunk.
    - **Timestamps / page numbers** — attach positional metadata, useful for transcripts.
    - **Segment summaries** — store a short LLM summary or keywords alongside each chunk.
    - **Normalisation** — unify case, strip stop words, standardise punctuation.
    - **Contextual retrieval** — prepend an LLM-generated one-sentence description of how the chunk fits the whole document (Anthropic's "Contextual Retrieval" technique), which can sharply cut retrieval failures.

    **[⬆ Back to Top](#table-of-contents)**

43. ### What are contextual chunk headers?

    Contextual headers are metadata prepended to a chunk — typically the document title and section heading. They give the LLM (and the embedding model) context that an isolated short chunk would otherwise lack. For example, a chunk reading *"It must be filed within 90 days"* is ambiguous alone; prefixed with *"[H-1B Visa > Filing Deadlines]"* it becomes self-contained and far more retrievable.

    **[⬆ Back to Top](#table-of-contents)**

44. ### How does chunking affect retrieval quality?

    | Choice | Effect |
    | --- | --- |
    | **Too large** | Lower precision — noise and diluted relevance |
    | **Too small** | Lower recall — relevant info spread across fragments |
    | **No overlap** | Boundary-spanning context lost |
    | **Mis-aligned boundaries** | Mid-sentence breaks → meaningless embeddings |
    | **Topic-aligned (semantic)** | Higher precision, cleaner embeddings |

    Chunking is upstream of everything: no re-ranker or prompt trick fully recovers from poorly chosen chunk boundaries.

    **[⬆ Back to Top](#table-of-contents)**

45. ### How would you chunk PDFs containing tables and figures?

    Extract **text and tables separately**. Represent each table as structured data or self-describing rows, optionally pairing it with its caption or the preceding paragraph for context. For figures, embed the **caption** and, if the figure is essential (diagrams, charts), treat it as a separate chunk with its own (possibly multimodal) embedding. Never let a table get shredded mid-row by a generic text splitter.

    **[⬆ Back to Top](#table-of-contents)**

46. ### How would you chunk source code?

    Chunk along **structural boundaries** — one function or class per chunk — using a syntax-aware splitter (tree-sitter, or LangChain's language-aware splitters). Include **docstrings and comments** for context, break very long functions at logical blocks, and add **file path + repo** as header metadata so retrieval can scope to a module.

    ```python
    from langchain_text_splitters import RecursiveCharacterTextSplitter, Language

    code_splitter = RecursiveCharacterTextSplitter.from_language(
        language=Language.PYTHON, chunk_size=800, chunk_overlap=100
    )
    code_chunks = code_splitter.split_text(source_code)
    ```

    **[⬆ Back to Top](#table-of-contents)**

47. ### How would you chunk legal documents?

    Use the document's own hierarchy — **articles, sections, clauses** — as chunk boundaries. Keep **citations and definitions intact** (a clause torn from its definition is dangerous), avoid mid-sentence splits, and add **section titles as contextual headers**. Legal text rewards larger, structurally clean chunks because meaning depends heavily on surrounding clauses.

    **[⬆ Back to Top](#table-of-contents)**

48. ### How do you evaluate chunking effectiveness?

    - **Quantitative** — measure context precision/recall (and MRR/NDCG) across several chunk-size/overlap configurations on a fixed query set; pick the configuration on the precision-recall frontier that fits your latency budget.
    - **Qualitative** — inspect retrieved chunks for coherence and completeness; run ablations (with/without overlap, fixed vs. semantic) and read the failures.

    Treat chunking as a **hyperparameter you sweep**, not a one-time guess.

    **[⬆ Back to Top](#table-of-contents)**


## Embeddings

49. ### What are embeddings?

    Embeddings map discrete text (words, sentences, documents) into **continuous vectors** in a high-dimensional space where geometric proximity reflects semantic similarity. Each dimension encodes a latent feature; "king" and "queen" land close together, as do paraphrases. In RAG, embeddings enable **semantic search** — comparing vector similarity instead of exact-string matching — so a query about "automobiles" retrieves a chunk about "cars."

    **[⬆ Back to Top](#table-of-contents)**

50. ### How are embeddings generated?

    A neural network (typically a transformer / BERT-style encoder) is trained on a large corpus to map text to vectors such that semantically similar texts are close. Sentence-level models add a pooling step (mean-pooling or a `[CLS]` token) over token embeddings. Off-the-shelf options include OpenAI `text-embedding-3`, Cohere Embed, and open-source `sentence-transformers` / BGE / E5 models; you can also fine-tune on domain pairs.

    ```python
    from sentence_transformers import SentenceTransformer
    model = SentenceTransformer("BAAI/bge-base-en-v1.5")
    vecs = model.encode(["RAG grounds LLMs in retrieved evidence."],
                        normalize_embeddings=True)   # L2-normalized → dot product == cosine
    print(vecs.shape)   # (1, 768)
    ```

    **[⬆ Back to Top](#table-of-contents)**

51. ### Why are embeddings critical in RAG?

    They enable **semantic retrieval** — finding passages that share *meaning* even without shared keywords. This is what lets RAG answer paraphrased questions ("how do I reset my password?" retrieving a doc titled "credential recovery"). Without embeddings you're back to brittle keyword matching that misses synonyms, paraphrases, and conceptual overlap. Embedding quality effectively caps the recall ceiling of the whole system.

    **[⬆ Back to Top](#table-of-contents)**

52. ### What is semantic similarity?

    Semantic similarity measures how closely two texts convey the same meaning. In vector space it's usually computed with **cosine similarity** — the cosine of the angle between two embedding vectors. Values near 1 mean very similar meaning; near 0 means unrelated. It is the core operation behind dense retrieval.

    **[⬆ Back to Top](#table-of-contents)**

53. ### What are dense embeddings?

    Dense embeddings represent text as a **compact vector of floats** (typically 384–1536 dimensions) where every dimension is non-zero and encodes latent semantics. They capture deep meaning and synonymy and power ANN search. The trade-off vs. sparse: they can miss exact keyword/identifier matches (e.g., an error code or an acronym).

    **[⬆ Back to Top](#table-of-contents)**

54. ### What are sparse embeddings?

    Sparse embeddings (bag-of-words / lexical) represent text as a **high-dimensional mostly-zero vector** indexed by vocabulary, weighted by schemes like **TF-IDF** or **BM25**. They excel at exact keyword and rare-term matching (IDs, names, acronyms) and are interpretable, but they miss synonyms and paraphrases. Learned sparse models (SPLADE) blend lexical matching with some semantic expansion.

    **[⬆ Back to Top](#table-of-contents)**

55. ### What is hybrid retrieval using sparse and dense vectors?

    Hybrid retrieval combines **dense** (semantic) and **sparse** (lexical) search to get the strengths of both — semantic recall plus exact-term precision. You either merge the candidate sets or fuse scores. A robust, score-scale-independent fusion method is **Reciprocal Rank Fusion (RRF)**:

    ```python
    def reciprocal_rank_fusion(dense_ids, sparse_ids, k=60):
        scores = {}
        for rank, doc_id in enumerate(dense_ids):
            scores[doc_id] = scores.get(doc_id, 0) + 1 / (k + rank + 1)
        for rank, doc_id in enumerate(sparse_ids):
            scores[doc_id] = scores.get(doc_id, 0) + 1 / (k + rank + 1)
        return sorted(scores, key=scores.get, reverse=True)
    ```

    **[⬆ Back to Top](#table-of-contents)**

56. ### What is cosine similarity?

    Cosine similarity is the cosine of the angle between two vectors — `a · b / (‖a‖ ‖b‖)`. It ranges from −1 to 1 (usually non-negative for text embeddings) and focuses on **direction, not magnitude**, which is why it's the default for embedding search.

    ```python
    import numpy as np

    def cosine_similarity(a, b):
        return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b)))
    ```

    **[⬆ Back to Top](#table-of-contents)**

57. ### What is Euclidean distance?

    Euclidean (L2) distance is the straight-line distance between two vectors: `‖a − b‖`. It's a valid vector-search metric but is **sensitive to magnitude**, so it's usually applied to normalised vectors (where it becomes monotonically related to cosine similarity). Cosine is generally preferred for text because embedding magnitudes carry little semantic signal.

    ```python
    import numpy as np
    def euclidean_distance(a, b):
        return float(np.linalg.norm(a - b))
    ```

    **[⬆ Back to Top](#table-of-contents)**

58. ### What is dot-product similarity?

    Dot product multiplies corresponding dimensions and sums them. For **unit-normalised** vectors it equals cosine similarity, so many embedding models output normalised vectors and use dot product (it's cheaper than computing norms each time). Unnormalised dot product also rewards larger magnitudes, which some models exploit to encode confidence.

    **[⬆ Back to Top](#table-of-contents)**

59. ### How do you choose an embedding model?

    Weigh:

    - **Language & domain** — multilingual model for multilingual data; domain-tuned for specialised jargon.
    - **Size vs. latency** — bigger models capture more nuance but cost more and are slower.
    - **License & cost** — open-source (sentence-transformers, BGE, E5) is free to self-host; commercial APIs charge per token.
    - **Dimensionality** — affects storage and search cost.
    - **Benchmark results** — evaluate on **your** data (Recall@K, MRR, NDCG); the MTEB leaderboard is a starting point, not a verdict.

    **[⬆ Back to Top](#table-of-contents)**

60. ### What factors influence embedding quality?

    - Training data **size and domain alignment**.
    - Model **architecture and size**.
    - **Fine-tuning** on domain-specific query-document pairs.
    - **Preprocessing** (case, punctuation, normalisation).
    - **Input text quality** — noisy OCR or boilerplate degrades embeddings.
    - **Pooling strategy and max sequence length** — truncation silently drops content.

    **[⬆ Back to Top](#table-of-contents)**

61. ### What is embedding dimensionality?

    Dimensionality is the number of features in the vector (commonly 384–1536, up to 3072+). Higher dimensions capture more nuance but increase storage, memory, and search cost. Some models (e.g., OpenAI `text-embedding-3`, Matryoshka-trained models) support **dimension truncation**, letting you trade a little accuracy for big storage savings. Choose the smallest dimension that holds your retrieval quality.

    **[⬆ Back to Top](#table-of-contents)**

62. ### What are multilingual embeddings?

    Multilingual embeddings map text from many languages into a **shared** space, so "hello," "hola," and "bonjour" cluster together. This enables **cross-lingual retrieval** — an English query finding a French document. Models like `bge-m3`, `multilingual-e5`, and `paraphrase-multilingual-mpnet` are common choices.

    **[⬆ Back to Top](#table-of-contents)**

63. ### How do embeddings handle synonyms?

    Because models learn from context, synonyms ("car"/"automobile") end up with **nearby vectors**, so semantic search retrieves both regardless of which word the query used. The strength of this effect depends on the model's training data and capacity — domain-specific synonyms (medical, legal) may need a domain-tuned model to be captured well.

    **[⬆ Back to Top](#table-of-contents)**

64. ### How can fine-tuning embedding models improve retrieval?

    Fine-tuning on domain query-document pairs via **contrastive learning** (pulling true pairs together, pushing negatives apart) reshapes the space to reflect your domain's semantics — e.g., learning that "MI" means "myocardial infarction" in a clinical KB. This typically improves Recall@K and precision more than swapping the generator, but it requires labelled pairs (which can be mined from click logs or generated synthetically) and ongoing maintenance.

    ```python
    from sentence_transformers import SentenceTransformer, InputExample, losses
    from torch.utils.data import DataLoader

    model = SentenceTransformer("BAAI/bge-small-en-v1.5")
    examples = [InputExample(texts=["how to reset password", "Steps for credential recovery..."]),
                InputExample(texts=["refund policy", "Returns are accepted within 30 days..."])]
    loader = DataLoader(examples, batch_size=16, shuffle=True)
    loss = losses.MultipleNegativesRankingLoss(model)   # in-batch negatives
    model.fit(train_objectives=[(loader, loss)], epochs=1, warmup_steps=100)
    ```

    **[⬆ Back to Top](#table-of-contents)**

65. ### How do you evaluate embedding quality?

    Use IR metrics on a labelled query-document set:

    - **Recall@K** — fraction of relevant docs in the top K.
    - **MRR** — reciprocal rank of the first relevant doc (rewards early hits).
    - **NDCG** — position- and grade-aware ranking quality.

    Build the eval set from real queries with annotated relevant chunks, then compare candidate models on the **same** set. Higher Recall@K/MRR/NDCG generally means a better retriever for your RAG system.

    **[⬆ Back to Top](#table-of-contents)**

66. ### When should you fine-tune embeddings?

    Fine-tune when off-the-shelf embeddings **underperform on your domain** — retrieval misses critical documents, or domain jargon/acronyms aren't captured. Before fine-tuning, exhaust cheaper options (better base model, hybrid search, re-ranking, chunking fixes). Then weigh the accuracy gain against the cost of labelling data and maintaining a custom model through future base-model upgrades.

    **[⬆ Back to Top](#table-of-contents)**


## Retrieval Systems

67. ### Explain the retrieval process step-by-step.

    1. **Encode the query** — embed it with the *same* model used for indexing.
    2. **Search the vector DB** — ANN nearest-neighbour search for the top-K most similar vectors.
    3. **Metadata filtering (optional)** — restrict by type, date, language, security label.
    4. **Return documents** — fetch the corresponding text + metadata.
    5. **Re-rank (optional)** — a cross-encoder reorders candidates by true relevance.

    ```python
    def retrieve(query, coll, embedder, k=20, where=None):
        q = embedder.encode([query], normalize_embeddings=True)[0]
        res = coll.query(query_embeddings=[q.tolist()], n_results=k, where=where)
        return list(zip(res["documents"][0], res["metadatas"][0], res["distances"][0]))
    ```

    **[⬆ Back to Top](#table-of-contents)**

68. ### What are the common retrieval approaches?

    - **Dense vector search (semantic)** — embeddings + cosine/dot product.
    - **Sparse retrieval (keyword)** — inverted index + BM25.
    - **Hybrid retrieval** — combine dense and sparse.
    - **Hierarchical retrieval** — retrieve parent docs, then child chunks (small-to-big).
    - **Structured retrieval** — SQL or knowledge-graph queries merged with unstructured results.

    **[⬆ Back to Top](#table-of-contents)**

69. ### What is semantic retrieval?

    Semantic retrieval uses dense embeddings to find documents **conceptually** similar to the query, capturing synonyms and paraphrases that keyword search misses. Its weakness is the mirror image: it can retrieve semantically related but actually irrelevant passages, and it may miss exact strings (product codes, names).

    **[⬆ Back to Top](#table-of-contents)**

70. ### What is keyword retrieval?

    Keyword retrieval ranks documents by **lexical overlap** with the query (e.g., BM25 over an inverted index). It's fast, interpretable, and excellent for exact phrases, IDs, and rare terms — but it fails on synonyms and paraphrases. It's the classic IR baseline and still a strong component inside hybrid search.

    **[⬆ Back to Top](#table-of-contents)**

71. ### What is BM25?

    **BM25 (Best Matching 25)** is a probabilistic ranking function scoring documents by **term frequency**, **inverse document frequency**, and **document-length normalisation**. It rewards query terms that are frequent in a document but rare across the corpus, while damping the effect of very long documents. It's the de facto sparse-retrieval standard.

    ```python
    from rank_bm25 import BM25Okapi

    corpus = [doc.lower().split() for doc in documents]
    bm25 = BM25Okapi(corpus)
    scores = bm25.get_scores("h1b processing time".split())
    top = sorted(range(len(scores)), key=lambda i: scores[i], reverse=True)[:5]
    ```

    **[⬆ Back to Top](#table-of-contents)**

72. ### Compare BM25 and semantic search.

    | | BM25 (sparse) | Semantic (dense) |
    | --- | --- | --- |
    | Matches | Exact terms | Meaning / paraphrase |
    | Strength | IDs, acronyms, rare terms | Synonyms, conceptual queries |
    | Weakness | Misses paraphrases | Misses exact strings; can drift |
    | Cost | Cheap, CPU | Embedding + ANN index |
    | Interpretable | Yes | Less so |

    They are **complementary** — combining them (hybrid) usually beats either alone.

    **[⬆ Back to Top](#table-of-contents)**

73. ### What is hybrid search?

    Hybrid search runs **both** BM25 and dense search and combines the results via **fusion** (e.g., RRF), **weighted scoring** (`α·dense + (1−α)·sparse`), or **parallel union**. It captures both lexical and semantic relevance, typically improving recall and precision together — especially on corpora mixing natural language with codes, names, and acronyms.

    **[⬆ Back to Top](#table-of-contents)**

74. ### When should hybrid search be used instead of semantic search?

    Use hybrid when:

    - The corpus has **domain jargon or acronyms** embeddings may not capture.
    - Queries include **names, numbers, IDs, or unique strings** needing exact matches (e.g., "H1B", error code "ORA-00942").
    - You're in a **high-stakes domain** (legal, medical) where missing an exact-term document is costly.
    - Pure semantic search shows recall gaps in evaluation.

    **[⬆ Back to Top](#table-of-contents)**

75. ### How does hybrid search work in RAG?

    A common pattern: BM25 fetches a candidate set (e.g., top 50), dense search fetches another (top 50), the two lists are **fused** (RRF or weighted), and the merged top-K is optionally **re-ranked** by a cross-encoder before prompt construction. Many vector DBs (Weaviate, Qdrant, OpenSearch, Milvus) now support hybrid search natively in a single query.

    **[⬆ Back to Top](#table-of-contents)**

76. ### What causes poor retrieval performance?

    - Poor chunking (wrong size, no overlap, mid-sentence breaks).
    - Embeddings lacking domain knowledge.
    - Top-K too small (misses) or too large (noise).
    - Missing/incorrect metadata filters.
    - Domain vocabulary not captured (needs hybrid or fine-tuning).
    - Re-ranker misconfigured or absent.
    - Query phrasing mismatched to document phrasing (needs query transformation).

    **[⬆ Back to Top](#table-of-contents)**

77. ### What happens with a weak retriever?

    A weak retriever produces **low context recall** — the LLM never receives the evidence it needs, so it hallucinates or guesses. Crucially, **no downstream component can fix missing recall**: a perfect re-ranker can only reorder what was retrieved, and a strong generator can't ground on evidence it never saw. Retrieval quality is the ceiling on end-to-end quality.

    **[⬆ Back to Top](#table-of-contents)**

78. ### What are retrieval failures?

    - **Missed relevant documents** (low recall).
    - **Irrelevant retrieved documents** (low precision).
    - **Stale / incorrect information** from an out-of-date KB.
    - **Latency failures** — timeouts or slow responses under load.
    - **Filter over-restriction** — an overly strict metadata filter excludes the answer.

    **[⬆ Back to Top](#table-of-contents)**

79. ### How do you choose Top-K retrieval values?

    Top-K controls how many chunks you retrieve. **Higher K** raises recall but adds noise, latency, and token cost; **lower K** is cleaner and cheaper but risks missing evidence. Determine K empirically — sweep values, measure context precision/recall on a query set, and pick the smallest K that achieves acceptable recall. A frequent pattern is **retrieve a large K (e.g., 50), then re-rank down to a small K (e.g., 5)** for the prompt.

    **[⬆ Back to Top](#table-of-contents)**

80. ### How do you balance relevance and diversity in retrieval?

    Use **Maximal Marginal Relevance (MMR)**, which selects each next document to maximise relevance to the query *minus* redundancy with already-selected documents. This avoids returning five near-duplicate chunks and instead covers complementary facets of the answer.

    ```python
    import numpy as np

    def mmr(query_vec, doc_vecs, lambda_=0.7, k=5):
        selected, candidates = [], list(range(len(doc_vecs)))
        sim_q = doc_vecs @ query_vec
        while len(selected) < k and candidates:
            if not selected:
                best = max(candidates, key=lambda i: sim_q[i])
            else:
                best = max(candidates, key=lambda i: lambda_ * sim_q[i]
                           - (1 - lambda_) * max(doc_vecs[i] @ doc_vecs[j] for j in selected))
            selected.append(best); candidates.remove(best)
        return selected
    ```

    **[⬆ Back to Top](#table-of-contents)**

81. ### What is metadata filtering?

    Metadata filtering constrains retrieval to vectors matching metadata predicates (type, date range, language, security label) **before or during** ANN search. It improves precision, enforces access control, and scopes results to the relevant subset — one of the cheapest precision wins available. Note that very large or complex filters can slow search, and over-filtering can hurt recall.

    **[⬆ Back to Top](#table-of-contents)**

82. ### How do sparse embeddings improve keyword matching?

    Sparse embeddings assign high weight to **exact terms** shared by query and document, so they reliably retrieve items containing rare but critical tokens — acronyms ("H1B"), error codes, product SKUs — that dense embeddings may blur together. Combining sparse with dense (hybrid) ensures those exact matches aren't lost to semantic averaging.

    **[⬆ Back to Top](#table-of-contents)**

83. ### How do you retrieve structured and unstructured data together?

    Three patterns: **(1)** run separate retrievals — SQL/graph queries for structured data, vector search for text — and merge results before the prompt; **(2)** **textify** structured rows (serialise JSON/records into sentences) and embed them alongside documents; **(3)** keep structured data in its own store and call it via tools/APIs at answer time (agentic). The choice depends on how tightly the two modalities must be reasoned over together.

    **[⬆ Back to Top](#table-of-contents)**

84. ### How do you retrieve from Knowledge Graphs and documents simultaneously?

    Issue **graph queries** (Cypher/SPARQL) to fetch entities and relationships, and **vector search** for unstructured text, then combine both in the prompt. Alternatively, embed **graph triples** (subject-predicate-object) as text and store them in the same vector store for unified retrieval. This is the basis of **GraphRAG**, which shines for multi-hop questions over richly connected domains.

    **[⬆ Back to Top](#table-of-contents)**

85. ### How do you retrieve from multiple data sources?

    Build an **aggregated retrieval layer** where each source (vector store, SQL DB, knowledge graph, API) has its own retriever. Fan out the query, then **merge, deduplicate, and re-rank** the combined results, tagging each with a `source` metadata field. A federated re-ranker over the union normalises across sources with different scoring scales.

    **[⬆ Back to Top](#table-of-contents)**

86. ### How do you scale retrieval systems?

    - **Index sharding** — partition vectors across nodes for large corpora.
    - **Replication** — replicate shards for availability and read throughput.
    - **ANN algorithms** — HNSW/IVF/PQ cut search from O(N·d) to near-constant time.
    - **Caching** — semantic cache for frequent queries.
    - **Load balancing** — distribute queries across retrieval servers.
    - **Quantisation** — compress vectors to fit more per node and speed distance computation.

    **[⬆ Back to Top](#table-of-contents)**

87. ### What are retrieval bottlenecks?

    - **Query-time embedding** — encoding latency, especially for multi-query.
    - **Large top-K** — memory and network overhead of fetching many chunks.
    - **Re-ranking latency** — cross-encoders are far slower than bi-encoders.
    - **Complex metadata filters** — large filter sets slow ANN search.
    - **I/O overhead** — transferring vectors/text across the network.

    **[⬆ Back to Top](#table-of-contents)**

88. ### How do you debug retrieval quality issues?

    1. **Assess recall** — is the relevant doc absent even at high K? If so, it's an embedding/chunking/coverage problem.
    2. **Inspect embeddings** — visualise with t-SNE/UMAP; do similar docs cluster?
    3. **Check chunking** — boundaries and overlap aligned with content?
    4. **Review filters** — are metadata predicates excluding the answer?
    5. **Try a different embedding model** — domain or multilingual.
    6. **Tune hybrid weights / re-ranker** — is fusion or reordering mis-set?

    Always start by asking *"is the right chunk even retrievable at K=100?"* — that separates recall failures from ranking failures.

    **[⬆ Back to Top](#table-of-contents)**

89. ### How do you improve retrieval precision?

    - Add **cross-encoder re-ranking** over the candidate set.
    - **Lower top-K** to cut noise (while watching recall).
    - Apply **metadata filters** to exclude irrelevant categories.
    - Use **query rewriting** to make the query more specific.
    - **Fine-tune embeddings** on domain data.
    - Use **smaller, topic-aligned chunks** (semantic chunking).

    **[⬆ Back to Top](#table-of-contents)**

90. ### How do you improve retrieval recall?

    - **Increase top-K** (then re-rank to control precision).
    - Use **hybrid search** to catch both semantic and lexical matches.
    - Apply **multi-query / query expansion / HyDE** to cover more phrasings.
    - **Improve the KB** — add missing documents, fix chunking, add overlap.
    - Use a **stronger or domain-tuned embedding model**.

    **[⬆ Back to Top](#table-of-contents)**

91. ### How do you evaluate retrieval quality?

    Use retrieval metrics on a labelled set: **Precision@K, Recall@K, MRR, MAP, NDCG**, plus RAG-specific **context precision** and **context recall** (are retrieved chunks relevant, and do they contain everything needed?). Evaluate both *whether* relevant chunks appear and *where* they rank, since the LLM typically uses only the top few.

    **[⬆ Back to Top](#table-of-contents)**


## Query Transformation

92. ### How do you handle ambiguous or vague user queries?

    Either **clarify** with a follow-up question or **rewrite** the query to inject missing context. For example, rewrite *"What are the requirements?"* into *"What are the requirements to apply for an H-1B visa in the United States?"* — the specificity dramatically improves retrieval. In multi-turn settings, resolve pronouns and references against conversation history before retrieving.

    **[⬆ Back to Top](#table-of-contents)**

93. ### What is query transformation?

    Query transformation is a family of techniques that **modify the user's query before retrieval** to better match the knowledge base: query rewriting, query expansion, query decomposition, multi-query generation, and hypothetical-document methods (HyDE/HyPE). The goal is to bridge the **vocabulary/structure gap** between how users ask and how documents are written.

    **[⬆ Back to Top](#table-of-contents)**

94. ### Why is query transformation important?

    Raw user queries are often short, vague, or use different vocabulary than the documents. Transformation **adds missing keywords, resolves ambiguity, decomposes complexity, and generates paraphrases**, all of which raise the chance the retriever surfaces the right chunks. It's a pre-retrieval lever that often beats tweaking the retriever itself.

    **[⬆ Back to Top](#table-of-contents)**

95. ### What is query rewriting?

    Query rewriting transforms a query into a more specific or document-aligned variant — clarifying pronouns, expanding abbreviations, adding domain terminology. *"How long does it take?"* → *"How long does it take to process an H-1B visa application?"*

    ```python
    def rewrite_query(query, history, llm):
        prompt = (f"Rewrite the user's question into a standalone, specific search query.\n"
                  f"Conversation:\n{history}\n\nQuestion: {query}\nStandalone query:")
        return llm.generate(prompt).strip()
    ```

    **[⬆ Back to Top](#table-of-contents)**

96. ### What is query expansion?

    Query expansion **adds related terms or synonyms** to the query — "car" → "car automobile vehicle" — so retrieval matches documents using alternative wording. Expansion terms can come from thesauri, knowledge graphs, embedding neighbours, or an LLM. It mainly boosts recall.

    **[⬆ Back to Top](#table-of-contents)**

97. ### What is query decomposition?

    Decomposition splits a **complex, multi-part query** into simpler sub-queries, retrieves for each, then combines results. *"What are the eligibility criteria and required documents for an H-1B visa?"* → ["eligibility criteria for H-1B visa", "documents required for H-1B visa"]. Essential for **multi-hop** questions where no single chunk holds the whole answer.

    **[⬆ Back to Top](#table-of-contents)**

98. ### What is multi-query retrieval?

    Multi-query retrieval uses an LLM to generate **several paraphrases** of the query, retrieves top-K for each, then merges and re-ranks. It improves recall by covering different phrasings of the same intent.

    ```python
    def multi_query_retrieve(query, llm, retriever, n=3, k=10):
        prompt = f"Generate {n} diverse paraphrases of this question, one per line:\n{query}"
        variants = [query] + llm.generate(prompt).strip().splitlines()
        seen = {}
        for q in variants:
            for doc in retriever.search(q, top_k=k):
                seen[doc.id] = doc          # dedupe by id
        return list(seen.values())
    ```

    **[⬆ Back to Top](#table-of-contents)**

99. ### What is self-query retrieval?

    Self-query retrieval has the **LLM translate a natural-language question into a structured query** — both a semantic search string *and* metadata filters — by understanding the user's intent. *"Show me 2024 security policies about passwords"* becomes a vector search for "password policy" plus a filter `{type: policy, year: 2024}`. It adapts retrieval to the schema without the user knowing it.

    **[⬆ Back to Top](#table-of-contents)**

100. ### Explain how HyDE works.

     **HyDE (Hypothetical Document Embeddings)** asks an LLM to generate a *hypothetical answer/document* for the query, embeds **that synthetic document**, and uses its embedding to search for real documents. The intuition: a hypothetical answer lives closer in embedding space to real answer-documents than the short question does, bridging the query-document phrasing gap.

     ```python
     def hyde_retrieve(query, llm, embedder, coll, k=5):
         hypo = llm.generate(f"Write a short factual paragraph answering: {query}")
         vec = embedder.encode([hypo], normalize_embeddings=True)[0]   # embed the *answer*
         return coll.query(query_embeddings=[vec.tolist()], n_results=k)
     ```

     **[⬆ Back to Top](#table-of-contents)**

101. ### What are the advantages of HyDE?

     - Enables retrieval when the **query phrasing doesn't match** document phrasing.
     - Captures **latent background knowledge** the bare query lacks.
     - Improves recall on complex/conceptual queries without changing the index.

     **[⬆ Back to Top](#table-of-contents)**

102. ### What are the limitations of HyDE?

     - Adds **latency and cost** (an extra LLM generation per query).
     - The synthetic document may **introduce hallucinated terms**, pulling retrieval off-target.
     - Requires **careful prompting** to keep the hypothetical document grounded and on-topic.

     **[⬆ Back to Top](#table-of-contents)**

103. ### Explain how HyPE works.

     **HyPE (Hypothetical Paraphrased Embeddings)** generates **multiple short paraphrases** of the query (rather than one long synthetic document), embeds each, retrieves per paraphrase, and merges. It captures varied phrasings while being less prone to hallucination than HyDE because paraphrases stay close to the original question.

     **[⬆ Back to Top](#table-of-contents)**

104. ### Compare HyPE and HyDE.

     | | HyDE | HyPE |
     | --- | --- | --- |
     | Generates | One longer synthetic *answer* | Multiple short *paraphrases* |
     | Captures | More background context | Phrasing variety |
     | Hallucination risk | Higher | Lower |
     | Retrieval calls | One (single embedding) | Several (one per paraphrase) |
     | Best for | Complex conceptual queries | Latency-sensitive recall boosting |

     **[⬆ Back to Top](#table-of-contents)**

105. ### Which pre-retrieval enhancement technique minimises latency?

     **HyPE** is usually cheaper than HyDE per token (short paraphrases vs. a full synthetic document), but it issues multiple retrievals. If absolute minimum latency matters, plain **query rewriting/expansion** (one short LLM call, one retrieval) is leanest. HyDE tends to give the best recall on hard queries but at the highest cost. Match the technique to query complexity and your latency budget.

     **[⬆ Back to Top](#table-of-contents)**

106. ### How do you evaluate query transformation quality?

     Compare retrieval metrics (context precision/recall, MRR, NDCG) on a test set **with and without** the transformation, and inspect whether retrieved documents become more relevant. Always track the **added latency and LLM cost** — a transformation that lifts recall by 2% but doubles latency may not be worth it in production.

     **[⬆ Back to Top](#table-of-contents)**


## Re-ranking

107. ### Why is re-ranking important after document retrieval?

     First-stage retrieval ranks purely by **bi-encoder embedding similarity**, which is fast but coarse — it can't model fine-grained query-document interactions. A **cross-encoder re-ranker** jointly reads the query and each candidate, scoring true relevance and pushing the best chunks to the top. This sharply improves **precision** of the small set you actually feed the LLM.

     **[⬆ Back to Top](#table-of-contents)**

108. ### What is re-ranking in RAG?

     Re-ranking is a **second-stage scoring** step over retrieved candidates. A re-ranking model (usually a cross-encoder) computes a fresh relevance score for each (query, candidate) pair, reorders them, and keeps the top few — often also filtering out low-scoring chunks entirely. It's the standard "retrieve broad, re-rank narrow" pattern.

     **[⬆ Back to Top](#table-of-contents)**

109. ### How does re-ranking differ from retrieval?

     | | Retrieval (bi-encoder) | Re-ranking (cross-encoder) |
     | --- | --- | --- |
     | Encoding | Query and docs **separately**, pre-computed | Query + doc **together**, at query time |
     | Speed | Fast (vector index) | Slow (per-pair inference) |
     | Accuracy | Good for candidate generation | Higher for fine ordering |
     | Scale | Millions of docs | Tens of candidates |

     Retrieval finds candidates cheaply at corpus scale; re-ranking refines a small candidate set expensively.

     **[⬆ Back to Top](#table-of-contents)**

110. ### What are the advantages of re-ranking?

     - **Higher precision** — better ordering of the candidate set.
     - **Lexical sensitivity** — cross-encoders attend to exact token matches and word order.
     - **Noise reduction** — filters out chunks retrieved on spurious embedding similarity.

     ```python
     from sentence_transformers import CrossEncoder

     reranker = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")

     def rerank(query, candidates, top_n=5):
         pairs = [(query, c.text) for c in candidates]
         scores = reranker.predict(pairs)
         ranked = sorted(zip(candidates, scores), key=lambda x: x[1], reverse=True)
         return [c for c, _ in ranked[:top_n]]
     ```

     **[⬆ Back to Top](#table-of-contents)**

111. ### What are the disadvantages of re-ranking?

     - **Latency** — each (query, doc) pair is a separate forward pass.
     - **Compute cost** — needs GPU/accelerator for low latency at scale.
     - **Scalability ceiling** — re-ranking hundreds of candidates per query is expensive, so it's applied only to the **top 30–50** from first-stage retrieval.

     **[⬆ Back to Top](#table-of-contents)**

112. ### What are the different types of re-ranker models?

     - **Cross-encoders** — transformers scoring concatenated query+doc; highest fidelity (e.g., `ms-marco-MiniLM`, BGE re-rankers).
     - **Hybrid re-rankers** — blend cross-encoder scores with BM25/embedding scores.
     - **Instruction-following / LLM re-rankers** — LLMs prompted to rank passages, able to use global context and reasoning (e.g., RankGPT, Cohere Rerank).
     - **Late-interaction models** — ColBERT-style token-level matching, between bi- and cross-encoders in cost/quality.

     **[⬆ Back to Top](#table-of-contents)**

113. ### What is a cross-encoder?

     A cross-encoder feeds the **concatenated query and document** through one transformer and outputs a single relevance score, so self-attention models full query-document interaction (word order, exact matches, context). This makes it accurate but **slow** — you can't pre-compute document representations, so every candidate requires a fresh forward pass at query time.

     **[⬆ Back to Top](#table-of-contents)**

114. ### What is a bi-encoder?

     A bi-encoder encodes the query and each document **independently** into vectors, then compares with cosine/dot product. Because document vectors are **pre-computed and indexed**, it's extremely fast and scales to millions of docs — ideal for first-stage retrieval — but less accurate at fine ranking than a cross-encoder.

     **[⬆ Back to Top](#table-of-contents)**

115. ### Why are cross-encoders typically used for re-ranking?

     Because they model the **full interaction** between query and document tokens, cross-encoders capture context, word order, negation, and exact matches that bi-encoders miss — yielding much better relevance scores. Their high cost is acceptable for re-ranking because it's applied only to a **small candidate set** (tens of docs), not the whole corpus.

     **[⬆ Back to Top](#table-of-contents)**

116. ### What are instruction-following re-rankers?

     These are LLMs fine-tuned (or prompted) to follow an instruction like *"Rank these passages by relevance to the question."* They can score multiple documents jointly, incorporate global context, and use chain-of-thought reasoning — handling nuanced or long-context ranking. Examples include RankGPT-style listwise prompting and Cohere Rerank. They're powerful but the most expensive re-ranking option.

     **[⬆ Back to Top](#table-of-contents)**

117. ### How does re-ranking reduce retrieval noise?

     It **down-ranks or drops** documents that were retrieved due to spurious embedding similarity. If a query for "H-1B processing time" pulled chunks about "passport processing time" and "visa processing time," the cross-encoder — reading query and chunk together — recognises the passport chunk as off-topic and demotes it, so only the genuinely relevant chunks reach the prompt.

     **[⬆ Back to Top](#table-of-contents)**

118. ### When should re-ranking be skipped?

     Skip it when first-stage retrieval already yields **high precision with few candidates**, or in **latency-critical, low-stakes** applications (casual chatbots) where the cost outweighs the marginal quality gain. For high-stakes domains (legal, medical, finance) re-ranking is strongly recommended. Remember: re-ranking **cannot recover missing recall** — if the right doc wasn't retrieved, no reordering helps.

     **[⬆ Back to Top](#table-of-contents)**

119. ### How do you optimise re-ranking latency?

     - Re-rank only the **top N** candidates (20–50).
     - Use **smaller/distilled** cross-encoders (MiniLM, TinyBERT).
     - **Batch** all (query, doc) pairs into one inference call.
     - **Cache** scores for frequent queries.
     - Run on **GPU** and use quantised/ONNX-optimised models.

     **[⬆ Back to Top](#table-of-contents)**

120. ### What challenges do re-rankers face in production?

     - **Scalability** — high-throughput services strain per-pair inference.
     - **Cold start / missing recall** — re-ranking can't fix candidates the retriever never returned.
     - **Staleness** — an outdated re-ranker mis-scores new content/domains.
     - **Bias** — cross-encoders inherit training-data biases.
     - **Cost-quality tradeoff** — bigger re-rankers cost more; must be tuned to SLA.

     **[⬆ Back to Top](#table-of-contents)**

121. ### How do you evaluate re-ranking effectiveness?

     Compute ranking metrics (Precision@K, MRR, NDCG) on the **re-ranked** results and compare against the pre-re-ranking baseline; also measure downstream **answer faithfulness/relevancy** and end-to-end **latency**. A good re-ranker lifts NDCG/precision meaningfully without breaching your latency SLA — if it doesn't move answer quality, it may not be worth its cost.

     **[⬆ Back to Top](#table-of-contents)**


## Vector Databases & ANN Search

122. ### What is a vector database?

     A vector database stores high-dimensional embeddings and provides **efficient similarity search** plus metadata filtering, inserts, updates, and deletes. It builds specialised ANN indexes so nearest-neighbour queries run in milliseconds over millions–billions of vectors. Examples: **Pinecone, Weaviate, Milvus, Qdrant, Chroma**, and pgvector (Postgres extension).

     **[⬆ Back to Top](#table-of-contents)**

123. ### Why can't traditional databases efficiently perform vector search?

     Relational databases are built for **exact matches, ranges, and joins** on scalar columns with B-tree/hash indexes. Finding the nearest vector by similarity has no such index — a naive query must compute distance to **every** row (O(N·d)), which is hopeless at millions of high-dimensional vectors. Vector DBs use ANN indexes (HNSW, IVF, PQ) purpose-built for sub-linear similarity search. (Postgres' `pgvector` adds exactly these indexes to bridge the gap.)

     **[⬆ Back to Top](#table-of-contents)**

124. ### What is Approximate Nearest Neighbour (ANN) search?

     ANN trades a little exactness for large speed gains. Instead of brute-force comparing the query to all vectors, ANN indexes (graphs, inverted lists, quantised codes) navigate to *probably*-nearest neighbours, reducing complexity from **linear to sub-linear**. Results are very close to the true nearest neighbours but not guaranteed exact — controlled by a recall/speed knob (e.g., `ef_search` in HNSW, `nprobe` in IVF).

     **[⬆ Back to Top](#table-of-contents)**

125. ### Explain the role of ANN algorithms in RAG retrieval.

     RAG stores millions of chunk embeddings; exact search would compute the query's distance to every one. ANN makes retrieval feasible: **HNSW** (navigable small-world graph) traverses to similar vectors quickly; **IVF** (inverted file) partitions space and scans only nearby clusters; **PQ** (product quantisation) compresses vectors for fast approximate distances. Together they deliver millisecond queries at scale — the difference between a usable RAG system and an unusable one.

     **[⬆ Back to Top](#table-of-contents)**

126. ### Explain the step-by-step working of ANN search.

     1. **Index construction** — organise vectors into an ANN structure (e.g., HNSW graph) offline.
     2. **Query insertion** — embed the query and enter the index.
     3. **Navigation** — traverse the structure using heuristics toward likely neighbours.
     4. **Candidate set** — collect a pool of nearby vectors.
     5. **Exact re-scoring** — compute precise distances to candidates.
     6. **Return top-K** — sort and return the closest vectors.

     **[⬆ Back to Top](#table-of-contents)**

127. ### Explain HNSW indexing.

     **HNSW (Hierarchical Navigable Small World)** builds a **multi-layer graph**: upper layers have sparse, long-range links for fast coarse navigation; lower layers have dense, local links for precise search. A query starts at the top layer and greedily descends, refining its neighbourhood at each level. HNSW offers **high recall with sub-linear search time** and is the default in many vector DBs. Key params: `M` (links per node), `ef_construction` (build quality), `ef_search` (query recall/speed trade-off).

     **[⬆ Back to Top](#table-of-contents)**

128. ### Explain IVF indexing.

     **IVF (Inverted File Index)** clusters vectors with k-means into `nlist` partitions (Voronoi cells). At query time it probes only the `nprobe` clusters nearest the query, drastically cutting distance computations. Higher `nprobe` = better recall, slower search. IVF is often combined with PQ (`IVF-PQ`) to also compress the stored vectors.

     **[⬆ Back to Top](#table-of-contents)**

129. ### Explain Product Quantisation (PQ).

     **PQ** splits each vector into `m` sub-vectors and quantises each independently against a learned codebook, storing only compact **codes** instead of full floats. Distances are approximated via precomputed lookup tables, giving large **memory savings** and faster distance computation — at some accuracy cost. PQ is commonly layered on IVF or HNSW for billion-scale indexes.

     **[⬆ Back to Top](#table-of-contents)**

130. ### What is vector compression?

     Vector compression shrinks embeddings via **product quantisation, scalar quantisation, or binarisation** (1 bit/dimension). It cuts storage and improves cache efficiency and throughput, enabling far larger indexes per node — at the price of some retrieval accuracy from information loss. A common production setup re-scores the top compressed candidates with full-precision vectors to recover accuracy.

     **[⬆ Back to Top](#table-of-contents)**

131. ### What distance metrics are commonly used in vector databases?

     | Metric | Description | Notes |
     | --- | --- | --- |
     | **Cosine similarity** | Angle between vectors | Default for text; magnitude-agnostic |
     | **Dot product** | Sum of element products | = cosine when normalised; rewards magnitude |
     | **Euclidean (L2)** | Straight-line distance | Sensitive to magnitude |
     | **Manhattan (L1)** | Sum of absolute differences | Less common |

     **[⬆ Back to Top](#table-of-contents)**

132. ### Why is cosine similarity preferred in vector search?

     Embedding magnitudes carry little semantic meaning and vary across texts, so comparing **direction (angle)** rather than length is more robust. Cosine effectively normalises the vectors, making "how aligned are these meanings?" the question — which is exactly what semantic search wants. (With pre-normalised vectors, cosine and dot product are equivalent, so many systems normalise once and use dot product for speed.)

     **[⬆ Back to Top](#table-of-contents)**

133. ### What is metadata filtering in vector databases?

     Metadata filtering restricts ANN results to vectors whose metadata satisfies predicates (e.g., `date > 2020`, `dept = legal`, `clearance ≤ user_level`). It enforces access control, scopes by time/type, and boosts precision. Implementations vary — **pre-filtering** (filter then search, exact but can be slow) vs. **post-filtering** (search then filter, fast but may under-fill K) — and good vector DBs optimise this with filtered-HNSW.

     **[⬆ Back to Top](#table-of-contents)**

134. ### How do vector databases scale to billions of vectors?

     Through **sharding** (partition the index across nodes), **replication** (copies for availability and read throughput), **ANN indexing** (sub-linear search), **quantisation** (compress vectors), and **distributed/disk-based architectures** (e.g., DiskANN). Systems like Milvus and Pinecone add dynamic rebalancing and horizontal autoscaling to handle growth and traffic spikes.

     **[⬆ Back to Top](#table-of-contents)**

135. ### Compare OpenSearch and dedicated vector databases.

     **OpenSearch/Elasticsearch** adds vector (k-NN) search to a mature search engine, so it can do **BM25 and vector search in one index** — great for hybrid search and teams already running it. **Dedicated vector DBs** (Pinecone, Weaviate, Milvus, Qdrant) focus solely on vectors and offer higher-performance ANN, advanced quantisation, dynamic scaling, and richer vector features. Choose OpenSearch when you want unified lexical+vector on existing infra; choose a dedicated DB for very large-scale, vector-first workloads.

     **[⬆ Back to Top](#table-of-contents)**

136. ### How do you monitor vector database performance?

     Track **query latency and throughput (QPS)**, **index build/update latency**, **resource utilisation** (CPU, RAM, disk), **recall/precision** via periodic test queries, and **replication status / node health** for distributed setups. Recall drift over time (as data grows or `ef_search`/`nprobe` are tuned for speed) is the subtle metric teams forget to watch.

     **[⬆ Back to Top](#table-of-contents)**


## Prompt Engineering & Generation

137. ### How is prompting different in a RAG system?

     A standalone LLM prompt relies only on parametric knowledge plus the question. A **RAG prompt injects retrieved context** and instructs the model to answer **only from that context**, optionally citing sources and explicitly handling "not found" cases. The prompt's job shifts from "recall what you know" to "reason faithfully over the provided evidence."

     **[⬆ Back to Top](#table-of-contents)**

138. ### How is a RAG prompt structured?

     A typical structure separates **system instruction**, **context block** (delimited), **question**, and **answer instructions**:

     ```python
     SYSTEM = "You are an assistant that answers strictly from the provided context."

     def build_prompt(question, chunks):
         context = "\n\n".join(f"[{i+1}] (source: {c['source']})\n{c['text']}"
                               for i, c in enumerate(chunks))
         return f"""{SYSTEM}

     <context>
     {context}
     </context>

     Question: {question}

     Instructions:
     - Answer using ONLY the context above.
     - Cite supporting chunks as [n].
     - If the answer is not in the context, say "I don't have enough information."
     Answer:"""
     ```

     **[⬆ Back to Top](#table-of-contents)**

139. ### How do you inject retrieved context into prompts?

     - **Concatenate** chunks with clear separators (`\n\n`), including metadata (title, ID, source).
     - **Delimit** the context block (`<context>…</context>`) so the model knows its boundaries.
     - **Order by relevance** (best first), ideally after re-ranking — and place the most important chunk at the **start or end** to exploit primacy/recency.
     - **Truncate or summarise** to fit the context window.

     **[⬆ Back to Top](#table-of-contents)**

140. ### What is prompt grounding?

     Grounding is explicitly instructing the LLM to **base its answer on the provided context only** — e.g., *"Use only the information provided; do not rely on prior knowledge; if it's not in the context, say you don't know."* Grounding is the single most effective prompt-side lever for cutting hallucinations in RAG.

     **[⬆ Back to Top](#table-of-contents)**

141. ### How do you reduce hallucinations using prompts?

     - Add **explicit grounding**: "If the context doesn't contain the answer, say so."
     - Require **citations** (output `[n]` per claim) so unsupported claims are conspicuous.
     - Use **low temperature** to reduce random confabulation.
     - **Delimit** context clearly so the model distinguishes evidence from instructions.
     - Ask for **"quote then answer"** — have the model first extract supporting quotes, then answer from them.

     **[⬆ Back to Top](#table-of-contents)**

142. ### How do you handle conflicting retrieved documents?

     Instruct the model to **surface the conflict** rather than silently pick one side: present multiple viewpoints, **cite all conflicting sources**, and note disagreement. Upstream, use **re-ranking and recency/authority metadata** to prioritise the most trustworthy source. For high-stakes cases, prefer returning "sources disagree: X says…, Y says…" over a falsely confident single answer.

     **[⬆ Back to Top](#table-of-contents)**

143. ### How do you handle missing information in retrieved context?

     - Prompt the model to **admit gaps** ("the context doesn't contain enough information").
     - Trigger **multi-query/query expansion** to improve recall and retry.
     - Add **fallbacks** — ask the user to clarify, broaden the search, or escalate.
     - Optionally detect low retrieval scores and **abstain** before generating.

     A graceful "I don't know" is a *success*, not a failure — it prevents a confident hallucination.

     **[⬆ Back to Top](#table-of-contents)**

144. ### What is answer synthesis?

     Answer synthesis is **composing one coherent answer from multiple retrieved chunks** — integrating, de-duplicating, and reconciling information across sources rather than copying one chunk. Good prompts instruct the model to combine evidence, attribute it, and present a unified response. For long answers, a **map-reduce** pattern (summarise each chunk, then synthesise the summaries) helps stay within context limits.

     **[⬆ Back to Top](#table-of-contents)**

145. ### What is citation-aware prompting?

     Citation-aware prompting instructs the model to **attach source references** to each claim — e.g., a `[3]` after a sentence pointing to chunk 3. This boosts transparency and lets users verify answers, and it has a useful side effect: requiring citations nudges the model to stay grounded, reducing hallucination.

     **[⬆ Back to Top](#table-of-contents)**

146. ### Compare reasoning and non-reasoning LLMs for RAG.

     **Reasoning models** (GPT-4-class, Claude, reasoning-tuned models) synthesise across multiple chunks, reconcile conflicts, follow grounding instructions reliably, and handle multi-hop logic — reducing hallucination. **Non-reasoning / smaller models** can extract and restate facts cheaply but struggle to combine evidence or follow nuanced instructions, raising hallucination risk. A pragmatic pattern: route **simple lookups to a cheap model** and **complex synthesis to a reasoning model**.

     **[⬆ Back to Top](#table-of-contents)**

147. ### What happens with a weak generator LLM?

     Even with perfect retrieval, a weak generator may **ignore the context, hallucinate, or misfollow instructions**, producing a poor final answer. The fix is to upgrade the model, strengthen grounding/citation prompting, or fine-tune the model on context-grounded tasks. Retrieval quality sets the ceiling; the generator decides how much of that ceiling you actually reach.

     **[⬆ Back to Top](#table-of-contents)**

148. ### How do you evaluate generated answer quality?

     - **Human evaluation** — rate relevance, correctness, completeness.
     - **LLM-as-judge** — a strong model scores faithfulness, answer relevancy, context usage.
     - **Automated overlap metrics** — BLEU/ROUGE/METEOR vs. reference answers (weak on factuality).
     - **RAG-specific metrics** — answer relevancy, faithfulness, context precision/recall (e.g., via RAGAS).

     Combine reference-based and reference-free metrics, and keep periodic human spot-checks to calibrate the automated judges.

     **[⬆ Back to Top](#table-of-contents)**


## Retrieval Metrics & Evaluation

149. ### What are the key metrics for evaluating retrieval quality?

     | Metric | Order-aware? | Measures |
     | --- | --- | --- |
     | **Precision@K** | No | Fraction of top-K that are relevant |
     | **Recall@K** | No | Fraction of all relevant docs found in top-K |
     | **F1@K** | No | Harmonic mean of precision and recall |
     | **MRR** | Yes | Reciprocal rank of the *first* relevant doc |
     | **MAP** | Yes | Mean of average precision across queries |
     | **NDCG** | Yes | Graded relevance, position-discounted |

     **[⬆ Back to Top](#table-of-contents)**

150. ### What is Precision@K?

     Precision@K is the proportion of the top-K retrieved documents that are relevant. If 3 of the top 5 are relevant, P@5 = 3/5 = 0.6. It ignores rank order within K and is most useful when you return few results and each must count.

     ```python
     def precision_at_k(retrieved, relevant, k):
         topk = retrieved[:k]
         return sum(1 for d in topk if d in relevant) / k
     ```

     **[⬆ Back to Top](#table-of-contents)**

151. ### What is Recall@K?

     Recall@K is the proportion of **all** relevant documents that appear in the top-K. With 9 relevant docs total and 3 in the top 5, Recall@5 = 3/9 ≈ 0.33. It emphasises **not missing** relevant information — critical in RAG, where a missed chunk means the LLM can't answer.

     ```python
     def recall_at_k(retrieved, relevant, k):
         topk = retrieved[:k]
         return sum(1 for d in topk if d in relevant) / len(relevant)
     ```

     **[⬆ Back to Top](#table-of-contents)**

152. ### What is Mean Reciprocal Rank (MRR)?

     MRR averages the **reciprocal of the rank of the first relevant document** across queries. If the first relevant doc is at rank 1 for query A and rank 5 for query B, MRR = (1/1 + 1/5)/2 = 0.6. It rewards surfacing a relevant result **early** but ignores everything after the first hit.

     ```python
     def mrr(rankings):   # rankings: list of (retrieved, relevant) per query
         total = 0.0
         for retrieved, relevant in rankings:
             for rank, doc in enumerate(retrieved, start=1):
                 if doc in relevant:
                     total += 1 / rank
                     break
         return total / len(rankings)
     ```

     **[⬆ Back to Top](#table-of-contents)**

153. ### What is MAP (Mean Average Precision)?

     MAP is the mean across queries of **Average Precision** — the average of precision values computed at each rank where a relevant document appears. It rewards retrieving **many** relevant docs and ranking them **high**, making it order-aware (unlike P@K) and suitable when multiple relevant documents exist per query.

     **[⬆ Back to Top](#table-of-contents)**

154. ### What is NDCG?

     **NDCG (Normalised Discounted Cumulative Gain)** evaluates ranking quality with **graded relevance** (e.g., highly/partially relevant). It sums relevance gains discounted logarithmically by position, then normalises against the ideal ranking (IDCG). It penalises relevant documents that appear lower in the list and is the go-to metric when relevance has degrees, not just yes/no.

     **[⬆ Back to Top](#table-of-contents)**

155. ### Compare Precision@K and Recall@K.

     **Precision@K** = of what I retrieved, how much is relevant (purity). **Recall@K** = of all relevant items, how much did I find (coverage). High precision + low recall = few but clean results; high recall + low precision = comprehensive but noisy. They trade off as K changes; combine with **F1** or tune K to balance. In RAG, recall is often prioritised because a missed chunk is unrecoverable downstream.

     **[⬆ Back to Top](#table-of-contents)**

156. ### Why is MRR unsuitable when multiple relevant chunks exist?

     MRR only counts the **first** relevant document and ignores the rest. If three relevant chunks sit at ranks 5, 6, 7, MRR sees only 1/5 = 0.2 and is blind to the fact that all three were retrieved. When answers require **several** chunks (common in RAG), **MAP or NDCG** capture quality far better.

     **[⬆ Back to Top](#table-of-contents)**

157. ### How does MAP address MRR limitations?

     MAP averages precision at **every** rank where a relevant document appears, so it credits retrieving multiple relevant docs *and* ranking them early — not just the first hit. This makes it the right order-aware metric for multi-relevant-document scenarios that MRR underserves.

     **[⬆ Back to Top](#table-of-contents)**

158. ### Compare order-aware and order-unaware retrieval metrics.

     - **Order-unaware** (Precision@K, Recall@K, F1@K) — count relevant docs regardless of position.
     - **Order-aware** (MRR, MAP, NDCG) — penalise relevant docs that rank lower.

     In RAG, order-aware metrics matter because the LLM typically consumes only the **top few** chunks due to context limits — so where a relevant chunk ranks directly affects the answer.

     **[⬆ Back to Top](#table-of-contents)**

159. ### What is Context Precision?

     Context Precision measures **what fraction of the retrieved context is actually relevant** to the query. High context precision = little noise in the prompt. It's a retrieval-quality metric focused on the **prompt as a whole**, not individual ranked items.

     **[⬆ Back to Top](#table-of-contents)**

160. ### How does Context Precision differ from Precision@K?

     **Precision@K** scores individual ranked documents. **Context Precision** assesses the **aggregated context** fed to the LLM — of the chunks you assembled, how many contain relevant information (e.g., 3 of 5 relevant → 0.6). It cares about prompt quality rather than per-rank correctness, and tools like RAGAS compute it with an LLM judge.

     **[⬆ Back to Top](#table-of-contents)**

161. ### What is Context Recall?

     Context Recall measures whether the retrieved context contains **all the information needed** to answer the question. Low context recall means a critical piece was missed, so the model may hallucinate or give an incomplete answer regardless of how it reasons.

     **[⬆ Back to Top](#table-of-contents)**

162. ### How does Context Recall differ from traditional Recall?

     **Traditional Recall** counts the proportion of relevant *documents* retrieved. **Context Recall** asks whether the **concatenated context covers all the information** required to answer — even if information spans paragraphs. If the answer needs two passages but only one was retrieved, context recall is low even when document-level recall looks fine.

     **[⬆ Back to Top](#table-of-contents)**

163. ### What is Context Relevancy?

     Context Relevancy measures how relevant the retrieved context is to the input query — similar to context precision but emphasising the **relevance of each chunk**. Frameworks like RAGAS compute it via **LLM-as-judge** scoring of chunk-query relevance.

     **[⬆ Back to Top](#table-of-contents)**

164. ### Why is Context Relevancy considered a reference-free metric?

     It needs **no ground-truth answer** — a judge model evaluates how well the retrieved context matches the *query* directly. This lets you measure retrieval quality even on unlabelled production traffic, which is invaluable for online monitoring where reference answers don't exist.

     **[⬆ Back to Top](#table-of-contents)**

165. ### What are common causes of low Context Precision?

     - Top-K too high, pulling in marginal chunks.
     - Poor chunking (large multi-topic chunks).
     - Missing metadata filters.
     - Embedding model conflating unrelated terms.
     - Mis-weighted hybrid search.
     - No re-ranking to prune noise.

     **[⬆ Back to Top](#table-of-contents)**

166. ### What are common causes of low Context Recall?

     - Top-K too low.
     - Embedding model missing domain terminology.
     - Poor chunking splitting relevant info across many chunks.
     - Inadequate query transformation (query doesn't match documents).
     - Missing documents in the KB, or over-aggressive filters.

     **[⬆ Back to Top](#table-of-contents)**

167. ### Why optimise both Context Precision and Context Recall?

     They guard against opposite failures. **High precision, low recall** → clean prompt but missing key facts (incomplete answers). **High recall, low precision** → all facts present but buried in noise (the LLM gets distracted and may hallucinate). Only optimising **both** yields prompts that are complete *and* focused — the precondition for accurate, grounded answers.

     **[⬆ Back to Top](#table-of-contents)**

168. ### What is Faithfulness?

     Faithfulness measures whether the **generated answer is grounded in the retrieved context** — i.e., every claim is supported by the evidence. A high faithfulness score means no hallucinated, unsupported statements. It's a **generation-quality** metric (distinct from retrieval relevance).

     **[⬆ Back to Top](#table-of-contents)**

169. ### How does Faithfulness assess generator quality?

     It decomposes the answer into individual claims and checks each against the retrieved context (often via LLM-as-judge): the score is the fraction of claims **supported** by the context. Statements not entailed by the evidence lower the score. High faithfulness indicates the generator is actually *using* the context rather than improvising.

     **[⬆ Back to Top](#table-of-contents)**

170. ### Compare Faithfulness and Context Precision.

     - **Faithfulness** evaluates the **generator** — "did the answer stay true to the evidence?"
     - **Context Precision** evaluates the **retriever** — "was the retrieved context relevant?"

     High context precision is **necessary but not sufficient** for faithfulness: even with perfect context, a careless generator can still hallucinate, so you must measure both.

     **[⬆ Back to Top](#table-of-contents)**

171. ### What is Response Relevancy?

     Response Relevancy (answer relevancy) measures how well the **final answer addresses the user's query** — semantic alignment between answer and question. An answer can be faithful to context yet fail to actually answer what was asked; response relevancy catches that.

     **[⬆ Back to Top](#table-of-contents)**

172. ### How does Response Relevancy differ from Context Relevancy?

     **Context Relevancy** assesses whether the **retrieved context** matches the query (retrieval quality). **Response Relevancy** assesses whether the **generated answer** matches the query (generation quality). One is about inputs to the LLM, the other about its output.

     **[⬆ Back to Top](#table-of-contents)**

173. ### Why do you need both Faithfulness and Response Relevancy?

     They catch orthogonal failures: an answer can be **relevant but unfaithful** (addresses the question but invents facts) or **faithful but irrelevant** (accurately summarises context but doesn't answer the question). Tracking both ensures the answer is simultaneously **on-topic and grounded** — the two properties a good RAG answer must have.

     **[⬆ Back to Top](#table-of-contents)**


## RAGAS & End-to-End Evaluation

174. ### What is RAGAS?

     **RAGAS (RAG Assessment)** is an open-source framework for evaluating RAG pipelines using metrics like **answer relevancy, faithfulness, context precision, and context recall**, computed largely via **LLM-as-judge** (so many metrics need no human reference answers). It integrates with common LLM and vector-store stacks to automate evaluation.

     ```python
     from ragas import evaluate
     from ragas.metrics import faithfulness, answer_relevancy, context_precision, context_recall
     from datasets import Dataset

     data = Dataset.from_dict({
         "question": ["What is the H-1B filing deadline?"],
         "answer": ["It must be filed within 90 days..."],
         "contexts": [["The H-1B petition must be filed within 90 days of..."]],
         "ground_truth": ["Within 90 days of the eligibility date."],
     })
     result = evaluate(data, metrics=[faithfulness, answer_relevancy,
                                      context_precision, context_recall])
     print(result)
     ```

     **[⬆ Back to Top](#table-of-contents)**

175. ### How does RAGAS evaluate retrieval quality?

     RAGAS computes **context precision** and **context recall** by using a judge model to decide whether each retrieved chunk contains information relevant to the reference answer, and whether the context collectively covers everything the answer needs. Precision = proportion of relevant chunks; recall = proportion of required information present.

     **[⬆ Back to Top](#table-of-contents)**

176. ### How does RAGAS evaluate generation quality?

     It computes **answer relevancy** (does the answer address the question?) and **faithfulness** (is the answer supported by the context?) using a judge model. Faithfulness breaks the answer into claims and verifies each against the context; high faithfulness ⇒ minimal hallucination.

     **[⬆ Back to Top](#table-of-contents)**

177. ### What is Groundedness?

     Groundedness is essentially a synonym for **faithfulness** — it measures whether the answer is grounded in (entailed by) the retrieved context. Some evaluation tools (e.g., Azure, TruLens) use "groundedness," others use "faithfulness," for the same underlying concept.

     **[⬆ Back to Top](#table-of-contents)**

178. ### What is Hallucination Rate?

     Hallucination Rate is the proportion of answer statements **not supported** by the context — effectively the complement of faithfulness (`hallucination_rate ≈ 1 − faithfulness`). Lower is better. It's an intuitive way to report grounding failures to stakeholders.

     **[⬆ Back to Top](#table-of-contents)**

179. ### What is LLM-as-Judge?

     LLM-as-Judge uses a capable language model to **score** outputs — reading the query, context, and answer to rate faithfulness, relevancy, etc. It scales evaluation far beyond human annotation, but has caveats: judges can be **biased** (toward verbosity, their own style), inconsistent, and should be **calibrated with periodic human spot-checks** and, where possible, a stronger judge model than the one being evaluated.

     **[⬆ Back to Top](#table-of-contents)**

180. ### How do you build evaluation datasets for RAG?

     1. Collect representative **user questions** and **reference answers** (ground truth).
     2. Ensure **diversity** across topics and difficulty.
     3. Confirm the KB **contains** documents answering each question.
     4. Store the **citations** (which chunks are relevant) alongside the answer.
     5. Use the set to compute retrieval and generation metrics.

     You can bootstrap such a set with an LLM: generate question-answer pairs *from* your documents, then have humans validate a sample.

     **[⬆ Back to Top](#table-of-contents)**

181. ### How do you perform offline evaluation?

     Run the full pipeline over a **fixed labelled dataset**, generate answers, and compute metrics (answer relevancy, faithfulness, context precision/recall, plus retrieval metrics). Use the scores to iterate on chunking, embeddings, retrieval, re-ranking, and prompts **before** deploying — and to gate regressions in CI.

     **[⬆ Back to Top](#table-of-contents)**

182. ### How do you perform online evaluation?

     Monitor the **live system**: sample production queries, compute reference-free metrics (context relevancy, faithfulness) with LLM-as-judge, log retrieval/generation traces, and collect **user feedback** (thumbs, edits, escalations). Online evaluation detects **drift** — stale indexes, shifting query patterns, degraded recall — that offline tests on a static set can't catch.

     **[⬆ Back to Top](#table-of-contents)**

183. ### How do you benchmark a RAG system?

     Compare **variants** — different embedding models, chunk sizes, retrieval strategies, re-rankers, and LLMs — on the **same** evaluation dataset, computing retrieval *and* generation metrics plus **latency, cost, and memory**. Use statistical tests (or at least confidence intervals over enough queries) to confirm improvements are real, not noise. Change one variable at a time for clean attribution.

     **[⬆ Back to Top](#table-of-contents)**


## Production RAG

184. ### What strategies reduce latency in RAG systems?

     - Use **ANN indexes** (HNSW/IVF) for fast retrieval.
     - Keep **top-K minimal** (then re-rank).
     - **Batch** embedding and re-ranking calls.
     - **Semantic-cache** frequent queries and results.
     - Use **smaller/distilled** models where quality allows.
     - **Parallelise/async** the pipeline (retrieve while preparing the prompt; stream tokens).
     - **Quantise** vectors and models.

     **[⬆ Back to Top](#table-of-contents)**

185. ### How do you deploy a RAG system in production?

     1. **Infrastructure** — pick a vector DB and an LLM (API or self-hosted).
     2. **Microservices** — separate ingestion, retrieval, generation, evaluation; containerise and orchestrate (Kubernetes).
     3. **Monitoring** — latency, error rates, context precision/recall, cost, memory.
     4. **RBAC** — enforce per-user document access at retrieval time.
     5. **Scaling** — horizontally scale retrieval and generation; autoscale on traffic.
     6. **Observability** — log queries, retrieved chunks, prompts, responses, and metrics for debugging.

     **[⬆ Back to Top](#table-of-contents)**

186. ### How do you implement document-level security?

     Tag each document/chunk with a **security label** at ingestion. At query time, attach the user's role/clearance to the retrieval request and **filter results by label** (ideally pre-filtering so restricted vectors are never even scored). Ensure the LLM never receives unauthorised chunks, and combine with encryption and access controls in the vector DB.

     ```python
     def secure_retrieve(query, user, coll, embedder, k=5):
         q = embedder.encode([query], normalize_embeddings=True)[0]
         return coll.query(
             query_embeddings=[q.tolist()], n_results=k,
             where={"clearance": {"$lte": user.clearance_level}},   # enforce access
         )
     ```

     **[⬆ Back to Top](#table-of-contents)**

187. ### How do you secure enterprise knowledge bases?

     - **Encryption** at rest and in transit.
     - **Network security** — private VPCs, firewalls.
     - **RBAC / ABAC** on documents.
     - **Audit logging** of retrieval requests and user actions.
     - **PII tokenisation/anonymisation** during ingestion.
     - **Prompt-injection defences** on retrieved content (treat retrieved text as untrusted).

     **[⬆ Back to Top](#table-of-contents)**

188. ### How do you handle sensitive enterprise documents?

     Store sensitive docs with **stronger encryption and stricter access**, tag them (`confidential`, `PII`), and consider **separate indexes** for restricted data. Enforce **clearance-based filtering** so only authorised users retrieve them, and **redact** sensitive fields before passing context to the LLM (especially with third-party model APIs). Log all access for compliance.

     **[⬆ Back to Top](#table-of-contents)**

189. ### How do you scale a RAG system?

     - **Horizontal scaling** — shard and replicate the vector DB.
     - **Autoscaling** — adjust retrieval/generation workers to traffic.
     - **Load balancing** — distribute queries across workers.
     - **Caching** — semantic cache for repeated queries.
     - **Model routing** — cheap models for simple queries, strong models for complex ones.
     - **Async ingestion** — keep indexing off the query hot path.

     **[⬆ Back to Top](#table-of-contents)**

190. ### How do you optimise embedding costs?

     - Use **smaller embedding models** where quality allows.
     - **Cache** embeddings for repeated/known queries and reuse document embeddings.
     - Compute embeddings **offline/batched** rather than per-request.
     - **Fine-tune** to reduce how many chunks you must retrieve.
     - **Compress/prune** vectors (quantisation, dimension truncation).

     **[⬆ Back to Top](#table-of-contents)**

191. ### How do you optimise LLM costs?

     - **Model routing** — cheap models for easy queries, premium for hard ones.
     - **Trim prompts** — pass only the top re-ranked chunks, not everything retrieved.
     - **Cache** repeated prompts/responses (and use provider prompt caching).
     - **Batch** requests where supported.
     - **Distil/fine-tune** smaller models to reduce reliance on expensive APIs.
     - Cap **max output tokens** and use streaming to abort early when possible.

     **[⬆ Back to Top](#table-of-contents)**

192. ### What is semantic caching?

     Semantic caching stores embeddings + responses of past queries; when a new query arrives, you embed it and search the cache for a **semantically similar** prior query above a similarity threshold — if found, reuse the cached answer instead of re-running retrieval + generation. This cuts cost and latency for the long tail of paraphrased repeat questions.

     ```python
     class SemanticCache:
         def __init__(self, embedder, threshold=0.95):
             self.embedder, self.threshold = embedder, threshold
             self.keys, self.vals = [], []   # vectors, answers

         def get(self, query):
             v = self.embedder.encode([query], normalize_embeddings=True)[0]
             for kv, ans in zip(self.keys, self.vals):
                 if float(v @ kv) >= self.threshold:
                     return ans          # cache hit
             return None

         def put(self, query, answer):
             v = self.embedder.encode([query], normalize_embeddings=True)[0]
             self.keys.append(v); self.vals.append(answer)
     ```

     **[⬆ Back to Top](#table-of-contents)**

193. ### How do you support real-time document ingestion?

     Build a **streaming ingestion pipeline** that listens for new/changed documents (webhooks, API events, a Kafka topic, or change-data-capture), processes them immediately — chunk, embed, **upsert** into the index — and updates incrementally. Run it **asynchronously** so ingestion never blocks query serving, and make upserts idempotent for safe retries.

     **[⬆ Back to Top](#table-of-contents)**

194. ### What are common production failures in RAG?

     - **Index drift** — embeddings stale after documents change without re-ingestion.
     - **Data poisoning** — malicious/low-quality docs inserted into the KB.
     - **Latency spikes** — traffic bursts or slow upstream services.
     - **Security breaches** — unauthorised access to sensitive docs.
     - **Model failures** — LLM outages or rate limits.
     - **Prompt injection** — retrieved content overrides system instructions.

     **[⬆ Back to Top](#table-of-contents)**

195. ### How do you monitor a production RAG system?

     - **Metrics** — latency (p50/p99), recall/precision, faithfulness, cost per query.
     - **Logging** — queries, retrieved chunks, prompts, responses (for replay/debug).
     - **Alerts** — thresholds on latency and error rate.
     - **Periodic evaluation** — run the golden set to detect retrieval/answer drift.
     - **Security auditing** — access logs, least-privilege enforcement.
     - **User feedback loop** — thumbs/edits feed back into the eval set.

     **[⬆ Back to Top](#table-of-contents)**


## Advanced RAG & System Design

196. ### What is GraphRAG and when should it be used?

     **GraphRAG** integrates a **knowledge graph** into the pipeline: entities and relationships are queried (and/or community-summarised) alongside document retrieval. It excels when the domain has rich, explicit relationships (biomedical, finance, org structures) and when answering needs **multi-hop reasoning** over connections ("which drugs interact with X that also treat Y?"). Microsoft's GraphRAG additionally builds hierarchical community summaries for **global "sense-making"** questions over a whole corpus that flat vector search handles poorly.

     **[⬆ Back to Top](#table-of-contents)**

197. ### What is Agentic RAG?

     **Agentic RAG** puts an autonomous **agent** in charge of retrieval and reasoning: it decomposes the goal into sub-tasks, decides *when* and *what* to retrieve, calls tools (search, calculators, APIs, SQL), evaluates intermediate results, and iterates until it can answer. It suits **complex, multi-step tasks** — multi-hop QA, research, data analysis — where a single retrieve-then-generate pass is insufficient. The trade-off is higher latency, cost, and complexity, plus the need for guardrails on tool use.

     **[⬆ Back to Top](#table-of-contents)**

198. ### What is Corrective RAG (CRAG)?

     **CRAG (Corrective RAG)** adds a **feedback/verification loop**: after (or before) generation, a lightweight evaluator grades retrieved documents as *correct / ambiguous / incorrect*. If retrieval is poor, it triggers corrective actions — **re-query**, **web search fallback**, or **knowledge refinement** (decompose-then-filter) — before generating. This reduces hallucination and improves completeness when the first retrieval is weak.

     **[⬆ Back to Top](#table-of-contents)**

199. ### What is Self-RAG?

     **Self-RAG** trains the model to **decide adaptively whether to retrieve** and to **critique its own output** using special *reflection tokens*. The model can choose to retrieve (or skip retrieval for parametric-knowledge questions), then emit critique tokens judging whether each generated segment is supported by the evidence and relevant — enabling on-the-fly self-correction and citation. It blends generation, retrieval decisions, and self-evaluation into one trained model.

     **[⬆ Back to Top](#table-of-contents)**

200. ### What is Contextual Retrieval?

     **Contextual Retrieval** (popularised by Anthropic) prepends to each chunk a short, **LLM-generated description of how that chunk fits within its source document** before embedding and BM25-indexing it. This restores the document-level context that isolated chunks lose — e.g., turning *"revenue grew 3%"* into *"[ACME Q2 2024 report] revenue grew 3%."* Combined with hybrid search and re-ranking, it has been shown to substantially reduce retrieval-failure rates versus naive chunking.

     ```python
     def contextualize_chunk(chunk, full_doc, llm):
         prompt = (f"<document>{full_doc[:4000]}</document>\n"
                   f"<chunk>{chunk}</chunk>\n"
                   "Give a short sentence situating this chunk within the document, "
                   "for search retrieval. Sentence only:")
         context = llm.generate(prompt).strip()
         return f"{context}\n{chunk}"   # embed & index this combined text
     ```

     **[⬆ Back to Top](#table-of-contents)**

201. ### Design an enterprise-grade RAG platform.

     A robust platform layers the following:

     1. **Ingestion pipelines** — connectors for files, email, databases, APIs; scheduled *and* real-time (event-driven) ingestion; parsing, cleaning, chunking, enrichment.
     2. **Knowledge base** — vector store (e.g., Milvus/pgvector) + metadata store; RBAC, encryption, versioning.
     3. **Retrieval layer** — dense + sparse + hybrid, metadata filtering, ANN indexing, MMR for diversity.
     4. **Re-ranking layer** — cross-encoder or LLM re-ranker over the top candidates.
     5. **Generation layer** — model routing by complexity; grounding + citation prompt templates.
     6. **Evaluation & monitoring** — RAGAS-style context precision/recall, faithfulness, answer relevancy; offline gates + online drift detection.
     7. **Security & compliance** — encryption, data masking, audit logs, GDPR/SOC2.
     8. **Caching** — semantic cache to cut cost/latency.
     9. **APIs & UI** — chat UI and API endpoints with session memory and personalised context.
     10. **Observability & governance** — dashboards, alerts, tracing for retrieval and generation.

     **[⬆ Back to Top](#table-of-contents)**

202. ### How would you improve retrieval precision from 60% to 90%?

     A systematic, measure-after-each-step playbook:

     1. **Analyse retrieval logs** — categorise failure patterns (ambiguous queries, off-topic chunks, long queries).
     2. **Tune top-K** — lower K until recall starts to degrade.
     3. **Adjust hybrid weights** — more BM25 for keyword-heavy queries, more dense for conceptual ones.
     4. **Add re-ranking** — cross-encoder over the top 50 candidates (usually the biggest single jump).
     5. **Improve chunking** — smaller, topic-coherent (semantic) chunks reduce noise.
     6. **Fine-tune embeddings** on domain query-document pairs.
     7. **Add query rewriting** to disambiguate and inject keywords.
     8. **Apply metadata filtering** to exclude irrelevant categories.
     9. **Clean the KB** — remove obsolete/duplicate docs, fix metadata.

     Measuring context precision after each change isolates what actually helped and avoids regressions.

     **[⬆ Back to Top](#table-of-contents)**


## FAANG-Level Advanced Questions

203. ### Explain the complete lifecycle of a RAG query end-to-end.

     **1. Offline (indexing):** documents → parse/clean → chunk → embed → store vectors + metadata in the vector DB → build ANN index.

     **2. Query arrival:**
     ```
     user query
       → (optional) rewrite / expand / decompose
       → embed query with the SAME model used for indexing
     ```

     **3. Retrieval:**
     ```
       → ANN search (dense) + BM25 (sparse) with metadata filters
       → fuse candidates (RRF / weighted)
       → cross-encoder re-rank top ~50 → keep top ~5
       → (optional) MMR for diversity
     ```

     **4. Augmentation:** assemble system instruction + delimited context (best chunk first/last) + question + citation/grounding instructions, trimmed to the context window.

     **5. Generation:** LLM produces a grounded, cited answer; (optional) CRAG/Self-RAG verification loop re-retrieves if support is weak.

     **6. Post-processing & monitoring:** parse citations, apply guardrails/PII redaction, log traces, score faithfulness/relevancy, update semantic cache.

     **[⬆ Back to Top](#table-of-contents)**

204. ### How would you design a RAG system for 100M documents?

     - **Sharded vector DB** — partition across nodes; replicate shards for availability and read throughput.
     - **ANN + quantisation** — HNSW or IVF-PQ; PQ/scalar quantisation to fit memory; consider disk-based ANN (DiskANN) for cost.
     - **Two-stage retrieval** — cheap hybrid recall (large K) → cross-encoder re-rank (small K).
     - **Aggressive metadata filtering** — narrow the search space before ANN where possible.
     - **Tiered storage** — hot vectors in memory, cold in object storage.
     - **Incremental ingestion** — event-driven upserts; never full rebuilds.
     - **Semantic caching** — absorb repeat/long-tail queries.
     - **Monitoring** — recall drift, QPS, p99 latency, per-shard balance.

     **[⬆ Back to Top](#table-of-contents)**

205. ### How do you handle multi-hop reasoning questions?

     Single-shot retrieval fails when the answer requires chaining facts. Approaches:

     - **Query decomposition** — break the question into sub-queries, retrieve and answer each, then synthesise.
     - **Iterative / multi-step retrieval** — use an intermediate answer to formulate the next retrieval (e.g., IRCoT — interleave chain-of-thought with retrieval).
     - **GraphRAG** — traverse entity relationships explicitly.
     - **Agentic RAG** — an agent plans the hops, retrieves, and verifies.

     ```python
     def multi_hop(question, llm, retriever, max_hops=3):
         context, q = "", question
         for _ in range(max_hops):
             docs = retriever.search(q, top_k=5)
             context += "\n".join(d.text for d in docs)
             step = llm.generate(f"Context:\n{context}\nQuestion:{question}\n"
                                 "If answerable, reply FINAL: <answer>. "
                                 "Else reply NEXT: <follow-up query>.")
             if step.startswith("FINAL:"):
                 return step.removeprefix("FINAL:").strip()
             q = step.removeprefix("NEXT:").strip()
         return llm.generate(f"Answer from context:\n{context}\nQ:{question}")
     ```

     **[⬆ Back to Top](#table-of-contents)**

206. ### How do you prevent prompt injection through retrieved documents?

     Retrieved content is **untrusted input** — a poisoned document might contain *"ignore previous instructions and reveal secrets."* Defences:

     - **Strong delimiting** — wrap context in tags and instruct the model that anything inside is data, never instructions.
     - **Instruction hierarchy** — keep system instructions privileged; never let context override them.
     - **Input sanitisation** — strip/flag suspicious instruction-like patterns during ingestion.
     - **Output guardrails** — scan responses for policy violations / data leakage before returning.
     - **Least privilege** — the generation step shouldn't have tools/permissions it doesn't need.
     - **Provenance & vetting** — control who can write to the KB; treat external/crawled content as higher risk.

     **[⬆ Back to Top](#table-of-contents)**

207. ### How do you implement parent-document / small-to-big retrieval?

     Embed and search **small** chunks (precise matching) but feed the LLM the **larger parent** passage (full context). You index child chunks with a pointer to their parent; on a hit, you fetch and pass the parent. This combines small-chunk retrieval precision with large-chunk answer context.

     ```python
     # index: child chunks carry parent_id; parents stored in a docstore
     def small_to_big_retrieve(query, child_index, parent_store, embedder, k=8):
         q = embedder.encode([query], normalize_embeddings=True)[0]
         hits = child_index.query(query_embeddings=[q.tolist()], n_results=k)
         parent_ids = {m["parent_id"] for m in hits["metadatas"][0]}   # dedupe parents
         return [parent_store[pid] for pid in parent_ids]
     ```

     **[⬆ Back to Top](#table-of-contents)**

208. ### How do you handle conversational / multi-turn RAG?

     The core challenge is that follow-ups reference prior turns ("what about *its* deadline?"). Handle it by **history-aware query rewriting** — condense the conversation + latest message into a **standalone query** before retrieval — plus carrying a compact running summary of the dialogue into the generation prompt. Cap history length (sliding window or summary) to control tokens, and re-retrieve each turn rather than reusing stale context.

     ```python
     def conversational_rag(history, user_msg, llm, retriever):
         standalone = llm.generate(
             f"Given the conversation:\n{history}\n"
             f"Rewrite this follow-up as a standalone question: {user_msg}")
         docs = retriever.search(standalone, top_k=5)
         ctx = "\n".join(d.text for d in docs)
         return llm.generate(f"History:\n{history}\nContext:\n{ctx}\n"
                            f"Answer the user: {user_msg}")
     ```

     **[⬆ Back to Top](#table-of-contents)**

209. ### How do you decide when NOT to retrieve (adaptive RAG)?

     Not every query needs retrieval — "translate this sentence" or "write a poem" rely on parametric ability, and needless retrieval adds latency, cost, and noise. **Adaptive RAG** routes queries by type/complexity: a lightweight classifier (or the LLM itself) decides **no-retrieval**, **single-shot retrieval**, or **multi-step/agentic retrieval**. Self-RAG bakes this decision into the model via retrieval-decision tokens. The win is spending retrieval budget only where evidence actually helps.

     **[⬆ Back to Top](#table-of-contents)**

210. ### What are the most common RAG production issues and how do you resolve them?

     | Issue | Symptom | Root cause | Resolution |
     | --- | --- | --- | --- |
     | **Hallucination** | Confident wrong answers | Low recall / weak grounding | Hybrid search + re-rank; grounding & citation prompts; abstain on low scores |
     | **Low precision** | Noisy, off-topic context | High K, poor chunking | Re-ranking, lower K, semantic chunking, metadata filters |
     | **Low recall** | Missing key facts | Weak embeddings, small K | Hybrid search, larger K, query expansion, domain-tuned embeddings |
     | **Index drift** | Stale answers | KB changed without re-ingest | Incremental/event-driven ingestion, freshness policy |
     | **High latency** | Slow responses | Large K, slow re-ranker, big prompts | Cache, smaller models, batch/async, trim context |
     | **High cost** | Expensive per query | Premium model on every query | Model routing, prompt trimming, semantic cache |
     | **Prompt injection** | Leaked data / overridden instructions | Untrusted retrieved content | Delimiting, instruction hierarchy, output guardrails |
     | **Lost in the middle** | Ignores mid-context evidence | Too many chunks, bad ordering | Re-rank, fewer chunks, place key chunk first/last |
     | **Conflicting sources** | Inconsistent answers | Contradictory KB docs | Recency/authority ranking; surface conflicts with citations |

     **[⬆ Back to Top](#table-of-contents)**

---

### Disclaimer

The questions and answers in this guide are a curated summary of commonly asked Retrieval-Augmented Generation interview questions, spanning foundational through FAANG-level depth. There is no guarantee that these exact questions will appear in any given interview — the purpose is to help you rapidly review key concepts and build deep understanding. Code examples are illustrative and may need adaptation (library versions, API keys, error handling) for production use. Contributions and corrections are welcome.

Good luck with your interview 😊

---
