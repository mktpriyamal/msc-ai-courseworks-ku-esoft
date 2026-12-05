# Dependency Lesson 03: Virtue Ethics, Rawlsian Justice & Moral Relativism in AI

> [!NOTE]
> **🎯 Purpose of This Zero-to-Hero Dependency Guide:**
> පළමු පාඩම් දෙකෙන් අපි **Utilitarianism** (ප්‍රතිඵලය මත තීරණය කිරීම) සහ **Kantian Deontology** (නීති සහ යුතුකම් මත තීරණය කිරීම) ඉගෙන ගත්තා. මෙම තුන්වන පාඩමෙන් අපි AI Ethics වල ඉතිරි ප්‍රධාන කුළුණු 3 මුල සිටම ඉගෙන ගනිමු:
> 1. **Virtue Ethics (ගුණධර්ම ආචාර ධර්ම — Aristotle):** AI ඉංජිනේරුවාගේ සහ ආයතනයේ චරිතය (**Moral Character**) සහ ප්‍රායෝගික ප්‍රඥාව (**Phronesis**).
> 2. **John Rawls' Theory of Justice as Fairness (සාධාරණත්වය ලෙස යුක්තිය):** **Veil of Ignorance (අಜ್ಞානභාවයේ තිරය)** සහ **The Difference / Maximin Principle ($\max \min_g U(g)$)**.
> 3. **Cultural & Moral Relativism (සංස්කෘතික සාපේක්ෂතාවාදය):** බටහිර, පෙරදිග (ආසියානු), සහ Global South / ශ්‍රී ලංකාව වැනි රටවල් අතර AI ආචාර ධර්ම වෙනස් වන්නේ ඇයි?

---

## 1. Virtue Ethics (ගුණධර්ම ආචාර ධර්ම — Aristotle)

### 1.1 Action-Centred vs. Agent-Centred Ethics
- **Utilitarianism** සහ **Deontology** අසන්නේ: *"What action should I take?"* (මම කළ යුතු ක්‍රියාව කුමක්ද?) කියායි.
- පුරාණ ග්‍රීක දාර්ශනික **Aristotle (ක්‍රි.පූ. 384–322)** තම ***Nicomachean Ethics*** කෘතියෙන් හඳුන්වා දුන් **Virtue Ethics (ගුණධර්ම ආචාර ධර්ම)** අසන්නේ: *"What kind of person (or engineer / institution) ought I to be?"* (මම කෙබඳු ගුණධර්ම ඇති පුද්ගලයෙකු විය යුතුද?) කියායි.

Aristotle පෙන්වා දුන්නේ යහපත් ජීවිතයක් සහ සමාජීය යහපැවැත්ම (**Eudaimonia / Human Flourishing**) උදා කර ගැනීමට නම්, පුද්ගලයින් තම එදිනෙදා පුරුදු සහ ක්‍රියාවන් හරහා උතුම් චරිත ගුණාංග (**Virtues / *Arete***) ප්‍රගුණ කළ යුතු බවයි.

### 1.2 The Doctrine of the Golden Mean (මධ්‍යම ප්‍රතිපදාව / රන් මධ්‍යන්‍යය)
Aristotle ට අනුව ඕනෑම ගුණධර්මයක් (**Virtue**) පිහිටා ඇත්තේ අන්ත දෙකකට (**Two Extremes / Vices**) මැදිනි:
1. **Vice of Deficiency (ඌනතාවයේ අන්තය — ඕනෑවට වඩා අඩු වීම)**
2. **Vice of Excess (අතිරික්තයේ අන්තය — ඕනෑවට වඩා වැඩි වීම)**

![Normative Ethics Overview](images/dep_01_normative_ethics_overview.png)

AI Engineering සහ Governance සඳහා Aristotle ගේ ප්‍රධාන ගුණධර්ම 4 (**The Four Cardinal AI Virtues**) සහ ඒවායේ **Golden Mean** පහත වගුවෙන් බලමු:

| Virtue (ගුණධර්මය) | Vice of Deficiency (ඌනතාවයේ වරද) | Aristotle's Golden Mean in AI (AI හි රන් මධ්‍යන්‍යය) | Vice of Excess (අතිරික්තයේ වරද) |
| :--- | :--- | :--- | :--- |
| **1. Courage (ධෛර්යය)** | **Cowardice (බියගුලුකම):** ආයතනයේ ලාභයට හෝ ප්‍රධානීන්ට බියෙන් AI මॉडलයක ඇති බරපතල Bias/Safety දෝෂ වසන් කිරීම. | **Moral Courage (සදාචාරාත්මක එඩිතරකම):** අනතුරුදායක AI පද්ධතියක් නිකුත් කිරීම ප්‍රතික්ෂේප කිරීම සහ අවශ්‍ය විට **Whistleblowing** කිරීම (උදා: BCS Code). | **Recklessness (අපරික්ෂාකාරී බව):** කිසිදු Safety Red-Teaming පරීක්ෂණයකින් තොරව "Release fast, patch later" ලෙස AI මුදා හැරීම. |
| **2. Honesty / Truthfulness (අවංකභාවය)** | **Opacity & Deceit (විනිවිදභාවයෙන් තොරව රැවටීම):** Black-box ඇල්ගොරිතමවල දෝෂ සැඟවීම සහ ව්‍යාජ නිදහසට කරුණු කීම. | **Transparency & Meaningful Explainability:** පරිශීලකයාට තේරුම් ගත හැකි නිවැරදි හේතු සහ Model Cards ඉදිරිපත් කිරීම. | **Information Overload / Over-Explaining:** සාමාන්‍ය පුරවැසියෙකුට Neural Network weights මිලියන ගණනක් දී ව්‍යාකූල කිරීම හෝ Trade Secrets/Security අනතුරේ හෙළීම. |
| **3. Prudence / *Phronesis* (ප්‍රායෝගික ප්‍රඥාව)** | **Negligence (නොසැලකිලිමත්කම):** Royal Statistical Society වැනි විශේෂඥයින්ගේ අනතුරු ඇඟවීම් නොසලකා හැරීම (Ofqual 2020). | **Practical Wisdom (*Phronesis*):** සංකීර්ණ සමාජ සන්දර්භයන් තේරුම් ගෙන පූර්ව-ආරක්ෂක පියවර (**Precaution & Human-in-the-Loop**) ගැනීම. | **Analysis Paralysis:** කිසිදු අවදානමක් නොමැති සරල පද්ධති පවා අනවශ්‍ය ලෙස නතර කර තැබීම. |
| **4. Justice (යුක්තිගරුක බව)** | **Callousness / Bias Blindness:** දුප්පත් හෝ සුළුතර ජන කණ්ඩායම්වලට සිදුවන අසාධාරණය නොසලකා හැරීම. | **Proactive Fairness & Recourse:** සෑම පුද්ගලයෙකුටම ඔහුගේ කුසලතාවයට නිසි තැන ලබා දීම සහ සාධාරණ අභියාචනා අවස්ථා සැලසීම. | **Rigid Mechanical Uniformity:** සන්දර්භය නොබලා අන්ධ ලෙස සංඛ්‍යානමය සූත්‍ර ක්‍රියාත්මක කිරීම. |

> [!TIP]
> **Ofqual 2020 Virtue Ethics Audit (Slide 8 Capstone Connection):**
> Ofqual 2020 A-Level ඇල්ගොරිතම අර්බුදයේදී, නියාමකයින් විසින් **Prudence (ප්‍රායෝගික ප්‍රඥාව)** (Royal Statistical Society විසින් නොමිලේ උදව් කිරීමට ඉදිරිපත් වූ විට Non-Disclosure Agreement එකක් මඟින් ඔවුන්ව නිහඬ කිරීමට උත්සාහ කිරීම), **Honesty (අවංකභාවය)** (විභාග ප්‍රතිඵල නිකුත් කරන දිනය වන තෙක්ම ගණිතමය සූත්‍රය රහසක්ව තබා ගැනීම), සහ **Justice (යුක්තිය)** යන ප්‍රධාන ගුණධර්ම තුනම බරපතල ලෙස උල්ලංඝනය කරන ලදී!

---

## 2. John Rawls' Theory of Justice as Fairness (සාධාරණත්වය ලෙස යුක්තිය)

20 වන සියවසේ විසූ ශ්‍රේෂ්ඨතම දේශපාලන සහ ආචාර ධර්ම දාර්ශනිකයා වන **John Rawls (1921–2002)** තම ***A Theory of Justice* (1971)** කෘතියෙන් **Utilitarianism** වල ඇති ප්‍රධාන දුර්වලතාවයට (සුළුතරය බිල්ලට දීමට) විසඳුමක් ලෙස **"Justice as Fairness" (සාධාරණත්වය ලෙස යුක්තිය)** න්‍යාය ඉදිරිපත් කළේය.

### 2.1 The Original Position (මූලික ස්ථාවරය) & The Veil of Ignorance (අಜ್ಞානභාවයේ තිරය)
සමාජයක නීති හෝ AI ඇල්ගොරිතමයක් නිර්මාණය කරන පුද්ගලයින් බොහෝ විට තමන්ගේ පන්තියට, ජාතියට, හෝ ආයතනයට වාසි වන ලෙස (Biased ලෙස) නීති සකස් කරයි. මෙය වැළැක්වීමට Rawls ඉතා අපූරු **Thought Experiment (චින්තන පරීක්ෂණයක්)** හඳුන්වා දුන්නා:

```mermaid
flowchart LR
    OP["1. The Original Position<br/>(මූලික ස්ථාවරය)<br/>Designers gather to choose the rules of an AI system"] --> VoI["2. Behind the Veil of Ignorance<br/>(අಜ್ಞානභාවයේ තිරය)<br/>You DO NOT know if you will be:<br/>• Rich or Poor (High vs. Low SES)<br/>• Private or State School Student<br/>• Majority or Minority Race/Gender<br/>• AI Developer or Loan Applicant"]
    VoI --> P1["Principle 1: Equal Basic Liberties<br/>(සමාන මූලික නිදහස සහ අයිතිවාසිකම්)"]
    VoI --> P2["Principle 2: The Difference Principle<br/>(වෙනස්කම් මූලධර්මය / Maximin Rule)<br/>Maximise the welfare of the LEAST-ADVANTAGED group!<br/>max min_g U(g)"]
```

**The Veil of Ignorance (අಜ್ಞානභාවයේ තිරය) පරීක්ෂණය:**
ඔබ Ofqual 2020 Grading Algorithm එක හෝ බැංකු ණය දෙන AI පද්ධතියක් නිර්මාණය කරනවා යැයි සිතන්න. නමුත් එම ඇල්ගොරිතමය ක්‍රියාත්මක වන විට, **ඔබ උපදින්නේ ධනවත් පෞද්ගලික පාසලක ($n < 5$) සිසුවෙකු ලෙසද, නැතිනම් දුප්පත් රජයේ පාසලක ($n > 15$) ඉගෙන ගන්නා දක්ෂ සිසුවෙකු ලෙසද යන්න ඔබ දන්නේ නැත!**
- ඔබ එම තිරය පිටුපස සිටින විට, *"90% ක් දෙනාට හොඳ වුණාට කමක් නෑ, 10% ක් වන දුප්පත් සිසුන්ගේ ලකුණු කැපුණාට කමක් නෑ"* යන **Utilitarian** ඇල්ගොරිතමයට ඔබ කැමති වෙයිද?
- **කිසිසේත්ම නැත!** මන්ද, තිරය ඉවත් කළ විට ඔබ අර අවාසනාවන්ත $10\%$ ඇතුළත සිටින සිසුවා වීමට ඉඩ ඇති බැවිනි!
- එබැවින්, තාර්කික පුද්ගලයෙකු **Veil of Ignorance** පිටුපස සිට තෝරා ගන්නේ **සමාජයේ වඩාත්ම අසරණ / අවාසිදායක මට්ටමේ සිටින කණ්ඩායමට (The Least-Advantaged Group) උපරිම ආරක්ෂාව සහ ප්‍රතිලාභය ලබා දෙන ඇල්ගොරිතමයයි!**

### 2.2 Rawls' Two Principles of Justice (යුක්තිය පිළිබඳ මූලධර්ම 2)
1. **First Principle — Equal Basic Liberties Principle (සමාන මූලික නිදහස):** සෑම පුරවැසියෙකුටම මූලික අයිතිවාසිකම් සහ නිදහස (පෞද්ගලිකත්වය, අදහස් ප්‍රකාශනය, නීතිය ඉදිරියේ සමානාත්මතාවය) සමානව හිමි විය යුතුය. කිසිදු ආර්ථික හෝ කාර්යක්ෂමතා වාසියක් වෙනුවෙන් මෙම මූලික නිදහස පාවා දිය නොහැක.
2. **Second Principle — Fair Equality of Opportunity & The Difference Principle (සමාන අවස්ථා සහ වෙනස්කම් මූලධර්මය):**
   - **Fair Equality of Opportunity:** සමාන දක්ෂතා සහ උත්සාහය ඇති ඕනෑම දරුවෙකුට, ඔහු උපන් සමාජ පන්තිය (**Socio-Economic Status - SES**) හෝ පාසල කුමක් වුවත් සාර්ථක වීමට සමාන අවස්ථාවක් තිබිය යුතුය.
   - **The Difference Principle (Maximin Rule):** සමාජයේ හෝ ඇල්ගොරිතමයක යම් අසමානතාවයක් පවතී නම්, එය සාධාරණ වන්නේ එමඟින් **සමාජයේ අඩුම වරප්‍රසාද ලත් කණ්ඩායමට (Least-Advantaged Group) උපරිම ප්‍රතිලාභයක් ලැබෙන්නේ නම් පමණි!**

### 2.3 Mathematical Formulation: Utilitarianism vs. Rawlsian Maximin Optimization
Machine Learning Fairness වලදී (**Minimax Pareto Fairness / Distributionally Robust Optimization - DRO**), Rawls ගේ Difference Principle එක ගණිතමය වශයෙන් ලියන්නේ මෙසේය:

- **Utilitarian Objective (Maximise Sum / Average Utility across groups $g \in \mathcal{G}$):**
  $$\theta_{\text{Utilitarian}}^* = \arg\max_{\theta} \sum_{g \in \mathcal{G}} w_g \cdot U_g(\theta)$$

- **Rawlsian Maximin Objective (Maximise the Minimum Utility / Minimise Maximum Group Loss):**
  $$\theta_{\text{Rawls}}^* = \arg\max_{\theta} \min_{g \in \mathcal{G}} U_g(\theta) \quad \Longleftrightarrow \quad \arg\min_{\theta} \max_{g \in \mathcal{G}} \mathcal{L}_g(\theta)$$

> [!IMPORTANT]
> **Why Ofqual 2020 Violated Rawlsian Justice:**
> Ofqual ඇල්ගොරිතමය මඟින් **Low-SES (අඩු ආදායම්ලාභී)** සිසුන්ගේ C හෝ ඊට වැඩි ලකුණු ප්‍රතිශතය **$10.4\text{ percentage points}$** කින් ($85.0\% \to 74.6\%$) කප්පාදු කළ අතර, **High-SES (ඉහළ ආදායම්ලාභී)** සිසුන්ගේ කප්පාදුව **$8.3\text{ percentage points}$** ($89.3\% \to 81.0\%$) ක් පමණක් විය. තවද පෞද්ගලික පාසල්වල A/A* ලකුණු $+4.7\%$ කින් ඉහළ යන විට රජයේ පාසල්වල ඉහළ ගියේ $+2.0\%$ කින් පමණි ($2.35\times$ පරතරයක්!). එනම්, Least-Advantaged කණ්ඩායම ආරක්ෂා කරනු වෙනුවට ඔවුන්ට වැඩිම හානියක් සිදු කිරීමෙන් Rawls ගේ **Difference Principle** එක සෘජුවම උල්ලංඝනය විය!

---

## 3. Cultural & Moral Relativism vs. Ethical Universalism in Global AI

CI7522 පාඨමාලාවේ **Learning Outcome 2 (LO2)** මඟින් විශේෂයෙන්ම විමසන්නේ විවිධ රටවලට එකිනෙකට වෙනස් ආචාර ධර්ම ස්ථාවරයන් (**Different Ethical Positions**) තිබිය හැකි බව හඳුනාගෙන AI භාවිතයන් විශ්ලේෂණය කිරීමයි.

### 3.1 Moral Relativism (සදාචාරාත්මක සාපේක්ෂතාවාදය) vs. Universalism (විශ්වීයවාදය)
- **Cultural / Moral Relativism:** හරි සහ වැරදි පිළිබඳ නිර්ණායක එක් එක් සංස්කෘතියේ ඉතිහාසය, ආගම, සහ සමාජ ව්‍යුහය මත වෙනස් වේ. එක් රටක "සාධාරණ" යැයි සැලකෙන AI නියාමනයක් තවත් රටකට නොගැලපිය හැක.
- **Ethical Universalism / Cosmopolitanism:** සංස්කෘතික වෙනස්කම් තිබුණද, වහල්භාවය, වධහිංසා පැමිණවීම, හෝ ජාතිවාදී වෙනස්කම් කිරීම වැනි කරුණු සෑම සංස්කෘතියකම වැරදි වන අතර මූලික මානව හිමිකම් (**UN Universal Declaration of Human Rights / UNESCO AI Ethics Recommendation**) විශ්වීය විය යුතුය.

### 3.2 How AI Ethical Priorities Differ Across World Regions

| Region / Philosophical Tradition | Core Ethical Priority | Impact on AI Governance & Design |
| :--- | :--- | :--- |
| **1. Western Liberal Tradition (EU, UK, US)**<br/>*(Locke, Kant, Mill, Rawls)* | **Individual Autonomy, Individual Rights & Liberty:** පුද්ගලයාගේ පෞද්ගලිකත්වය සහ ස්වාධීනත්වය රාජ්‍යයට වඩා ඉහළින් තැබීම. | • **EU GDPR & EU AI Act:** දැඩි පුද්ගල දත්ත ආරක්ෂාව, State Social Scoring තහනම් කිරීම, Individual Right to Explanation.<br/>• **US:** නිදහස් වෙළඳපොළ නවෝත්පාදනය (**Free-Market Innovation**) සහ ප්‍රකාශනයේ නිදහස. |
| **2. East Asian / Confucian & Collectivist Tradition (China, Japan, Korea, Singapore)** | **Social Harmony, Collective Stability & Relational Duty:** පුද්ගලික නිදහසට වඩා පවුලේ සහ සමස්ත සමාජයේ සාමය, ආරක්ෂාව සහ ස්ථාවරත්වයට මුල් තැන දීම. | • මහජන ආරක්ෂාව සහ වසංගත පාලනය වෙනුවෙන් Public Facial Recognition සහ රාජ්‍ය දත්ත පද්ධති භාවිතයට වැඩි මහජන අනුමැතියක් තිබීම.<br/>• **China AI Regulations:** රාජ්‍ය ස්ථාවරත්වය (**Social Stability**) සහ සමාජ සදාචාරය ආරක්ෂා කිරීම අනිවාර්ය නීතිමය කොන්දේසියක් වීම.<br/>• **MIT Moral Machine:** පෙරදිග රටවල ජනතාව Self-driving car අනතුරුවලදී වැඩිහිටියන් (**Elders**) බේරා ගැනීමට වැඩි ප්‍රමුඛතාවයක් දීම. |
| **3. Global South, African (*Ubuntu*) & South Asian / Sri Lankan Context** | **Communal Interdependence (*"I am because we are"*), Socio-Economic Equity, Compassion (*Karuna*) & Non-Harm (*Ahimsa*):** දිළිඳුකම පිටුදැකීම, ඩිජිටල් බෙදීම (**Digital Divide**) අවම කිරීම සහ බටහිර දත්ත යටත්විජිතවාදයෙන් (**Data Colonialism**) ආරක්ෂා වීම. | • **Sri Lanka ("AI Sri Lanka 2028" & PDPA 2022):** සිංහල සහ දෙමළ භාෂා සඳහා NLP/AI පහසුකම් නොමැති වීමෙන් ඇතිවන **Representation Bias** වැළැක්වීම, කෘෂිකර්මය සහ මහජන සෞඛ්‍යය නැංවීම, සහ විදේශීය Big Tech සමාගම් විසින් දේශීය දත්ත සූරාකෑම පාලනය කිරීම. |

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
රජයක් විසින් සමාජ ආර්ථික කණ්ඩායම් 4 කට (`Rural_Low_Income`, `Urban_Working_Class`, `Suburban_Middle_Class`, `Affluent_Elite`) අධ්‍යාපනික ශිෂ්‍යත්ව බෙදා දෙන AI ඇල්ගොරිතම 3 ක් (`Algo_1`, `Algo_2`, `Algo_3`) පරීක්ෂා කරයි. එක් එක් ජන කණ්ඩායමේ ජනගහන ප්‍රතිශතය (**Population Weight**) සහ එක් එක් ඇල්ගොරිතමයෙන් ඔවුන්ට ලැබෙන **Utility Score (0–100)** පහත දැක්වේ:

| Socio-Economic Group | Population Weight ($w_g$) | `Algo_1` Utility | `Algo_2` Utility | `Algo_3` Utility |
| :--- | :---: | :---: | :---: | :---: |
| **Rural Low-Income (Least Advantaged)** | $0.20$ | $52$ | $74$ | $68$ |
| **Urban Working-Class** | $0.30$ | $78$ | $76$ | $72$ |
| **Suburban Middle-Class** | $0.35$ | $88$ | $80$ | $75$ |
| **Affluent Elite (Most Advantaged)** | $0.15$ | $96$ | $82$ | $76$ |

### Step-by-Step Tasks
1. එක් එක් ඇල්ගොරිතමය සඳහා **Weighted Utilitarian Score** ($\sum w_g U_g$) සහ **Simple Average Score** ගණනය කරන්න.
2. එක් එක් ඇල්ගොරිතමය සඳහා **Rawlsian Maximin Score** ($\min_g U_g$) සහ **Inequality Gap** ($\max_g U_g - \min_g U_g$) ගණනය කරන්න.
3. **Utilitarianism** අනුව ජයග්‍රහණය කරන්නේ කුමන ඇල්ගොරිතමයද? **John Rawls' Veil of Ignorance (Difference Principle)** අනුව ජයග්‍රහණය කරන්නේ කුමන ඇල්ගොරිතමයද?

### Starter Code
```python
weights = [0.20, 0.30, 0.35, 0.15]
algos = {
    "Algo_1": [52, 78, 88, 96],
    "Algo_2": [74, 76, 80, 82],
    "Algo_3": [68, 72, 75, 76],
}

# TODO: Compute Weighted Utilitarian Utility and Rawlsian Maximin Utility for each algorithm
```

### Reference Solution & Expected Output
```python
weights = [0.20, 0.30, 0.35, 0.15]
algos = {
    "Algo_1": [52, 78, 88, 96],
    "Algo_2": [74, 76, 80, 82],
    "Algo_3": [68, 72, 75, 76],
}

best_util_name, best_util_val = None, -1
best_rawls_name, best_rawls_val = None, -1

for name, scores in algos.items():
    weighted_util = sum(w * s for w, s in zip(weights, scores))
    rawls_floor = min(scores)
    gap = max(scores) - min(scores)
    print(f"{name}: Utilitarian Weighted Avg = {weighted_util:.2f} | Rawls Maximin Floor = {rawls_floor} | Max-Min Gap = {gap}")
    if weighted_util > best_util_val:
        best_util_name, best_util_val = name, weighted_util
    if rawls_floor > best_rawls_val:
        best_rawls_name, best_rawls_val = name, rawls_floor

print(f"\nUtilitarian Winner: {best_util_name} ({best_util_val:.2f})")
print(f"Rawlsian Maximin Winner: {best_rawls_name} (Worst-off group gets {best_rawls_val})")
```

**Expected Output:**
```text
Algo_1: Utilitarian Weighted Avg = 79.00 | Rawls Maximin Floor = 52 | Max-Min Gap = 44
Algo_2: Utilitarian Weighted Avg = 77.90 | Rawls Maximin Floor = 74 | Max-Min Gap = 8
Algo_3: Utilitarian Weighted Avg = 72.85 | Rawls Maximin Floor = 68 | Max-Min Gap = 8

Utilitarian Winner: Algo_1 (79.00)
Rawlsian Maximin Winner: Algo_2 (Worst-off group gets 74)
```
- **Key Insight:** `Algo_1` මඟින් සමස්ත සාමාන්‍යය $79.00$ ක් ලබා දුන්නද, ග්‍රාමීය දුප්පත් සිසුන්ව $52$ දක්වා පහත හෙළා ඇති අතර පරතරය ලකුණු $44$ කි! **Veil of Ignorance** පිටුපස සිටින ඕනෑම තාර්කික පුද්ගලයෙකු තෝරා ගන්නේ අඩුම වරප්‍රසාද ලත් කණ්ඩායමේ මට්ටම $52$ සිට $74$ දක්වා ඉහළ නංවන **`Algo_2`** ය!

---

## 📝 Exam Revision Cheat Sheet

| Theory / Concept | Key Thinker | Core Rule / Formula | AI Ethics Application |
| :--- | :--- | :--- | :--- |
| **Virtue Ethics (ගුණධර්ම ආචාර ධර්ම)** | Aristotle | Cultivate moral character, **Golden Mean**, and **Phronesis (Practical Wisdom)**. | Engineers practicing Courage (whistleblowing), Honesty (explainability), Prudence, and Justice. |
| **Veil of Ignorance (අಜ್ಞානභාවයේ තිරය)** | John Rawls | Design social/algorithmic rules without knowing your own status, wealth, or group in society. | Ensures AI designers do not build systems that privilege high-SES groups over low-SES groups. |
| **The Difference Principle (Maximin Rule)** | John Rawls | $\max_\theta \min_{g \in \mathcal{G}} U_g(\theta)$ | Inequalities are permissible only if they work to the maximum benefit of the **least-advantaged group**. |
| **Cultural Relativism vs. Universalism** | Global Ethics (LO2) | Ethical priorities vary across cultures (Western Individualism vs. East Asian Collectivism vs. Global South Equity). | Comparing EU AI Act (individual rights) vs. China (state stability) vs. Sri Lanka (inclusive development). |

---

## 🔗 Bidirectional Links to Course Modules

- **Previous Lessons in This Series:**
  - [01_Normative_Ethics_Consequentialism_and_Utilitarianism.md](01_Normative_Ethics_Consequentialism_and_Utilitarianism.md)
  - [02_Kantian_Deontology_and_Rights_Based_Ethics.md](02_Kantian_Deontology_and_Rights_Based_Ethics.md)
- **Next Dependency Series:** [Dep_02: Confusion Matrix & Mathematical Fairness Metrics](../Dep_02_Confusion_Matrix_and_Mathematical_Fairness_Metrics/01_Conditional_Probability_and_Confusion_Matrices_in_AI.md)
- **Connected Core Module Lessons:**
  - [Lesson 1.2: Foundations of Ethics, Morals, Law & Normative Theories](../../Module_01_Foundations_and_Ethical_Theories/Lesson_1.2_Foundations_of_Ethics_Morals_Law_and_Normative_Theories.md)
  - [Lesson 2.1: Sources of Algorithmic Bias & Fairness Metrics](../../Module_02_Bias_and_Fairness_in_AI/Lesson_2.1_Sources_of_Algorithmic_Bias_and_Fairness_Metrics.md)
  - [Lesson 6.2: International AI Governance, Global Comparison & Standards](../../Module_06_Sectoral_International_Regulation_and_Ofqual_Case_Study/Lesson_6.2_International_AI_Governance_Global_Comparison_and_Standards.md)
  - [Lesson 6.3: Capstone Case Study — The Exam Nobody Took (Ofqual 2020)](../../Module_06_Sectoral_International_Regulation_and_Ofqual_Case_Study/Lesson_6.3_Capstone_Case_Study_The_Exam_Nobody_Took_Ofqual_2020.md)
