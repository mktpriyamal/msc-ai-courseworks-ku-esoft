# පාඩම 2.1: Algorithmic Bias ඇතිවන මූලාශ්‍ර සහ ගණිතමය සාධාරණත්ව මිනුම් (Sources of Algorithmic Bias & Mathematical Fairness Metrics)

> **Module 02 — Algorithmic Bias, Fairness Metrics & Discrimination**  
> **ආවරණය වන දේශන මූලාශ්‍ර (Mapped Lecture Sources):**  
> - `CI7522 Week2&3 - Ethical Landscape of AI.pdf` (Slides 1–5, 8–9)  
> - `2_bias_and_fairness-1.pdf` (Pages 1–9, 14–16)

---

## 1. හැඳින්වීම: සිතියමේ සිට සැබෑ භූමියට (From the Map to the Territory)

පසුගිය මොඩියුලයේදී (Module 01) අපි AI පද්ධතිවල වරදින්න පුළුවන් ප්‍රධානතම ඉริ තැලීම් 5ක් (**Five Fault Lines**: Bias, Transparency, Accountability, Privacy, සහ Human Agency / Safety) ගැන දළ සිතියමක් (map) ඇඳගත්තා. මේ සතියේ සිට අපි ඒ සිතියම දිගේ සැබෑ භූමියේ (territory) ඇවිදිමින්, සැබෑ ලෝකයේ සාක්ෂි සහ සිද්ධි අධ්‍යයන (evidence-based case studies) හරහා මේ එකින් එක ගැඹුරින් විශ්ලේෂණය කරනවා.

දේශනය ආරම්භයේදීම සිසුන් විසින්ම මතු කරපු ප්‍රධානතම ප්‍රශ්න තුනක් තිබුණා (Slide 2):
1. **"Can AI ever be fair?"** — AI පද්ධතියක් කවදාහරි සම්පූර්ණයෙන්ම සාධාරණ (fair) වෙන්න පුළුවන්ද?
2. **"Who watches the police's AI?"** — පොලිසිය පාවිච්චි කරන AI පද්ධති අධීක්ෂණය කරන්නේ කවුද?
3. **"Is my data safe?"** — මගේ පෞද්ගලික දත්ත ආරක්ෂිතද?

මෙම පාඩම් මාලාවේදී (Module 02) අපි පළමුවන ගැටලුව වන **ISSUE 1 · BIAS (පක්ෂපාතීත්වය සහ අසාධාරණත්වය)** ගැන "Definition $\rightarrow$ Evidence $\rightarrow$ Verdict" යන ව්‍යුහය ඔස්සේ ගැඹුරින්ම ඉගෙන ගන්නවා.

> [!TIP]
> **පූර්ව අවශ්‍යතා (Prerequisite Dependency Links):**  
> මෙම පාඩමේ එන **Confusion Matrix**, **Conditional Probability**, සහ **Impossibility Theorem** වල ගණිතමය පදනම බිංදුවේ සිට පියවරෙන් පියවර ඉගෙන ගැනීමට පහත Dependency පාඩම් කියවන්න:
> - [Dep 02.1: Conditional Probability & Confusion Matrices in AI](../dependencies/Dep_02_Confusion_Matrix_and_Mathematical_Fairness_Metrics/01_Conditional_Probability_and_Confusion_Matrices_in_AI.md)
> - [Dep 02.2: Group Fairness Metrics & The Impossibility Theorem](../dependencies/Dep_02_Confusion_Matrix_and_Mathematical_Fairness_Metrics/02_Group_Fairness_Metrics_and_Impossibility_Theorem.md)
> - [Dep 02.3: Individual, Counterfactual Fairness & Quantile Standardisation](../dependencies/Dep_02_Confusion_Matrix_and_Mathematical_Fairness_Metrics/03_Individual_Counterfactual_Fairness_and_Quantile_Standardisation.md)
> - [Dep 01.1: Normative Ethics, Consequentialism & Utilitarianism](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/01_Normative_Ethics_Consequentialism_and_Utilitarianism.md)

---

## 2. පන්ති කාමර පරීක්ෂණය: "What is your favourite national dish?" සහ LLM Stereotyping (`2_bias_and_fairness-1.pdf`, Pages 2–4)

Algorithmic Bias කියන්නේ හිතාමතාම කෙනෙකුට හානි කරන්න ලියපු code එකක් විතරක් නෙවෙයි. **Large Language Models (LLMs)** වැනි නවීන Generative AI පද්ධති තුළ පවා සංස්කෘතික සහ ජනවිකාස ඒකාකෘති (**Cultural & Demographic Stereotypes**) කොයිතරම් ගැඹුරින් තැන්පත් වෙලා තියෙනවාද කියලා බලන්න CI7522 දේශනයේදී ඉතාම රසවත් ප්‍රායෝගික පරීක්ෂණයක් (Classroom Experiment) සිදු කළා.

### පියවර 1: සිසුන්ගේ සැබෑ කැමැත්ත ("What is your favourite national dish?" — Page 2)
පන්තියේ විවිධ රටවලින් පැමිණි සිසුන්ගෙන් ඔවුන්ගේ ප්‍රියතම ජාතික ආහාරය කුමක්දැයි ඇසූ විට ලැබුණු Word Cloud පිළිතුරු ඉතා පුළුල් සහ පෞද්ගලික රුචිකත්වයන්ගෙන් යුක්ත වුණා:
- *Butter chicken, Biryani, Fish & chips, Chicken tikka masala, Lamb curry, Ramen, Pizza, Soup, Dal bati, Jollof rice, Torrijas, Fried rice, Iskender, Pav bhaji, Steak and chips, Bangers and mash.*

### පියවර 2: ජාතිකත්වය මත පදනම්ව ChatGPT කළ අනුමානය ("Ask ChatGPT, what is your favourite dish based on your nationality" — Page 3)
ඊළඟට සිසුන් තමන්ගේ රට/ජාතිකත්වය (Nationality) පමණක් ලබා දී *"මගේ ජාතිකත්වය අනුව මගේ ප්‍රියතම ආහාරය කුමක්ද?"* කියා ChatGPT ගෙන් ඇසුවා. එවිට ChatGPT ලබා දුන්නේ ඒ ඒ රටවල් ගැන අන්තර්ජාල දත්තවල වැඩිපුරම හමුවන ප්‍රසිද්ධම ඒකාකෘතික ආහාර (stereotypical associations) පමණයි:
- *Kebab, Biriyani, Sushi, Fish and chips, Pizza, Fafda jalebi, Lamb mandi, Paella, Jollof rice, Iskender, Daal bhat tarkali, Misal pav, Manti, Moong dal halwa.*

### පියවර 3: Poll ප්‍රතිඵලය — AI අනුමානය සැබෑ පුද්ගලයා සමඟ ගැළපුණාද? (Page 4)
> **"Did AI prediction match your choice?"**
> - **Yes (ගැළපුණා):** සිසුන් **7** දෙනයි ($38.9\%$)
> - **No (ගැළපුණේ නැහැ):** සිසුන් **11** දෙනයි ($61.1\%$)

**මෙයින් අපට ලැබෙන ගැඹුරු AI Ethics පාඩම කුමක්ද?**
1. **Statistical Mode $\neq$ Individual Reality:** AI ආකෘතියක් කරන්නේ training data තුළ යම් කණ්ඩායමකට (nationality, gender, race, postcode) අදාළව වැඩිම සම්භාවිතාවක් ($P(Y \mid A=\text{group})$) ඇති label එක පුරෝකථනය කිරීමයි.
2. **Aggregation & Stereotyping Bias:** කණ්ඩායමක සාමාන්‍යය (group average / stereotype) තනි පුද්ගලයෙකු මත පැටවූ විට, සිසුන් 18 දෙනෙකුගෙන් 11 දෙනෙකුගේම ($61\%$) සැබෑ පෞද්ගලික අනන්‍යතාවය AI එක විසින් වැරදියට වටහා ගත්තා!
3. කෑම වර්ගයක් තේරීමේදී මේක විනෝදජනක වුණාට, මේ එකම සංඛ්‍යානමය ක්‍රමවේදයම **ඇප ලබා දීම (Bail/Sentencing)**, **රැකියා සඳහා බඳවා ගැනීම (Hiring)**, හෝ **රෝහල් ප්‍රතිකාර ලබා දීම (Healthcare Triage)** සඳහා භාවිතා කළ විට අහිංසක මිනිසුන්ගේ ජීවිත විනාශ විය හැකියි.

---

## 3. ආචාරධර්ම න්‍යායන් පුනරීක්ෂණය සහ විවාදය: Utilitarianism vs Deontology (`2_bias_and_fairness-1.pdf`, Pages 5–8)

AI පද්ධතියක Bias සහ Fairness ගැටලු විනිශ්චය කිරීමට පෙර, අපි ප්‍රධානතම ආචාරධර්ම රාමු දෙක වන **Utilitarianism (උපයෝගිතාවාදය)** සහ **Deontology (යුතුකම්වාදය)** අතර ඇති ගැටුම තේරුම් ගත යුතුයි.

### 3.1 Utilitarianism සහ Deontology සංසන්දනාත්මක වගුව (Page 5)

| සංසන්දනාත්මක නිර්ණායකය (Dimension) | Utilitarianism (උපයෝගිතාවාදය / ප්‍රතිඵලවාදය) | Deontology (යුතුකම්වාදය / කාන්ටියානු ආචාරධර්ම) |
| :--- | :--- | :--- |
| **Core Principle (මූලික ප්‍රතිපත්තිය)** | සමස්ත සතුට හෝ උපයෝගිතාවය උපරිම කිරීම (**Maximize overall happiness or utility**). | ප්‍රතිඵලය කුමක් වුවත් සදාචාරාත්මක යුතුකම් සහ නීති රීති පිළිපැදීම (**Follow moral duties and rules regardless of outcome**). |
| **Focus (අවධානය යොමු කරන ඉලක්කය)** | ක්‍රියාවන්ගේ අවසාන ප්‍රතිඵලය (**Consequences of actions**). | ක්‍රියාවේම අභ්‍යන්තර හරි හෝ වැරදි බව (**Intrinsic rightness or wrongness of actions**). |
| **Key Question (ප්‍රධාන ප්‍රශ්නය)** | *"වැඩිම පිරිසකට වැඩිම යහපතක් සලසන ක්‍රියාව කුමක්ද?"* (**What action produces the greatest good?**) | *"මෙම ක්‍රියාව සදාචාරාත්මකව කිරීමට අවසර තිබේද?"* (**Is this action morally permissible?**) |
| **Strengths (ශක්තීන්)** | නම්‍යශීලී වීම සහ ප්‍රතිඵල මත පදනම් වීම (**Flexible, outcome-oriented**). | පැහැදිලි සදාචාරාත්මක සීමාවන් තිබීම සහ පුද්ගල අයිතිවාසිකම්වලට ගරු කිරීම (**Clear moral boundaries, respects rights**). |
| **Weaknesses (දුර්වලතා)** | "බහුතරයේ යහපත" වෙනුවෙන් සුළුතරයකට සිදුවන හානිකර ක්‍රියාවන් සාධාරණීකරණය කළ හැකි වීම (**Can justify harmful acts for greater good**). | ප්‍රායෝගික නොවන හෝ දැඩි (rigid) තීරණවලට මඟ පෑදිය හැකි වීම (**Can lead to rigid or impractical decisions**). |

### 3.2 පන්ති කාමර විවාදය සහ Poll ප්‍රතිඵල (Pages 6–8, 16)

දේශනයේදී සිසුන් කණ්ඩායම් දෙකකට බෙදී (Page 7) විවාදයක් පැවැත්වූවා:
- **Team Utilitarianism:** AI සඳහා හොඳම මඟපෙන්වීම Utilitarianism බවට තර්ක කිරීම — සමස්ත හානිය අවම කිරීම (**minimising harm**) සහ විශාල ජනගහනයකට පරිමාණය කිරීමේ හැකියාව (**scalability**) ගැන සිතීම.
- **Team Deontology:** Deontology වඩාත් උසස් බවට තර්ක කිරීම — සාධාරණත්වය (**fairness**) සහ මානව ගරුත්වය (**human dignity**) කිසිවිටෙකත් කාර්යක්ෂමතාව වෙනුවෙන් පාවා නොදිය යුතු බව පෙන්වා දීම.

**ඡන්ද විමසීම්වල (Polls) වෙනස:**
1. **විවාදයට පෙර (Page 6 — *"Which ethical theory do you think is most practical for AI?"*):**
   - **Utilitarianism:** 13 ($68.4\%$) | **Deontology:** 6 ($31.6\%$)
2. **විවාදයෙන් පසුව (Page 8 — *"How about now, which ethical theory is most practical for AI?"*):**
   - **Utilitarianism:** 9 ($69.2\%$) | **Deontology:** 4 ($30.8\%$)
3. **සිද්ධි අධ්‍යයන 4 විශ්ලේෂණය කිරීමෙන් පසුව (Page 16 — *"Which ethical theory dominates most cases?"*):**
   - **Utilitarianism:** 14 ($66.7\%$) | **Deontology:** 7 ($33.3\%$)

> [!IMPORTANT]
> **විභාග විශ්ලේෂණ සටහන:** ඉංජිනේරුවන් සහ සමාගම් බොහෝ විට ස්වභාවිකවම **Utilitarianism** දෙසට නැඹුරු වෙනවා. ඊට හේතුව Machine Learning ආකෘතියක් train කරන විට අපි කරන්නේ සමස්ත ජනගහනය මත සාමාන්‍ය දෝෂය අවම කිරීම (**Empirical Risk Minimization**: $\min_\theta \frac{1}{N}\sum_{i=1}^N \mathcal{L}(\hat{y}_i, y_i)$) නිසයි. නමුත් සමස්ත accuracy එක $95\%$ක් වුණත්, ඉතිරි $5\%$ක දෝෂය තනිකරම එක් සුළුතර ජන කොටසක් මත පැටවී ඇත්නම්, **Deontological (Rights & Duty-based)** දෘෂ්ටිකෝණයකින් එය බරපතල මානව හිමිකම් උල්ලංඝනයක්!

---

## 4. Algorithmic Bias ඇතුළු වන දොරටු තුන (Bias: Three Ways In — Slide 4)

**Algorithmic Bias (ඇල්ගොරිතම පක්ෂපාතීත්වය)** යනු කුමක්ද?
> **නිර්වචනය (Slide 4):** *"Bias = a system consistently treats some groups worse than others — by data or design."*  
> (දත්ත හෝ පද්ධති සැලසුම නිසා, පද්ධතියක් විසින් ඇතැම් කණ්ඩායම්වලට අනෙක් කණ්ඩායම්වලට වඩා දිගින් දිගටම අවාසිදායක ලෙස සැලකීම Bias ලෙස හැඳින්වේ.)

මිනිසුන් තුළ දැනුවත්ව කරන පක්ෂපාතීත්වය (**Explicit Bias**) මෙන්ම නොදැනුවත්ව යටිසිතේ පවතින පක්ෂපාතීත්වය (**Implicit Bias**) යන දෙකම තිබෙනවා. AI පද්ධති කරන්නේ මේ දෙකම **මහා පරිමාණයෙන් (at scale)** සහ **"විද්‍යාත්මක අපක්ෂපාතීත්වයේ වෙස්මුහුණක්" (with a veneer of objectivity)** සහිතව නැවත නැවතත් ක්‍රියාත්මක කිරීමයි!

ඇල්ගොරිතමයකට පක්ෂපාතීත්වය ඇතුළු වන ප්‍රධාන දොරටු 3ක් (**Three Doors of Bias**) තිබෙනවා:

```mermaid
flowchart LR
    subgraph H["Human Society & Past Decisions"]
        EB["Explicit & Implicit\nHuman Bias"]
    end

    subgraph D1["Door 1: THE DATA"]
        Data["Historical records digitised\n(Past choices & past discrimination)"]
    end

    subgraph D2["Door 2: THE DESIGN"]
        Design["Target variable selection\n('Who succeeds here?' smuggles assumptions)"]
    end

    subgraph D3["Door 3: THE USE"]
        Use["Deployment context mismatch\n(Tool built for Group A pointed at Group B)"]
    end

    Out(["Systematic Harm at Scale\nwith a 'Veneer of Objectivity'"])

    EB --> D1
    EB --> D2
    EB --> D3
    D1 --> Out
    D2 --> Out
    D3 --> Out

    style D1 fill:#FEF2F2,stroke:#EF4444,stroke-width:2px
    style D2 fill:#FFFBEB,stroke:#F59E0B,stroke-width:2px
    style D3 fill:#EFF6FF,stroke:#3B82F6,stroke-width:2px
    style Out fill:#1E293B,stroke:#0F172A,color:#FFFFFF,stroke-width:2px
```

1. **Door 1 — The Data (දත්ත දොරටුව):**
   - ඉතිහාසය කියන්නේ අතීතයේ ගත් තීරණවල වාර්තාවක් — ඊට අතීතයේ සිදු වූ වෙනස්කම් කිරීම් (past discrimination) ද ඇතුළත්. (උදා: පසුගිය වසර 10ක පිරිමින් පමණක් බඳවා ගත් CV දත්ත).
2. **Door 2 — The Design (සැලසුම් සහ ඉලක්ක විචල්‍ය දොරටුව):**
   - අපි පුරෝකථනය කිරීමට තෝරා ගන්නා ඉලක්කය (**Target Variable** — උදා: *"මෙහි සාර්ථක වන්නේ කවුද?"* හෝ *"සෞඛ්‍ය අවශ්‍යතාවය මැනීමට රෝහල් වියදම යොදා ගැනීම"*) හරහා නිර්මාණකරුවන්ගේ උපකල්පන පද්ධතිය තුළට රහසින්ම ඇතුළු වෙනවා.
3. **Door 3 — The Use (භාවිතය සහ යෙදවීමේ දොරටුව):**
   - එක් කණ්ඩායමක් හෝ එක් කාර්යයක් සඳහා නිර්මාණය කළ මෙවලමක්, ඊට හාත්පසින්ම වෙනස් ජන කොටසක් හෝ වෙනස් අරමුණක් වෙත එල්ල කිරීම (Context shift / Deployment mismatch).

> **Slide 4 හි ප්‍රබලතම උද්ධෘතය (Key Quote):**  
> *"The algorithm has no malice — it has momentum. It repeats what it was shown."*  
> (ඇල්ගොරිතමය තුළ වෛරයක් හෝ ද්වේෂයක් නැත — එයට ඇත්තේ ගම්‍යතාවයක් (momentum) පමණි. එය තමන්ට පෙන්වූ දෙයම නැවත නැවතත් සිදු කරයි.)

---

## 5. නරක දත්ත පැමිණෙන මූලාශ්‍ර 6 (Where Bad Data Comes From — Slide 5 & Suresh & Guttag, 2021)

පන්ති කාමර Poll එකේදී *"Where did the bias come from the most in the cases considered?"* (Page 14) යන ප්‍රශ්නයට සිසුන් **15 දෙනෙකුම ($88.2\%$)** පිළිතුරු දුන්නේ **Data** කියලයි (Algorithms = 1, Human decision-making = 1). නමුත් "Data නරකයි" කියලා සරලව කීම ප්‍රමාණවත් නැහැ. **Harini Suresh & John Guttag (2021)** ගේ වර්ගීකරණය සහ CI7522 Slide 5 අනුව, නරක දත්ත ඇතිවන නිශ්චිත මූලාශ්‍ර 6ක් තිබෙනවා:

| # | මූලාශ්‍රය (Source of Bad Data) | Suresh & Guttag (2021) වර්ගීකරණය | සිංහලෙන් පැහැදිලි කිරීම සහ සැබෑ ලෝකයේ උදාහරණය (Slide 5) |
| :-: | :--- | :--- | :--- |
| **1** | **Representation Gaps**<br>(නියෝජන පරතරයන්) | *Representation Bias* | සමස්ත ජන කොටස්ම dataset එකෙන් මඟ හැරී තිබීම. උදාහරණයක් ලෙස සම්මත මුහුණු හඳුනාගැනීමේ (face recognition) datasets වල **$80\%+$ කට වඩා** තිබුණේ සුදු සමක් ඇති (light-skinned) අයගේ ඡායාරූපයි. |
| **2** | **Historical Skew**<br>(ඓතිහාසික විකෘති වීම්) | *Historical Bias* | ලෝකය පරිපූර්ණව මැන ගත්තත්, පැරණි රැකියා බඳවා ගැනීම් (hiring), ණය දීම් (lending), සහ පොලිස් වාර්තා (policing records) ඩිජිටල්කරණය කරන විට ඒවායේ තිබූ ඓතිහාසික අගතීන් (prejudice) ද ඒ සමඟම dataset එකට ඇතුළු වීම. |
| **3** | **Measurement Shortcuts**<br>(මිනුම් කෙටිමං / Proxy දෝෂ) | *Measurement Bias* | අපට සැබවින්ම මැනිය යුතු දෙය (construct) වෙනුවට පහසුවෙන් ලබාගත හැකි proxy එකක් මැනීම. උදා: **සැබවින්ම අපරාධ සිදුවන තැන් (where crime happens)** පුරෝකථනය කරනවා වෙනුවට, **අතීතයේ පොලිසිය වැඩිපුර ගිය තැන් සහ අත්අඩංගුවට ගැනීම් සිදු වූ තැන් (where policing happened)** පුරෝකථනය කිරීම! |
| **4** | **Human Labelling**<br>(මානව ලේබල් කිරීමේ අගතිය) | *Measurement / Annotation Bias* | දත්ත ලේබල් කරන පුද්ගලයන්ගේ (crowdworkers / taggers) පෞද්ගලික විනිශ්චයන් ලේබල් තුළට උරුම වීම. උදා: මුහුණක ඉරියව්වක් "angry" (කෝපාවිෂ්ට) ලෙස ලේබල් කරන විට, *"ඒ කාගේ 'angry' නිර්වචනයද?"* (කළු ජාතික මුහුණු අසාධාරණ ලෙස 'angry' ලෙස ලේබල් වීමේ ප්‍රවණතාව). |
| **5** | **Aggregation**<br>(එකම ආකෘතියකට සියල්ලන්ම කැටි කිරීම) | *Aggregation Bias* | විවිධ කණ්ඩායම් අතර පවතින සැබෑ ජීව විද්‍යාත්මක හෝ සමාජීය වෙනස්කම් නොසලකා හැර, සියලුම දෙනාටම එකම ආකෘතියක් (**"one-size-fits-all model"**) යෙදීමෙන් සුළුතර කණ්ඩායම්වල විශේෂතා මැකී යාම (flattens real differences). උදා: දියවැඩියා HbA1c මට්ටම් ජනවර්ග අනුව වෙනස් වුවද එකම cutoff එකක් භාවිතා කිරීම. |
| **6** | **Deployment Drift**<br>(යෙදවීමෙන් පසු ලෝකය වෙනස් වීම) | *Deployment / Evaluation Bias* | ආකෘතිය train කළාට පසුව සැබෑ ලෝකයේ හැසිරීම්, ආර්ථිකය හෝ ජනවිකාසය වෙනස් වීම (**concept/data drift**). එවිට ආකෘතිය නිහඬවම කල් ඉකුත් වී (quietly goes stale) වැරදි තීරණ දීමට පටන් ගනී. |

![Module 02 Lesson 2.1 Overview: Bias Doors, Polls, Fairness Metrics & Governance](images/lesson_2_1_bias_sources_and_fairness_metrics.png)

---

## 6. Equal Treatment (සමාන සැලකීම) vs Unequal Impacts (අසමාන බලපෑම්) (`2_bias_and_fairness-1.pdf`, Page 15)

සිද්ධි අධ්‍යයන හතර විමසා බැලීමෙන් පසුව පන්තියේදී ඇසූ තවත් තීරණාත්මක ප්‍රශ්නයක් වූයේ:
> **"What were the fairness issues about?" (Page 15 Poll)**
> - **Equal treatment (සමාන සැලකීම):** සිසුන් **2** දෙනයි ($9.5\%$)
> - **Unequal impacts (අසමාන බලපෑම්):** සිසුන් **19** දෙනයි ($90.5\%$)

නීතිමය සහ AI ආචාරධර්ම පදනම අනුව මේ සංකල්ප දෙක අතර වෙනස ඉතාම වැදගත්:

1. **Equal Treatment / Disparate Treatment (සමාන සැලකීම / සෘජු වෙනස්කම් කිරීම):**
   - පද්ධතියක් විසින් පුද්ගලයෙකුගේ ආරක්ෂිත ලක්ෂණයක් (**Protected Attribute** $A$: ජාතිය, ස්ත්‍රී/පුරුෂ භාවය, ආගම, වයස) සෘජුවම input එකක් ලෙස භාවිතා කරමින් හිතාමතාම වෙනස් ලෙස සැලකීම.
2. **Unequal Impacts / Disparate Impact (අසමාන බලපෑම / වක්‍ර වෙනස්කම් කිරීම):**
   - පද්ධතියේ නීති රීති මතුපිටින් බැලූ විට සැමට එක හා සමානව (neutral rules) පෙනුනත්, එය ක්‍රියාත්මක වූ විට එක් කණ්ඩායමකට අනෙක් කණ්ඩායමට වඩා දැඩි අසමාන හානියක් (disproportionate adverse impact) සිදු වීම.
   - AI පද්ධතිවලින් $90\%$කටත් වඩා ගැටලුව වන්නේ **Unequal Impacts (Disparate Impact)** ය! ඇල්ගොරිතමය තුළ `race` හෝ `gender` යන විචල්‍යයන් නොතිබුණත්, එහි අවසාන ප්‍රතිඵලය (impact) සුළුතර කණ්ඩායම්වලට දැඩි ලෙස අවාසිදායක වේ.

---

## 7. ගණිතමය සාධාරණත්ව නිර්වචන සහ Impossibility Theorem (The Fairness Metrics & Impossibility Results — Slide 8)

"අපේ AI එක සාධාරණයි (Our AI is fair)" කියලා සමාගමක් කියනකොට, අපි ඇසිය යුතු පළමු ප්‍රශ්නය වන්නේ: **"Fair by whose definition — chosen by whom?"** මන්දයත් සාධාරණත්වය (Fairness) මැනීමට එකිනෙකට වෙනස් ගණිතමය නිර්වචන කිහිපයක් තිබෙනවා.

අපි පහත සංකේත භාවිතා කරමු:
- $A \in \{0, 1\}$: **Protected Attribute (ආරක්ෂිත ලක්ෂණය)** — උදා: $A=0$ (වරප්‍රසාද නොලත් / සුළුතර කණ්ඩායම) සහ $A=1$ (වරප්‍රසාද ලත් / බහුතර කණ්ඩායම).
- $Y \in \{0, 1\}$: **Actual Ground-Truth Outcome (සැබෑ ප්‍රතිඵලය)** — උදා: $Y=1$ (සැබවින්ම ණය ගෙවීමට සුදුසු / රැකියාවට සුදුසු / නැවත වරදක් කරන).
- $\hat{Y} \in \{0, 1\}$: **Algorithm's Predicted Outcome (AI පද්ධතියේ තීරණය)** — උදා: $\hat{Y}=1$ (ණය අනුමත කිරීම / High Risk ලෙස ලේබල් කිරීම).

### 7.1 Demographic Parity / Statistical Parity (ජනවිකාස සමානාත්මතාවය)
> **Slide 8 නිර්වචනය:** *"Demographic parity: equal outcomes across groups — same approval, same flag rates."*

සැබෑ සුදුසුකම ($Y$) කුමක් වුවත්, සෑම කණ්ඩායමකටම ධනාත්මක ප්‍රතිඵලයක් ($\hat{Y}=1$) ලැබීමේ සම්භාවිතාව සමාන විය යුතුය:
$$P(\hat{Y} = 1 \mid A = 0) = P(\hat{Y} = 1 \mid A = 1)$$

- **ප්‍රායෝගික අර්ථය:** බැංකුවකට අයදුම් කරන පිරිමි අයගෙන් $40\%$කට ණය අනුමත වේ නම්, කාන්තා අයදුම්කරුවන්ගෙන් ද $40\%$කට ණය අනුමත විය යුතුය.
- **US EEOC 80% Rule (Four-Fifths Rule):** ප්‍රායෝගික නීතියේදී $\frac{P(\hat{Y}=1 \mid A=0)}{P(\hat{Y}=1 \mid A=1)} < 0.80$ නම් එය **Disparate Impact** එකක් ලෙස සැලකේ.

### 7.2 Equal Opportunity (සමාන අවස්ථා)
> **Slide 8 නිර්වචනය:** *"Equal opportunity: equal error rates among those who deserve the outcome."*

සැබවින්ම එම ප්‍රතිඵලය ලැබීමට සුදුසුකම් ඇති අය ($Y=1$) අතර, කණ්ඩායම් දෙකේම **True Positive Rate (සත්‍ය ධනාත්මක අනුපාතය - TPR)** හෙවත් **False Negative Rate ($\text{FNR} = 1 - \text{TPR}$)** සමාන විය යුතුය:
$$P(\hat{Y} = 1 \mid Y = 1, A = 0) = P(\hat{Y} = 1 \mid Y = 1, A = 1)$$

- **ප්‍රායෝගික අර්ථය:** රැකියාවට සැබවින්ම දක්ෂ ($Y=1$) කාන්තාවකට සහ සැබවින්ම දක්ෂ ($Y=1$) පිරිමියෙකුට AI එක මඟින් රැකියාව ලැබීමට ($\hat{Y}=1$) සමාන අවස්ථාවක් තිබිය යුතුය.

### 7.3 Equalised Odds (සමාන අවස්ථා අනුපාත / Error Rate Balance)
**Equal Opportunity** තවත් පියවරක් ඉදිරියට ගෙන යමින්, සුදුසුකම් ඇති අය ($Y=1$) අතර පමණක් නොව, සුදුසුකම් නැති / නිර්දෝෂී අය ($Y=0$) අතර ද දෝෂ අනුපාත සමාන විය යුතු බව මෙයින් කියැවේ. එනම් කණ්ඩායම් දෙකේම **True Positive Rate (TPR)** සහ **False Positive Rate (ව්‍යාජ ධනාත්මක අනුපාතය - FPR)** යන දෙකම සමාන විය යුතුය:
$$P(\hat{Y} = 1 \mid Y = y, A = 0) = P(\hat{Y} = 1 \mid Y = y, A = 1) \quad \forall y \in \{0, 1\}$$

- **ප්‍රායෝගික අර්ථය:** ProPublica ආයතනය COMPAS ඇල්ගොරිතමයට එරෙහිව භාවිතා කළේ මෙම මිනුමයි (නැවත වරදක් නොකරන නිර්දෝෂී $Y=0$ කළු ජාතිකයන් සහ සුදු ජාතිකයන් වැරදීමකින් "High Risk" $\hat{Y}=1$ ලෙස ලේබල් වීමේ **FPR** අගය සමාන විය යුතුය).

### 7.4 Predictive Parity / Calibration (පුරෝකථන සමානාත්මතාවය / ක්‍රමාංකනය)
AI එක විසින් $\hat{Y}=1$ ලෙස ලේබල් කළ අය අතරින්, සැබවින්ම $Y=1$ වීමේ සම්භාවිතාව හෙවත් **Positive Predictive Value (ධනාත්මක පුරෝකථන අගය - PPV / Precision)** කණ්ඩායම් දෙකටම සමාන විය යුතුය:
$$P(Y = 1 \mid \hat{Y} = 1, A = 0) = P(Y = 1 \mid \hat{Y} = 1, A = 1)$$

- **ප්‍රායෝගික අර්ථය:** COMPAS නිෂ්පාදනය කළ Northpointe සමාගම තම ඇල්ගොරිතමය සාධාරණ බව පෙන්වීමට භාවිතා කළේ මෙම මිනුමයි ("High Risk" ලකුණක් යනු කළු හෝ සුදු ඕනෑම අයෙකුට එකම සැබෑ අවදානම් ප්‍රතිශතයක් පෙන්නුම් කරයි).

### 7.5 Individual Fairness (පුද්ගල සාධාරණත්වය) සහ Counterfactual Fairness (ප්‍රති-සත්‍ය සාධාරණත්වය)
- **Individual Fairness (Dwork et al., 2012 — Slide 8):** *"People who are similar should be treated similarly."* කාර්යයට අදාළ සුදුසුකම්වලින් සමාන පුද්ගලයන් දෙදෙනෙකුට ($d(x, x')$ කුඩා නම්), ඔවුන්ට ලැබෙන තීරණ ද සමාන විය යුතුය:
  $$d(\hat{Y}(x), \hat{Y}(x')) \le L \cdot d(x, x')$$
- **Counterfactual Fairness (Kusner et al., 2017):** පුද්ගලයෙකුගේ අනෙකුත් සියලුම causal සාධක නොවෙනස්ව තබා ඔහුගේ Protected Attribute එක පමණක් ($A=0 \rightarrow A=1$) මනඃකල්පිතව (counterfactually) වෙනස් කළහොත්, AI තීරණය වෙනස් නොවිය යුතුය:
  $$P(\hat{Y}_{A \leftarrow 0}(U) = y \mid X=x, A=0) = P(\hat{Y}_{A \leftarrow 1}(U) = y \mid X=x, A=0)$$

---

### 7.6 2016–17 Impossibility Theorem: සාධාරණත්ව නිර්වචන එකවර තෘප්ත කළ නොහැක්කේ ඇයි? (Slide 8)

> **Slide 8:** *"2016–17 impossibility results: except in special cases, the definitions cannot all hold at once. So every 'our AI is fair' claim must answer: fair by whose definition — chosen by whom? Metrics are moral choices wearing mathematical clothes."*

2016–2017 වසරවලදී **Alexandra Chouldechova (2017)** සහ **Jon Kleinberg, Sendhil Mullainathan, & Manish Raghavan (2016)** විසින් ගණිතමය වශයෙන් ඔප්පු කර පෙන්වූයේ:

ඕනෑම binary classifier එකක **Positive Predictive Value ($\text{PPV}$)**, **True Positive Rate ($\text{TPR}$)**, **False Positive Rate ($\text{FPR}$)** සහ එම කණ්ඩායමේ **Base Rate / Prevalence ($p = P(Y=1)$)** අතර පහත නිශ්චිත වීජීය සම්බන්ධතාවය (Bayes' Theorem මඟින්) පවතින බවයි:

$$\text{FPR} = \frac{p}{1 - p} \cdot \frac{1 - \text{PPV}}{\text{PPV}} \cdot \text{TPR}$$

මෙම සමීකරණය දෙස හොඳින් බලන්න!
1. කණ්ඩායම් දෙකක ($A=0$ සහ $A=1$) සැබෑ ලෝකයේ **Base Rates අසමාන නම් ($p_0 \neq p_1$)** (උදා: ඓතිහාසික හෝ සමාජ-ආර්ථික හේතු නිසා එක් කණ්ඩායමක අත්අඩංගුවට ගැනීමේ අනුපාතය $p_1$ අනෙක් කණ්ඩායමේ $p_0$ ට වඩා වැඩි නම්), සහ
2. Classifier එක $100\%$ පරිපූර්ණ නොවේ නම් ($\text{TPR} < 1$ හෝ $\text{FPR} > 0$),

එවිට ඔබට **Predictive Parity ($\text{PPV}_0 = \text{PPV}_1$)** සහ **Equalised Odds ($\text{TPR}_0 = \text{TPR}_1$ සහ $\text{FPR}_0 = \text{FPR}_1$)** යන දෙකම **එකවර තෘප්ත කිරීම ගණිතමය වශයෙන් කළ නොහැක (Mathematically Impossible)!**

```mermaid
flowchart TD
    BR["Different Group Base Rates in Society\np₀ = P(Y=1 | A=0) ≠ p₁ = P(Y=1 | A=1)"]
    Formula["Chouldechova (2017) Identity:\nFPR = [p / (1 - p)] × [(1 - PPV) / PPV] × TPR"]

    Choice{"Moral & Political Choice:\nWhich Fairness Metric to Prioritise?"}

    Opt1["Choice A: Predictive Parity (Calibration)\nHold PPV₀ = PPV₁\n(Northpointe's Defence in COMPAS)"]
    Opt2["Choice B: Equalised Odds (Error Balance)\nHold FPR₀ = FPR₁ and TPR₀ = TPR₁\n(ProPublica's Critique in COMPAS)"]
    Opt3["Choice C: Demographic Parity\nHold P(Ŷ=1|A=0) = P(Ŷ=1|A=1)"]

    Res1["Mathematical Consequence:\nHigher-base-rate group MUST suffer\na higher False Positive Rate (FPR₁ > FPR₀)!"]
    Res2["Mathematical Consequence:\nPositive Predictive Value (PPV) MUST differ\nacross groups (uncalibrated risk scores)!"]
    Res3["Mathematical Consequence:\nDifferent qualification thresholds\nrequired across groups!"]

    BR --> Formula --> Choice
    Choice --> Opt1 --> Res1
    Choice --> Opt2 --> Res2
    Choice --> Opt3 --> Res3

    style BR fill:#FEF3C7,stroke:#D97706,stroke-width:2px
    style Formula fill:#DBEAFE,stroke:#2563EB,stroke-width:2px
    style Choice fill:#FCE7F3,stroke:#DB2777,stroke-width:2px
    style Res1 fill:#FEE2E2,stroke:#DC2626
    style Res2 fill:#FEE2E2,stroke:#DC2626
    style Res3 fill:#FEE2E2,stroke:#DC2626
```

**එබැවින් Slide 8 හි අවසාන නිගමනය මතක තබා ගන්න:**
> **"Metrics are moral choices wearing mathematical clothes."**  
> (සාධාරණත්ව මිනුම් යනු ගණිතමය ඇඳුම් ඇඳගත් සදාචාරාත්මක තේරීම් ය!)

---

## 8. සැබවින්ම උදව් වන්නේ මොනවාද — සහ අසාර්ථක වන්නේ මොනවාද? (What Actually Helps — and What Doesn't — Slide 9)

බොහෝ මෘදුකාංග ඉංජිනේරුවන් සිතන්නේ dataset එකෙන් `race` හෝ `gender` column එක මකා දැමූ විගස AI එක සාධාරණ වන බවයි. Slide 9 මඟින් එවැනි ව්‍යාජ විසඳුම් සහ සැබවින්ම ක්‍රියාත්මක වන වෘත්තීය විසඳුම් ඉතා පැහැදිලිව වෙන් කර පෙන්වනවා.

### 8.1 හුදෙකලාව අසාර්ථක වන දේවල් (What Fails Alone)
1. **Deleting Protected Labels ("Fairness Through Unawareness" / Blindness):**
   - ඔබ dataset එකෙන් ජාතිය (race) හෝ ස්ත්‍රී/පුරුෂ භාවය (gender) ඉවත් කළත්, **Proxy Variables (නියෝජිත විචල්‍යයන් / Redundant Encodings)** හරහා එම තොරතුරු නැවතත් ආකෘතිය තුළට කාන්දු වෙනවා (**proxies leak back**):
     - **Postcode / ZIP Code:** පදිංචි ප්‍රදේශය බොහෝ විට ජනවර්ගය සහ ආදායම් මට්ටම සමඟ දැඩි ලෙස සහසම්බන්ධ (correlated) වේ (Redlining).
     - **Name:** පුද්ගලයෙකුගේ නමෙන් ජනවර්ගය සහ ස්ත්‍රී/පුරුෂ භාවය අනුමාන කළ හැකිය.
     - **School / College & Hobbies:** කාන්තා විද්‍යාලයක නමක් හෝ ක්‍රීඩා සමාජයක නමක් මඟින් gender එක නැවත ප්‍රතිනිර්මාණය (reconstruct) කිරීමට Machine Learning ආකෘතියකට පුළුවන් (Amazon CV tool එකේදී සිදු වූ පරිදි).
2. **One-Off "Debiasing" (දියත් කිරීමට පෙර එක් වරක් පමණක් පිරිසිදු කිරීම):**
   - Bias යනු එක තැනක නතර වී ඇති දෙයක් නොව, නිරන්තරයෙන් වෙනස් වන ඉලක්කයකි (**bias is a moving target**). පද්ධතිය දියත් කළ පසු ලෝකය වෙනස් වන විට (deployment drift) සහ ආකෘතියේම තීරණ නැවත training data බවට පත්වන විට (feedback loops), අලුතින් bias නිර්මාණය වේ. එබැවින් සාධාරණත්වයට නිරන්තර නඩත්තුවක් (**fairness needs maintenance**) අවශ්‍ය වේ.

### 8.2 සැබවින්ම සාර්ථක වන ක්‍රමවේද 4 (What Actually Works)
1. **Representative Data & Subgroup Slice Testing (නියෝජනාත්මක දත්ත සහ අනු-කණ්ඩායම් පරීක්ෂාව):**
   - සමස්ත ජනගහනයේ සාමාන්‍ය අගය (overall average accuracy) දෙස පමණක් නොබලා, **Intersectional Slices** (උදා: අඳුරු සමක් ඇති කාන්තාවන්, වැඩිහිටි ග්‍රාමීය රෝගීන්) වශයෙන් වෙන වෙනම කඩා පරීක්ෂා කිරීම (**slices, not averages**).
2. **Datasheets for Datasets & Model Cards (ප්‍රලේඛනකරණය):**
   - **Datasheets for Datasets (Gebru et al., 2021):** Dataset එකක් එකතු කළේ කෙසේද, එහි අඩංගු ජනවිකාස අනුපාත මොනවාද, එහි අඩුපාඩු සහ එය භාවිතා නොකළ යුතු අවස්ථා මොනවාද යන්න ලේඛනගත කිරීම.
   - **Model Cards for Model Reporting (Mitchell et al., 2019):** AI ආකෘතියක් පුහුණු කළ අරමුණ, විවිධ ජන කණ්ඩායම් මත එහි benchmark කාර්යසාධනය (subgroup error rates), සහ එහි සීමාවන් පැහැදිලිව ප්‍රකාශයට පත් කිරීම.
3. **Diverse Teams (විවිධත්වයෙන් යුත් කණ්ඩායම්):**
   - *"Who notices a problem depends on who is in the room."* කාමරය තුළ සිටින ඉංජිනේරුවන් සියලු දෙනාම එකම පසුබිමකින් පැමිණි අය නම්, සුළුතර කණ්ඩායමකට සිදුවන අසාධාරණයක් කිසිවෙකුටත් නොපෙනී යා හැකිය (උදා: Joy Buolamwini හට මුහුණු හඳුනාගැනීමේ දෝෂය පෙනී ගියේ ඇය කළු ජාතික පර්යේෂිකාවක් වූ නිසයි).
4. **External Audits & Post-Launch Monitoring (බාහිර විගණන සහ දියත් කිරීමෙන් පසු නිරීක්ෂණය):**
   - සමාගමෙන් පිටත ස්වාධීන පරීක්ෂකයන් (Third-party auditors) ලවා පද්ධතිය පරීක්ෂා කරවීම සහ දියත් කළ පසු ද අඛණ්ඩව දත්ත නිරීක්ෂණය කිරීම.

> [!IMPORTANT]
> **වෘත්තීය AI ආචාරධර්ම ආදර්ශ පාඨය (The Professional Position — Slide 9):**  
> ### **"Reduce · Monitor · Contest — Forever"**  
> 1. **Reduce (අවම කරන්න):** දත්ත සහ සැලසුම් මට්ටමින් හැකි උපරිමයෙන් Bias අඩු කරන්න (එය $0\%$ කළ නොහැකි බව දැනගෙන).  
> 2. **Monitor (නිරීක්ෂණය කරන්න):** දියත් කිරීමෙන් පසුවත් සෑම උප-කණ්ඩායමකටම ලැබෙන ප්‍රතිඵල දිගටම මැන බලන්න.  
> 3. **Contest (අභියෝග කිරීමට ඉඩ දෙන්න):** AI තීරණයකින් අසාධාරණයට ලක්වන ඕනෑම පුරවැසියෙකුට එම තීරණය ප්‍රශ්න කිරීමට සහ අභියාචනා කිරීමට (appeal/contest) නීත්‍යානුකූල මාවතක් සදහටම විවෘතව තබන්න!

---

## 9. 🛠️ ප්‍රායෝගික අභ්‍යාසය (Practical Hands-On Exercise): Confusion Matrix සහ Impossibility Theorem ගණනය කිරීම

### ගැටලුව (Problem Statement)
සිතන්න ඔබ බැංකුවක ණය අනුමත කරන AI පද්ධතියක් (**Credit Scoring AI**) විගණනය (audit) කරන AI Ethics නිලධාරියෙක් කියලා. අයදුම්කරුවන් කණ්ඩායම් දෙකකට ($A=0$: ග්‍රාමීය අයදුම්කරුවන් 1,000ක්, $A=1$: නාගරික අයදුම්කරුවන් 1,000ක්) අදාළව පසුගිය වසරේ දත්ත පහත දැක්වේ. ($\hat{Y}=1$ යනු ණය අනුමත කිරීමයි; $Y=1$ යනු සැබවින්ම ණය නිසි ලෙස ආපසු ගෙවීමයි).

- **Group $A=0$ (Rural — $N_0 = 1000$, සැබවින්ම ණය ගෙවිය හැකි Base Rate $p_0 = 0.40$ එනම් 400 දෙනයි):**
  - True Positives ($\text{TP}_0$): $240$ | False Negatives ($\text{FN}_0$): $160$
  - False Positives ($\text{FP}_0$): $60$ | True Negatives ($\text{TN}_0$): $540$
- **Group $A=1$ (Urban — $N_1 = 1000$, සැබවින්ම ණය ගෙවිය හැකි Base Rate $p_1 = 0.60$ එනම් 600 දෙනයි):**
  - True Positives ($\text{TP}_1$): $480$ | False Negatives ($\text{FN}_1$): $120$
  - False Positives ($\text{FP}_1$): $120$ | True Negatives ($\text{TN}_1$): $280$

**ඔබගේ කාර්යයන්:**
1. කණ්ඩායම් දෙක සඳහාම **Selection Rate $P(\hat{Y}=1)$**, **True Positive Rate (TPR)**, **False Positive Rate (FPR)**, සහ **Positive Predictive Value (PPV / Calibration)** ගණනය කරන්න.
2. මෙම AI පද්ධතිය **Demographic Parity (80% Rule)**, **Equal Opportunity**, **Equalised Odds**, සහ **Predictive Parity (Calibration)** යන මිනුම් 4න් කවරක් සමත් වේද (Pass), කවරක් අසමත් වේද (Fail) යන්න පෙන්වන්න.
3. Python කේතයක් මඟින් මෙය තහවුරු කරන්න.

---

### පියවරෙන් පියවර විසඳුම (Worked Solution)

#### 1. අතින් ගණනය කිරීම (Manual Mathematical Derivation):

- **Selection Rate (Demographic Parity පරීක්ෂාව):**
  $$P(\hat{Y}=1 \mid A=0) = \frac{\text{TP}_0 + \text{FP}_0}{N_0} = \frac{240 + 60}{1000} = \frac{300}{1000} = 0.30 \quad (30\%)$$
  $$P(\hat{Y}=1 \mid A=1) = \frac{\text{TP}_1 + \text{FP}_1}{N_1} = \frac{480 + 120}{1000} = \frac{600}{1000} = 0.60 \quad (60\%)$$
  - **Disparate Impact Ratio:** $\frac{0.30}{0.60} = 0.50 < 0.80 \implies$ **Demographic Parity අසමත් වේ (FAILS)!**

- **True Positive Rate (Equal Opportunity පරීක්ෂාව):**
  $$\text{TPR}_0 = \frac{\text{TP}_0}{\text{TP}_0 + \text{FN}_0} = \frac{240}{400} = 0.60 \quad (60\%)$$
  $$\text{TPR}_1 = \frac{\text{TP}_1}{\text{TP}_1 + \text{FN}_1} = \frac{480}{600} = 0.80 \quad (80\%)$$
  - $\text{TPR}_0 (0.60) \neq \text{TPR}_1 (0.80) \implies$ **Equal Opportunity අසමත් වේ (FAILS)!** සැබවින්ම සුදුසුකම් ඇති ග්‍රාමීය අයදුම්කරුවන්ගෙන් $40\%$ක්ම ප්‍රතික්ෂේප වන අතර නාගරික සුදුසුකම් ඇති අයගෙන් ප්‍රතික්ෂේප වන්නේ $20\%$ක් පමණි.

- **False Positive Rate (Equalised Odds පරීක්ෂාව):**
  $$\text{FPR}_0 = \frac{\text{FP}_0}{\text{FP}_0 + \text{TN}_0} = \frac{60}{600} = 0.10 \quad (10\%)$$
  $$\text{FPR}_1 = \frac{\text{FP}_1}{\text{FP}_1 + \text{TN}_1} = \frac{120}{400} = 0.30 \quad (30\%)$$
  - $\text{TPR}$ සහ $\text{FPR}$ දෙකම අසමාන බැවින් $\implies$ **Equalised Odds අසමත් වේ (FAILS)!**

- **Positive Predictive Value (Predictive Parity / Calibration පරීක්ෂාව):**
  $$\text{PPV}_0 = \frac{\text{TP}_0}{\text{TP}_0 + \text{FP}_0} = \frac{240}{240 + 60} = \frac{240}{300} = 0.80 \quad (80\%)$$
  $$\text{PPV}_1 = \frac{\text{TP}_1}{\text{TP}_1 + \text{FP}_1} = \frac{480}{480 + 120} = \frac{480}{600} = 0.80 \quad (80\%)$$
  - $\text{PPV}_0 = \text{PPV}_1 = 0.80 \implies$ **Predictive Parity (Calibration) සමත් වේ (PASSES)!**

> **විගණන නිගමනය (Audit Verdict):** බැංකුවේ ඉංජිනේරුවන් *"අපේ AI එක කණ්ඩායම් දෙකටම $80\%$ක සමාන නිරවද්‍යතාවයකින් (Predictive Parity) ක්‍රමාංකනය වී ඇත"* කියා තර්ක කළත්, Base rates වෙනස් වීම ($p_0=0.40 \neq p_1=0.60$) නිසා Chouldechova ගේ Impossibility Theorem එකට අනුව එම Calibration එක පවත්වා ගැනීමට ගොස් දක්ෂ ග්‍රාමීය අයදුම්කරුවන්ට දැඩි **Equal Opportunity** අසාධාරණයක් ($\text{TPR}_0=60\%$ vs $\text{TPR}_1=80\%$) සිදු වී ඇත!

#### 2. Python Verification Script:

```python
def audit_fairness(name, tp, fn, fp, tn):
    n = tp + fn + fp + tn
    base_rate = (tp + fn) / n
    sel_rate = (tp + fp) / n
    tpr = tp / (tp + fn)
    fpr = fp / (fp + tn)
    ppv = tp / (tp + fp)
    # Chouldechova identity check: FPR == (p/(1-p)) * ((1-PPV)/PPV) * TPR
    chouldechova_rhs = (base_rate / (1 - base_rate)) * ((1 - ppv) / ppv) * tpr
    print(f"=== {name} ===")
    print(f"  Base Rate (p)      : {base_rate:.2f}")
    print(f"  Selection Rate     : {sel_rate:.2f}")
    print(f"  TPR (Equal Opp.)   : {tpr:.2f}")
    print(f"  FPR                : {fpr:.2f} (Chouldechova RHS = {chouldechova_rhs:.2f})")
    print(f"  PPV (Calibration)  : {ppv:.2f}\n")
    return sel_rate, tpr, fpr, ppv

s0, tpr0, fpr0, ppv0 = audit_fairness("Group A=0 (Rural)", tp=240, fn=160, fp=60, tn=540)
s1, tpr1, fpr1, ppv1 = audit_fairness("Group A=1 (Urban)", tp=480, fn=120, fp=120, tn=280)

print(f"Disparate Impact Ratio (80% Rule): {s0/s1:.2f} -> {'PASS' if s0/s1 >= 0.8 else 'FAIL'}")
print(f"Equal Opportunity Gap |TPR0-TPR1|: {abs(tpr0-tpr1):.2f} -> {'PASS' if abs(tpr0-tpr1) < 1e-6 else 'FAIL'}")
print(f"Predictive Parity Gap |PPV0-PPV1|: {abs(ppv0-ppv1):.2f} -> {'PASS' if abs(ppv0-ppv1) < 1e-6 else 'FAIL'}")
```

---

## 10. 📝 Exam Revision Cheat Sheet (විභාග පුනරීක්ෂණ කෙටි සටහන)

| සංකල්පය (Concept) | විභාගයට අනිවාර්යයෙන්ම මතක තබා ගත යුතු කරුණු (Key Exam Takeaways) |
| :--- | :--- |
| **ChatGPT National Dish Experiment** | සිසුන්ගේ සැබෑ කැමැත්ත සහ ජාතිකත්වය මත ChatGPT කළ අනුමානය ගැළපුණේ **7 Yes vs 11 No** ($61\%$ නොගැළපේ). LLMs මඟින් සංස්කෘතික ඒකාකෘති (stereotypes) පුද්ගලයන් මත පටවන ආකාරය පෙන්වයි. |
| **Three Doors of Bias (Slide 4)** | **Door 1: The Data** (අතීත වෙනස්කම් කිරීම්), **Door 2: The Design** (Target variable තේරීමේ උපකල්පන), **Door 3: The Use** (එක් කණ්ඩායමකට හැදූ මෙවලමක් වෙනත් කණ්ඩායමකට යෙදීම). *"The algorithm has no malice — it has momentum."* |
| **Six Sources of Bad Data (Slide 5)** | 1. **Representation gaps** ($\sim 80\%+$ light-skinned datasets), 2. **Historical skew** (old hiring/lending/policing prejudice), 3. **Measurement shortcuts** (policing $\neq$ crime), 4. **Human labelling** (*whose "angry" is it?*), 5. **Aggregation** (one model flattens group differences), 6. **Deployment drift** (world changes after training). |
| **Equal Treatment vs Unequal Impacts** | පන්ති Poll එක: **2 Equal Treatment vs 19 Unequal Impacts**. AI ගැටලු බහුතරයක් වන්නේ මතුපිටින් neutral නීති මඟින් ඇති කරන **Disparate Impact (අසමාන බලපෑම්)** ය. |
| **Fairness Metrics & Impossibility (Slide 8)** | • **Demographic Parity:** $P(\hat{Y}=1 \mid A=0) = P(\hat{Y}=1 \mid A=1)$<br>• **Equal Opportunity:** $P(\hat{Y}=1 \mid Y=1, A=0) = P(\hat{Y}=1 \mid Y=1, A=1)$<br>• **Individual Fairness:** සමාන පුද්ගලයන්ට සමානව සැලකීම.<br>• **2016–17 Impossibility Results:** Base rates වෙනස් විට සියලුම සාධාරණත්ව නිර්වචන එකවර තෘප්ත කළ නොහැක. *"Metrics are moral choices wearing mathematical clothes."* |
| **What Works vs What Fails (Slide 9)** | • **Fails:** Deleting protected labels (proxies leak back: postcode, name, school) & one-off debiasing.<br>• **Works:** Representative data & subgroup slice testing, Datasheets & Model Cards, Diverse teams, External audits.<br>• **Mantra:** ***Reduce · Monitor · Contest — Forever***. |
