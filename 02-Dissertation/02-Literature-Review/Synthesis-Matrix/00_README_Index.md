# Background Research: Index

**Topic:** A Multi-Agent AI System for Omnichannel E-Commerce: Automating Social Media, Email and WhatsApp Campaigns with Customer Matching, Behaviour-Based Recommendations and Contextual Bandits

**Collected:** 30 Nov 2026 (web search)

---

## How to use this folder

Each file covers one area of the literature review and maps to a part of the system (Agents 1 to 5) or to the evaluation. Every file has:

1. **Key ideas**: what you need to understand.
2. **Core sources**: papers, books and docs, with links.
3. **How it applies to this project**: where it fits in the design or the thesis.
4. **Gaps / notes for the literature review**.

> **Verification flags.** Sources marked **✅** were confirmed in this search session (title, authors and venue seen on arXiv, the publisher or an official page). Sources marked **⚠️ verify** come from well-known prior knowledge or secondary pages. Check them against the original before you cite them.

---

## Files

| # | File | Covers | System part |
|---|---|---|---|
| 01 | [01_Multi_Agent_LLM_Systems.md](01_Multi_Agent_LLM_Systems.md) | LLM agents, multi-agent surveys, frameworks (LangGraph / AutoGen / CrewAI) | Whole architecture |
| 02 | [02_Campaign_Generation_and_Marketing_LLMs.md](02_Campaign_Generation_and_Marketing_LLMs.md) | LLM marketing copy, CRM message generation, slow-stock promotion | Agent 1 |
| 03 | [03_Intent_Detection_and_Identity_Resolution.md](03_Intent_Detection_and_Identity_Resolution.md) | Purchase-intent classification, Fellegi–Sunter, Splink, Ditto, LLM entity matching | Agent 2 |
| 04 | [04_Embeddings_Vector_Search_Recommenders.md](04_Embeddings_Vector_Search_Recommenders.md) | Sentence-BERT, pgvector (HNSW / IVFFlat), CRS surveys, LLM recommender agents | Agent 3 |
| 05 | [05_Contextual_Bandits_Offer_Optimisation.md](05_Contextual_Bandits_Offer_Optimisation.md) | LinUCB, Thompson Sampling, regret, conservative / knapsack bandits, discount bandits | Agent 4 |
| 06 | [06_LLM_Guardrails_and_Hallucination.md](06_LLM_Guardrails_and_Hallucination.md) | NeMo Guardrails, hallucination surveys, RAG, Air Canada case | Agent 5 |
| 07 | [07_Datasets_Simulation_and_Evaluation.md](07_Datasets_Simulation_and_Evaluation.md) | Olist, RetailRocket, Online Retail II, Open Bandit Dataset, LLM user simulators, metrics | Evaluation |
| 08 | [08_Sri_Lanka_Context_and_Regulation.md](08_Sri_Lanka_Context_and_Regulation.md) | Sri Lankan social commerce, digital stats, COD, PDPA No. 9 of 2022 | Problem and ethics |
| 09 | [09_Channel_APIs_Meta_WhatsApp_Email.md](09_Channel_APIs_Meta_WhatsApp_Email.md) | Meta Graph API (comments, private replies), WhatsApp Cloud API pricing and templates | Implementation |
| 10 | [10_Omnichannel_Theory_and_Research_Gap.md](10_Omnichannel_Theory_and_Research_Gap.md) | Omnichannel retailing theory, gap analysis, positioning table | Introduction / Lit review |
| 11 | [11_Master_Reference_List.md](11_Master_Reference_List.md) | All references in one list (Harvard style) | Bibliography |
| 12 | [12_Dataset_Selection.md](12_Dataset_Selection.md) | **Which datasets to use**: recommended stack, mapping to agents, data to create yourself | Data / Methodology |
| 13 | [13_Dataset_Download_Sources.md](13_Dataset_Download_Sources.md) | Where to download each dataset: official, mirrors, Academic Torrents, Drive; download commands | Data |

---

## Suggested reading order (first two weeks)

1. Verhoef et al. (2015): omnichannel definition → file 10
2. Tran et al. (2025) multi-agent survey → file 01
3. Li et al. (2010) LinUCB + Russo et al. (2018) Thompson Sampling tutorial → file 05
4. Fellegi & Sunter (1969) + Splink docs → file 03
5. Jannach et al. (2021) CRS survey + InteRecAgent (2023) → file 04
6. Dong et al. (2024) safeguarding LLMs survey + NeMo Guardrails (2023) → file 06
7. CRMAgent (2025) + Dubé & Xu Wine Access experiments → file 02
8. DISCO (ASOS, 2024): the closest prior work to Agent 4 → file 05
9. Open Bandit Dataset (2021) + SimUSER / CSales simulators → file 07

## Still to collect (next steps)

- Full text of the Sri Lankan social-commerce papers (JSBED 2024, SLIIT 2023, Vidyodaya JM) via your university library.
- The exact PDPA sections on direct marketing (Act No. 9 of 2022, as amended by Act No. 22 of 2025) from dpa.gov.lk.
- Meta's WhatsApp Business Messaging Policy (opt-in rules). The search didn't return it, so read it directly on developers.facebook.com / business.whatsapp.com.
- Current DataReportal *Digital 2026: Sri Lanka* headline numbers (open the report page directly).
