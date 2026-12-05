# Lesson 4.1: Transparency, Explainable AI (XAI) & The Legal Right to Explanation (විනිවිදභාවය, පැහැදිලි කළ හැකි කෘත්‍රිම බුද්ධිය සහ හේතු දැනගැනීමේ නීතිමය අයිතිය)

**Module 04: Accountability, Transparency, Explainability (ATE) & AI Safety**  
**Course:** CI7522 — Ethics and Regulation of Artificial Intelligence (MSc in AI)  
**Mapped Lecture Sources:**
- `3_privacy.pdf` (Slides 18–20: *Core Concepts Triad: Accountability, Transparency, Explainability & Poll*)
- `4_accountability_transparency_explainability.pdf` (Slides 1, 3–6: *AI Loan Approval System Explainability across 3 Audiences & 5 Limits of Explainability*)
- `CI7522 Week2&3 - Ethical Landscape of AI.pdf` (Slides 10–13: *Issue 2 · Transparency: Why Seeing Matters, A Peek Inside the Black Box, Explainable AI in Practice, and The Legal Right to Reasons*)

---

## 1. හැඳින්වීම: "Black Box" එකක් ඇතුළේ තීරණ ගන්නා විට කුමක් සිදුවේද?

ඔබ බැංකුවකට ගොස් නිවාස ණයක් (**Home Loan / Mortgage**) ඉල්ලුම් කරනවා යැයි සිතන්න. තත්පර කිහිපයකින් පරිගණක තිරයේ **"Loan Application Rejected"** යනුවෙන් දිස්වෙනවා. ඔබ බැංකු නිලධාරියාගෙන් *"ඇයි මගේ ණය ඉල්ලුම්පත ප්‍රතික්ෂේප වුණේ?"* කියා ඇසූ විට, ඔහු මෙසේ පිළිතුරු දුන්නොත් ඔබට කුමක් සිතෙයිද?

> *"අපේ Deep Learning AI Model එකේ තියෙන Parameters බිලියන ගණනක් ගණනය කරලා තමයි මේ තීරණය දුන්නේ. ඒත් ඇත්තටම මොන හේතුව නිසාද ඔබව ප්‍රතික්ෂේප වුණේ කියලා අපිටවත් කියන්න විදිහක් නැහැ!"*

මිනිස් නිලධාරියෙකුගෙන් (Human Official) අපි සැමවිටම තීරණයකට අදාළ හේතු (Reasons) ඉල්ලා සිටියා සේම, **Artificial Intelligence (AI)** පද්ධතියකට ඊට වඩා අඩු ප්‍රමිතියක් (Lower Bar) ලබා දිය නොහැකියි. මෙම පාඩමෙන් අපි **Accountability (වගවීම)**, **Transparency (විනිවිදභාවය)** සහ **Explainability (පැහැදිලි කළ හැකි බව)** යන මූලික සංකල්ප ත්‍රිත්වය (**The ATE Triad**), **White-Box Interpretability vs. Black-Box Opacity**, **LIME / SHAP / Counterfactual Explanations**, සහ **GDPR / EU AI Act / Sri Lanka PDPA** යටතේ පවතින නීතිමය අයිතිවාසිකම් ගැඹුරින් සාකච්ඡා කරමු.

![Module 04.1 Overview: The ATE Triad, XAI & 3-Audience Loan System Architecture](images/lesson_4_1_ate_triad_and_xai_audience.png)

---

## 2. The Core Concepts Triad: Accountability, Transparency & Explainability (`3_privacy.pdf` Slides 18–20)

බොහෝ දෙනෙක් **Accountability**, **Transparency**, සහ **Explainability** යන වචන තුන එකම තේරුමකින් (Interchangeably) භාවිතා කළත්, AI Ethics සහ නියාමන නීතිය (Regulatory Law) තුළ මේවා එකිනෙකට වෙනස්, එහෙත් එකිනෙක මත රඳා පවතින පියවර තුනකි.

### 2.1 Traffic-Light Flowchart (රතු -> කහ -> කොළ ප්‍රවාහය) (`3_privacy.pdf` Slide 18)

දේශන සටහන්වල (Slide 18) මෙම සංකල්ප තුන මාර්ග සංඥා ආලෝක පද්ධතියක (Traffic Light) අනුපිළිවෙළින් ඉතා පැහැදිලිව නිරූපණය කර ඇත:

```mermaid
flowchart LR
    A["🛑 1. ACCOUNTABILITY (Red)<br/>(වගවීම)<br/>'Stop & decide who takes responsibility'<br/>වරදක් වූ විට වගකීම ගන්නේ කවුදැයි<br/>මුලින්ම නතර වී තීරණය කරන්න."] --> T["🟡 2. TRANSPARENCY (Yellow)<br/>(විනිවිදභාවය)<br/>'We can see the process, but not all details are clear'<br/>ක්‍රියාවලිය පිටතට පෙනුණත් සියලුම<br/>තාක්ෂණික කරුණු තවමත් පැහැදිලි නැත."]
    T --> E["🟢 3. EXPLAINABILITY (Green)<br/>(පැහැදිලි කළ හැකි බව)<br/>'We understand enough to move forward confidently'<br/>විශ්වාසයෙන් යුතුව ඉදිරියට යාමට තරම්<br/>තීරණයට බලපෑ හේතු අපට වැටහේ."]

    style A fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#7F1D1D
    style T fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#78350F
    style E fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
```

### 2.2 සම්පූර්ණ සංසන්දනාත්මක වගුව (Comparison Matrix — `3_privacy.pdf` Slide 19)

| මානය (Dimension) | **Accountability (වගවීම)** | **Transparency (විනිවිදභාවය)** | **Explainability (පැහැදිලි කළ හැකි බව)** |
| :--- | :--- | :--- | :--- |
| **1. නිර්වචනය (Definition)** | AI පද්ධතියකින් හානියක් (Harm) සිදු වූ විට වගකීම සහ නීතිමය බැඳීම පැවරීම (*Allocation of responsibility and liability when AI harms occur*). | පද්ධතියේ තේරීම් සහ ක්‍රියාවලිය බාහිර පාර්ශ්වයන්ට කොතරම් දුරට දැකගත හැකි සහ තේරුම්ගත හැකිද යන මට්ටම (*Degree to which system choices are visible and understandable to outsiders*). | AI පද්ධතියක් ලබා දෙන ප්‍රතිඵල (Outputs) සඳහා මිනිසුන්ට තේරුම්ගත හැකි හේතු ඉදිරිපත් කිරීමේ හැකියාව (*Ability of an AI to provide human-understandable reasons for its outputs*). |
| **2. මූලික ප්‍රශ්නය (Guiding Question)** | **"Who is responsible if it fails?"** (මෙය අසාර්ථක වුවහොත් වගකිව යුත්තේ කවුද?) | **"How open is the process?"** (මෙම ක්‍රියාවලිය කොතරම් විවෘතද?) | **"Why did it make this decision?"** (ඇයි මෙම පද්ධතිය මේ නිශ්චිත තීරණය ගත්තේ?) |
| **3. ප්‍රායෝගික උදාහරණය (Example)** | Self-driving මෝටර් රථයක් අනතුරකට ලක් වූ විට වගකිව යුත්තේ සමාගමද, රියදුරාද, නැතහොත් නියාමකයාද (Regulator)? | Open-source සහ Proprietary (රහස්‍ය) ඇල්ගොරිදම අතර වෙනස; පුහුණු දත්ත (Training Data) හෙළිදරව් කිරීම. | ණය ඉල්ලුම්පතක් ප්‍රතික්ෂේප වීම: *"අඩු ණය ඉතිහාසය (Low credit history)"* ලෙස හේතු දැක්වීම එදිරිව *"සැඟවුණු විචල්‍ය 500ක Neural Net ලකුණක්"* ලබා දීම. |
| **4. ප්‍රධාන හරය (Key Point)** | වගවීම යනු **ප්‍රතිවිපාකවල හිමිකාරිත්වය භාර ගැනීමයි** (*Accountability is about ownership of consequences*). | **Transparency $\neq$ Full Technical Disclosure.** එයින් අදහස් වන්නේ මුළු Source Code එකම ප්‍රසිද්ධ කිරීම නොව, ක්‍රියාවලිය **පරීක්ෂා කළ හැකි (Inspectable)** බවට පත් කිරීමයි. | Explainability යනු **ප්‍රතිඵල සාධාරණීකරණය කිරීමයි (Justification of outcomes)** — එය අදාළ ප්‍රේක්ෂකයාට (**Developer, Regulator, End-User**) ගැළපෙන ලෙස සකස් කළ යුතුය. |

### 2.3 CI7522 පන්ති කාමර මත විමසුම (Classroom Poll — `3_privacy.pdf` Slide 20)

*"AI සන්දර්භය තුළ මේ තුනෙන් වඩාත්ම වැදගත් කුමක්ද?"* (*Which is more important in the context of AI?*) යන ප්‍රශ්නයට සිසුන් 32 දෙනෙකු ලබා දුන් ඡන්ද ප්‍රතිඵලය මෙසේය:
- **Explainability (පැහැදිලි කළ හැකි බව):** ඡන්ද **12** ($37.5\%$)
- **Transparency (විනිවිදභාවය):** ඡන්ද **10** ($31.25\%$)
- **Accountability (වගවීම):** ඡන්ද **10** ($31.25\%$)

> [!NOTE]
> **විශ්ලේෂණාත්මක නිගමනය:** මෙම ඡන්ද ප්‍රතිඵලය 10 : 10 : 12 ලෙස ඉතා ආසන්නව බෙදී යාමෙන් පෙනී යන්නේ මෙම කුළුණු තුනෙන් එකක්වත් තනිව ප්‍රමාණවත් නොවන බවයි. **Transparency** නොමැතිව පද්ධතිය පරීක්ෂා කළ නොහැක; **Explainability** නොමැතිව වැරදි තීරණයකට එරෙහිව අභියාචනා (Appeal) කළ නොහැක; **Accountability** නොමැතිව වරදක් පෙනුණත් දඬුවම් කිරීමට හෝ වන්දි ලබා ගැනීමට කෙනෙකු නැත.

---

## 3. Why Seeing Matters: විනිවිදභාවය අත්‍යවශ්‍ය ඇයි? (Week 2&3 Slide 10)

**Black Box (කළු පෙට්ටියක්)** යනු ආදානයක් (Input) ලබාගෙන පිළිතුරක් (Output) පමණක් ලබා දෙන, එහෙත් ඒ සඳහා කිසිදු හේතුවක් ඉදිරිපත් නොකරන (සහ සමහර විට මිනිස් භාෂාවෙන් කිව හැකි හේතුවක් පවා නොමැති) පද්ධතියකි. අපට AI පද්ධතියක් ඇතුළත දැකීමට හැකි වීම ප්‍රධාන හේතු 4ක් නිසා අත්‍යවශ්‍ය වේ:

1. **Appeal (අභියාචනා කිරීමේ අයිතිය):** *"You cannot challenge a decision you cannot state."* — තීරණයකට බලපෑ හේතුව කුමක්දැයි නොදැන, එම තීරණය වැරදි බව පවසමින් ඔබට අභියාචනයක් ඉදිරිපත් කළ නොහැක.
2. **Trust (විශ්වාසය ගොඩනැගීම):** මිනිසුන් තමන්ට තේරුම්ගත හැකි තීරණ පිළිගැනීමට කැමැත්තක් දක්වයි; අභිරහස් බව (Mystery) සැමවිටම සැකය (Suspicion) උපදවයි.
3. **Safety (ඉංජිනේරු ආරක්ෂාව):** *"You cannot debug, certify or improve what you cannot inspect."* — ඔබට පරීක්ෂා කළ නොහැකි පද්ධතියක දෝෂ සෙවීම (Debugging), ආරක්ෂිත බවට සහතික කිරීම (Certification) හෝ වැඩිදියුණු කිරීම කළ නොහැක.
4. **Democracy (ප්‍රජාතන්ත්‍රවාදී යුක්තිসঙ্গතභාවය):** රාජ්‍ය ආයතන (Public Bodies) මහජනතාව සම්බන්ධයෙන් ගන්නා තීරණවලට හේතු දැක්වීමට බැඳී සිටී. මිනිස් නිලධාරීන්ගෙන් අප සැමවිටම හේතු ඉල්ලා සිටියා සේම, AI පද්ධතිවලට ඊට වඩා පහළ ප්‍රමිතියක් ලබා දිය නොහැක.

---

## 4. A Peek Inside the Black Box: Interpretability vs. Explainability (Week 2&3 Slide 11)

> [!TIP]
> **🔗 Prerequisite Deep-Dive (පූර්ව දැනුම සඳහා):**
> White-Box (Glass-Box) ආකෘතිවල ගණිතමය ව්‍යුහය (Linear/Logistic Regression Scorecards, Decision Trees) සහ Deep Neural Networks වල Opacity පිළිබඳ ගැඹුරු ගණිතමය පැහැදිලි කිරීම සඳහා අපගේ Dependency පාඩම කියවන්න:  
> 👉 [`01_White_Box_Interpretability_vs_Black_Box_Opacity.md`](../dependencies/Dep_03_Explainable_AI_LIME_SHAP_and_Counterfactuals/01_White_Box_Interpretability_vs_Black_Box_Opacity.md)

### 4.1 Deep Learning ඇතුළත සැබෑවටම සිදුවන්නේ කුමක්ද?
**Deep Learning** ආකෘතියක් යනු දත්ත මගින් ස්වයංක්‍රීයව සුසර කරන ලද (Tuned by data) ඉතා කුඩා **Weighted Dials (බර තැබූ සංගුණක / Parameters $w_{ij}$)** බිලියන ගණනක එකතුවකි:
$$\hat{y} = \sigma\left( W^{(L)} \cdot \phi\left( W^{(L-1)} \cdots \phi\left(W^{(1)} \mathbf{x} + \mathbf{b}^{(1)}\right) \right) + \mathbf{b}^{(L)} \right)$$
මෙහි තර්කනය (Logic) කිසිදු මිනිස් ක්‍රමලේඛකයෙකු විසින් `if-else` නීති ලෙස ලියා නොමැත. එබැවින් එම තර්කනය නැවත ඔබට උපුටා දැක්වීමට (Quote back to you) කිසිවෙකුට හැකියාවක් නැත.

### 4.2 Interpretability (අර්ථකථනය කළ හැකි බව) vs. Explainability (පැහැදිලි කළ හැකි බව)

* **Interpretability (Intrinsic / White-Box):** මිනිසෙකුට ආකෘතියේ මුළු ක්‍රියාවලියම මුල සිට අගට සම්පූර්ණයෙන්ම අනුගමනය කළ හැකි වීමයි (උදාහරණයක් ලෙස **Scorecard** එකක් හෝ කුඩා **Decision Tree** එකක්).
  $$\text{Credit Score} = +40 \cdot \mathbb{I}(\text{Income} > £40\text{k}) + 25 \cdot \mathbb{I}(\text{No Missed Payments}) - 30 \cdot \mathbb{I}(\text{DTI} > 50\%)$$
* **Explainability (Post-Hoc):** සංකීර්ණ Black-Box ආකෘතියක් ගත් **එක් නිශ්චිත තීරණයක් (One decision)** පිළිබඳව පසුව ගොඩනගන කතාවකි (A story about one decision). මෙය සමහර විට ආකෘතියේ සැබෑ ක්‍රියාවලියට අවංක (Faithful) විය හැකි අතර, සමහර විට තීරණය ගත් පසු එය සාධාරණීකරණය කිරීමට ගෙතූ කතාවක් (**Post-hoc rationalisation**) පමණක් විය හැකිය!
* **The Accuracy vs. Interpretability Trade-off:** සරල ආකෘති (Simple Models) පැහැදිලි කිරීමට පහසු වුවද ඉහළ නිරවද්‍යතාවයක් (Accuracy) ගිලිහී යා හැකිය. මෙය සැබෑ තාක්ෂණික ගැටලුවක් (Real trade-off) වන අතරම, සමාගම්වලට තම පද්ධති පරීක්ෂා කිරීමට ඉඩ නොදී සිටීමට භාවිතා කරන **පහසු නිදහසට කරුණක් (Convenient excuse)** බවටද පත්ව ඇත.

---

## 5. Explainable AI (XAI) in Practice: ප්‍රායෝගික XAI මෙවලම් (Week 2&3 Slide 12)

> [!TIP]
> **🔗 Prerequisite Deep-Dive (පූර්ව දැනුම සඳහා):**
> **LIME** (Local Surrogate Perturbation), **SHAP** (Cooperative Game Theory Shapley Values), සහ **Counterfactual Explanations** ගණිතමය වශයෙන් ගණනය කරන ආකාරය පියවරෙන් පියවර ඉගෙන ගැනීමට මෙම Dependency පාඩම් දෙක බලන්න:  
> 👉 [`02_Local_Surrogate_Models_LIME_and_Game_Theory_SHAP.md`](../dependencies/Dep_03_Explainable_AI_LIME_SHAP_and_Counterfactuals/02_Local_Surrogate_Models_LIME_and_Game_Theory_SHAP.md)  
> 👉 [`03_Counterfactual_Explanations_and_Adversarial_Gaming.md`](../dependencies/Dep_03_Explainable_AI_LIME_SHAP_and_Counterfactuals/03_Counterfactual_Explanations_and_Adversarial_Gaming.md)

ප්‍රායෝගිකව Black-Box ආකෘතියක තීරණ පැහැදිලි කිරීම සඳහා ප්‍රධාන තාක්ෂණික ක්‍රමවේද 3ක් භාවිතා වේ:

### 5.1 Feature Importance (ලක්ෂණ වැදගත්කම)
ලබා දුන් පිළිතුර තීරණය කිරීමට වැඩිම බලපෑමක් කළේ කුමන සාධකද? (උදාහරණයක් ලෙස: අයදුම්කරුගේ **Income (ආදායම)** ද, **Postcode (තැපැල් කේතය / පදිංචි ප්‍රදේශය)** ද, නැතහොත් **Age (වයස)** ද?). Postcode එකට ඉහළ බරක් ලැබී ඇත්නම් එය වාර්ගික හෝ සමාජ-ආර්ථික වෙනස්කම් කිරීමකට (**Proxy Discrimination**) සාක්ෂියක් විය හැකිය.

### 5.2 Counterfactual Explanations (ප්‍රති-සත්‍ය පැහැදිලි කිරීම්)
Wachter et al. (2017) විසින් හඳුන්වා දුන් **Counterfactual Explanations** මගින් Black-Box එකේ අභ්‍යන්තර බර (Weights) විවෘත නොකර, පරිශීලකයාට ප්‍රතිඵලය වෙනස් කර ගැනීමට අවශ්‍ය අවම වෙනස පෙන්වා දෙයි:
$$\mathbf{x}' = \arg\min_{\mathbf{x}'} \; d(\mathbf{x}, \mathbf{x}') \quad \text{subject to} \quad f(\mathbf{x}') = y_{\text{desired}}$$
* **උදාහරණය (Slide 12):** *"Had your income been 10% higher, the answer flips"* (ඔබේ ආදායම තව 10% කින් වැඩි වූයේ නම්, ණය ප්‍රතික්ෂේප වීමේ තීරණය අනුමත වීමක් බවට පත් වේ).
* **ඇයි මෙය විශිෂ්ට වන්නේ?** එය **Honest (අවංක)**, **Checkable (පරීක්ෂා කර බැලිය හැකි)**, සහ **Actionable (පරිශීලකයාට ක්‍රියාත්මක විය හැකි)** පැහැදිලි කිරීමකි!

### 5.3 LIME & SHAP: පරිවර්තකයන් මිස කළු පෙට්ටිය විවෘත කරන්නන් නොවේ!
* **LIME (Local Interpretable Model-agnostic Explanations):** එක් නිශ්චිත දත්ත ලක්ෂ්‍යයක් ($\mathbf{x}$) අවට කුඩා වෙනස්කම් (Perturbations) සිදු කර, එම ප්‍රදේශයට පමණක් ගැළපෙන සරල රේඛීය ආකෘතියක් ($g \in G$) ගොඩනගයි.
* **SHAP (SHapley Additive exPlanations):** Game Theory හි Shapley Values භාවිතා කරමින් එක් එක් විචල්‍යය අවසාන පුරෝකථනයට දැක්වූ ආන්තික දායකත්වය ($\phi_i$) ගණනය කරයි.
* **වැදගත්ම අවවාදය (Slide 12):** LIME සහ SHAP යනු වරකට එක් සිදුවීමක් පැහැදිලි කරන **පරිවර්තකයන් (Translators)** පමණි — ඒවා මගින් මුළු Black-Box එකම විවෘත වන්නේ නැත.
* **The Danger & The Fidelity Test:** පැහැදිලි කිරීම් යනු සිත සනසන, බැලූ බැල්මට ඇත්ත යැයි පෙනෙන එහෙත් වැරදි **Post-hoc stories** විය හැකිය.
  > **🧪 The Gold-Standard Test (Slide 12):** *"If the explanation can't predict the model's next answer, it isn't an explanation."* (ලබා දුන් පැහැදිලි කිරීම භාවිතා කර ආකෘතියේ මීළඟ පිළිතුර නිවැරදිව පුරෝකථනය කළ නොහැකි නම්, එය සැබෑ පැහැදිලි කිරීමක් නොවේ!).

---

## 6. Design Workshop: AI Loan Approval System Explainability Across 3 Audiences (`4_accountability...pdf` Slides 4–5)

එකම පැහැදිලි කිරීමක් සියලුම පාර්ශ්වයන්ට නොගැළපේ. **AI Loan Approval System** එකක් නිර්මාණය කිරීමේදී ප්‍රධාන ප්‍රේක්ෂක කණ්ඩායම් 3ක් (**Three Audiences**) සඳහා Explainability විශේෂාංග සැලසුම් කළ යුතු ආකාරය පන්ති කාමර වැඩමුළුවේදී (Slides 4–5) මෙසේ ගොඩනගන ලදී:

```mermaid
flowchart TB
    Model["🏦 AI Loan Approval System<br/>(Credit Scoring Engine)"]
    
    Model --> U["👤 1. End-Users (Loan Applicants)<br/>• Plain-language reason ('Insufficient income stability')<br/>• Counterfactual Recourse<br/>• Appeal / Challenge System to update recent status<br/>(job, debt history, income, marital status)"]
    
    Model --> R["⚖️ 2. Regulators (FCA / Central Bank / ICO)<br/>• Continuous Drift Monitoring over time<br/>• Subgroup Statistics & FPR / FNR Breakdown<br/>• Human-in-the-loop Review Logs<br/>• Verification of User Consent to limited data"]
    
    Model --> D["💻 3. Internal Developers (ML Engineers)<br/>• Feature Attribution Dashboard<br/>(Credit score, employment, guarantors, loan history)<br/>• Detect & eliminate unbalanced/proxy predictions"]

    style Model fill:#1E293B,stroke:#0F172A,color:#FFFFFF
    style U fill:#EFF6FF,stroke:#1D4ED8,color:#1E3A8A
    style R fill:#FEF3C7,stroke:#B45309,color:#78350F
    style D fill:#F3E8FF,stroke:#6D28D9,color:#4C1D95
```

1. **End-Users (ණය අයදුම්කරුවන් / පාරිභෝගිකයන්):**
   - **අවශ්‍යතාවය:** තමන්ගේ ණය ඉල්ලුම්පත ප්‍රතික්ෂේප වූයේ ඇයි සහ ඊළඟ වතාවේ එය අනුමත කර ගැනීමට කළ යුත්තේ කුමක්දැයි සරල බසින් දැනගැනීම.
   - **යෝජිත Design Features (Slides 4–5):**
     - *"Rejected because of insufficient income stability"* වැනි පැහැදිලි හේතු දැක්වීමක්.
     - **The Challenge / Appealing System:** පරිශීලකයාගේ මෑතකාලීන තොරතුරු (නව රැකියාව - Job, ගෙවා දැමූ ණය ඉතිහාසය - Debt history, වත්මන් ආදායම - Income, විවාහක තත්ත්වය - Marital status) යාවත්කාලීන කර නැවත සමාලෝචනයක් (Appeal) ඉල්ලීමට සහ අවසාන තීරණය පිළිබඳ පැහැදිලි තොරතුරු ලබා ගැනීමට හැකි නිතර යාවත්කාලීන වන පද්ධතියක්.
2. **Regulators (නියාමකයින් — උදා: FCA, ICO, මහ බැංකුව):**
   - **අවශ්‍යතාවය:** බැංකුවේ AI පද්ධතිය නීතියට අනුකූලද, එක් ජන කොට්ඨාසයකට අසාධාරණයක් (Bias) කරනවාද, සහ කාලයත් සමඟ පද්ධතියේ හැසිරීම වෙනස් වී ඇත්දැයි පරීක්ෂා කිරීම.
   - **යෝජිත Design Features (Slides 4–5):**
     - **Drift Monitoring:** AI පද්ධතිය එහි මුල් අරමුණෙන් බැහැර නොවන බවට (Model Drift) අඛණ්ඩව නිරීක්ෂණය කිරීම.
     - **Statistical Charts & Error Rates:** ජන කණ්ඩායම් අනුව **False Positive Rate (FPR)** සහ **False Negative Rate (FNR)** දැක්වෙන සංඛ්‍යාලේඛන ප්‍රස්තාර සහ ඒවා මිනිස් නිලධාරියෙකු විසින් සමාලෝචනය කිරීම (**Review of stats by a human**).
     - **Consent Verification:** සීමිත දත්ත ප්‍රමාණයක් පමණක් භාවිතා කිරීමට පාරිභෝගික කැමැත්ත (**Consent to limited data**) නිසි ලෙස ලබාගෙන ඇති බව තහවුරු කිරීම.
3. **Developers Inside the Company (ආයතනය තුළ සිටින මෘදුකාංග/AI ඉංජිනේරුවන්):**
   - **අවශ්‍යතාවය:** ආකෘතියේ දෝෂ සෙවීම (Debugging) සහ අසමතුලිත පුරෝකථන (Unbalanced predictions) වැළැක්වීම.
   - **යෝජිත Design Features (Slide 5):**
     - **Feature Attribution Dashboard:** එක් එක් ප්‍රවර්ගය (**Credit Score**, **Employment**, **Guarantors**, **Past Loan History**) සමස්ත තීරණයට කොපමණ බලපෑමක් කළේද යන්න පෙන්වන තාක්ෂණික Dashboard එකක් මගින් අසමතුලිත හෝ පක්ෂග්‍රාහී පුරෝකථන හඳුනාගෙන නිවැරදි කිරීම.

---

## 7. What Are the Limits of Explainability? පැහැදිලි කළ හැකි බවේ සීමාවන් 5 (`4_accountability...pdf` Slide 6)

Explainability යනු සියලුම ගැටලු විසඳන මැජික් බෙහෙතක් නොවේ. දේශන සටහන්වල (Slide 6) Explainability හි ප්‍රධාන සීමාවන් 5ක් පෙන්වා දී ඇත:

1. **Audience Granularity Mismatch (එක් එක් කණ්ඩායමට අවශ්‍ය තොරතුරු ප්‍රමාණය වෙනස් වීම):**
   - පාරිභෝගිකයාට, නියාමකයාට සහ Developer ට අවශ්‍ය විස්තර මට්ටම (Level of description) සහ තොරතුරු ප්‍රමාණය හාත්පසින්ම වෙනස් වේ.
2. **Gaming / Misusing the System (පද්ධතිය අවභාවිතා කිරීම සහ උපායශීලීව රැවටීම):**
   - ඉතා ඉහළ මට්ටමක Explainability ලබා දීමෙන් (උදා: නිශ්චිත ලකුණු දෙන සූත්‍රය සහ Thresholds හෙළි කිරීමෙන්) ඇතැම් පරිශීලකයින්ට සැබෑ සුදුසුකම් නොමැතිව පද්ධතිය රවටා (**Gaming the system / Adversarial Exploitation / Goodhart's Law**) අනුමැතිය ලබා ගැනීමට ඉඩ සැලසේ.
3. **Model Complexity (ආකෘතියේ අධික සංකීර්ණත්වය):**
   - විශාල Neural Networks (**Large Neural Networks / Foundation Models**) තුළ විචල්‍යයන් මිලියන/බිලියන ගණනක් රේඛීය නොවන (Non-linear) ලෙස අන්තර්ක්‍රියා කරන බැවින්, ඒවා සරල මිනිස් වාක්‍යයකට ලඝු කිරීම තාක්ෂණිකව අසීරුය.
4. **Presence or Absence of Credible Data (විශ්වාසදායක දත්ත පැවතීම හෝ නොපැවතීම):**
   - ආකෘතිය පුහුණු කළ දත්ත දෝෂ සහිත නම් හෝ විශ්වාසදායක නොවේ නම්, ඒ මත ගොඩනගන කිසිදු පැහැදිලි කිරීමක් අර්ථවත් නොවේ.
5. **Over-Explaining / Information Overload (ඕනෑවට වඩා පැහැදිලි කිරීමෙන් ඇතිවන ව්‍යාකූලත්වය):**
   - *"It would be nice to know where my score is derived from (i.e. Contracts, previous loans etc.). However, if we get shown everything on how each aspect is scored, that data could be confusing."* — පරිශීලකයෙකුට විචල්‍ය 500ක ගණිතමය ලකුණු සියල්ලම එකවර පෙන්වීමෙන් ඔහු සවිබල ගැන්වෙනවා වෙනුවට දැඩි ව්‍යාකූලත්වයකට (**Information Overload**) පත් වේ.

---

## 8. The Legal Right to Reasons: හේතු දැනගැනීමේ නීතිමය අයිතිය (Week 2&3 Slide 13)

> [!TIP]
> **🔗 Prerequisite Deep-Dive (පූර්ව දැනුම සඳහා):**
> **GDPR Article 22**, **CJEU SCHUFA Ruling (2023)**, **UK Data (Use and Access) Act 2025**, සහ **Sri Lanka PDPA No. 9 of 2022** හි ස්වයංක්‍රීය තීරණ ගැනීමේ නීතිමය වගන්ති පිළිබඳ සම්පූර්ණ විශ්ලේෂණය සඳහා මෙම Dependency පාඩම බලන්න:  
> 👉 [`03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md`](../dependencies/Dep_04_Privacy_Enhancing_Technologies_and_Data_Protection_Law/03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md)

| නීතිමය රාමුව (Legal Framework) | ප්‍රධාන විධිවිධාන (Core Legal Provisions) | ප්‍රායෝගික සීමාවන් සහ අභියෝග (Limits & Challenges) |
| :--- | :--- | :--- |
| **1. EU/UK GDPR (2018) — Article 22 & Articles 13–15** | පුද්ගලයෙකුට නීතිමය හෝ ඊට සමාන බරපතල බලපෑමක් ඇති කරන **තනිකරම ස්වයංක්‍රීය තීරණ (Solely automated decisions with major effect)** ගැනීම තහනම් කරයි; ක්‍රියාවලිය තුළ **සැබෑ මිනිස් මැදිහත්වීමක් (A human genuinely in the loop)** තිබිය යුතුය. | **"Right to an Explanation" විවාදය:** GDPR හි Article 15 මගින් *"meaningful information about the logic involved"* ඉල්ලා සිටියත්, තනි තීරණයකට පසු-විපරම් හේතු (Ex-post explanation) කොපමණ ගැඹුරකින් දිය යුතුද යන්න තවමත් අධිකරණ මගින් තීරණය කරමින් පවතී. |
| **2. EU AI Act (Regulation 2024/1689)** | **High-Risk Systems (Article 13):** භාවිතා කරන්නන්ට (Deployers) ප්‍රතිඵල නිවැරදිව තේරුම් ගත හැකි වන පරිදි **Interpretable** විය යුතු අතර පැහැදිලි **Instructions for Use** තිබිය යුතුය.<br/>**August 2026 සිට (Article 50 Limited Risk):** Chatbots තමන් AI බව හෙළි කළ යුතු අතර, **Synthetic Content (Deepfakes)** පැහැදිලිව ලේබල් කළ යුතුය. | **Trade Secrets (වෙළඳ රහස්):** සමාගම් තම බුද්ධිමය දේපළ (Proprietary IP) ආරක්ෂා කිරීමට Trade Secrets නීති පලිහක් ලෙස භාවිතා කරයි. එසේම එක් තීරණයක් පැහැදිලි කිරීම $\neq$ මුළු පද්ධතියම තේරුම් ගැනීම. |
| **3. Sri Lanka PDPA (Act No. 9 of 2022 / 2021 Bill)** | ශ්‍රී ලංකාවේ පුද්ගලික දත්ත ආරක්ෂණ පනත (PDPA Section 18) මගින්ද ස්වයංක්‍රීය තීරණ ගැනීම් සම්බන්ධයෙන් පුරවැසියන්ට අයිතිවාසිකම් **කඩදාසි මත (On paper)** ලබා දී ඇත. | ශ්‍රී ලංකාව තුළ මේ සම්බන්ධයෙන් අධිකරණ නඩු තීන්දු (**Case law**) තවමත් නොමැති තරම්ය; බලාත්මක කිරීම (Enforcement) ආරම්භක අවධියේ පවතී. |

---

## 🛠️ 9. Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### අභ්‍යාසය: AI Loan Approval පද්ධතියක් සඳහා 3-Audience Explainability සහ Counterfactual Recourse එන්ජිමක් Python වලින් ගොඩනැගීම

පහත දැක්වෙන Python කේතය මගින් බැංකු ණය අනුමත කිරීමේ ආකෘතියක් පුහුණු කර, `4_accountability_transparency_explainability.pdf` හි Slides 4–5 හි සඳහන් **End-User**, **Regulator**, සහ **Internal Developer** යන ප්‍රේක්ෂකයින් තිදෙනාටම ගැළපෙන XAI වාර්තා සහ **Slide 12 හි Fidelity Test** එක ස්වයංක්‍රීයව ජනනය කරයි.

```python
import numpy as np

# 1. Define a Credit Scoring Model (Logistic / Scorecard Hybrid)
feature_names = ["Annual_Income_GBP", "Income_Stability_Yrs", "Debt_to_Income_Pct", "Credit_Score"]
weights = np.array([0.00006, 0.45, -0.06, 0.008])
bias = -6.20

def predict_prob(x):
    z = np.dot(x, weights) + bias
    return 1.0 / (1.0 + np.exp(-z))

# Applicant profile: £36,000 income, 1.5 yrs stability, 42% DTI, 610 Credit Score
applicant = np.array([36000.0, 1.5, 42.0, 610.0])
prob = predict_prob(applicant)

print("=== 1. END-USER REPORT (Loan Applicant) ===")
print(f"Decision: {'APPROVED' if prob >= 0.5 else 'REJECTED'} (Approval Probability: {prob:.3f})")
print("Primary Reason: Rejected due to insufficient income stability (1.5 years) and high debt-to-income ratio (42%).")

# Counterfactual Search: What minimum change flips the decision to >= 0.50?
for inc_boost in np.linspace(1.0, 1.5, 51):
    cf_x = applicant.copy()
    cf_x[0] *= inc_boost
    if predict_prob(cf_x) >= 0.50:
        print(f"Actionable Counterfactual 1: Increase Annual Income by {(inc_boost-1)*100:.0f}% (to £{cf_x[0]:,.0f}) -> Decision FLIPS to APPROVED!")
        break

for dti_cut in range(1, 30):
    cf_x2 = applicant.copy()
    cf_x2[2] -= dti_cut
    if predict_prob(cf_x2) >= 0.50:
        print(f"Actionable Counterfactual 2: Reduce Debt-to-Income ratio by {dti_cut}% (to {cf_x2[2]:.0f}%) -> Decision FLIPS to APPROVED!")
        break

print("\n=== 2. INTERNAL DEVELOPER DASHBOARD (Feature Log-Odds Contributions) ===")
baseline = np.array([40000.0, 3.0, 30.0, 650.0]) # Average approved applicant
contributions = (applicant - baseline) * weights
for name, val, contrib in zip(feature_names, applicant, contributions):
    print(f"  {name:22s} | Value: {val:8.1f} | Contribution vs Baseline: {contrib:+.3f}")

print("\n=== 3. SLIDE 12 FIDELITY TEST ===")
# Does our local linear attribution exactly predict the log-odds shift of the next answer?
next_applicant = np.array([41400.0, 1.5, 42.0, 610.0])
predicted_shift = np.dot(next_applicant - applicant, weights)
actual_shift = (np.dot(next_applicant, weights) + bias) - (np.dot(applicant, weights) + bias)
print(f"Predicted Log-Odds Shift: {predicted_shift:+.4f} | Actual Model Shift: {actual_shift:+.4f} -> FAITHFUL EXPLANATION!")
```

---

## 📝 10. Exam Revision Cheat Sheet (විභාග පුනරීක්ෂණ කෙටි සටහන)

> [!IMPORTANT]
> **විභාගයට අනිවාර්යයෙන්ම මතක තබා ගත යුතු කරුණු (High-Yield Exam Takeaways):**
> 1. **ATE Triad (`3_privacy.pdf` Slides 18–20):**
>    - **Accountability (Red):** *Who is responsible if it fails?* (Ownership of consequences — Poll: 10 votes).
>    - **Transparency (Yellow):** *How open is the process?* (Making the process inspectable $\neq$ full technical disclosure — Poll: 10 votes).
>    - **Explainability (Green):** *Why did it make this decision?* (Justification of outcomes tailored to the audience — Poll: 12 votes).
> 2. **Why Seeing Matters (Slide 10):** Appeal (cannot challenge what you cannot state), Trust, Safety (debug/certify), Democracy (public bodies owe public reasons).
> 3. **Interpretability vs. Explainability (Slide 11):** **Interpretability** = intrinsic white-box scorecard a human can fully follow; **Explainability** = post-hoc story about one decision (risk of post-hoc rationalisation).
> 4. **XAI Fidelity Test (Slide 12):** *"If the explanation can't predict the model's next answer, it isn't an explanation."*
> 5. **3-Audience Loan Design (Slides 4–5):** **End-Users** (plain reasons + counterfactuals + challenge/appeal portal to update status); **Regulators** (drift monitoring + human review of FPR/FNR stats + consent verification); **Developers** (feature attribution dashboard across credit score, employment, guarantors, loan history).
> 6. **5 Limits of Explainability (Slide 6):** (1) Audience granularity differences, (2) Gaming/misusing the system, (3) Model complexity, (4) Credible data presence/absence, (5) Over-explaining / Information overload.
> 7. **Legal Right to Reasons (Slide 13):** **GDPR Art. 22** (no solely automated decisions with major effect; human in the loop); **EU AI Act** (high-risk interpretability + Aug 2026 chatbot/synthetic content labelling); **Sri Lanka PDPA (2021/2022)** (automated decision rights on paper, minimal case law yet).
