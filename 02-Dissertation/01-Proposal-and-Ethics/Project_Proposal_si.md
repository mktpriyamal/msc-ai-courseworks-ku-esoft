> **සටහන:** මෙය `Project_Proposal.md` (English, submit කරන version එක) හි සරල සිංහල පරිවර්තනයයි. තේරුම් ගැනීමට පමණක් භාවිතා කරන්න. Submit කරන්නේ English version එකයි.

# Title Page (මුල් පිටුව)

| | |
|---|---|
| **Project title** | A Constraint-Aware Multi-Agent AI System for Omnichannel Social Commerce: Cross-Channel Customer Matching, Profit-Safe Offer Learning and Deterministic Guardrails across Facebook, WhatsApp and Email |
| **Student** | Thisara Priyamal |
| **Student ID** | K2703519 |
| **Programme** | MSc in Artificial Intelligence, Kingston University (ESOFT Metro Campus) |
| **Module** | Individual Project: Project Definition and Research Proposal |
| **Supervisor** | Dr. Lochandaka Ranathunga |
| **Submission date** | *[ඇතුළත් කරන්න]* |
| **Word count** | *[අවසන් සංස්කරණයෙන් පසු ඇතුළත් කරන්න; ඉලක්කය වචන 3,000–4,000, title page, contents සහ references හැර]* |

---

# Abstract (සාරාංශය)

ශ්‍රී ලංකාවේ කුඩා හා මධ්‍ය පරිමාණ ව්‍යාපාර (MSMEs) බොහොමයක් භාණ්ඩ විකුණන්නේ වෙබ් අඩවි හරහා නොව, Facebook posts, WhatsApp chats සහ ඉඳහිට යවන emails හරහායි. මේ වැඩේ තාමත් ගොඩක්ම කරන්නේ අතින් (manually). "price?" කියන comments වලට වෙළෙන්දා එකින් එක reply කරනවා. Public post එකක ඉඳන් private chat එකකට ගිය customer ගැන තොරතුරු නැති වෙනවා. ලාභ ආන්තිකය (unit margin) හෝ Cash-on-Delivery (COD) ආපසු එවීම් (returns) ගැන නොසිතා discounts දෙනවා. දැනට තියෙන AI tools එකිනෙකට සම්බන්ධ නැතුව වෙන වෙනම වැඩ කරනවා. සීමා නැති (unconstrained) LLM chatbots වලට බොරු මිල කියන්න හෝ stock නැති භාණ්ඩ පොරොන්දු වෙන්න පුළුවන්.

මේ project එකෙන් **සීමා ගැන දැනුවත් (constraint-aware) multi-agent system** එකක් design කරලා, හදලා, evaluate කරනවා. මේ system එක කරන්නේ:

* එකම buyer ගේ Facebook, WhatsApp සහ email සම්බන්ධතා එකට link කිරීම.
* COD delivery අවදානමත් ගණන් ගන්න ලාභ reward එකක් (delivery-risk-adjusted profit reward) මත train කරපු contextual bandits වලින් දෙන්න ඕනේ discount එක ඉගෙන ගැනීම.
* යවන හැම message එකක්ම live මිල, stock සහ margin නීති වලට අනුව check කිරීම.

ප්‍රධාන දායකත්වය (core contribution) කොටස් තුනක එකතුවයි: real-time identity resolution, ලාභය ආරක්ෂා කරන offer learning (profit-safe offer learning), සහ deterministic guardrails. Campaign generation සහ product recommendation උදව් කරන කොටස් (supporting components) පමණයි. මේ system එක පරීක්ෂා කරන්නේ ක්‍රම තුනකින්: calibrate කරපු buyer simulator එකක්, මිනිසුන් ලවා සංවාදවල ගුණාත්මකභාවය score කිරීම (human rating), සහ ethics approval ලැබුණොත් ලංකාවේ online store එකක සති දෙකක pilot එකක්. ඒක කරන්නේ කතුවරයාගේම online store එක වන modo.lk එකේ. Pilot එක පටන් ගන්නේ වෙළෙන්දා approve කරන Shadow Mode එකෙන්.

---

# 1. Introduction and Background (හැඳින්වීම සහ පසුබිම)

## 1.1 Motivation and Context (පසුබිම)

DataReportal (2026) අනුව ශ්‍රී ලංකාවේ social media user identities මිලියන 9.93ක් (ජනගහනයෙන් 42.5%) ඉන්නවා. ලංකාවේ MSMEs 1,026ක සමීක්ෂණයක (DAI, 2022) හැටියට online MSMEs වලින් 83%ක් කියලා තියෙනවා COVID-19 කාලේ Facebook apps තමන්ට අනුගත වෙන්න උදව් වුණා කියලා. 30%ක් customers ට market කරන්න WhatsApp පාවිච්චි කළා. World Bank (2021) අධ්‍යයනයට අනුව social-commerce ව්‍යාපාර වැඩි හරියක් කරන්නේ තරුණයන් සහ කාන්තාවන්. Platform එකක් නැවතුණු වෙලාවල ආදායම 40%කින් විතර අඩු වුණා. ඒ වගේම ලංකාවේ online ගැනුම්කරුවන්ගෙන් 52%ක් COD වලට කැමතියි (Daily Mirror, 2025). ඒ නිසා සාමාන්‍ය මිලදී ගැනීමක් වෙන්නේ Facebook comment එකකින් පටන් අරන්, WhatsApp එකේ කතා කරලා, COD order එකකින් ඉවර වෙන විදිහටයි. මේ හැම පියවරක්ම වගේ කරන්නේ අතින්.

## 1.2 Research Problem (පර්යේෂණ ගැටලුව)

Platforms කිහිපයක අතින් විකුණනකොට ගැටලු හතරක් එනවා:

1. **Leads නැති වෙනවා:** Comments ගොඩක් එකපාර එනකොට reply කරන්න පරක්කු වෙනවා. එතකොට buyers තරගකරුවන් ගාවට යනවා.
2. **Customer journey එක කැඩෙනවා:** දැනට තියෙන schedulers, email tools සහ auto-responders වලට comment කරපු කෙනාව එයාගේ WhatsApp chat එකට හෝ email reply එකට link කරන්න බෑ. ඒ නිසා කලින් කතා කරපු දේවල් (context) නැති වෙනවා.
3. **Discounts දෙන්නේ අනුමානෙට:** කාටද මොන incentive එකද වැඩ කරන්නේ කියලා නොදැන, COD cancellations සහ returns ගණන් නොගෙන වෙළෙන්දන් එකම discount එක හැමෝටම දෙනවා.
4. **සීමා නැති LLM chatbots ව්‍යාපාරයට අවදානම්:** ඒවාට මිල ගණන් හදලා කියන්න (hallucinate) හෝ අවසර නැති discounts වලට එකඟ වෙන්න පුළුවන්. *Moffatt v. Air Canada* (2024) නඩුවේදී, chatbot එක හදලා කියපු policy එකකට tribunal එක සමාගම වගකිව යුතුයි කියලා තීන්දු කළා.

Buyers ලියන්නේ සිංහල–English මිශ්‍ර (code-mixed) "Singlish" වලින්. Rule-based bots වලට ඒක හරියට තේරෙන්නේ නෑ. මේ project එක English, සිංහල සහ Singlish text ආවරණය කරනවා. දෙමළ, screenshots සහ voice notes මේ project එකට අයිති නෑ (out of scope).

කලින් පර්යේෂණ වලදී LLM copywriting, conversational recommendation, record linkage සහ bandit-based pricing වෙන වෙනම අධ්‍යයනය කරලා තියෙනවා. **කතුවරයා දන්නා තරමින්, informal social-commerce පරිසරයක cross-channel identity resolution සහ constraint-verified offer learning එකට ඒකාබද්ධ කරපු පර්යේෂණයක් නෑ** (Section 3.6).

## 1.3 Stakeholders and Benefits (පාර්ශ්වකරුවන් සහ ප්‍රතිලාභ)

| පාර්ශ්වකරු | ප්‍රතිලාභය |
| :--- | :--- |
| **MSME වෙළෙන්දන්** | අතින් කරන වැඩ අඩු වීම, ඉක්මන් replies, ලාභ ආන්තිකය ආරක්ෂා වීම. |
| **Sales staff** | හැම customer කෙනෙක් ගැනම platforms ඔක්කොම එකට පේන එක තැනක්, කලින් check කරපු reply drafts එක්ක. |
| **පාරිභෝගිකයන්** | ඉක්මන්, නිවැරදි උත්තර, Facebook, WhatsApp සහ email අතර පහසුවෙන් මාරු වෙන්න පුළුවන් වීම. |
| **පර්යේෂකයන්** | ඉගෙන ගන්න models (learned models) සහ නියත ව්‍යාපාරික නීති (deterministic business rules) එකතු කරපු, නැවත කරන්න පුළුවන් design එකක් සහ benchmark එකක්. |

## 1.4 Research Questions (පර්යේෂණ ප්‍රශ්න)

* **RQ1 (Identity):** Deterministic campaign tokens සහ probabilistic Fellegi–Sunter linkage එකතු කරපු hybrid matcher එකකට Facebook, WhatsApp සහ email අතර customer identities real time එකේ කොච්චර නිවැරදිව හඳුනාගන්න පුළුවන්ද?
* **RQ2 (Offers):** Margin සහ stock නීතිවලට ගැළපෙන offers වලට පමණක් සීමා කරලා, delivery-risk-adjusted profit reward එක මත train කරපු LinUCB සහ Linear Thompson Sampling, fixed-discount සහ ε-greedy policies වලට වඩා අඩු cumulative regret එකක් සහ වැඩි net profit එකක් ලබා දෙනවද?
* **RQ3 (Guardrails):** Deterministic guardrails (offer එක තෝරන්න කලින් කරන action masking සහ message එක හැදුවට පස්සේ කරන checking) margin, stock සහ factual වැරදි කොච්චර අඩු කරනවද? ඒකට වැරදියට block කිරීම් (false blocks) සහ ප්‍රමාදය (latency) අතින් ගෙවන මිල මොකක්ද?
* **RQ4 (Integrated system):** සම්පූර්ණ system එක rule-based chatbot එකකට සහ unconstrained LLM chatbot එකකට වඩා net profit සහ reply quality වැඩි කරනවද?

---

# 2. Aims and Objectives (අරමුණ සහ ඉලක්ක)

**අරමුණ (Aim):** Social-commerce සංවාද සහ campaigns automate කරන, platforms අතර එකම customer identity එකක් පවත්වාගන්න, සහ stock හෝ margin සීමා නොකඩ කුමන offers දෙන්නද කියලා ඉගෙන ගන්න constraint-aware multi-agent system එකක් design කිරීම, හැදීම සහ evaluate කිරීම.

| # | Objective | මනින නිර්ණායකය (Measurable criterion) | RQ | අවසන් දිනය |
| :--- | :--- | :--- | :--- | :--- |
| **O1** | Critical literature review එකක් සහ gap matrix එකක්. | Sources ≥ 40ක්, වැඩි හරියක් peer-reviewed. | සියල්ල | 2027 Jan 03 |
| **O2** | Data pipeline එකක් සහ parametric buyer simulator එකක්. | Simulate කරපු purchase සහ response rates, සැබෑ data benchmarks (Online Retail II, X5 RetailHero, Hillstrom) වලින් ±5 percentage points ඇතුළත. | RQ2, RQ4 | 2027 Jan 24 |
| **O3** | Lead & Identity Agent සහ Campaign Agent. | Synthetic profiles 2,000ක් මත identity pairwise F1 ≥ 0.90, Febrl dataset එකෙනුත් report කරනවා; median matching time < 1 s; generate කරපු campaigns 100න් ≥ 95%ක් මිල, stock සහ product තොරතුරු අතින් නිවැරදියි. | RQ1 | 2027 Feb 07 |
| **O4** | Offer Agent (bandits) සහ Recommendation Agent. | Simulator variants දෙකේදීම seeds 10ක් පුරා bandit regret එක fixed-discount සහ ε-greedy baselines වලට වඩා අඩුයි; recommender NDCG@10, popularity සහ item-similarity baselines එක්ක report කරනවා. | RQ2 | 2027 Mar 07 |
| **O5** | Guardrail Agent, LangGraph integration සහ local intent evaluation. | Adversarial cases ≥ 200ක් මත margin හෝ stock violations 0%; false-block rate ≤ 5%; එකතු වෙන median latency < 2 s; annotate කරපු local comments 300ක් මත intent macro-F1 ≥ 0.80 (Cohen's κ ≥ 0.70). | RQ3 | 2027 Mar 21 |
| **O6** | Simulation, human-rated evaluation සහ live pilot. | Baselines දෙකටම එරෙහිව effect sizes එක්ක paired Wilcoxon tests (α = 0.05); ethics approval ලැබුණොත් pilot එක සම්පූර්ණ කිරීම. | RQ4 | 2027 Apr 11 |
| **O7** | Dissertation එක සහ නැවත run කරන්න පුළුවන් (reproducible) repository එක. | Dockerised deployment scripts එක්ක submit කිරීම. | Aim | 2027 Apr 30 |

*මේ සංඛ්‍යාත්මක ඉලක්ක මුල් engineering targets පමණයි. ඒවා supervisor එක්ක එකඟ වෙලා, O2 ඉවර වුණාට පස්සේ නැවත calibrate කරනවා. මීට අමතරව හදන දේවල් (enabling deliverables): synthetic Sri Lankan cross-channel identity dataset එකක්, annotate කරපු Singlish purchase-intent test set එකක්, adversarial guardrail test suite එකක් සහ mock channel API adapters.*

---

# 3. Literature Review (සාහිත්‍ය විමර්ශනය)

## 3.1 Omnichannel Retailing and Informal Social Commerce

Verhoef, Kannan සහ Inman (2015) omnichannel retailing හඳුන්වන්නේ customer අත්දැකීම සම්පූර්ණයෙන්ම හොඳ කරන්න touchpoints එකට කළමනාකරණය කිරීම (synergetic management) ලෙසයි. Neslin (2022) අනුව channel integration කියන්නේ "තියෙනවා/නෑ" වගේ දෙයක් නෙවෙයි, ක්‍රමයෙන් වැඩි වෙන පරාසයක් (continuum). මේ දෙකම හිතන්නේ තමන්ගේම website සහ කඩ තියෙන retailer කෙනෙක් ගැනයි. ලංකාවේ MSMEs වැඩ කරන්නේ වෙනත් අයගේ platforms (third-party platforms) උඩ. එහිදී customer IDs එක් එක් platform එකට පමණක් සීමා වෙලා, වෙන් වෙලා (siloed) තියෙනවා. දේශීය අධ්‍යයන platform භාවිතය (DAI, 2022) සහ adoption එකට බලපාන හේතු (Rasaputhra *et al.*, 2024) විස්තර කරනවා. හැබැයි system architecture එකක් යෝජනා කරන්නේ නෑ.

## 3.2 LLM-Based Multi-Agent Systems

ReAct framework එක (Yao *et al.*, 2023) හිතීම (reasoning) සහ tool actions මාරුවෙන් මාරුවට කරනවා. Surveys මගින් multi-agent systems වර්ග කරලා තියෙන්නේ role specialisation, communication topology සහ memory අනුවයි (Tran *et al.*, 2025; Yan *et al.*, 2025; Aratchige and Ilmini, 2025). හැබැයි ගොඩක් evaluations කරලා තියෙන්නේ software හෝ simulated-social benchmarks වල, ආදායම උපයන workflows වල නෙවෙයි. CRMAgent (Quan, Li and Chen, 2025) පෙන්වනවා specialised agents හතරක් e-commerce message templates, single-prompt baselines වලට වඩා හොඳ කරනවා කියලා. හැබැයි ඒක identities resolve කරන්නේ නෑ, incentives personalise කරන්නේ නෑ, inventory එකට එරෙහිව තොරතුරු check කරන්නේත් නෑ. මේ project එක ඒ role decomposition එකම මුළු sales funnel එකටම පාවිච්චි කරලා, audit කරන්න පුළුවන් වෙන්න LLM reasoning එක deterministic modules එක්ක එකතු කරනවා.

## 3.3 Code-Mixed Intent Detection and Identity Resolution

මිලදී ගැනීමේ අදහස (purchase intent) sentiment එකට වඩා වෙනස්. උදාහරණයක් විදිහට delivery ගාස්තුව ගැන පැමිණිලි කරන කෙනෙකුට ගන්න ලොකු අදහසක් තියෙන්න පුළුවන් (Sharma and Shafiq, 2022). සිංහල–English code-mixed text ගැන language identification (Smith and Thayasivam, 2019) සහ classification පර්යේෂණ කරලා තියෙනවා. Chathuranga සහ Ranathunga (2021) වාර්තා කරනවා training samples 6,500ක් විතර එක්ක capsule-network classifier එකක් XLM-R (Conneau *et al.*, 2020) ට වඩා හොඳට වැඩ කළා කියලා. Rathnayake *et al.* (2022) code-mixed classification සඳහා multilingual models adapter-based fine-tuning කරලා තියෙනවා. මේ එකක්වත් commercial purchase intent ඉලක්ක කරලා නෑ.

Comment කරපු කෙනාව WhatsApp thread එකකට link කිරීම entity-resolution ගැටලුවක්. Fellegi සහ Sunter (1969) likelihood ratios පාවිච්චි කරලා record pairs වර්ග තුනකට බෙදනවා: matches, non-matches, සහ අවිනිශ්චිත (uncertain) pairs. ප්‍රායෝගික pipelines වලට standardisation, blocking සහ expectation–maximisation (EM) weight estimation එකතු වෙනවා (Christen, 2012). Splink (Ministry of Justice, 2024) මේවා implement කරනවා. Ditto (Li *et al.*, 2020) වගේ neural matchers සහ LLM matchers (Peeters, Steiner and Bizer, 2025) තොරතුරු ගොඩක් තියෙන records වලදී වඩා නිවැරදියි. හැබැයි ඒවා හෙමින් වැඩ කරනවා, ඇතුළේ වෙන දේ පේන්නේත් නෑ (opaque). සම්ප්‍රදායික linkage run වෙන්නේ offline batches වල. මේ project එක ඒක **real-time conversational linkage** එකකට අනුගත කරනවා. Campaign tokens වලින් deterministic matches ලැබෙනවා. අවිනිශ්චිත probabilistic matches buyer ගෙන්ම chat එකේදී confirm කරගන්නවා.

## 3.4 Recommendation and Contextual Bandits

Conversational recommender systems කරන්නේ සංවාදයක් හරහා කැමැත්ත අහගැනීමයි (Jannach *et al.*, 2021). InteRecAgent (Huang *et al.*, 2023b), RecMind (Wang *et al.*, 2023) සහ Kim *et al.* (2025) ගේ sales agent වගේ LLM-centred recommenders *කුමන භාණ්ඩයද* යෝජනා කරන්නේ කියලා තීරණය කරනවා. හැබැයි ලාභ සහිතව sale එක ඉවර කරන්න *කුමන discount එකද* ඕනේ කියලා ගණන් ගන්නේ නෑ.

Contextual bandits context features අනුව action එකක් තෝරනවා. ඉගෙන ගන්නේ තෝරපු arm එකේ reward එකෙන් පමණයි (Lattimore and Szepesvári, 2020). LinUCB (Li *et al.*, 2010) ridge regression එකට upper-confidence bounds එකතු කරනවා. Thompson Sampling ප්‍රායෝගිකව හොඳට වැඩ කරනවා, ප්‍රමාද වෙලා එන feedback එකත් දරාගන්නවා (Chapelle and Li, 2011; Agrawal and Goyal, 2013; Russo *et al.*, 2018). COD ප්‍රතිඵල offer එකෙන් දවස් ගණනකට පස්සේ එන නිසා මේක වැදගත්. ASOS හිදී Zhang *et al.* (2024) global budget එකක් යටතේ personalised discounts දෙන්න Thompson Sampling එකක් integer programme එකකට එකතු කළා. Conservative bandits (Kazerouni *et al.*, 2017) සහ bandits with knapsacks (Badanidiyuru, Kleinberg and Slivkins, 2013) constraints පාලනය කරන්නේ සමස්තයක් විදිහටයි (in aggregate). MSME එකකට ඕනේ **හැම order එකක්ම** margin floor එකට ගැළපෙන්නයි. ඒ නිසා මේ project එක offer එක තෝරන්න කලින් නීති කඩන offers ඉවත් කරනවා (mask), පස්සේ හැම draft message එකක්ම check කරනවා, සහ Open Bandit Pipeline (Saito *et al.*, 2021) එකෙන් policies off-policy validate කරනවා.

## 3.5 Guardrails and Commercial Factuality

Hallucination කියන්නේ autoregressive LLMs වල ස්වභාවයෙන්ම තියෙන දෙයක් (Huang *et al.*, 2023a). Retrieval-augmented generation (Lewis *et al.*, 2020) උදව් වුණත් models වලට තාමත් ඉලක්කම් වැරදියට කියන්න පුළුවන්. NeMo Guardrails (Rebedea *et al.*, 2023) සහ Dong *et al.* (2024) survey කරපු safeguards ප්‍රධාන වශයෙන් අවධානය යොමු කරන්නේ මාතෘකා ආරක්ෂාව (topical safety), toxicity සහ prompt injection ගැනයි. කියපු මිල database එකට ගැළපෙනවද වගේ commercial invariants ගැන අවධානය අඩුයි. මේ project එක හැම draft එකකින්ම structured claims උකහලා, යවන්න කලින් live data එක්ක deterministic විදිහට validate කරනවා.

## 3.6 Research Gap (පර්යේෂණ හිඩැස)

| අධ්‍යයනය | Campaigns | Real-time identity linkage | Recommendation | Learned offers | Business guardrails | Multi-channel |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Quan, Li & Chen (2025) | ✓ | – | – | – | අර්ධ වශයෙන් | අර්ධ වශයෙන් |
| Huang *et al.* (2023b); Wang *et al.* (2023) | – | – | ✓ | – | – | Chat පමණයි |
| Kim *et al.* (2025) | – | – | ✓ | Persuasion පමණයි | – | Chat පමණයි |
| Zhang *et al.* (2024) | – | – | – | ✓ | Global budget | – |
| Fellegi & Sunter (1969); Li *et al.* (2020) | – | Batch පමණයි | – | – | – | – |
| Rebedea *et al.* (2023) | – | – | – | – | Safety/toxicity | – |
| **යෝජිත system එක** | ✓ | **✓** | ✓ | **✓** | **✓ (margin, stock, facts)** | ✓ |

දැනට තියෙන පර්යේෂණ කුඩා ගැටලු (sub-problems) වෙන වෙනම විසඳනවා. මේ project එක ආමන්ත්‍රණය කරන හිඩැස තමයි නැගී එන වෙළඳපොළවල (emerging markets) social commerce සඳහා ඒවා ඒකාබද්ධ කිරීම. ඒකේ හරය identity resolution, profit-safe offer learning සහ guardrails.

---

# 4. Technologies and Resources (තාක්ෂණයන් සහ සම්පත්)

## 4.1 Technology Stack

| Layer එක | තාක්ෂණය | හේතුව (ප්‍රතික්ෂේප කළ විකල්පය) |
| :--- | :--- | :--- |
| Orchestration | **LangGraph** (LangChain, 2025) | Directed state graph එකක් නිසා හැම draft එකක්ම Guardrail Agent එක බලනවා කියන එක සහතිකයි. Checkpointing සහ human handoff support කරනවා. AutoGen වල conversational routing නිසා නියත පිළිවෙළක් සහතික කරන්න අමාරුයි. |
| Language model | **Claude API**, fallback එක GPT API | Local GPU එකක් ඕනේ නෑ. පාවිච්චියට ගන්න කලින් messages 50කින් Singlish ගුණාත්මකභාවය check කරනවා. Local LLMs සිංහල වලින් දුර්වල වෙයි කියලා බලාපොරොත්තු වෙනවා. |
| Intent classifier | Fine-tuned **XLM-RoBERTa** (Conneau *et al.*, 2020) | Code-mixed text මත ඉක්මන් local inference. Zero-shot LLM පාවිච්චි කරන්නේ baseline එකක් විදිහට සහ weak labelling සඳහා පමණයි. |
| Identity resolution | **Splink** හරහා Fellegi–Sunter | Unsupervised EM සහ පැහැදිලි match weights. Ditto audit කරන්න පුළුවන් linkage එකකට ඕනෑවට වඩා opaque. |
| Database | **PostgreSQL 16 + `pgvector`** (Kane, 2025), HNSW index (Malkov and Yashunin, 2020) | Inventory, customers සහ vectors සඳහා එකම ACID store එකක්. Pinecone සහ Milvus operational overhead එක වැඩි කරනවා. |
| Bandits | Custom **NumPy** LinUCB සහ Linear TS, Open Bandit Pipeline එක්ක | Per-arm masking එක සහ custom reward එක සම්පූර්ණයෙන් පාලනය කරන්න පුළුවන්. Vowpal Wabbit මේ වැඩේට අඩුවෙන් පැහැදිලියි (less transparent). |
| Channels | Meta Graph API, WhatsApp Business Cloud API, SMTP | නිල, policy වලට ගැළපෙන APIs. Unofficial WhatsApp libraries නිසා account ban වෙන්න පුළුවන්. |
| Backend සහ UI | **FastAPI** + **Streamlit** | Shadow Mode approval සහ handoff සඳහා සැහැල්ලු operator dashboard එකක්. |

## 4.2 Data Strategy (දත්ත උපාය මාර්ගය)

Cross-channel සංවාද, unit costs සහ COD ප්‍රතිඵල එකට තියෙන public dataset එකක් නෑ. ඒ නිසා මූලාශ්‍ර කිහිපයක් එකතු කරනවා:

* **Online Retail II** (Chen, 2019; CC BY 4.0): Recommender එක සඳහා user–item history සහ හෙමින් විකිණෙන (slow-moving) stock හොයන්න SKU sales velocity.
* **X5 RetailHero** (X5 Retail Group, 2019) සහ **Hillstrom email** (Hillstrom, 2008): SMS/messaging සහ email සඳහා සැබෑ response uplift data. Simulator එකේ channel parameters calibrate කරන්න පාවිච්චි කරනවා.
* **Starbucks Rewards offers** (Udacity, 2018): මේක *simulate කරපු* dataset එකක්. Offer වර්ග (BOGO, discount, informational) සැකසීමට පමණක් පාවිච්චි කරනවා. Calibration target එකක් විදිහට කවදාවත් පාවිච්චි කරන්නේ නෑ.
* **Open Bandit Dataset** (Saito *et al.*, 2021; CC BY 4.0): Off-policy evaluation (IPS සහ Doubly Robust estimators) සඳහා සැබෑ logged data.
* **Intent data**: Training සඳහා Bitext customer-support data (Bitext, 2023), Rathnayake *et al.* (2022) ගේ public සිංහල–English code-mixed corpus එක සහ කතුවරයා ලියපු Singlish purchase messages. modo.lk හි Facebook page එකෙන් comments 300ක held-out set එකක් **ethics approval ලැබුණාට පස්සේ පමණක්** එකතු කරලා, annotators දෙන්නෙක් label කරනවා.
* **Identity data**: Febrl (Christen, 2008) සහ synthetic Sri Lankan cross-channel profiles 2,000ක්. ඒවායේ යථාර්ථවාදී නම්, phone formats සහ handles වල වෙනස්කම් (noise) තියෙනවා.
* **COD outcomes**: Public මූලාශ්‍රයක් නෑ. Return rate එක simulator එකේ පැහැදිලි උපකල්පනයක් (assumption). ඒක low, medium සහ high scenarios තුනකට වෙනස් කරනවා. Ethics approval එකෙන් අවසර ලැබුණොත් විතරක් anonymised modo.lk order history එකෙන් නැවත calibrate කරනවා.
* **Pilot store (modo.lk)**: කතුවරයාගේම ශ්‍රී ලාංකික e-commerce store එක වන modo.lk හි catalogue එක, unit margins සහ pseudonymised pilot traffic. ඒ නිසා data සහ API access තුන්වන පාර්ශ්වයක් මත රඳා පවතින්නේ නෑ. ඒකෙන් ඇතිවෙන conflict of interest එක පාලනය කරන විදිහ Section 6 හි තියෙනවා.

## 4.3 Resources (සම්පත්)

Project එකට ඕනේ වෙන්නේ:

* 16 GB RAM workstation එකක්.
* Fine-tuning සඳහා USD 30ක් විතර cloud GPU කාලය.
* LLM API calls සඳහා USD 50–100ක්.
* Verified Meta business account එකක් සහ WhatsApp Business Cloud test number එකක්.
* modo.lk admin සහ webhook access.
* සති දෙකකට සැරයක් supervision.

---

# 5. Method and Workplan (ක්‍රමවේදය සහ වැඩ සැලැස්ම)

## 5.1 Methodology and Architecture (ක්‍රමවේදය සහ ගෘහ නිර්මාණය)

Project එක **Design Science Research** (Hevner *et al.*, 2004; Peffers *et al.*, 2007) ක්‍රමවේදය අනුගමනය කරනවා. ඒ කියන්නේ ගැටලුව හඳුනාගැනීම, design, build, demonstration සහ evaluation කියන පියවර සති දෙකේ sprints වලින් කරනවා. Agents හදන්නේ pipeline එකේ පිළිවෙළටම, ඒ නිසා මුල සිටම end-to-end skeleton එකක් run වෙනවා.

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

*Figure 1: LangGraph හි multi-agent pipeline එක. ඉරි කඩ (dashed) ඊතලයෙන් පෙන්වන්නේ outbound campaign එක. ඒක inbound සංවාද ප්‍රවාහයෙන් වෙනම දෙයක්.*

**Identity resolution.** Platforms එකින් එක දෙන fields වෙනස්:

* Facebook: page-scoped ID එකක් සහ display name එක.
* WhatsApp: phone number එක සහ profile name එක.
* Email: address එක සහ නම.

පොදු attribute එක ගොඩක් වෙලාවට නම විතරයි. ඒ නිසා ප්‍රධාන deterministic match එක ලැබෙන්නේ click-to-WhatsApp සහ email links වල තියෙන **campaign token** එකෙන්. Fallback එක විදිහට නම සහ buyer දීලා තියෙන phone/email මත Fellegi–Sunter scoring කරනවා. අවිනිශ්චිත matches කවදාවත් නිහඬව merge කරන්නේ නෑ. Agent එක buyer ගෙන් confirm කරන්න අහනවා.

**Recommendation.** User සහ item vectors purchase histories වලින් implicit-feedback matrix factorisation මගින් ඉගෙනගෙන `pgvector` එකේ ගබඩා කරනවා. පළමු වතාවට එන buyers ට category එකේ ජනප්‍රිය භාණ්ඩ (category-popularity ranking) පෙන්වනවා. Online Retail II එකේ සංවාද නැති නිසා මේ offline test එකෙන් මනින්නේ ranking quality එක විතරයි.

**Shared rule engine (පොදු නීති එන්ජිම).** Action mask එකයි Guardrail Agent එකයි දෙකම එකම rule engine එක call කරනවා. ඒ නිසා දෙකම එකම සීමා apply කරනවා. මේ engine එක margin floor එක සහ positive stock කියන නීති බලාත්මක කරනවා. ඒ වගේම පසුගිය දවස් 30 sales velocity එක අනුව හෙමින් විකිණෙන SKUs සඳහා කලින් අනුමත කරපු clearance band එකක් unlock කරනවා. ඒ නිසා bandit එකට clearance offers තෝරන්න පුළුවන්, Guardrail Agent එක ඒවා ආයෙත් verify කරනවා.

**Delivery-risk-adjusted reward.**
$$R_t = \begin{cases} P_{\text{sell}} - C_{\text{unit}} - D_t - F_t & \text{delivered} \\ -(F_{\text{out}} + F_{\text{ret}}) & \text{returned} \\ 0 & \text{no order} \end{cases}$$

මෙහි සංකේත තේරුම:

* $P_{\text{sell}}$: විකුණුම් මිල
* $C_{\text{unit}}$: unit cost එක
* $D_t$: discount එක
* $F_t$: වෙළෙන්දා දරන delivery වියදම
* $F_{\text{out}}$ සහ $F_{\text{ret}}$: යවන සහ ආපසු එවන delivery වියදම්

ප්‍රතිඵලය දැනගන්නකන් තාවකාලික reward එකක් $\hat{R}_t = \hat{P}_t(P_{\text{sell}} - C_{\text{unit}} - D_t - F_t) - (1-\hat{P}_t)(F_{\text{out}} + F_{\text{ret}})$ පාවිච්චි කරනවා. මෙහි $\hat{P}_t$ කියන්නේ delivery එක සාර්ථක වෙන්න තියෙන ඇස්තමේන්තුගත සම්භාවිතාවයි. වක්‍ර වෙනස්කම් කිරීම් (proxy discrimination) වළක්වන්න $\hat{P}_t$ පාවිච්චි කරන්නේ order-level features (channel, basket value, කලින් order history) පමණයි. **Delivery district එක ඉවත් කරලා තියෙනවා.**

**Human escalation (මිනිසෙකුට භාර දීම).** මෙන්න මේ අවස්ථා වලදී system එක සංවාදය මිනිසෙකුට භාර දෙනවා:

* Intent classifier එක message එකක් complaint එකක් විදිහට label කළොත්.
* Bulk හෝ custom order එකක් ඉල්ලුවොත්.
* Draft එකක් guardrail එකෙන් තුන් වතාවක් fail වුණොත්.

### Evaluation (ඇගයීම)

* **Stage 1, components:** Identity precision, recall, pairwise F1 සහ matching time; intent macro-F1; Hit@10 සහ NDCG@10; bandit cumulative regret සහ net profit; guardrail violation rate, false-block rate සහ latency; campaigns වල factual accuracy.
* **Stage 2, simulation:** Parametric simulator එකක් seeds 10ක් පුරා $P(\text{purchase} \mid \text{user}, \text{item}, \text{offer}, \text{channel})$ සහ COD returns model කරනවා. Linear bandits වලට අසාධාරණ වාසියක් නොලැබෙන්න **linear සහ non-linear (gradient-boosted) response variants දෙකම** පාවිච්චි කරනවා. Simulator එක message එකේ වචන model කරන්නේ නෑ. ඒ නිසා ඒකෙන් compare කරන්නේ **offer සහ guardrail policies** විතරයි. Compare කරන්නේ සම්පූර්ණ system එක, **B1** (fixed 10% discount එකක් දෙන rule-based bot), **B2** (තමන්ගේම discount තෝරන unconstrained LLM) සහ ablations. Paired Wilcoxon tests (α = 0.05) මගින් evaluate කරනවා.
* **Stage 3, response quality:** English, සිංහල සහ Singlish වලින් ලියපු buyer scenarios 150ක් සම්පූර්ණ system එක, B1 සහ B2 හරහා run කරනවා. Blinded raters දෙන්නෙක් factual accuracy, helpfulness සහ language fit 1–5 scale එකකින් score කරනවා. Cohen's κ (Cohen, 1960) එකත් report කරනවා. LLM judge එකක් පාවිච්චි කරන්නේ දෙවන check එකක් විදිහට පමණයි.
* **Stage 4, pilot (ethics approval ලැබුණොත් පමණයි):** පළමු සතිය **Shadow Mode** එකෙන් run වෙනවා. එතකොට කතුවරයා නොවන reviewer කෙනෙක් (modo.lk staff හෝ ස්වාධීන reviewer කෙනෙක්) drafts approve හෝ edit කරනවා. දෙවන සතියේ live automated replies වලට යන්නේ මේ කොන්දේසි තුනම සම්පූර්ණ වුණොත් විතරයි:
  * Drafts අඩුම තරමින් 100ක් review කරලා තිබීම.
  * ඒවායින් අඩුම තරමින් 90%ක් edit නොකර approve වෙලා තිබීම.
  * Margin හෝ stock violations එකක්වත් නොතිබීම.

  ප්‍රතිඵල report කරන්නේ statistical proof එකක් විදිහට නෙවෙයි, operational validation එකක් විදිහටයි.

## 5.2 Work Plan (වැඩ සැලැස්ම)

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

*Figure 2: Gantt chart එක. Writing ඉවර වෙන්න සති තුනකට කලින් pilot එක ඉවර වෙනවා.*

| Milestone | දිනය | ලබාදෙන දේ (Deliverable) |
| :--- | :--- | :--- |
| M1 | 2027 Jan 03 | Literature review එක ඉවරයි; ethics application එක submit කරලා. |
| M2 | 2027 Jan 24 | Data pipeline එක සහ simulator එක calibrate කරලා. |
| M3 | 2027 Feb 07 | Identity සහ Campaign Agents benchmark කරලා. |
| ME | 2027 Feb 28 | Ethics approval ඉලක්කය (local data එකතු කිරීමට සහ pilot එකට කලින් අනිවාර්යයි). |
| M4 | 2027 Mar 07 | Offer සහ Recommendation Agents evaluate කරලා. |
| M5 | 2027 Mar 21 | Guardrail Agent එක integrate කරලා, red-team කරලා; local intent set එක evaluate කරලා. |
| M6 | 2027 Apr 11 | Simulation, human-rated evaluation සහ pilot එක (Mar 22 – Apr 4) ඉවරයි. |
| M7 | 2027 Apr 30 | Dissertation එක සහ Docker repository එක submit කරලා. |

## 5.3 Risks (අවදානම්)

| අවදානම | L | I | අවම කිරීම (Mitigation) |
| :--- | :---: | :---: | :--- |
| Meta/WhatsApp approval ප්‍රමාද වීම | H | M | පළමු සතියේම apply කරනවා; mock webhook adapters හදනවා; sandbox numbers හෝ email-only pilot එකකට මාරු වෙනවා. |
| Ethics approval ප්‍රමාද වීම | M | H | Jan 3 ට කලින් submit කරනවා. Approval එක Mar 21 ට පස්සේ ආවොත් pilot එක Apr 5–18 ට මාරු කරනවා. Apr 4 වෙනකොටත් approval නැත්නම් pilot එකයි local intent set එකයි අතහැරලා, public code-mixed data මත intent evaluate කරනවා. |
| Pilot traffic අඩු වීම | M | M | Simulation සහ human-rated studies ප්‍රධාන සාක්ෂි ලෙස සලකනවා; pilot එකේ sample size එක විවෘතව report කරනවා. |
| Singlish intent accuracy දුර්වල වීම | M | M | Weak supervision සහ augmentation; අඩු confidence predictions සඳහා LLM fallback එකක්. |
| Scope එක ඉක්මවා යාම | M | H | Core agents (Identity, Offer, Guardrail) වලට ප්‍රමුඛත්වය. Campaign සහ Recommendation Agents templates සහ popularity ranking දක්වා සරල කරන්න පුළුවන්. Voice notes ඇතුළත් නෑ. |
| Sim-to-real bias | M | H | සැබෑ datasets කිහිපයක්, simulator variants දෙකක්, sensitivity analysis සහ Open Bandit Dataset මත off-policy checks. |
| Privacy incident එකක් | L | H | Salted hashing, high-precision linkage thresholds, encryption at rest, සහ ප්‍රතිඵල confirm වුණාට පස්සේ logs මකා දැමීම. |

---

# 6. Ethical, Legal and Safety Considerations (සදාචාරාත්මක, නීතිමය සහ ආරක්ෂක කරුණු)

**Ethics සහ කැමැත්ත (consent).** අදාළ Kingston University/ESOFT research ethics committee එකෙන් approval ඉල්ලනවා. කුමන committee එකද කියලා supervisor එක්ක confirm කරන්න ඕනේ. Application එක 2027 ජනවාරි 3 ට කලින් submit කරනවා. Approval ඉලක්කය පෙබරවාරි 28. Approval එකට කලින් live webhooks, modo.lk order data හෝ local comments කිසිවක් පාවිච්චි කරන්නේ නෑ. Pilot customers ට කියනවා එයාලා කතා කරන්නේ AI assistant කෙනෙක් එක්ක කියලා, ඕනෑම වෙලාවක මිනිසෙකුට මාරු වෙන්න පුළුවන් කියලත්. Human raters සහ annotators දැනුවත් කැමැත්ත (informed consent) දෙනවා.

**Conflict of interest (අවශ්‍යතා ගැටුම).** modo.lk හි අයිතිකරු සහ ක්‍රියාත්මක කරන්නා කතුවරයාමයි. ඒ නිසා එයා researcher වගේම ප්‍රතිඵල වලින් වාණිජ ප්‍රතිලාභ ලබන කෙනෙකුත් වෙනවා. මේක ethics application එකේ සහ dissertation එකේ ප්‍රකාශ කරනවා. Bias අඩු කරන්න මේ පියවර ගන්නවා:

* Shadow Mode approver සහ human raters කතුවරයා නොවන අය (modo.lk staff හෝ ස්වාධීන reviewers).
* Customer data research සඳහා පාවිච්චි කරන්නේ approve කරපු protocol එක යටතේ, pseudonymised ආකාරයෙන් පමණයි. ඒවා සාමාන්‍ය ව්‍යාපාරික කටයුතු වලින් වෙන් කරලා තියනවා.
* Pilot metrics ගණනය කරන්නේ pilot එකට කලින් fix කරපු script එකකින්.
* Null හෝ negative ප්‍රතිඵලත් සම්පූර්ණයෙන් report කරනවා.

**දත්ත ආරක්ෂාව (Data protection).** ශ්‍රී ලංකාවේ Personal Data Protection Act, No. 9 of 2022 (Act No. 22 of 2025 මගින් සංශෝධිත) අදියර වශයෙන් (in phases) ක්‍රියාත්මක වෙනවා. Gazette No. 2498/16 මගින් Sections 2 සහ 3, Part I සහ Part III (processing principles සහ controller/processor වගකීම්) **2027 ජනවාරි 1** සිට බලාත්මක වෙනවා. Parts II, IV සහ VII ක්‍රියාත්මක වෙන්න පසු නියෝග (orders) එනකන් ඉන්න ඕනේ (Government of Sri Lanka, 2026). එහෙම වුණත් design එක මුළු Act එකම අනුගමනය කරනවා:

* **Data minimisation:** Orders සහ linkage සඳහා ඕනේ fields විතරක් එකතු කරනවා.
* **Outreach:** Promotions යවන්නේ තමන්ම සම්බන්ධ වුණ හෝ opt-in වුණ buyers ට විතරයි, වහාම opt-out වෙන්න අවස්ථාව එක්ක. මේක Part IV එකට කලින්ම සූදානම් වීමක්.
* **Data-subject rights:** Unified records නිසා access, correction සහ erasure කරන්න පුළුවන්. මේක Part II එකට කලින්ම සූදානම් වීමක්.
* **Profiling disclosure:** Cross-channel linkage කියන්නේ profiling එකක් නිසා ඒක modo.lk හි privacy notice එකේ හෙළි කරනවා.
* **Safe linkage:** High-precision threshold එක සහ chat එකේ confirmation එක නිසා එක කෙනෙකුගේ history එක තව කෙනෙකුට පේන්නේ නෑ.
* **Research logs:** Salted SHA-256 මගින් pseudonymise කරලා, ප්‍රතිඵලය confirm වුණාට පස්සේ මකා දානවා.

**Platform සහ licences.** System එක පාවිච්චි කරන්නේ නිල Meta සහ WhatsApp APIs විතරයි. WhatsApp එකේ පැය 24 service window එක සහ template නීති අනුගමනය කරනවා. Datasets පාවිච්චි කරන්නේ ඒවායේ licences යටතේ cite කරලා, versions සහ checksums සටහන් කරලා.

**සාධාරණත්වය සහ ව්‍යාපාරික ආරක්ෂාව (Fairness and commercial safety).** Persuasive copy වලට සඳහන් කරන්න පුළුවන් verify කරපු stock සහ ඇත්ත promotions විතරයි. කෘත්‍රිම හිඟයක් (artificial scarcity) පෙන්වන්නේ නෑ. Gender, ජාතිය, ආගම සහ delivery district කියන ඒවා bandit එකෙන් සහ delivery-success model එකෙන් ඉවත් කරලා තියෙනවා. Starbucks demographic fields පාවිච්චි කරන්නේ simulator structure එකට විතරයි. අලුත් සහ නැවත එන customers, channels සහ districts අතර discounts audit කරනවා. වැඩේ BCS Code of Conduct (BCS, 2022) අනුගමනය කරනවා. Editing සඳහා පාවිච්චි කරපු ඕනෑම generative AI එකක් university academic integrity නීති යටතේ ප්‍රකාශ කරනවා.

