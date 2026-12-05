# 05: Contextual Bandits for Offer Selection (Agent 4)

**Relevance:** Agent 4 chooses an **offer arm** (no offer / free delivery / 5% off / 10% off / bundle) given the **context** (customer, product, channel, time), observes the **reward** (purchase, optionally profit-weighted), and learns online. It uses **LinUCB** or **Thompson Sampling**, and the main metric is **cumulative regret**.

---

## 1. Key ideas

### The problem
At each round *t*: observe context x_t, choose arm a_t ∈ {1..K}, receive reward r_t ~ f(x_t, a_t), and only see the reward of the arm you chose (**partial / bandit feedback**).

**Cumulative regret** compares the reward you got with the best arm in hindsight:

```
R(T) = Σ_{t=1}^{T} [ r(x_t, a*_t) − r(x_t, a_t) ]
```
A good algorithm has *sub-linear* regret, which means it keeps learning. With a simulator you know a*_t, so you can compute regret exactly. This is why the simulator matters.

### LinUCB (disjoint model, Li et al. 2010)
Each arm *a* has a ridge-regression model with A_a = I + Σ x xᵀ and b_a = Σ r x.
```
θ̂_a = A_a⁻¹ b_a
p_a = θ̂_aᵀ x  +  α · sqrt( xᵀ A_a⁻¹ x )     ← mean + exploration bonus
choose argmax_a p_a ; update A_a += x xᵀ , b_a += r x
```
α controls exploration.

### Linear Thompson Sampling (Agrawal & Goyal 2013)
```
sample θ̃_a ~ N( θ̂_a , v² A_a⁻¹ ) for each arm ;  choose argmax_a θ̃_aᵀ x
```
It is often better in practice (Chapelle & Li 2011), and it handles delayed or batched feedback well. That matters here because purchases arrive hours later.

### Constraints: why this matters for your "margin" requirement
- **Conservative bandits:** guarantee (with high probability) that performance never drops below a **baseline policy**, e.g. the current fixed-discount rule. This is useful for convincing a real shop owner to switch it on.
- **Bandits with Knapsacks (BwK):** arms consume a limited **budget** (e.g. a total discount budget per month, or inventory).
- **Your design** puts hard constraints (margin floor, stock) in the **Guardrail / action mask** and soft goals in the **reward** (profit-weighted). This is simpler than a constrained bandit and easy to explain. Cite conservative bandits and BwK as related work and possible future work.

## 2. Core sources

### Foundations
| Source | Notes | Status |
|---|---|---|
| Li, L., Chu, W., Langford, J. & Schapire, R.E. (2010) *A Contextual-Bandit Approach to Personalized News Article Recommendation*. WWW 2010, pp. 661–670. doi:10.1145/1772690.1772758. arXiv:1003.0146 | **Introduces LinUCB.** 12.5% click lift over a context-free bandit on Yahoo! news. Also introduces offline **replay evaluation**. | ✅ |
| Agrawal, S. & Goyal, N. (2013) *Thompson Sampling for Contextual Bandits with Linear Payoffs*. ICML 2013 (PMLR 28). arXiv:1209.3352 | First theoretical guarantees for contextual TS. | ✅ (venue) / ⚠️ arXiv ID |
| Chapelle, O. & Li, L. (2011) *An Empirical Evaluation of Thompson Sampling*. NeurIPS 2011 | TS is competitive with or better than UCB in practice, including with delayed feedback. | ⚠️ verify |
| Russo, D., Van Roy, B., Kazerouni, A., Osband, I. & Wen, Z. (2018) *A Tutorial on Thompson Sampling*. *Foundations and Trends in ML*, 11(1), pp. 1–96. arXiv:1707.02038 | **Free and very readable.** Start here. | ✅ |
| Lattimore, T. & Szepesvári, C. (2020) *Bandit Algorithms*. Cambridge University Press. ISBN 9781108486828 | The reference textbook (regret, LinUCB/OFUL, TS). A free draft is on the authors' site (tor-lattimore.com/downloads/book/book.pdf). | ✅ (publisher) / ⚠️ free draft URL |
| Slivkins, A. (2019) *Introduction to Multi-Armed Bandits*. arXiv:1904.07272 | A free, shorter textbook. Covers BwK. | ✅ |
| Zhou, L. (2015) *A Survey on Contextual Multi-armed Bandits*. arXiv:1508.03326 | Survey. | ✅ |

### Constrained / safe bandits
| Source | Notes | Status |
|---|---|---|
| Kazerouni, A., Ghavamzadeh, M., Abbasi-Yadkori, Y. & Van Roy, B. (2017) *Conservative Contextual Linear Bandits*. NeurIPS 2017. arXiv:1611.06426 | **CLUCB**: play LinUCB only when it keeps performance ≥ (1−α)·baseline, otherwise play the baseline. | ✅ |
| Garcelon, E. et al. (2020) *Improved Algorithms for Conservative Exploration in Bandits*. AAAI 2020 | CLUCB2. | ✅ |
| Khezeli, K. & Bitar, E. (2020) *Safe Linear Stochastic Bandits*. AAAI 2020 | Per-round (stage-wise) safety constraints. Closer to a "never below margin" rule. | ✅ |
| Badanidiyuru, A., Kleinberg, R. & Slivkins, A. (2013/2018) *Bandits with Knapsacks*. FOCS 2013; JACM 2018. arXiv:1305.2545 | Budget/inventory-constrained bandits, with **dynamic pricing** as the flagship example. | ✅ |
| Agrawal, S., Devanur, N. & Li, L. (2016) *An efficient algorithm for contextual bandits with knapsacks*. COLT 2016. arXiv:1506.03374 | Contextual BwK. | ⚠️ verify |

### Bandits for discounts / coupons / retail (closest applied prior work)
| Source | Notes | Status |
|---|---|---|
| **DISCO**: *An End-to-End Bandit Framework for Personalised Discount Allocation* (ASOS, 2024). ECML-PKDD 2024. arXiv:2406.06433 | Thompson Sampling inside an **integer program for cost control**. Online A/B test: >1% basket-value gain. **The closest work to Agent 4. Must cite.** | ✅ |
| *Simulation-Based Benchmarking of RL Agents for Personalized Retail Promotions* (**RetailSynth**, 2024). arXiv:2405.10469 | Simulated shoppers. Bandit/RL agents choose coupons (discount ∈ [0,1)) to maximise revenue. **A template for your buyer simulator.** | ✅ |
| Atwi (2018) MIT thesis, *Exploration vs. exploitation in coupon personalization*. https://dspace.mit.edu/handle/1721.1/115729 | Offer allocation as a MAB, with real-time Bayesian inference. | ✅ |
| MIT DSpace, Bayesian bandit for online coupons. https://dspace.mit.edu/handle/1721.1/103204 | Exploration of coupon preferences vs short-term activation. | ✅ |

### Offline evaluation of bandits
| Source | Notes | Status |
|---|---|---|
| Saito, Y., Aihara, S., Matsutani, M. & Narita, Y. (2021) *Open Bandit Dataset and Pipeline: Towards Realistic and Reproducible Off-Policy Evaluation*. NeurIPS 2021 Datasets & Benchmarks. arXiv:2008.07146 | Real logged bandit data from **ZOZOTOWN** (fashion e-commerce) under Bernoulli TS and uniform random policies. The `obp` Python package has IPW / DR / DM estimators. **Use it to validate your bandit on real data.** | ✅ |

## 3. How it applies to this project

**Arms (example):** `{none, free_delivery, 5%, 10%, bundle_2for}`

**Context vector x (about 15–30 dims, one-hot + normalised):**
- customer: new/returning, recency, frequency, monetary (RFM), price-sensitivity estimate, intent class from Agent 2
- product: category, price band, margin %, stock age (slow-moving flag)
- channel: FB / WhatsApp / email
- time: weekday/weekend, hour bucket, payday-week flag (relevant in Sri Lanka)

**Reward options (an ablation in the thesis):**
1. Binary conversion r ∈ {0,1}
2. Profit-weighted r = 1[buy] · (price_after_offer − cost) / price_list

**Action masking:** before choosing, remove arms that break the margin floor or that are infeasible (e.g. free delivery to a remote district). This is where the Guardrail connects to the bandit.

**Experiments:**
- ε-greedy vs LinUCB vs LinTS vs fixed-discount baseline vs random
- Plot cumulative regret over T rounds (averaged over ≥10 seeds, with confidence bands)
- Conversion rate and total profit, margin-violation count (should be 0 with masking)
- Sensitivity: α (LinUCB), v (TS), reward type

## 4. Gaps / notes
- DISCO and RetailSynth optimise discounts **without a conversational layer or LLM**. LLM sales agents (CSales) persuade **without a learning offer policy**. Your Agent 4 **combines a bandit-chosen offer with LLM-written persuasion**. That combination is novel.
- Delayed rewards (purchase days later over WhatsApp) are a realistic issue. TS handles them well, so discuss it.
