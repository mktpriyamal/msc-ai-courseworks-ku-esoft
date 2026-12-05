---
title: "A Multi-Agent AI System for Omnichannel E-Commerce: Automating Social Media, Email and WhatsApp Campaigns with Customer Matching, Behaviour-Based Recommendations and Contextual Bandits"
subtitle: "Individual Project Definition and Research Proposal"
author: "Thisara Priyamal"
date: "December 2026"
---

| | |
|---|---|
| **Project title** | A Multi-Agent AI System for Omnichannel E-Commerce: Automating Social Media, Email and WhatsApp Campaigns with Customer Matching, Behaviour-Based Recommendations and Contextual Bandits |
| **Student** | Thisara Priyamal |
| **Student ID** | K2703519 |
| **Programme** | MSc in Artificial Intelligence, Kingston University (delivered at ESOFT Metro Campus) |
| **Module** | Individual Project: Project Definition and Research Proposal |
| **Supervisor** | Dr. Lochandaka Ranathunga |
| **Submission date** | *[insert]* |
| **Word count** | *[insert after final edit; target 3,000–4,000, excluding title page, contents and references]* |

**Table of Contents**

*[Insert an automatic table of contents in Word: References → Table of Contents.]*

---

# Abstract

For most micro, small, and medium-sized enterprises (MSMEs) in Sri Lanka, online selling does not happen on a standalone website; it happens across Facebook feeds, WhatsApp threads, and sporadic email follow-ups. Yet the day-to-day execution of this commerce remains stubbornly manual. Sellers routinely copy and paste replies to "price?" comments, lose track of buyers when conversations shift from public posts to private messaging, and offer arbitrary discounts with little awareness of unit margins or Cash-on-Delivery (COD) return risks. While off-the-shelf AI tools exist for copywriting, basic FAQ bots, or dynamic pricing, they operate in silos without a shared memory of the customer. Worse, standard large language model (LLM) chatbots introduce commercial liabilities by inventing prices, promising out-of-stock items, or breaching minimum profit thresholds.

This research proposes the design, implementation, and empirical evaluation of a constraint-aware multi-agent AI system that coordinates the end-to-end social-commerce funnel across Facebook, WhatsApp, and email. Built on a stateful orchestration graph, the architecture comprises five specialised agents:

1. A **Campaign Agent** that generates inventory-aware promotional content embedded with traceable reference tokens.
2. A **Lead and Identity Agent** that classifies multilingual purchase intent and unifies cross-channel customer profiles using deterministic token matching alongside a probabilistic Fellegi–Sunter fallback.
3. A **Recommendation Agent** that retrieves behaviourally similar buyers via vector similarity search in PostgreSQL (`pgvector`).
4. An **Offer Agent** that personalises incentives using contextual bandits (LinUCB and Linear Thompson Sampling) restricted to margin- and stock-compliant offers and trained on a delivery-risk-adjusted profit reward.
5. A **Guardrail Agent** that deterministically validates every outbound message against real-time stock, factual accuracy, and margin floors, while dynamically unlocking controlled clearance bands for slow-moving inventory.

The system will first be evaluated within a parametric buyer simulator calibrated on public retail and campaign datasets, and subsequently validated through a two-week live deployment on a Sri Lankan lifestyle e-commerce platform, beginning in a human-approved Shadow Mode. Performance will be benchmarked against a rule-based chatbot and an unconstrained LLM baseline across identity-matching F1, NDCG@10, cumulative regret, conversion rate, net profit, and margin-violation rate.

---

# 1. Introduction and Background

## 1.1 Motivation and Context

Across emerging digital economies, social commerce—the practice of discovering, negotiating, and purchasing goods directly within social media and messaging ecosystems—has become the primary commercial infrastructure for smaller businesses. In Sri Lanka, where DataReportal (2026) estimates 9.93 million social media user identities (representing 42.5% of the total population), platforms such as Facebook and WhatsApp effectively function as the nation's digital high street. Empirical evidence underscores this reliance: a survey of 1,026 Sri Lankan MSMEs found that 83% of online MSMEs said Facebook apps helped them adapt during COVID-19, while 30% of respondents used WhatsApp to market to customers (DAI, 2022). Similarly, a World Bank (2021) scoping study highlighted that social-commerce enterprises in the country are disproportionately youth- and female-led, and that temporary platform disruptions caused immediate revenue drops of roughly 40%. Local payment habits further reinforce this conversational model, with 52% of Sri Lankan online shoppers still favouring Cash on Delivery (COD) over prepaid digital gateways (Daily Mirror, 2025).

Consequently, the typical Sri Lankan online purchasing journey follows an informal, conversational path: a buyer spots an item on a Facebook post, leaves a public comment asking *"price?"* or *"details?"*, transitions to a private WhatsApp chat to negotiate options and delivery fees, and finally places a COD order. Despite its ubiquity, almost every link in this chain is still managed manually by business owners or small customer-service teams.

## 1.2 Research Problem

Relying on manual coordination across disconnected social platforms creates five compounding operational failures that restrict MSME scalability:

First, high-intent leads routinely slip through the cracks. When promotional posts generate bursts of public comments, delayed manual replies cause prospective buyers to lose interest or purchase from faster competitors. Second, the customer journey fragments across channels. When a buyer who commented on a Facebook post initiates a WhatsApp conversation or replies to an email campaign, existing tools cannot reliably link those touchpoints, forcing staff to ask repetitive questions and forfeiting valuable behavioural context. Third, current software tools operate in isolation; social media schedulers, email marketing platforms, and basic auto-responders do not share a unified customer state.

Fourth, promotional discounting is driven by intuition rather than empirical learning. Sellers distribute flat discounts without knowing which incentive actually motivates a specific customer segment, and without accounting for the high incidence of COD order cancellations and returns that erode net margins. Finally, simply replacing human agents with off-the-shelf LLM chatbots introduces severe commercial risks. Generative models are prone to hallucinating product specifications, quoting outdated prices, or agreeing to unauthorised discounts. The legal consequences of such failures were starkly illustrated in *Moffatt v. Air Canada* (2024), where a tribunal held the company financially liable for a refund policy fabricated by its customer-support chatbot. Furthermore, Sri Lankan buyers frequently communicate using code-mixed Sinhala–English ("Singlish"), voice notes, and product screenshots—inputs that conventional rule-based bots struggle to interpret. This project handles English, Sinhala and Singlish text; Tamil, screenshots and (except as an optional extension) voice notes are out of scope.

While prior studies have examined LLM copywriting, conversational recommendation, record linkage, and bandit-based pricing in isolation, **to the author's knowledge, no reviewed study integrates cross-channel identity resolution with constraint-verified offer learning in an informal social-commerce setting** (Section 3.7).

## 1.3 Stakeholders and Benefits

| Stakeholder | Expected Benefit |
| :--- | :--- |
| **MSME Sellers & Owners** | Reduced manual workload, faster response times to high-intent leads, improved conversion rates, and strict protection of unit profit margins. |
| **Sales & Support Staff** | A unified view of customer history across platforms alongside pre-verified, context-aware message drafts. |
| **End Consumers** | Immediate, accurate responses to product queries, relevant product suggestions, and seamless transitions between Facebook, WhatsApp, and email. |
| **AI & E-Commerce Researchers** | A reproducible architectural blueprint and evaluation benchmark for combining probabilistic ML models with deterministic business guardrails. |
| **Regulators & Society** | A practical implementation demonstrating compliance with Sri Lanka's Personal Data Protection Act (PDPA) and safe, transparent consumer AI. |

## 1.4 Research Questions

To address the gaps identified above, this study investigates six research questions:

* **RQ1:** To what extent can a hybrid matching pipeline—combining deterministic campaign tokens with probabilistic Fellegi–Sunter linkage—accurately resolve customer identities across Facebook, WhatsApp, and email with a median matching time below one second?
* **RQ2:** Does collaborative user-embedding retrieval via `pgvector` outperform popularity and item-similarity baselines in conversational product recommendation?
* **RQ3:** Can contextual bandit algorithms (LinUCB and Linear Thompson Sampling), trained on a delivery-risk-adjusted profit reward, reduce cumulative regret and increase net profit compared to static discounting policies?
* **RQ4:** How effectively do deterministic guardrails—pre-selection action masking and post-generation message checking—reduce margin, inventory, and factual violations, and what trade-offs do they introduce in terms of false-positive blocks and response latency?
* **RQ5:** Does the integrated multi-agent architecture improve conversion rate and net profit over both rule-based and unconstrained LLM chatbot baselines?
* **RQ6:** Can the Campaign Agent generate factually correct, stock-aware promotions for slow-moving items, and what click-through rate do their reference tokens achieve in the pilot?

---

# 2. Aims and Objectives

**Project Aim:** To design, implement, and evaluate a constraint-aware multi-agent AI system that automates omnichannel social-commerce campaigns and customer conversations, maintains a unified customer identity across platforms, and dynamically learns optimal promotional offers without breaching inventory or profit-margin boundaries.

| # | Specific Objective | Measurable Criterion | Achievable because | Relevant to | Time-bound | Primary Deliverable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **O1** | Conduct a critical literature review across LLM multi-agent systems, record linkage, conversational recommendation, contextual bandits, and AI guardrails. | Synthesis of $\ge 40$ predominantly peer-reviewed sources culminating in a formal research gap matrix. | Reading began in November 2026 | All RQs | 03 Jan 2027 | Literature Review Chapter |
| **O2** | Construct the data processing pipeline and calibrate a parametric buyer simulator using Online Retail II, Starbucks, and X5 RetailHero datasets. | Simulated offer-completion rates fall within $\pm 5$ percentage points of empirical dataset benchmarks. | Datasets are public | RQ2–RQ5 | 24 Jan 2027 | Cleaned Datasets, Simulator Module & Calibration Report |
| **O3** | Develop and evaluate the Campaign Agent and the Lead & Identity Agent. | Intent macro-F1 $\ge 0.80$ on a held-out set of 300 local comments; identity linkage F1 $\ge 0.90$ on 2,000 synthetic cross-channel profiles, with median matching time $< 1\text{ s}$; $\ge 95\%$ of 100 generated campaigns correct on price, stock and product facts. | Uses existing models and synthetic data | RQ1, RQ6 | 07 Feb 2027 | Agents 1 & 2 + Component Evaluation Report |
| **O4** | Implement the Recommendation Agent (`pgvector`) and Offer Agent (LinUCB & Thompson Sampling). | NDCG@10 surpasses the popularity and item-similarity baselines; cumulative regret is lower than fixed-discount and $\epsilon$-greedy baselines across 10 seeds. | Established algorithms and libraries | RQ2, RQ3 | 07 Mar 2027 | Agents 3 & 4 + Regret & Ranking Benchmarks |
| **O5** | Build the deterministic Guardrail Agent and integrate all five agents within a stateful LangGraph workflow. | 0% margin or stock violations on a $\ge 200$-case adversarial red-team test set; false-block rate $\le 5\%$; median added latency $< 2.0\text{ s}$. | Rules need no training | RQ4 | 21 Mar 2027 | Agent 5 + Integrated End-to-End Pipeline |
| **O6** | Evaluate the complete system against two baselines in simulation and conduct a live two-week pilot on a Sri Lankan e-commerce store. | Test whether conversion and net profit differ from both baselines (paired Wilcoxon, $\alpha = 0.05$) and report effect sizes; complete the pilot if approved, entering Week 2 Auto-Reply only if the Shadow Mode gate (Section 5.1) is met. | Simulation does not depend on pilot approval | RQ5, RQ6 | 18 Apr 2027 | Experimental Evaluation & Pilot Chapter |
| **O7** | Finalise and submit the MSc dissertation alongside a documented, reproducible code repository. | Final dissertation submitted on schedule with complete Dockerised deployment scripts. | Writing starts 1 March | Project aim | 30 Apr 2027 | Final Dissertation & Source Repository |

*Note: Numerical benchmarks serve as initial engineering targets to be agreed with the project supervisor and will be calibrated following the completion of O2. Beyond the primary system, four enabling deliverables will be produced: a synthetic Sri Lankan cross-channel identity dataset, a locally annotated Singlish purchase-intent corpus, an adversarial guardrail test suite, and mock channel API adapters.*

---

# 3. Literature Review

## 3.1 Omnichannel Retailing and Informal Social Commerce

Verhoef, Kannan and Inman (2015) conceptualise omnichannel retailing as the synergetic management of customer touchpoints so that the holistic experience and cross-channel performance are optimised. Neslin (2022) extends this perspective through the *omnichannel continuum*, arguing that channel integration operates by degrees rather than as a binary state. However, foundational omnichannel frameworks overwhelmingly assume a retailer operating proprietary web and physical storefronts backed by unified enterprise resource planning (ERP) systems.

In emerging markets like Sri Lanka, the structural reality is inverted: small businesses operate atop third-party platforms (Meta's Facebook and WhatsApp) where customer identifiers are platform-scoped and deliberately siloed. Local studies describe how Sri Lankan MSMEs use these platforms (DAI, 2022) and which technological, environmental and entrepreneurial factors drive social-commerce adoption (Rasaputhra *et al.*, 2024), but they do not propose a system architecture. Addressing omnichannel friction in social commerce therefore requires treating cross-platform state synchronisation as a core machine learning and systems engineering challenge.

## 3.2 LLM-Based Multi-Agent Architectures

Autonomous LLM agents combine language reasoning with external tool invocation. The ReAct framework (Yao *et al.*, 2023) established the standard paradigm of interleaving reasoning traces with environment actions. Recent surveys taxonomise multi-agent systems according to role specialisation, communication topologies, and shared memory mechanisms (Tran *et al.*, 2025; Yan *et al.*, 2025; Aratchige and Ilmini, 2025). Despite rapid architectural progress, most evaluations remain confined to software engineering benchmarks or synthetic social simulations rather than revenue-generating commercial workflows.

Within e-commerce, CRMAgent (Quan, Li and Chen, 2025) demonstrates that decomposing marketing copywriting across four specialised LLM agents improves template quality over single-prompt baselines. Yet CRMAgent stops at static template generation; it neither resolves customer identities across channels, personalises financial incentives, nor verifies commercial facts against live inventory. Building on its role-decomposition principle, this project extends multi-agent coordination across the entire sales funnel while deliberately pairing LLM reasoning with deterministic algorithmic modules (record linkage, vector retrieval, contextual bandits, and rule engines) to ensure auditability.

## 3.3 Purchase-Intent Detection and Cross-Channel Identity Resolution

Detecting commercial intent in social media comments differs markedly from standard sentiment analysis; a user complaining about shipping fees or price often exhibits strong underlying purchase intent (Sharma and Shafiq, 2022). Although fine-tuned transformer classifiers outperform classical bag-of-words baselines, existing benchmarks focus almost exclusively on formal English text, leaving code-mixed Sinhala–English ("Singlish") social interactions severely under-explored.

Unifying a buyer's social comment with their subsequent WhatsApp thread constitutes an entity-resolution problem. Fellegi and Sunter (1969) formalised probabilistic record linkage as a likelihood-ratio decision model classifying record pairs into matches, non-matches, and uncertain pairs requiring clerical review. As detailed by Christen (2012), practical pipelines rely on field standardisation, blocking, similarity comparison, and expectation–maximisation (EM) weight estimation—an approach modernised in the Splink framework (Ministry of Justice, 2024). While neural matchers such as Ditto (Li *et al.*, 2020) and LLM-based entity matchers (Peeters, Steiner and Bizer, 2025) achieve impressive accuracy, their computational overhead and opacity make them poorly suited for sub-second conversational routing. Moreover, traditional record linkage operates in offline batches. This research adapts Fellegi–Sunter linkage for **real-time conversational resolution**, using deterministic campaign tokens where available and resolving uncertain probabilistic matches interactively via a polite confirmation prompt in chat.

## 3.4 Embedding-Based Conversational Recommendation

Jannach *et al.* (2021) define conversational recommender systems (CRS) as interactive architectures that elicit preferences and guide item selection through multi-turn dialogue. Efficient dense embeddings such as Sentence-BERT (Reimers and Gurevych, 2019), paired with database extensions like `pgvector`, now allow semantic nearest-neighbour retrieval directly within transactional databases. Recent LLM-centric recommenders—including InteRecAgent (Huang *et al.*, 2023b), RecMind (Wang *et al.*, 2023), and the strategic sales agent proposed by Kim *et al.* (2025)—position the LLM as an orchestrator that queries underlying retrieval tools and frames persuasive responses.

A critical limitation across these systems is their separation from unit economics: they determine *which item* to suggest, but ignore *which discount* is required to close the sale, whether stock is depleted, or how to handle cold-start users gracefully. This project bridges that divide by feeding user-similarity candidates retrieved via `pgvector` (with category-popularity fallbacks for cold-start buyers) directly into a profit-aware incentive optimiser.

## 3.5 Contextual Bandits for Constrained Offer Allocation

Contextual bandits balance exploration and exploitation by selecting actions based on observed user and context features while learning solely from the reward of the chosen arm (Lattimore and Szepesvári, 2020). LinUCB (Li *et al.*, 2010) achieved substantial click-through gains in news recommendation by adding upper-confidence bounds to ridge regression, while Linear Thompson Sampling (Agrawal and Goyal, 2013; Russo *et al.*, 2018) offers strong empirical performance and natural resilience to delayed feedback—an essential property when WhatsApp negotiations convert hours after an offer is sent.

In retail pricing, Zhang *et al.* (2024) demonstrated at ASOS that embedding Thompson Sampling within an integer programme for personalised discount allocation increased basket values under global budget constraints. While theoretical formulations such as conservative bandits (Kazerouni *et al.*, 2017) and bandits with knapsacks (Badanidiyuru, Kleinberg and Slivkins, 2013) offer probabilistic safety guarantees, they remain complex to tune and permit occasional single-transaction margin breaches. For MSMEs, every individual order must respect a strict profit floor. Consequently, this architecture applies the margin and stock rules at two points—an action mask that removes non-compliant offers before bandit selection, and the Guardrail Agent’s check of every drafted message before dispatch—and trains the bandit on a delivery-risk-adjusted profit reward, validated off-policy using the Open Bandit Pipeline (Saito *et al.*, 2021).

## 3.6 LLM Guardrails and Commercial Factuality

Hallucination remains an intrinsic vulnerability of autoregressive language models (Huang *et al.*, 2023a). Even when grounded via Retrieval-Augmented Generation (Lewis *et al.*, 2020), LLMs can misinterpret numerical constraints or invent promotional terms. Programmable frameworks such as NeMo Guardrails (Rebedea *et al.*, 2023) and broader safeguard taxonomies (Dong *et al.*, 2024) focus predominantly on topical safety, toxicity filtering, and prompt-injection defence. Formal verification of commercial invariants—ensuring quoted prices match the database, stock levels are positive, and offered discounts preserve unit margin—remains largely neglected despite real-world legal precedents (*Moffatt v. Air Canada*, 2024). This work addresses that gap by extracting structured claims from every draft response and validating them deterministically against live database state prior to dispatch.

## 3.7 Synthesis and Research Gap

| Study / Framework | Campaign Generation | Real-Time Identity Linkage | Conversational Recommendation | Learned Offer Optimisation | Deterministic Business Guardrails | Multi-Channel Social Commerce |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Quan, Li & Chen (2025) | ✓ | – | – | – | Partial | Partial |
| Huang *et al.* (2023b); Wang *et al.* (2023) | – | – | ✓ | – | – | Chat only |
| Kim *et al.* (2025) | – | – | ✓ | Persuasion only | – | Chat only |
| Zhang *et al.* (2024) | – | – | – | ✓ | Global budget | – |
| Fellegi & Sunter (1969); Li *et al.* (2020) | – | Batch only | – | – | – | – |
| Rebedea *et al.* (2023) | – | – | – | – | Safety/toxicity | – |
| **Proposed System** | **✓** | **✓** | **✓** | **✓** | **✓ (Margin, stock, facts)** | **✓** |

As summarised above, existing literature provides mature solutions for individual sub-problems but lacks an integrated, end-to-end architecture tailored to emerging-market social commerce. This research fills that void by uniting cross-channel identity resolution, semantic recommendation, and margin-constrained bandit offer learning behind deterministic commercial guardrails.

---

# 4. Technologies and Resources

## 4.1 Technology Stack and Architectural Justification

| Architectural Layer | Selected Technology | Engineering Justification | Alternatives Evaluated & Rejected |
| :--- | :--- | :--- | :--- |
| **Agent Orchestration** | **LangGraph** (Python) | Enforces a directed state graph guaranteeing that the Guardrail Agent inspects every draft before dispatch; natively supports cyclic self-correction loops, per-customer checkpointing, and human handoffs. | *AutoGen* (conversational routing makes strict execution order harder to guarantee); *CrewAI* (insufficient low-level state control). |
| **Language Models** | **Claude API** + Local Classifier | A hosted model avoids the need for a large local GPU; its Singlish quality will be checked on 50 sample messages before use. A local classifier eliminates API latency and cost for high-volume comment triage. | *GPT API* (comparable; kept as fallback if the Singlish check fails); *Fully local LLMs* (expected weaker Sinhala/Singlish generation quality on consumer hardware). |
| **Intent Classification** | Fine-tuned **XLM-RoBERTa** / Multilingual MiniLM | Compact multilingual encoder capable of sub-50ms inference on code-mixed Sinhala–English text. | *Zero-shot LLM prompts* (used strictly as a baseline and for weak-supervision data labelling). |
| **Identity Resolution** | Custom Fellegi–Sunter + **Splink** | Unsupervised EM parameter estimation without labelled pairs, producing transparent match weights essential for PDPA auditability. | *Ditto / LLM matchers* (higher latency and black-box scoring; noted for future extension). |
| **Operational & Vector DB** | **PostgreSQL 16 + `pgvector`** (HNSW index) | Consolidates transactional inventory, customer graphs, and dense embeddings in a single ACID-compliant store; HNSW provides high recall under continuous updates. | *Pinecone / Milvus* (unnecessary operational overhead); *IVFFlat* (degrades recall as new customers are inserted). |
| **Dense Embeddings** | `sentence-transformers` (Multilingual) | Fast, zero-marginal-cost generation of cosine-comparable customer behaviour and product embeddings. | *Proprietary embedding APIs* (recurring token costs and external network latency). |
| **Contextual Bandit** | Custom **NumPy** (LinUCB & Linear TS) + Open Bandit Pipeline | Full mathematical transparency for pre-selection action masking, custom risk-weighted reward updates, and off-policy evaluation. | *Vowpal Wabbit* (less transparent for custom per-arm dynamic margin masking). |
| **Channel Connectors** | Official Meta Graph API, WhatsApp Business Cloud API, SMTP | Complies strictly with platform terms of service and supports structured webhook payloads and deep-link attribution tokens. | *Unofficial WhatsApp web-scraping libraries* (rejected due to account-ban risks and policy violations). |
| **Backend & Admin UI** | **FastAPI** + **Streamlit** | Asynchronous Python API server paired with a rapid operator dashboard for Shadow Mode approvals, human handoffs, and live margin monitoring. | *Django / React* (excessive frontend boilerplate for an MSc research prototype). |

## 4.2 Multi-Source Data Strategy

Because no single public dataset captures cross-channel social conversations alongside unit costs and COD delivery outcomes, this project adopts a calibrated composite data strategy:

* **UCI Online Retail II** (~1.07M transactions, CC BY 4.0): Used to construct user-item interaction histories for `pgvector` embeddings and to compute SKU sales velocity for identifying slow-moving inventory.
* **Starbucks Rewards Offer Dataset**: Provides multi-channel promotional exposure (BOGO, percentage discounts, informational messages) and redemption outcomes to calibrate customer offer-sensitivity parameters in the simulator.
* **X5 RetailHero & Hillstrom Email Datasets**: Provide empirical response uplifts across SMS/messaging and email channels to calibrate channel-transition probabilities.
* **Open Bandit Dataset** (ZOZOTOWN, CC BY 4.0): Serves as an external real-world logged benchmark for off-policy evaluation (Inverse Propensity Scoring and Doubly Robust estimators) of the contextual bandit algorithms.
* **Bitext Customer Support & Singlish Corpora**: Combined with 500–1,000 locally annotated Sri Lankan social-commerce comments to train and validate the multilingual intent classifier.
* **Febrl & Synthetic Sri Lankan Identity Corpus**: Benchmark linkage datasets supplemented by 2,000 synthetically generated cross-channel customer profiles incorporating realistic Sri Lankan naming variations, phone formats, and noisy handles.
* **COD Delivery Outcomes**: None of the public datasets above records COD returns. The simulator will initially treat the COD return rate as an explicit assumption. Anonymised order-outcome history will be requested from the partner store and, if ethics approval is received, used to recalibrate it; otherwise, the assumed rate will be varied across low, medium and high scenarios in a sensitivity analysis.
* **Partner Live E-Commerce Store**: Product catalogue, unit margins, and pseudonymised live channel traffic from a Sri Lankan lifestyle retail partner for the two-week operational validation pilot.

## 4.3 Infrastructure and Resource Requirements

Development and experimentation will be conducted on a workstation equipped with 16 GB RAM, supplemented by cloud GPU instances for transformer fine-tuning and an estimated USD 50–100 budget for frontier LLM API calls. Live integration requires a verified Meta Developer Business account, a WhatsApp Business Cloud test number, formal access to the partner e-commerce store's staging and production webhooks, and bi-weekly academic supervision.

---

# 5. Method and Workplan

## 5.1 Research Methodology and System Architecture

This study adopts a **Design Science Research (DSR)** methodology, progressing iteratively through problem formulation, architectural design, artefact construction, simulation testing, and live field evaluation. Engineering follows two-week agile sprints, building agents sequentially from upstream ingestion to downstream dispatch so that an end-to-end testable skeleton is operational early in the lifecycle.

```mermaid
flowchart LR
    A[1. Campaign Agent<br/>Inventory-aware posts + ref tokens] --> B[2. Lead & Identity Agent<br/>Intent triage + Fellegi-Sunter]
    B --> C[3. Recommendation Agent<br/>pgvector kNN + cold-start fallback]
    C --> M[Action mask<br/>Removes offers breaking margin or stock rules]
    M --> D[4. Offer Agent<br/>LinUCB / TS + LLM response draft]
    D --> E[5. Guardrail Agent<br/>Message check: Margin · Stock · Fact verification]
    E -->|Pass| F((Customer<br/>FB · WhatsApp · Email))
    E -->|Fail / Rewrite| D
    F -->|Order / COD Outcome| D
```

*Figure 1: Stateful multi-agent pipeline orchestrated via LangGraph.*

To ensure robustness under real-world Sri Lankan e-commerce conditions, four targeted architectural mechanisms are incorporated:

1. **Cold-Start Handling:** When a first-time buyer lacks historical purchase embeddings, the Recommendation Agent defaults to category-level popularity ranking, while the Offer Agent applies constrained uniform exploration across permitted discount arms.
2. **COD Delivery-Risk-Adjusted Reward:** Because high discounts can attract impulsive COD orders with elevated return rates, the Offer Agent learns from the final outcome of each offer:
   $$R_t = \begin{cases} P_{\text{sell}} - C_{\text{unit}} - D_t - F_t & \text{if delivered and accepted} \\ -(F_{\text{out}} + F_{\text{ret}}) & \text{if returned} \\ 0 & \text{if no order is placed} \end{cases}$$
   where $P_{\text{sell}}$ is the retail price, $C_{\text{unit}}$ is unit cost, $D_t$ is the chosen discount, $F_t$ is the delivery cost borne by the seller (zero when the buyer pays), and $F_{\text{out}}$ and $F_{\text{ret}}$ are the outbound and return delivery costs. While a placed order is pending, a provisional expected reward is used, with $\hat{P}_t = \hat{P}(\text{delivery\_success} \mid x_t)$ estimated from channel and customer context features $x_t$:
   $$\hat{R}_t = \hat{P}_t\,(P_{\text{sell}} - C_{\text{unit}} - D_t - F_t) - (1-\hat{P}_t)(F_{\text{out}} + F_{\text{ret}})$$
   This estimate is replaced by $R_t$ once the delivery outcome is known.
3. **Dynamic Clearance Guardrails:** Rather than enforcing a static discount cap across all products, the Guardrail Agent queries 30-day sales velocity from PostgreSQL. For SKUs flagged as slow-moving inventory, the guardrail dynamically unlocks a secondary, pre-approved clearance discount band while still prohibiting negative-margin sales.
4. **Human-in-the-Loop (HITL) Escalation:** LangGraph automatically suspends automated replies and alerts a human operator via the Streamlit dashboard if the intent classifier assigns its complaint/frustration label, a bulk/custom order is requested, or a draft fails Guardrail verification across three consecutive regeneration loops.

*(Note: Should core milestones conclude ahead of schedule following M5, an optional multimodal extension integrating Whisper speech-to-text will be explored to transcribe Sinhala WhatsApp voice notes).*

### Evaluation Framework

The system will be evaluated across three complementary stages:

* **Stage 1 — Component-Level Benchmarking:** Each module is isolated and tested against domain-specific metrics: factual and stock accuracy for campaign content (with token click-through rate in the pilot); macro-F1 for intent detection (including the complaint/frustration label); precision, recall, and pairwise F1 plus median matching time for cross-channel identity resolution; Hit@10 and leave-last-out NDCG@10 for `pgvector` recommendations against popularity and item-similarity baselines; cumulative regret and net profit for the contextual bandits; and violation rate, false-block rate, and added latency for the Guardrail Agent.
* **Stage 2 — Calibrated Simulation Study:** A parametric buyer simulator modelling $P(\text{purchase} \mid \text{user}, \text{item}, \text{offer}, \text{channel})$ and COD return probability (estimated from partner order history, or set by the assumed scenarios in Section 4.2) will be used to run controlled experiments over 10 random seeds. The full multi-agent pipeline will be compared against two baselines—**(B1) a rule-based chatbot with a static 10% discount** and **(B2) an unconstrained single-LLM chatbot**—as well as systematic ablation variants removing individual agents. Statistical significance will be assessed using paired Wilcoxon signed-rank tests ($\alpha = 0.05$).
* **Stage 3 — Two-Week Live Store Validation:** To validate practical viability without exposing the partner merchant to unverified automation, Week 1 will operate in **Shadow Mode**, wherein the system generates complete, guardrail-verified responses inside the Streamlit dashboard for one-click seller approval or editing. If sellers approve at least 90% of drafts without edits and no margin or stock violation occurs, Week 2 will move to live automated replies across opted-in channels (using an A/B split if traffic permits, or a controlled pre/post comparison), measuring response latency, conversion rate, realised margin, and guardrail interventions. Otherwise, Shadow Mode continues.

## 5.2 Work Plan and Milestones

```mermaid
gantt
    title MSc Project Schedule (December 2026 – April 2027)
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Foundation
    Literature review & gap analysis      :p1, 2026-12-07, 2027-01-03
    Ethics application & partner setup    :p1b, 2026-12-07, 2027-01-03
    Ethics approval target (gate for pilot) :milestone, mE, 2027-02-28, 0d
    section Data & Simulation
    Data pipeline & buyer simulator       :p2, 2026-12-21, 2027-01-24
    section Agent Engineering
    Agents 1-2 (Campaign & Identity)      :p3, 2027-01-04, 2027-02-07
    Agents 3-4 (Recommender & Bandit)     :p4, 2027-01-25, 2027-03-07
    Agent 5 & LangGraph integration       :p5, 2027-02-22, 2027-03-21
    section Evaluation & Thesis
    Simulation & ablation experiments     :p6, 2027-03-08, 2027-04-04
    Live pilot (Shadow + Auto modes)      :p7, 2027-04-05, 2027-04-18
    Dissertation writing & revision       :p8, 2027-03-01, 2027-04-25
    Final Submission                      :milestone, m7, 2027-04-30, 0d
```

*Figure 2: Project Gantt chart (to be rendered as a high-resolution figure in the final Word submission).*

| Milestone | Target Date | Key Deliverable |
| :--- | :--- | :--- |
| **M1** | 03 Jan 2027 | Completed Literature Review chapter; university ethics application submitted. |
| **M2** | 24 Jan 2027 | Multi-source data pipelines built; parametric buyer simulator calibrated. |
| **M3** | 07 Feb 2027 | Campaign Agent and Lead & Identity Agent implemented and benchmarked. |
| **ME** | 28 Feb 2027 | Target date for ethics approval; approval must be received before the live pilot starts on 5 Apr. |
| **M4** | 07 Mar 2027 | Recommendation Agent (`pgvector`) and Contextual Bandit Offer Agent evaluated. |
| **M5** | 21 Mar 2027 | Deterministic Guardrail Agent integrated; full LangGraph pipeline red-teamed. |
| **M6** | 18 Apr 2027 | Simulation experiments completed (by 4 Apr); two-week live store pilot completed (5–18 Apr). |
| **M7** | 30 Apr 2027 | Final dissertation and reproducible Docker repository submitted. |

## 5.3 Risk Management and Contingencies

| Identified Risk | Likelihood | Impact | Mitigation & Contingency Plan |
| :--- | :---: | :---: | :--- |
| **Meta / WhatsApp API approval delays** | High | Medium | Submit business verification in Week 1; develop mock webhook adapters for offline testing; fall back to sandbox test numbers and an email-only live pilot if production approval is delayed. |
| **Ethics approval delayed** | Medium | High | Submit the application by 3 January and follow up before the 28 February target; if approval has not been received by 4 April, omit the live pilot and report the simulation study only. |
| **Insufficient live store traffic** | Medium | Medium | Design the calibrated simulator as the primary statistical benchmark; treat the live pilot strictly as operational validation and report sample-size constraints transparently. |
| **Low intent accuracy on Singlish comments** | Medium | Medium | Apply LLM-assisted weak supervision and back-translation augmentation; retain a prompted frontier LLM classifier as an automated fallback for low-confidence predictions. |
| **LLM API cost overruns or latency spikes** | Medium | Low | Enforce hard API spend caps, cache frequent product queries, and offload high-frequency triage to the local multilingual transformer. |
| **Scope creep across five agents** | Medium | High | Enforce strict sequential build order (Agents 1 → 5) to guarantee a working MVP by M5; defer non-essential extensions (Ditto matcher, Whisper voice transcription) until core milestones pass. |
| **Sim-to-real transfer bias** | Medium | High | Calibrate simulator parameters across multiple independent datasets, conduct sensitivity analyses, and cross-validate bandit policies on the real-world Open Bandit Dataset. |
| **Customer data privacy incident** | Low | High | Apply cryptographic hashing to identifiers, enforce strict high-precision linkage thresholds, encrypt databases at rest, and delete live pilot logs after the final dissertation result is confirmed. |
| **Personal illness or schedule disruption** | Low | Medium | Maintain bi-weekly supervisor checkpoints and finish dissertation writing by 25 April, leaving a five-day contingency buffer before the 30 April submission. |

---

# 6. Ethical, Legal, Data Protection and Safety Considerations

**Ethical Governance and Informed Consent:** Because the live validation phase interacts with real shoppers and processes personal contact metadata, formal ethical approval will be obtained from the Kingston University / ESOFT Research Ethics Committee prior to connecting any live store webhooks. The application will be submitted by 3 January 2027, with approval targeted for 28 February 2027; without approval, the live pilot will not proceed. Simulation experiments rely on public datasets, synthetically generated profiles and, only after ethics approval, anonymised partner order outcomes. During the live pilot, customers will be transparently informed at the start of automated interactions that they are conversing with an AI shopping assistant and will be offered an immediate command to transfer to a human representative.

**Compliance with Sri Lanka's Personal Data Protection Act (PDPA):** Sri Lanka's Personal Data Protection Act, No. 9 of 2022 (Parliament of Sri Lanka, 2022), as amended by Act No. 22 of 2025 (Parliament of Sri Lanka, 2025), brings its core controller and processor obligations into statutory force on **1 January 2027** (Government of Sri Lanka, 2026)—directly coinciding with the active engineering phase of this project. System architecture has therefore been designed around privacy-by-design principles: collection is restricted strictly to fields necessary for order fulfilment and identity linkage (data minimisation); promotional outreach is triggered solely for users who have actively initiated contact or opted in, accompanied by an immediate opt-out mechanism, even though the 1 January commencement order is not understood to cover Part IV on solicited messages; and unified customer records support data-subject rights to access, rectification, and erasure. Because probabilistic cross-channel linkage constitutes automated profiling, it will be explicitly disclosed in the partner merchant's privacy notice. Crucially, to prevent false-positive identity merges from leaking private conversation history across distinct individuals, the Fellegi–Sunter matcher will enforce a conservative high-precision threshold; ambiguous matches will never be merged silently, instead triggering a polite conversational confirmation prompt. All research logs will be pseudonymised via salted SHA-256 hashing and permanently deleted after the final dissertation result is confirmed.

**Platform Policies and Dataset Licensing:** All channel integrations will use official Meta Graph and WhatsApp Business Cloud APIs, adhering strictly to WhatsApp's 24-hour customer-service window and pre-approved template rules. Public datasets will be governed strictly by their respective licences (e.g., CC BY 4.0) with dataset versions and SHA checksums documented for reproducibility.

**Algorithmic Fairness and Commercial Safety:** Beyond preventing financial and legal liabilities from hallucinated pricing (*Moffatt v. Air Canada*, 2024), the system incorporates safeguards against manipulative or discriminatory pricing. Persuasive copy will be constrained to verified stock and genuine promotional tiers, prohibiting artificial scarcity tactics. Furthermore, sensitive demographic attributes (such as gender, ethnicity, or religion) will be strictly excluded from the contextual bandit's feature vector. Age, gender and income in the Starbucks data will not be bandit features; age and income will be used only to calibrate the simulator. Post-hoc audits will compare discounts across new and returning customers, channels and delivery districts. All work will adhere to the BCS Code of Conduct, and any generative AI tools used for editorial refinement during thesis preparation will be declared in accordance with university academic integrity guidelines.

---

# References

Agrawal, S. and Goyal, N. (2013) 'Thompson sampling for contextual bandits with linear payoffs', *Proceedings of the 30th International Conference on Machine Learning (ICML)*, PMLR 28(3), pp. 127–135.

Aratchige, R.M. and Ilmini, W.M.K.S. (2025) 'LLMs working in harmony: a survey on the technological aspects of building effective LLM-based multi agent systems', *arXiv preprint* arXiv:2504.01963.

Badanidiyuru, A., Kleinberg, R. and Slivkins, A. (2013) 'Bandits with knapsacks', *Proceedings of the 54th IEEE Symposium on Foundations of Computer Science (FOCS)*, pp. 207–216.

Christen, P. (2012) *Data matching: concepts and techniques for record linkage, entity resolution, and duplicate detection*. Berlin: Springer. doi:10.1007/978-3-642-31164-2.

DAI (2022) *Sri Lanka country brief: MSME digital adoption*. Available at: https://www.dai.com/uploads/sri-lanka-country-brief.pdf (Accessed: 30 November 2026).

Daily Mirror (2025) 'Sri Lankan online shoppers stick to cash on delivery amid digital payment hesitation', *Daily Mirror*, May. Available at: https://www.dailymirror.lk/breaking-news/Sri-Lankan-online-shoppers-stick-to-cash-on-delivery-amid-digital-payment-hesitation/108-307888 (Accessed: 30 November 2026).

DataReportal (2026) *Digital 2027: Sri Lanka*. Kepios. Available at: https://datareportal.com/reports/digital-2027-sri-lanka (Accessed: 30 November 2026).

Dong, Y. *et al.* (2024) 'Safeguarding large language models: a survey', *arXiv preprint* arXiv:2406.02622.

Fellegi, I.P. and Sunter, A.B. (1969) 'A theory for record linkage', *Journal of the American Statistical Association*, 64(328), pp. 1183–1210.

Government of Sri Lanka (2026) *Gazette Extraordinary No. 2498/16*, 22 July. Available at: https://documents.gov.lk/view/egz/2026/7/2498-16_E.pdf (Accessed: 30 November 2026).

Huang, L. *et al.* (2023a) 'A survey on hallucination in large language models: principles, taxonomy, challenges, and open questions', *arXiv preprint* arXiv:2311.05232.

Huang, X. *et al.* (2023b) 'Recommender AI agent: integrating large language models for interactive recommendations', *arXiv preprint* arXiv:2308.16505.

Jannach, D., Manzoor, A., Cai, W. and Chen, L. (2021) 'A survey on conversational recommender systems', *ACM Computing Surveys*, 54(5), Article 105.

Kazerouni, A., Ghavamzadeh, M., Abbasi-Yadkori, Y. and Van Roy, B. (2017) 'Conservative contextual linear bandits', *Advances in Neural Information Processing Systems 30 (NeurIPS)*.

Kim, T., Lee, J., Yoon, S., Kim, S. and Lee, D. (2025) 'Towards personalized conversational sales agents: contextual user profiling for strategic action', *arXiv preprint* arXiv:2504.08754.

Lattimore, T. and Szepesvári, C. (2020) *Bandit algorithms*. Cambridge: Cambridge University Press.

Lewis, P. *et al.* (2020) 'Retrieval-augmented generation for knowledge-intensive NLP tasks', *Advances in Neural Information Processing Systems 33 (NeurIPS)*, pp. 9459–9474.

Li, L., Chu, W., Langford, J. and Schapire, R.E. (2010) 'A contextual-bandit approach to personalized news article recommendation', *Proceedings of the 19th International Conference on World Wide Web (WWW)*, pp. 661–670. doi:10.1145/1772690.1772758.

Li, Y., Li, J., Suhara, Y., Doan, A. and Tan, W.-C. (2020) 'Deep entity matching with pre-trained language models', *Proceedings of the VLDB Endowment*, 14(1), pp. 50–60.

Ministry of Justice (2024) *Splink: fast, accurate and scalable probabilistic data linkage*. Available at: https://moj-analytical-services.github.io/splink (Accessed: 30 November 2026).

*Moffatt v. Air Canada* (2024) BCCRT 149. Civil Resolution Tribunal of British Columbia, 14 February.

Neslin, S.A. (2022) 'The omnichannel continuum: integrating online and offline channels along the customer journey', *Journal of Retailing*, 98(1), pp. 111–132.

Parliament of Sri Lanka (2022) *Personal Data Protection Act, No. 9 of 2022*. Colombo: Government Publications Bureau.

Parliament of Sri Lanka (2025) *Personal Data Protection (Amendment) Act, No. 22 of 2025*. Colombo: Government Publications Bureau.

Peeters, R., Steiner, A. and Bizer, C. (2025) 'Entity matching using large language models', *Proceedings of the 28th International Conference on Extending Database Technology (EDBT)*.

Quan, Y., Li, X. and Chen, Y. (2025) 'CRMAgent: a multi-agent LLM system for e-commerce CRM message template generation', *arXiv preprint* arXiv:2507.08325.

Rasaputhra, S., Peiris, V., Magallagoda, R., Panditasekara, C., Wisenthige, K. and Jayasuriya, N. (2024) 'Do technological, environmental and entrepreneurial factors affect social commerce adoption?', *Journal of Small Business and Enterprise Development*, 31(4), pp. 764–785. doi:10.1108/JSBED-09-2023-0420.

Rebedea, T., Dinu, R., Sreedhar, M., Parisien, C. and Cohen, J. (2023) 'NeMo Guardrails: a toolkit for controllable and safe LLM applications with programmable rails', *Proceedings of EMNLP 2023: System Demonstrations*, pp. 431–445.

Reimers, N. and Gurevych, I. (2019) 'Sentence-BERT: sentence embeddings using Siamese BERT-networks', *Proceedings of EMNLP-IJCNLP 2019*, pp. 3982–3992. doi:10.18653/v1/D19-1410.

Russo, D., Van Roy, B., Kazerouni, A., Osband, I. and Wen, Z. (2018) 'A tutorial on Thompson sampling', *Foundations and Trends in Machine Learning*, 11(1), pp. 1–96.

Saito, Y., Aihara, S., Matsutani, M. and Narita, Y. (2021) 'Open bandit dataset and pipeline: towards realistic and reproducible off-policy evaluation', *NeurIPS 2021 Datasets and Benchmarks Track*.

Sharma, A. and Shafiq, M.O. (2022) 'A comprehensive artificial intelligence based user intention assessment model from online reviews and social media', *Applied Artificial Intelligence*, 36(1), Article 2014193. doi:10.1080/08839514.2021.2014193.

Tran, K.-T. *et al.* (2025) 'Multi-agent collaboration mechanisms: a survey of LLMs', *arXiv preprint* arXiv:2501.06322.

Verhoef, P.C., Kannan, P.K. and Inman, J.J. (2015) 'From multi-channel retailing to omni-channel retailing: introduction to the special issue on multi-channel retailing', *Journal of Retailing*, 91(2), pp. 174–181.

Wang, Y. *et al.* (2023) 'RecMind: large language model powered agent for recommendation', *arXiv preprint* arXiv:2308.14296.

World Bank (2021) *Social media for business in Sri Lanka: scoping study*. Washington, DC: World Bank. Available at: https://thedocs.worldbank.org/en/doc/2f814a0237cf9df413e70fd0036dda12-0310012021/related/Updated-SM-for-Business-SL-Harini.pdf (Accessed: 30 November 2026).

Yan, B. *et al.* (2025) 'Beyond self-talk: a communication-centric survey of LLM-based multi-agent systems', *arXiv preprint* arXiv:2502.14321.

Yao, S. *et al.* (2023) 'ReAct: synergizing reasoning and acting in language models', *International Conference on Learning Representations (ICLR)*.

Zhang, J.S., Howson, B., Savva, P. and Loh, E. (2024) 'DISCO: an end-to-end bandit framework for personalised discount allocation', *Machine Learning and Knowledge Discovery in Databases (ECML PKDD 2024)*. Cham: Springer, pp. 33–49. doi:10.1007/978-3-031-70381-2_3.