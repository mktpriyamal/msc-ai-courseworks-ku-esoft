# Lesson 6.3: Capstone Case Study — "The Exam Nobody Took (But Everybody Failed)": Ofqual 2020 Grading Algorithm (UK A-Level විභාග ඇල්ගොරිතම අර්බුදය පිළිබඳ සම්පූර්ණ ගණිතමය, සදාචාරාත්මක සහ නීතිමය විශ්ලේෂණය)

**Module 06: Sector-Specific, International AI Regulation & Capstone Case Study**  
**Course:** CI7522 — Ethics and Regulation of Artificial Intelligence (Kingston University London)  
**Mapped Lecture & Case Study Sources:**
- `The Exam Nobody Took_V1.pdf` (All 19 Slides, Complete Equations, Worked Calculations & 26 IEEE References)
- `The Exam Nobody Took.pptx` & `transcript.md` (Speaker Scripts & Rebuttal Analysis for Slides 12 & 13)
- `CI7522 Week1 - Lecture When Algorithms Decide.pdf` (Slide 8 Hook Case)

**Aligned Module Learning Outcomes:** **LO1** (UK vs. EU AI Act Comparative Evaluation), **LO2** (Application of Utilitarianism, Kantian Deontology, and Aristotelian Virtue Ethics), & **LO3** (Boundaries between Human Oversight and Automated Decision-Making under UK GDPR Article 22 and EU AI Act Annex III).

---

> [!TIP]
> **📚 Prerequisite Dependency Guides (පූර්ව අවශ්‍යතා පාඩම් මාලාව):**
> මෙම Capstone Case Study එක මගින් CI7522 පාඨමාලාවේ සියලුම න්‍යායාත්මක, ගණිතමය සහ නීතිමය කොටස් එකම සැබෑ සිදුවීමක් හරහා පරීක්ෂාවට ලක් කරයි. මෙහි යෙදෙන ගණිතමය සමීකරණ සහ නීතිමය මූලධර්ම පිළිබඳ පූර්ව දැනුම සඳහා පහත Dependency පාඩම් මාලාවන් බලන්න:
> - **Normative Ethical Theories (Bentham, Mill, Kant, Aristotle, Rawls):**
>   - [01_Normative_Ethics_Consequentialism_and_Utilitarianism.md](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/01_Normative_Ethics_Consequentialism_and_Utilitarianism.md)
>   - [02_Kantian_Deontology_and_Rights_Based_Ethics.md](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/02_Kantian_Deontology_and_Rights_Based_Ethics.md)
>   - [03_Virtue_Ethics_Rawlsian_Justice_and_Moral_Relativism.md](../dependencies/Dep_01_Philosophical_Foundations_and_Normative_Ethics/03_Virtue_Ethics_Rawlsian_Justice_and_Moral_Relativism.md)
> - **Mathematical Fairness Metrics & Quantile Ranking ($P_s(g)$, $\text{Grade}(k)$, Lipschitz Continuity):**
>   - [02_Group_Fairness_Metrics_and_Impossibility_Theorem.md](../dependencies/Dep_02_Confusion_Matrix_and_Mathematical_Fairness_Metrics/02_Group_Fairness_Metrics_and_Impossibility_Theorem.md)
>   - [03_Individual_Counterfactual_Fairness_and_Quantile_Standardisation.md](../dependencies/Dep_02_Confusion_Matrix_and_Mathematical_Fairness_Metrics/03_Individual_Counterfactual_Fairness_and_Quantile_Standardisation.md)
> - **Black-Box Opacity vs. Interpretability:**
>   - [01_White_Box_Interpretability_vs_Black_Box_Opacity.md](../dependencies/Dep_03_Explainable_AI_LIME_SHAP_and_Counterfactuals/01_White_Box_Interpretability_vs_Black_Box_Opacity.md)
> - **UK GDPR Article 22 & Automated Decision-Making Law:**
>   - [03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md](../dependencies/Dep_04_Privacy_Enhancing_Technologies_and_Data_Protection_Law/03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md)

---

## 1. Slide 1 & 2: The Scale of the Problem — August 2020 (ගැටලුවේ පරිමාණය සහ මූලික ගණිතමය දත්ත)

> *"When an algorithm graded Britain's students, who exactly failed: the model, or the humans who hid behind it?"* (Slide 1)

2020 වසරේ COVID-19 වසංගතය හේතුවෙන් බ්‍රිතාන්‍යයේ A-Level සහ GCSE විභාග අවලංගු කරනු ලැබුවා. විභාග නොමැතිව සිසුන්ට ලකුණු ලබා දීම සඳහා එංගලන්තයේ විභාග නියාමන ආයතනය වන **Ofqual (Office of Qualifications and Examinations Regulation)** විසින් සංඛ්‍යානමය ඇල්ගොරිතමයක් (**Statistical Standardisation Algorithm**) නිර්මාණය කළා.

ගුරුවරයා විසින් **A\*** ලබා ගනී යැයි අනුමාන කළ දක්ෂ සිසුවෙකුට, විභාගයකට පෙනී නොසිටම ඇල්ගොරිතමය මගින් **B** සාමාර්ථයක් ලබා දී විශ්වවිද්‍යාල වරම් අහිමි කළේ ඇයි? **2020 අගෝස්තු 13** වන දින ප්‍රතිඵල නිකුත් වී **දින 4 කට පසු (අගෝස්තු 17)** බ්‍රිතාන්‍ය රජයට එම ඇල්ගොරිතමය සම්පූර්ණයෙන්ම ඉවත් කර ගැනීමට (**Government U-turn**) සිදු වූයේ ඇයි?

### The Four Headline Numbers & Exact Mathematical Derivations (Slide 2)

| Headline Metric (ප්‍රධාන මිනුම) | Exact Value (අගය) | Step-by-Step Mathematical Proof ("THE MATHS" — Slide 2) | Meaning & Real-World Impact (සැබෑ බලපෑම) |
| :--- | :---: | :--- | :--- |
| **1. Share of Teacher Grades Lowered** | **$39.1\%$** | $$35.6\%\text{ (-1 grade)} + 3.3\%\text{ (-2 grades)} + 0.2\%\text{ (-3 grades)} = 39.1\%$$ | ගුරුවරුන් ලබා දුන් **Centre Assessment Grades (CAGs)** වලින් $39.1\%$ ක්ම ඇල්ගොරිතමය විසින් පහත හෙළනු ලැබුවා [1]. |
| **2. Total Grade Entries Downgraded in England** | **$\approx 280,800$** ($\approx 280\text{k}$) | $$39.1\% \times 718,276 = 0.391 \times 718,276 = 280,845.9 \approx 280,800$$ | එංගලන්තයේ සමස්ත A-Level විෂය ඇතුළත් කිරීම් (**Total entries**) $718,276$ න් $280,800$ ක්ම පහත වැටුණා [1], [2]. |
| **3. Larger Rise in Top Grades (A/A\*) at Private vs. State Comprehensive Schools** | **$2.35\times$** | $$\frac{+4.7\text{ percentage points (Independent)}}{+2.0\text{ percentage points (Comprehensive)}} = 2.35$$ | රජයේ සාමාන්‍ය පාසල්වලට (**Comprehensive schools**) සාපේක්ෂව පෞද්ගලික පාසල්වල (**Private Independent schools**) ඉහළම A/A\* ප්‍රතිශතයේ වර්ධනය **2.35 ගුණයකින්** වැඩි වුණා [1]. |
| **4. Time from Results Day to Government U-Turn** | **4 Days** | $$\text{13 Aug 2020 (Results Day)} \longrightarrow \text{17 Aug 2020 (Teacher Grades Restored)}$$ | මාස 5ක් තිස්සේ ගොඩනැගූ ඇල්ගොරිතමය මහජන විරෝධය හමුවේ දින 4කින් බිඳ වැටුණා [2]. |

> [!IMPORTANT]
> **Core Insight (Slide 2):** *"Behind every number is a student: university offers depended on a school's past results, not on the student's own work."* (සෑම සංඛ්‍යාවක් පිටුපසම සිටින්නේ සැබෑ ශිෂ්‍යයෙකි: ඔවුන්ගේ විශ්වවිද්‍යාල අවස්ථාව තීරණය වූයේ ඔවුන්ගේ මහන්සිය මත නොව, ඔවුන්ගේ පාසලේ පසුගිය වසරවල ප්‍රතිඵල මතයි.)

![Ofqual 2020 Mathematics of Injustice Dashboard](images/lesson_6_3_ofqual_2020_mathematics_of_injustice.png)

---

## 2. Slide 3 & 6: The Policy Decision & Crisis Timeline (ප්‍රතිපත්තිමය විකල්ප 3 සහ මාර්තු–අගෝස්තු කාලරේඛාව)

### 2.1 Three Policy Options on the Table (Slide 3)
2020 මාර්තු 18 වන දින විභාග අවලංගු කළ විට රජය සහ Ofqual ඉදිරියේ විකල්ප 3ක් තිබුණා [2], [3]:

| Option (විකල්පය) | Description (ක්‍රමවේදය) | Primary Risk (ප්‍රධාන අවදානම) | Status (ගත් තීරණය) |
| :---: | :--- | :--- | :--- |
| **Option A** | **Teacher Grades (CAGs — Centre Assessment Grades):** සෑම පාසලක්ම ඉදිරිපත් කරන ගුරු අනුමාන ලකුණු ඒ අයුරින්ම ලබා දීම. | **Grade inflation (ලකුණු අවධමනය / ඉහළ යාම):** පාසල් විවිධ ප්‍රමිතීන්ගෙන් ලකුණු දීම නිසා ජාතික මට්ටමින් ඉහළ ලකුණු ප්‍රතිශතය ඉහළ යාම. | මුලදී ප්‍රතික්ෂේප විය; අගෝස්තු 17 U-turn එකෙන් පසු ක්‍රියාත්මක විය. |
| **Option B (Ofqual's Choice)** | **Historical Standardisation (ඓතිහාසික ප්‍රමිතිකරණය):** එක් එක් පාසලේ 2020 ලකුණු එම පාසලේම **2017–2019** ඓතිහාසික ප්‍රතිඵලවලට බලහත්කාරයෙන් ගැළපීම (**Fit each school's grades to its 2017–19 results**). | **A student is capped by their school's past:** දක්ෂ ශිෂ්‍යයෙකු තම පාසලේ පැරණි ප්‍රතිඵල සීමාව තුළ සිර වීම. | **Ofqual විසින් තෝරාගත් ක්‍රමය** (අගෝස්තු 13 ක්‍රියාත්මක කර අගෝස්තු 17 අහෝසි කරන ලදී). |
| **Option C** | **Defer Exams a Year (විභාග වසරකින් කල් දැමීම):** විභාග පැවැත්විය හැකි වන තෙක් ලකුණු නිකුත් කිරීම නතර කිරීම. | **University places, jobs and careers delayed:** සම්පූර්ණ ශිෂ්‍ය පරම්පරාවකගේ විශ්වවිද්‍යාල සහ රැකියා අනාගතය වසරකින් අඩාල වීම. | ප්‍රතික්ෂේප විය. |

**The Fundamental Trade-Off (Slide 3):** Ofqual ආයතනය එක් එක් ශිෂ්‍යයාගේ නිරවද්‍යතාවය (**Accuracy for each student**) වෙනුවට පසුගිය වසරවල ජාතික සංඛ්‍යාලේඛන සමඟ ඒකාකාරී බව (**Consistency with past years**) තෝරා ගත්තා. ජාතික ලකුණු මට්ටම් ආරක්ෂා වූ නමුත්, එහි සම්පූර්ණ වන්දිය ගෙවීමට සිදු වූයේ තනි තනි සිසුන්ටයි!

### 2.2 Complete Crisis Timeline: Five Months to Build, Four Days to Collapse (Slide 3 & Slide 6)

```mermaid
flowchart LR
    T1["18 Mar 2020\nExams cancelled across England"] --> T2["31 Mar 2020\nOfqual instructed to standardise teacher grades"]
    T2 --> T3["Jun 2020\nSchools submit CAGs & strict pupil rank orders"]
    T3 --> T4["4 Aug 2020\nScotland (SQA) downgrades 124,564 results"]
    T4 --> T5["11 Aug 2020\nScotland U-turns; student protests grow"]
    T5 --> T6["13 Aug 2020 (CRISIS DAY 1)\nEngland A-level results: 39.1% (~280,800) lowered"]
    T6 --> T7["15 Aug 2020 (CRISIS DAY 3)\n'No U-turn, no change'; Ofqual publishes appeal rules then pulls them within hours"]
    T7 --> T8["17 Aug 2020 (CRISIS DAY 5)\nEngland U-turn: Teacher CAGs restored"]
    T8 --> T9["20 Aug 2020\nGCSE results issued directly on teacher grades"]
    T9 --> T10["25 Aug 2020\nOfqual Chief Regulator Sally Collier resigns"]
```

- **4 August & 11 August 2020 (Scotland Warning Ignored):** එංගලන්තයට දින 9කට පෙර ස්කොට්ලන්තයේ (**SQA**) ප්‍රතිඵල නිකුත් වූ අතර එහිදී ලකුණු **124,564 ක්** පහත දමා තිබුණා [5]. අගෝස්තු 11 වන විට ස්කොට්ලන්ත රජය තම ඇල්ගොරිතමය ඉවත් කරගත්තද, එංගලන්තයේ Ofqual ආයතනය එම අනතුරු ඇඟවීම නොසලකා අගෝස්තු 13 වනදා තම ඇල්ගොරිතමය ක්‍රියාත්මක කළා.
- **Four Days, Not New Evidence (Slide 6):** අගෝස්තු 13 සිට 17 දක්වා දින 4 තුළ ඇල්ගොරිතමයේ කිසිදු නව තාක්ෂණික දෝෂයක් අලුතින් සොයාගත්තේ නැහැ; ඇල්ගොරිතමය නතර කළේ තාක්ෂණික සමාලෝචනයකින් නොව මහජන හා ශිෂ්‍ය විරෝධතා පීඩනය (**Public pressure, not a technical review**) මගිනුයි [1], [4].

---

## 3. Slide 4: How the Algorithm Worked — The Three Equations & Worked Proof (ඇල්ගොරිතමයේ ගණිතමය ආකෘතිය සහ සමීකරණ 3)

Ofqual ඇල්ගොරිතමය ක්‍රියාත්මක වූ පියවර 5 (Slide 4) [3]:
1. **Teacher Grade (CAG):** පාසල විසින් එක් එක් ශිෂ්‍යයාට ලැබිය යුතු අනුමාන ලකුණ (**Centre Assessment Grade**) ඉදිරිපත් කරයි.
2. **Rank Order:** ගුරුවරයා විසින් එම විෂය හදාරන සෑම ශිෂ්‍යයෙකුම 1 සිට $n$ දක්වා අනිවාර්ය පෙළගැස්මකට (**Strict Rank Order — no ties allowed**) ලක් කරයි.
3. **School History:** එම පාසලේ **2017–2019** වසර තුනේ ලකුණු ව්‍යාප්තිය (**Historical grade shares**) ලබා ගනී.
4. **Model Maps:** ගුරුවරයා දුන් ලකුණ ඉවත දමා, ශිෂ්‍යයාගේ Rank එක පාසලේ ඓතිහාසික ලකුණු ව්‍යාප්තිය මතට ආදේශ කරයි.
5. **Final Grade:** සංඛ්‍යානමය ලකුණ අවසාන ප්‍රතිඵලය ලෙස නිකුත් කරයි.

### The Model in Three Formal Equations (Slide 4)

#### Equation 1: Target Grade Mix for School $s$ (පාසලේ ඉලක්කගත ලකුණු ව්‍යාප්තිය)
$$P_s(g) = H_s(g) + \left[ Q_{s,2020}(g) - Q_{s,\text{hist}}(g) \right]$$

මෙහිදී:
- $s$: අදාළ පාසල / විභාග මධ්‍යස්ථානය (**School / Centre**).
- $g \in \{A^*, A, B, C, D, E, U\}$: අදාළ ලකුණු මට්ටම (**Grade Category**).
- $P_s(g)$: 2020 වසරේදී $s$ පාසලට $g$ ලකුණ ලබා දීමට ඇල්ගොරිතමය අවසර දෙන උපරිම ප්‍රතිශතය (**Target grade proportion for grade $g$ at school $s$**).
- $H_s(g)$: **2017–2019** වසරවලදී $s$ පාසලේ සිසුන් සැබවින්ම $g$ ලකුණ ලබාගත් ඓතිහාසික ප්‍රතිශතය (**School's 2017–19 historical grade share**).
- $Q_{s,2020}(g)$: 2020 කණ්ඩායමේ සිසුන්ගේ පැරණි සාමාන්‍ය පෙළ (**Prior GCSE results**) මත පදනම්ව පුරෝකථනය කළ ලකුණු ප්‍රතිශතය.
- $Q_{s,\text{hist}}(g)$: 2017–2019 කණ්ඩායම්වල පැරණි GCSE ප්‍රතිඵල මත පදනම්ව පුරෝකථනය කළ ලකුණු ප්‍රතිශතය.

> [!NOTE]
> **Intuition of Equation 1:** 2020 කණ්ඩායමේ GCSE මට්ටම පසුගිය වසරවල කණ්ඩායම්වලට සමාන නම් ($Q_{s,2020}(g) \approx Q_{s,\text{hist}}(g)$), එවිට දකුණු පස වරහන ශූන්‍ය වී **$P_s(g) = H_s(g)$** බවට පත්වේ! එනම් පාසලේ 2020 ප්‍රතිඵල 100% ක්ම එම පාසලේ 2017–19 ඉතිහාසයට සිර කරනු ලබයි. **2017–19 වසරවලදී එම පාසලේ කිසිවෙකු A\* ලබා නොතිබුණි නම් ($H_s(A^*) = 0$), 2020 වසරේදී එම පාසලේ කොතරම් දක්ෂ ශිෂ්‍යයෙකු සිටියත් කිසිවෙකුට A\* ලබාගත නොහැක ("If the school had no A\* in 2017–19, nobody in 2020 could get one" — Slide 4)!**

#### Equation 2: Grade Assignment for the Pupil Ranked $k$ of $n$ (Quantile Mapping Rule)
$$\text{Grade}(k) = \text{best } g \text{ where } \sum_{h \le g} P_s(h) \ge \frac{k}{n}$$

මෙහිදී:
- $n$: එම පාසලේ අදාළ විෂය හදාරන මුළු සිසුන් ගණන (**Cohort size**).
- $k \in \{1, 2, \dots, n\}$: ගුරුවරයා විසින් ශිෂ්‍යයාට ලබා දුන් අනුපිළිවෙළ (**Pupil's rank order**, $k=1$ යනු පන්තියේ පළමුවැන්නාය).
- $\frac{k}{n}$: ශිෂ්‍යයාගේ **Empirical Quantile Position (සමුච්චිත ප්‍රතිශතක පිහිටීම)**.
- $\sum_{h \le g} P_s(h)$: ඉහළම ලකුණේ ($A^*$) සිට $g$ ලකුණ දක්වා ඇති **Cumulative Target Grade Distribution (සමුච්චිත ලකුණු ප්‍රතිශතය)**.

#### Equation 3: Who the Model Applied To — The Cohort Size Switching Rule (පන්තියේ සිසුන් ගණන පිළිබඳ නීතිය)
$$\text{Awarded Grade Rule} = \begin{cases} \text{Teacher Grade (CAG)} & \text{if } n < 5 \\ \text{Weighted Blend of CAG and Model} & \text{if } 5 \le n \le 15 \\ \text{Pure Statistical Model } P_s(g) & \text{if } n > 15 \end{cases}$$

- **Why this rule caused massive unfairness:** සිසුන් 5 ට අඩු කුඩා පන්තිවල ($n < 5$) සංඛ්‍යානමය ආකෘතිය ක්‍රියාත්මක කළ නොහැකි බව පවසමින් Ofqual ආයතනය ඔවුන්ට ගුරුවරයා දුන් CAG ලකුණ ඒ අයුරින්ම ලබා දුන්නා! පෞද්ගලික පාසල්වල (**Private Independent schools**) Classics, Further Maths, Music, Modern Languages වැනි විෂයයන් සඳහා කුඩා පන්ති බහුලව පැවති නිසා ඔවුන්ගේ ලකුණු කිසිදු කප්පාදුවකින් තොරව ඉහළ ගිය අතර, රජයේ විශාල පාසල්වල ($n > 15$) සිසුන්ගේ ලකුණු ඇල්ගොරිතමය මගින් කපා දමනු ලැබුවා.

---

### Step-by-Step Worked Example (Slide 4 Numerical Proof)
Slide 4 හි දක්වා ඇති නිශ්චිත ගණිතමය නිදසුන පියවරෙන් පියවර විසඳමු:
- **Given Data:**
  - පන්තියේ මුළු සිසුන් ගණන: $n = 20$ (එබැවින් $n > 15$ නිසා 100% ක්ම සංඛ්‍යානමය ආකෘතිය ක්‍රියාත්මක වේ).
  - පාසලේ 2017–19 ඉතිහාසය අනුව $A^*$ ප්‍රතිශතය: $P_s(A^*) = 5\% = 0.05$.
  - එබැවින් මුළු පන්තියටම හිමිවන $A^*$ අවස්ථා ගණන:
    $$\text{A* places} = 5\% \times 20 = 0.05 \times 20 = 1\text{ student}$$
- **Case of Pupil Ranked $k = 1$ (Predicted $A^*$ by teacher):**
  $$\frac{k}{n} = \frac{1}{20} = 0.05 = 5\% \le P_s(A^*) \ (5\%) \implies \text{Receives } \mathbf{A^*}$$
- **Case of Pupil Ranked $k = 2$ (Also Predicted $A^*$ by teacher):**
  $$\frac{k}{n} = \frac{2}{20} = 0.10 = 10\%$$
  දැන් Equation 2 පරීක්ෂා කරමු:
  - $g = A^*$ සඳහා: $\sum_{h \le A^*} P_s(h) = 5\%$. නමුත් $\frac{k}{n} = 10\% > 5\%$ වන බැවින් $\sum_{h \le A^*} P_s(h) \ge \frac{k}{n}$ අසමානතාවය **තෘප්ත නොවේ!**
  - එබැවින් ගුරුවරයා විසින් $A^*$ ලබා දුන් පන්තියේ දෙවෙනියා ($k=2$) ස්වයංක්‍රීයවම **$A$ දක්වා පහත හෙළනු ලබයි ($\frac{k}{n} = \frac{2}{20} = 10\% > 5\% \implies A$)!**

---

## 4. Slide 5, 9 & 10: The Mathematics of Injustice, Four Compounded Biases & Four Formal Fairness Tests (අසාධාරණයේ ගණිතය, Bias වර්ග 4 සහ Fairness පරීක්ෂණ 4)

### 4.1 The Three Quantitative Injustice Proofs (Slide 5)

1. **Calculation 1 — Downgrades by Size:**
   $$\underbrace{35.6\%}_{-1\text{ grade}} + \underbrace{3.3\%}_{-2\text{ grades}} + \underbrace{0.2\%}_{-3\text{ grades}} = 39.1\%\text{ of all teacher grades lowered}$$
2. **Calculation 2 — Poorer Pupils Lost More at Grade C or Above (Socio-Economic Status — SES Disparity):**
   - **Low SES (අඩු ආදායම්ලාභී සිසුන්):** ගුරු අනුමානය (CAG) $= 85.0\% \longrightarrow$ ඇල්ගොරිතම ලකුණ $= 74.6\%$
     $$\text{Loss}_{\text{Low SES}} = 74.6\% - 85.0\% = -10.4\text{ percentage points (pp)}$$
   - **High SES (ඉහළ ආදායම්ලාභී සිසුන්):** ගුරු අනුමානය (CAG) $= 89.3\% \longrightarrow$ ඇල්ගොරිතම ලකුණ $= 81.0\%$
     $$\text{Loss}_{\text{High SES}} = 81.0\% - 89.3\% = -8.3\text{ percentage points (pp)}$$
   - **Relative Disparity Ratio:**
     $$\frac{10.4\text{ pp}}{8.3\text{ pp}} \approx 1.25\times\text{ larger drop for poorer pupils!}$$
   - **Widening of the Attainment Gap (Slide 10):**
     - ඇල්ගොරිතමයට පෙර (Before, under CAGs): $89.3\% - 85.0\% = 4.3\text{ points}$
     - ඇල්ගොරිතමයට පසු (After, under Model): $81.0\% - 74.6\% = 6.4\text{ points}$
     - **Gap Widened By:** $6.4 - 4.3 = \mathbf{+2.1\text{ percentage points}}$!
3. **Calculation 3 — Rise in A/A\* Share by School Type (2019 to 2020):**
   - **Independent (Private) Schools:** $+4.7\text{ pp}$
   - **State Comprehensive Schools:** $+2.0\text{ pp}$
   - **Academy Schools:** $+1.7\text{ pp}$
   - **Grammar Schools:** $+1.2\text{ pp}$
   - **Private vs. Comprehensive Ratio:**
     $$\frac{+4.7\text{ pp}}{+2.0\text{ pp}} = 2.35\times$$
   > **Key Insight (Slide 5):** *"The model never used school type. The small-class rule did the sorting."* (ඇල්ගොරිතමය තුළ 'පාසල් වර්ගය' නමින් Variable එකක් තිබුණේ නැහැ. නමුත් $n < 5$ කුඩා පන්ති නීතිය විසින් වක්‍රාකාරව පෞද්ගලික පාසල්වලට වාසිය ලබා දුන්නා — Proxy Discrimination!)

---

### 4.2 Four Kinds of Bias Compounded Inside One Model (Slide 9 — Suresh & Guttag, 2021 [10])

**Harini Suresh & John Guttag (2021)** ගේ *A Framework for Understanding Sources of Harm Throughout the ML Life Cycle* [10] වර්ගීකරණයට අනුව Ofqual ආකෘතිය තුළ Bias වර්ග 4ක් එකවර ක්‍රියාත්මක වුණා:

```mermaid
flowchart LR
    B1["01. Historical Bias\n(Past Inequality Encoded)\nDeprived schools had lower 2017–19 grades;\npast inequality copied into 2020"] --> B2["02. Aggregation Bias\n(Group Data, Individual Harm)\nSchool-level statistics applied to individuals;\nidentical pupils at different schools got different grades"]
    B2 --> B3["03. Measurement Bias\n(Teacher Rank as a Proxy)\nAssumed rank orders were calibrated identically\nacross schools with no cross-school check"]
    B3 --> B4["04. Feedback Loop\n(Gaps That Reinforce)\nLower 2020 grades -> Fewer uni places ->\nLower aspiration -> Lower future school history"]
    B4 -. "If used year after year" .-> B1
```

| # | Bias Type (Suresh & Guttag [10]) | Subtitle on Slide 9 | How It Operated Inside Ofqual's Algorithm (ක්‍රියාත්මක වූ ආකාරය) |
| :-: | :--- | :--- | :--- |
| **01** | **Historical Bias (ඓතිහාසික පක්ෂග්‍රාහීත්වය)** | *Past Inequality, Encoded* | දුෂ්කර හා අඩු ආදායම්ලාභී ප්‍රදේශවල පාසල්වල 2017–19 ප්‍රතිඵල අඩු මට්ටමක පැවති නිසා, එම ඓතිහාසික සමාජ අසමානතාවය 2020 සිසුන්ගේ ලකුණු තුළට සෘජුවම පිටපත් විය. |
| **02** | **Aggregation Bias (සමූහකරණ පක්ෂග්‍රාහීත්වය)** | *Group Data, Individual Harm* | මුළු පාසලේම සාමාන්‍ය සංඛ්‍යාලේඛන තනි ශිෂ්‍යයෙකු මත පැටවීම නිසා, එකම දක්ෂතාවය ඇති සිසුන් දෙදෙනෙකුට පාසල් දෙකකදී වෙනස් ලකුණු ලැබුණි. |
| **03** | **Measurement Bias (මිනුම් පක්ෂග්‍රාහීත්වය)** | *Teacher Rank as a Proxy* | සැබෑ විභාග ලකුණු වෙනුවට ගුරුවරයාගේ Rank Order එක ආදේශකයක් (**Proxy**) ලෙස ගත් අතර, සෑම පාසලකම ගුරුවරුන් එකම ආකාරයට Rank කරන බවට කිසිදු පරීක්ෂාවකින් තොරව උපකල්පනය කළේය. |
| **04** | **Feedback Loop (ස්වයං-ශක්තිමත් වන ප්‍රතිපෝෂණ චක්‍රය)** | *Gaps That Reinforce* | මෙම ආකෘතිය වසරින් වසර භාවිතා කළේ නම්: *Lower 2020 grades $\to$ Fewer university places $\to$ Lower aspiration and attainment $\to$ Lower history next year $\to$ Feeds next year's model*. |

---

### 4.3 Formal Mathematical Fairness Audit: Three Violated, One Untestable (Slide 10)

Slide 10 මගින් Machine Learning සාධාරණත්ව මිනුම් (**Formal Fairness Metrics**) 4ක් ඇසුරින් Ofqual ඇල්ගොරිතමය පරීක්ෂා කරයි:

| # | Fairness Metric & Academic Citation | Mathematical Formula (ගණිතමය සූත්‍රය) | Verdict (තීන්දුව) | Proof from 2020 Ofqual Data (දත්ත මගින් ඔප්පු කිරීම) |
| :-: | :--- | :--- | :---: | :--- |
| **1** | **Demographic Parity** (Barocas, Hardt & Narayanan, 2019 [14]) | $$P(\hat{Y}\downarrow \mid A=\text{low}) = P(\hat{Y}\downarrow \mid A=\text{high})$$ | **✕ VIOLATED (උල්ලංඝනය විය)** | අඩු ආදායම්ලාභී සිසුන්ට ($A=\text{low}$) C+ ලකුණු **$-10.4\text{ pp}$** ක් අහිමි වූ අතර ඉහළ ආදායම්ලාභී සිසුන්ට ($A=\text{high}$) අහිමි වූයේ **$-8.3\text{ pp}$** කි ($1.25\times$ වැඩි හානියක්; පරතරය $4.3 \to 6.4\text{ pts}$ දක්වා පුළුල් විය). |
| **2** | **Equalised Odds** (Hardt, Price & Srebro, 2016 [12]) | $$P(\hat{Y} \mid Y, A=a) = P(\hat{Y} \mid Y, A=a')$$ | **? UNTESTABLE (පරීක්ෂා කළ නොහැක)** | කිසිදු ශිෂ්‍යයෙකු විභාගයට පෙනී නොසිටි නිසා සැබෑ විභාග ලකුණ (**True ground-truth grade $Y$**) නොපවතී! $Y$ නොමැතිව Error rates සැසඳිය නොහැක. |
| **3** | **Counterfactual Fairness** (Kusner et al., 2017 [13]) | $$\hat{Y}_{A \leftarrow \text{school 1}} = \hat{Y}_{A \leftarrow \text{school 2}}$$ | **✕ VIOLATED (උල්ලංඝනය විය)** | එකම ශිෂ්‍යයා එකම Rank එක සහිතව දුර්වල ඓතිහාසික ප්‍රතිඵල ඇති පාසලකට ($\text{school 2}$) ඇතුළත් කළහොත් ඔහුට ලැබෙන්නේ ඊට වඩා අඩු ලකුණකි ($\hat{Y}_{A \leftarrow \text{school 1}} \ne \hat{Y}_{A \leftarrow \text{school 2}}$). |
| **4** | **Individual Fairness / Lipschitz Continuity** (Dwork et al., 2012 [11]) | $$d(\hat{Y}(x), \hat{Y}(x')) \le L \cdot d(x, x')$$ | **✕ VIOLATED (උල්ලංඝනය විය)** | *"Similar individuals must be treated similarly."* එකම ගුරු අනුමානය (CAG) සහ එකම Rank එක ඇති සමාන සිසුන් දෙදෙනෙකුට ($d(x, x') \approx 0$) වෙනස් පාසල් දෙකකදී හාත්පසින්ම වෙනස් ලකුණු ලැබුණි ($d(\hat{Y}(x), \hat{Y}(x')) \gg 0$). |

---

## 5. Slide 7 & 8: Stakeholder Impact (7 Groups) & Evaluation by Three Ethical Theories (පාර්ශවකරුවන් 7 දෙනා සහ ආචාර ධර්ම න්‍යායන් 3)

### 5.1 Stakeholder Impact: Who Bore the Cost? (Slide 7)

| Stakeholder Group (පාර්ශවකරුවා) | Headline Impact Label (Slide 7) | Concrete Consequence (සිදු වූ සැබෑ බලපෑම) |
| :--- | :---: | :--- |
| **1. Students (ශිෂ්‍යයන්)** | **MOST HARMED** | ලකුණු $\approx 280,000$ ක් පහත වැටුණි; ප්‍රතිඵල දිනයේදී විශ්වවිද්‍යාල අවස්ථා අහිමි විය; තම මහන්සිය වෙනුවට පාසල් ඉතිහාසය මත ලකුණු තීරණය විය; අභියාචනා මාර්ගය අවහිර විය. |
| **2. Schools (පාසල්)** | **REPUTATION HIT** | පසුගිය වසරවල ප්‍රතිඵල මෙවර සිසුන්ට එරෙහිව අවියක් ලෙස භාවිතා විය; දියුණු වෙමින් පැවති පාසල්වල ප්‍රගතිය මකා දැමුණි. |
| **3. Teachers (ගුරුවරුන්)** | **JUDGEMENT OVERRIDDEN** | සිසුන්ව වසර දෙකක් තිස්සේ හඳුනන ගුරුවරුන්ගේ වෘත්තීය තක්සේරුව (CAGs) ඇල්ගොරිතමය විසින් ඉවත දමනු ලැබීය. |
| **4. Universities (විශ්වවිද්‍යාල)** | **ADMISSIONS CHAOS** | අගෝස්තු 13 සිසුන්ගේ අවස්ථා අවලංගු කර, අගෝස්තු 17 U-turn එකෙන් පසු නැවත බඳවා ගැනීමට සිදුවීමෙන් දැඩි ව්‍යාකූලත්වයක් ඇති විය. |
| **5. Ofqual (විභාග නියාමකයා)** | **CREDIBILITY LOST** | ආයතනයේ මහජන විශ්වාසය බිඳ වැටුණු අතර අගෝස්තු 25 වන දින ප්‍රධාන නියාමකවරිය (Sally Collier) ඉල්ලා අස්විය. |
| **6. Government (රජය)** | **POLITICAL FAILURE** | දින 4ක් ඇතුළත හදිසි U-turn එකකට යාමට සිදු වූ අතර දේශපාලනිකව දැඩි අපකීර්තියකට පත් විය. |
| **7. Civil Society (සිවිල් සමාජය)** | **HELD THEM TO ACCOUNT** | ශිෂ්‍ය විරෝධතා, Foxglove නීතිමය අභියෝග සහ තොරතුරු දැනගැනීමේ (FOI) ඉල්ලීම් හරහා ඇල්ගොරිතමය පරාජය කිරීමට මූලික විය. |

---

### 5.2 Judged by Three Ethical Theories, the Model Fails Every Test (Slide 8)

| Ethical Theory & Philosophers | Core Moral Test (මූලික සදාචාර පරීක්ෂණය) | Application to Ofqual 2020 Algorithm (විශ්ලේෂණය) | Final Verdict (තීන්දුව) |
| :--- | :--- | :--- | :---: |
| **1. Consequentialism / Utilitarianism** (Jeremy Bentham, 1789 [6]; John Stuart Mill, 1863 [7]) | *Does it produce the best overall outcome (greatest good for the greatest number)?* | • **Ofqual's Case:** ලකුණු පැරණි රටාවට සීමා කිරීමෙන් සමස්ත ලකුණුවල වටිනාකම ආරක්ෂා වන බව තර්ක කළේය.<br>• **Actual Cost:** ලකුණු $\approx 280,000$ ක් පහත හෙළූ අතර එක ලකුණකින් විශ්වවිද්‍යාල වරම් අහිමි විය.<br>• **Empirical Refutation:** U-turn එකෙන් පසු ඉහළම ලකුණු (A/A\*) ප්‍රතිශතය **$25.2\%$ සිට $37.7\%$ දක්වා** ඉහළ ගියද, විශ්වවිද්‍යාල පද්ධතිය කඩා නොවැටී එය දරා ගත්තේය (**"After the U-turn, top grades rose from 25.2% to 37.7% and universities absorbed it"**). | **✕ FAILS:** Individual harm uncounted. |
| **2. Kantian Deontology** (Immanuel Kant, 1785, *Groundwork* [8]) | *Are people treated as ends in themselves, never merely as means (Formula 2)? Can the rule be universalised without contradiction (Formula 1)?* | • **Formula of Humanity Violated:** ජාතික සංඛ්‍යාලේඛන ලස්සනට තබා ගැනීම සඳහා සිසුන්ව හුදු දත්ත ලක්ෂ්‍ය (**Data points / statistical means**) ලෙස භාවිතා කළේය; ඔවුන්ගේ කැමැත්තක් හෝ පූර්ව පැහැදිලි කිරීමක් නොතිබුණි.<br>• **Universalizability Violated:** සෑම පාසලක්ම එහි අතීත ප්‍රතිඵල මත පමණක් ලකුණු දිය යුතුය යන නීතිය විශ්වීය කළහොත්, **අලුතින් ආරම්භ කළ ඉතිහාසයක් නොමැති පාසලකට කිසිදා ලකුණු ලබා දිය නොහැක ("Universalise it: a new school with no history could not be graded at all")**! | **✕ FAILS:** Students used as data points. |
| **3. Virtue Ethics** (Aristotle, *Nicomachean Ethics* [9]) | *What would a person or institution of practical wisdom (Phronesis) and moral character do?* | ප්‍රධාන ගුණධර්ම 3ක්ම කඩ විය:<br>1. **Prudence (ප්‍රායෝගික ප්‍රඥාව / දූරදර්ශී බව):** කුඩා පන්තිවලට ($n<5$) ලැබෙන අසාධාරණ වාසිය කලින්ම දැන සිටියද එය නිවැරදි නොකළේය.<br>2. **Honesty (අවංකභාවය):** ඇල්ගොරිතමයේ සම්පූර්ණ විස්තර ප්‍රතිඵල නිකුත් කරන දිනය වන තෙක්ම රහසක්ව තබා ගත්තේය.<br>3. **Justice (සාධාරණත්වය):** අඩු ආදායම්ලාභී සිසුන්ට වැඩි C+ ලකුණු ප්‍රමාණයක් ($10.4$ vs $8.3\text{ pts}$) අහිමි කළේය. | **✕ FAILS:** Three virtues absent. |

---

## 6. Slide 11, 12 & 13 (+ `transcript.md` Deep Dive): Accountability Failure, Human Oversight & Defence vs. Rebuttal

### 6.1 Slide 11: Accountability Failure — Bovens' Three-Part Framework & The "Mutant Algorithm"
ප්‍රතිඵල අර්බුදය පුපුරා ගිය විට කිසිදු ආයතනයක් වගකීම භාර ගත්තේ නැහැ. ඉහළ සිට පහළටම වරද පැටවීමේ දාමයක් (**Blame-passing chain**) ක්‍රියාත්මක වුණා [2], [17]:

```mermaid
flowchart TD
    M["1. MINISTERS (Department for Education)\nAnswerability Failed:\n'Ofqual is an independent regulator. This is their decision.'"] --> O["2. OFQUAL (The Regulator)\nTransparency Failed:\n'We followed established, well-validated statistical practice.'"]
    O --> E["3. EXAM BOARDS (AQA, Pearson, OCR)\nLiability Diffused:\n'We implemented the specification we were given.'"]
    E --> A["4. THE ALGORITHM ('Mutant Algorithm')\nDecision Obscured:\nCannot explain itself, cannot be held to account!\n(PM Boris Johnson, 26 Aug 2020 [17]; Pasquale [16])"]
```

- **Mark Bovens (2007) [15] — Accountability Has 3 Parts (All Three Failed in 2020):**
  1. **✕ Information Failed (තොරතුරු ලබා දීම අසමත් විය):** ඇල්ගොරිතමයේ තාක්ෂණික වාර්තාව (පිටු 319ක ලේඛනය) ප්‍රසිද්ධ කළේ ප්‍රතිඵල නිකුත් වූ දිනයේදී පමණයි.
  2. **✕ Debate Failed (සංවාදයට හා ප්‍රශ්න කිරීමට ඇති අවස්ථාව අසමත් විය):** ඇල්ගොරිතමය භාවිතා කිරීමට පෙර එය පරීක්ෂා කිරීමට හෝ ප්‍රශ්න කිරීමට පාසල්වලට, සිසුන්ට හෝ ස්වාධීන විශේෂඥයන්ට අවස්ථාවක් ලබා දුන්නේ නැහැ.
  3. **✕ Consequences Failed (වගවීමේ ප්‍රතිවිපාක අසමත් විය):** නිලධාරීන් දෙදෙනෙකු (Ofqual Chief Regulator Sally Collier සහ DfE Permanent Secretary Jonathan Slater) ඉල්ලා අස්වුවද, ඇල්ගොරිතමයේ සැලසුම සඳහා නීතිය හමුවේ කිසිවෙකු වගඋත්තරකරුවෙකු වූයේ නැහැ.
- **Boris Johnson's "Mutant Algorithm" [17] & Frank Pasquale's *The Black Box Society* (2015) [16]:**
  2020 අගෝස්තු 26 වන දින අගමැති බොරිස් ජොන්සන් සිසුන් අමතමින් ප්‍රකාශ කළේ ඔවුන්ගේ ලකුණු විනාශ කළේ **"Mutant Algorithm" (විකෘති ඇල්ගොරිතමයක්)** විසින් බවයි! Frank Pasquale [16] පෙන්වා දෙන පරිදි, විනිවිදභාවයකින් තොර Black-box පද්ධති මගින් බලධාරීන්ට තමන් ගත් දේශපාලන හා ප්‍රතිපත්තිමය තීරණ "පරිගණක ආකෘතියක්" පිටුපස සැඟවීමට අවස්ථාව ලබා දෙනවා.

---

### 6.2 Slide 12 (+ `transcript.md` Speaker Commentary): Human Oversight — Required vs. Delivered

Slide 12 සහ `transcript.md` (Thisara ගේ ඉදිරිපත් කිරීම) මගින් පෙන්වා දෙන්නේ Ofqual ආයතනය **මිනිස් අධීක්ෂණය (Human Oversight) කඩදාසි මත පමණක් තබා ගනිමින් එහි සැබෑ හරය සම්පූර්ණයෙන්ම ඉවත් කළ ආකාරයයි ("Ofqual kept the letter of human oversight and removed its substance")** [1], [3], [18], [19]:

| Governance Principle (මූලධර්මය) | ✓ WHAT WAS REQUIRED (තිබිය යුතුව තිබූ දෙය) | ✕ WHAT ACTUALLY HAPPENED (සැබවින්ම සිදු වූ දෙය — Slide 12 & `transcript.md`) |
| :--- | :--- | :--- |
| **1. Explainability (පැහැදිලි කළ හැකි බව)** | **Students understand why their grade changed:** තම ලකුණ වෙනස් වූයේ ඇයිදැයි දැනගැනීමට සිසුන්ට අයිතියක් තිබුණි. | **Black box:** සම්පූර්ණ ගණිතමය ක්‍රමවේදය Black box එකක් ලෙස සඟවා තබා ප්‍රතිඵල දිනයේදී (අගෝස්තු 13) පමණක් ප්‍රසිද්ධ කළේය. |
| **2. Human Oversight (මිනිස් අධීක්ෂණය)** | **Real human review of each automated grade:** ස්වයංක්‍රීයව වෙනස් කළ සෑම ලකුණක්ම සැබෑ මිනිසෙකු විසින් පරීක්ෂා කිරීම. | **Rubber stamp:** ගුරුවරුන් සති ගණනකට පෙර ශිෂ්‍ය Rank ලැයිස්තුව යැවූවා පමණි; ඇල්ගොරිතමය නිකුත් කළ අවසාන තනි ප්‍රතිඵලය (**Final individual result**) කිසිදු මිනිසෙකු පරීක්ෂා කළේ නැත. |
| **3. Individual Appeal (පුද්ගලික අභියාචනා අයිතිය)** | **Challenge a grade on its own merits:** තමන්ගේ සැබෑ දක්ෂතාවය මත ලකුණ අභියෝගයට ලක් කිරීමේ අවස්ථාව. | **Appeals blocked:** අගෝස්තු 15 වන දින අභියාචනා නීති (**Appeal rules**) ප්‍රකාශයට පත් කර **පැය කිහිපයක් ඇතුළත නැවත ඉවත් කර ගන්නා ලදී ("withdrawn within hours")**! |
| **4. Proportionality (සමානුපාතික ආරක්ෂාව)** | **Safeguards scaled to the harm at stake:** සිදුවිය හැකි හානියේ බරපතලකමට සරිලන ආරක්ෂක පියවර යෙදීම. | **Severe harm:** නිසි ආරක්ෂක පියවර නොතිබූ නිසා සිසුන්ගේ විශ්වවිද්‍යාල අවස්ථා, අනාගත සැලසුම් සහ මානසික සුවතාවයට දැඩි හානි සිදු විය. |
| **5. UK GDPR Article 22 [19] (ස්වයංක්‍රීය තීරණවලින් ආරක්ෂා වීම)** | **Protection from solely automated decisions:** මිනිස් මැදිහත්වීමකින් තොරව පරිගණකයක් පමණක් ගන්නා තීරණවලින් ආරක්ෂා වීමේ නීතිමය අයිතිය. | **"Human input" claim:** GDPR Article 22 නීතියෙන් රිංගා යාම සඳහා, ගුරුවරුන් මාස දෙකකට පෙර එවූ Rank orders "මිනිස් මැදිහත්වීමක්" (**Human involvement**) ලෙස Ofqual ආයතනය තර්ක කළේය! |

---

### 6.3 Slide 13 (+ `transcript.md` Deep Dive): Critical Analysis — Ofqual's Four Defences vs. Rebuttals

Slide 13 සහ `transcript.md` මගින් Ofqual සහ අධ්‍යාපන දෙපාර්තමේන්තුව (DfE) ඉදිරිපත් කළ ප්‍රධාන නිදහසට කරුණු 4 (**Four Defences**) සහ ඒවා බිඳ වැටෙන ආකාරය (**Rebuttals**) ඉදිරිපත් කරයි [1], [2], [19]:

> **Core Pattern (Slide 13 & `transcript.md`):** *"Ofqual's four defences hold for the system and fail for the student. Every defence measures the system average; every harm happened to one student."* (Ofqual හි සෑම නිදහසට කරුණක්ම බැලුවේ පද්ධතියේ සමස්ත සාමාන්‍යය දෙසයි; නමුත් සෑම සැබෑ හානියක්ම සිදු වූයේ තනි ශිෂ්‍යයෙකුටයි.)

| # | WHAT OFQUAL AND DfE SAID (Ofqual ඉදිරිපත් කළ නිදහසට කරුණ) | WHY IT DOES NOT HOLD (එය බිඳ වැටෙන ගණිතමය සහ නීතිමය හේතුව — Slide 13 & `transcript.md`) |
| :-: | :--- | :--- |
| **1** | **"Teacher grades would inflate results."** (ගුරු ලකුණු දුන්නොත් ප්‍රතිඵල කෘත්‍රිමව ඉහළ යනු ඇත.) | ලකුණු ඉහළ යාම (Inflation) මගින් සිදුවන සුළු බලපෑම සියලු දෙනා අතර සමව බෙදී යයි; නමුත් ලකුණු කප්පාදු කිරීමෙන් එහි සම්පූර්ණ බර **$\approx 280,000$ ක් වූ ඇතුළත් කිරීම්** මත පැටවුණි. තවද, U-turn එකෙන් පසු ඉහළම ලකුණු **$37.7\%$** දක්වා ඉහළ ගියද පද්ධතිය එය දරා ගත්තේය. |
| **2** | **"96% of grades matched or were within one grade."** (ලකුණුවලින් 96% ක්ම ගුරු ලකුණට සමාන හෝ එක් ලකුණක වෙනසක් පමණක් විය.) | **එක ලකුණක් (One grade)** යනු විශ්වවිද්‍යාල වරමක් අහිමි වීමට හොඳටම ප්‍රමාණවත්ය (උදා: A වෙනුවට B ලැබීම). ඊටත් වඩා, ඉතිරි **$3.5\%$** ($3.3\% + 0.2\%$) යනු ලකුණු 2කින් හෝ 3කින් පහත වැටුණු සිසුන්ය: $$0.035 \times 718,276 = 25,139.66 \approx \mathbf{25,100\text{ entries}}$$ ලකුණු දෙකකින් හෝ වැඩි ගණනකින් කඩා වැටුණි! |
| **3** | **"The model does not differentiate between school types."** (ඇල්ගොරිතමය පාසල් වර්ග අතර වෙනසක් නොකරයි.) | ඇල්ගොරිතමයට පාසල් වර්ගය අවශ්‍ය වූයේ නැත! සිසුන් 5ට අඩු පන්ති ($n < 5$) ගුරු ලකුණු රඳවා ගත් නිසා, පෞද්ගලික පාසල්වල A/A\* ලකුණු **$+4.7\text{ pts}$** වලින් ඉහළ ගිය අතර රජයේ සාමාන්‍ය පාසල්වල (Comprehensives) ඉහළ ගියේ **$+2.0\text{ pts}$** පමණි. |
| **4** | **"Teacher ranking provided human involvement."** (ගුරුවරුන් ලබා දුන් Rank ලැයිස්තුව නිසා මිනිස් මැදිහත්වීමක් තිබුණි.) | **UK GDPR Article 22** මගින් ඉල්ලා සිටින්නේ ස්වයංක්‍රීය තීරණයකින් පසු සිදු කරන **Meaningful human review (අර්ථවත් මිනිස් පරීක්ෂාවක්)** මිස, ඇල්ගොරිතමය ක්‍රියාත්මක වීමට සති ගණනකට පෙර ආදානයක් (Input) ලෙස යැවූ Rank ලැයිස්තුවක් නොවේ! |

---

## 7. Slide 14–18: Regulatory Response, EU AI Act Audit, UK vs. EU Comparison & Professional Code Breaches

### 7.1 Slide 14: Regulatory Response — Why the Law Reacted Late
1. **August 2020 Legal Challenge (Foxglove [20]):**
   - Digital rights සංවිධානයක් වන **Foxglove** [20] සහ සිසුන් විසින් **UK GDPR Article 22** සහ **Equality Act 2010 (Discrimination Law)** යටතේ Ofqual ආයතනයට එරෙහිව නඩු පැවරීමට පියවර ගත්තා.
   - නමුත් අගෝස්තු 17 වන දින රජය U-turn එක ප්‍රකාශයට පත් කළ නිසා, කිසිදු අධිකරණයක් හෝ නියාමකයෙකු (ICO) මෙම ඇල්ගොරිතමය පිළිබඳ නිල නීතිමය තීන්දුවක් ලබා දීමට පෙරම නඩුව අවසන් වුණා (**"The 17 Aug U-turn came before any ruling; no enforcement action followed"**).
2. **What Was Missing in 2020 (Regulatory Gap):**
   - UK තුළ AI සඳහා විශේෂිත නීතියක් නොතිබුණි.
   - මිශ්‍ර මිනිස්-AI තීරණ (**Mixed human–AI decisions**) සඳහා GDPR Article 22 අදාළ වන ආකාරය අපැහැදිලි විය.
   - **Conflict of Interest:** Ofqual ආයතනයම ඇල්ගොරිතමය නිර්මාණය කර, Ofqual ආයතනයම එහි නියාමකයා ලෙස කටයුතු කළේය (**"Ofqual designed the model and regulated it"**)!
   - ස්වාධීන ඇල්ගොරිතම විගණකවරයෙකු (**Independent algorithm auditor**) නොසිටි අතර, පාර්ලිමේන්තුව මේ පිළිබඳව ප්‍රශ්න කළේ ප්‍රතිඵල නිකුත් වී හානිය සිදු වූ පසුවයි.
3. **Reforms Since (2021–2025):**
   - **Algorithmic Transparency Recording Standard — ATRS (2021) [21]:** රාජ්‍ය ආයතන භාවිතා කරන ඇල්ගොරිතම ප්‍රසිද්ධියේ ලේඛනගත කිරීමේ ප්‍රමිතිය.
   - **UK AI White Paper (2023) [22]:** Cross-sector මූලධර්ම 5.
   - **Data (Use and Access) Act 2025 [23]:** UK තුළ ස්වයංක්‍රීය තීරණ ගැනීමේ (Automated decision-making) නීති නැවත ලිවීම.
   - **EU AI Act (2024/1689) [24]:** අධ්‍යාපන ක්ෂේත්‍රයේ ලකුණු ලබා දෙන AI පද්ධති **High-Risk** ලෙස නම් කර පූර්ව-භාවිත පරීක්ෂාවන් අනිවාර්ය කිරීම.

---

### 7.2 Slide 15 & 16: Under the EU AI Act (2024/1689), Where Would Ofqual's Model Land?

**EU AI Act (Regulation (EU) 2024/1689) [24] හි Annex III, Point 3** යටතේ අධ්‍යාපන ආයතනවලට ඇතුළත් කර ගැනීම සහ විභාග ඇගයීම සඳහා භාවිතා කරන AI පද්ධති (**Education and vocational training grading AI**) සෘජුවම **HIGH-RISK AI** ලෙස වර්ගීකරණය කර තිබෙනවා. එබැවින් Ofqual ඇල්ගොරිතමය EU AI Act යටතේ ක්‍රියාත්මක කළේ නම්, කිසිදු ශිෂ්‍යයෙකුට ලකුණු දීමට පෙර **නීතිමය වගකීම් 6ක් (Six Mandatory Legal Duties)** සම්පූර්ණ කිරීමට සිදුවෙනවා:

| EU AI Act Article | Mandatory Duty (නීතිමය වගකීම) | What It Requires Before Deployment (භාවිතයට පෙර කළ යුතු දෙය) | How Ofqual 2020 Failed It (Ofqual අසමත් වූ ආකාරය) |
| :---: | :--- | :--- | :--- |
| **Article 9** | **Risk Management (අවදානම් කළමනාකරණය)** | පද්ධතියේ සමස්ත ජීවන චක්‍රය පුරාම සිදුවිය හැකි අවදානම් කලින් හඳුනාගෙන අවම කිරීම. | කුඩා පන්ති වාසිය සහ Low-SES සිසුන්ට වන හානිය දැන දැනම නොසලකා හැරියේය. |
| **Article 10** | **Data Governance (දත්ත පාලනය)** | පුහුණු සහ ආදාන දත්තවල Bias සහ ඓතිහාසික අසමානතා පරීක්ෂා කර නිවැරදි කිරීම. | 2017–19 ඓතිහාසික අසමානතා ($H_s(g)$) කිසිදු නිවැරදි කිරීමකින් තොරව 2020 මත පැටවීය. |
| **Article 13** | **Transparency (විනිවිදභාවය)** | පද්ධතියේ ක්‍රියාකාරිත්වය සහ සීමාවන් පරිශීලකයන්ට පැහැදිලිව තේරුම් ගත හැකි ලෙස ප්‍රසිද්ධ කිරීම. | ප්‍රතිඵල නිකුත් වන දිනය වන තෙක්ම ආකෘතිය Black box එකක් ලෙස සඟවා තැබීය. |
| **Article 14** | **Human Oversight (මිනිස් අධීක්ෂණය)** | සැබෑ මිනිසුන්ට AI තීරණය පරීක්ෂා කර එය වෙනස් කිරීමට (**Override**) බලය ලබා දීම. | තනි ශිෂ්‍ය ප්‍රතිඵල කිසිදු මිනිසෙකු පරීක්ෂා නොකළ අතර අභියාචනා නීති පැය කිහිපයකින් ඉවත් කර ගත්තේය. |
| **Article 26** | **Deployer Duties (ක්‍රියාත්මක කරන්නාගේ වගකීම්)** | පද්ධතිය භාවිතා කරන රාජ්‍ය ආයතනය විසින් එහි බලපෑම නිරීක්ෂණය කිරීම සහ බලපෑමට ලක්වන අයට දැනුම් දීම. | සිසුන්ට පූර්ව දැනුම් දීමක් හෝ Fundamental Rights Impact Assessment එකක් සිදු නොකළේය. |
| **Article 49** | **Registration (ලියාපදිංචි කිරීම)** | භාවිතයට පෙර **EU Public Database** එකෙහි High-Risk පද්ධතිය ලියාපදිංචි කිරීම. | මහජන පරීක්ෂාවෙන් තොරව රහසිගතව නිපදවා ක්‍රියාත්මක කළේය. |

- **Penalties under Article 99 (Slides 15 & 16):** මෙම High-Risk වගකීම් කඩ කළහොත් **€15 million හෝ ගෝලීය පිරිවැටුමෙන් 3%** දක්වා දඩ (සහ තහනම් AI ක්‍රියාවන් සඳහා **€35 million හෝ 7%** දක්වා දඩ) පැනවිය හැකියි [24].

### Comparative Table: UK Principles-Based vs. EU AI Act Risk-Tiered (Slide 16)

| Dimension (මිනුම) | 🇬🇧 UK (Principles-Based / Pro-Innovation [22]) | 🇪🇺 EU AI Act (Risk-Tiered & Binding [24]) |
| :--- | :--- | :--- |
| **Approach (ප්‍රවේශය)** | **Pro-innovation:** Sector regulators; no central AI law. | **Risk-tiered:** Duties scale with potential harm. |
| **Force (නීතිමය බලය)** | **Non-statutory:** Five cross-sector principles as guidance. | **Legally binding:** Fines up to €35m or 7% of turnover (and €15m / 3% for operator/deployer breaches). |
| **Education AI (අධ්‍යාපන AI)** | **Not singled out:** Left to Ofqual and DfE to judge. | **Named High-Risk:** **Annex III Point 3** explicitly covers grading & admissions AI. |
| **Audit (විගණනය)** | **Gap exposed:** No mandatory pre-deployment audit duty for public-sector models. | **Checked before use:** Risk, data, and oversight duties legally required **up front**. |

---

### 7.3 Slide 17: Professional Ethics Audit — BCS Code of Conduct & IEEE Ethically Aligned Design

Ofqual ඇල්ගොරිතමය සැලසුම් කිරීමේ සිට එය ආරක්ෂා කිරීම දක්වා සෑම අදියරකදීම **BCS Code of Conduct (2022) [25]** සහ **IEEE Ethically Aligned Design (2019) [26]** යන වෘත්තීය ආචාර ධර්ම සංග්‍රහයන් දෙකම උල්ලංඝනය වුණා:

| BCS Code of Conduct (2022) [25] — 4 Duties | How Ofqual Breached It | IEEE Ethically Aligned Design (2019) [26] — 4 Principles | How Ofqual Breached It |
| :--- | :--- | :--- | :--- |
| **1. Public Interest** (*Due regard for public wellbeing*) | ලකුණු $\approx 280,000$ ක් පහත හෙළමින් සිසුන්ට දැඩි හානියක් සිදු කළේය. | **1. Human Well-Being** (*People before system efficiency*) | එක් එක් ශිෂ්‍යයාගේ යහපත වෙනුවට ජාතික සංඛ්‍යානමය නිරවද්‍යතාවයට ප්‍රමුඛතාවය දුන්නේය. |
| **2. Professional Competence** (*Do not claim competence you lack*) | පූර්ණ වලංගුකරණයකින් (Full validation) තොරව ආකෘතිය සාර්ථක බව ප්‍රකාශ කළේය. | **2. Accountability** (*Humans can intervene and override*) | ලකුණු නිකුත් කරන විට කිසිදු මිනිස් Override හැකියාවක් ලබා නොදුන්නේය. |
| **3. Honesty & Integrity** (*Ethics before reputation*) | සිසුන්ව ආරක්ෂා කරනු වෙනුවට ආයතනයේ කීර්තිනාමය රැකගැනීමට ආකෘතිය ආරක්ෂා කළේය. | **3. Transparency** (*People can see how outputs arise*) | ඇල්ගොරිතමයේ තර්කනය සඟවා තැබූ නිසා අභියාචනා කිරීම නොහැකි තරම් දුෂ්කර විය. |
| **4. Professional Responsibility** (*Own the consequences of your work*) | වගකීම භාර ගැනීම සිදු වූයේ මහජන විරෝධයෙන් පසු ඉල්ලා අස්වීමකින් පමණි. | **4. Awareness of Misuse** (*Anticipate harm and mitigate it*) | කුඩා පන්තිවලට ($n<5$) ලැබෙන අසාධාරණ වාසිය කලින් දැන සිටියද එය නිවැරදි නොකළේය. |

---

### 7.4 Slide 18: Conclusion & Three Lessons for AI Governance

> **Who Exactly Failed? (Slide 18):**
> *"Not the model alone. The algorithm did exactly what it was designed to do. The people who designed, deployed and defended it never asked whether it should grade students at all."* (අසමත් වූයේ ඇල්ගොරිතමය පමණක් නොවේ. ඇල්ගොරිතමය කළේ එයට සැලසුම් කළ දෙයයි. එය සැලසුම් කළ, ක්‍රියාත්මක කළ සහ ආරක්ෂා කළ මිනිසුන් කිසිවිටෙකත් 'ඇල්ගොරිතමයකින් සිසුන්ගේ ජීවිතවලට ලකුණු දිය යුතුද?' යන මූලික ප්‍රශ්නය ඇසුවේ නැත.)

**Three Enduring Lessons for AI Governance (Slide 18):**
1. **01 — Assign accountability before deployment:** සෑම ස්වයංක්‍රීය තීරණයකටම වගකිව යුතු නිශ්චිත හිමිකරුවා (**Named Owner**) පද්ධතිය ක්‍රියාත්මක කිරීමට **පෙර** නම් කරන්න—එය කඩා වැටුණු පසුව නොවේ.
2. **02 — Make explainability a precondition:** මිනිසුන්ට තේරුම් ගත නොහැකි හෝ අභියෝගයට ලක් කළ නොහැකි තීරණයක් කිසිවිටෙකත් සුජාත (**Legitimate**) තීරණයක් නොවේ.
3. **03 — Treat risk-based law as infrastructure:** **EU AI Act** වැනි අවදානම්-පාදක නීති යනු හුදු ලිපිලේඛන (**Paperwork**) නොව, සමාජය තුළ සාධාරණත්වය බලාත්මක කරන මූලික යටිතල පහසුකමයි (**Infrastructure**).

---

## 8. 🛠️ Practical Task / Hands-On Exercise: Python Simulation of the Ofqual 2020 Algorithm (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
Slide 4 සහ Slide 5 හි ඇති Ofqual 2020 සමීකරණ 3 ($P_s(g)$, $\text{Grade}(k)$, සහ Cohort Size Rule $n < 5 \text{ vs } n > 15$) Python මගින් ක්‍රියාත්මක කර, එකම දක්ෂතාවය ඇති සිසුන් දෙදෙනෙකුට (Predicted $A^*$, Rank #2) **රජයේ විශාල පාසලකදී ($n = 20$)** සහ **පෞද්ගලික කුඩා පන්තියකදී ($n = 4$)** ලැබෙන ලකුණු වෙනස් වන ආකාරය (**Counterfactual & Individual Fairness Violation**) ප්‍රායෝගිකව ඔප්පු කරන්න.

### Step-by-Step Tasks
1. **Task 1:** Equation 1 ($P_s(g) = H_s(g) + [Q_{s,2020}(g) - Q_{s,\text{hist}}(g)]$) ක්‍රියාත්මක කරන්න.
2. **Task 2:** Equation 2 ($\sum_{h \le g} P_s(h) \ge k/n$) සහ Equation 3 ($n < 5 \implies \text{CAG}, n > 15 \implies \text{Model}$) ක්‍රියාත්මක කර $n = 20$ පන්තියක සියලුම සිසුන්ගේ ලකුණු ගණනය කරන්න.
3. **Task 3:** Slide 2, 5, 10, සහ 13 හි ඇති ජාතික සංඛ්‍යාලේඛන ($718,276$ entries, $39.1\%$ downgraded, $3.5\%$ dropped $\ge 2$ grades, $2.35\times$ school gap, $1.25\times$ SES gap) ස්වයංක්‍රීයව ගණනය කර පෙන්වන්න.

### Starter Code & Complete Reference Solution (`ofqual_2020_simulation.py`)

```python
from typing import Dict, List, Tuple

GRADES = ["A*", "A", "B", "C", "D", "E", "U"]

def compute_target_distribution(
    H_s: Dict[str, float],
    Q_2020: Dict[str, float],
    Q_hist: Dict[str, float]
) -> Dict[str, float]:
    """Equation 1: Ps(g) = Hs(g) + [Qs,2020(g) - Qs,hist(g)]"""
    P_s = {}
    for g in GRADES:
        P_s[g] = max(0.0, H_s.get(g, 0.0) + (Q_2020.get(g, 0.0) - Q_hist.get(g, 0.0)))
    total = sum(P_s.values())
    return {g: P_s[g] / total for g in GRADES}

def assign_ofqual_grade(k: int, n: int, cag: str, P_s: Dict[str, float]) -> str:
    """Equations 2 & 3: Cohort rule (n<5 -> CAG, n>15 -> Quantile mapping)"""
    if n < 5:
        return cag  # Small-class rule kept teacher CAGs!
    quantile = k / float(n)
    cumulative = 0.0
    for g in GRADES:
        cumulative += P_s[g]
        if cumulative + 1e-9 >= quantile:
            return g
    return "U"

def run_ofqual_simulation() -> None:
    # Historical distribution for a State Comprehensive School (n = 20, 5% A*)
    H_state = {"A*": 0.05, "A": 0.15, "B": 0.30, "C": 0.30, "D": 0.15, "E": 0.05, "U": 0.00}
    Q_same  = H_state.copy()  # Assume Q_2020 == Q_hist so Ps(g) = Hs(g)
    P_state = compute_target_distribution(H_state, Q_same, Q_same)

    print("=== SIMULATION 1: WORKED EXAMPLE FROM SLIDE 4 (State School, n = 20, 5% A*) ===")
    teacher_cags_top5 = ["A*", "A*", "A", "A", "A"]
    for k in range(1, 6):
        cag = teacher_cags_top5[k - 1]
        awarded = assign_ofqual_grade(k=k, n=20, cag=cag, P_s=P_state)
        status = "UNCHANGED" if awarded == cag else f"DOWNGRADED ({cag} -> {awarded})"
        print(f"  Pupil Rank k={k:2d}/20 (k/n = {k/20*100:5.1f}%) | Teacher CAG: {cag:2s} | Awarded: {awarded:2s} | {status}")

    print("\n=== SIMULATION 2: COUNTERFACTUAL & INDIVIDUAL FAIRNESS TEST (Rank k = 2, CAG = A*) ===")
    grade_state = assign_ofqual_grade(k=2, n=20, cag="A*", P_s=P_state)
    grade_private_small = assign_ofqual_grade(k=2, n=4, cag="A*", P_s=P_state)
    print(f"  Pupil A (State Comprehensive, n=20, Rank #2, CAG=A*) -> Awarded: {grade_state}")
    print(f"  Pupil B (Private School Small Class, n=4, Rank #2, CAG=A*) -> Awarded: {grade_private_small}")
    print("  Verdict: VIOLATES Counterfactual Fairness (Kusner et al.) & Individual Fairness (Dwork et al.)!\n")

    print("=== SIMULATION 3: NATIONAL AUDIT METRICS (SLIDES 2, 5, 10 & 13) ===")
    total_entries = 718276
    drop_1, drop_2, drop_3 = 0.356, 0.033, 0.002
    total_drop_pct = drop_1 + drop_2 + drop_3
    severe_drop_pct = drop_2 + drop_3
    print(f"  Total Downgraded Share     : {total_drop_pct*100:.1f}% ({total_drop_pct * total_entries:,.0f} entries)")
    print(f"  Dropped >= 2 Grades (3.5%) : {severe_drop_pct*100:.1f}% ({severe_drop_pct * total_entries:,.0f} entries)")
    print(f"  Private vs State A/A* Gain : +4.7 pp / +2.0 pp = {4.7/2.0:.2f}x larger gain")
    print(f"  Low vs High SES C+ Drop    : -10.4 pp / -8.3 pp = {10.4/8.3:.2f}x larger loss (Gap widened 4.3 -> 6.4 pts)")

if __name__ == "__main__":
    run_ofqual_simulation()
```

### Expected Output
```text
=== SIMULATION 1: WORKED EXAMPLE FROM SLIDE 4 (State School, n = 20, 5% A*) ===
  Pupil Rank k= 1/20 (k/n =   5.0%) | Teacher CAG: A* | Awarded: A* | UNCHANGED
  Pupil Rank k= 2/20 (k/n =  10.0%) | Teacher CAG: A* | Awarded: A  | DOWNGRADED (A* -> A)
  Pupil Rank k= 3/20 (k/n =  15.0%) | Teacher CAG: A  | Awarded: A  | UNCHANGED
  Pupil Rank k= 4/20 (k/n =  20.0%) | Teacher CAG: A  | Awarded: A  | UNCHANGED
  Pupil Rank k= 5/20 (k/n =  25.0%) | Teacher CAG: A  | Awarded: B  | DOWNGRADED (A -> B)

=== SIMULATION 2: COUNTERFACTUAL & INDIVIDUAL FAIRNESS TEST (Rank k = 2, CAG = A*) ===
  Pupil A (State Comprehensive, n=20, Rank #2, CAG=A*) -> Awarded: A
  Pupil B (Private School Small Class, n=4, Rank #2, CAG=A*) -> Awarded: A*
  Verdict: VIOLATES Counterfactual Fairness (Kusner et al.) & Individual Fairness (Dwork et al.)!

=== SIMULATION 3: NATIONAL AUDIT METRICS (SLIDES 2, 5, 10 & 13) ===
  Total Downgraded Share     : 39.1% (280,846 entries)
  Dropped >= 2 Grades (3.5%) : 3.5% (25,140 entries)
  Private vs State A/A* Gain : +4.7 pp / +2.0 pp = 2.35x larger gain
  Low vs High SES C+ Drop    : -10.4 pp / -8.3 pp = 1.25x larger loss (Gap widened 4.3 -> 6.4 pts)
```

---

## 9. 📝 Exam Revision Cheat Sheet (විභාග පුනරීක්ෂණ කෙටි සටහන)

| Topic | Key Numbers / Facts (මතක තබාගත යුතු කරුණු) |
| :--- | :--- |
| **Scale** | $35.6\% + 3.3\% + 0.2\% = 39.1\%$ downgraded; $0.391 \times 718,276 \approx 280,800$ entries; 13 Aug results → 17 Aug U-turn (4 days); 25 Aug Chief Regulator resigns. |
| **Ofqual's Choice** | Option B — **Historical Standardisation** (2017–19 school results); national consistency > individual accuracy. |
| **Equation 1** | $P_s(g) = H_s(g) + [Q_{s,2020}(g) - Q_{s,\text{hist}}(g)]$ |
| **Equation 2** | $\text{Grade}(k) = \text{best } g$ where $\sum_{h \le g} P_s(h) \ge k/n$ → **rank, not work, decides the grade**. |
| **Cohort Rule** | $n<5$ → CAG; $5$–$15$ → blend; $n>15$ → model. Small (private) classes kept teacher grades. |
| **Worked Example** | $n=20$, 5% A* → 1 A* place; rank #2: $2/20 = 10\% > 5\%$ → **A** (not A*). |
| **Injustice Maths** | Private $+4.7$ pp vs Comprehensive $+2.0$ pp = $2.35\times$; Low SES $-10.4$ vs High SES $-8.3$ = $1.25\times$; gap $4.3 \to 6.4$ pts. |
| **4 Bias Types (Suresh & Guttag)** | Historical · Aggregation · Measurement · Feedback Loop. |
| **4 Fairness Tests** | Demographic Parity ✕ · Equalised Odds ? (no true $Y$) · Counterfactual Fairness ✕ · Individual Fairness ✕. |
| **3 Ethical Theories** | Consequentialism ✕ (individual harm uncounted) · Kant ✕ (students as means; not universalisable) · Virtue ✕ (prudence, honesty, justice absent). |
| **Accountability (Bovens)** | Information ✕ · Debate ✕ · Consequences ✕ → blame passed to the "Mutant Algorithm". |
| **GDPR Art. 22** | Teacher ranks sent weeks earlier ≠ meaningful human review of the final individual result. |
| **4 Defences Rebutted** | Inflation · "96% within one grade" (3.5% ≈ 25,100 dropped ≥2) · "No school-type rule" · "Human involvement". |
| **EU AI Act** | Annex III point 3 → **High-Risk**; Art. 9, 10, 13, 14, 26, 49; fines €15m / 3%. |
| **3 Lessons** | Assign accountability before deployment · Explainability as precondition · Risk-based law as infrastructure. |

---

## 10. 📚 Complete IEEE Reference List (Slide 19 — All 26 Citations)

1. **[1]** Schools Week and TES, "A-level results 2020: data analysis and timelines," Aug. 13–20, 2020.
2. **[2]** Department for Education, "Education Hub statement on 2020 results," Aug. 14, 2020; Ofqual and DfE, U-turn statements, Aug. 17, 2020.
3. **[3]** Ofqual, "Awarding GCSE, AS & A levels in summer 2020: interim report," Ofqual, Coventry, U.K., Aug. 2020.
4. **[4]** PA Media, A-level results 2020 coverage and analysis, Aug. 2020.
5. **[5]** Scottish Qualifications Authority, 2020 results announcements, Aug. 2020.
6. **[6]** J. Bentham, *An Introduction to the Principles of Morals and Legislation*. London, U.K.: T. Payne and Son, 1789.
7. **[7]** J. S. Mill, *Utilitarianism*. London, U.K.: Parker, Son and Bourn, 1863.
8. **[8]** I. Kant, *Groundwork of the Metaphysics of Morals*, M. Gregor, Trans. Cambridge, U.K.: Cambridge Univ. Press, 1998 (orig. 1785).
9. **[9]** Aristotle, *The Nicomachean Ethics*, W. D. Ross, Trans. Oxford, U.K.: Oxford Univ. Press, 2009.
10. **[10]** H. Suresh and J. Guttag, "A framework for understanding sources of harm throughout the machine learning life cycle," in *Proc. EAAMO '21*, ACM, 2021.
11. **[11]** C. Dwork, M. Hardt, T. Pitassi, O. Reingold, and R. Zemel, "Fairness through awareness," in *Proc. 3rd Innov. Theor. Comput. Sci. Conf.*, 2012, pp. 214–226.
12. **[12]** M. Hardt, E. Price, and N. Srebro, "Equality of opportunity in supervised learning," in *Adv. Neural Inf. Process. Syst. 29*, 2016, pp. 3315–3323.
13. **[13]** M. J. Kusner, J. Loftus, C. Russell, and R. Silva, "Counterfactual fairness," in *Adv. Neural Inf. Process. Syst. 30*, 2017, pp. 4066–4076.
14. **[14]** S. Barocas, M. Hardt, and A. Narayanan, *Fairness and Machine Learning*. fairmlbook.org, 2019.
15. **[15]** M. Bovens, "Analysing and assessing accountability: A conceptual framework," *Eur. Law J.*, vol. 13, no. 4, pp. 447–468, 2007.
16. **[16]** F. Pasquale, *The Black Box Society*. Cambridge, MA, USA: Harvard Univ. Press, 2015.
17. **[17]** BBC News, "Boris Johnson blames 'mutant algorithm' for exams fiasco," Aug. 26, 2020.
18. **[18]** Ofqual, *Appeals guidance for summer 2020 results*, Coventry, U.K., Aug. 2020.
19. **[19]** UK GDPR, Art. 22 (retained Regulation (EU) 2016/679), with the Data Protection Act 2018.
20. **[20]** Foxglove, *Letter before claim to Ofqual on the 2020 grading algorithm*, Aug. 2020.
21. **[21]** CDDO and CDEI, *Algorithmic Transparency Recording Standard*. London, U.K.: Cabinet Office, 2021.
22. **[22]** DSIT, *A Pro-Innovation Approach to AI Regulation*, CP 815. London, U.K.: HMSO, 2023.
23. **[23]** *Data (Use and Access) Act 2025*. London, U.K.: The Stationery Office, 2025.
24. **[24]** Regulation (EU) 2024/1689 (Artificial Intelligence Act), *Off. J. Eur. Union*, L series, Jul. 12, 2024.
25. **[25]** BCS, *Code of Conduct for BCS Members*. Swindon, U.K.: BCS, The Chartered Institute for IT, 2022.
26. **[26]** IEEE, *Ethically Aligned Design*, 1st ed. Piscataway, NJ, USA: IEEE, 2019.
