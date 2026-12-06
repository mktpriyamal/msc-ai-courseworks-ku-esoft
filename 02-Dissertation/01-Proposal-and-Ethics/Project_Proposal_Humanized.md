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
| **Word count** | ~3,920 words (excluding title page, contents, diagrams and references; target 3,000 to 4,000) |

# Abstract

Most of Sri Lanka's Micro, Small and Medium Enterprises (MSMEs) conduct business primarily via Facebook posts, WhatsApp chats, and then follow-up with email communications as opposed to operating from physical store fronts. Business owners/operators manually manage all aspects of customer interaction. Operators of these MSMEs may experience loss of sales due to the "price?" comment bursts; loss of customer context when communicating with customers across multiple communication platforms; and the application of flat-rate discounts on products sold to customers, regardless of unit profit margin, or the loss associated with the return of cash-on-delivery (COD) items back to the seller, referred to as Return-to-Origin (RTO). There are numerous marketing applications available to business operators; however, each application operates independently of one another. Large Language Models (LLMs) used to create chatbots provide the potential for MSME operators to utilize LLM chatbots as a means to automate various functions of their businesses. However, if MSME operators allow LLM chatbots to operate without restraint, there is a risk that the chatbots could generate inaccurate pricing information or falsely represent product availability, thereby exposing MSME operators to liability pursuant to Sri Lanka's Consumer Affairs Authority Act No. 9 of 2003.

The purpose of this study is to develop, implement and assess an intelligent multi-agent AI system based on constraints in LangGraph, which can combine buyers' identity across Facebook, WhatsApp, and email, provide personalized offers while considering delayed COD outcomes, and verify outgoing messages in a deterministic manner. In addition to being able to integrate the systems together, there are two new algorithmic designs developed in this research: (1) SafeCOD-TS, a factorized, delay-aware contextual Thompson Sampling algorithm designed to decouple immediate conversions from delayed COD deliveries through the use of a delay-inflated lower confidence bound (LCB) safety mask; and (2) SV-Guard, a structured verification and bounded repair guardrail with verified multilingual template fallbacks to ensure that no violations occur for any parser extracted commercial claims, while also empirically assessing parser recall, false block rates, and latency. The evaluation of this study spans

# Glossary of terms

ACID: Atomicity, Consistency, Isolation, Durability (database transaction guarantees)

CAA: Consumer Affairs Authority (Sri Lanka)

COD: Cash on Delivery

COI: Conflict of Interest

DPIA: Data Protection Impact Assessment

DSR: Design Science Research

EM: Expectation-Maximisation

HNSW: Hierarchical Navigable Small World (vector index)

IPS / DR: Inverse Propensity Scoring / Doubly Robust (off-policy estimators)

LCB: Lower Confidence Bound

LLM: Large Language Model

MAS: Multi-Agent System

MSME: Micro, Small and Medium-sized Enterprise

NDCG: Normalised Discounted Cumulative Gain

OPE: Off-Policy Evaluation

PDPA: Personal Data Protection Act No. 9 of 2022 (Sri Lanka)

RAG: Retrieval-Augmented Generation

RTO: Return-to-Origin (refused COD parcel)

SafeCOD-TS: Safe COD-aware Thompson Sampling (proposed Algorithm 1)

Singlish: Romanised, code-mixed Sinhala-English text

SKU: Stock-Keeping Unit

SV-Guard: Structured-Verification Guardrail (proposed Algorithm 2)

TS: Thompson Sampling

# 1. Introduction and background

## 1.1 Introduction

The digital economy in Sri Lanka is social and conversational. According to DataReportal (2026), there are 14.9 million internet users in Sri Lanka (63.7% of the total population) and 9.93 million social media users (42.5%). Furthermore, Facebook Ads have been used to reach 9.05 million people. According to a survey conducted among 1,026 Sri Lankan MSMEs, 83% of the online business owners were using Facebook applications and 30% were using WhatsApp for marketing purposes (DAI, 2022). Additionally, World Bank (2021) data indicates that youth and women-owned businesses represent a larger percentage of MSMEs; however, platform disruptions reduce their revenue by approximately 40%. Regarding payment options, 52% of online shoppers reported that they would choose to pay via Cash on Delivery (COD) as opposed to the previously reported figure of 48% (Daily Mirror, 2025). Most sales begin when a customer leaves a comment on Facebook; then the seller negotiates with the customer via WhatsApp; finally, the sale concludes with a COD parcel delivered to the customer, and the seller receives confirmation within one to seven days as to whether the customer accepted the parcel or refused it and returned it to the seller. At present, most sellers are managing this process manually.

## 1.2 Background and motivation

Buyers frequently write in code-mixed Sinhala-English ("Singlish"), which rule-based chatbots handle poorly. This project covers English, Sinhala and Singlish text; Tamil, images and voice notes are outside scope. Prior studies tackle parts of this workflow in isolation, but none of the reviewed work combines real-time cross-channel identity resolution, delay-aware factorised safe offer learning (SafeCOD-TS) and deterministic commercial verification (SV-Guard) for emerging-market social commerce (Section 3.7).

*Table 1: Stakeholders and expected benefits.*

| Stakeholder | Expected Benefit |
| :--- | :--- |
| Sri Lankan MSMEs | Automated lead capture, slow-mover clearance and strict margin protection against COD RTO losses. |
| Sales operators | Unified cross-channel profiles, Shadow Mode approval and automatic complaint/bulk escalation. |
| Consumers | Instant, accurate English/Sinhala/Singlish replies with seamless cross-channel continuity. |
| AI researchers | Open benchmark and formal designs (SafeCOD-TS, SV-Guard) uniting delayed safe bandits with deterministic guardrails. |

## 1.3 Problem in brief

Running sales manually across several platforms leads to four connected problems:

1. Lead attrition and slow-mover stagnation: slow replies during comment bursts ("price?", "available da?") drive buyers to competitors, while slow-moving stock goes unpromoted.
2. Identity fragmentation: separate social schedulers, email tools and WhatsApp bots cannot connect a Facebook commenter to a later WhatsApp chat or email, so conversation context is lost.
3. Unprofitable discounting under delayed COD risk: flat discounts ignore buyer price sensitivity, unit margins and asymmetric COD RTO fees (outbound plus return courier charges). Standard contextual bandits struggle here because COD outcomes arrive asynchronously days later and show bimodal variance.
4. Hallucination and commercial liability: unconstrained LLMs can invent discounts or misquote stock. In *Moffatt v. Air Canada* (2024), a tribunal held a company liable for a policy fabricated by its chatbot. In Sri Lanka, Sections 30 and 31 of the Consumer Affairs Authority (CAA) Act No. 9 of 2003 prohibit misleading conduct and false representations, and Section 10 empowers price-marking directions (Parliament of Sri Lanka, 2003).

## 1.4 Proposed solution

This project proposes a constraint-aware multi-agent AI system built in LangGraph. It connects buyer identities across Facebook, WhatsApp and email, learns profit-safe offers under delayed COD outcomes with SafeCOD-TS, and verifies every outbound commercial claim with SV-Guard before the message reaches the buyer (Chapter 5). Four research questions guide the work:

* RQ1 (Identity): How accurately and quickly can a hybrid matcher (campaign referral tokens plus Fellegi-Sunter EM linkage with in-chat confirmation) resolve buyer identities across Facebook, WhatsApp and email in real time?
* RQ2 (Safe offer learning): Under 1 to 7 day COD delays and a shared Gate 1 safety mask, does SafeCOD-TS achieve lower safe-oracle cumulative regret and higher realised net profit than the Stage 2 bandit and fixed-discount baselines?
* RQ3 (Guardrails): How well does SV-Guard (dual-channel JSON verification, multilingual claim parsing against ACID snapshots, bounded repair and template fallback) reach high claim-extraction recall while keeping false blocks and latency low?
* RQ4 (Integrated system): Does the complete system outperform a rule-based chatbot (`B1`) and an unconstrained LLM (`B2`) on net profit and blinded human-rated quality?

# 2. Aim and objectives

## 2.1 Aim

The aim is to design, implement and evaluate a constraint-aware multi-agent AI system that automates Facebook, WhatsApp and email campaigns, resolves cross-channel identities, recommends products from buyer embeddings, and learns profit-safe offers under delayed COD outcomes through `SafeCOD-TS` protected by `SV-Guard`.

## 2.2 Objectives

The objectives in Table 2 follow SMART criteria and extend the approved Project Registration Form (with the refined title to be confirmed with the supervisor).

*Table 2: SMART objectives.*

| # | Objective (Specific) | Measurable Criterion | Achievability & Relevance | RQ | Deadline |
| :--- | :--- | :--- | :--- | :--- | :--- |
| O1 | Critical literature review and gap matrix. | $\ge 45$ sources (majority peer-reviewed) synthesised. | Grounds gaps in peer-reviewed corpora. | All | 31 Jan 2027 |
| O2 | Data pipeline and dual-variant COD simulator. | Simulated conversion/uplift within $\pm 20\%$ relative error (or 95% bootstrap CI) of Online Retail II, X5 RetailHero and Hillstrom. | Open datasets; avoids linear bias. | RQ2, RQ4 | 28 Feb 2027 |
| O3 | Lead & Identity (token + Splink) and Campaign Agents. | Pairwise F1 $\ge 0.90$ on 2,000 synthetic Sri Lankan profiles (+ Febrl); latency $< 1\text{ s}$; $\ge 95\%$ of 100 campaign drafts accurate before SV-Guard ($100\%$ after). | Proven Splink EM + signed tokens. | RQ1 | 04 Apr 2027 |
| O4 | SafeCOD-TS Offer Agent and `pgvector` Recommender. | SafeCOD-TS outperforms Stage 2 baselines in safe-oracle regret and net profit across 10 seeds in both simulators; NDCG@10 beats popularity/item-kNN. | Closed-form NumPy updates + OBP checks. | RQ2 | 06 Jun 2027 |
| O5 | SV-Guard, LangGraph integration and Singlish intent. | $0\%$ violations on extracted claims across $\ge 200$ adversarial cases (by design), parser recall $\ge 98\%$, false-block $\le 5\%$, latency $< 2\text{ s}$; intent macro-F1 $\ge 0.80$ on 300 local comments ($\kappa \ge 0.70$). | SQL assertions + template fallback enforce safety; recall, false blocks, latency and F1 are empirical. | RQ3 | 27 Jun 2027 |
| O6 | Simulation, blinded human study and two-week `modo.lk` pilot. | Wilcoxon tests ($\alpha = 0.05$) vs. B1/B2; 150 trilingual scenarios rated; pilot reports $N$, unedited-approval rate and violations (if unapproved by 18 Jul, met via simulation + blinded study). | Author owns `modo.lk`; COI controlled (Section 9.1). | RQ4 | 25 Jul 2027 |
| O7 | Dissertation and Dockerised repository. | Submitted with reproducible scripts and checksums. | Incremental writing from March. | Aim | 20 Aug 2027 |

Enabling deliverables: (a) a 2,000-profile synthetic Sri Lankan identity benchmark; (b) a 300-comment annotated Singlish intent set (post-ethics); (c) a 200-case commercial adversarial suite; and (d) mock Meta, WhatsApp and SMTP adapters.

# 3. Literature review

## 3.1 Introduction

This chapter reviews five areas relevant to the project: omnichannel retailing, LLM multi-agent systems, code-mixed intent detection and entity resolution, delayed safe contextual bandits, and commercial guardrails.

## 3.2 Omnichannel retailing and informal social commerce

Verhoef, Kannan and Inman (2015) define omnichannel retailing as coordinated touchpoint management aimed at improving the overall customer experience, while Neslin (2022) treats channel integration as a continuum. Both assume formal retailers that own web storefronts and maintain unified CRM IDs. Sri Lankan MSMEs operate differently, relying on third-party social platforms with separate, platform-scoped identifiers. Local studies document how widespread social commerce is (DAI, 2022; World Bank, 2021) and what drives its adoption (Rasaputhra *et al.*, 2024), but they do not propose a technical architecture for cross-channel automation.

## 3.3 LLM-based multi-agent systems

ReAct (Yao *et al.*, 2023) showed that interleaving reasoning with tool calls cuts down unsupported outputs. Recent surveys group LLM multi-agent systems (MAS) by role decomposition, memory and communication topology (Tran *et al.*, 2025; Yan *et al.*, 2025; Aratchige and Ilmini, 2025). Most MAS benchmarks, however, test coding or synthetic social tasks; few evaluate revenue-bearing workflows. In e-commerce, CRMAgent (Quan, Li and Chen, 2025) demonstrates that four specialised agents outperform single-prompt CRM templates, yet it leaves out cross-channel identity linkage, online incentive learning and live inventory checks. Effective role decomposition in commerce therefore needs LLM reasoning paired with deterministic control graphs.

## 3.4 Code-mixed intent detection and entity resolution

Purchase intent does not always match sentiment: complaints about delivery fees often signal that a buyer is close to ordering (Sharma and Shafiq, 2022). Early work on Romanised Sinhala-English ("Singlish") focused on language identification (Smith and Thayasivam, 2019). Chathuranga and Ranathunga (2021) found that capsule networks outperformed XLM-RoBERTa (Conneau *et al.*, 2020) on roughly 6,500 code-mixed samples, and Rathnayake *et al.* (2022) improved low-resource code-switched classification with multilingual adapters. Neither study targets commercial purchase-intent classes such as price enquiries, negotiation or complaint escalation.

Connecting a Facebook commenter to a WhatsApp conversation is an entity-resolution task. Fellegi and Sunter (1969) formulated probabilistic likelihood-ratio matching, later extended with blocking and Expectation-Maximisation (EM) parameter estimation (Christen, 2012) in Splink (Ministry of Justice, 2024). Neural matchers like Ditto (Li *et al.*, 2020) and LLM matchers (Peeters, Steiner and Bizer, 2025) improve recall on rich text, but they add latency, cost and opacity. That opacity is unacceptable when a wrong merge can expose private order records. Because both classical and neural matchers run offline in batches, this project adapts Splink into a real-time conversational matcher that pairs signed campaign tokens with a high-precision EM fallback and in-chat buyer confirmation.

## 3.5 Conversational recommendation and delayed, safe contextual bandits

Conversational recommenders gather buyer preferences through dialogue (Jannach *et al.*, 2021). LLM agents such as InteRecAgent (Huang *et al.*, 2023b), RecMind (Wang *et al.*, 2023) and Kim *et al.* (2025) choose which item or persuasion tactic to present, but they do not optimise which discount yields the highest realised net profit.

Contextual bandits handle sequential personalisation under partial feedback (Lattimore and Szepesvári, 2020). Standard methods like LinUCB (Li *et al.*, 2010) and Linear Thompson Sampling (LinTS; Chapelle and Li, 2011; Agrawal and Goyal, 2013; Russo *et al.*, 2018) assume that every reward arrives immediately, has no per-round safety constraint, and comes from a single linear model. Sri Lankan COD social commerce breaks all three assumptions:

1. Stochastic delayed feedback: conversion happens immediately ($\tau = 0$), whereas COD delivery or RTO arrives 1 to 7 days later. Vernade *et al.* (2020) formalised delayed, censored linear bandits (OTFLinUCB, OTFLinTS) with $\tilde{O}(d\sqrt{T})$ regret, and Zhou, Xu and Blanchet (2019) extended delay-adaptive learning to generalised linear bandits. Updating ridge matrices with a provisional reward $\hat{R}_t$ and overwriting it later corrupts $V_a$ and introduces misspecification bias. Because RTOs happen after repeated delivery attempts, arrival-order updates also over-sample fast deliveries, which windowing corrects (Vernade *et al.*, 2020).
2. Per-order margin safety: conservative bandits (Kazerouni *et al.*, 2017), Bandits with Knapsacks (Badanidiyuru, Kleinberg and Slivkins, 2013) and ASOS's DISCO (Zhang *et al.*, 2024) enforce global budgets. Amani, Alizadeh and Thrampoulidis (2019) proposed Safe-LUCB for per-round safety under immediate feedback. MSMEs need every individual order to meet unit margin floors (with a slow-mover clearance band) and maintain non-negative COD-risk-adjusted expected profit.
3. Mixed-process reward: realised profit is the product of conversion willingness and courier delivery completion, so single-scalar regression is misspecified and high-variance. Splitting conversion and delivery into two Bayesian heads removes provisional bias and cuts variance, and Open Bandit Pipeline IPS/DR estimators (Saito *et al.*, 2021) allow off-policy validation.

## 3.6 Commercial guardrails and hallucination mitigation

Autoregressive LLMs are prone to hallucination (Huang *et al.*, 2023a). Retrieval-Augmented Generation (Lewis *et al.*, 2020) improves grounding, but LLMs can still miscalculate discounts or quote wrong stock levels. NeMo Guardrails (Rebedea *et al.*, 2023) and the safeguards surveyed by Dong *et al.* (2024) target toxicity and prompt injection, leaving transactional commercial checks unaddressed. Given *Moffatt v. Air Canada* (2024) and Sri Lanka's CAA Act No. 9 of 2003, probabilistic LLM self-checks are not enough. Commercial replies require deterministic claim extraction verified against ACID database snapshots, backed by a template fallback.

## 3.7 Problem definition

*Table 3: Research gap synthesis comparing closest prior work against the five required capabilities.*

| Prior Work | Multi-Channel Campaigns | Real-Time Identity | Behaviour Recs | Delayed Safe Bandits | Deterministic Commercial Guardrails |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Quan, Li & Chen (2025) | ✓ | - | - | - | Partial |
| Huang *et al.* (2023b); Wang *et al.* (2023) | - | - | ✓ | - | - |
| Kim *et al.* (2025) | - | - | ✓ | Persuasion only | - |
| Zhang *et al.* (2024) (DISCO) | - | - | - | Global budget, immediate | - |
| Vernade *et al.* (2020); Zhou *et al.* (2019) | - | - | - | Delayed only | - |
| Amani *et al.* (2019) (Safe-LUCB) | - | - | - | Per-round safety, immediate | - |
| Fellegi & Sunter (1969); Peeters *et al.* (2025) | - | Batch only | - | - | - |
| Rebedea *et al.* (2023) (NeMo) | - | - | - | - | Safety/toxicity only |
| **Proposed (`SafeCOD-TS` + `SV-Guard`)** | **✓** | **✓ (Token+EM)** | **✓** | **✓ (Factorised, Delayed, Safe)** | **✓ (ACID + Fallback)** |

## 3.8 Summary

No reviewed study combines real-time cross-channel identity resolution, delay-aware per-order safe offer learning and deterministic commercial verification for emerging-market social commerce. RQ1 to RQ4 address this gap directly.

# 4. Technology

*Table 4: Technology stack and justification.*

| Layer | Technology | Justification (Rejected Alternative) |
| :--- | :--- | :--- |
| Orchestration | LangGraph (LangChain, 2025) | Directed state graph enforces SV-Guard on every draft with checkpointed Shadow Mode. (*Rejected:* AutoGen's looser routing.) |
| LLM Gateway | LiteLLM (model-agnostic) | Avoids vendor bias and local GPU cost; Gemini, Claude and GPT benchmarked on 50 trilingual messages before selection. (*Rejected:* small local LLMs weak in Sinhala.) |
| Intent Classifier | Fine-tuned XLM-RoBERTa (Conneau *et al.*, 2020) | Fast ($<50\text{ ms}$) local code-mixed inference. (*Rejected:* zero-shot LLM per comment; kept as baseline/fallback.) |
| Identity Linkage | Tokens + Splink (EM) | Transparent weights and unsupervised EM. (*Rejected:* Ditto and LLM matchers are slower and opaque.) |
| Database | PostgreSQL 16 + `pgvector` (Kane, 2025), HNSW (Malkov and Yashunin, 2020) | Single ACID store for stock, unit costs, identities and embeddings. (*Rejected:* standalone Pinecone/Milvus.) |
| Bandits & OPE | Custom NumPy/SciPy + Open Bandit Pipeline | Full control of factorised delayed heads and LCB masking. (*Rejected:* Vowpal Wabbit.) |
| Channels & UI | Meta Graph, WhatsApp Cloud, SMTP; FastAPI + Streamlit | Policy-compliant APIs (no unofficial scrapers) plus Shadow Mode and kill-switch UI. |

# 5. Design

## 5.1 System architecture

Figure 1 shows the five-agent pipeline. The Campaign Agent posts slow-moving stock with signed referral tokens. The Lead & Identity Agent classifies intent and links the buyer across channels. The Recommendation Agent ranks products, the Offer Agent (SafeCOD-TS) selects a safe discount, and the Guardrail Agent (SV-Guard) checks every draft before dispatch. Courier delivery outcomes return to the Offer Agent asynchronously.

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

Outbound links carry signed referral tokens (`ref_tok`) for deterministic matching. When no token is present, Splink scores normalised names and volunteered contact details: pairs above $\tau_{\text{high}}$ link automatically, while pairs in $[\tau_{\text{low}}, \tau_{\text{high}})$ prompt in-chat buyer confirmation. Implicit-feedback `pgvector` embeddings retrieve items bought by similar shoppers, with category popularity as a fallback for cold-start leads.

## 5.3 Algorithm 1: SafeCOD-TS

SafeCOD-TS (Factorised, Delay-Aware, Margin-Safe Contextual Thompson Sampling) extends delayed (Vernade *et al.*, 2020) and safe (Amani *et al.*, 2019) linear bandits. It uses two separate Bayesian linear-Gaussian heads:

* Immediate Conversion Head ($\tau = 0$): $\theta_a^{\text{conv}} \sim \mathcal{N}(\mu_a^{\text{conv}}, \Sigma_a^{\text{conv}})$, updated immediately on order placement ($y_t^{\text{conv}} \in \{0,1\}$), with sampled probability $\tilde{p}_{\text{conv}}(x_t, a) = \operatorname{clip}_{[0,1]}(x_t^\top \tilde{\theta}_a^{\text{conv}})$.

* Delayed Delivery Head ($\tau_t \in [1, 7]$ days): $\theta^{\text{del}} \sim \mathcal{N}(\mu^{\text{del}}, \Sigma^{\text{del}})$ over order features $\phi(x_t, a)$ (channel, basket value, offer type and prior orders, excluding delivery district). Pending orders wait in buffer $\mathcal{P}_t$ and update $(\mu^{\text{del}}, \Sigma^{\text{del}})$ only after their 7-day window closes (confirmed `DELIVERED`/`RTO` or timeout treated as RTO). This avoids arrival-order selection bias, provisional-reward bias and double-counting.

* Asymmetric Exploration-Safety Rule: sample $\tilde{\theta}_a^{\text{conv}}$ optimistically while computing a dimensionally consistent, delay-inflated Lower Confidence Bound (LCB) on delivery completion:

$$\underline{p}_{\text{del}}(x_t, a) = \operatorname{clip}_{[0,1]}\!\left(\phi(x_t, a)^\top \mu^{\text{del}} - \beta_t \sqrt{1 + \frac{\gamma |\mathcal{P}_t|}{n_t + n_0}}\,\|\phi(x_t, a)\|_{\Sigma^{\text{del}}}\right)$$

where $n_t$ counts resolved delivery outcomes and $n_0 > 0$ regularises cold start. Caution therefore scales with pending COD exposure without biasing $\mu^{\text{del}}$.

* Dual-Gate Per-Order Safety Mask ($\mathcal{A}_t^{\text{safe}}$): let $m_{\text{unit}}(a) = P_{\text{sell}} - C_{\text{unit}} - D_a - F_t$ and $C_{\text{rto}} = F_{\text{out}} + F_{\text{ret}}$. An arm $a$ is admissible if and only if:

$$\mathcal{A}_t^{\text{safe}} = \left\{ a \in \mathcal{A} \;\middle|\; \text{stock}(i_t) > 0 \;\wedge\; m_{\text{unit}}(a) \ge m_{\min}(i_t, v_{30}) \;\wedge\; \underline{\Pi}(x_t, a) \ge 0 \right\}$$

where $m_{\min}(i_t, v_{30})$ relaxes to clearance floor $m_{\text{clr}}$ for slow movers ($v_{30} < \tau_{\text{slow}}$) and $\underline{\Pi}(x_t, a) = \underline{p}_{\text{del}}(x_t, a)\,m_{\text{unit}}(a) - (1 - \underline{p}_{\text{del}}(x_t, a))\,C_{\text{rto}}$. SafeCOD-TS chooses $a_t = \arg\max_{a \in \mathcal{A}_t^{\text{safe}}} \tilde{p}_{\text{conv}}(x_t, a)\cdot \underline{\Pi}(x_t, a)$. If $\mathcal{A}_t^{\text{safe}} = \emptyset$, it offers `no_discount` when Gate 1 passes; otherwise it makes no offer and either reports out-of-stock or hands off to staff. Performance is measured via safe-oracle cumulative regret, $\sum_{t=1}^T (\max_{a \in \mathcal{A}_t^{\text{safe}*}} \mathbb{E}[R_t \mid x_t, a] - \mathbb{E}[R_t \mid x_t, a_t])$, against the true optimal safe arm.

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

In SV-Guard (Structured Verification and Bounded-Repair Guardrail), offer drafts emit typed JSON (`arm_id`, `sku_id`, `quoted_price`, `discount_lkr`, `delivery_fee_lkr`, `message_text`). A deterministic multilingual parser (English, Sinhala `රු.`, Singlish `2.5k`/`rs 2500`/`10%`) extracts price, discount, delivery-fee and stock claims from `message_text` and checks exact equality against both the JSON payload and a read-committed PostgreSQL snapshot. Any mismatch produces a structured diff (`field`, `claimed`, `ground_truth`) for up to $K = 2$ LLM repair attempts. If the second repair fails, SV-Guard sends a pre-verified multilingual template instead. Zero violations therefore hold by construction for all parser-extracted claims, while evaluation measures parser recall (missed-claim rate), false blocks, repair rate and latency empirically. Complaints and bulk requests escalate to staff.

# 6. Resource requirement

Because no single dataset covers cross-channel chats, margins and COD outcomes together, the project combines six sources. Online Retail II (Chen, 2019; CC BY 4.0) supplies buyer and SKU embeddings (`pgvector`) along with 30-day slow-mover velocity. X5 RetailHero (X5 Retail Group, 2019) and Hillstrom Email (Hillstrom, 2008) calibrate channel uplift, while Starbucks Rewards (Udacity, 2018; simulated) provides offer-arm types. Open Bandit Dataset (Saito *et al.*, 2021; CC BY 4.0) supports IPS/DR off-policy evaluation. For intent training, Bitext (Bitext, 2023), Rathnayake *et al.* (2022) and author-written Singlish dialogues are paired with 300 dual-annotated `modo.lk` comments collected after ethics approval. Entity matching uses Febrl (Christen, 2008) alongside 2,000 synthetic Sri Lankan profiles containing transliteration and `+94`/`07x` noise. COD RTO rates (10%, 20%, 30%) and 1 to 7 day delays act as simulator sensitivity parameters, optionally calibrated from anonymised `modo.lk` logs after ethics clearance. Live catalogue data and pilot traffic come from `modo.lk`, which the author owns (COI controls are detailed in Section 9.1).

Hardware and service resources consist of a 16 GB RAM workstation, an 8GB Nvidia RTX 3060 GPU for XLM-RoBERTa fine-tuning, USD 20 to 50 in LLM API credits, Meta and WhatsApp Cloud test credentials, `modo.lk` webhooks and bi-weekly supervision.

# 7. Methodology

The project follows Design Science Research (Hevner *et al.*, 2004; Peffers *et al.*, 2007) in two-week build-and-evaluate sprints across four evaluation stages:

* Stage 1 (Components): identity precision, recall, F1 and latency; Singlish intent macro-F1 ($\kappa$); recommender Hit@10 and NDCG@10; SV-Guard parser recall, violation rate, false-block rate and latency on $\ge 200$ adversarial prompts; and pre- and post-guardrail campaign accuracy.

* Stage 2 (Dual-variant simulation and ablations): linear and non-linear (GBDT) simulators run across 10 seeds and three RTO regimes (10%, 20%, 30%) with 1 to 7 day outcome-dependent delays. All learning policies share the Gate 1 hard mask to isolate learning quality. Canonical baselines are `OTFLinTS` (Vernade *et al.*, 2020), `LinUCB`, provisional-reward `Linear TS`, $\varepsilon$-greedy, fixed 10% discount (`FD-10`), and unconstrained LLM (`B2`). Ablations remove: (i) factorisation (single scalar reward), (ii) LCB (using the posterior mean), (iii) resolved-window updates (arrival-order), and (iv) pending-order inflation. Comparisons use paired Wilcoxon tests ($\alpha = 0.05$) and Open Bandit Pipeline IPS/DR checks.

* Stage 3 (Blinded human rating): 150 scenarios (50 English, 50 Sinhala, 50 Singlish) compare the full system against rule-based chatbot `B1` and unconstrained LLM `B2`. Two blinded raters (excluding the author) score responses on 1 to 5 scales for accuracy, helpfulness and language fit, with agreement measured via Cohen's $\kappa$ (Cohen, 1960). An LLM judge provides a secondary check.

* Stage 4 (Two-week `modo.lk` pilot, post-ethics): Week 1 runs in Shadow Mode with an independent reviewer (not the author). Week 2 automation starts only if at least 100 drafts are reviewed, unedited approval is $\ge 90\%$, and there are zero margin or stock violations. Results are reported as operational validation ($N$, approval rate, violations).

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

Semester 2 taught modules run from February to early June 2027, so engineering moves at a part-time pace during those months. June to August is full-time, leaving the final week before submission as a buffer.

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
| Semester 2 workload (Feb to Jun) | H | M | Part-time pace until June; prioritise core artefacts (Identity, SafeCOD-TS, SV-Guard); simplify Campaign/Recommender to templates/popularity if needed. |
| Meta/WhatsApp API delay | H | M | Apply Week 1; build mock adapters; fall back to sandbox or email-only pilot. |
| Ethics delay past 28 Mar | M | H | Submit 10 Jan; shift pilot to 19 Jul to 01 Aug; if unapproved by 18 Jul, drop pilot/local comments and evaluate on public code-mixed data + simulation. |
| Low pilot traffic | M | M | Simulation and blinded study remain primary evidence; report pilot $N$ openly. |
| Weak Singlish intent | M | M | Weak supervision, augmentation and confidence-gated LLM fallback. |
| Sim-to-real bias | M | H | Multi-dataset calibration, linear + GBDT simulators, RTO sweeps and OBP off-policy checks. |
| Privacy leakage | L | H | High-precision Splink thresholds, buyer confirmation, salted SHA-256 hashing and post-analysis log deletion. |

# 9. Discussion

## 9.1 Ethical, legal and safety considerations

Ethics and consent: ethics approval will be sought from the Kingston University / ESOFT Research Ethics Committee (confirmed with the supervisor) by 10 January 2027, with a target approval date of 28 March 2027. No live webhooks, `modo.lk` orders or comments will be accessed beforehand. Pilot buyers receive clear AI disclosure and instant human handoff, while annotators and raters give informed consent.

Conflict of interest (COI): owning `modo.lk` creates a commercial COI, which will be declared formally in the ethics application and dissertation. Four controls mitigate it: (1) independent reviewers or `modo.lk` staff (excluding the author) perform Shadow Mode approvals and blinded ratings; (2) research logs are pseudonymised and kept separate from business operations; (3) pilot metrics run through a pre-locked script; and (4) null or negative findings are reported in full.

Sri Lanka PDPA compliance: Sri Lanka's Personal Data Protection Act No. 9 of 2022, amended by Act No. 22 of 2025, takes effect in phases. Extraordinary Gazette No. 2498/16 brings Sections 2 and 3, Part I and Part III into force on 1 January 2027, while Parts II, IV and VII await later orders (Parliament of Sri Lanka, 2022, 2025; Government of Sri Lanka, 2026). The system prepares for full compliance through a lightweight Data Protection Impact Assessment (DPIA) covering data minimisation, opt-in outreach with immediate opt-out, access and erasure requests, profiling disclosure in `modo.lk`'s privacy notice, buyer-confirmed identity linkage and deletion of salted SHA-256 logs after verification.

Consumer protection, fairness and conduct: to comply with Sri Lanka's Consumer Affairs Authority Act No. 9 of 2003 (Sections 10, 30 and 31; Parliament of Sri Lanka, 2003), SV-Guard checks extracted price and stock claims against live database snapshots, bans artificial scarcity and gives operators a Streamlit kill-switch. Gender, ethnicity, religion and delivery district are excluded from SafeCOD-TS, backed by post-hoc equity audits. Official Meta and WhatsApp APIs (within the 24-hour window) and dataset licences are followed throughout. The work adheres to the BCS Code of Conduct (BCS, 2022), and any AI language editing will be declared under university rules.

# References

Agrawal, S. and Goyal, N. (2013) 'Thompson sampling for contextual bandits with linear payoffs', *Proceedings of the 30th International Conference on Machine Learning (ICML)*, PMLR 28(3), pp. 127–135.

Amani, S., Alizadeh, M. and Thrampoulidis, C. (2019) 'Linear stochastic bandits under safety constraints', *Advances in Neural Information Processing Systems 32 (NeurIPS)*, pp. 9256–9266.

Aratchige, R.M. and Ilmini, W.M.K.S. (2025) 'LLMs working in harmony: a survey on the technological aspects of building effective LLM-based multi agent systems', *arXiv preprint* arXiv:2504.01963.

Badanidiyuru, A., Kleinberg, R. and Slivkins, A. (2013) 'Bandits with knapsacks', *Proceedings of the 54th IEEE Symposium on Foundations of Computer Science (FOCS)*, pp. 207–216.

BCS (2022) *BCS Code of Conduct*. Swindon: BCS, The Chartered Institute for IT.

Bitext (2023) *Bitext customer support LLM chatbot training dataset*. Hugging Face. Available at: https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset (Accessed: 5 December 2026).

Chapelle, O. and Li, L. (2011) 'An empirical evaluation of Thompson sampling', *Advances in Neural Information Processing Systems 24 (NeurIPS)*, pp. 2249–2257.

Chathuranga, S. and Ranathunga, S. (2021) 'Classification of code-mixed text using capsule networks', *Proceedings of the International Conference on Recent Advances in Natural Language Processing (RANLP 2021)*, pp. 256–263.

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

Kazerouni, A., Ghavamzadeh, M., Abbasi-Yadkori, Y. and Van Roy, B. (2017) 'Conservative contextual linear bandits', *Advances in Neural Information Processing Systems 30 (NeurIPS)*, pp. 3910–3919.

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

Parliament of Sri Lanka (2003) *Consumer Affairs Authority Act, No. 9 of 2003*. Colombo: Government Publications Bureau.

Parliament of Sri Lanka (2022) *Personal Data Protection Act, No. 9 of 2022*. Colombo: Government Publications Bureau.

Parliament of Sri Lanka (2025) *Personal Data Protection (Amendment) Act, No. 22 of 2025*. Colombo: Government Publications Bureau.

Peeters, R., Steiner, A. and Bizer, C. (2025) 'Entity matching using large language models', *Proceedings of the 28th International Conference on Extending Database Technology (EDBT)*.

Peffers, K., Tuunanen, T., Rothenberger, M.A. and Chatterjee, S. (2007) 'A design science research methodology for information systems research', *Journal of Management Information Systems*, 24(3), pp. 45–77.

Quan, Y., Li, X. and Chen, Y. (2025) 'CRMAgent: a multi-agent LLM system for e-commerce CRM message template generation', *arXiv preprint* arXiv:2507.08325.

Rasaputhra, S., Peiris, V., Magallagoda, R., Panditasekara, C., Wisenthige, K. and Jayasuriya, N. (2024) 'Do technological, environmental and entrepreneurial factors affect social commerce adoption?', *Journal of Small Business and Enterprise Development*, 31(4), pp. 764–785. doi:10.1108/JSBED-09-2023-0420.

Rathnayake, H., Sumanapala, J., Rukshani, R. and Ranathunga, S. (2022) 'Adapter-based fine-tuning of pre-trained multilingual language models for code-mixed and code-switched text classification', *Knowledge and Information Systems*, 64, pp. 2639–2662. doi:10.1007/s10115-022-01698-1.

Rebedea, T., Dinu, R., Sreedhar, M., Parisien, C. and Cohen, J. (2023) 'NeMo Guardrails: a toolkit for controllable and safe LLM applications with programmable rails', *Proceedings of EMNLP 2023: System Demonstrations*, pp. 431–445.

Russo, D., Van Roy, B., Kazerouni, A., Osband, I. and Wen, Z. (2018) 'A tutorial on Thompson sampling', *Foundations and Trends in Machine Learning*, 11(1), pp. 1–96.

Saito, Y., Aihara, S., Matsutani, M. and Narita, Y. (2021) 'Open bandit dataset and pipeline: towards realistic and reproducible off-policy evaluation', *NeurIPS 2021 Datasets and Benchmarks Track*.

Sharma, A. and Shafiq, M.O. (2022) 'A comprehensive artificial intelligence based user intention assessment model from online reviews and social media', *Applied Artificial Intelligence*, 36(1), Article 2014193. doi:10.1080/08839514.2021.2014193.

Smith, I. and Thayasivam, U. (2019) 'Language detection in Sinhala-English code-mixed data', *Proceedings of the International Conference on Asian Language Processing (IALP 2019)*, pp. 228–233.

Tran, K.-T. *et al.* (2025) 'Multi-agent collaboration mechanisms: a survey of LLMs', *arXiv preprint* arXiv:2501.06322.

Udacity (2018) *Starbucks capstone challenge dataset (simulated)*. Udacity Data Scientist Nanodegree.

Verhoef, P.C., Kannan, P.K. and Inman, J.J. (2015) 'From multi-channel retailing to omni-channel retailing: introduction to the special issue on multi-channel retailing', *Journal of Retailing*, 91(2), pp. 174–181.

Vernade, C., Carpentier, A., Lattimore, T., Zappella, G., Ermis, B. and Brückner, M. (2020) 'Linear bandits with stochastic delayed feedback', *Proceedings of the 37th International Conference on Machine Learning (ICML)*, PMLR 119, pp. 9712–9721.

Wang, Y. *et al.* (2023) 'RecMind: large language model powered agent for recommendation', *arXiv preprint* arXiv:2308.14296.

World Bank (2021) *Social media for business in Sri Lanka: scoping study*. Washington, DC: World Bank. Available at: https://thedocs.worldbank.org/en/doc/2f814a0237cf9df413e70fd0036dda12-0310012021/related/Updated-SM-for-Business-SL-Harini.pdf (Accessed: 30 November 2026).

X5 Retail Group (2019) *X5 RetailHero uplift modelling dataset* [Dataset]. Available via scikit-uplift: https://www.uplift-modeling.com (Accessed: 5 December 2026).

Yan, B. *et al.* (2025) 'Beyond self-talk: a communication-centric survey of LLM-based multi-agent systems', *arXiv preprint* arXiv:2502.14321.

Yao, S. *et al.* (2023) 'ReAct: synergizing reasoning and acting in language models', *International Conference on Learning Representations (ICLR)*.

Zhang, J.S., Howson, B., Savva, P. and Loh, E. (2024) 'DISCO: an end-to-end bandit framework for personalised discount allocation', *Machine Learning and Knowledge Discovery in Databases (ECML PKDD 2024)*. Cham: Springer, pp. 33–49. doi:10.1007/978-3-031-70381-2_3.

Zhou, Z., Xu, R. and Blanchet, J. (2019) 'Learning in generalized linear contextual bandits with stochastic delays', *Advances in Neural Information Processing Systems 32 (NeurIPS)*, pp. 5197–5208.

# Appendices

Appendix A: Project Registration Form. The signed CI7000 Project Registration Form is submitted with this proposal as a separate PDF.
