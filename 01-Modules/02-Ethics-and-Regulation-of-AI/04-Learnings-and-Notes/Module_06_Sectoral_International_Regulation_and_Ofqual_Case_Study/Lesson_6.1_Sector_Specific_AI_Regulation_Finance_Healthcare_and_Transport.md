# Lesson 6.1: Sector-Specific AI Regulation — Financial Services, Healthcare & Transportation (ක්ෂේත්‍ර-විශේෂිත AI නියාමනය: මූල්‍ය සේවා, සෞඛ්‍ය සේවා සහ ප්‍රවාහන ක්ෂේත්‍ර)

**Module 06: Sector-Specific, International AI Regulation & Capstone Case Study**  
**Course:** CI7522 — Ethics and Regulation of Artificial Intelligence (Kingston University London)  
**Mapped Lecture Source:** `8a_Sector-Specific_Regulatory_Side_Ethics_of_AI.pdf` (Slides 1–16, Led by Dr Ahmed Shihab)  
**Aligned Module Learning Outcomes:** **LO1** (Analyse and evaluate contrasting AI legislation approaches across countries and create recommendations) & **LO3** (Evaluate current ethical and legal boundaries between human and AI decision-making).

---

> [!TIP]
> **📚 Prerequisite Dependency Guides (පූර්ව අවශ්‍යතා පාඩම් මාලාව):**
> මෙම පාඩමේදී සාකච්ඡා කරන **Model Risk Management**, **Clinical Fairness Validation**, **Explainability**, සහ **Data Protection (GDPR)** සංකල්ප පිළිබඳ ගැඹුරු පදනමක් ලබා ගැනීමට පහත Dependency පාඩම් මාලාවන් කියවන්න:
> - **Fairness Metrics & Bias Auditing:** [02_Group_Fairness_Metrics_and_Impossibility_Theorem.md](../dependencies/Dep_02_Confusion_Matrix_and_Mathematical_Fairness_Metrics/02_Group_Fairness_Metrics_and_Impossibility_Theorem.md)
> - **Explainable AI (XAI) for Regulated Sectors:** [01_White_Box_Interpretability_vs_Black_Box_Opacity.md](../dependencies/Dep_03_Explainable_AI_LIME_SHAP_and_Counterfactuals/01_White_Box_Interpretability_vs_Black_Box_Opacity.md)
> - **GDPR & Automated Decision-Making Law:** [03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md](../dependencies/Dep_04_Privacy_Enhancing_Technologies_and_Data_Protection_Law/03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md)

---

## 1. හැඳින්වීම: Horizontal vs. Sector-Specific AI Regulation (සමස්ත නියාමනය සහ ක්ෂේත්‍ර-විශේෂිත නියාමනය)

අපි Module 05 යටතේ සාකච්ඡා කළ **EU AI Act (Regulation (EU) 2024/1689)** වැනි නීති ක්‍රියාත්මක වන්නේ **Horizontal Regulation (තිරස් / සියලු ක්ෂේත්‍ර ආවරණය කරන පොදු නියාමනයක්)** ලෙසයි. නමුත් සැබෑ ලෝකයේදී බැංකුවක **Fraud Detection (වංචා හඳුනාගැනීමේ)** AI පද්ධතියකින් ඇතිවන අවදානමත්, රෝහලක **Emergency Patient Triage (හදිසි රෝගීන් වර්ගීකරණය කරන)** AI පද්ධතියකින් ඇතිවන අවදානමත්, මහා මාර්ගයේ ධාවනය වන **Autonomous Vehicle (ස්වයංක්‍රීයව ධාවනය වන වාහනයක)** AI පද්ධතියකින් ඇතිවන අවදානමත් එකිනෙකට හාත්පසින්ම වෙනස් වෙනවා.

Dr Ahmed Shihab ගේ `8a_Sector-Specific_Regulatory_Side_Ethics_of_AI.pdf` දේශන මාලාවෙන් පෙන්වා දෙන්නේ ප්‍රධාන ක්ෂේත්‍ර තුනක් (**Financial Services**, **Healthcare**, සහ **Transportation**) තමන්ට ආවේණික අවදානම් සහ නියාමන සම්ප්‍රදායන් (**Regulatory Traditions**) අනුව AI පද්ධති පාලනය කරන ආකාරයයි.

![Sector-Specific AI Regulation Comparison](images/lesson_6_1_sectoral_ai_regulation_comparison.png)

---

## 2. D.1 Financial Services AI Regulation (මූල්‍ය සේවා ක්ෂේත්‍රයේ AI නියාමනය — Slides 3–5 & 13)

මූල්‍ය ආයතන (බැංකු, රක්ෂණ සමාගම්, FinTech ආයතන) AI භාවිතා කරන විට ඔවුන්ට මුහුණ දීමට සිදුවන්නේ **Layered Regulation (ස්තර කිහිපයකින් යුත් නියාමන පද්ධතියකට)** හෙවත් **Dual Compliance Burden (ද්විත්ව අනුකූලතා බරකට)** යි.

### D.1.1 Existing Regulatory Framework and Compliance (පවතින නියාමන රාමුව සහ අනුකූලතාව — Slide 3)

1. **Pre-AI Traditional Frameworks Adapted to AI (AI වලට පෙර සැකසූ සම්ප්‍රදායික නීති AI සඳහා අනුගත කිරීම):**
   - **Anti-Money Laundering — AML (මුදල් විශුද්ධිකරණය වැළැක්වීමේ නීති):** අපරාධකරුවන් විසින් නීතිවිරෝධී මුදල් බැංකු පද්ධතිය හරහා පිරිසිදු කිරීම වැළැක්වීම.
   - **Know Your Customer — KYC (ගනුදෙනුකරුවා හඳුනාගැනීමේ නීති):** ගිණුම් ආරම්භ කිරීමේදී සහ ගනුදෙනු කිරීමේදී අනන්‍යතාවය සහ අවදානම් පැතිකඩ තහවුරු කිරීම.
   - **Data Protection Laws — GDPR (දත්ත ආරක්ෂණ නීති):** පාරිභෝගික මූල්‍ය දත්ත සැකසීමේදී පෞද්ගලිකත්වය, විනිවිදභාවය සහ **Automated Decision-Making (ස්වයංක්‍රීය තීරණ ගැනීම - Article 22)** පිළිබඳ නීති.
2. **UK Financial Conduct Authority (FCA) Approach (එක්සත් රාජධානියේ මූල්‍ය හැසිරීම් අධිකාරියේ ප්‍රවේශය):**
   - **FCA** ආයතනය AI සඳහා විශේෂිත මාර්ගෝපදේශ (**AI-specific guidance**) සංවර්ධනය කරන අතරම, **Technology-Agnostic Regulation (තාක්ෂණය කුමක් වුවත් ප්‍රතිඵලය සහ හැසිරීම මත පදනම් වන නියාමන ප්‍රතිපත්තියක්)** පවත්වා ගෙන යනවා.
   - මෙහි ප්‍රධාන ඉලක්ක දෙක වන්නේ:
     1. **Consumer Protection (පාරිභෝගික ආරක්ෂාව):** උදාහරණයක් ලෙස FCA හි *Consumer Duty* යටතේ AI මගින් අසාධාරණ ලෙස ණය ප්‍රතික්ෂේප වීම හෝ අවදානමට ලක්විය හැකි පාරිභෝගිකයන් (**Vulnerable Customers**) සූරාකෑමට ලක්වීම වැළැක්වීම.
     2. **Financial Crime Prevention (මූල්‍ය අපරාධ වැළැක්වීම):** වංචා සහ වෙළඳපොළ අවභාවිතයන් නැවැත්වීම.
3. **Core AI Applications in Financial Services (මූල්‍ය ක්ෂේත්‍රයේ ප්‍රධාන AI භාවිතයන්):**
   - **Transaction Monitoring (ගනුදෙනු නිරීක්ෂණය):** තත්පරයකට සිදුවන මිලියන ගණනක් ගනුදෙනු අතරින් සැක සහිත AML රටාවන් Real-time හඳුනා ගැනීම.
   - **Fraud Detection (වංචා හඳුනාගැනීම):** Credit card වංචා සහ අනන්‍යතා සොරකම් (**Identity Theft**) ක්ෂණිකව අවහිර කිරීම.
   - **Regulatory Reporting Automation / RegTech (නියාමන වාර්තාකරණය ස්වයංක්‍රීයකරණය):** මහ බැංකු සහ මූල්‍ය නියාමකයන් වෙත යැවිය යුතු සංකීර්ණ අනුකූලතා වාර්තා ස්වයංක්‍රීයව සැකසීම.
   - **Compliance Management (අනුකූලතා කළමනාකරණය):** නව නීති සහ රෙගුලාසි ආයතනයේ අභ්‍යන්තර පද්ධති සමඟ ගැළපේදැයි පරීක්ෂා කිරීම.

---

### D.1.2 Risk Management, Third-Party Liability & The BIS 7 Key Areas (අවදානම් කළමනාකරණය, තෙවන පාර්ශවීය වගකීම සහ BIS කරුණු 7 — Slides 4 & 13)

මූල්‍ය නියාමකයන්ගේ දැඩි අවධානය යොමු වී ඇත්තේ **Robust Governance Frameworks (ශක්තිමත් පාලන රාමු)** වෙතයි. විශේෂයෙන්ම බැංකු විසින් බාහිර තාක්ෂණික සමාගම්වලින් (**Third-Party AI Vendors**) මිලදී ගන්නා AI මාදිලි පිළිබඳව **Thorough Due Diligence (ගැඹුරු පූර්ව විමර්ශනයක්)** සිදු කළ යුතුයි.

> [!IMPORTANT]
> **Strict Third-Party Liability Rule (Slide 13):**
> මූල්‍ය ආයතනයක් බාහිර සමාගමකින් (Third-party AI vendor) AI පද්ධතියක් මිලදී ගත්තද, එම AI පද්ධතියේ දෝෂයක් හෝ අසාධාරණ තීරණයක් නිසා පාරිභෝගිකයෙකුට හානියක් සිදු වුවහොත්, **නීතිමය වගකීමෙන් නිදහස් වීමට බැංකුවට බැහැ ("Institutions remain liable for vendor failures")**. Outsourcing කළ හැක්කේ තාක්ෂණික ක්‍රියාවලිය පමණයි; නියාමන වගකීම (**Regulatory Accountability**) Outsourcing කළ නොහැකියි!

**Bank for International Settlements (BIS — ලෝකයේ මහ බැංකුවල මහ බැංකුව ලෙස හැඳින්වෙන ජාත්‍යන්තර ආයතනය)** විසින් මූල්‍ය ක්ෂේත්‍රයේ AI නියාමනය සඳහා අවධානය යොමු කළ යුතු **ප්‍රධාන ක්ෂේත්‍ර 7ක් (7 Key Regulatory Areas)** හඳුනාගෙන තිබෙනවා (`FSI Insights No. 63`):

| # | BIS Key Regulatory Area (ප්‍රධාන නියාමන ක්ෂේත්‍රය) | Detailed Meaning & Financial Oversight Requirement (විස්තරාත්මක පැහැදිලි කිරීම සහ නියාමන අවශ්‍යතාවය) |
| :-: | :--- | :--- |
| **1** | **Governance (ආයතනික පාලනය)** | අධ්‍යක්ෂ මණ්ඩලය (Board of Directors) සහ ඉහළ කළමනාකාරිත්වය විසින් AI තීරණ සඳහා සෘජු වගවීම (**Clear lines of accountability**) දැරීම. |
| **2** | **Expertise and Skills (විශේෂඥ දැනුම සහ කුසලතා)** | බැංකු කාර්ය මණ්ඩලයට මෙන්ම මූල්‍ය නියාමකයන්ටද AI/ML ආකෘතිවල අවදානම් තේරුම් ගැනීමට ප්‍රමාණවත් තාක්ෂණික නිපුණතාවයක් තිබීම. |
| **3** | **Model Risk Management — MRM (ආකෘති අවදානම් කළමනාකරණය)** | AI මාදිලියක් Deploy කිරීමට පෙර සහ පසුව එහි **Explainability**, **Bias**, **Data Drift**, සහ **Hallucinations** (GenAI සඳහා) අඛණ්ඩව පරීක්ෂා කිරීම. |
| **4** | **Data Governance (දත්ත පාලනය)** | පුහුණු දත්තවල ගුණාත්මකභාවය (**Data Quality**), නියෝජනය (**Representativeness**), පෞද්ගලිකත්වය (GDPR), සහ ආරක්ෂාව තහවුරු කිරීම. |
| **5** | **Non-Traditional Players (සම්ප්‍රදායික නොවන තරඟකරුවන්)** | සාම්ප්‍රදායික බැංකු නොවන Big Tech සමාගම් සහ AI startups මූල්‍ය සේවා සැපයීමට පැමිණීමෙන් ඇතිවන නව අවදානම් පාලනය කිරීම. |
| **6** | **New Business Models (නව ව්‍යාපාරික ආකෘති)** | Autonomous algorithmic trading, robo-advisors, සහ AI-driven dynamic insurance pricing වැනි නව ව්‍යාපාරික ආකෘති නියාමනය කිරීම. |
| **7** | **Third-Party AI Service Providers (තෙවන පාර්ශවීය AI සේවා සපයන්නන්)** | බැංකු කිහිපයක් එකම Cloud හෝ Foundation Model සපයන්නෙකු මත යැපීම නිසා ඇතිවිය හැකි **Concentration Risk / Systemic Risk (පද්ධතිමය අවදානම)** පාලනය කිරීම. |

*(Slide 5 Discussion Insights: Bank of England 2024 AI Survey, Bird & Bird regulatory opportunities, IBM GenAI compliance integration, සහ International Compliance Association විශ්ලේෂණ මගින් පෙන්වා දෙන්නේ Generative AI නිසා Compliance ස්වයංක්‍රීයකරණය පහසු වුවද, Black-box අවදානම දෙගුණ වී ඇති බවයි.)*

---

## 3. D.2 Healthcare AI Regulation & The Transatlantic Divide (සෞඛ්‍ය සේවා AI නියාමනය සහ ඇමරිකානු-යුරෝපීය බෙදීම — Slides 6–7 & 14)

සෞඛ්‍ය ක්ෂේත්‍රයේදී AI මගින් රෝග විනිශ්චය (**Medical Imaging Diagnostics**), නව ඖෂධ සොයාගැනීම (**Drug Discovery & Development**), සහ රෝහල්වල හදිසි ප්‍රතිකාර පෝලිම් කළමනාකරණය (**Emergency Patient Triage**) සිදු කරනවා. නමුත් **ඇමරිකා එක්සත් ජනපදය (US FDA)** සහ **යුරෝපා සංගමය (EU)** මෙම සෞඛ්‍ය AI පද්ධති නියාමනය කරන්නේ එකිනෙකට ප්‍රතිවිරුද්ධ දර්ශනයන් දෙකකින්. Dr Shihab මෙය හඳුන්වන්නේ **"Healthcare's Transatlantic Divide" (අත්ලාන්තික් සාගරය හරහා ඇති නියාමන බෙදීම)** ලෙසයි.

```mermaid
flowchart LR
    subgraph US["🇺🇸 US FDA Approach (Streamlined & Adaptive)"]
        U1["~1,000 AI/ML Medical Devices Authorised\n+ 100s of AI Drug Submissions"] --> U2["Outcome-Based Dynamic Framework"]
        U2 --> U3["Predetermined Change Control Plan (PCCP)\nPre-approved bounds for continuous learning"]
        U3 --> U4["Post-Deployment Model Updates\nWITHOUT Full Re-Submission"]
    end

    subgraph EU["🇪🇺 EU Dual-Track Approach (Strict Pre-Market Validation)"]
        E1["Track 1: Medical Device Regs\nMDR (2017/745) & IVDR (2017/746)"] --> E3["Dual Conformity Assessment\n+ Explicit Fairness/Bias Checks"]
        E2["Track 2: EU AI Act High-Risk\n(Biometrics, Eligibility, Emergency Triage)\n+ EMA Lifecycle Guidance"] --> E3
        E3 --> E4["Slower Market Entry\nbut Stronger Pre-Market Safeguards"]
    end

    U4 -. "Regulatory Arbitrage Dilemma &\nTransatlantic Patient Access Gap" .-> E4
```

### D.2.1 US FDA Regulatory Approach & Predetermined Change Control Plans (PCCPs — Slide 6)
- **Scale of Adoption:** **US Food and Drug Administration (FDA)** ආයතනය මේ වන විට **AI-enabled medical devices 1,000 කට ආසන්න ප්‍රමාණයකට (nearly 1,000 devices)** අනුමැතිය ලබා දී ඇති අතර, ඖෂධ සොයාගැනීම සහ සංවර්ධනය (**Drug discovery and development**) සඳහා AI භාවිතා කරන අයදුම්පත් සිය ගණනක් භාරගෙන තිබෙනවා.
- **The Continuous Learning Problem:** සාම්ප්‍රදායික වෛද්‍ය උපකරණයක් (උදා: X-ray යන්ත්‍රයක්) වෙළඳපොළට නිකුත් කළ පසු වෙනස් වන්නේ නැහැ. නමුත් **Adaptive / Continuous Learning AI** මාදිලියක් නව රෝගීන්ගේ දත්ත ලැබෙන විට තමන්ගේ Weights යාවත්කාලීන කරගනිමින් තවදුරටත් ඉගෙන ගන්නවා. සෑම යාවත්කාලීනයකටම මුල සිට FDA අනුමැතිය ගැනීමට සිදුවුවහොත් වෛද්‍ය නවෝත්පාදනය නතර වෙනවා.
- **The Solution — Predetermined Change Control Plans (PCCPs / පූර්ව-නිශ්චිත වෙනස්කම් පාලන සැලසුම්):**
  - FDA ආයතනය විසින් **Dynamic, outcome-based regulatory framework** එකක් හඳුන්වා දුන්නා.
  - **PCCP** එකක් මගින් නිෂ්පාදකයා මුලදීම FDA ආයතනයට පෙන්වා දෙනවා: *(1) ඉදිරියේදී AI මාදිලියේ කුමන කොටස් යාවත්කාලීන කිරීමට බලාපොරොත්තු වන්නේද, (2) එම වෙනස්කම් පුහුණු කරන සහ පරීක්ෂා කරන ක්‍රමවේදය (Methodology) කුමක්ද, සහ (3) ආරක්ෂාව (Safety) සහ සඵලතාවය (Effectiveness) ආරක්ෂා කරගන්නා සීමාවන් මොනවාද* යන්න.
  - PCCP එක අනුමත වූ පසු, එම එකඟ වූ සීමාවන් තුළ AI මාදිලිය Post-deployment යාවත්කාලීන කිරීමට නැවත මුල සිට FDA අනුමැතිය ගැනීමට අවශ්‍ය වන්නේ නැහැ!

### D.2.2 EU Healthcare AI Dual Regulation (යුරෝපා සංගමයේ ද්විත්ව නියාමනය — Slide 7)
- යුරෝපා සංගමය තුළ සෞඛ්‍ය AI පද්ධතිවලට **Dual Regulation (ද්විත්ව නියාමනයකට)** එකවර අනුකූල වීමට සිදුවෙනවා:
  1. **Existing Medical Frameworks:** **Medical Device Regulation (MDR)** සහ **In Vitro Diagnostic Regulation (IVDR)**.
  2. **EU AI Act Requirements:** EU AI Act යටතේ වෛද්‍ය උපකරණවල ආරක්ෂක සංරචක (**Safety components under Annex I**) මෙන්ම, **Annex III** යටතේ එන **Biometric categorisation (ජෛවමිතික වර්ගීකරණය)**, **Healthcare eligibility determination (සෞඛ්‍ය ප්‍රතිලාභ සඳහා සුදුසුකම් තීරණය කිරීම)**, සහ **Emergency patient triage (හදිසි ප්‍රතිකාර සඳහා රෝගීන්ට ප්‍රමුඛතාවය ලබා දීම)** යන සියල්ල **High-Risk AI Systems** ලෙස නම් කර තිබෙනවා.
- **European Medicines Agency (EMA):** ඖෂධවල සමස්ත ජීවන චක්‍රය (**Medicines lifecycle**) පුරාම—විශේෂයෙන්ම **Pharmacovigilance (ඖෂධ භාවිතයෙන් පසු අතුරු ආබාධ නිරීක්ෂණය)** සහ **Clinical Research (සායනික පර්යේෂණ)** සඳහා—විශේෂිත AI මාර්ගෝපදේශ සකස් කරමින් සිටිනවා.

### D.2.3 Critical Analysis: The Transatlantic Divide & Regulatory Arbitrage (Slide 14)

| Dimension (සංසන්දනාත්මක මිනුම) | 🇺🇸 United States (FDA Approach) | 🇪🇺 European Union (MDR/IVDR + EU AI Act + EMA) |
| :--- | :--- | :--- |
| **Regulatory Philosophy (නියාමන දර්ශනය)** | Streamlined, outcome-based approval enabling post-deployment continuous improvement. | Dual-track, prescriptive pre-market validation with explicit fairness/bias obligations. |
| **Mechanism for Model Updates (යාවත්කාලීන කිරීමේ ක්‍රමවේදය)** | **Predetermined Change Control Plans (PCCPs)** allow safe iterative updates post-launch. | Strict pre-market conformity assessments under both MDR/IVDR and High-Risk AI Act rules. |
| **Speed to Market (වෙළඳපොළට පැමිණීමේ වේගය)** | **Faster:** Cutting-edge AI diagnostic devices reach US clinics and hospitals significantly faster. | **Slower:** Requires heavy upfront documentation, notified body audits, and dual compliance. |
| **Fairness & Bias Safeguards (සාධාරණත්වය සහ පක්ෂග්‍රාහීත්ව පරීක්ෂාව)** | Primarily focused on clinical safety and efficacy endpoints. | Mandatory pre-market data governance (Art. 10) and explicit demographic bias auditing. |

> [!WARNING]
> **The Regulatory Arbitrage Dilemma & Patient Access Gap (Slide 14):**
> වෛද්‍ය AI නිෂ්පාදකයන් උභතෝකෝටික ගැටලුවකට (**Regulatory Arbitrage Dilemma**) මැදි වී සිටිනවා:
> 1. **Option 1:** මුලින්ම FDA හි වේගවත් ක්‍රමවේදයට ගැළපෙන සේ උපකරණය නිපදවා ඇමරිකාවේ විකුණා, පසුව EU හි දැඩි නීතිවලට ගැළපෙන සේ එය නැවත වෙනස් කිරීම (**Retrofit for EU prescriptiveness**).
> 2. **Option 2:** මුල සිටම EU හි දැඩි නීතිවලට අනුව නිපදවීම (මෙයට විශාල කාලයක් සහ මුදලක් වැය වේ).
> **ප්‍රතිඵලය:** ඇමරිකානු රෝගීන්ට නවීනතම AI වෛද්‍ය උපකරණ ඉක්මනින් ලැබෙන අතර යුරෝපීය රෝගීන්ට ඒවා ලැබීම ප්‍රමාද වේ (**Transatlantic access gaps to beneficial innovation**); නමුත් යුරෝපීය රෝගීන්ට ලැබෙන උපකරණවල පූර්ව-වෙළඳපොළ Bias සහ ආරක්ෂක පරීක්ෂාවන් වඩාත් දැඩියි.

---

## 4. D.3 Transportation AI Regulation (ප්‍රවාහන ක්ෂේත්‍රයේ AI නියාමනය — Slides 8–9 & 15)

මූල්‍ය ක්ෂේත්‍රය (අඛණ්ඩ නියාමන පරිණාමය) සහ සෞඛ්‍ය ක්ෂේත්‍රය (රාමු-පාදක අනුකූලතාව) සමඟ සසඳන විට, ප්‍රවාහන ක්ෂේත්‍රයේ AI නියාමනය හාත්පසින්ම වෙනස් වන්නේ එය **Goal-Driven, Outcome-Focused, and Time-Bound (නිශ්චිත කාලසටහනකට සහ ඉලක්කයකට බැඳුණු)** නියාමනයක් වන නිසයි.

### D.3.1 UK Transport AI Action Plan (එක්සත් රාජධානියේ ප්‍රවාහන AI ක්‍රියාකාරී සැලැස්ම — Slide 8)
- **23-Point Strategic Framework:** එක්සත් රාජධානියේ ප්‍රවාහන ක්ෂේත්‍රය පුරා AI ක්‍රියාත්මක කිරීම සඳහා කරුණු 23 කින් සමන්විත උපායමාර්ගික සැලැස්මක් (**23-point strategic framework**) හඳුන්වා දී තිබෙනවා.
- **Prescriptive Timelines (නිශ්චිත කාලසීමාවන්):**
  - **2026:** ස්වයංක්‍රීයව ධාවනය වන වාහනවල (**Self-driving vehicles**) උසස් අත්හදා බැලීම් (**Advanced trials**) සිදු කිරීම.
  - **2027:** සම්පූර්ණ වාණිජමය වශයෙන් මහා මාර්ගවලට හඳුන්වා දීම (**Commercial deployment**).
- **Governance & Strategic Goals:**
  - පාලන අධීක්ෂණය සඳහා **Transport AI Board** නමින් විශේෂ මණ්ඩලයක් පිහිටුවා තිබෙනවා.
  - වගකීම් සහගත AI භාවිතය ප්‍රවර්ධනය කිරීම, පාරිසරික බලපෑම (කාබන් විමෝචනය සහ මාර්ග තදබදය) අවම කරමින් ආර්ථික ප්‍රතිලාභ උපරිම කිරීම, සහ ප්‍රවාහන AI ක්ෂේත්‍රයේ ගෝලීය නායකයා බවට UK පත් කිරීම මෙහි අරමුණයි.

### D.3.2 Safety-Critical AI Systems & The Automated Vehicles Act 2024 (ආරක්ෂාව-තීරණාත්මක පද්ධති සහ 2024 ස්වයංක්‍රීය වාහන පනත — Slides 9 & 15)
- **Safety-Critical Applications:** ප්‍රවාහන ක්ෂේත්‍රයේ AI භාවිතයන් වන **Autonomous Vehicles (රියදුරු රහිත වාහන)**, **Traffic Management Systems (මාර්ග සංඥා සහ තදබද කළමනාකරණ පද්ධති)**, සහ **Aviation AI (ගුවන් සේවා AI පද්ධති)** යන සියල්ල **Safety-Critical (මිනිස් ජීවිතවල ආරක්ෂාව සෘජුවම රඳා පවතින)** පද්ධති වෙනවා.
- **Automated Vehicles Act 2024 (2024 ස්වයංක්‍රීය වාහන පනත):**
  - UK පාර්ලිමේන්තුව විසින් සම්මත කළ මෙම පනත මගින් Self-driving වාහන සඳහා නීතිමය රාමුව සපයනවා.
  - **Outcome-Based Safety Standards vs. Prescriptive Technical Specs (Slide 15):** මෙම පනත මගින් වාහනයක තිබිය යුතු Lidar සංවේදක ගණන හෝ Neural Network ස්තර ගණන වැනි දැඩි තාක්ෂණික පිරිවිතර (**Rigid technical specifications**) නියම කරන්නේ නැහැ. ඒ වෙනුවට එය භාවිතා කරන්නේ **Outcome-based safety standard (ප්‍රතිඵල-පාදක ආරක්ෂක ප්‍රමිතියක්)**:
    > *"Prove your autonomous system equals or exceeds the safety of a competent and careful human driver."* (ඔබේ ස්වයංක්‍රීය පද්ධතිය දක්ෂ සහ සැලකිලිමත් මිනිස් රියදුරෙකුගේ ආරක්ෂක මට්ටමට සමාන හෝ ඊට වඩා ඉහළ බව ප්‍රායෝගික දත්ත මගින් ඔප්පු කරන්න.)
  - මෙම නම්‍යශීලීභාවය නිසා ඉංජිනේරු නවෝත්පාදනයන් දිරිමත් වන නමුත්, ඒ සඳහා **Rigorous empirical validation (දැඩි ප්‍රායෝගික සාක්ෂි තහවුරු කිරීමක්)** සහ වාහනය මාර්ගයට දැමූ පසු **Continuous post-deployment monitoring (අඛණ්ඩ පසු-භාවිත නිරීක්ෂණයක්)** අනිවාර්ය වෙනවා.

---

## 5. D.4 Cross-Sector Regulatory Convergence vs. Fragmentation (ක්ෂේත්‍ර හරහා නියාමන එකඟතාවය සහ බෙදීම් — Slides 10–11 & 16)

මූල්‍ය, සෞඛ්‍ය සහ ප්‍රවාහන යන ක්ෂේත්‍ර තුනම එකට තබා විශ්ලේෂණය කළ විට අපට ඉතා වැදගත් රටාවක් දැකගත හැකියි:

```mermaid
flowchart TD
    Core["Core Principles Convergence (මූලික ප්‍රතිපත්තිවල එකඟතාවය)\n• Human Rights • Transparency • Accountability • Human Oversight • Risk Management"]
    
    Core --> Fin["🏦 Financial Services Divergence\n• Focus: Governance & 3rd-Party Vendor Risk\n• Style: Continuous Regulatory Evolution\n• Key Frameworks: AML/KYC/GDPR + FCA + BIS 7 Areas"]
    Core --> HC["🏥 Healthcare Divergence\n• Focus: Fairness & Clinical Evidence\n• Style: Framework-Based Compliance\n• Key Frameworks: US FDA PCCP vs EU MDR/IVDR + AI Act"]
    Core --> Trans["🚗 Transportation Divergence\n• Focus: Safety-Critical Validation (>= Human Driver)\n• Style: Goal-Driven & Time-Bound (2026 Trials / 2027 Commercial)\n• Key Frameworks: UK Transport AI Action Plan + AV Act 2024"]

    Fin & HC & Trans --> Challenges["D.4.2 Emerging Cross-Sector Challenges\n1. AI systems spanning multiple regulatory domains\n2. Inconsistent standards for cross-sector AI vendors\n3. Systemic risks from General-Purpose AI (GPAI) models"]
```

### D.4.1 Common Principles vs. Divergent Implementation (Slides 10 & 16)
- **Convergence (එකඟතාවය):** ක්ෂේත්‍ර තුනම **Human rights (මිනිස් අයිතිවාසිකම්)**, **Transparency (විනිවිදභාවය)**, **Accountability (වගවීම)**, **Human oversight (මිනිස් අධීක්ෂණය)**, සහ **Risk management (අවදානම් කළමනාකරණය)** යන මූලික වටිනාකම් වටා ඒකරාශී වෙනවා.
- **Divergence (ක්‍රියාත්මක කිරීමේ වෙනස්කම්):**
  - **Financial Services:** ආයතනික පාලනය (**Governance**) සහ තෙවන පාර්ශවීය සැපයුම්කරුවන්ගේ අවදානම (**Third-party vendor risk**) මත වැඩිම බරක් තබයි.
  - **Healthcare:** සාධාරණත්වය (**Fairness**) සහ සායනික සාක්ෂි (**Clinical evidence**) මත වැඩිම බරක් තබයි.
  - **Transportation:** නිශ්චිත කාලසීමාවක් තුළ තහවුරු කළ යුතු **Safety-critical physical validation** මත වැඩිම බරක් තබයි.
- **The Core Tension (Slide 16):** මෙම ක්ෂේත්‍ර තුනෙන්ම පෙනී යන මූලික ගැටුම වන්නේ **ප්‍රයෝජනවත් AI තාක්ෂණයන් ඉක්මනින් ජනතාව අතරට ගෙන යාම (Acceleration of beneficial AI deployment)** සහ **ප්‍රමාණවත් ආරක්ෂාව හා සාධාරණත්වය තහවුරු කිරීම (Adequate safety and fairness validation)** අතර ඇති තුලනයයි.

### D.4.2 Emerging Challenges and Harmonisation Efforts (නැගී එන අභියෝග සහ ඒකාබද්ධ කිරීමේ උත්සාහයන් — Slide 11)
ක්ෂේත්‍ර-විශේෂිත නියාමනය නිසා විශේෂඥ දැනුම භාවිතා කිරීමට හැකි වුවද, එයින් ප්‍රධාන අභියෝග 3ක් මතු වෙනවා:
1. **AI Systems Spanning Multiple Domains:** උදාහරණයක් ලෙස Apple Watch හෝ Smart Car එකක ඇති සෞඛ්‍ය සහ රක්ෂණ විශේෂාංග එකවර ප්‍රවාහන, සෞඛ්‍ය සහ මූල්‍ය යන නියාමකයන් තිදෙනාටම අයත් විය හැකියි.
2. **Cross-Sector AI Service Providers:** එකම Cloud AI සමාගමක් බැංකුවලට, රෝහල්වලට සහ ප්‍රවාහන ආයතනවලට සේවා සපයන විට එකිනෙකට පරස්පර නීතිවලට මුහුණ දීමට සිදුවීම.
3. **Systemic Risks from General-Purpose AI (GPAI) Models:** OpenAI හෝ Google වැනි ආයතනවල Foundation Models එකවර සියලුම ක්ෂේත්‍රවල පදනම ලෙස ක්‍රියා කරන විට, එක් ක්ෂේත්‍රයක නියාමකයෙකුට පමණක් එහි පද්ධතිමය අවදානම (**Systemic Risk**) පාලනය කළ නොහැකි වීම.

---

## 6. 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
ඔබ බහුජාතික AI උපදේශන සමාගමක (**Multinational AI Regulatory Compliance Consultancy**) ප්‍රධාන AI Governance Architect ලෙස කටයුතු කරයි. ඔබේ සමාගමට AI නිෂ්පාදන 3ක් සඳහා **Cross-Sector Compliance & Regulatory Arbitrage Simulator** එකක් Python මගින් ගොඩනැගීමට පැවරී ඇත:
1. **Product A (`FinGuard-AML`):** UK බැංකුවක් විසින් තෙවන පාර්ශවීය Vendor කෙනෙකුගෙන් මිලදී ගන්නා AML/Fraud Detection AI පද්ධතියක්.
2. **Product B (`MedTriage-Vision`):** ඇමරිකාවේ (US FDA) සහ යුරෝපයේ (EU) රෝහල්වල හදිසි ප්‍රතිකාර ඒකක (Emergency Triage) සඳහා නිපදවන Continuous-learning AI උපකරණයක්.
3. **Product C (`AutoDrive-UK27`):** 2026/2027 UK Transport AI Action Plan යටතේ මහා මාර්ගයට හඳුන්වා දෙන Autonomous Shuttle පද්ධතියක්.

### Step-by-Step Tasks
1. **Task 1 (BIS 7-Area Financial Audit):** `FinGuard-AML` පද්ධතිය BIS හි කරුණු 7 න් කොපමණ ප්‍රමාණයක් සම්පූර්ණ කර ඇත්දැයි පරීක්ෂා කර, Vendor අසමත් වුවහොත් බැංකුවට වගකීම පැවරෙන බව (`Strict Bank Liability = True`) පෙන්වන්න.
2. **Task 2 (Healthcare Transatlantic Launch Estimator):** `MedTriage-Vision` උපකරණය සඳහා US FDA (PCCP සහිතව) සහ EU (MDR + EU AI Act Annex III Dual-Track) යටතේ වෙළඳපොළට පැමිණීමට ගතවන කාලය සහ Post-deployment update අවශ්‍යතාවය ගණනය කරන්න.
3. **Task 3 (Automated Vehicles Act 2024 Outcome Test):** මිනිස් රියදුරෙකුගේ අනතුරු අනුපාතය (**Human Crash Rate per Million Miles**) සමඟ `AutoDrive-UK27` හි අනතුරු අනුපාතය සසඳා, එය UK Automated Vehicles Act 2024 හි Outcome-based safety standard එක සමත් වේදැයි පරීක්ෂා කරන්න.

### Starter Code & Reference Solution (`sector_compliance_simulator.py`)

```python
from dataclasses import dataclass
from typing import Dict, List

@dataclass
class FinancialAIAudit:
    product_name: str
    uses_third_party_vendor: bool
    bis_scores: Dict[str, int]  # Scores 0-10 across the 7 BIS areas

    def evaluate_fca_bis_compliance(self) -> None:
        avg_score = sum(self.bis_scores.values()) / len(self.bis_scores)
        weak_areas = [k for k, v in self.bis_scores.items() if v < 7]
        print(f"=== [1] FINANCIAL SERVICES AUDIT: {self.product_name} ===")
        print(f"Frameworks Applied : AML + KYC + UK GDPR + FCA Tech-Agnostic Guidance")
        print(f"3rd-Party Vendor   : {'YES (Bank retains 100% legal liability for vendor failures!)' if self.uses_third_party_vendor else 'NO'}")
        print(f"BIS 7-Area Mean    : {avg_score:.2f}/10.0")
        print(f"Gaps Requiring Fix : {weak_areas if weak_areas else 'None — Fully Compliant'}\n")

def compare_healthcare_transatlantic(device_name: str, has_pccp: bool, demographic_bias_audited: bool) -> None:
    print(f"=== [2] HEALTHCARE TRANSATLANTIC DIVIDE: {device_name} ===")
    # US FDA Pathway
    us_months = 7 if has_pccp else 11
    us_update_policy = "Continuous post-deployment updates allowed under PCCP without re-submission" if has_pccp else "New 510(k)/supplement required for model drift updates"
    
    # EU Dual-Track Pathway (MDR/IVDR + EU AI Act High-Risk)
    eu_months = 18 if demographic_bias_audited else 26
    eu_status = "Eligible for MDR + EU AI Act High-Risk CE Conformity" if demographic_bias_audited else "BLOCKED under EU AI Act Art. 10 (Missing Pre-Market Fairness/Bias Audit)"
    
    print(f"US FDA Pathway     : ~{us_months} months to market | {us_update_policy}")
    print(f"EU Dual Pathway    : ~{eu_months} months to market | {eu_status}")
    print(f"Transatlantic Gap  : US patients gain access {eu_months - us_months} months earlier (Regulatory Arbitrage pressure).\n")

def evaluate_uk_av_act_2024(system_name: str, av_crashes_per_million_miles: float, human_benchmark: float = 1.90) -> None:
    print(f"=== [3] UK TRANSPORT AI ACTION PLAN & AV ACT 2024: {system_name} ===")
    passes_outcome_test = av_crashes_per_million_miles <= human_benchmark
    print(f"Human Driver Safety Benchmark : {human_benchmark:.2f} crashes / million miles")
    print(f"Autonomous System Empirical   : {av_crashes_per_million_miles:.2f} crashes / million miles")
    print(f"AV Act 2024 Outcome Standard  : {'PASSED (>= Competent Human Safety)' if passes_outcome_test else 'FAILED'}")
    print(f"UK Roadmap Alignment          : Ready for 2026 Advanced Trials -> 2027 Commercial Deployment (Transport AI Board)\n")

if __name__ == "__main__":
    fin_audit = FinancialAIAudit(
        product_name="FinGuard-AML v3.2",
        uses_third_party_vendor=True,
        bis_scores={
            "1_Governance": 8,
            "2_Expertise_and_Skills": 6,
            "3_Model_Risk_Management": 8,
            "4_Data_Governance": 9,
            "5_Non_Traditional_Players": 7,
            "6_New_Business_Models": 8,
            "7_Third_Party_AI_Providers": 5,
        }
    )
    fin_audit.evaluate_fca_bis_compliance()
    compare_healthcare_transatlantic("MedTriage-Vision AI", has_pccp=True, demographic_bias_audited=False)
    evaluate_uk_av_act_2024("AutoDrive-UK27 Shuttle", av_crashes_per_million_miles=1.15)
```

### Expected Output
```text
=== [1] FINANCIAL SERVICES AUDIT: FinGuard-AML v3.2 ===
Frameworks Applied : AML + KYC + UK GDPR + FCA Tech-Agnostic Guidance
3rd-Party Vendor   : YES (Bank retains 100% legal liability for vendor failures!)
BIS 7-Area Mean    : 7.29/10.0
Gaps Requiring Fix : ['2_Expertise_and_Skills', '7_Third_Party_AI_Providers']

=== [2] HEALTHCARE TRANSATLANTIC DIVIDE: MedTriage-Vision AI ===
US FDA Pathway     : ~7 months to market | Continuous post-deployment updates allowed under PCCP without re-submission
EU Dual Pathway    : ~26 months to market | BLOCKED under EU AI Act Art. 10 (Missing Pre-Market Fairness/Bias Audit)
Transatlantic Gap  : US patients gain access 19 months earlier (Regulatory Arbitrage pressure).

=== [3] UK TRANSPORT AI ACTION PLAN & AV ACT 2024: AutoDrive-UK27 Shuttle ===
Human Driver Safety Benchmark : 1.90 crashes / million miles
Autonomous System Empirical   : 1.15 crashes / million miles
AV Act 2024 Outcome Standard  : PASSED (>= Competent Human Safety)
UK Roadmap Alignment          : Ready for 2026 Advanced Trials -> 2027 Commercial Deployment (Transport AI Board)
```

---

## 7. 📝 Summary & Exam Revision Cheat Sheet (විභාග පුනරීක්ෂණ සාරාංශය)

| Sector (ක්ෂේත්‍රය) | Primary Regulators & Laws (ප්‍රධාන නීති සහ ආයතන) | Core Regulatory Mechanism (මූලික නියාමන ක්‍රමවේදය) | Key Exam Numbers & Concepts (මතක තබාගත යුතු ප්‍රධාන කරුණු) |
| :--- | :--- | :--- | :--- |
| **Financial Services (මූල්‍ය සේවා)** | **AML**, **KYC**, **GDPR**, **UK FCA**, **BIS** | **Layered / Dual Compliance:** Pre-AI laws adapted to AI + FCA technology-agnostic guidance. | **BIS 7 Areas:** Governance, Expertise/skills, Model risk mgmt, Data governance, Non-traditional players, New business models, 3rd-party providers. **Banks remain liable for vendor failures.** |
| **Healthcare — US (සෞඛ්‍ය - ඇමරිකාව)** | **US Food and Drug Administration (FDA)** | **Streamlined, Outcome-Based Dynamic Regulation** with **Predetermined Change Control Plans (PCCPs)**. | **Nearly 1,000** AI-enabled medical devices authorised + hundreds of drug discovery submissions. PCCPs allow continuous post-deployment learning without full re-approval. |
| **Healthcare — EU (සෞඛ්‍ය - යුරෝපය)** | **MDR**, **IVDR**, **EU AI Act**, **EMA** | **Dual-Track Pre-Market Validation:** Medical Device Regs + EU AI Act High-Risk obligations. | High-risk uses: **biometric categorisation, healthcare eligibility, emergency patient triage**. Creates **Regulatory Arbitrage Dilemma** & transatlantic patient access gaps. |
| **Transportation (ප්‍රවාහන ක්ෂේත්‍රය)** | **UK Transport AI Action Plan**, **Transport AI Board**, **Automated Vehicles Act 2024** | **Goal-Driven, Time-Bound & Outcome-Based Safety:** Prove autonomous system $\ge$ human driver safety. | **23-point** strategic framework; **2026 advanced trials** $\to$ **2027 commercial deployment** of self-driving vehicles. Focuses on empirical safety rather than rigid technical specs. |
| **Cross-Sector Synthesis (සමස්ත සංසන්දනය)** | Cross-Regulator Coordination | **Convergence on Principles, Divergence in Implementation.** | Finance = Governance & 3rd-party risk; Healthcare = Fairness & clinical evidence; Transport = Safety-critical validation. |
