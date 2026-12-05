# Research Topic Guide

**A Multi-Agent AI System for Omnichannel E-Commerce: Automating Social Media, Email and WhatsApp Campaigns with Customer Matching, Behaviour-Based Recommendations and Contextual Bandits**

| | |
|---|---|
| Course | MSc in Artificial Intelligence |
| Supervisor | Dr. Lochandaka Ranathunga |
| Status | Topic approved (signed registration form) |

---

## 1. The project in one paragraph

Small sellers in Sri Lanka mostly sell through Facebook, WhatsApp and email, not through a website. Today a person does all the work by hand: they post, answer "price?" comments, move the customer to WhatsApp and send follow-up emails. Leads get lost, and when a customer switches channels the business forgets what that customer was interested in. This project builds a **team of AI agents** that runs the whole journey, from campaign to lead to conversation to offer to sale. It **remembers the customer across channels**, **learns from past buyers** and **always protects the profit margin**.

---

## 2. The problem

| Pain point | What happens today |
|---|---|
| Manual work | Posting, replying and following up all take staff time. |
| Lost leads | "Price?" comments go unanswered or get a late reply. |
| Broken customer journey | A customer from Facebook arrives on WhatsApp and the context is lost, so the conversation starts from zero. |
| Tools that don't connect | One tool writes posts, another sends email, a basic chatbot replies. None of them share data. |
| No learning | The system doesn't use what past buyers did to decide what to suggest or offer. |
| Risky automation | A plain LLM chatbot can invent prices, offer out-of-stock items or give away too much discount. |

**Research gap:** Existing work looks at campaign generation, conversational recommenders or offer optimisation **separately**. No one has looked at an integrated multi-agent system that does all three across channels and respects business constraints (margin, stock), especially for a social-commerce market like Sri Lanka.

---

## 3. The proposed solution: five agents

```
           ┌──────────────────────────────┐
           │  1. Campaign Agent            │  creates & schedules FB / email /
           │     (prioritises slow stock)  │  WhatsApp campaigns
           └──────────────┬───────────────┘
                          │ comments, replies, clicks
                          ▼
           ┌──────────────────────────────┐
           │  2. Lead & Identity Agent     │  detects buying intent,
           │     (token + probabilistic)   │  links same person across channels
           └──────────────┬───────────────┘
                          │ unified customer profile + conversation
                          ▼
           ┌──────────────────────────────┐
           │  3. Recommendation Agent      │  finds similar past buyers
           │     (pgvector embeddings)     │  → suggests products
           └──────────────┬───────────────┘
                          │ candidate products + context
                          ▼
           ┌──────────────────────────────┐
           │  4. Offer Agent               │  contextual bandit picks offer
           │     (LinUCB / Thompson) + LLM │  LLM writes the reply
           └──────────────┬───────────────┘
                          │ draft message / campaign
                          ▼
           ┌──────────────────────────────┐
           │  5. Guardrail Agent           │  margin ≥ minimum? in stock?
           │                               │  facts correct? → send / block
           └──────────────┬───────────────┘
                          ▼
                 Customer (FB / Email / WhatsApp)
                          │
                          └── outcome (buy / no buy) ──► feeds back to bandit & history
```

### Agent 1: Campaign Agent
- Uses an LLM to write social posts, emails and WhatsApp broadcasts.
- Gives priority to **slow-moving stock** (inventory age, sales velocity).
- Adds a unique **reference token** (for example a code or tracked link) to each campaign so later replies can be traced back to it.

### Agent 2: Lead & Identity Agent
- **Intent detection:** classifies comments and replies, for example "price?", "available?", "just browsing".
- **Customer matching (identity resolution):**
  - *Deterministic:* the customer uses the reference token or link, which gives an exact match.
  - *Probabilistic fallback:* name, phone or email similarity, timing and product interest are combined into a match score, in the style of Fellegi–Sunter record linkage.
- Output: **one customer profile** across all channels.

### Agent 3: Recommendation Agent
- Turns conversations and purchase histories into **vector embeddings**.
- Stores them in **PostgreSQL + pgvector** and finds the *k* most similar past buyers.
- Suggests the products those similar buyers bought. This is behaviour-based collaborative filtering through similarity search.

### Agent 4: Offer Agent (contextual bandit)
- **Arms** are the possible offers: no offer, free delivery, 5% off, bundle, and so on.
- **Context** is the customer features, the product, the channel and the time.
- **Reward** is whether the customer bought (optionally weighted by profit).
- Algorithms: **LinUCB** or **Thompson Sampling**. Both balance *exploration* (trying new offers) and *exploitation* (using the best known offer).
- An LLM then writes a natural reply around the chosen offer.

### Agent 5: Guardrail Agent
Checks every outgoing message and campaign:
- Price after discount stays **at or above the minimum profit margin**.
- The product is **in stock**.
- The facts (price, specs, delivery) **match the database**, so no hallucinated information goes out.
- Messages that fail the checks are blocked or sent back for correction.

---

## 4. Key concepts to learn

| Concept | Why it matters here | Where to start |
|---|---|---|
| LLM multi-agent systems | The overall architecture: agents with roles that pass messages to each other | LangGraph / AutoGen / CrewAI docs, multi-agent survey papers |
| Identity resolution / record linkage | Linking one customer across channels | Fellegi & Sunter (1969), *A Theory for Record Linkage* |
| Text embeddings and vector search | Finding similar past buyers | pgvector docs, sentence-transformers |
| Conversational recommender systems | Recommending inside a chat | CRS survey papers (e.g. Jannach et al., 2021) |
| Contextual bandits | Choosing the best offer and learning online | Li et al. (2010), LinUCB; Agrawal & Goyal (2013), Thompson Sampling |
| Cumulative regret | The main metric for bandit performance | Lattimore & Szepesvári, *Bandit Algorithms* |
| LLM guardrails | Stopping hallucinations and rule violations | NeMo Guardrails, Guardrails AI, rule-based validators |

---

## 5. Evaluation plan

**Stage 1: Buyer simulator (offline)**
- Build simulated customers from public e-commerce datasets, for example *Olist Brazilian E-Commerce*, *RetailRocket* or *UCI Online Retail II*.
- Each simulated buyer has preferences and a price sensitivity, and buys or doesn't buy according to those.

**Stage 2: Live validation**
- Connect the system to an existing live e-commerce website and its channels to check the results on real customer data.

**Baselines to compare against**
1. A rule-based chatbot (fixed replies, fixed discount)
2. A standard LLM chatbot (no memory across channels, no bandit, no guardrails)

**Metrics**

| Metric | Measures |
|---|---|
| Matching accuracy (precision / recall / F1) | Agent 2, customer linking |
| Recommendation accuracy (Hit@k, Precision@k, NDCG) | Agent 3 |
| Cumulative regret | Agent 4, bandit learning |
| Conversion rate | The whole system |
| Profit margin / margin violations | Agent 5 and business value |

---

## 6. Objectives and what each one produces

| # | Objective | Deliverable |
|---|---|---|
| 1 | Review the literature on multi-agent LLMs, conversational recommenders and contextual bandits | Literature review chapter |
| 2 | Build the campaign agent and cross-channel identity linking | Agents 1 & 2 + matching evaluation |
| 3 | Build the similar-buyer recommender and the bandit offer selector | Agents 3 & 4 + regret / accuracy results |
| 4 | Implement the guardrail agent | Agent 5 + violation-rate results |
| 5 | Evaluate against the baselines (simulator + live site) | Evaluation chapter |

---

## 7. Suggested tech stack (initial idea)

| Layer | Option |
|---|---|
| Agent orchestration | LangGraph (Python) |
| LLM | Hosted API (e.g. Claude / GPT) or a local model |
| Database + vectors | PostgreSQL + pgvector |
| Bandit | Custom NumPy implementation of LinUCB / Thompson Sampling |
| Channels | Meta Graph API (Facebook), WhatsApp Business Cloud API, SMTP / email service |
| Backend | FastAPI |
| Dashboard | Streamlit or a simple React admin page |

---

## 8. What makes this research novel

1. **End-to-end integration:** campaign, lead, recommendation, offer and guardrail run in one agent pipeline, not as separate tools.
2. **Cross-channel memory:** the system keeps the customer's context when they move between Facebook, email and WhatsApp.
3. **Learning offers under business constraints:** the bandit optimises conversion and the guardrails enforce margin and stock.
4. **Local relevance:** it is designed for Sri Lanka's social-commerce selling pattern.

---

## 9. Risks and how to handle them

| Risk | Mitigation |
|---|---|
| Not enough real data | Start with the simulator; use the live site only for validation |
| Meta / WhatsApp API approval delays | Mock the channel adapters early; apply for API access early |
| Privacy of customer data | Anonymise data, get consent, follow Sri Lanka's PDPA (Personal Data Protection Act) |
| LLM cost | Cache responses; use smaller models for intent classification |
| Scope too large | Build the agents in order (1 → 5); a working core pipeline matters more than extra features |

---

## 10. Glossary

- **Agent:** an AI component with one role that can take actions and use tools.
- **Omnichannel:** one continuous customer experience across many channels.
- **Embedding:** a list of numbers that represents the meaning of a text or behaviour.
- **Contextual bandit:** an algorithm that picks one action using the current context, sees the reward and learns.
- **Regret:** the reward lost compared with always choosing the best action.
- **Guardrail:** a check that stops an AI output from breaking rules.
