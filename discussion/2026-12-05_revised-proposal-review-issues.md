# Revised Project Proposal එකේ තියෙන ගැටලු (Review)

- **Date:** 2026-12-05
- **Context:** `02-Dissertation/01-Proposal-and-Ethics/Project_Proposal.md`
- **Question:** "revised project proposal eke monawada thiyana getalu" (revised proposal එකේ තියෙන ගැටලු මොනවද?)

---

## සරල අදහස (Grade-5 analogy)

මේ proposal එක හරියට **එක ගෙයක් හදන්න මාස 5ක් තියෙද්දී, එකපාර ගෙවල් 5ක් (agents 5) + පාරක් (simulator) + ලයිට් පද්ධතියක් (live pilot) හදන්න plan කරනවා** වගේ. Plan එක ලස්සනයි, ලියලා තියෙන විදිහ හොඳයි — හැබැයි **කාලය, data, සහ test කරන ක්‍රමය (evaluation)** ගැන examiner කෙනෙක් ප්‍රශ්න කරන තැන් කිහිපයක් තියෙනවා.

```mermaid
mindmap
  root((Proposal ගැටලු))
    Scope
      Agents 5ක්
      RQs 6ක්
      මාස 5යි
    Evaluation
      Simulator text බලන්නේ නෑ
      Data රටවල් වෙනස්
      Starbucks data simulated
      Synthetic identity circular
    Ethics & Timeline
      Comments annotate කරන්නේ approval කලින්
      Pilot එකෙන් පස්සේ ලියන්න දවස් 7යි
    Feasibility
      FB/WA/Email අතර common fields අඩුයි
      Partner store නමක් නෑ
    Writing
      Words 5,700 vs 3,000-4,000
      Placeholders
      Dataset/tool citations නෑ
      arXiv 9ක්
```

---

## 1. Scope එක ලොකු වැඩියි (සියල්ලටම වඩා ලොකු ගැටලුව)

- Agents 5ක් + buyer simulator + Singlish corpus එකක් annotate කිරීම + synthetic identity dataset + red-team suite + live pilot — මේ සේරම **7 Dec 2026 – 30 Apr 2027** (මාස ~5) ඇතුලත.
- **Research Questions (RQs) 6ක්** — MSc එකකට 2–3ක් සාමාන්‍යයි. RQ6 ("click-through rate කීයද") research question එකක් නෙවෙයි, measurement එකක් විතරයි (baseline එකක් නෑ).
- **යෝජනාව:** core contribution එක තෝරගන්න (උදා: *identity resolution + constrained bandit + guardrail*). Campaign Agent / Recommendation Agent "supporting components" ලෙස සරල කරන්න.

## 2. Evaluation ක්‍රමයේ දුර්වලකම් (Methodology)

1. **Simulator එකට text තේරෙන්නේ නෑ.** Simulator එක model කරන්නේ `P(purchase | user, item, offer, channel)` — message එකේ භාෂාව / ගුණාත්මකභාවය නෙවෙයි. එතකොට **B1 (rule-based bot) vs B2 (unconstrained LLM)** වෙනස — ඒ කියන්නේ ප්‍රධාන වශයෙන් *භාෂා ගුණාත්මකභාවය* — simulation එකෙන් මනින්න බෑ. RQ5 උත්තර දෙන්න simulation එක ප්‍රමාණවත් නෑ.
2. **Starbucks dataset එක ඇත්ත data නෙවෙයි.** Udacity capstone dataset එක Starbucks app එකේ හැසිරීම *අනුකරණය කරපු (simulated)* data. Section 4.2/O2 එකේ එය "empirical benchmark" ලෙස ගන්නවා — simulator එකක් තවත් simulator එකකින් calibrate කරනවා වගේ.
3. **Sim-to-real gap:** UK (Online Retail II — wholesale giftware), Russia (X5), US (Hillstrom, Starbucks) data වලින් Sri Lankan Facebook/WhatsApp COD buyers ව calibrate කරන එක validity ගැටලුවක්. Risk table එකේ තියෙනවා, හැබැයි methodology එකේ justify කරලා නෑ.
4. **Circularity:** Simulator එකේ linear assumptions තිබුණොත් LinUCB/Linear TS ට වාසියි (model එකයි ලෝකයයි එකම හැඩය). Non-linear simulator variant එකක් දාන්න.
5. **Identity F1 ≥ 0.90 synthetic data මත:** ඔයාම noise හදලා ඔයාම match කරනවා — ප්‍රතිඵලය generator එක මත රඳා පවතිනවා. පොඩි real/partner sample එකක් හෝ Febrl results වෙනම report කරන්න.
6. **Recommendation:** RQ2 "pgvector retrieval" — pgvector කියන්නේ storage/index එකක්, method එකක් නෙවෙයි. Customer *behaviour* embeddings හදන්නේ කොහොමද? (`sentence-transformers` text model එකක් — behaviour වලට item2vec/matrix factorisation වගේ දෙයක් ඕනේ). Online Retail II එකේ conversation නැති නිසා "conversational" recommendation test වෙන්නේ නෑ.
7. **Pilot එක:** සති 2යි, store 1යි; COD return outcome එන්න දවස් ගණනක් යනවා — bandit එකට ඉගෙනගන්න feedback ගොඩක් එන්නේ නෑ. Shadow-mode gate (90% approve) එකට අවම draft ගණනක් (sample size) දාලා නෑ.

## 3. Ethics + Timeline ගැටුම්

- **Ethics approval target = 28 Feb**, හැබැයි **O3 (7 Feb)** එකට "300 local comments" held-out set එකක් + 500–1,000 annotated Sri Lankan comments ඕනේ. ඒ real people ගේ comments නම් **approval එකට කලින් collect/annotate කරන්න බෑ.** → Public/synthetic source එකක් කියන්න, නැත්නම් O3 date එක එහාට දාන්න.
- Annotate කරන්නේ කවුද? **Inter-annotator agreement (Cohen's κ)** ගැන කියලා නෑ.
- Pilot එක ඉවර වෙන්නේ **18 Apr**, writing ඉවර කරන්නේ **25 Apr** — pilot results analyse කරලා ලියන්න දවස් 7යි.
- Ethics committee — "Kingston University / ESOFT" — කුමන එකද කියලා පැහැදිලි කරන්න.

```mermaid
gantt
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section ගැටුම
    O3 - local comments ඕනේ :crit, 2027-01-04, 2027-02-07
    Ethics approval target  :milestone, 2027-02-28, 0d
    Pilot                   :2027-04-05, 2027-04-18
    Pilot ලියන්න ඉතුරු කාලය  :crit, 2027-04-18, 2027-04-25
```

## 4. Technical feasibility

- **Identity matching fields:** Facebook comment එකකින් ලැබෙන්නේ ගොඩක් වෙලාවට Page-scoped ID + නම විතරයි (ඒකටත් Meta App Review permissions ඕනේ); WhatsApp → phone + profile name; Email → email + name. පොදු field එක **නම විතරයි** — Sri Lankan නම් variations එක්ක Fellegi–Sunter weak වෙනවා. ඇත්ත වැඩේ කරන්නේ campaign tokens; probabilistic part එකට compare කරන fields table එකක් දාන්න.
- **Action mask vs Guardrail:** Clearance band එක "Guardrail Agent unlock කරනවා" කියනවා, හැබැයි offer එක තෝරන්නේ mask → bandit. Mask එකත් එම velocity rule එකම පාවිච්චි කරනවා කියලා නොකිව්වොත් bandit එකට clearance arms කවදාවත් තෝරන්න බෑ.
- **Fairness:** Delivery success model එකේ features වලට **district** ගියොත් එය ජාතිය/ආගම සඳහා proxy එකක් වෙන්න පුළුවන් (Sri Lanka context). Audit කරනවා විතරක් නෙවෙයි — feature එකක් ලෙස exclude/justify කරන්න.
- **Partner store** නම / letter of support නෑ — examiner කෙනෙක් feasibility ගැන අහයි.

## 5. ලිවීම / Format ගැටලු

- **Word count ~5,700** (Abstract → Section 6) — target **3,000–4,000**. ~1,700+ කපන්න ඕනේ (Lit review + tech table සංක්ෂිප්ත කරන්න).
- Placeholders: Submission date, Word count, Table of Contents.
- **O1 කියනවා ≥40 "predominantly peer-reviewed" sources** — references 39යි, ඒවායින් **arXiv preprints 9ක්**.
- **Citations නැති දේවල්:** datasets (Online Retail II, Starbucks, X5, Hillstrom, Open Bandit, Bitext, Febrl — CC BY license එකට attribution අනිවාර්යයි), tools (LangGraph, pgvector, HNSW — Malkov & Yashunin, XLM-R — Conneau *et al.*, Whisper), **DSR methodology** (Hevner *et al.* 2004; Peffers *et al.* 2007), BCS Code of Conduct.
- "Singlish under-explored" කියනවා, හැබැයි Sinhala–English code-mixing ගැන එක local paper එකක්වත් cite කරලා නෑ.
- TS "delayed feedback වලට resilient" claim එකට Chapelle & Li (2011) cite කරන එක හොඳයි.
- **PDPA:** 1 Jan 2027 gazette එකෙන් active වෙන්නේ Sections 2–3, Part I, Part III විතරයි. **Part II (data-subject rights)** සහ Part IV, VII තවම active නෑ — "data-subject rights support කරනවා" කියන තැන "voluntarily, ahead of Part II commencement" කියලා නිවැරදි කරන්න.

## Fact-check කළ දේවල් (හරි)

- DataReportal *Digital 2027: Sri Lanka* — 9.93M, 42.5% (Oct 2026) — හරි.
- Gazette 2498/16 (22 July 2026) → 1 Jan 2027 commencement; Amendment Act No. 22 of 2025 — හරි.

## Priority order (මුලින්ම හදන්න ඕනේ)

1. Scope + RQs අඩු කරන්න (6 → 3–4).
2. Simulator vs LLM-baseline ගැටලුව විසඳන්න (text-quality evaluation එකක් — human/LLM-judge — හෝ RQ5 pilot එකට සීමා කරන්න).
3. Ethics/O3 date ගැටුම.
4. Word count කපන්න + missing citations.

## Sources

- [DataReportal – Digital 2027: Sri Lanka](https://datareportal.com/reports/digital-2027-sri-lanka)
- [Starbucks offer dataset (Udacity capstone, simulated) – TDS](https://towardsdatascience.com/starbucks-offer-dataset-udacity-capstone-7b562843ff47)
- [Gazette Extraordinary 2498/16](https://documents.gov.lk/view/egz/2026/7/2498-16_E.pdf)
- [Daily FT – Data protection compliance regime takes effect on 1 Jan 2027](https://www.ft.lk/front-page/Data-protection-compliance-regime-takes-effect-on-1-Jan-2027/44-795776)
- [Daily Mirror – staggered PDPA rollout](https://www.dailymirror.lk/breaking-news/Legal-experts-flag-unique-compliance-landscape-in-staggered-PDPA-rollout/108-346685)

---

## Update (2026-12-05): Fixes applied

මේ review එකේ තිබුණු ගැටලු `02-Dissertation/01-Proposal-and-Ethics/Project_Proposal.md` එකට දාලා ඉවරයි:

- RQs 6 → 4.
- Simulation එකෙන් offer policies විතරක් compare කරනවා. භාෂාවේ ගුණාත්මකභාවය මනින්න human-rated evaluation stage එකක් එකතු කළා.
- Starbucks data simulated කියලා label කළා. Simulator එකට non-linear variant එකකුත් එකතු කළා.
- Ethics approval එකට කලින් local data ගන්නේ නෑ. Pilot එක 22 Mar – 4 Apr ට කලින් දැම්මා.
- Shared rule engine එක, identity fields, district exclusion පැහැදිලි කළා.
- PDPA phases නිවැරදි කළා. Citations 17ක් එකතු කළා. Words ~5,700 → ~4,000.
