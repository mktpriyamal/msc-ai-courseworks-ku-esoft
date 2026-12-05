| | |
|---|---|
| **Project title** | A Constraint-Aware Multi-Agent AI System for Omnichannel Social Commerce: Cross-Channel Customer Matching, Profit-Safe Offer Learning and Deterministic Guardrails across Facebook, WhatsApp and Email |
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

Most Sri Lankan micro, small and medium-sized enterprises (MSMEs) sell through Facebook posts, WhatsApp chats and occasional emails rather than websites, and this work is still largely manual. Sellers answer repeated "price?" comments by hand, lose track of buyers who move from public posts to private chats, and give discounts without considering unit margin or Cash-on-Delivery (COD) returns. Off-the-shelf AI tools work in silos, and unconstrained large language model (LLM) chatbots can invent prices or promise unavailable stock.

This project will design, build and evaluate a constraint-aware multi-agent system that links a buyer's Facebook, WhatsApp and email touchpoints, learns which discount to offer with contextual bandits trained on a delivery-risk-adjusted profit reward, and checks every outgoing message against live price, stock and margin rules. The core contribution is the combination of three components: real-time identity resolution, profit-safe offer learning and deterministic guardrails. Campaign generation and product recommendation are supporting components. The system will be evaluated in a calibrated buyer simulator, by human rating of conversation quality and, subject to ethics approval, in a two-week pilot on modo.lk, a Sri Lankan e-commerce store owned by the author, which begins in human-approved Shadow Mode.

---

# 1. Introduction and Background

## 1.1 Motivation and Context

In Sri Lanka, DataReportal (2026) estimates 9.93 million social media user identities, or 42.5% of the population. A survey of 1,026 Sri Lankan MSMEs found that 83% of online MSMEs said Facebook apps helped them adapt during COVID-19, and 30% used WhatsApp to market to customers (DAI, 2022). The World Bank (2021) found that social-commerce enterprises are disproportionately youth- and female-led, and that platform disruptions caused revenue drops of about 40%. In addition, 52% of Sri Lankan online shoppers prefer COD (Daily Mirror, 2025). A typical purchase therefore runs from a Facebook comment, to a WhatsApp negotiation, to a COD order, and almost every step is handled manually.

## 1.2 Research Problem

Manual, multi-platform selling causes four problems. First, **leads are lost**: slow replies to bursts of comments send buyers to competitors. Second, **the customer journey is fragmented**: existing schedulers, email tools and auto-responders cannot link a commenter to their later WhatsApp chat or email reply, so context is lost. Third, **discounting is guesswork**: sellers give flat discounts without knowing which incentive works for which buyer, and without accounting for COD cancellations and returns. Fourth, **unconstrained LLM chatbots are commercially risky**: they can hallucinate prices or agree to unauthorised discounts. In *Moffatt v. Air Canada* (2024), a tribunal held a company liable for a policy invented by its chatbot. Buyers also write in code-mixed Sinhala–English ("Singlish"), which rule-based bots handle poorly. This project covers English, Sinhala and Singlish text. Tamil, screenshots and voice notes are out of scope.

Prior work studies LLM copywriting, conversational recommendation, record linkage and bandit-based pricing separately. **To the author's knowledge, no reviewed study integrates cross-channel identity resolution with constraint-verified offer learning in an informal social-commerce setting** (Section 3.6).

## 1.3 Stakeholders and Benefits

| Stakeholder | Expected Benefit |
| :--- | :--- |
| **MSME sellers** | Less manual work, faster replies, protected profit margins. |
| **Sales staff** | One view of each customer across platforms, with pre-checked reply drafts. |
| **Consumers** | Fast, accurate answers and a smooth move between Facebook, WhatsApp and email. |
| **Researchers** | A reproducible design and benchmark that combines learned models with deterministic business rules. |

## 1.4 Research Questions

* **RQ1 (Identity):** How accurately can a hybrid matcher, combining deterministic campaign tokens with probabilistic Fellegi–Sunter linkage, resolve customer identities across Facebook, WhatsApp and email in real time?
* **RQ2 (Offers):** Do LinUCB and Linear Thompson Sampling, restricted to margin- and stock-compliant offers and trained on a delivery-risk-adjusted profit reward, achieve lower cumulative regret and higher net profit than fixed-discount and ε-greedy policies?
* **RQ3 (Guardrails):** How far do deterministic guardrails (pre-selection action masking and post-generation message checking) reduce margin, stock and factual violations, and at what cost in false blocks and latency?
* **RQ4 (Integrated system):** Does the integrated system improve net profit and response quality over a rule-based chatbot and an unconstrained LLM chatbot?

---

# 2. Aims and Objectives

**Aim:** To design, implement and evaluate a constraint-aware multi-agent system that automates social-commerce conversations and campaigns, keeps one customer identity across platforms, and learns which offers to make without breaching stock or margin limits.

| # | Objective | Measurable Criterion | RQ | Deadline |
| :--- | :--- | :--- | :--- | :--- |
| **O1** | Critical literature review and gap matrix. | ≥ 40 sources, the majority peer-reviewed. | All | 03 Jan 2027 |
| **O2** | Data pipeline and parametric buyer simulator. | Simulated purchase and response rates within ±5 percentage points of the real-data benchmarks (Online Retail II, X5 RetailHero, Hillstrom). | RQ2, RQ4 | 24 Jan 2027 |
| **O3** | Lead & Identity Agent and Campaign Agent. | Identity pairwise F1 ≥ 0.90 on 2,000 synthetic profiles, also reported on Febrl; median matching time < 1 s; ≥ 95% of 100 generated campaigns correct on price, stock and product facts. | RQ1 | 07 Feb 2027 |
| **O4** | Offer Agent (bandits) and Recommendation Agent. | Bandit regret below fixed-discount and ε-greedy baselines across 10 seeds in both simulator variants; recommender NDCG@10 reported against popularity and item-similarity baselines. | RQ2 | 07 Mar 2027 |
| **O5** | Guardrail Agent, LangGraph integration, and local intent evaluation. | 0% margin or stock violations on ≥ 200 adversarial cases; false-block rate ≤ 5%; median added latency < 2 s; intent macro-F1 ≥ 0.80 on 300 annotated local comments (Cohen's κ ≥ 0.70). | RQ3 | 21 Mar 2027 |
| **O6** | Simulation, human-rated evaluation and live pilot. | Paired Wilcoxon tests (α = 0.05) with effect sizes against both baselines; pilot completed if ethics approval is granted. | RQ4 | 11 Apr 2027 |
| **O7** | Dissertation and reproducible repository. | Submitted with Dockerised deployment scripts. | Aim | 30 Apr 2027 |

*Numerical targets are initial engineering targets. They will be agreed with the supervisor and recalibrated after O2. Enabling deliverables are a synthetic Sri Lankan cross-channel identity dataset, an annotated Singlish purchase-intent test set, an adversarial guardrail test suite and mock channel API adapters.*

---

# 3. Literature Review

## 3.1 Omnichannel Retailing and Informal Social Commerce

Verhoef, Kannan and Inman (2015) define omnichannel retailing as the synergetic management of touchpoints to optimise the whole customer experience. Neslin (2022) argues that channel integration is a continuum rather than a binary state. Both assume a retailer that owns its web and physical channels. Sri Lankan MSMEs instead operate on third-party platforms, where customer identifiers are platform-scoped and siloed. Local studies describe platform use (DAI, 2022) and adoption drivers (Rasaputhra *et al.*, 2024) but propose no system architecture.

## 3.2 LLM-Based Multi-Agent Systems

The ReAct framework (Yao *et al.*, 2023) interleaves reasoning with tool actions. Surveys classify multi-agent systems by role specialisation, communication topology and memory (Tran *et al.*, 2025; Yan *et al.*, 2025; Aratchige and Ilmini, 2025), but most evaluations use software or simulated-social benchmarks rather than revenue workflows. CRMAgent (Quan, Li and Chen, 2025) shows that four specialised agents improve e-commerce message templates over single-prompt baselines. However, it does not resolve identities, personalise incentives or check facts against inventory. This project applies the same role decomposition across the sales funnel and pairs LLM reasoning with deterministic modules for auditability.

## 3.3 Code-Mixed Intent Detection and Identity Resolution

Purchase intent differs from sentiment: a complaint about delivery fees can signal strong intent (Sharma and Shafiq, 2022). Sinhala–English code-mixed text has been studied for language identification (Smith and Thayasivam, 2019) and classification. Chathuranga and Ranathunga (2021) report a capsule-network classifier that outperformed XLM-R (Conneau *et al.*, 2020) with about 6,500 training samples, and Rathnayake *et al.* (2022) apply adapter-based fine-tuning of multilingual models to code-mixed classification. None of these studies targets commercial purchase intent.

Linking a commenter to a WhatsApp thread is an entity-resolution task. Fellegi and Sunter (1969) classify record pairs as matches, non-matches or uncertain pairs using likelihood ratios. Practical pipelines add standardisation, blocking and expectation–maximisation (EM) weight estimation (Christen, 2012), as implemented in Splink (Ministry of Justice, 2024). Neural matchers such as Ditto (Li *et al.*, 2020) and LLM matchers (Peeters, Steiner and Bizer, 2025) are more accurate on rich records but slower and opaque. Classical linkage also runs offline in batches. This project adapts it for **real-time conversational linkage**: campaign tokens give deterministic matches, and uncertain probabilistic matches are confirmed with the buyer in chat.

## 3.4 Recommendation and Contextual Bandits

Conversational recommender systems elicit preferences through dialogue (Jannach *et al.*, 2021). LLM-centred recommenders such as InteRecAgent (Huang *et al.*, 2023b), RecMind (Wang *et al.*, 2023) and the sales agent of Kim *et al.* (2025) choose *which item* to suggest but ignore *which discount* closes the sale profitably.

Contextual bandits choose actions from context features and learn only from the chosen arm's reward (Lattimore and Szepesvári, 2020). LinUCB (Li *et al.*, 2010) adds upper-confidence bounds to ridge regression. Thompson Sampling performs strongly in practice and tolerates delayed feedback (Chapelle and Li, 2011; Agrawal and Goyal, 2013; Russo *et al.*, 2018), which matters because COD outcomes arrive days after an offer. At ASOS, Zhang *et al.* (2024) embedded Thompson Sampling in an integer programme for personalised discounts under a global budget. Conservative bandits (Kazerouni *et al.*, 2017) and bandits with knapsacks (Badanidiyuru, Kleinberg and Slivkins, 2013) control constraints in aggregate, whereas an MSME needs every single order to respect its margin floor. This project therefore masks non-compliant offers before selection, checks every draft message afterwards, and validates policies off-policy with the Open Bandit Pipeline (Saito *et al.*, 2021).

## 3.5 Guardrails and Commercial Factuality

Hallucination is intrinsic to autoregressive LLMs (Huang *et al.*, 2023a). Retrieval-augmented generation (Lewis *et al.*, 2020) helps, but models can still misstate numbers. NeMo Guardrails (Rebedea *et al.*, 2023) and the safeguards surveyed by Dong *et al.* (2024) mainly target topical safety, toxicity and prompt injection. Commercial invariants, such as matching quoted prices to the database, receive little attention. This project extracts structured claims from each draft and validates them deterministically against live data before dispatch.

## 3.6 Research Gap

| Study | Campaigns | Real-time identity linkage | Recommendation | Learned offers | Business guardrails | Multi-channel |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Quan, Li & Chen (2025) | ✓ | – | – | – | Partial | Partial |
| Huang *et al.* (2023b); Wang *et al.* (2023) | – | – | ✓ | – | – | Chat only |
| Kim *et al.* (2025) | – | – | ✓ | Persuasion only | – | Chat only |
| Zhang *et al.* (2024) | – | – | – | ✓ | Global budget | – |
| Fellegi & Sunter (1969); Li *et al.* (2020) | – | Batch only | – | – | – | – |
| Rebedea *et al.* (2023) | – | – | – | – | Safety/toxicity | – |
| **Proposed system** | ✓ | **✓** | ✓ | **✓** | **✓ (margin, stock, facts)** | ✓ |

Existing work solves sub-problems in isolation. The gap addressed here is their integration for emerging-market social commerce, with identity resolution, profit-safe offer learning and guardrails as the core.

---

# 4. Technologies and Resources

## 4.1 Technology Stack

| Layer | Technology | Justification (alternative rejected) |
| :--- | :--- | :--- |
| Orchestration | **LangGraph** (LangChain, 2025) | A directed state graph guarantees that the Guardrail Agent sees every draft and supports checkpointing and human handoff. AutoGen's conversational routing makes strict ordering harder to guarantee. |
| Language model | **Claude API**, with the GPT API as fallback | Avoids a local GPU. Singlish quality will be checked on 50 messages before adoption. Local LLMs are expected to be weaker in Sinhala. |
| Intent classifier | Fine-tuned **XLM-RoBERTa** (Conneau *et al.*, 2020) | Fast local inference on code-mixed text. A zero-shot LLM is used only as a baseline and for weak labelling. |
| Identity resolution | Fellegi–Sunter via **Splink** | Unsupervised EM and transparent match weights. Ditto is too opaque for auditable linkage. |
| Database | **PostgreSQL 16 + `pgvector`** (Kane, 2025), HNSW index (Malkov and Yashunin, 2020) | One ACID store for inventory, customers and vectors. Pinecone and Milvus add operational overhead. |
| Bandits | Custom **NumPy** LinUCB and Linear TS, plus Open Bandit Pipeline | Full control of per-arm masking and the custom reward. Vowpal Wabbit is less transparent for this. |
| Channels | Meta Graph API, WhatsApp Business Cloud API, SMTP | Official, policy-compliant APIs. Unofficial WhatsApp libraries risk account bans. |
| Backend and UI | **FastAPI** + **Streamlit** | A lightweight operator dashboard for Shadow Mode approval and handoff. |

## 4.2 Data Strategy

No public dataset combines cross-channel conversations, unit costs and COD outcomes, so the project combines several sources:

* **Online Retail II** (Chen, 2019; CC BY 4.0): user–item histories for the recommender and SKU sales velocity for slow-moving stock.
* **X5 RetailHero** (X5 Retail Group, 2019) and **Hillstrom email** (Hillstrom, 2008): real response uplift data for SMS/messaging and email, used to calibrate the simulator's channel parameters.
* **Starbucks Rewards offers** (Udacity, 2018): a *simulated* dataset, used only to structure offer types (BOGO, discount, informational) and never as a calibration target.
* **Open Bandit Dataset** (Saito *et al.*, 2021; CC BY 4.0): real logged data for off-policy evaluation (IPS and Doubly Robust estimators).
* **Intent data**: Bitext customer-support data (Bitext, 2023), the public Sinhala–English code-mixed corpus of Rathnayake *et al.* (2022) and author-written Singlish purchase messages for training. A held-out set of 300 comments from modo.lk's own Facebook page will be collected **only after ethics approval** and labelled by two annotators.
* **Identity data**: Febrl (Christen, 2008) plus 2,000 synthetic Sri Lankan cross-channel profiles with realistic name, phone-format and handle noise.
* **COD outcomes**: no public source exists. The return rate is an explicit simulator assumption, varied across low, medium and high scenarios. It will be recalibrated from anonymised modo.lk order history only if ethics approval allows.
* **Pilot store (modo.lk)**: catalogue, unit margins and pseudonymised pilot traffic from modo.lk, a Sri Lankan e-commerce store owned and operated by the author. Data and API access therefore do not depend on a third party; the resulting conflict of interest is managed as described in Section 6.

## 4.3 Resources

The project needs a 16 GB RAM workstation, about USD 30 of cloud GPU time for fine-tuning, USD 50–100 for LLM API calls, a verified Meta business account, a WhatsApp Business Cloud test number, admin and webhook access to modo.lk, and bi-weekly supervision.

---

# 5. Method and Workplan

## 5.1 Methodology and Architecture

The project follows **Design Science Research** (Hevner *et al.*, 2004; Peffers *et al.*, 2007), moving through problem identification, design, build, demonstration and evaluation in two-week sprints. The agents are built in pipeline order so that an end-to-end skeleton runs early.

```mermaid
flowchart LR
    A[Campaign Agent<br/>Stock-aware posts + ref tokens] -.->|buyer replies| B[Lead & Identity Agent<br/>Intent + token / Fellegi-Sunter]
    B --> C[Recommendation Agent<br/>Behaviour embeddings + popularity fallback]
    C --> M[Action mask<br/>Shared rule engine: margin, stock, clearance band]
    M --> D[Offer Agent<br/>LinUCB / TS + LLM draft]
    D --> E[Guardrail Agent<br/>Same rule engine + fact check]
    E -->|Pass| F((Customer<br/>FB · WhatsApp · Email))
    E -->|Fail: rewrite ≤ 3| D
    F -->|Order / COD outcome| D
```

*Figure 1: Multi-agent pipeline in LangGraph. The dashed edge marks the outbound campaign, which is separate from the inbound conversation flow.*

**Identity resolution.** Platforms expose different fields: Facebook gives a page-scoped ID and display name, WhatsApp gives a phone number and profile name, and email gives an address and name. Because the only shared attribute is often the name, a **campaign token** in click-to-WhatsApp and email links provides the primary deterministic match. Fellegi–Sunter scoring over the name and any phone or email the buyer has provided is a fallback. Uncertain matches are never merged silently: the agent asks the buyer to confirm.

**Recommendation.** User and item vectors are learned from purchase histories with implicit-feedback matrix factorisation and stored in `pgvector`. First-time buyers receive category-popularity ranking. Online Retail II contains no dialogue, so this offline test measures ranking quality only.

**Shared rule engine.** The action mask and the Guardrail Agent call the same rule engine, so they apply the same limits. It enforces the margin floor and positive stock, and it unlocks a pre-approved clearance band for SKUs whose 30-day sales velocity marks them as slow-moving. The bandit can therefore select clearance offers, and the Guardrail Agent re-verifies them.

**Delivery-risk-adjusted reward.**
$$R_t = \begin{cases} P_{\text{sell}} - C_{\text{unit}} - D_t - F_t & \text{delivered} \\ -(F_{\text{out}} + F_{\text{ret}}) & \text{returned} \\ 0 & \text{no order} \end{cases}$$
In this reward, $P_{\text{sell}}$ is the price, $C_{\text{unit}}$ the unit cost, $D_t$ the discount, $F_t$ the delivery cost borne by the seller, and $F_{\text{out}}$ and $F_{\text{ret}}$ the outbound and return delivery costs. Until the outcome is known, a provisional reward $\hat{R}_t = \hat{P}_t(P_{\text{sell}} - C_{\text{unit}} - D_t - F_t) - (1-\hat{P}_t)(F_{\text{out}} + F_{\text{ret}})$ is used, where $\hat{P}_t$ is the estimated delivery-success probability. To avoid proxy discrimination, $\hat{P}_t$ uses order-level features (channel, basket value, prior order history) and **excludes delivery district**.

**Human escalation.** The system hands the conversation to a human when the intent classifier labels a message as a complaint, when a bulk or custom order is requested, or when a draft fails the guardrail three times.

### Evaluation

* **Stage 1, components:** identity precision, recall, pairwise F1 and matching time; intent macro-F1; Hit@10 and NDCG@10; bandit cumulative regret and net profit; guardrail violation rate, false-block rate and latency; factual accuracy of campaigns.
* **Stage 2, simulation:** a parametric simulator models $P(\text{purchase} \mid \text{user}, \text{item}, \text{offer}, \text{channel})$ and COD returns over 10 seeds. To avoid favouring linear bandits, a **linear and a non-linear (gradient-boosted) response variant** are both used. The simulator does not model message wording, so it compares **offer and guardrail policies** across the full system, **B1** (a rule-based bot with a fixed 10% discount), **B2** (an unconstrained LLM that chooses its own discount) and ablations. It is evaluated with paired Wilcoxon tests (α = 0.05).
* **Stage 3, response quality:** 150 scripted buyer scenarios in English, Sinhala and Singlish are run through the full system, B1 and B2. Two blinded raters score factual accuracy, helpfulness and language fit on a 1–5 scale, with Cohen's κ reported (Cohen, 1960). An LLM judge is used only as a secondary check.
* **Stage 4, pilot (subject to ethics approval):** Week 1 runs in **Shadow Mode**, where a reviewer other than the author (modo.lk staff or an independent reviewer) approves or edits drafts. Week 2 moves to live automated replies only if at least 100 drafts were reviewed, at least 90% were approved without edits, and there were no margin or stock violations. Results are reported as operational validation rather than statistical proof.

## 5.2 Work Plan

```mermaid
gantt
    title MSc Project Schedule (December 2026 – April 2027)
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Foundation
    Literature review                     :p1, 2026-12-07, 2027-01-03
    Ethics application & modo.lk setup    :p1b, 2026-12-07, 2027-01-03
    Ethics approval target                :milestone, mE, 2027-02-28, 0d
    section Data & Simulation
    Data pipeline & simulator             :p2, 2026-12-21, 2027-01-24
    section Agent Engineering
    Identity & Campaign Agents            :p3, 2027-01-04, 2027-02-07
    Offer & Recommendation Agents         :p4, 2027-01-25, 2027-03-07
    Guardrail, integration, local intent set :p5, 2027-02-22, 2027-03-21
    section Evaluation & Thesis
    Simulation & human-rated evaluation   :p6, 2027-03-08, 2027-04-11
    Live pilot (Shadow + Auto)            :p7, 2027-03-22, 2027-04-04
    Dissertation writing                  :p8, 2027-03-01, 2027-04-25
    Final submission                      :milestone, m7, 2027-04-30, 0d
```

*Figure 2: Gantt chart. The pilot ends three weeks before writing is complete.*

| Milestone | Date | Deliverable |
| :--- | :--- | :--- |
| M1 | 03 Jan 2027 | Literature review complete; ethics application submitted. |
| M2 | 24 Jan 2027 | Data pipeline and simulator calibrated. |
| M3 | 07 Feb 2027 | Identity and Campaign Agents benchmarked. |
| ME | 28 Feb 2027 | Ethics approval target (required before local data collection and the pilot). |
| M4 | 07 Mar 2027 | Offer and Recommendation Agents evaluated. |
| M5 | 21 Mar 2027 | Guardrail Agent integrated, red-teamed, local intent set evaluated. |
| M6 | 11 Apr 2027 | Simulation, human-rated evaluation and pilot (22 Mar – 4 Apr) complete. |
| M7 | 30 Apr 2027 | Dissertation and Docker repository submitted. |

## 5.3 Risks

| Risk | L | I | Mitigation |
| :--- | :---: | :---: | :--- |
| Meta/WhatsApp approval delays | H | M | Apply in Week 1; build mock webhook adapters; fall back to sandbox numbers or an email-only pilot. |
| Ethics approval delayed | M | H | Submit by 3 Jan. If approval arrives after 21 Mar, shift the pilot to 5–18 Apr. If there is no approval by 4 Apr, drop the pilot and the local intent set and evaluate intent on public code-mixed data. |
| Low pilot traffic | M | M | Treat the simulation and human-rated studies as primary evidence and report the pilot's sample size openly. |
| Weak Singlish intent accuracy | M | M | Weak supervision and augmentation; an LLM fallback for low-confidence predictions. |
| Scope overrun | M | H | Core agents (Identity, Offer, Guardrail) take priority. The Campaign and Recommendation Agents may be simplified to templates and popularity ranking. Voice notes are excluded. |
| Sim-to-real bias | M | H | Use multiple real datasets, two simulator variants, sensitivity analysis and off-policy checks on the Open Bandit Dataset. |
| Privacy incident | L | H | Salted hashing, high-precision linkage thresholds, encryption at rest, and deletion of logs after results are confirmed. |

---

# 6. Ethical, Legal and Safety Considerations

**Ethics and consent.** Approval will be sought from the applicable Kingston University/ESOFT research ethics committee (to be confirmed with the supervisor). The application will be submitted by 3 January 2027, with approval targeted for 28 February. No live webhooks, modo.lk order data or local comments will be used before approval. Pilot customers will be told that they are talking to an AI assistant and can switch to a human at any time. Human raters and annotators will give informed consent.

**Conflict of interest.** The author owns and operates modo.lk and is therefore both the researcher and a commercial beneficiary of the results. This will be declared in the ethics application and in the dissertation. To limit bias: (1) the Shadow Mode approver and the human raters will be people other than the author (modo.lk staff or independent reviewers); (2) customer data will be used for research only in pseudonymised form under the approved protocol, kept separate from normal business operations; (3) pilot metrics will be computed by a script fixed before the pilot starts; and (4) null or negative results will be reported in full.

**Data protection.** Sri Lanka's Personal Data Protection Act, No. 9 of 2022, as amended by Act No. 22 of 2025, is commenced in phases. Gazette No. 2498/16 brings Sections 2 and 3 and Parts I and III (processing principles and controller and processor obligations) into force on **1 January 2027**, while Parts II, IV and VII await later orders (Government of Sri Lanka, 2026). The design nevertheless follows the whole Act:

* **Data minimisation.** Only fields needed for orders and linkage are collected.
* **Outreach.** Promotions are sent only to buyers who initiated contact or opted in, with an immediate opt-out. This anticipates Part IV.
* **Data-subject rights.** Unified records allow access, correction and erasure, anticipating Part II.
* **Profiling disclosure.** Cross-channel linkage is a form of profiling, so it will be disclosed in modo.lk's privacy notice.
* **Safe linkage.** A high-precision threshold and in-chat confirmation prevent one person's history from being shown to another.
* **Research logs.** Logs are pseudonymised with salted SHA-256 and deleted after the result is confirmed.

**Platform and licences.** The system uses only official Meta and WhatsApp APIs and follows WhatsApp's 24-hour service window and template rules. Datasets are used under their licences and cited, with versions and checksums recorded.

**Fairness and commercial safety.** Persuasive copy may only reference verified stock and real promotions, with no artificial scarcity. Gender, ethnicity, religion and delivery district are excluded from the bandit and from the delivery-success model. Starbucks demographic fields are used only for simulator structure. Discounts will be audited across new and returning customers, channels and districts. The work follows the BCS Code of Conduct (BCS, 2022), and any generative AI used for editing will be declared under university academic integrity rules.

---

# References

Agrawal, S. and Goyal, N. (2013) 'Thompson sampling for contextual bandits with linear payoffs', *Proceedings of the 30th International Conference on Machine Learning (ICML)*, PMLR 28(3), pp. 127–135.

Aratchige, R.M. and Ilmini, W.M.K.S. (2025) 'LLMs working in harmony: a survey on the technological aspects of building effective LLM-based multi agent systems', *arXiv preprint* arXiv:2504.01963.

Badanidiyuru, A., Kleinberg, R. and Slivkins, A. (2013) 'Bandits with knapsacks', *Proceedings of the 54th IEEE Symposium on Foundations of Computer Science (FOCS)*, pp. 207–216.

BCS (2022) *BCS Code of Conduct*. Swindon: BCS, The Chartered Institute for IT.

Bitext (2023) *Bitext customer support LLM chatbot training dataset*. Hugging Face. Available at: https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset (Accessed: 5 December 2026).

Chapelle, O. and Li, L. (2011) 'An empirical evaluation of Thompson sampling', *Advances in Neural Information Processing Systems 24 (NeurIPS)*, pp. 2249–2257.

Chathuranga, S. and Ranathunga, S. (2021) 'Classification of code-mixed text using capsule networks', *Proceedings of the International Conference on Recent Advances in Natural Language Processing (RANLP 2021)*. Available at: https://aclanthology.org/2021.ranlp-1.30 (Accessed: 5 December 2026).

Chen, D. (2019) *Online Retail II* [Dataset]. UCI Machine Learning Repository. doi:10.24432/C5CG6D.

Christen, P. (2008) 'Febrl: a freely available record linkage system with a graphical user interface', *Proceedings of the Second Australasian Workshop on Health Data and Knowledge Management*, pp. 17–25.

Christen, P. (2012) *Data matching: concepts and techniques for record linkage, entity resolution, and duplicate detection*. Berlin: Springer. doi:10.1007/978-3-642-31164-2.

Cohen, J. (1960) 'A coefficient of agreement for nominal scales', *Educational and Psychological Measurement*, 20(1), pp. 37–46.

Conneau, A. *et al.* (2020) 'Unsupervised cross-lingual representation learning at scale', *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics (ACL)*, pp. 8440–8451.

DAI (2022) *Sri Lanka country brief: MSME digital adoption*. Available at: https://www.dai.com/uploads/sri-lanka-country-brief.pdf (Accessed: 30 November 2026).

Daily Mirror (2025) 'Sri Lankan online shoppers stick to cash on delivery amid digital payment hesitation', *Daily Mirror*, May. Available at: https://www.dailymirror.lk/breaking-news/Sri-Lankan-online-shoppers-stick-to-cash-on-delivery-amid-digital-payment-hesitation/108-307888 (Accessed: 30 November 2026).

DataReportal (2026) *Digital 2027: Sri Lanka*. Kepios. Available at: https://datareportal.com/reports/digital-2027-sri-lanka (Accessed: 30 November 2026).

Dong, Y. *et al.* (2024) 'Safeguarding large language models: a survey', *arXiv preprint* arXiv:2406.02622.

Fellegi, I.P. and Sunter, A.B. (1969) 'A theory for record linkage', *Journal of the American Statistical Association*, 64(328), pp. 1183–1210.

Government of Sri Lanka (2026) *Gazette Extraordinary No. 2498/16*, 22 July. Available at: https://documents.gov.lk/view/egz/2026/7/2498-16_E.pdf (Accessed: 30 November 2026).

Hevner, A.R., March, S.T., Park, J. and Ram, S. (2004) 'Design science in information systems research', *MIS Quarterly*, 28(1), pp. 75–105.

Hillstrom, K. (2008) *The MineThatData e-mail analytics and data mining challenge* [Dataset]. MineThatData.

Huang, L. *et al.* (2023a) 'A survey on hallucination in large language models: principles, taxonomy, challenges, and open questions', *arXiv preprint* arXiv:2311.05232.

Huang, X. *et al.* (2023b) 'Recommender AI agent: integrating large language models for interactive recommendations', *arXiv preprint* arXiv:2308.16505.

Jannach, D., Manzoor, A., Cai, W. and Chen, L. (2021) 'A survey on conversational recommender systems', *ACM Computing Surveys*, 54(5), Article 105.

Kane, A. (2025) *pgvector: open-source vector similarity search for Postgres*. Available at: https://github.com/pgvector/pgvector (Accessed: 5 December 2026).

Kazerouni, A., Ghavamzadeh, M., Abbasi-Yadkori, Y. and Van Roy, B. (2017) 'Conservative contextual linear bandits', *Advances in Neural Information Processing Systems 30 (NeurIPS)*.

Kim, T., Lee, J., Yoon, S., Kim, S. and Lee, D. (2025) 'Towards personalized conversational sales agents: contextual user profiling for strategic action', *arXiv preprint* arXiv:2504.08754.

LangChain (2025) *LangGraph documentation*. Available at: https://langchain-ai.github.io/langgraph/ (Accessed: 5 December 2026).

Lattimore, T. and Szepesvári, C. (2020) *Bandit algorithms*. Cambridge: Cambridge University Press.

Lewis, P. *et al.* (2020) 'Retrieval-augmented generation for knowledge-intensive NLP tasks', *Advances in Neural Information Processing Systems 33 (NeurIPS)*, pp. 9459–9474.

Li, L., Chu, W., Langford, J. and Schapire, R.E. (2010) 'A contextual-bandit approach to personalized news article recommendation', *Proceedings of the 19th International Conference on World Wide Web (WWW)*, pp. 661–670. doi:10.1145/1772690.1772758.

Li, Y., Li, J., Suhara, Y., Doan, A. and Tan, W.-C. (2020) 'Deep entity matching with pre-trained language models', *Proceedings of the VLDB Endowment*, 14(1), pp. 50–60.

Malkov, Y.A. and Yashunin, D.A. (2020) 'Efficient and robust approximate nearest neighbor search using hierarchical navigable small world graphs', *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 42(4), pp. 824–836.

Ministry of Justice (2024) *Splink: fast, accurate and scalable probabilistic data linkage*. Available at: https://moj-analytical-services.github.io/splink (Accessed: 30 November 2026).

*Moffatt v. Air Canada* (2024) BCCRT 149. Civil Resolution Tribunal of British Columbia, 14 February.

Neslin, S.A. (2022) 'The omnichannel continuum: integrating online and offline channels along the customer journey', *Journal of Retailing*, 98(1), pp. 111–132.

Parliament of Sri Lanka (2022) *Personal Data Protection Act, No. 9 of 2022*. Colombo: Government Publications Bureau.

Parliament of Sri Lanka (2025) *Personal Data Protection (Amendment) Act, No. 22 of 2025*. Colombo: Government Publications Bureau.

Peeters, R., Steiner, A. and Bizer, C. (2025) 'Entity matching using large language models', *Proceedings of the 28th International Conference on Extending Database Technology (EDBT)*.

Peffers, K., Tuunanen, T., Rothenberger, M.A. and Chatterjee, S. (2007) 'A design science research methodology for information systems research', *Journal of Management Information Systems*, 24(3), pp. 45–77.

Quan, Y., Li, X. and Chen, Y. (2025) 'CRMAgent: a multi-agent LLM system for e-commerce CRM message template generation', *arXiv preprint* arXiv:2507.08325.

Rasaputhra, S., Peiris, V., Magallagoda, R., Panditasekara, C., Wisenthige, K. and Jayasuriya, N. (2024) 'Do technological, environmental and entrepreneurial factors affect social commerce adoption?', *Journal of Small Business and Enterprise Development*, 31(4), pp. 764–785. doi:10.1108/JSBED-09-2023-0420.

Rathnayake, H., Sumanapala, J., Rukshani, R. and Ranathunga, S. (2022) 'Adapter-based fine-tuning of pre-trained multilingual language models for code-mixed and code-switched text classification', *Knowledge and Information Systems*. doi:10.1007/s10115-022-01698-1.

Rebedea, T., Dinu, R., Sreedhar, M., Parisien, C. and Cohen, J. (2023) 'NeMo Guardrails: a toolkit for controllable and safe LLM applications with programmable rails', *Proceedings of EMNLP 2023: System Demonstrations*, pp. 431–445.

Russo, D., Van Roy, B., Kazerouni, A., Osband, I. and Wen, Z. (2018) 'A tutorial on Thompson sampling', *Foundations and Trends in Machine Learning*, 11(1), pp. 1–96.

Saito, Y., Aihara, S., Matsutani, M. and Narita, Y. (2021) 'Open bandit dataset and pipeline: towards realistic and reproducible off-policy evaluation', *NeurIPS 2021 Datasets and Benchmarks Track*.

Sharma, A. and Shafiq, M.O. (2022) 'A comprehensive artificial intelligence based user intention assessment model from online reviews and social media', *Applied Artificial Intelligence*, 36(1), Article 2014193. doi:10.1080/08839514.2021.2014193.

Smith, I. and Thayasivam, U. (2019) 'Language detection in Sinhala-English code-mixed data', *Proceedings of the International Conference on Asian Language Processing (IALP 2019)*.

Tran, K.-T. *et al.* (2025) 'Multi-agent collaboration mechanisms: a survey of LLMs', *arXiv preprint* arXiv:2501.06322.

Udacity (2018) *Starbucks capstone challenge dataset (simulated)*. Udacity Data Scientist Nanodegree.

Verhoef, P.C., Kannan, P.K. and Inman, J.J. (2015) 'From multi-channel retailing to omni-channel retailing: introduction to the special issue on multi-channel retailing', *Journal of Retailing*, 91(2), pp. 174–181.

Wang, Y. *et al.* (2023) 'RecMind: large language model powered agent for recommendation', *arXiv preprint* arXiv:2308.14296.

World Bank (2021) *Social media for business in Sri Lanka: scoping study*. Washington, DC: World Bank. Available at: https://thedocs.worldbank.org/en/doc/2f814a0237cf9df413e70fd0036dda12-0310012021/related/Updated-SM-for-Business-SL-Harini.pdf (Accessed: 30 November 2026).

X5 Retail Group (2019) *X5 RetailHero uplift modelling dataset* [Dataset]. Available via scikit-uplift: https://www.uplift-modeling.com (Accessed: 5 December 2026).

Yan, B. *et al.* (2025) 'Beyond self-talk: a communication-centric survey of LLM-based multi-agent systems', *arXiv preprint* arXiv:2502.14321.

Yao, S. *et al.* (2023) 'ReAct: synergizing reasoning and acting in language models', *International Conference on Learning Representations (ICLR)*.

Zhang, J.S., Howson, B., Savva, P. and Loh, E. (2024) 'DISCO: an end-to-end bandit framework for personalised discount allocation', *Machine Learning and Knowledge Discovery in Databases (ECML PKDD 2024)*. Cham: Springer, pp. 33–49. doi:10.1007/978-3-031-70381-2_3.
