# 07: Datasets, Buyer Simulation and Evaluation Metrics

**Relevance:** Stage 1 of the evaluation uses a buyer simulator built from public e-commerce data. Stage 2 is live validation. The baselines are a rule-based bot and a plain LLM bot.

---

## 1. Public datasets

| Dataset | Content | Use in this project | Link | Status |
|---|---|---|---|---|
| **Olist Brazilian E-Commerce Public Dataset** | About 100k orders (2016–2018) from multiple Brazilian marketplaces. Relational tables: customers, orders, order_items, payments, **reviews (text)**, products, sellers, geolocation, category translation. Anonymised. | Purchase histories for **customer embeddings (Agent 3)**. Price/freight for **margin simulation**. Review text for intent/sentiment. | Kaggle: `olistbr/brazilian-ecommerce` https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce | ✅ (secondary descriptions; check licence on Kaggle, believed CC BY-NC-SA 4.0) |
| **UCI Online Retail II** | UK online gift retailer. **1,067,371** transactions, 01/12/2009–09/12/2011. Invoice, StockCode, Description, Quantity, Price, CustomerID, Country. CC BY 4.0. | RFM features, **repeat-buyer behaviour**, sales velocity → **slow-moving stock (Agent 1)**. Recommender evaluation. | https://archive.ics.uci.edu/dataset/502/online+retail+ii | ✅ |
| **RetailRocket** | E-commerce **clickstream**: view / add-to-cart / transaction events, about 1.4M sessions, item properties, category tree. Anonymous sessions. | View → cart → buy funnel probabilities for the **simulator**. Session-based recommendation. | Kaggle: `retailrocket/ecommerce-dataset` | ✅ (via papers) |
| **Open Bandit Dataset (ZOZOTOWN)** | Real logged bandit feedback from fashion e-commerce, under random and Bernoulli TS policies, with ground-truth policy values. | **Off-policy validation of Agent 4** on real data. | https://research.zozo.com/data.html ; `pip install obp` ; arXiv:2008.07146 | ✅ |
| Amazon Reviews 2023 (McAuley Lab) | Reviews + metadata, 33 categories | Optional: richer product text and review-based user embeddings. | https://amazon-reviews-2023.github.io | ⚠️ verify |

**Note for the thesis:** none of these come from Sri Lanka. Justify them as *behavioural proxies* and calibrate the simulator parameters (price sensitivity, channel mix, COD share) with Sri Lankan statistics from file 08 and data from the live site.

---

## 2. Buyer / user simulation

### Approaches
1. **Parametric (statistical) simulator.** This is the recommended core because it is reproducible and gives exact regret.
   Each simulated buyer *u* has a latent preference vector θ_u (from clustering real purchase data), price sensitivity β_u, a channel preference, and an intent level. Purchase probability for product *p* with offer *o*:
   ```
   P(buy | u, p, o, ch) = σ( θ_uᵀ φ_p + β_u · discount(o) − γ · price_p + δ_ch + ε )
   ```
   Because the "true" model is known, you can compute the optimal arm and therefore the **exact regret**.
2. **LLM-based simulated customers.** Use them for conversation realism (testing Agents 2, 3 and 5 in dialogue), not for computing regret.

### Sources
| Source | Notes | Status |
|---|---|---|
| **RetailSynth** (2024) *Simulation-Based Benchmarking of RL Agents for Personalized Retail Promotions*. arXiv:2405.10469 | Synthetic shoppers calibrated on retail data, used to benchmark coupon policies. **The closest template for your simulator.** | ✅ |
| Bougie, N. & Watanabe, N. (2025) **SimUSER**: *Simulating User Behavior with LLMs for Recommender System Evaluation*. arXiv:2504.12722 | Persona + memory + perception agents. Persona matching, then evaluation. | ✅ |
| Zhang, Z. et al. (2025) *LLM-Powered User Simulator for Recommender System*. AAAI 2025. arXiv:2412.16984 | An LLM simulator for training RL recommenders. | ✅ |
| Kim et al. (2025) **CSUser** (in CSales), arXiv:2504.08754 | An LLM e-commerce **sales-conversation** user simulator built from real behaviour data. Most simulators target movies, but this one targets e-commerce. **Very relevant.** | ✅ |
| **AlignUSER** (2026). arXiv:2601.00930 | Human-aligned LLM agents with a world model. Notes that offline metrics often diverge from online ones. | ✅ |
| PUB, a personality-driven user behaviour simulator (Big Five). arXiv:2506.04551 | Uses purchase frequency and category preference from logs. | ✅ (snippet) |
| RecInter (2025). arXiv:2505.16429 | User actions reshape the environment (feedback loop). | ✅ (snippet) |
| Park, J.S. et al. (2023) *Generative Agents*. arXiv:2304.03442 | Background for LLM-simulated humans. | ✅ |
| Shi, J.-C. et al. (2019) *Virtual-Taobao: Virtualizing Real-World Online Retail Environment for RL*. AAAI 2019. arXiv:1805.10000 | A classic e-commerce simulator. | ⚠️ verify |

---

## 3. Metrics (per agent and whole system)

| Component | Metric | Definition / note | Reference |
|---|---|---|---|
| Agent 2: intent | Macro-F1, per-class P/R | Class imbalance is likely | standard |
| Agent 2: identity | **Precision / Recall / F1 of matched pairs**; also pairwise and cluster-level F1 | Report at several thresholds; PR curve | Christen (2012) ch. 7 |
| Agent 3: recommender | **Hit@k, Precision@k, Recall@k, NDCG@k**, coverage | Leave-last-out | Järvelin, K. & Kekäläinen, J. (2002) *Cumulated gain-based evaluation of IR techniques*. ACM TOIS 20(4) ⚠️ verify |
| Agent 4: bandit | **Cumulative regret**, average reward, conversion, profit | Mean ± CI over seeds | Lattimore & Szepesvári (2020) |
| Agent 4: off-policy | IPW / DR estimated policy value | On the Open Bandit Dataset | Saito et al. (2021) |
| Agent 5: guardrail | Violation rate, false-block rate, latency | Red-team set | Dong et al. (2024) |
| Agent 1: content | Human rating (Likert), factual accuracy, CTR (live) | | Dubé & Xu (2026) |
| **Whole system** | **Conversion rate, revenue, gross margin, response time, % leads answered** | vs baselines | — |

### Baselines (from the topic guide)
1. **Rule-based chatbot:** keyword replies, fixed 5% discount, no memory.
2. **Plain LLM chatbot:** the same LLM with no cross-channel identity, no bandit and no guardrails.
3. **Ablations** (recommended for an MSc): full system minus one component at a time (−identity, −recommender, −bandit (fixed offer), −guardrail). This shows what each agent contributes.

### Statistical testing
- Simulator: ≥10 random seeds, report mean ± 95% CI, Wilcoxon / paired t-test between systems.
- Live site: A/B split if traffic allows. Otherwise use a before/after comparison and state its limitations clearly.
