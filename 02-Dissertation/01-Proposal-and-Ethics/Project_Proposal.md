---
title: "A Multi-Agent AI System for Omnichannel E-Commerce: Automating Social Media, Email and WhatsApp Campaigns with Customer Matching, Behaviour-Based Recommendations and Contextual Bandits"
subtitle: "Individual Project Definition and Research Proposal"
author: "Thisara Priyamal"
date: "December 2026"
---

# Title Page

| | |
|---|---|
| **Project title** | A Multi-Agent AI System for Omnichannel E-Commerce: Automating Social Media, Email and WhatsApp Campaigns with Customer Matching, Behaviour-Based Recommendations and Contextual Bandits |
| **Student** | Thisara Priyamal |
| **Student ID** | *[insert]* |
| **Programme** | MSc in Artificial Intelligence, Kingston University (delivered at ESOFT Metro Campus) |
| **Module** | Individual Project: Project Definition and Research Proposal |
| **Supervisor** | Dr. Lochandaka Ranathunga |
| **Submission date** | *[insert]* |
| **Word count** | *[insert after final edit; target 3,000–4,000, excluding title page, contents and references]* |

# Table of Contents

*[Insert an automatic table of contents in Word: References → Table of Contents.]*

---

# Abstract

Small and medium-sized sellers in Sri Lanka sell mainly through Facebook, WhatsApp and email. Campaign posting, replies to "price?" comments, hand-over to WhatsApp and follow-up emails are done by hand. As a result, leads are lost, customer context disappears when buyers switch channels, and discounts are given without evidence or regard for margin. Existing AI tools handle these tasks in isolation and do not share customer state. Large language model (LLM) chatbots also introduce new risks, such as invented prices or offers that break business rules.

This project will design, implement and evaluate a multi-agent AI system that automates the full social-commerce journey across Facebook, WhatsApp and email. Five cooperating agents are proposed:

1. A **Campaign Agent** that generates stock-aware campaigns with traceable reference tokens.
2. A **Lead and Identity Agent** that detects purchase intent and links customers across channels using deterministic tokens with a probabilistic Fellegi–Sunter fallback.
3. A **Recommendation Agent** that retrieves similar past buyers through vector search in PostgreSQL/pgvector.
4. An **Offer Agent** that selects incentives with a contextual bandit (LinUCB or Thompson Sampling) using a delivery-risk-adjusted profit reward.
5. A **Guardrail Agent** that blocks messages violating margin, stock or factual constraints, while dynamically unlocking controlled clearance bands for slow-moving stock.

The system will be evaluated in a buyer simulator calibrated from public datasets and validated on a live site, starting in human-approved Shadow Mode. It will be compared with a rule-based chatbot and a plain LLM chatbot using matching F1, NDCG@k, cumulative regret, conversion rate and margin-violation rate.

---

# 1. Introduction and Background

## 1.1 Motivation and context

Social commerce, meaning buying and selling directly through social media and messaging platforms, is the dominant online selling model for Sri Lankan micro, small and medium enterprises (MSMEs). DataReportal (2026) estimates 9.93 million social media user identities (42.5% of the population). A 2022 survey of 1,026 MSME owners found 83% of online MSMEs said Facebook apps helped them adapt during COVID-19, with WhatsApp widely used for marketing and supplier communication (DAI, 2022). A World Bank scoping study found these businesses are predominantly young and female-led, with social-media disruptions cutting sales by about 40% (World Bank, 2021). Payment behaviour reinforces the informal pattern: 52% of Sri Lankan online shoppers still prefer cash on delivery (Daily Mirror, 2025).

The typical journey is therefore *Facebook post → public comment ("price?") → move to WhatsApp → negotiation → cash-on-delivery order*, each step performed manually by the seller or a small team.

## 1.2 Research problem

This manual, fragmented process produces five problems:

1. **Lost and delayed leads.** Comments asking for price or availability go unanswered or are answered late.
2. **Broken customer journeys.** When a Facebook commenter reappears on WhatsApp or email, the business cannot reliably recognise them, so earlier interest and history are lost.
3. **Disconnected tools.** Post generators, email tools and rule-based chatbots do not share a customer profile.
4. **No learning.** Discounts are chosen by habit rather than from evidence about which offer converts which customer—and without accounting for Cash-on-Delivery (COD) cancellation or return risk.
5. **Risky automation.** LLM chatbots can hallucinate prices, offer out-of-stock goods or give away excessive discounts; in *Moffatt v. Air Canada* (2024) a tribunal held a company liable for its chatbot's misinformation. Sri Lankan buyers also frequently use Sinhala voice notes and product screenshots, which text-only bots cannot process.

Prior research addresses parts of this problem separately: LLM marketing-content generation, conversational recommendation, record linkage and bandit-based discount allocation. **No integrated system has been reported that links these capabilities across channels while enforcing business constraints, particularly for an informal social-commerce market such as Sri Lanka** (Section 3.7).

## 1.3 Stakeholders and benefits

| Stakeholder | Benefit |
|---|---|
| MSME sellers and owners | Less manual work, faster lead response, higher conversion, protected profit margins |
| Sales and customer-service staff | Context-aware drafts and customer history in one place |
| Customers | Faster, consistent answers; relevant recommendations; no repeated questions across channels |
| Researchers | An integrated, reproducible architecture and evaluation framework for constrained multi-agent commerce systems |
| Regulators and society | A worked example of privacy-aware (PDPA) and rule-bounded AI automation |

## 1.4 Research questions

- **RQ1:** How accurately can a hybrid deterministic and probabilistic matcher link customers across Facebook, WhatsApp and email in near real time?
- **RQ2:** Does similarity-based recommendation from past buyers outperform popularity and item-based baselines?
- **RQ3:** Does a contextual bandit reduce cumulative regret and improve conversion and profit compared with a fixed-discount policy under margin constraints?
- **RQ4:** How effectively do business-rule guardrails reduce margin, stock and factual violations, and at what cost in false blocks and latency?
- **RQ5:** Does the integrated multi-agent system outperform rule-based and plain-LLM chatbots on conversion and margin?

---

# 2. Aims and Objectives

**Aim:** To design, implement and evaluate a constraint-aware multi-agent AI system that automates omnichannel social-commerce campaigns and conversations, maintains a unified customer identity across channels, and learns which offers maximise conversion without breaching profit-margin and stock constraints.

| # | Objective (SMART) | Measure of success | Deadline | Deliverable |
|---|---|---|---|---|
| O1 | Critically review literature on multi-agent LLM systems, record linkage, conversational recommendation, contextual bandits and guardrails | At least 40 sources reviewed, mostly peer-reviewed; gap analysis completed | 3 Jan 2027 | Literature review chapter |
| O2 | Build the data pipeline and a buyer simulator calibrated on Online Retail II, the Starbucks offer dataset and X5 RetailHero | Simulated offer-completion rates within ±5 percentage points of the observed rates | 24 Jan 2027 | Cleaned datasets, simulator module, data report |
| O3 | Implement the Campaign Agent and the Lead and Identity Agent | Intent macro-F1 ≥ 0.80 on a held-out local comment set; identity-matching F1 ≥ 0.90 on a synthetic cross-channel set | 7 Feb 2027 | Agents 1–2 and evaluation report |
| O4 | Implement the Recommendation Agent (pgvector) and the Offer Agent (LinUCB / Thompson Sampling) | NDCG@10 higher than the popularity baseline; lower cumulative regret than fixed-discount and ε-greedy policies over 10 seeds | 7 Mar 2027 | Agents 3–4, regret and accuracy results |
| O5 | Implement the Guardrail Agent and integrate the full LangGraph pipeline | Zero margin or stock violations on a red-team set of ≥ 200 cases; false-block rate ≤ 5%; median added latency < 2 s | 21 Mar 2027 | Agent 5, integrated system |
| O6 | Evaluate the system against two baselines in simulation and on a live site | Statistically tested comparison (p < 0.05) of conversion, profit and violations; live pilot of at least 2 weeks (starting with Shadow Mode) | 11 Apr 2027 | Evaluation chapter |
| O7 | Complete and submit the dissertation and source code | Submission accepted, with a reproducible repository | 30 Apr 2027 | Dissertation, code, demo |

*Numerical targets are initial values to be agreed with the supervisor and will be reviewed after O2. Dates assume a project period from December 2026 to April 2027.*

*Achievability and relevance:* O1–O2 depend only on public datasets and standard libraries; O3–O5 use mock channel adapters, so development is independent of API approvals and follows a fixed build order; O6 makes the simulator the primary evaluation, with the live pilot as validation only. Objectives map to research questions: O3 → RQ1, O4 → RQ2 and RQ3, O5 → RQ4, O6 → RQ5, with O1 and O7 supporting all five.

**Enabling deliverables:** a synthetic Sri Lankan cross-channel identity dataset, a labelled local purchase-intent dataset, a red-team guardrail test set, and mock channel adapters.

---

# 3. Literature Review

## 3.1 Omnichannel retailing and social commerce

Verhoef, Kannan and Inman (2015) define omnichannel retailing as the synergetic management of channels and touchpoints so that the customer experience and performance across channels are optimised. Neslin (2022) refines this view into an *omnichannel continuum*: integration is a matter of degree rather than a binary state. Most of this literature assumes a retailer with its own web and physical stores. The Sri Lankan pattern differs: channels are third-party platforms (Facebook, WhatsApp) the seller does not control, and customer identifiers are platform-scoped and do not link across them. Local studies confirm that Facebook is used for promotion and WhatsApp for personalised communication (DAI, 2022), and identify the technological, environmental and entrepreneurial factors behind SME social-commerce adoption (Rasaputhra *et al.*, 2024). However, they are descriptive and do not propose technical solutions. This project treats omnichannel integration as a technical problem of shared customer state across platform-owned channels.

## 3.2 LLM-based multi-agent systems

LLM agents combine reasoning with tool use. ReAct (Yao *et al.*, 2023) interleaves reasoning traces with actions and observations and forms the basis of most agent frameworks. Recent surveys classify multi-agent systems by roles, communication structure and coordination strategy (Tran *et al.*, 2025; Yan *et al.*, 2025) and identify memory and planning as key engineering concerns (Aratchige and Ilmini, 2025). Most reported evaluations use coding, question answering or simulated social environments rather than business outcomes.

In e-commerce, CRMAgent (Quan, Li and Chen, 2025) uses four cooperating agents to generate CRM message templates and shows that multi-agent decomposition improves message quality. It addresses only content generation, without customer identification, incentive choice or fact verification. This project builds on its role decomposition, extends it across the sales funnel, and deliberately combines LLM agents with deterministic components (record linkage, vector search, bandit, rule checks), because pure LLM pipelines are hard to verify.

## 3.3 Purchase-intent detection and identity resolution

Purchase intent differs from sentiment. A complaint about price can indicate strong buying intent (Sharma and Shafiq, 2022). Transformer classifiers clearly outperform classical models on this task, but most public datasets are English and use formal text. Code-mixed Sinhala–English ("Singlish") comments remain under-resourced, which motivates the local labelled dataset in this project.

Linking customers across channels is a record-linkage problem. Fellegi and Sunter (1969) formalised probabilistic linkage as a likelihood-ratio test over field agreements, with match, non-match and clerical-review regions. Christen (2012) describes the standard pipeline of standardisation, blocking, comparison, classification and evaluation. The model's conditional-independence assumption is often violated in practice, but it remains attractive because it is interpretable and can be estimated without labels using expectation–maximisation, as implemented in the Splink library (Ministry of Justice, 2024). Deep matchers such as Ditto (Li *et al.*, 2021) and LLM-based matchers (Peeters, Steiner and Bizer, 2025) achieve higher accuracy and produce explanations, but require more computation and are less transparent.

This literature mostly concerns batch matching of administrative records. **Real-time conversational linking across social and messaging platforms** is rarely studied. This project combines exact matching via campaign reference tokens with a Fellegi–Sunter fallback. Uncertain cases are resolved through a conversational confirmation question, acting as a form of clerical review.

## 3.4 Embeddings and conversational recommendation

Jannach *et al.* (2021) define conversational recommender systems (CRS) as systems supporting recommendation goals through multi-turn dialogue, and note that evaluation often relies on offline metrics that may not reflect real user benefit. Sentence-BERT (Reimers and Gurevych, 2019) made dense semantic embeddings efficient for similarity search, and vector extensions such as pgvector allow nearest-neighbour search inside an operational database. LLM-era systems such as InteRecAgent (Huang *et al.*, 2023b) and RecMind (Wang *et al.*, 2023) use the LLM as a controller that calls classical recommenders as tools. Kim *et al.* (2025) go further, combining preference elicitation, recommendation and persuasion in conversational sales agents evaluated with an LLM user simulator.

These systems decide *what* to recommend but not *which incentive* to attach, do not check commercial constraints such as stock or margin, and do not explicitly handle cold-start cases. This project adopts the tool-based design, using user-based nearest neighbours over behaviour embeddings (with a category-popularity fallback for cold-start cases), and passes its candidates to an explicit offer-learning component.

## 3.5 Contextual bandits for offer optimisation

Contextual bandits select an action using observed context and learn only from the reward of the chosen action. LinUCB (Li *et al.*, 2010) adds an upper-confidence exploration bonus to ridge-regression estimates and achieved a 12.5% click lift in news recommendation. Agrawal and Goyal (2013) provided regret guarantees for linear Thompson Sampling, and Russo *et al.* (2018) show its practical advantages, including robustness to delayed feedback, which matters here because purchases may occur hours after a WhatsApp conversation. Cumulative regret is the standard performance measure (Lattimore and Szepesvári, 2020).

Most relevant, Zhang *et al.* (2024) embed Thompson Sampling in an integer programme allocating personalised discounts at ASOS under cost control, reporting a basket-value gain above 1% in an online test. Constrained formulations (Kazerouni *et al.*, 2017; Badanidiyuru, Kleinberg and Slivkins, 2013) give theoretical safety or budget guarantees but are complex to implement, and their soft guarantees are not enough where every individual offer must respect a margin floor.

This project uses a simpler, auditable approach: infeasible arms are masked by the guardrail before selection, with profit-weighted rewards. Because offline bandit evaluation is difficult — the Open Bandit Dataset (Saito *et al.*, 2021) shows estimator choice changes conclusions — the system is evaluated in a calibrated simulator and on real logged data.

## 3.6 Guardrails and hallucination

Hallucinations, meaning fluent but unsupported outputs, are an inherent property of LLMs (Huang *et al.*, 2023a). Retrieval-augmented generation (Lewis *et al.*, 2020) grounds outputs in external knowledge but does not guarantee faithfulness. Guardrail toolkits such as NeMo Guardrails (Rebedea *et al.*, 2023) provide programmable input, output and dialogue rails. Dong *et al.* (2024) survey safeguards across hallucination, privacy, robustness and legality, noting that deployed guardrails are mostly loosely coupled filters focused on safety and toxicity.

Commercial constraints — whether the quoted price matches the database, whether the discount keeps the margin above a minimum — are seldom addressed formally, even though *Moffatt v. Air Canada* (2024) shows the legal liability is real. This project treats them as **deterministic, verifiable rules** applied to structured claims extracted from each draft, using LLM judgement only for softer checks.

## 3.7 Synthesis and research gap

| Work | Campaign generation | Cross-channel identity | Recommendation | Learned offers | Business guardrails | Multi-channel social |
|---|---|---|---|---|---|---|
| Quan, Li and Chen (2025) | ✓ | – | – | – | partial | partial |
| Huang *et al.* (2023b); Wang *et al.* (2023) | – | – | ✓ | – | – | chat only |
| Kim *et al.* (2025) | – | – | ✓ | persuasion only | – | chat only |
| Zhang *et al.* (2024) | – | – | – | ✓ | budget | – |
| Fellegi and Sunter (1969); Li *et al.* (2021) | – | batch | – | – | – | – |
| Rebedea *et al.* (2023) | – | – | – | – | safety only | – |
| **This project** | ✓ | ✓ real-time | ✓ | ✓ | ✓ margin, stock, facts | ✓ |

The literature is strong within each component but fragmented across them. It also evaluates mostly on single-channel, Western or Chinese platforms. The gap addressed is therefore **an integrated, constraint-aware multi-agent pipeline that links customers across platform-owned channels and learns offers under margin constraints, evaluated on business outcomes in an emerging social-commerce market.**

---

# 4. Technologies and Resources

## 4.1 Technologies and justification

| Layer | Choice | Reason | Alternatives considered |
|---|---|---|---|
| Agent orchestration | **LangGraph** (Python) | Explicit state graph guarantees the guardrail runs before sending; supports rewrite loops, checkpointed state and human-in-the-loop | AutoGen (conversation-driven, so ordering is harder to guarantee); CrewAI (fast prototyping, less control) |
| LLM | Hosted API model (e.g. Claude or GPT family) for generation; small local model for intent classification | Strong multilingual generation; local model reduces cost and latency for high-volume classification | Fully local LLM (cheaper but weaker in Sinhala); fine-tuned model only |
| Intent classifier | Fine-tuned multilingual transformer (XLM-R / multilingual MiniLM) | Handles code-mixed text; cheap to run | Zero-shot LLM classification (used as a baseline and for bootstrapping labels) |
| Identity resolution | Custom Fellegi–Sunter + **Splink** | Interpretable, unsupervised EM estimation, explainable match weights | Ditto / LLM matcher (more accurate, less transparent; considered as an extension) |
| Database and vectors | **PostgreSQL + pgvector** (HNSW index) | One store for transactional data and embeddings; HNSW gives high recall and supports incremental inserts | Dedicated vector databases (Pinecone, Milvus): extra infrastructure; IVFFlat index: lower recall under updates |
| Embeddings | sentence-transformers (multilingual) | Efficient cosine-comparable embeddings | LLM API embeddings (cost, dependency) |
| Bandit | Custom NumPy LinUCB and linear Thompson Sampling; Open Bandit Pipeline for off-policy evaluation | Full control over action masking and reward design | Vowpal Wabbit (powerful but less transparent for teaching and analysis) |
| Channels | Meta Graph API (Page comments, private replies), WhatsApp Business Cloud API, SMTP / transactional email | Official APIs for the target channels | Unofficial WhatsApp libraries (rejected because they violate terms of service) |
| Backend and UI | FastAPI; Streamlit admin dashboard | Lightweight and Python-native | Django; React (more effort) |
| Tooling | Git/GitHub, Docker, pytest, MLflow or CSV experiment logs | Reproducibility | — |

## 4.2 Data sources

No public dataset combines cross-channel interactions, offers, outcomes and margins, so a **composite data strategy** is adopted:

- **UCI Online Retail II** (about 1.07 million transactions, CC BY 4.0): purchase histories for recommendation, and sales velocity for slow-moving-stock prioritisation.
- **Starbucks Rewards offer dataset**: offers (BOGO, discount, informational), delivery channels and outcomes, used to calibrate the offer-response model (the dataset is itself simulated).
- **X5 RetailHero** (randomised SMS campaign) and **Hillstrom** (randomised email campaign): channel-effect calibration.
- **Open Bandit Dataset** (ZOZOTOWN, CC BY 4.0): off-policy validation of the bandit on real logged data.
- **Bitext customer-support dataset** and Sinhala–English code-mixed corpora: seed data for intent classification, supplemented by 500–1,000 locally labelled comments.
- **Febrl** benchmarks and a **synthetic Sri Lankan cross-channel identity dataset** generated by the author with ground-truth links.
- **Live e-commerce site**: anonymised orders, products and channel interactions for final validation.

## 4.3 Other resources

- A 16 GB RAM workstation
- Optional cloud GPU credits for fine-tuning
- LLM API budget of USD 50–100
- Meta developer account with business verification
- WhatsApp Business test number
- Partner live-site access
- Fortnightly supervisor meetings

---

# 5. Method and Workplan

## 5.1 Research method

The project follows a **Design Science Research** approach: problem definition, objective setting, artefact design and development, demonstration, evaluation and communication. Development proceeds in agile two-week iterations, building agents in pipeline order (1 → 5) so that a working core pipeline exists early and is then extended.

Key mechanisms address real-world social-commerce edge cases:
- **Cold-start fallback:** users or items without history fall back to category-level popularity (Recommendation Agent) and constrained uniform exploration (Offer Agent).
- **COD return-risk-aware reward:** the Offer Agent weights profit by estimated delivery success, `reward = profit × P(delivery_success)`, preventing over-discounting of high-cancellation segments.
- **Dynamic slow-moving-stock guardrail:** beyond blocking out-of-stock items, the Guardrail Agent unlocks a controlled clearance band for slow-moving inventory (identified via sales velocity).
- **Human-in-the-loop handoff:** LangGraph routes to a human seller when sentiment indicates frustration, a custom/bulk order is requested, or the Guardrail Agent rejects three consecutive rewrites.
- **Multimodal extension (optional):** if time permits after M5, Whisper transcription is added to the Lead Agent for Sinhala voice notes and product screenshots.

```mermaid
flowchart LR
    A[Campaign Agent<br/>stock-aware posts + tokens] --> B[Lead & Identity Agent<br/>intent + FS matching]
    B --> C[Recommendation Agent<br/>pgvector kNN]
    C --> D[Offer Agent<br/>LinUCB / Thompson Sampling + LLM reply]
    D --> E[Guardrail Agent<br/>margin · stock · facts]
    E -->|pass| F((Customer<br/>FB / WhatsApp / Email))
    E -->|fail| D
    F -->|purchase / no purchase| D
```

*Figure 1: Proposed multi-agent pipeline.*

**Evaluation design:**

1. **Component evaluation:**
   - Intent: macro-F1
   - Identity: precision, recall and F1 of matched pairs
   - Recommendation: Hit@k, NDCG@k (leave-last-out)
   - Bandit: cumulative regret, conversion and profit
   - Guardrails: violation rate, false-block rate and latency
2. **Simulation study:** a parametric buyer simulator, P(buy | customer, product, offer, channel), calibrated on these datasets. The full system is compared with **(B1) a rule-based chatbot with a fixed discount** and **(B2) a plain LLM chatbot without identity, bandit or guardrails**, plus ablations removing one agent at a time. Each configuration runs over 10 random seeds and is compared with Wilcoxon signed-rank tests.
3. **Live validation:** a pilot of at least two weeks on the partner site, reporting response time, conversion, margin and violations. Week 1 runs in **Shadow Mode** (drafts shown in the Streamlit dashboard for one-click seller approval) to build trust and collect human-preference data before enabling auto-reply in Week 2, using an A/B split if traffic allows, otherwise a before/after comparison.

## 5.2 Work plan

```mermaid
gantt
    title Project schedule (Dec 2026 – Apr 2027)
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Research
    Literature review & requirements      :p1, 2026-12-07, 2027-01-03
    Ethics approval & data access         :p1b, 2026-12-07, 2026-12-31
    section Data
    Data pipeline & buyer simulator       :p2, 2026-12-21, 2027-01-24
    section Development
    Agents 1-2 (Campaign, Lead/Identity)  :p3, 2027-01-04, 2027-02-07
    Agents 3-4 (Recommender, Bandit)      :p4, 2027-01-25, 2027-03-07
    Agent 5 & integration                 :p5, 2027-02-22, 2027-03-21
    section Evaluation
    Simulation experiments                :p6, 2027-03-08, 2027-04-04
    Live validation pilot                 :p7, 2027-03-22, 2027-04-11
    section Write-up
    Dissertation writing                  :p8, 2027-03-01, 2027-04-25
    Submission                            :milestone, m7, 2027-04-30, 0d
```

*Figure 2: Gantt chart. (Insert as a Mermaid-rendered image in the Word version.)*

| Milestone | Date | Deliverable |
|---|---|---|
| M1 | 3 Jan 2027 | Literature review chapter; ethics approval submitted |
| M2 | 24 Jan 2027 | Datasets prepared; simulator calibrated |
| M3 | 7 Feb 2027 | Agents 1–2 with evaluation results |
| M4 | 7 Mar 2027 | Agents 3–4 with regret and accuracy results |
| M5 | 21 Mar 2027 | Integrated pipeline with guardrails |
| M6 | 11 Apr 2027 | Simulation and live evaluation complete |
| M7 | 30 Apr 2027 | Dissertation and code submitted |

## 5.3 Risk analysis and contingencies

| Risk | Likelihood | Impact | Mitigation / contingency |
|---|---|---|---|
| Delays in Meta or WhatsApp API approval | High | Medium | Apply in week 1; mock channel adapters, test numbers and pages; email-only live pilot as fallback |
| Insufficient live data or traffic | Medium | Medium | The simulator is the primary evaluation; the live pilot is validation only, with the limitation reported |
| Poor intent accuracy on Singlish | Medium | Medium | LLM-assisted labelling and augmentation; fall back to zero-shot LLM classification |
| LLM API cost or latency | Medium | Low | Response caching; small local models for classification; cost cap |
| Scope too large | Medium | High | Strict build order (1 → 5); minimum viable pipeline by M5; extensions (Ditto, conservative bandits) deferred |
| Simulator bias (results do not transfer) | Medium | High | Calibrate on several datasets; sensitivity analysis; off-policy check on the Open Bandit Dataset |
| Privacy breach | Low | High | Pseudonymisation, encryption, access control and minimal retention (Section 6) |
| Illness or time loss | Low | Medium | Two-week buffer within the writing phase |

---

# 6. Ethical, Legal, Data Protection and Safety Considerations

**Ethics approval.** Approval will be sought from the university ethics committee before any live data is accessed; the simulation phase uses only public or synthetic data.

**Data protection (Sri Lanka PDPA).** The Personal Data Protection Act, No. 9 of 2022, as amended by Act No. 22 of 2025, brings core processing and controller/processor obligations into force on **1 January 2027** (Gazette 2498/16), during this project; the design follows its principles:

- a lawful basis and consent for marketing messages, with clear opt-out;
- purpose limitation and data minimisation (only the fields needed for matching);
- accuracy, storage limitation and security;
- support for data-subject rights, including access, correction and erasure of the unified profile.

Cross-channel identity matching is a form of profiling, so it will be disclosed in the partner's privacy notice. To prevent **false-positive identity merging**, which could expose one customer's conversation context to another, the Fellegi–Sunter matcher will enforce a strict high-precision threshold; uncertain pairs are never silently merged but trigger a conversational confirmation. Research datasets will be pseudonymised (hashed identifiers, no raw phone numbers in analysis files), stored encrypted and deleted at the end of the project.

**Third-party LLM processing.** Draft generation uses a hosted LLM API, which acts as a data processor under the PDPA. Personal data in prompts will be minimised and pseudonymised (hashed identifiers; no raw phone numbers or addresses) before any message is sent to the provider. Only providers with enterprise data-processing terms (no training on customer data, defined retention and deletion) will be used, and the PDPA's reworked cross-border transfer regime will be reviewed with the partner. Where provider terms are inadequate, drafts will be generated by the local model instead.

**Platform terms.** Only official Meta and WhatsApp APIs will be used. WhatsApp marketing messages will go only to opted-in users via approved templates, per the WhatsApp Business messaging policy; email will include unsubscribe links.

**Dataset licensing.** Public datasets will be used according to their licences (for example CC BY 4.0, CDLA-Sharing) and cited. Original sources, versions and checksums will be recorded.

**AI safety and consumer protection.** The Guardrail Agent prevents invented prices, out-of-stock offers and below-margin discounts, reflecting the liability shown in *Moffatt v. Air Canada* (2024). Customers will be told they are interacting with an automated assistant and can ask for a human at any time; persuasion is limited to genuine offers, with no false urgency. The bandit's context features will exclude sensitive attributes (gender, religion, ethnicity) to reduce discriminatory-pricing risk, and offer distributions across groups will be checked.

**Safety and professional conduct.** There are no physical safety risks. The work follows the BCS Code of Conduct and the university's research integrity policy; API keys are stored securely, and all generative-AI use in writing is acknowledged in line with university policy.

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

Huang, L. *et al.* (2023a) 'A survey on hallucination in large language models: principles, taxonomy, challenges, and open questions', *arXiv preprint* arXiv:2311.05232.

Huang, X., Lian, J. *et al.* (2023b) 'Recommender AI agent: integrating large language models for interactive recommendations', *arXiv preprint* arXiv:2308.16505.

Jannach, D., Manzoor, A., Cai, W. and Chen, L. (2021) 'A survey on conversational recommender systems', *ACM Computing Surveys*, 54(5), Article 105.

Kazerouni, A., Ghavamzadeh, M., Abbasi-Yadkori, Y. and Van Roy, B. (2017) 'Conservative contextual linear bandits', *Advances in Neural Information Processing Systems 30 (NeurIPS)*.

Kim, T., Lee, J., Yoon, S., Kim, S. and Lee, D. (2025) 'Towards personalized conversational sales agents: contextual user profiling for strategic action', *arXiv preprint* arXiv:2504.08754.

Lattimore, T. and Szepesvári, C. (2020) *Bandit algorithms*. Cambridge: Cambridge University Press.

Lewis, P. *et al.* (2020) 'Retrieval-augmented generation for knowledge-intensive NLP tasks', *Advances in Neural Information Processing Systems 33 (NeurIPS)*, pp. 9459–9474.

Li, L., Chu, W., Langford, J. and Schapire, R.E. (2010) 'A contextual-bandit approach to personalized news article recommendation', *Proceedings of the 19th International Conference on World Wide Web (WWW)*, pp. 661–670. doi:10.1145/1772690.1772758.

Li, Y., Li, J., Suhara, Y., Doan, A. and Tan, W.-C. (2021) 'Deep entity matching with pre-trained language models', *Proceedings of the VLDB Endowment*, 14(1), pp. 50–60.

Ministry of Justice (2024) *Splink: fast, accurate and scalable probabilistic data linkage*. Available at: https://moj-analytical-services.github.io/splink (Accessed: 30 November 2026).

*Moffatt v. Air Canada* (2024) BCCRT 149. Civil Resolution Tribunal of British Columbia, 14 February.

Neslin, S.A. (2022) 'The omnichannel continuum: integrating online and offline channels along the customer journey', *Journal of Retailing*, 98(1), pp. 111–132. doi:10.1016/j.jretai.2022.02.003.

Parliament of the Democratic Socialist Republic of Sri Lanka (2022) *Personal Data Protection Act, No. 9 of 2022*. Colombo: Government Publications Bureau.

Parliament of the Democratic Socialist Republic of Sri Lanka (2025) *Personal Data Protection (Amendment) Act, No. 22 of 2025*. Colombo: Government Publications Bureau.

Peeters, R., Steiner, A. and Bizer, C. (2025) 'Entity matching using large language models', *Proceedings of the 28th International Conference on Extending Database Technology (EDBT)*, pp. 529–541.

Quan, Y., Li, X. and Chen, Y. (2025) 'CRMAgent: a multi-agent LLM system for e-commerce CRM message template generation', *arXiv preprint* arXiv:2507.08325.

Rasaputhra, S., Peiris, V., Magallagoda, R., Panditasekara, C., Wisenthige, K. and Jayasuriya, N. (2024) 'Do technological, environmental and entrepreneurial factors affect social commerce adoption?', *Journal of Small Business and Enterprise Development*, 31(4), pp. 764–785. doi:10.1108/JSBED-09-2023-0420.

Rebedea, T., Dinu, R., Sreedhar, M., Parisien, C. and Cohen, J. (2023) 'NeMo Guardrails: a toolkit for controllable and safe LLM applications with programmable rails', *Proceedings of EMNLP 2023: System Demonstrations*, pp. 431–445.

Reimers, N. and Gurevych, I. (2019) 'Sentence-BERT: sentence embeddings using Siamese BERT-networks', *Proceedings of EMNLP-IJCNLP 2019*, pp. 3982–3992. doi:10.18653/v1/D19-1410.

Russo, D., Van Roy, B., Kazerouni, A., Osband, I. and Wen, Z. (2018) 'A tutorial on Thompson sampling', *Foundations and Trends in Machine Learning*, 11(1), pp. 1–96.

Saito, Y., Aihara, S., Matsutani, M. and Narita, Y. (2021) 'Open bandit dataset and pipeline: towards realistic and reproducible off-policy evaluation', *NeurIPS 2021 Datasets and Benchmarks Track*.

Sharma, A. and Shafiq, M.O. (2022) 'A comprehensive artificial intelligence based user intention assessment model from online reviews and social media', *Applied Artificial Intelligence*, 36(1). doi:10.1080/08839514.2021.2014193.

Tran, K.-T. *et al.* (2025) 'Multi-agent collaboration mechanisms: a survey of LLMs', *arXiv preprint* arXiv:2501.06322.

Verhoef, P.C., Kannan, P.K. and Inman, J.J. (2015) 'From multi-channel retailing to omni-channel retailing: introduction to the special issue on multi-channel retailing', *Journal of Retailing*, 91(2), pp. 174–181.

Wang, Y. *et al.* (2023) 'RecMind: large language model powered agent for recommendation', *arXiv preprint* arXiv:2308.14296.

World Bank (2021) *Social media for business in Sri Lanka: scoping study*. Washington, DC: World Bank. Available at: https://thedocs.worldbank.org/en/doc/2f814a0237cf9df413e70fd0036dda12-0310012021/related/Updated-SM-for-Business-SL-Harini.pdf (Accessed: 30 November 2026).

Yan, B. *et al.* (2025) 'Beyond self-talk: a communication-centric survey of LLM-based multi-agent systems', *arXiv preprint* arXiv:2502.14321.

Yao, S. *et al.* (2023) 'ReAct: synergizing reasoning and acting in language models', *International Conference on Learning Representations (ICLR)*.

Zhang, J.S., Howson, B., Savva, P. and Loh, E. (2024) 'DISCO: an end-to-end bandit framework for personalised discount allocation', *Machine Learning and Knowledge Discovery in Databases (ECML PKDD 2024)*, pp. 33–49. Cham: Springer. doi:10.1007/978-3-031-70381-2_3.
