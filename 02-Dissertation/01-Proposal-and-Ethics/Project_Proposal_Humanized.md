| | |
|---|---|
| **Project title** | A Constraint-Aware Multi-Agent AI System for Omnichannel Social Commerce: Cross-Channel Customer Matching, Delay-Aware Profit-Safe Offer Learning (SafeCOD-TS) and Deterministic Guardrails (SV-Guard) across Facebook, WhatsApp and Email |
| **Student** | Mahamada Kalapuwage Thisara Priyamal |
| **Kingston University ID** | K2703519 |
| **ESOFT ID** | E311976 |
| **Programme** | MSc in Artificial Intelligence, Kingston University London (delivered at ESOFT Metro Campus) |
| **Module** | CI7000 Individual Project: Project Definition and Research Proposal |
| **Supervisor** | Dr. Lochandaka Ranathunga |
| **Submission date** | 05 December 2026 |
| **Project period** | 07 December 2026 to 20 August 2027 (final submission: 3rd week of August 2027) |
| **Word count** | ~3,950 words (excluding title page, contents, diagrams and references; target 3,000 to 4,000) |

# Abstract

Most micro, small and medium-sized enterprises (MSMEs) in Sri Lanka sell through Facebook posts, WhatsApp chats and follow-up emails rather than a dedicated web store, handling enquiries by hand. Sellers often miss leads during "price?" comment bursts, lose buyer context across apps, and give flat discounts without checking unit margins or Cash-on-Delivery (COD) Return-to-Origin (RTO) losses. Current marketing tools do not connect, while unrestricted large language model (LLM) chatbots can quote wrong prices or out-of-stock items, creating legal risk under Sri Lanka's Consumer Affairs Authority Act No. 9 of 2003.

This project will design, build and test a constraint-aware multi-agent AI system in LangGraph that matches buyer identities across Facebook, WhatsApp and email, personalises offers under delayed COD outcomes, and checks every outgoing message deterministically. Alongside the system, it introduces two algorithmic methods: (1) SafeCOD-TS, a factorised, delay-aware contextual Thompson Sampling design separating instant conversion from delayed COD delivery via a delay-inflated Lower Confidence Bound (LCB) safety mask; and (2) SV-Guard, a structured verification and bounded-repair guardrail backed by pre-checked multilingual templates that prevents violations on all extracted commercial claims by design, while measuring parser recall, false blocks and latency. Evaluation covers component benchmarks, two simulator variants, blinded trilingual human ratings and, after ethics approval, a two-week Shadow-to-Live trial on `modo.lk`, owned by the author.

# Glossary of terms

ACID: Atomicity, Consistency, Isolation, Durability

CAA: Consumer Affairs Authority (Sri Lanka)

COD: Cash on Delivery

COI: Conflict of Interest

DPIA: Data Protection Impact Assessment

DSR: Design Science Research

EM: Expectation-Maximisation

HNSW: Hierarchical Navigable Small World

IPS / DR: Inverse Propensity Scoring / Doubly Robust

LCB: Lower Confidence Bound

LLM: Large Language Model

MAS: Multi-Agent System

MSME: Micro, Small and Medium-sized Enterprise

NDCG: Normalised Discounted Cumulative Gain

OPE: Off-Policy Evaluation

PDPA: Personal Data Protection Act No. 9 of 2022 (Sri Lanka)

RTO: Return-to-Origin (refused COD parcel)

SafeCOD-TS: Safe COD-aware Thompson Sampling (Algorithm 1)

Singlish: Romanised Sinhala-English text

SKU: Stock-Keeping Unit

SV-Guard: Structured-Verification Guardrail (Algorithm 2)

TS: Thompson Sampling

# 1. Introduction and background

## 1.1 Introduction

Online shopping in Sri Lanka happens mostly through social media and chat. DataReportal (2026) estimates 14.9 million internet users (63.7%) and 9.93 million social media user identities (42.5%), with 9.05 million Facebook ad reach. Among 1,026 surveyed Sri Lankan MSMEs, 83% of online firms used Facebook apps and 30% marketed via WhatsApp (DAI, 2022). World Bank (2021) findings show many of these firms are youth- and female-led, losing ~40% of revenue during platform outages. Meanwhile, 52% of online shoppers prefer Cash on Delivery (COD), up from 48% previously (Daily Mirror, 2025). Sales therefore run from Facebook comments to WhatsApp chats and COD parcels confirmed as delivered or Return-to-Origin (RTO) 1 to 7 days later, all handled manually.

## 1.2 Background and motivation

Local buyers often type in mixed Sinhala and English using English letters ("Singlish"), which standard rule-based chatbots cannot understand properly. This project focuses on English, Sinhala and Singlish text; Tamil, images and voice notes are outside the scope. Earlier research looks at parts of this problem separately, but no reviewed study brings together real-time cross-channel identity matching, delay-aware factorised safe offer learning (SafeCOD-TS) and strict commercial verification (SV-Guard) for social commerce in developing markets (Section 3.7).

*Table 1: Stakeholders and expected benefits.*

| Stakeholder | Expected Benefit |
| :--- | :--- |
| Sri Lankan MSMEs | Automatic lead capture, slow-moving stock clearance and profit protection against COD RTO losses. |
| Sales operators | Unified customer profiles across channels, Shadow Mode review and automatic complaint or bulk-order escalation. |
| Consumers | Fast, accurate replies in English, Sinhala or Singlish without having to repeat details across apps. |
| AI researchers | Open benchmark and formal designs (SafeCOD-TS, SV-Guard) combining delayed safe bandits with deterministic guardrails. |

## 1.3 Problem in brief

Handling sales manually across several platforms leads to four connected issues:

1. Missed leads and slow-moving stock: when many buyers comment "price?" or "available da?" at the same time, slow replies cause sellers to lose customers to competitors, while slow-moving items do not get promoted.
2. Disconnected customer identities: separate social media schedulers, email tools and WhatsApp bots cannot tell that a Facebook commenter and a WhatsApp user are the same person, so the conversation context is lost.
3. Unprofitable discounts under delayed COD risk: flat discounts ignore how sensitive a customer is to price, the item's profit margin, and two-way COD RTO courier charges (outbound plus return fees). Standard contextual bandits fail here because COD delivery results arrive days later out of order and have bimodal variance.
4. Hallucinations and legal risk: unrestricted LLMs can invent fake discounts or quote wrong stock levels. In *Moffatt v. Air Canada* (2024), a tribunal held an airline responsible for a policy made up by its chatbot. In Sri Lanka, Sections 30 and 31 of the Consumer Affairs Authority (CAA) Act No. 9 of 2003 forbid misleading conduct and false claims, and Section 10 covers price-marking rules (Parliament of Sri Lanka, 2003).

## 1.4 Proposed solution

This project proposes a constraint-aware multi-agent AI system in LangGraph. It connects buyer identities across Facebook, WhatsApp and email, learns profit-safe offers under delayed COD outcomes using SafeCOD-TS, and checks every outgoing commercial claim with SV-Guard before the buyer sees it (Chapter 5). Four research questions guide this work:

* RQ1 (Identity): How accurately and quickly can a hybrid matcher (campaign referral tokens plus Fellegi-Sunter EM linkage with in-chat confirmation) match buyer identities across Facebook, WhatsApp and email in real time?
* RQ2 (Safe offer learning): Under 1 to 7 day COD delays and a shared Gate 1 safety mask, does SafeCOD-TS achieve lower safe-oracle cumulative regret and higher realised net profit than the Stage 2 bandit and fixed-discount baselines?
* RQ3 (Guardrails): How well does SV-Guard (dual-channel JSON checking, multilingual claim parsing against ACID snapshots, bounded repair and template fallback) reach high claim-extraction recall while keeping false blocks and latency low?
* RQ4 (Integrated system): Does the complete system beat a rule-based chatbot (`B1`) and an unconstrained LLM (`B2`) on net profit and blinded human-rated quality?

# 2. Aim and objectives

## 2.1 Aim

The aim is to design, build and evaluate a constraint-aware multi-agent AI system that automates Facebook, WhatsApp and email campaigns, matches customer identities across channels, recommends products from buyer embeddings, and learns profit-safe offers under delayed COD outcomes using `SafeCOD-TS` protected by `SV-Guard`.

## 2.2 Objectives

The objectives in Table 2 follow SMART criteria and build on the approved Project Registration Form (the updated title will be confirmed with the supervisor).

*Table 2: SMART objectives.*

| # | Objective (Specific) | Measurable Criterion | Achievability & Relevance | RQ | Deadline |
| :--- | :--- | :--- | :--- | :--- | :--- |
| O1 | Critical literature review and gap matrix. | $\ge 45$ sources (mostly peer-reviewed) reviewed and compared. | Grounds research gaps in published work. | All | 31 Jan 2027 |
| O2 | Data pipeline and dual-variant COD simulator. | Simulated conversion/uplift within $\pm 20\%$ relative error (or 95% CI) of Online Retail II, X5 RetailHero and Hillstrom. | Uses open datasets; avoids linear bias. | RQ2, RQ4 | 28 Feb 2027 |
| O3 | Lead & Identity (token + Splink) and Campaign Agents. | Pairwise F1 $\ge 0.90$ on 2,000 synthetic Sri Lankan profiles (+ Febrl); latency $< 1\text{ s}$; $\ge 95\%$ of 100 campaign drafts accurate before SV-Guard ($100\%$ after). | Uses tested Splink EM + signed tokens. | RQ1 | 04 Apr 2027 |
| O4 | SafeCOD-TS Offer Agent and `pgvector` Recommender. | SafeCOD-TS beats Stage 2 baselines in safe-oracle regret and net profit across 10 seeds in both simulators; NDCG@10 beats popularity/item-kNN. | Closed-form NumPy updates + OBP checks. | RQ2 | 06 Jun 2027 |
| O5 | SV-Guard, LangGraph integration and Singlish intent. | $0\%$ violations on extracted claims across $\ge 200$ adversarial cases (by design), parser recall $\ge 98\%$, false-block $\le 5\%$, latency $< 2\text{ s}$; intent macro-F1 $\ge 0.80$ on 300 local comments ($\kappa \ge 0.70$). | SQL checks + template fallback enforce safety; recall, false blocks, latency and F1 are measured. | RQ3 | 27 Jun 2027 |
| O6 | Simulation, blinded human study and two-week `modo.lk` pilot. | Wilcoxon tests ($\alpha = 0.05$) vs. B1/B2; 150 trilingual scenarios rated; pilot reports $N$, unedited-approval rate and violations (if unapproved by 18 Jul, met via simulation + blinded study). | Author owns `modo.lk`; COI controlled (Section 9.1). | RQ4 | 25 Jul 2027 |
| O7 | Dissertation and Dockerised repository. | Submitted with reproducible scripts and checksums. | Written step by step from March. | Aim | 20 Aug 2027 |

Enabling deliverables: (a) 2,000-profile synthetic Sri Lankan identity benchmark; (b) 300-comment annotated Singlish intent set (after ethics approval); (c) 200-case commercial adversarial suite; and (d) mock Meta, WhatsApp and SMTP adapters.

# 3. Literature review

## 3.1 Introduction

This chapter reviews five research areas behind the project: omnichannel retailing, LLM multi-agent systems, code-mixed intent detection and entity resolution, delayed safe contextual bandits, and commercial guardrails.

## 3.2 Omnichannel retailing and informal social commerce

Verhoef, Kannan and Inman (2015) describe omnichannel retailing as managing all customer touchpoints together to improve the shopping experience. That view assumes formal retailers with their own websites and shared CRM IDs. In Sri Lanka, MSMEs instead sell on third-party social platforms where each app keeps separate user IDs. Local studies report high social-commerce use (DAI, 2022; World Bank, 2021), but they do not offer a technical system for automating sales across channels.

## 3.3 LLM-based multi-agent systems

ReAct (Yao *et al.*, 2023) showed that combining step-by-step reasoning with tool calls cuts down unsupported claims. Most multi-agent benchmarks test coding tasks or synthetic chats rather than real sales workflows. In e-commerce, CRMAgent (Quan, Li and Chen, 2025) shows that four specialised agents beat single-prompt CRM templates, but it leaves out cross-channel identity matching, online offer learning and live stock checks. Sales automation therefore needs LLM reasoning paired with strict control graphs.

## 3.4 Code-mixed intent detection and entity resolution

For Romanised Sinhala-English ("Singlish"), Rathnayake *et al.* (2022) improved low-resource classification using multilingual adapters over XLM-RoBERTa (Conneau *et al.*, 2020), though without commercial purchase-intent classes (price enquiry, bargaining, complaint escalation).

Matching a Facebook commenter to a WhatsApp chat is an entity-resolution task. Fellegi and Sunter (1969) introduced probabilistic linkage, later updated in Splink with blocking and Expectation-Maximisation (EM) (Christen, 2012; Ministry of Justice, 2024). Neural and LLM matchers improve recall on messy text, but add latency, cost and opacity, which is risky when a wrong match leaks private orders. Because existing matchers run offline in batches, this project adapts Splink into a live chat matcher combining signed campaign tokens, high-precision EM fallback and in-chat buyer confirmation.

## 3.5 Conversational recommendation and delayed, safe contextual bandits

Conversational recommenders ask buyers about their preferences through chat (Jannach *et al.*, 2021), yet current LLM sales agents do not learn which discount gives the highest real net profit.

Standard contextual bandits such as LinUCB (Li *et al.*, 2010) and Linear Thompson Sampling (Agrawal and Goyal, 2013) assume rewards arrive immediately, have no per-round safety limits, and follow one linear model. Sri Lankan COD social commerce breaks all three assumptions:

1. Delayed feedback: order conversion happens immediately ($\tau = 0$), while COD delivery or RTO arrives 1 to 7 days later. Vernade *et al.* (2020) studied delayed, censored linear bandits (`OTFLinUCB`, `OTFLinTS`) with $\tilde{O}(d\sqrt{T})$ regret. Updating ridge matrices with a temporary reward $\hat{R}_t$ and overwriting it later corrupts $V_a$ and adds bias. Because RTOs happen after repeated delivery attempts, updating in arrival order also over-samples fast deliveries, which windowing fixes (Vernade *et al.*, 2020).
2. Per-order margin safety: ASOS's DISCO (Zhang *et al.*, 2024) enforces global budgets, while Amani, Alizadeh and Thrampoulidis (2019) proposed `Safe-LUCB` for per-round safety with instant feedback. MSMEs need every single order to stay above unit margin floors (with a slow-mover clearance band) and keep expected COD-adjusted profit non-negative.
3. Two-part reward: real profit equals conversion probability times delivery success rate, so a single scalar regression model is misspecified and noisy. Splitting conversion and delivery into two Bayesian heads, checked off-policy with Open Bandit Pipeline IPS/DR estimators (Saito *et al.*, 2021), removes temporary-reward bias and lowers variance.

## 3.6 Commercial guardrails and hallucination mitigation

Autoregressive LLMs are known to hallucinate (Huang *et al.*, 2023), and they can still miscalculate discounts or quote wrong stock even when using retrieval grounding. NeMo Guardrails (Rebedea *et al.*, 2023) focuses on toxicity and prompt injection rather than business rules. Given *Moffatt v. Air Canada* (2024) and Sri Lanka's CAA Act No. 9 of 2003, probabilistic LLM self-checks are not enough; we need deterministic claim checking against ACID database snapshots, with a template fallback.

## 3.7 Problem definition

*Table 3: Research gap synthesis comparing prior work against the five required capabilities.*

| Prior Work | Multi-Channel Campaigns | Real-Time Identity | Behaviour Recs | Delayed Safe Bandits | Deterministic Commercial Guardrails |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Quan, Li & Chen (2025) | ✓ | - | - | - | Partial |
| Jannach *et al.* (2021) | - | - | ✓ | - | - |
| Zhang *et al.* (2024) (DISCO) | - | - | - | Global budget, immediate | - |
| Vernade *et al.* (2020) | - | - | - | Delayed only | - |
| Amani *et al.* (2019) (Safe-LUCB) | - | - | - | Per-round safety, immediate | - |
| Fellegi & Sunter (1969); Christen (2012) | - | Batch only | - | - | - |
| Rebedea *et al.* (2023) (NeMo) | - | - | - | - | Safety/toxicity only |
| **Proposed (`SafeCOD-TS` + `SV-Guard`)** | **✓** | **✓ (Token+EM)** | **✓** | **✓ (Factorised, Delayed, Safe)** | **✓ (ACID + Fallback)** |

## 3.8 Summary

No reviewed study combines real-time cross-channel identity matching, delay-aware per-order safe offer learning and deterministic commercial verification for emerging-market social commerce. RQ1 to RQ4 address this gap.

# 4. Technology

*Table 4: Technology stack and justification.*

| Layer | Technology | Justification (Rejected Alternative) |
| :--- | :--- | :--- |
| Orchestration | LangGraph | Directed state graph enforces SV-Guard on every draft with checkpointed Shadow Mode. (*Rejected:* AutoGen's looser routing.) |
| LLM Gateway | LiteLLM (model-agnostic) | Avoids vendor lock-in and local GPU cost; Gemini, Claude and GPT tested on 50 trilingual messages. (*Rejected:* small local LLMs weak in Sinhala.) |
| Intent Classifier | Fine-tuned XLM-RoBERTa (Conneau *et al.*, 2020) | Fast ($<50\text{ ms}$) local code-mixed inference. (*Rejected:* zero-shot LLM per comment; kept as fallback.) |
| Identity Linkage | Tokens + Splink (EM) | Clear weights and unsupervised EM. (*Rejected:* neural/LLM matchers are slower and opaque.) |
| Database | PostgreSQL 16 + `pgvector` (HNSW) | Single ACID store for stock, unit costs, identities and embeddings. (*Rejected:* standalone Pinecone/Milvus.) |
| Bandits & OPE | Custom NumPy/SciPy + Open Bandit Pipeline | Full control of factorised delayed heads and LCB masking. (*Rejected:* Vowpal Wabbit.) |
| Channels & UI | Meta Graph, WhatsApp Cloud, SMTP; FastAPI + Streamlit | Policy-compliant APIs (no scrapers) plus Shadow Mode and kill-switch UI. |

# 5. Design

## 5.1 System architecture

Figure 1 shows the five-agent pipeline. The Campaign Agent posts slow-moving stock with signed referral tokens, the Lead & Identity Agent detects intent and links the buyer, the Recommendation Agent ranks products, the Offer Agent (SafeCOD-TS) picks a safe discount, and the Guardrail Agent (SV-Guard) checks every draft before sending. Courier delivery outcomes come back asynchronously.

```mermaid
flowchart LR
    A["Campaign Agent<br/>Slow-mover SKUs + ref tokens"] -.->|buyer replies| B["Lead & Identity Agent<br/>XLM-R Intent + Token / Splink EM"]
    B --> C["Recommendation Agent<br/>pgvector HNSW + Popularity Fallback"]
    C --> D["Offer Agent: SafeCOD-TS<br/>Dual-Head Delayed Bandit + Safety Mask"]
    D -->|"JSON payload + draft"| E["Guardrail Agent: SV-Guard<br/>Multilingual Parser + ACID SQL Check"]
    E -->|Pass| F(("Customer<br/>FB · WhatsApp · Email"))
    E -->|"Fail: Exact-Diff Repair (<=2)"| D
    E -->|"Fail >2: Verified Template"| F
    F -->|"Immediate Order (t=0)"| D
    F -.->|"Async Courier COD Webhook (t=1..7d)"| D
```

*Figure 1: Multi-agent LangGraph pipeline. Solid arrows show synchronous inbound flow; dashed arrows show outbound campaigns and asynchronous COD feedback.*

## 5.2 Hybrid identity resolution and recommendation

Outbound links include signed referral tokens (`ref_tok`) for exact matching. When there is no token, Splink scores normalised names and shared contact details: matches above $\tau_{\text{high}}$ link automatically, while pairs in $[\tau_{\text{low}}, \tau_{\text{high}})$ ask the buyer to confirm in chat. Implicit-feedback `pgvector` embeddings retrieve items bought by similar shoppers, with category popularity used for cold-start leads.

## 5.3 Algorithm 1: SafeCOD-TS

SafeCOD-TS (Factorised, Delay-Aware, Margin-Safe Contextual Thompson Sampling) extends delayed (Vernade *et al.*, 2020) and safe (Amani *et al.*, 2019) linear bandits using two separate Bayesian linear-Gaussian heads:

* Immediate Conversion Head ($\tau = 0$): $\theta_a^{\text{conv}} \sim \mathcal{N}(\mu_a^{\text{conv}}, \Sigma_a^{\text{conv}})$, updated as soon as an order is placed ($y_t^{\text{conv}} \in \{0,1\}$), with $\tilde{p}_{\text{conv}}(x_t, a) = \operatorname{clip}_{[0,1]}(x_t^\top \tilde{\theta}_a^{\text{conv}})$.
* Delayed Delivery Head ($\tau_t \in [1, 7]$ days): $\theta^{\text{del}} \sim \mathcal{N}(\mu^{\text{del}}, \Sigma^{\text{del}})$ over order features $\phi(x_t, a)$ (channel, basket value, offer type, prior orders, excluding delivery district). Pending orders wait in buffer $\mathcal{P}_t$ and update $(\mu^{\text{del}}, \Sigma^{\text{del}})$ only after their 7-day window closes (confirmed `DELIVERED`/`RTO` or timeout treated as RTO), avoiding arrival-order, temporary-reward and double-counting bias.
* Asymmetric Exploration-Safety Rule: sample $\tilde{\theta}_a^{\text{conv}}$ optimistically while computing a delay-inflated Lower Confidence Bound (LCB) on delivery completion:

$$\underline{p}_{\text{del}}(x_t, a) = \operatorname{clip}_{[0,1]}\!\left(\phi(x_t, a)^\top \mu^{\text{del}} - \beta_t \sqrt{1 + \frac{\gamma |\mathcal{P}_t|}{n_t + n_0}}\,\|\phi(x_t, a)\|_{\Sigma^{\text{del}}}\right)$$

where $n_t$ counts resolved delivery outcomes and $n_0 > 0$ regularises cold start, scaling caution with pending COD orders without biasing $\mu^{\text{del}}$.

* Dual-Gate Per-Order Safety Mask ($\mathcal{A}_t^{\text{safe}}$): let $m_{\text{unit}}(a) = P_{\text{sell}} - C_{\text{unit}} - D_a - F_t$ and $C_{\text{rto}} = F_{\text{out}} + F_{\text{ret}}$. An arm $a$ is allowed iff:

$$\mathcal{A}_t^{\text{safe}} = \left\{ a \in \mathcal{A} \;\middle|\; \text{stock}(i_t) > 0 \;\wedge\; m_{\text{unit}}(a) \ge m_{\min}(i_t, v_{30}) \;\wedge\; \underline{\Pi}(x_t, a) \ge 0 \right\}$$

where $m_{\min}(i_t, v_{30})$ relaxes to clearance floor $m_{\text{clr}}$ for slow movers ($v_{30} < \tau_{\text{slow}}$) and $\underline{\Pi}(x_t, a) = \underline{p}_{\text{del}}(x_t, a)\,m_{\text{unit}}(a) - (1 - \underline{p}_{\text{del}}(x_t, a))\,C_{\text{rto}}$. SafeCOD-TS selects $a_t = \arg\max_{a \in \mathcal{A}_t^{\text{safe}}} \tilde{p}_{\text{conv}}(x_t, a)\cdot \underline{\Pi}(x_t, a)$. If $\mathcal{A}_t^{\text{safe}} = \emptyset$, it offers `no_discount` when Gate 1 passes; otherwise it makes no offer (reports out-of-stock or passes to staff). Performance is measured by safe-oracle cumulative regret, $\sum_{t=1}^T (\max_{a \in \mathcal{A}_t^{\text{safe}*}} \mathbb{E}[R_t \mid x_t, a] - \mathbb{E}[R_t \mid x_t, a_t])$.

```mermaid
flowchart TD
    X["Context x_t & SKU i_t"] --> G1["Gate 1: Stock > 0 &<br/>Margin >= m_min(i_t, v_30)"]
    G1 --> DEL["Delayed Delivery Head (mu_del, Sigma_del)<br/>+ Pending Buffer P_t Inflation"]
    DEL --> G2["Gate 2: Pessimistic Profit<br/>Pi_LCB(x_t, a) >= 0"]
    G2 --> SAFE["Safe Arm Set A_safe"]
    CONV["Immediate Conversion Head<br/>Sample theta_conv ~ N(mu, Sigma)"] --> SEL["Select argmax p_conv_tilde * Pi_LCB"]
    SAFE --> SEL
    SEL --> ACT["Dispatch Offer a_t via SV-Guard"]
    ACT -->|"Immediate y_conv (t=0)"| CONV
    ACT -->|"If Ordered: Enqueue"| BUF["Pending Order Buffer P_t"]
    BUF -.->|"Window closed (t=7d)<br/>DELIVERED / RTO / timeout=RTO"| DEL
```

*Figure 2: SafeCOD-TS dual-head decision loop separating immediate conversion exploration from delayed COD delivery safety.*

## 5.4 Algorithm 2: SV-Guard

In SV-Guard (Structured Verification and Bounded-Repair Guardrail), offer drafts produce typed JSON (`arm_id`, `sku_id`, `quoted_price`, `discount_lkr`, `delivery_fee_lkr`, `message_text`). A deterministic multilingual parser (English, Sinhala `රු.`, Singlish `2.5k`/`rs 2500`/`10%`) pulls out price, discount, delivery-fee and stock claims from `message_text` and checks exact equality against the JSON payload and a read-committed PostgreSQL snapshot. Any mismatch returns a structured diff (`field`, `claimed`, `ground_truth`) for up to $K = 2$ LLM repair tries; if the second try fails, SV-Guard sends a pre-checked multilingual template instead. Zero violations hold by design for all parsed claims, while evaluation measures parser recall, false blocks, repair rate and latency. Complaints and bulk orders go directly to staff.

# 6. Resource requirement

Because no single dataset has cross-channel chats, margins and COD outcomes together, the project combines Online Retail II (Chen, 2019) for buyer/SKU embeddings (`pgvector`) and 30-day slow-mover velocity, X5 RetailHero and Hillstrom Email for channel uplift calibration, Starbucks Rewards (simulated) for offer-arm types, and Open Bandit Dataset (Saito *et al.*, 2021) for IPS/DR off-policy checks. Intent training uses Bitext, Rathnayake *et al.* (2022) and author-written Singlish dialogues, plus 300 dual-annotated `modo.lk` comments collected after ethics approval. Entity matching uses Febrl along with 2,000 synthetic Sri Lankan profiles containing transliteration and `+94`/`07x` noise. COD RTO rates (10%, 20%, 30%) and 1 to 7 day delays act as simulator settings, optionally tuned from anonymised `modo.lk` logs post-ethics. Live catalogue data and pilot traffic come from `modo.lk`, owned by the author (COI controlled in Section 9.1).

Hardware and service resources consist of a 16 GB RAM workstation, an 8GB Nvidia RTX 3060 GPU for XLM-RoBERTa fine-tuning, USD 20 to 50 in LLM API credits, Meta and WhatsApp Cloud test credentials, `modo.lk` webhooks and bi-weekly supervision.

# 7. Methodology

Following Design Science Research (Hevner *et al.*, 2004), work runs in two-week build-and-test sprints across four evaluation stages:

* Stage 1 (Components): identity precision, recall, F1 and latency; Singlish intent macro-F1 ($\kappa$); recommender Hit@10 and NDCG@10; SV-Guard parser recall, violation rate, false-block rate and latency on $\ge 200$ adversarial prompts; pre- and post-guardrail campaign accuracy.
* Stage 2 (Dual-variant simulation and ablations): linear and GBDT simulators run across 10 seeds and three RTO rates (10%, 20%, 30%) with 1 to 7 day delays. All learning policies share the Gate 1 mask. Baselines are `OTFLinTS` (Vernade *et al.*, 2020), `LinUCB`, provisional-reward `Linear TS`, $\varepsilon$-greedy, fixed 10% discount (`FD-10`), and unconstrained LLM (`B2`). Ablations remove: (i) factorisation, (ii) LCB, (iii) resolved-window updates, and (iv) pending-order inflation. Comparisons use paired Wilcoxon tests ($\alpha = 0.05$) and Open Bandit Pipeline IPS/DR checks.
* Stage 3 (Blinded human rating): 150 scenarios (50 English, 50 Sinhala, 50 Singlish) compare the full system against rule-based chatbot `B1` and unconstrained LLM `B2`. Two blinded raters (excluding the author) score 1 to 5 accuracy, helpfulness and language fit (Cohen's $\kappa$; Cohen, 1960); an LLM judge provides a secondary check.
* Stage 4 (Two-week `modo.lk` pilot, post-ethics): Week 1 runs in Shadow Mode with an independent reviewer (not the author). Week 2 automation starts only if $\ge 100$ drafts are reviewed, $\ge 90\%$ are approved without edits, and there are zero margin or stock violations, reported as operational validation ($N$, approval rate, violations).

# 8. Work plan

```mermaid
gantt
    title MSc Project Schedule (December 2026 – August 2027)
    dateFormat  YYYY-MM-DD
    axisFormat  %b
    section Foundation
    Literature review & gap matrix        :p1, 2026-12-07, 2027-01-31
    Ethics application & DPIA             :p1b, 2026-12-07, 2027-01-10
    Ethics approval target                :milestone, mE, 2027-03-28, 0d
    section Data & Simulation
    Data pipeline & dual simulator        :p2, 2027-01-04, 2027-02-28
    section Engineering
    Identity & Campaign Agents            :p3, 2027-02-01, 2027-04-04
    Interim viva                          :milestone, mI, 2027-04-24, 0d
    SafeCOD-TS & pgvector Recommender     :p4, 2027-03-08, 2027-06-06
    SV-Guard, LangGraph & local intent    :p5, 2027-04-26, 2027-06-27
    section Evaluation & Thesis
    Simulation & blinded human study      :p6, 2027-06-07, 2027-07-25
    Live modo.lk pilot (Shadow + Auto)    :p7, 2027-07-05, 2027-07-18
    Dissertation writing & Docker repo    :p8, 2027-03-01, 2027-08-13
    Final submission                      :milestone, m7, 2027-08-20, 0d
```

*Figure 3: Project Gantt chart (December 2026 to August 2027).*

Semester 2 taught modules run from February to early June 2027, so engineering goes at a part-time pace until June and full-time through August, keeping the last week as a buffer.

*Table 5: Milestones and deliverables.*

| Milestone | Date | Deliverable |
| :--- | :--- | :--- |
| M0 | 10 Jan 2027 | Ethics application and DPIA submitted. |
| M1 | 31 Jan 2027 | Literature review and gap matrix complete. |
| M2 | 28 Feb 2027 | Data pipeline and calibrated linear/GBDT simulator complete. |
| ME | 28 Mar 2027 | Ethics approval gate (before local data and pilot). |
| M3 | 04 Apr 2027 | Identity (token + Splink) and Campaign Agents benchmarked. |
| MI | Late Apr 2027 | Interim viva: simulator, identity and SafeCOD-TS prototype. |
| M4 | 06 Jun 2027 | SafeCOD-TS and `pgvector` Recommender benchmarked. |
| M5 | 27 Jun 2027 | SV-Guard red-teamed (200 cases); local intent evaluated. |
| M6 | 25 Jul 2027 | Simulation, blinded study and `modo.lk` pilot (05 to 18 Jul) complete. |
| M7 | 20 Aug 2027 | Dissertation and Docker repo submitted (viva: late Aug). |

*Table 6: Risks (L = likelihood, I = impact) and contingencies.*

| Risk | L | I | Mitigation & Contingency |
| :--- | :---: | :---: | :--- |
| Semester 2 workload (Feb to Jun) | H | M | Part-time pace until June; focus on Identity, SafeCOD-TS and SV-Guard; simplify Campaign/Recommender if needed. |
| Meta/WhatsApp API delay | H | M | Apply Week 1; build mock adapters; fall back to sandbox or email-only pilot. |
| Ethics delay past 28 Mar | M | H | Submit 10 Jan; shift pilot to 19 Jul to 01 Aug; if unapproved by 18 Jul, drop pilot/local comments and evaluate via simulation. |
| Low pilot traffic | M | M | Simulation and blinded study remain main evidence; report pilot $N$ openly. |
| Weak Singlish intent | M | M | Weak supervision, augmentation and confidence-gated LLM fallback. |
| Sim-to-real bias | M | H | Multi-dataset calibration, linear + GBDT simulators, RTO sweeps and OBP checks. |
| Privacy leakage | L | H | High-precision Splink thresholds, buyer confirmation, salted SHA-256 hashing and post-analysis log deletion. |

# 9. Discussion

## 9.1 Ethical, legal and safety considerations

Ethics and consent: ethics approval will be requested from the Kingston University / ESOFT Research Ethics Committee by 10 January 2027 (target: 28 March 2027). No live webhooks, `modo.lk` orders or comments will be touched before approval. Pilot buyers get clear AI disclosure and instant human handoff; annotators and raters give informed consent.

Conflict of interest (COI): owning `modo.lk` creates a commercial COI, which will be declared in the ethics form and dissertation. Four controls handle this: (1) independent reviewers or `modo.lk` staff (excluding the author) do Shadow Mode approvals and blinded ratings; (2) research logs are pseudonymised and kept separate from store operations; (3) pilot metrics run via a pre-locked script; and (4) null or negative findings are reported in full.

Sri Lanka PDPA compliance: Sri Lanka's Personal Data Protection Act No. 9 of 2022 (amended by Act No. 22 of 2025; Gazette No. 2498/16 brings Sections 2 and 3, Part I and Part III into effect on 1 January 2027) is handled prospectively through a lightweight DPIA (Parliament of Sri Lanka, 2022). Controls include data minimisation, opt-in outreach with instant opt-out, access and erasure support, profiling disclosure in `modo.lk`'s privacy notice, buyer-confirmed linkage and deletion of salted SHA-256 logs after verification.

Consumer protection, fairness and conduct: under Sri Lanka's Consumer Affairs Authority Act No. 9 of 2003 (Sections 10, 30 and 31; Parliament of Sri Lanka, 2003), SV-Guard checks price and stock claims against live database snapshots, bans fake scarcity and gives staff a Streamlit kill-switch. Gender, ethnicity, religion and delivery district are left out of SafeCOD-TS, with post-hoc fairness checks. Official Meta and WhatsApp APIs (24-hour window), dataset licences and the BCS Code of Conduct are followed, and any AI language editing is declared under university rules.

# References

Agrawal, S. and Goyal, N. (2013) 'Thompson sampling for contextual bandits with linear payoffs', *Proceedings of the 30th International Conference on Machine Learning (ICML)*, PMLR 28(3), pp. 127–135.

Amani, S., Alizadeh, M. and Thrampoulidis, C. (2019) 'Linear stochastic bandits under safety constraints', *Advances in Neural Information Processing Systems 32 (NeurIPS)*, pp. 9256–9266.

Chen, D. (2019) *Online Retail II* [Dataset]. UCI Machine Learning Repository. doi:10.24432/C5CG6D.

Christen, P. (2012) *Data matching: concepts and techniques for record linkage, entity resolution, and duplicate detection*. Berlin: Springer. doi:10.1007/978-3-642-31164-2.

Cohen, J. (1960) 'A coefficient of agreement for nominal scales', *Educational and Psychological Measurement*, 20(1), pp. 37–46.

Conneau, A. *et al.* (2020) 'Unsupervised cross-lingual representation learning at scale', *Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics (ACL)*, pp. 8440–8451.

DAI (2022) *Sri Lanka country brief: MSME digital adoption*. Available at: https://www.dai.com/uploads/sri-lanka-country-brief.pdf (Accessed: 30 November 2026).

Daily Mirror (2025) 'Sri Lankan online shoppers stick to cash on delivery amid digital payment hesitation', *Daily Mirror*, May. Available at: https://www.dailymirror.lk/breaking-news/Sri-Lankan-online-shoppers-stick-to-cash-on-delivery-amid-digital-payment-hesitation/108-307888 (Accessed: 30 November 2026).

DataReportal (2026) *Digital 2027: Sri Lanka*. Kepios. Available at: https://datareportal.com/reports/digital-2027-sri-lanka (Accessed: 30 November 2026).

Fellegi, I.P. and Sunter, A.B. (1969) 'A theory for record linkage', *Journal of the American Statistical Association*, 64(328), pp. 1183–1210.

Hevner, A.R., March, S.T., Park, J. and Ram, S. (2004) 'Design science in information systems research', *MIS Quarterly*, 28(1), pp. 75–105.

Huang, L. *et al.* (2023) 'A survey on hallucination in large language models: principles, taxonomy, challenges, and open questions', *arXiv preprint* arXiv:2311.05232.

Jannach, D., Manzoor, A., Cai, W. and Chen, L. (2021) 'A survey on conversational recommender systems', *ACM Computing Surveys*, 54(5), Article 105.

Li, L., Chu, W., Langford, J. and Schapire, R.E. (2010) 'A contextual-bandit approach to personalized news article recommendation', *Proceedings of the 19th International Conference on World Wide Web (WWW)*, pp. 661–670. doi:10.1145/1772690.1772758.

Ministry of Justice (2024) *Splink: fast, accurate and scalable probabilistic data linkage*. Available at: https://moj-analytical-services.github.io/splink (Accessed: 30 November 2026).

*Moffatt v. Air Canada* (2024) BCCRT 149. Civil Resolution Tribunal of British Columbia, 14 February.

Parliament of Sri Lanka (2003) *Consumer Affairs Authority Act, No. 9 of 2003*. Colombo: Government Publications Bureau.

Parliament of Sri Lanka (2022) *Personal Data Protection Act, No. 9 of 2022*. Colombo: Government Publications Bureau.

Quan, Y., Li, X. and Chen, Y. (2025) 'CRMAgent: a multi-agent LLM system for e-commerce CRM message template generation', *arXiv preprint* arXiv:2507.08325.

Rathnayake, H., Sumanapala, J., Rukshani, R. and Ranathunga, S. (2022) 'Adapter-based fine-tuning of pre-trained multilingual language models for code-mixed and code-switched text classification', *Knowledge and Information Systems*, 64, pp. 2639–2662. doi:10.1007/s10115-022-01698-1.

Rebedea, T., Dinu, R., Sreedhar, M., Parisien, C. and Cohen, J. (2023) 'NeMo Guardrails: a toolkit for controllable and safe LLM applications with programmable rails', *Proceedings of EMNLP 2023: System Demonstrations*, pp. 431–445.

Saito, Y., Aihara, S., Matsutani, M. and Narita, Y. (2021) 'Open bandit dataset and pipeline: towards realistic and reproducible off-policy evaluation', *NeurIPS 2021 Datasets and Benchmarks Track*.

Verhoef, P.C., Kannan, P.K. and Inman, J.J. (2015) 'From multi-channel retailing to omni-channel retailing: introduction to the special issue on multi-channel retailing', *Journal of Retailing*, 91(2), pp. 174–181.

Vernade, C., Carpentier, A., Lattimore, T., Zappella, G., Ermis, B. and Brückner, M. (2020) 'Linear bandits with stochastic delayed feedback', *Proceedings of the 37th International Conference on Machine Learning (ICML)*, PMLR 119, pp. 9712–9721.

World Bank (2021) *Social media for business in Sri Lanka: scoping study*. Washington, DC: World Bank. Available at: https://thedocs.worldbank.org/en/doc/2f814a0237cf9df413e70fd0036dda12-0310012021/related/Updated-SM-for-Business-SL-Harini.pdf (Accessed: 30 November 2026).

Yao, S. *et al.* (2023) 'ReAct: synergizing reasoning and acting in language models', *International Conference on Learning Representations (ICLR)*.

Zhang, J.S., Howson, B., Savva, P. and Loh, E. (2024) 'DISCO: an end-to-end bandit framework for personalised discount allocation', *Machine Learning and Knowledge Discovery in Databases (ECML PKDD 2024)*. Cham: Springer, pp. 33–49. doi:10.1007/978-3-031-70381-2_3.

# Appendices

Appendix A: Project Registration Form. The signed CI7000 Project Registration Form is submitted with this proposal as a separate PDF.
