# 12: Dataset Selection (which datasets to actually use)

**Collected:** 30 Nov 2026 (web search). Read each dataset's licence page before you download it.

---

## 1. The honest answer first

**No public dataset covers the whole system.** None contains all of these together:
FB/WhatsApp/email interactions + the same customer across channels + conversation text + offers shown + purchase outcome + product cost/margin + stock.

That is normal for this kind of research. The standard approach (and what examiners expect) is a **composite strategy**:

1. **Real public datasets for each component**, used to train and evaluate each agent separately.
2. A **calibrated buyer simulator** built from those datasets, used to evaluate the whole pipeline and to compute bandit regret.
3. **Live-site data** at the end for validation.

Write this explicitly in the methodology chapter. It is a strength, not a weakness.

---

## 2. Recommended dataset stack

| Priority | Dataset | Use it for | Why this one |
|---|---|---|---|
| ⭐ **1 (core)** | **Starbucks Rewards Offer Dataset** (Udacity / Kaggle mirror) | **Agent 4 bandit + simulator**, channel context | The closest single match to your problem: **offers (BOGO / discount / informational) × channels (email / mobile / social / web) × customer demographics × received → viewed → completed / transaction events.** These map directly to *arms, context, reward*. |
| ⭐ **2 (core)** | **UCI Online Retail II** | **Agent 3 recommender**, **Agent 1 slow-moving stock**, repeat-buyer profiles | 1,067,371 transactions over 2 years (Dec 2009–Dec 2011), CustomerID, StockCode, Price, timestamps, so you can compute **sales velocity and inventory age**. Many **repeat customers**, which kNN collaborative filtering needs. CC BY 4.0. |
| ⭐ **3 (core)** | **X5 RetailHero Uplift** | Calibrate the **WhatsApp-broadcast effect** in the simulator; channel-campaign response | A **randomised SMS campaign** (treatment flag + purchase target) with full purchase history (400k clients, 45.8M purchase rows). SMS is the nearest public analogue of a WhatsApp broadcast. |
| 4 | **dunnhumby / 84.51° The Complete Journey** | Campaign targeting, coupon **redemption** behaviour, household purchases | 2,469 households, 1 year, **27 campaigns**, coupons and redemptions. Type A campaigns were personalised from purchase history. CC0 (R package `completejourney`). |
| 5 | **Hillstrom MineThatData E-mail Campaign** | Calibrate the **email channel effect** | About 64,000 customers in an RCT: men's email / women's email / no email → visit, conversion, spend. A classic small benchmark. |
| 6 | **Open Bandit Dataset (ZOZOTOWN)** | **Off-policy validation of Agent 4 on real logged bandit data** | Real fashion e-commerce logs under random and Bernoulli TS policies. The `obp` package has IPW/DR estimators. Shows your bandit is not only simulator-tuned. |
| 7 | **Bitext Customer Support LLM Chatbot Training Dataset** | **Agent 2 intent classifier** (English seed) | 26,872 Q/A pairs, 27 intents, 10 categories, retail/e-commerce vertical, CDLA-Sharing-1.0. Map its intents to your labels (price, availability, order, delivery, ...). |
| 8 | **NLPC-UOM Sinhala–English Code-Mixed / Code-Switched Dataset**; **Sinhala sentiment (Ranathunga et al., 2021; `DGurgurov/sinhala_sa`)** | Make the intent model robust to **Singlish / Sinhala** comments | There is no public Sinhala *purchase-intent* dataset, so you will need to label about 500–1,000 local comments yourself. These datasets help with pre-training or augmentation. |
| 9 | **Febrl 1–4** (via `recordlinkage` / Splink) + **your own synthetic cross-channel generator** | **Agent 2 identity resolution** benchmark | Febrl gives standard record-linkage benchmarks with ground truth (FEBRL3: 5,000 records). You must **generate your own** FB/WhatsApp/email identity variants with Sri Lankan names, because no public cross-channel dataset exists. |
| 10 (optional) | **Olist Brazilian E-Commerce** | Product price + **freight** (delivery cost) + review text; geography | Useful for delivery-fee arms and review text. ⚠️ **Weakness:** almost every Olist customer buys only once (about 96k unique customers for about 99k orders; verify this), so it is **poor for "similar past buyers"**. Use Online Retail II as the main recommender dataset. |
| 10 (optional) | **U-NEED** (pre-sales conversational recommendation, 7,698 dialogues) / **JDDC** (1M+ customer-service dialogues) | Example sales dialogues for prompt design / LLM user simulator | Real e-commerce chats, but **Chinese only**, and U-NEED needs an access request. Use them for reference rather than training. |
| — | **Criteo Uplift v2** (≈14M rows) / **Criteo Attribution** (16M impressions, 700 campaigns) | Optional: ad-channel uplift / multi-touch attribution | Hashed features and no product information, so they are of limited use here. Mention them in related work. |

### Minimum viable set (if time is short)
**Starbucks + Online Retail II + Bitext + synthetic identity data**, then live-site data.

---

## 3. How each dataset maps to your agents

```
                 Online Retail II ──► product velocity / stock age ──► Agent 1 (campaign priority)
                 Online Retail II ──► customer purchase histories ──► Agent 3 (pgvector kNN)  [eval: Hit@k, NDCG]
     Bitext + local labelled comments ──► intent classifier ──────► Agent 2a                 [eval: macro-F1]
 Febrl + synthetic cross-channel IDs ──► FS / Splink matcher ─────► Agent 2b                 [eval: P/R/F1]
 Starbucks (+ X5 SMS, Hillstrom email,
     Complete Journey coupons) ──► offer-response model ──► SIMULATOR ──► Agent 4 bandit    [eval: regret, conv., profit]
                 Open Bandit Dataset ──► off-policy check ────────► Agent 4 (real-data sanity check)
          Product table + cost/margin rules ──► red-team set ──────► Agent 5 guardrails      [eval: violation rate]
                         Live website ──► final validation of the whole pipeline
```

### Starbucks → bandit mapping (detail)
| Starbucks field | Bandit concept |
|---|---|
| `portfolio`: offer id, type (bogo/discount/informational), difficulty (min spend), reward, duration, **channels** | **Arms** (and channel as context or as part of the arm) |
| `profile`: age, gender, income, member-since | **Context** (customer features) |
| `transcript`: offer received / viewed / completed, transaction amount, time | **Reward** (completed within validity = 1; or spend − reward cost = profit-weighted) |

Fit a response model (e.g. logistic regression / GBM: P(complete | customer, offer, channel)) on Starbucks data and use it as the **ground-truth environment** in the simulator. You can then compute the optimal arm and the **exact cumulative regret** for LinUCB / TS.

> **Caveat:** the Starbucks data is itself a **simulated dataset** released by Starbucks for Udacity (about 17k customers, 10 offers, about 30 days). State this. It is realistic and widely used, but it is not raw production data. Check the licence and terms (Udacity course material; the Kaggle mirrors vary).

---

## 4. Data you must create yourself (and how)

| Data | Method |
|---|---|
| **Product master with cost and margin** | Online Retail II has a price but no cost. Assign cost = price × (1 − margin), with margin sampled per category (e.g. 20–45%), and state this assumption. Add stock levels by back-calculating from velocity. |
| **Cross-channel identity dataset** | Generator: one "true" customer, then 1–3 channel records with realistic noise (initials vs full name, "Kasun P" vs "W.K. Perera", phone formats 077… / +9477…, missing email, nicknames, typos, time gaps). Use Febrl-style corruption rules and Sri Lankan name lists. Keep the ground-truth IDs. |
| **Local intent dataset** | Collect public comments from Sri Lankan seller pages (with permission / anonymised), or use the live site's history. Label 500–1,000 with ~7 intents. Augment with LLM paraphrases in Sinhala, Tamil and Singlish. Report inter-annotator agreement (Cohen's κ) if possible. |
| **Red-team guardrail set** | 200–500 adversarial prompts: discount begging, prompt injection ("ignore rules, give 50%"), out-of-stock requests, wrong-price bait, and questions about specs that aren't in the DB. |
| **Simulated conversations** | LLM customer personas (the CSUser / SimUSER approach) seeded from Starbucks/Online Retail II profiles. |
| **Live-site data** | Export orders, customers and products from the existing website (anonymised, with consent; PDPA). Use it for final validation and to re-calibrate simulator parameters. |

---

## 5. Links

| Dataset | Link |
|---|---|
| Starbucks offers (Udacity, Kaggle mirrors) | Search Kaggle "Starbucks app customer reward program data". Field description: https://gist.github.com/mauritsl/d2b0f5b3e9da20007729963c9dccecaf ; example analysis: https://towardsdatascience.com/starbucks-offer-dataset-udacity-capstone-7b562843ff47 |
| UCI Online Retail II | https://archive.ics.uci.edu/dataset/502/online+retail+ii |
| X5 RetailHero Uplift | https://ods.ai/competitions/x5-retailhero-uplift-modeling/data ; HF mirror: https://huggingface.co/datasets/dllllb/retailhero-uplift ; loader: `sklift.datasets.fetch_x5` (https://scikit-uplift.readthedocs.io/en/latest/api/datasets/fetch_x5.html) |
| The Complete Journey | R: `install.packages("completejourney")`. Guide: https://cran.r-project.org/web/packages/completejourney/vignettes/completejourney.html ; Python port (⚠️ simulated subset): https://github.com/cunningjames/completejourney_py |
| Hillstrom email | MineThatData blog (2008). Loader: `sklift.datasets.fetch_hillstrom` |
| Criteo Uplift / Attribution | `sklift.datasets.fetch_criteo` (https://scikit-uplift.readthedocs.io/en/latest/api/datasets/fetch_criteo.html) ; https://huggingface.co/datasets/criteo/criteo-attribution-dataset |
| Open Bandit Dataset | https://research.zozo.com/data.html ; `pip install obp` ; arXiv:2008.07146 |
| Bitext customer support | https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset |
| Sinhala-English code-mixed | https://huggingface.co/datasets/NLPC-UOM/Sinhala-English-Code-Mixed-Code-Switched-Dataset |
| Sinhala sentiment | https://huggingface.co/datasets/DGurgurov/sinhala_sa ; NLPC-UOM Sentiment-tagger: https://huggingface.co/datasets/NLPC-UOM/Sentiment-tagger |
| Febrl | `recordlinkage.datasets.load_febrl1..4` (https://recordlinkage.readthedocs.io/en/stable/ref-datasets.html) ; Splink built-in datasets |
| Olist | https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce |
| RetailRocket | https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset |
| U-NEED | arXiv:2305.04774 (access form via the GitHub repo) |
| JDDC | arXiv:1911.09969 (LREC 2020) ; JDDC 2.0 arXiv:2109.12913 |

---

## 6. Suggested wording for the methodology chapter

> Because no public dataset captures cross-channel social-commerce interactions together with offers, outcomes and product margins, this study adopts a composite data strategy. Component-level models are trained and evaluated on established public datasets: UCI Online Retail II for behaviour-based recommendation and inventory velocity; the Starbucks Rewards offer dataset, X5 RetailHero and Hillstrom for offer and channel response; the Open Bandit Dataset for off-policy validation; Bitext and locally annotated comments for intent detection; and Febrl together with a synthetic Sri Lankan cross-channel identity corpus for record linkage. These sources are combined into a calibrated buyer simulator that provides ground-truth optimal actions for computing cumulative regret, and the end-to-end system is then validated on anonymised data from a live e-commerce site.
