# Lesson 5.3: EU AI Act (Regulation (EU) 2024/1689) — Four-Tier Risk Pyramid, Compliance Pathways, Governance & Penalties

> **Module 05:** Professional Governance, UK & EU AI Regulation (`CI7522: Ethics and Regulation of Artificial Intelligence`)  
> **Primary Source Material:** `7_EU_Regulatory_Side_Ethics_of_AI.pdf` (Slides 1–15, Led by Dr Ahmed Shihab, Kingston University London)

---

> [!TIP]
> **📚 Prerequisite Dependency Guides (පූර්ව අවශ්‍යතා පාඩම් මාලාව):**  
> **EU AI Act** එකේ High-Risk obligations (Data Governance, Human Oversight, Explainability, සහ Biometric Privacy) ගැඹුරින් අවබෝධ කර ගැනීමට පහත Dependency පාඩම් මාලාවන් කියවන්න:
> - [02_Kantian_Deontology_and_Rights_Based_Ethics.md](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/02_Kantian_Deontology_and_Rights_Based_Ethics.md) — EU AI Act එක මඟින් Social Scoring සහ Subliminal Manipulation සම්පූර්ණයෙන්ම තහනම් කිරීමට (Unacceptable Risk) පදනම් වූ **Fundamental Rights & Human Dignity (මූලික මිනිස් අයිතිවාසිකම් සහ ගරුත්වය)** පිළිබඳ දර්ශනය.
> - [01_White_Box_Interpretability_vs_Black_Box_Opacity.md](../dependencies/Dep_03_Explainable_AI_LIME_SHAP_and_Counterfactuals/01_White_Box_Interpretability_vs_Black_Box_Opacity.md) — High-Risk AI පද්ධති සඳහා අනිවාර්ය කර ඇති **Transparency, Logging, and Human Oversight** තාක්ෂණිකව ක්‍රියාත්මක වන ආකාරය.
> - [03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md](../dependencies/Dep_04_Privacy_Enhancing_Technologies_and_Data_Protection_Law/03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md) — **EU GDPR** සහ **EU AI Act** එකිනෙකා සමඟ සම්බන්ධ වී යුරෝපයේ Digital Regulatory Architecture එක සාදන ආකාරය.

---

## 1. හැඳින්වීම: ලොව ප්‍රථම පුළුල් AI නීතිය — The EU AI Act (Introduction — Slides 1–2)

2024 අගෝස්තු 1 වන දින (**August 1, 2024**) නිල වශයෙන් බලාත්මක වූ (entered into force) **EU Artificial Intelligence Act — Regulation (EU) 2024/1689** (මූලාශ්‍රය: `https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024R1689`) යනු කෘත්‍රිම බුද්ධිය නියාමනය කිරීම සඳහා ලොව සම්මත කරන ලද ප්‍රථම පුළුල්, නීතිමය වශයෙන් බැඳී පවතින (**comprehensive, legally binding horizontal regulation**) අණපනතයි.

Lesson 5.2 හි අපි ඉගෙන ගත් එක්සත් රාජධානියේ (UK) නම්‍යශීලී මූලධර්ම 5හි ප්‍රවේශයට (**Five-Principles Approach**) වඩා EU AI Act එකේ නියාමන දර්ශනය සහමුලින්ම වෙනස් වෙනවා. සියලුම AI පද්ධතිවලට එකම නම්‍යශීලී මූලධර්ම පැනවීම වෙනුවට, යුරෝපා සංගමය භාවිතා කරන්නේ **Risk-Based Regulatory Framework (අවදානම මත පදනම් වූ නියාමන රාමුවක්)** — එනම් AI පද්ධතියකින් මිනිස් සෞඛ්‍යයට, ආරක්ෂාවට සහ මූලික අයිතිවාසිකම්වලට (**Health, Safety, and Fundamental Rights**) එල්ල වන අවදානමේ ප්‍රමාණය අනුව නීතිමය මැදිහත්වීමේ ගැඹුර (interventionist depth) තීරණය කිරීමයි.

![EU AI Act Risk Pyramid, Timeline and Penalties](images/lesson_5_3_eu_ai_act_pyramid_and_timeline.png)

---

## 2. C.1 Risk-Based Regulatory Framework (Slides 3–4)

### C.1.1 The Four-Tier Risk Classification System (Slide 3)

Slide 3 හි පෙන්වා දෙන පරිදි (මූලාශ්‍රය: Simmons & Simmons Quick Guide `https://www.simmons-simmons.com/en/publications/clyimpowh000ouxgkw1oidakk/the-eu-ai-act-a-quick-guide`), EU AI Act එක මඟින් සියලුම AI පද්ධති අවදානම් කාණ්ඩ 4කට (**Four Risk Categories**) වර්ගීකරණය කරනවා:

```mermaid
flowchart TD
    subgraph Pyramid ["EU AI Act Four-Tier Risk Classification (Regulation (EU) 2024/1689)"]
        T1["1. UNACCEPTABLE RISK (Prohibited Outright)\n• Harmful / subliminal manipulation\n• Social scoring by governments/entities\n• Real-time biometric identification in public spaces"]
        T2["2. HIGH-RISK SYSTEMS (Strict Legal Obligations)\n• Risk assessment & management, Data governance\n• Automatic logging, Detailed technical documentation\n• Human oversight, Accuracy/Robustness, CE Marking"]
        T3["3. LIMITED RISK SYSTEMS (Transparency Obligations)\n• Chatbots (must disclose user is talking to AI)\n• Deepfakes & synthetic media (watermarking/labelling)"]
        T4["4. MINIMAL RISK SYSTEMS (No Specific Requirements)\n• AI spam filters, video games, inventory tools\n• Voluntary codes of conduct encouraged"]
        T1 --- T2 --- T3 --- T4
    end
    style T1 fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#7F1D1D
    style T2 fill:#FFEDD5,stroke:#EA580C,stroke-width:2px,color:#7C2D12
    style T3 fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#78350F
    style T4 fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
```

1. **Tier 1 — Unacceptable Risk AI Systems (පිළිගත නොහැකි අවදානම් — සම්පූර්ණයෙන්ම තහනම් / Prohibited Outright):**
   - යුරෝපා සංගමයේ වටිනාකම් සහ මූලික මිනිස් අයිතිවාසිකම්වලට සෘජු තර්ජනයක් වන AI භාවිතාවන් (Article 5) සම්පූර්ණයෙන්ම තහනම් කර තිබෙනවා. Slide 3 හි දැක්වෙන ප්‍රධාන උදාහරණ 3:
     - **Harmful manipulation (හානිකර මනෝවිද්‍යාත්මක හැසිරවීම්):** මිනිසුන්ගේ යටිසිතට බලපෑම් කරන (subliminal techniques) හෝ දරුවන්/ආබාධිත පුද්ගලයන්ගේ දුර්වලතා (vulnerabilities) ගසාකමින් ඔවුන්ට හානිකර තීරණ ගැනීමට පොළඹවන AI පද්ධති.
     - **Social scoring (සමාජ ලකුණු දීමේ පද්ධති):** පුද්ගලයන්ගේ සමාජ හැසිරීම හෝ පෞද්ගලික ලක්ෂණ මත ඔවුන්ට ලකුණු ලබා දී රාජ්‍ය හෝ පෞද්ගලික සේවාවන් අහිමි කරන පද්ධති.
     - **Real-time biometric identification in public spaces (පොදු ස්ථානවල සජීවී දුරස්ථ ජෛවමිතික හඳුනාගැනීම):** මහජනතාව ගැවසෙන පොදු ස්ථානවල CCTV හරහා සජීවීව මුහුණු හඳුනාගැනීම (Live Facial Recognition) — *(ඉතා දැඩි අධිකරණ අවසරයක් යටතේ පැහැරගත් අයෙකු සෙවීම හෝ ත්‍රස්ත ප්‍රහාරයක් වැළැක්වීම වැනි පටු ව්‍යතිරේක කිහිපයක් හැර)*.
2. **Tier 2 — High-Risk AI Systems (අධි-අවදානම් පද්ධති — දැඩි නීතිමය බැඳීම්):**
   - මෙම පද්ධති තහනම් නැතත්, වෙළඳපොළට නිකුත් කිරීමට පෙර සහ පසුව ඉතා දැඩි නීතිමය කොන්දේසිවලට (**strict obligations**) යටත් වෙනවා:
     - **Risk assessment (අවදානම් තක්සේරුව)**,
     - **Data governance (දත්ත පාලනය සහ Bias පරීක්ෂාව)**,
     - **Logging (ස්වයංක්‍රීයව වාර්තා තබා ගැනීම)**,
     - **Documentation (සවිස්තරාත්මක තාක්ෂණික ලේඛන)**, සහ
     - **Human oversight requirements (මිනිස් අධීක්ෂණ අවශ්‍යතා)**.
3. **Tier 3 — Limited Risk AI Systems (සීමිත අවදානම් පද්ධති — විනිවිදභාවයේ බැඳීම්):**
   - මෙම පද්ධති සඳහා අදාළ වන්නේ **Transparency Obligations (විනිවිදභාවය පිළිබඳ වගකීම්)** පමණයි.
   - උදාහරණයක් ලෙස Customer Service **Chatbots** භාවිතා කරන විට පරිශීලකයාට තමා කතා කරන්නේ මිනිසෙකු සමඟ නොව AI යන්ත්‍රයක් සමඟ බව දැනගැනීමට සැලැස්විය යුතුයි; එමෙන්ම **Deepfakes** සහ AI-generated text/audio/video ප්‍රසිද්ධ කිරීමේදී ඒවා කෘත්‍රිමව නිපදවූ ඒවා බවට ලේබල් (watermark/label) කළ යුතුයි.
4. **Tier 4 — Minimal Risk AI Systems (අවම අවදානම් පද්ධති — විශේෂ නීති නොමැත):**
   - AI-enabled video games හෝ email spam filters වැනි අවම අවදානම් පද්ධති සඳහා EU AI Act යටතේ කිසිදු විශේෂ නීතිමය බැඳීමක් (**no specific requirements**) නැහැ.

---

### C.1.2 Staggered Implementation Timeline and Phased Approach (Slide 4)

EU AI Act එක 2024 අගෝස්තු 1 වන දින බලාත්මක වුවද, එහි සියලුම නීති එකම දිනයකදී ක්‍රියාත්මක වන්නේ නැහැ. ආයතනවලට තම Compliance Frameworks සකස් කර ගැනීමට කාලය ලබා දෙන අතරම, වඩාත්ම හානිකර AI භාවිතාවන්ගෙන් මහජනතාවට කඩිනම් ආරක්ෂාවක් ලබා දීම සඳහා පියවරෙන් පියවර ක්‍රියාත්මක වන කාලසටහනක් (**Staggered Implementation Schedule**) හඳුන්වා දී තිබෙනවා (මූලාශ්‍ර: European Commission `https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai` සහ DLA Piper `https://www.dlapiper.com/en/insights/publications/2025/08/latest-wave-of-obligations-under-the-eu-ai-act-take-effect`):

| Phase | Exact Effective Date | Legal Obligations Taking Effect (Slide 4) |
| :---: | :--- | :--- |
| **Entry into Force** | **1 August 2024** | EU AI Act formally enters into force across all 27 EU Member States. |
| **Phase 1 (6 Months)** | **2 February 2025** | **Prohibitions become effective:** All Tier 1 Unacceptable Risk AI practices (social scoring, harmful manipulation, real-time public biometric ID) are legally banned (+ AI literacy duties). |
| **Phase 2 (12 Months)** | **2 August 2025** | **Governance rules and GPAI obligations apply:** The **European AI Office** becomes operational, national authorities are designated, and rules for **General-Purpose AI (GPAI)** models take effect. |
| **Phase 3 (24 Months)** | **2 August 2026** | **High-Risk AI systems under Annex III must comply:** Standalone high-risk AI applications in the 8 Annex III sectors (biometrics, hiring, education, credit scoring, policing, etc.) + Limited Risk transparency rules apply. |
| **Phase 4 (36 Months)** | **2 August 2027** | **Embedded High-Risk systems must comply:** AI systems that act as safety components embedded inside products regulated under Annex I EU harmonisation laws (medical devices, aviation, cars). |

---

## 3. C.2 High-Risk AI Systems Compliance Requirements (Slides 5–6, 11–12)

EU AI Act එකේ වැඩිම නීතිමය හා ඉංජිනේරුමය බරක් පැටවෙන්නේ **High-Risk AI Systems** මතයි. AI පද්ධතියක් High-Risk ලෙස වර්ගීකරණය වන්නේ කෙසේද?

### C.2.1 Dual Pathways to High-Risk Classification (Slides 5 & 11)

Slide 5 සහ Slide 11 හි පෙන්වා දෙන පරිදි (මූලාශ්‍රය: A&O Shearman `https://www.aoshearman.com/en/insights/ao-shearman-on-tech/zooming-in-on-ai-10-eu-ai-act-what-are-the-obligations-for-highrisk-ai-systems`), AI පද්ධතියක් **High-Risk** බවට පත්වන මාර්ග දෙකක් (**Two Pathways / Dual Pathways**) තිබෙනවා:

#### Pathway 1: Safety Components of Regulated Products (Annex I EU Harmonisation Legislation)
* යුරෝපා සංගමයේ දැනටමත් පවතින නිෂ්පාදන ආරක්ෂණ නීති (**EU harmonisation legislation**) යටතේ නියාමනය වන නිෂ්පාදනයක ආරක්ෂක උපාංගයක් (**safety component of a product**) ලෙස ක්‍රියා කරන හෝ එම නිෂ්පාදනයම වන AI පද්ධති, සහ ඒවාට **Third-Party Conformity Assessment (තෙවන පාර්ශ්වීය අනුකූලතා පරීක්ෂාවක්)** අනිවාර්ය වන අවස්ථා.
* **උදාහරණ (Slide 11):**
  - **Medical Devices (වෛද්‍ය උපකරණ):** EU MDR/IVDR යටතේ පවතින AI රෝග විනිශ්චය උපකරණ.
  - **Autonomous Vehicles & Aviation (ස්වයංක්‍රීය රථවාහන සහ ගුවන් යානා උපාංග)**.
* **Compliance Deadline:** **2 August 2027**.

#### Pathway 2: Specific Standalone Applications Listed in Annex III (8 High-Risk Domains)
* වෙනත් භෞතික භාණ්ඩයක කොටසක් නොවුවද, මූලික මිනිස් අයිතිවාසිකම්වලට දැඩි බලපෑමක් කරන බැවින් **Annex III** හි නිශ්චිතව ලැයිස්තුගත කර ඇති ක්ෂේත්‍ර 8ක (**8 Specific Application Domains**) භාවිතා වන Standalone AI පද්ධති:
  1. **Biometrics (ජෛවමිතික හඳුනාගැනීම සහ වර්ගීකරණය):** අවසර ලත් පසු-විපරම් (remote biometric ID) සහ සංවේදී ලක්ෂණ මත ජෛවමිතික වර්ගීකරණය.
  2. **Critical Infrastructure (තීරණාත්මක යටිතල පහසුකම්):** මාර්ග ගමනාගමනය, ජලය, ගෑස්, තාපන සහ විදුලිබල ජාල කළමනාකරණය කරන ආරක්ෂක AI පද්ධති.
  3. **Education and Vocational Training (අධ්‍යාපනය සහ වෘත්තීය පුහුණුව):** පාසල්/විශ්වවිද්‍යාලවලට සිසුන් ඇතුළත් කර ගැනීම, විභාග ලකුණු ඇගයීම (*උදා: Module 06 හි අපි හදාරන UK Ofqual 2020 Grading Algorithm එක EU AI Act යටතේ මෙම Annex III Point 3 ට අයත් වේ!*), සහ විභාග වංචා හඳුනාගැනීමේ proctoring AI.
  4. **Employment, Workers Management and Self-Employment (රැකියා සහ සේවක කළමනාකරණය):** CV screening, සම්මුඛ පරීක්ෂණ ඇගයීම, උසස්වීම් ලබා දීම, සේවයෙන් පහ කිරීම සහ සේවක කාර්යසාධනය නිරීක්ෂණය කිරීම.
  5. **Access to Essential Private and Public Services (අත්‍යවශ්‍ය රාජ්‍ය සහ පෞද්ගලික සේවා):** රාජ්‍ය සුභසාධන ප්‍රතිලාභ (welfare benefits) සඳහා සුදුසුකම් තීරණය කිරීම, **Credit Scoring / Creditworthiness (ණය ලබා ගැනීමේ සුදුසුකම්)** ඇගයීම, ජීවිත හා සෞඛ්‍ය රක්ෂණ වාරික තීරණය කිරීම, සහ 112/999 හදිසි ඇමතුම් ප්‍රමුඛතාගත කිරීම (emergency call dispatching).
  6. **Law Enforcement (නීතිය ක්‍රියාත්මක කිරීම / පොලිසිය):** අපරාධ අවදානම් පුරෝකථනය (predictive profiling), සාක්ෂිවල විශ්වාසනීයත්වය ඇගයීම, සහ polygraph/lie-detector AI.
  7. **Migration, Asylum and Border Control Management (සංක්‍රමණ, සරණාගතභාවය සහ දේශසීමා පාලනය):** වීසා සහ සරණාගත අයදුම්පත් පරීක්ෂා කිරීම සහ ආරක්ෂක අවදානම් ඇගයීම.
  8. **Administration of Justice and Democratic Processes (අධිකරණ පරිපාලනය සහ ප්‍රජාතන්ත්‍රවාදී ක්‍රියාවලීන්):** විනිසුරුවරුන්ට නීතිමය කරුණු සහ නඩු තීන්දු විශ්ලේෂණය කිරීමට සහාය වන AI සහ මැතිවරණ ප්‍රතිඵලවලට බලපෑම් කළ හැකි AI.
* **Compliance Deadline:** **2 August 2026**.

> [!IMPORTANT]
> **Critical Insight — Context Determines the Compliance Route (Slide 11):**  
> *"The same algorithm may trigger different compliance routes depending on deployment context and requiring organisations to map their systems against multiple sectoral regulations simultaneously."*  
> එකම Image Classification හෝ NLP ඇල්ගොරිතමයක් Video Game එකක භාවිතා කරන විට **Minimal Risk** වන අතර, රැකියා අයදුම්පත් තේරීමට භාවිතා කරන විට **Annex III High-Risk (Pathway 2)** වන අතර, රෝහලක MRI ස්කෑන් යන්ත්‍රයක කොටසක් ලෙස භාවිතා කරන විට **Annex I Medical Device High-Risk (Pathway 1)** බවට පත් වෙනවා! එමෙන්ම High-Risk පද්ධති සියල්ලම **Conformity Assessments (අනුකූලතා පරීක්ෂණ)** සහ **CE Marking** ලබා ගැනීම අනිවාර්ය වෙනවා.

---

### C.2.2 Lifecycle Operational Obligations for High-Risk Providers (Slides 6 & 12)

Slide 6 සහ Slide 12 හි පෙන්වා දෙන පරිදි (මූලාශ්‍රය: Pinsent Masons `https://www.pinsentmasons.com/out-law/guides/guide-to-high-risk-ai-systems-under-the-eu-ai-act`), High-Risk AI පද්ධති නිපදවන ආයතන (Providers) විසින් පද්ධතියේ සමස්ත ජීවන චක්‍රය පුරාම (**across the entire AI system lifecycle**) පහත වගකීම් 7 ඉටු කළ යුතුයි:

1. **Comprehensive Risk Management Frameworks (Article 9):** AI ජීවන චක්‍රය පුරාම අඛණ්ඩව ක්‍රියාත්මක වන අවදානම් හඳුනාගැනීමේ, ඇගයීමේ සහ අවම කිරීමේ පද්ධතියක් පවත්වා ගැනීම.
2. **High-Quality Dataset Governance (Article 10):** Training, validation, සහ testing දත්ත කට්ටල අදාළ, නියෝජනය වන (representative), දෝෂවලින් තොර සහ සම්පූර්ණ බවට වගබලා ගැනීම සහ Historical/Demographic Bias පරීක්ෂා කර ඉවත් කිරීම.
3. **Detailed Technical Documentation (Article 11):** පද්ධතිය වෙළඳපොළට නිකුත් කිරීමට පෙර එහි architecture, algorithmic logic, training data sheets, සහ validation metrics ඇතුළත් සවිස්තරාත්මක තාක්ෂණික ලේඛන සකස් කර යාවත්කාලීනව තබා ගැනීම.
4. **Automatic Record-Keeping / Logging (Article 12):** පද්ධතිය ක්‍රියාත්මක වන කාලය තුළ සිදුවන සිදුවීම් ස්වයංක්‍රීයව ලොග් (traceability logs) කර තබා ගැනීම.
5. **Human Oversight Mechanisms (Article 14):** මිනිස් ක්‍රියාකරුවන්ට AI පද්ධතියේ ප්‍රතිදානයන් නිවැරදිව තේරුම් ගැනීමට, **Automation Bias (ස්වයංක්‍රීය පද්ධතිය අන්ධව විශ්වාස කිරීම)** ගැන දැනුවත් වීමට, AI තීරණයක් ප්‍රතික්ෂේප කිරීමට (override/reverse) හෝ හදිසි අවස්ථාවකදී **"Stop Button"** එකක් මඟින් පද්ධතිය ආරක්ෂිතව නතර කිරීමට හැකි පරිදි නිර්මාණය කිරීම.
6. **Robustness, Accuracy and Cybersecurity Testing (Article 15):** පද්ධතියේ නිරවද්‍යතාවය, දෝෂ ඔරොත්තු දීමේ හැකියාව (resilience) සහ Data Poisoning / Model Evasion වැනි සයිබර් ප්‍රහාරවලට එරෙහි ආරක්ෂාව තහවුරු කිරීම.
7. **Continuous Post-Market Surveillance and Serious Incident Reporting (Slide 6 & 12):**
   - **Crucial Lifecycle Principle (Slide 12):**  
     > *"Compliance is not a one-time conformity assessment but an ongoing governance commitment that mirrors medical device and aviation safety models."*  
   - පද්ධතිය Deploy කළ පසුත් එය සැබෑ ලෝකයේ ක්‍රියා කරන ආකාරය අඛණ්ඩව නිරීක්ෂණය කළ යුතු අතර (**post-market surveillance**), බරපතල අනතුරක් හෝ මූලික අයිතිවාසිකම් කඩවීමක් සිදුවුවහොත් වහාම නියාමන බලධාරීන්ට වාර්තා කළ යුතුයි (**incident reporting**).

---

## 4. C.3 Governance Structure, Enforcement & Penalties (Slides 7–10, 13–15)

### C.3.1 Multi-Level Oversight Architecture & Coordination Challenges (Slides 7 & 13)

EU AI Act එක ක්‍රියාත්මක කිරීම සඳහා යුරෝපා සංගම් මට්ටමේ (Supranational/EU level) සහ සාමාජික රාජ්‍ය මට්ටමේ (National Member State level) ආයතන 4කින් සමන්විත **Multi-Level Oversight Architecture** එකක් පිහිටුවා තිබෙනවා (මූලාශ්‍ර: Taylor Wessing `https://www.taylorwessing.com/en/insights-and-events/insights/2024/11/high-risk-ai-systems` සහ Bird & Bird `https://www.twobirds.com/en/insights/2025/ai-act-from-timelines-to-tensions--a-mid-2025-round-up`):

```mermaid
flowchart TD
    subgraph EULevel ["EU Supranational Level (Brussels)"]
        AIO["1. European AI Office\n(Operational since 2 August 2025)\n• Oversees General-Purpose AI (GPAI) models\n• Evaluates Systemic Risks of frontier models"]
        AIB["2. European AI Board\n• Representatives from all 27 Member States\n• Coordinates consistent implementation across EU"]
    end

    subgraph NationalLevel ["Member State National Level (27 Jurisdictions)"]
        NCA["3. National Competent Authorities\n• Designated notifying & supervisory bodies\n• Enforce compliance within national jurisdictions"]
        MSB["4. Market Surveillance Bodies\n• Conduct on-the-ground market surveillance\n• Handle post-market monitoring, recalls & incidents"]
    end

    AIO <-->|"Inter-Agency Coordination"| AIB
    AIB <-->|"Cross-Border Harmonisation"| NCA
    NCA <-->|"National Enforcement"| MSB
```

* **Coordination Challenges (Slide 13 Analysis):**  
  මෙම බෙදාහරින ලද පාලන ව්‍යුහය (deliberately distributed governance architecture) මඟින් විශේෂඥ දැනුම සහ සාමාජික රාජ්‍යයන්ගේ සම්බන්ධීකරණය තහවුරු කළද, Slide 13 පෙන්වා දෙන්නේ එයින් වැදගත් ප්‍රායෝගික අභියෝග 3ක් මතු වන බවයි:
  1. **Consistency (ඒකාකාරී බව):** රටවල් 27ක National Authorities එකම නීතිය එකම ආකාරයට අර්ථකථනය කරයිද?
  2. **Speed of Decision-Making (තීරණ ගැනීමේ වේගය):** ආයතන ගණනාවක් අතර අඛණ්ඩ සම්බන්ධීකරණය (continuous inter-agency coordination) අවශ්‍ය වන විට තීරණ ගැනීම ප්‍රමාද විය හැකියි.
  3. **Clarity of Jurisdiction (බලප්‍රදේශය පිළිබඳ පැහැදිලි බව):** Systemic Risk එකක් සාමාජික රාජ්‍යයන් කිහිපයක් හරහා පැතිර යන විට මූලික වගකීම දරන්නේ කවුරුන්ද යන්න පිළිබඳ ගැටලු ඇතිවිය හැකියි.

---

### C.3.2 Calibrated Penalty Tiers & SME Compliance Costs (Slides 8, 14–15)

EU GDPR එකේ දඩ මුදල්වලටත් වඩා ඉහළ දැවැන්ත මූල්‍යමය දඬුවම් ක්‍රමයක් (**Substantial Non-Compliance Penalties**) EU AI Act මඟින් හඳුන්වා දී තිබෙනවා (මූලාශ්‍ර: EU AI Act Compliance Checker `https://artificialintelligenceact.eu/assessment/eu-ai-act-compliance-checker/` සහ Zartis `https://www.zartis.com/the-evolving-landscape-of-ai-regulations-insights-from-the-eu-uk-and-us/`).

#### The Three Penalty Tiers (Slide 8):
සමාගමකට පැනවිය හැකි උපරිම දඩය තීරණය වන්නේ **නිශ්චිත යුරෝ මුදල (Fixed Euro Cap)** හෝ සමාගමේ පෙර මූල්‍ය වර්ෂයේ **සමස්ත ගෝලීය වාර්ෂික පිරිවැටුමෙන් ප්‍රතිශතය (% of Total Worldwide Annual Turnover)** යන දෙකෙන් **වැඩි අගය (whichever is higher)** මතයි *(SMEs සහ Startups සඳහා මෙම දෙකෙන් අඩු අගය අදාළ වේ)*:

$$\text{Maximum Fine (Large Enterprise)} = \max\left(\text{Fixed Euro Cap},\; r_{\text{tier}} \times \text{Global Annual Turnover}\right)$$

| Penalty Tier | Violation Category (Slide 8) | Maximum Fixed Fine (€) | Maximum % of Global Annual Turnover |
| :---: | :--- | :---: | :---: |
| **Tier 1 (Highest)** | **Prohibited AI Practices** (Violating Article 5 bans on unacceptable risk AI) | **Up to €35 million** | **7%** |
| **Tier 2 (Middle)** | **Data Governance & High-Risk / GPAI Obligations** (Violating high-risk provider/deployer duties) | **Up to €20 million** | **4%** |
| **Tier 3 (Lower)** | **Other Requirements / Supplying Incorrect, Incomplete or Misleading Information** to authorities | **Up to €10 million** | **2%** |

---

### 4.3 SME Carve-Outs vs. The Risk of Market Consolidation (Slides 8, 14–15)

Slide 8, Slide 14 සහ Slide 15 මඟින් EU AI Act එකේ ආර්ථික බලපෑම පිළිබඳව ඉතාමත් ගැඹුරු **Critical Evaluation** එකක් ඉදිරිපත් කරනවා (විභාගයේ Essay / Case Study ප්‍රශ්නවලදී ඉහළම ලකුණු ලබා ගැනීමට මෙම කරුණු භාවිතා කරන්න!):

1. **Statutory SME Support Provisions (SME Carve-Outs — Slides 8 & 14):**
   - කුඩා හා මධ්‍ය පරිමාණ ව්‍යවසායකයන්ට (**SMEs and Startups**) දැඩි නීතිමය පිරිවැය දරාගැනීම අපහසු බව හඳුනාගෙන, පනත මඟින් සහන 3ක් ලබා දී තිබෙනවා:
     1. **Reduced conformity assessment fees (අනුකූලතා පරීක්ෂණ ගාස්තු අඩු කිරීම)**,
     2. **Priority access to regulatory sandboxes (නියාමන පරීක්ෂණ කලාප / Regulatory Sandboxes සඳහා ප්‍රමුඛතා ප්‍රවේශය නොමිලේ ලබා දීම)**, සහ
     3. **Tailored guidance (කුඩා ව්‍යාපාර සඳහාම සකස් කළ මාර්ගෝපදේශ)**.
2. **Why Compliance Costs Still Fall Unevenly (Asymmetric Burden — Slides 14–15):**
   - නමුත් Slide 15 පෙන්වා දෙන්නේ High-Risk AI පද්ධතියක් සඳහා අවශ්‍ය වන:
     - **Third-party conformity assessment**,
     - **Detailed technical documentation**, සහ
     - **Ongoing post-market surveillance**
     යන ක්‍රියාවලීන් සඳහා වැය වන ඉංජිනේරුමය හා නීතිමය පිරිවැය ඉහත SME සහනවලින් (carve-outs) පියවිය හැකි ප්‍රමාණයට වඩා බෙහෙවින් වැඩි විය හැකි බවයි.
3. **Unintended Consequence — Market Consolidation Among Tech Giants (Slide 15):**
   - **Large Tech Incumbents (Google, Microsoft, Meta වැනි දැවැන්ත සමාගම්):** ඔවුන්ට විශාල නීති හා Compliance කණ්ඩායම් සිටින නිසා මෙම පිරිවැය සාමාන්‍ය ව්‍යාපාරික වියදමක් (**manageable operational cost**) ලෙස පහසුවෙන් දරාගත හැකියි.
   - **Smaller Innovators and Start-ups:** අධික Compliance පිරිවැය නිසා කුඩා නවෝත්පාදකයන්ට විකල්ප 3කට යොමු වීමට සිදු විය හැකියි:
     1. **Avoid high-risk applications altogether** (සෞඛ්‍ය, අධ්‍යාපන වැනි වැදගත් ක්ෂේත්‍රවල AI නිපදවීමෙන් වැළකී සිටීම),
     2. **Seek regulatory sandboxes indefinitely** (සැබෑ වෙළඳපොළට නොපැමිණ දිගටම sandbox තුළට වී සිටීම), හෝ
     3. **Exit EU markets** (යුරෝපීය වෙළඳපොළ අතහැර US හෝ UK වෙත යාම).
   - **Ultimate Risk:** මෙයින් යුරෝපා සංගමය තුළ AI සංවර්ධනය දැවැන්ත සමාගම් කිහිපයක් අතට පමණක් කේන්ද්‍රගත වී (**consolidate AI development among larger players**), වෙළඳපොළ තරඟකාරීත්වය සහ නවෝත්පාදන විවිධත්වය (**market competition and innovation diversity**) අඩුවීමේ අවදානමක් පවතිනවා.

---

### 💡 Activity 6 — Classroom Reflection Walkthrough (Slide 9)
> **Slide 9 Prompt (`No activity 5. Activity 6`):** *Critically compare the EU AI Act's Four-Tier Risk Pyramid with the UK's Five-Principles Approach. Which model better balances citizen protection and startup innovation?*  
> **Model Answer / Analysis (Slides 10–15 Synthesis):**  
> - **Citizen & Fundamental Rights Protection:** The **EU AI Act** offers stronger, legally enforceable ex-ante protection through hard bans on unacceptable practices (effective Feb 2, 2025), mandatory pre-market conformity assessments, CE marking, lifecycle post-market surveillance, and GDPR-exceeding fines (up to €35M / 7%). The UK's 2023 non-statutory principles relied on fragmented sector regulators without new statutory teeth.  
> - **Startup Innovation & Agility:** The **UK approach** (reinforced by the Jan 2025 AI Opportunities Action Plan, 20x compute, and *Scan > Pilot > Scale*) minimises upfront compliance barriers for startups, whereas the **EU AI Act** risks imposing disproportionate third-party conformity and post-market monitoring costs on SMEs, potentially consolidating high-risk AI markets among Big Tech incumbents despite SME sandbox carve-outs.

---

## 5. 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
ඔබ යුරෝපා සංගමයේ ක්‍රියාත්මක වන AI Compliance Consulting ආයතනයක Principal Legal-Tech Engineer ලෙස සේවය කරනවා. විවිධ සමාගම්වල AI පද්ධති පරීක්ෂා කර, ඒවා **EU AI Act (Regulation (EU) 2024/1689)** යටතේ කුමන **Risk Tier** එකට අයත් වේද, අදාළ **Compliance Deadline** එක කුමක්ද, සහ නීතිය උල්ලංඝනය කළහොත් ගෙවීමට සිදුවන **Maximum Penalty (€)** කොපමණද යන්න ගණනය කරන Python මෙවලමක් ගොඩනැගීම ඔබේ කාර්යයයි.

### Step-by-Step Tasks
1. **Task 1 (Risk Tier & Pathway Classifier):** AI පද්ධතියක ලක්ෂණ අනුව එය `Unacceptable (Prohibited)`, `High-Risk (Pathway 1 - Annex I Product)`, `High-Risk (Pathway 2 - Annex III Standalone)`, `Limited Risk`, හෝ `Minimal Risk` ලෙස වර්ගීකරණය කරන්න.
2. **Task 2 (Timeline Resolver):** වර්ගීකරණය අනුව නිවැරදි ක්‍රියාත්මක වන දිනය (`2 Feb 2025`, `2 Aug 2025`, `2 Aug 2026`, හෝ `2 Aug 2027`) පෙන්වන්න.
3. **Task 3 (Calibrated Fine Calculator):** සමාගමේ Global Annual Turnover (€) සහ ව්‍යාපාරික ප්‍රමාණය (`is_sme: bool`) අනුව Tier 1 (€35M/7%), Tier 2 (€20M/4%), සහ Tier 3 (€10M/2%) උපරිම දඩ මුදල් ගණනය කරන්න.

### Starter & Reference Solution Code (Python)

```python
from dataclasses import dataclass

@dataclass
class EUAISystemCase:
    name: str
    company_turnover_eur: float
    is_sme: bool
    is_prohibited_practice: bool = False
    is_annex_i_safety_component: bool = False
    annex_iii_domain: str = ""  # Empty if not in Annex III
    requires_user_transparency_only: bool = False

def classify_and_calculate_eu_ai_act(case: EUAISystemCase) -> None:
    print(f"======================================================================")
    print(f"EU AI ACT (REGULATION 2024/1689) AUDIT: {case.name}")
    print(f"Turnover: €{case.company_turnover_eur:,.0f} | SME Status: {case.is_sme}")
    print(f"======================================================================")

    # 1. Determine Risk Tier, Pathway & Compliance Deadline
    if case.is_prohibited_practice:
        tier = "TIER 1: UNACCEPTABLE RISK (PROHIBITED OUTRIGHT - Article 5)"
        deadline = "2 February 2025"
        violation_tier = 1
        obligations = "MUST DECOMMISSION IMMEDIATELY. Prohibited across the EU."
    elif case.is_annex_i_safety_component:
        tier = "TIER 2: HIGH-RISK (Pathway 1 — Annex I Regulated Product Safety Component)"
        deadline = "2 August 2027"
        violation_tier = 2
        obligations = ("3rd-Party Conformity Assessment, CE Marking, Risk Mgmt, Data Governance, "
                       "Technical Docs, Logging, Human Oversight, Post-Market Surveillance.")
    elif case.annex_iii_domain:
        tier = f"TIER 2: HIGH-RISK (Pathway 2 — Annex III Standalone: {case.annex_iii_domain})"
        deadline = "2 August 2026"
        violation_tier = 2
        obligations = ("Conformity Assessment, CE Marking, Risk Mgmt, High-Quality Dataset Governance, "
                       "Detailed Technical Docs, Logging, Human Oversight, Post-Market Surveillance.")
    elif case.requires_user_transparency_only:
        tier = "TIER 3: LIMITED RISK (Transparency Obligations)"
        deadline = "2 August 2026"
        violation_tier = 3
        obligations = "Disclose AI interaction to users / watermark synthetic deepfake content."
    else:
        tier = "TIER 4: MINIMAL RISK"
        deadline = "No Mandatory Deadline (Voluntary Codes of Conduct)"
        violation_tier = 0
        obligations = "No mandatory EU AI Act obligations."

    print(f"• Classification : {tier}")
    print(f"• Effective Date : {deadline}")
    print(f"• Key Obligations: {obligations}")

    # 2. Calculate Maximum Penalty Exposure (Slide 8)
    if violation_tier > 0:
        caps = {
            1: (35_000_000, 0.07, "Prohibited AI Practices (€35M or 7%)"),
            2: (20_000_000, 0.04, "High-Risk / Data Governance Violations (€20M or 4%)"),
            3: (10_000_000, 0.02, "Other Requirements / Incorrect Info (€10M or 2%)")
        }
        fixed_cap, pct_cap, desc = caps[violation_tier]
        turnover_fine = case.company_turnover_eur * pct_cap
        # Under EU AI Act Art. 99, large firms pay whichever is HIGHER; SMEs pay whichever is LOWER
        max_fine = min(fixed_cap, turnover_fine) if case.is_sme else max(fixed_cap, turnover_fine)
        rule_used = "SME Cap (Lower of Fixed vs %)" if case.is_sme else "Enterprise Cap (Higher of Fixed vs %)"
        print(f"• Penalty Tier   : {desc}")
        print(f"• Max Legal Fine : €{max_fine:,.0f} [{rule_used}]")
    print()

if __name__ == "__main__":
    cases = [
        EUAISystemCase(
            name="CityWatch Live Public Facial Recognition Grid",
            company_turnover_eur=2_000_000_000,
            is_sme=False,
            is_prohibited_practice=True
        ),
        EUAISystemCase(
            name="TalentRank Automated CV & Interview Scorer",
            company_turnover_eur=800_000_000,
            is_sme=False,
            annex_iii_domain="4. Employment & Worker Management"
        ),
        EUAISystemCase(
            name="MedScan Autonomous Surgical Robot Controller",
            company_turnover_eur=45_000_000,
            is_sme=True,
            is_annex_i_safety_component=True
        )
    ]
    for c in cases:
        classify_and_calculate_eu_ai_act(c)
```

**Expected Output:**
```text
======================================================================
EU AI ACT (REGULATION 2024/1689) AUDIT: CityWatch Live Public Facial Recognition Grid
Turnover: €2,000,000,000 | SME Status: False
======================================================================
• Classification : TIER 1: UNACCEPTABLE RISK (PROHIBITED OUTRIGHT - Article 5)
• Effective Date : 2 February 2025
• Key Obligations: MUST DECOMMISSION IMMEDIATELY. Prohibited across the EU.
• Penalty Tier   : Prohibited AI Practices (€35M or 7%)
• Max Legal Fine : €140,000,000 [Enterprise Cap (Higher of Fixed vs %)]

======================================================================
EU AI ACT (REGULATION 2024/1689) AUDIT: TalentRank Automated CV & Interview Scorer
Turnover: €800,000,000 | SME Status: False
======================================================================
• Classification : TIER 2: HIGH-RISK (Pathway 2 — Annex III Standalone: 4. Employment & Worker Management)
• Effective Date : 2 August 2026
• Key Obligations: Conformity Assessment, CE Marking, Risk Mgmt, High-Quality Dataset Governance, Detailed Technical Docs, Logging, Human Oversight, Post-Market Surveillance.
• Penalty Tier   : High-Risk / Data Governance Violations (€20M or 4%)
• Max Legal Fine : €32,000,000 [Enterprise Cap (Higher of Fixed vs %)]

======================================================================
EU AI ACT (REGULATION 2024/1689) AUDIT: MedScan Autonomous Surgical Robot Controller
Turnover: €45,000,000 | SME Status: True
======================================================================
• Classification : TIER 2: HIGH-RISK (Pathway 1 — Annex I Regulated Product Safety Component)
• Effective Date : 2 August 2027
• Key Obligations: 3rd-Party Conformity Assessment, CE Marking, Risk Mgmt, Data Governance, Technical Docs, Logging, Human Oversight, Post-Market Surveillance.
• Penalty Tier   : High-Risk / Data Governance Violations (€20M or 4%)
• Max Legal Fine : €1,800,000 [SME Cap (Lower of Fixed vs %)]
```

---

## 6. 📝 Summary & Exam Revision Cheat Sheet (විභාග පුනරීක්ෂණ සාරාංශය)

| EU AI Act Dimension | Core Exam Facts & Figures (`7_EU_Regulatory_Side_Ethics_of_AI.pdf`) |
| :--- | :--- |
| **Entry into Force** | **August 1, 2024** (`Regulation (EU) 2024/1689`). |
| **4-Tier Risk Classification** | **1. Unacceptable Risk (Prohibited):** Harmful manipulation, social scoring, real-time public biometric ID.<br>**2. High-Risk:** Strict obligations (risk assessment, data governance, logging, technical docs, human oversight).<br>**3. Limited Risk:** Transparency obligations (chatbots, deepfakes).<br>**4. Minimal Risk:** No specific requirements. |
| **Staggered Timeline** | • **Feb 2, 2025:** Prohibitions take effect.<br>• **Aug 2, 2025:** Governance rules, European AI Office & GPAI obligations apply.<br>• **Aug 2, 2026:** Standalone High-Risk AI systems under **Annex III** must comply.<br>• **Aug 2, 2027:** Embedded High-Risk systems (Annex I regulated products) must comply. |
| **Dual Pathways to High-Risk** | **Pathway 1:** Safety components of products under EU harmonisation legislation (medical devices, autonomous vehicles) requiring third-party conformity assessment & **CE marking**.<br>**Pathway 2:** Specific standalone applications in **Annex III** (8 domains: Biometrics, Critical infrastructure, Education, Employment, Essential services, Law enforcement, Migration, Justice). |
| **Lifecycle Obligations** | Comprehensive risk management, high-quality dataset governance, detailed technical documentation, human oversight, robustness/accuracy testing, plus continuous **post-market surveillance** and **incident reporting**. |
| **Multi-Level Governance** | **European AI Office** (operational Aug 2, 2025; oversees GPAI & systemic risks), **AI Board** (member-state coordination), **National Competent Authorities**, and **Market Surveillance Bodies**. Challenge: inter-agency coordination across member states. |
| **Penalty Tiers** | • **Up to €35M or 7%** global annual turnover: Prohibited AI practices.<br>• **Up to €20M or 4%**: Data governance / high-risk obligations.<br>• **Up to €10M or 2%**: Other requirements / incorrect information. |
| **SME Paradox & Market Consolidation** | Includes **SME carve-outs** (reduced conformity fees, priority regulatory sandboxes, tailored guidance), but heavy 3rd-party conformity, documentation, and post-market surveillance costs may still push startups to avoid high-risk AI, stay in sandboxes, or exit EU markets — consolidating AI among large tech players. |
