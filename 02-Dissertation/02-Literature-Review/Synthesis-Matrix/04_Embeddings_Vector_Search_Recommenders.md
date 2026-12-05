# 04: Embeddings, Vector Search and Recommenders (Agent 3)

**Relevance:** Agent 3 embeds customer conversations and purchase histories, stores them in **PostgreSQL + pgvector**, finds the *k* most similar past buyers, and suggests what they bought. This is user-based collaborative filtering through similarity search, used inside a conversation.

---

## 1. Key ideas

- **Sentence embeddings** map text (a conversation, a product description, a purchase history summary) to a dense vector, so that similar meaning gives high **cosine similarity**.
- **User-based kNN collaborative filtering:** find the users closest to the target and score each item by how many of those neighbours bought it, weighted by similarity:
  `score(i) = Σ_{u ∈ kNN} sim(target, u) · bought(u, i)`
- **Approximate nearest neighbour (ANN) indexes** make kNN fast. pgvector supports:
  - **HNSW** (graph-based): high recall, fast queries, more memory, slower build. It can be built on an empty table and recall barely changes after updates. **This is the default choice.**
  - **IVFFlat** (cluster-based): faster build, less memory, lower recall at the same speed. Centroids come from the data present at build time, so recall degrades as data changes.
- **Conversational recommender system (CRS):** a recommender that works through multi-turn dialogue (Jannach et al., 2021). LLMs now act as the dialogue layer and **call recommender tools**.

## 2. Core sources

### Embeddings
| Source | Notes | Status |
|---|---|---|
| Reimers, N. & Gurevych, I. (2019) *Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks*. EMNLP-IJCNLP 2019, pp. 3982–3992. doi:10.18653/v1/D19-1410. arXiv:1908.10084 | Siamese/triplet BERT gives cosine-comparable embeddings. The similar-pair search over 10k sentences drops from ~65 h to ~5 s. Basis of the `sentence-transformers` library. | ✅ |
| sentence-transformers docs. https://www.sbert.net | Practical models. For mixed Sinhala/English text, consider `paraphrase-multilingual-MiniLM-L12-v2` or `LaBSE`. | ⚠️ check model list |

### pgvector
| Source | Notes | Status |
|---|---|---|
| pgvector GitHub. https://github.com/pgvector/pgvector | Official docs: `vector` type, `<=>` cosine distance, HNSW/IVFFlat. | ⚠️ read directly |
| Microsoft Learn, *Optimize performance when using pgvector*. https://learn.microsoft.com/en-us/azure/postgresql/extensions/how-to-optimize-performance-pgvector | IVFFlat builds faster and uses less memory. HNSW has a better speed-recall trade-off. | ✅ |
| DigitalOcean, *Best practices for PostgreSQL vector search*. https://docs.digitalocean.com/products/vector-databases/postgresql/concepts/vector-search/ | Recommends HNSW for most workloads. | ✅ |
| Tembo benchmark, *Vector indexes in Postgres using pgvector: IVFFlat vs HNSW*. https://tembo.io/blog/ | At recall 0.998: HNSW 40.5 QPS vs IVFFlat 2.6 QPS. Memory 729 MB vs 257 MB. | ✅ (blog) |
| EnterpriseDB pgvector docs. https://www.enterprisedb.com/docs/pg_extensions/pgvector/using/ | Use HNSW if ≥98% recall is required. Consider IVFFlat for >2M rows with heavy churn. | ✅ |

### Conversational recommenders
| Source | Notes | Status |
|---|---|---|
| Jannach, D., Manzoor, A., Cai, W. & Chen, L. (2021) *A Survey on Conversational Recommender Systems*. *ACM Computing Surveys*, 54(5), Article 105. arXiv:2004.00646 | Defines CRS, its approaches and how they are evaluated. **Core citation.** Written before LLMs. | ✅ |
| Gao, C. et al. (2021) *Advances and challenges in conversational recommender systems: A survey*. *AI Open*. arXiv:2101.09459 | Second CRS survey. | ⚠️ verify |
| *A Survey on Generative Recommendation: Data, Model, and Tasks* (2025). arXiv:2510.27157 | Groups LLM-based conversational recommendation into five directions. | ✅ |
| *Large Language Models for Generative Recommendation: A Survey and Visionary Discussions* (2023). arXiv:2309.01157 | LLM-for-RecSys overview. | ✅ |

### LLM recommender agents
| Source | Notes | Status |
|---|---|---|
| Huang, X., Lian, J. et al. (2023) *Recommender AI Agent: Integrating Large Language Models for Interactive Recommendations* (**InteRecAgent**). arXiv:2308.16505 | The LLM is the controller and **classical recommenders are tools**, with memory, planning and reflection. **The same pattern as your Agent 3** (LLM + pgvector kNN tool). Code: aka.ms/recagent | ✅ |
| Wang, Y. et al. (2023) *RecMind: Large Language Model Powered Agent for Recommendation*. arXiv:2308.14296 | Planning + memory + tools. Comparable to the fully trained P5 model. | ✅ |
| Lian, J. et al. (2024) *RecAI: Leveraging LLMs for Next-Generation Recommender Systems*. arXiv:2403.06465 | Toolkit (agent, explainer, evaluator). | ✅ |
| Peng, Q. et al. (2025) *A Survey on LLM-powered Agents for Recommender Systems*. arXiv:2502.10050 | Taxonomy: recommender-oriented / interaction-oriented / **simulation-oriented**. | ✅ |
| *Towards Agentic Recommender Systems in the Era of Multimodal LLMs* (2025). arXiv:2503.16734 | Position paper. | ✅ |
| Kim et al. (2025) *Towards Personalized Conversational Sales Agents: Contextual User Profiling for Strategic Action* (**CSales / CSI / CSUser**). arXiv:2504.08754 | Combines preference elicitation, recommendation and **persuasion**. Includes an e-commerce user simulator. **Highly relevant to Agents 3 and 4.** | ✅ |

## 3. How it applies to this project

```sql
-- Sketch
CREATE EXTENSION vector;
CREATE TABLE customer_embedding (
  customer_id  BIGINT PRIMARY KEY,
  behaviour_vec vector(384),     -- from purchase history + conversation summary
  updated_at   TIMESTAMPTZ
);
CREATE INDEX ON customer_embedding USING hnsw (behaviour_vec vector_cosine_ops);

-- k most similar past buyers
SELECT customer_id, 1 - (behaviour_vec <=> $1) AS sim
FROM customer_embedding
WHERE customer_id <> $2
ORDER BY behaviour_vec <=> $1
LIMIT 20;
```

- **Cold start** (a new lead with no history): embed the *current conversation + the campaign product*, which gives a content-based fallback.
- **Filter** candidates by stock > 0 before handing them to Agent 4 (this enforces the constraint early).
- **Offline evaluation:** leave-last-purchase-out on Olist / Online Retail II with Hit@k, Precision@k, Recall@k and NDCG@k. Compare against baselines: popularity, item-kNN, and (optionally) implicit ALS.

## 4. Gaps / notes
- InteRecAgent and RecMind recommend, but they don't **choose an incentive** or **check margins**. Your system connects the recommender's output to a bandit offer and a guardrail.
- Embedding *behaviour* (purchase sequences) as *text* is a design choice to justify. An alternative is learned item embeddings (item2vec). You could compare both as an ablation.
