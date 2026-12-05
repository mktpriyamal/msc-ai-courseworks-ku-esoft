# Dependency Lesson 03: Individual Fairness, Counterfactual Fairness & Quantile Standardisation (Ofqual 2020 Math)

> [!NOTE]
> **🎯 Purpose of This Zero-to-Hero Dependency Guide:**
> දෙවන පාඩමෙන් අපි **Group Fairness** (කණ්ඩායම් මට්ටමේ සාමාන්‍යයන් සැසඳීම) ඉගෙන ගත්තා. නමුත් යම් ඇල්ගොරිතමයක් කණ්ඩායමක් ලෙස බැලූ විට සාමාන්‍යයෙන් සාධාරණ බව පෙනුනත්, තනි පුද්ගලයෙකුට (**Individual**) අසාධාරණයක් සිදු විය හැක! මෙම පාඩමෙන් අපි:
> 1. **Individual Fairness & Lipschitz Continuity (Dwork et al., 2012)**,
> 2. **Causal Graphs & Counterfactual Fairness (Kusner et al., 2017)**, සහ
> 3. **Ofqual 2020 A-Level Grading Algorithm** එකේ සම්පූර්ණ ගණිතමය ආකෘතිය (**Quantile Ranking & Cumulative Distribution Function - CDF Standardisation**) පියවරෙන් පියවර විසඳන ආකාරය ඉගෙන ගනිමු.

---

## 1. Individual Fairness (පුද්ගල සාධාරණත්වය — Dwork et al., 2012)

### 1.1 Core Intuition: "Treat Similar Individuals Similarly"
Aristotle ගේ කාලයේ සිටම යුක්තිය පිළිබඳ මූලික රීතියක් වන්නේ **"සමාන සුදුසුකම් ඇති පුද්ගලයින් දෙදෙනෙකුට සමාන ලෙස සැලකිය යුතුය"** යන්නයි.
2012 දී **Cynthia Dwork et al.** (*"Fairness Through Awareness"*) විසින් මෙම අදහස **Lipschitz Continuity (ලිප්ෂිට්ස් අඛණ්ඩතාව)** නමැති ගණිතමය අසමානතාවය මඟින් අර්ථ දැක්වූවා:

$$\boxed{d_Y\left(\hat{Y}(x), \hat{Y}(x')\right) \le L \cdot d_X(x, x')}$$

### 1.2 සමීකරණයේ සෑම කොටසකම තේරුම:
- **$x$ සහ $x'$:** පුද්ගලයින් දෙදෙනෙකුගේ සැබෑ කුසලතා/ලක්ෂණ දෛශික (**Task-Relevant Feature Vectors**).
- **$d_X(x, x') \ge 0$:** **Input Similarity Distance Metric (ආදාන දුර මිනුම)** — මෙම පුද්ගලයින් දෙදෙනාගේ කුසලතා අතර ඇති වෙනස. ඔවුන් දෙදෙනාගේ දක්ෂතා සමාන නම් $d_X(x, x') \approx 0$ වේ.
- **$d_Y(\hat{Y}(x), \hat{Y}(x')) \ge 0$:** **Output Prediction Distance (ප්‍රතිදාන තීරණ වෙනස)** — ඇල්ගොරිතමය මඟින් ඔවුන් දෙදෙනාට ලබා දුන් ලකුණු හෝ තීරණ අතර වෙනස.
- **$L > 0$:** **Lipschitz Constant (ලිප්ෂිට්ස් නියතය)** — ආදාන වෙනසට සාපේක්ෂව ප්‍රතිදානය වෙනස් විය හැකි උපරිම සීමාව.

> [!IMPORTANT]
> **Mathematical Proof of Why Ofqual 2020 Violated Individual Fairness (Slide 9 Capstone Proof):**
> සිසුන් දෙදෙනෙකු වන $x$ සහ $x'$ සලකන්න:
> - දෙදෙනාම තම පන්තියේ 2 වන ස්ථානයේ ($k=2$) සිටින, එකම A* ගුරු ඇගයීම (**CAG = A***) සහ එකම පෙර විභාග දක්ෂතා ඇති සිසුන් දෙදෙනෙකි. එනම් ඔවුන්ගේ කුසලතා වෙනස **$d_X(x, x') \approx 0$** වේ!
> - නමුත් සිසුවා $x$ ඉගෙන ගන්නේ කුඩා පෞද්ගලික පාසලක ($n = 4 < 5$) වන අතර, සිසුවා $x'$ ඉගෙන ගන්නේ ඓතිහාසිකව A* අඩු රජයේ පාසලක ($n = 20 > 15$) ය.
> - Ofqual ඇල්ගොරිතමය මඟින් $x$ හට **Grade A*** ලබා දෙන අතර, $x'$ හට **Grade A හෝ B** දක්වා ලකුණු කප්පාදු කරයි!
> - එවිට $d_X(x, x') = 0$ වන විට $d_Y(\hat{Y}(x), \hat{Y}(x')) > 0$ වන බැවින්:
>   $$\frac{d_Y(\hat{Y}(x), \hat{Y}(x'))}{d_X(x, x')} \to \infty \quad (\text{Violates } d_Y \le L \cdot d_X \text{ for any finite } L!)$$
> එනම්, පාසලේ ප්‍රමාණය ($n=4$ සිට $n=5$ දක්වා හෝ $n=15$ සිට $n=16$ දක්වා) වෙනස් වන සීමාවේදී ඇල්ගොරිතමය **Lipschitz Discontinuity (අසන්තතික පිම්මක්)** පෙන්වමින් **Individual Fairness** බිඳ දමයි!

![Chouldechova Impossibility Theorem, Lipschitz Fairness, and Quantile CDF](images/dep_02_fairness_impossibility_theorem.png)

---

## 2. Counterfactual Fairness (ප්‍රති-සත්‍ය සාධාරණත්වය — Kusner et al., 2017)

### 2.1 Causal Directed Acyclic Graphs (DAGs) & Structural Causal Models
සාමාන්‍ය සංඛ්‍යානමය මිනුම් (**Correlation-based metrics**) වෙනුවට **Matt Kusner et al. (2017)** විසින් **Judea Pearl** ගේ **Causal Inference (හේතු-ඵල ආකෘති)** භාවිතා කරමින් **Counterfactual Fairness** හඳුන්වා දුන්නා.

```mermaid
flowchart LR
    U["Latent Individual Ability & Effort (U)<br/>(සිසුවාගේ සැබෑ බුද්ධිය සහ කැපවීම)"] --> X["Observed Teacher CAG & Rank (X)<br/>(ගුරු ඇගයීම සහ පන්තියේ ස්ථානය)"]
    A["Protected Attribute / School Context (A)<br/>(පාසල / සමාජ ආර්ථික පසුබිම)"] --> H["Historical School Distribution H_s(g)<br/>(පාසලේ 2017–2019 ඓතිහාසික ප්‍රතිඵල)"]
    X --> Yhat["Ofqual Algorithmic Grade (Ŷ)"]
    H -->|"Direct Causal Bias Path!"| Yhat
```

### 2.2 The Counterfactual Fairness Equation
පුද්ගලයෙකුගේ සැබෑ අභ්‍යන්තර හැකියාවන් සහ පසුබිම් සාධක $U = u$ ලෙසත්, නිරීක්ෂිත ලක්ෂණ $X = x$ ලෙසත්, ආරක්ෂිත ලක්ෂණය (උදා: ජාතිය, ස්ත්‍රී/පුරුෂ භාවය, හෝ පාසල) $A = a$ ලෙසත් ගනිමු.
ඇල්ගොරිතමයක් **Counterfactually Fair** වීමට නම්, එම පුද්ගලයාම ($U=u$) වෙනත් කණ්ඩායමක හෝ වෙනත් පාසලක ($A \leftarrow a'$) සිටියේ නම් (**In a Counterfactual World**), ඔහුට ලැබෙන තීරණය වෙනස් නොවිය යුතුය:

$$\boxed{P\left(\hat{Y}_{A \leftarrow a}(U = u) = y \;\middle|\; X = x, A = a\right) = P\left(\hat{Y}_{A \leftarrow a'}(U = u) = y \;\middle|\; X = x, A = a\right)}$$

සරලව ලියුවහොත්:
$$\hat{Y}_{A \leftarrow \text{School 1}}(u) = \hat{Y}_{A \leftarrow \text{School 2}}(u)$$

- **Why "Fairness Through Unawareness" Fails Here:** ඔබ ඇල්ගොරිතමයෙන් `Race` හෝ `Gender` තීරුව ඉවත් කළත්, `Postcode`, `School_History`, හෝ `Women's_Chess_Club` වැනි **Proxy Variables (නියෝජිත විචල්‍යයන්)** හරහා $A \to \text{Proxy} \to \hat{Y}$ යන Causal Path එක ක්‍රියාත්මක වන නිසා **Counterfactual Fairness** බිඳ වැටේ!
- **Ofqual 2020 Violation:** එකම සිසුවා ($U=u$) රජයේ පාසලක ($\text{School 1}$) සිටියදී ලකුණ **B** වන අතර, ඔහුම පෞද්ගලික පාසලක ($\text{School 2}$) සිටියේ නම් ලකුණ **A*** වේ ($\hat{Y}_{A \leftarrow \text{State}} \ne \hat{Y}_{A \leftarrow \text{Private}}$).

---

## 3. Quantile Ranking & Historical Distribution Standardisation (Ofqual 2020 Equations)

දැන් අපි **Module 06 (`Lesson 6.3` — Slide 4)** හි ඇති UK Ofqual 2020 A-Level ඇල්ගොරිතමයේ ගණිතමය සමීකරණ 3 මුල සිටම විසඳන ආකාරය ඉගෙන ගනිමු.

### 3.1 The Ordered Grade Scale & Cumulative Distribution Function (CDF)
A-Level විභාගයේ ලකුණු ඉහළම ලකුණේ සිට පහළම ලකුණ දක්වා පිළිවෙලට පෙළගස්වා ඇත:
$$g \in \{\text{A}^*, \text{A}, \text{B}, \text{C}, \text{D}, \text{E}, \text{U}\}$$
මෙහි $h \le g$ යන්නෙන් අදහස් කරන්නේ **"$g$ ලකුණ හෝ ඊට වඩා ඉහළ (හොඳ) ලකුණු"** යන්නයි! (උදා: $g = \text{B}$ නම්, $\{h \le \text{B}\} = \{\text{A}^*, \text{A}, \text{B}\}$ වේ).

### 3.2 Equation 1: Target Grade Distribution for School $s$ — $P_s(g)$
පාසලක ($s$) යම් විෂයයක් සඳහා 2020 වසරේ ලබා දිය යුතු ඉලක්කගත ලකුණු ප්‍රතිශත ව්‍යාප්තිය (**Target Grade Probability Distribution**) $P_s(g)$ ගණනය කරන්නේ පහත සමීකරණයෙනි:

$$\boxed{P_s(g) = H_s(g) + \left[ Q_{s, 2020}(g) - Q_{s, \text{hist}}(g) \right]}$$

- **$H_s(g)$:** **Historical Grade Distribution (ඓතිහාසික ලකුණු ප්‍රතිශතය)** — පසුගිය වසර 3 තුළ (2017–2019) එම පාසලේ ($s$) සිසුන් $g$ ලකුණ ලබාගත් සාමාන්‍ය ප්‍රතිශතය.
- **$Q_{s, 2020}(g)$:** 2020 වසරේ සිටින සිසුන් කණ්ඩායමේ පෙර විභාග දක්ෂතා (**Prior Attainment — GCSE scores**) මත පදනම්ව ජාතික මට්ටමින් අපේක්ෂිත $g$ ලකුණු ප්‍රතිශතය.
- **$Q_{s, \text{hist}}(g)$:** 2017–2019 වසරවල එම පාසලේ සිටි සිසුන්ගේ පෙර විභාග දක්ෂතා (GCSE) මත පදනම්ව අපේක්ෂිත $g$ ලකුණු ප්‍රතිශතය.
- **$\left[ Q_{s, 2020}(g) - Q_{s, \text{hist}}(g) \right]$:** පෙර වසරවලට සාපේක්ෂව 2020 ශිෂ්‍ය කණ්ඩායමේ GCSE මට්ටමේ වෙනස සඳහා කරන සුළු ගැලපීම (**Prior Attainment Adjustment**). මෙම වෙනස ශුන්‍ය නම්, $P_s(g) = H_s(g)$ වේ!

---

### 3.3 Equation 2: Quantile Rank Mapping to Final Grade — $\text{Grade}(k)$
ගුරුවරුන් විසින් එම පාසලේ විෂයයට පෙනී සිටින මුළු සිසුන් $n$ දෙනාව දක්ෂතම සිසුවාගේ සිට ($k = 1$) අවසාන සිසුවා දක්වා ($k = n$) පෙළගස්වයි (**Teacher Rank Order $k \in \{1, 2, \dots, n\}$**).
එවිට $k$-වන සිසුවාගේ **Quantile Rank (ප්‍රමාණාත්මක ශ්‍රේණිය)** වන්නේ $\frac{k}{n}$ ය.
ඔහුට ලැබෙන අවසාන ලකුණ $\text{Grade}(k)$ තීරණය කරන්නේ පහත **Cumulative Distribution Function (CDF / සමුච්චිත ව්‍යාප්ති ශ්‍රිතය)** පරීක්ෂාවෙනි:

$$\boxed{\text{Grade}(k) = \text{best } g \text{ where } \sum_{h \le g} P_s(h) \ge \frac{k}{n}}$$

---

### 3.4 Complete Step-by-Step Worked Numerical Example ($n = 20$ Pupils)
රජයේ පාසලක ($s$) A-Level Mathematics පන්තියේ සිසුන් **$n = 20$** දෙනෙකු සිටී යැයි සිතන්න ($n > 15$ නිසා 100% ක්ම ඇල්ගොරිතමය ක්‍රියාත්මක වේ!).
එම පාසලේ ඉලක්කගත ලකුණු ව්‍යාප්තිය $P_s(g)$ සහ එහි **Cumulative Probability $\sum_{h \le g} P_s(h)$** පහත වගුවේ දැක්වේ:

| Grade ($g$) | Target Proportion $P_s(g)$ | Cumulative Sum $\text{CDF}(g) = \sum_{h \le g} P_s(h)$ | Allowed Quantile Range ($k/n$) | Pupil Ranks ($k$ out of $20$) Assigned This Grade |
| :---: | :---: | :---: | :---: | :---: |
| **A*** | $0.05 \ (5\%)$ | $0.05$ | $0 < k/n \le 0.05$ | **$k = 1$ only** ($1/20 = 0.05$) |
| **A** | $0.15 \ (15\%)$ | $0.05 + 0.15 = 0.20$ | $0.05 < k/n \le 0.20$ | **$k = 2, 3, 4$** ($2/20=0.10 \dots 4/20=0.20$) |
| **B** | $0.30 \ (30\%)$ | $0.20 + 0.30 = 0.50$ | $0.20 < k/n \le 0.50$ | **$k = 5, 6, 7, 8, 9, 10$** |
| **C** | $0.30 \ (30\%)$ | $0.50 + 0.30 = 0.80$ | $0.50 < k/n \le 0.80$ | **$k = 11 \dots 16$** |
| **D** | $0.10 \ (10\%)$ | $0.80 + 0.10 = 0.90$ | $0.80 < k/n \le 0.90$ | **$k = 17, 18$** |
| **E** | $0.05 \ (5\%)$ | $0.90 + 0.05 = 0.95$ | $0.90 < k/n \le 0.95$ | **$k = 19$** |
| **U** | $0.05 \ (5\%)$ | $0.95 + 0.05 = 1.00$ | $0.95 < k/n \le 1.00$ | **$k = 20$** |

#### Why Pupil $k = 2$ (Predicted A* by Teacher) Gets Downgraded to Grade A:
1. ගුරුවරයා විසින් පන්තියේ 1 වන සිසුවා ($k=1$) සහ 2 වන සිසුවා ($k=2$) යන දෙදෙනාටම **CAG = A*** ලබා දී ඇත.
2. **Pupil $k = 1$:** ඔහුගේ Quantile අගය $\frac{k}{n} = \frac{1}{20} = 0.05 \ (5\%)$ වේ.
   - $\text{CDF}(\text{A}^*) = 0.05 \ge 0.05$ කොන්දේසිය සත්‍ය වන නිසා, $k=1$ සිසුවාට **Grade A*** ලැබේ!
3. **Pupil $k = 2$:** ඔහුගේ Quantile අගය $\frac{k}{n} = \frac{2}{20} = 0.10 \ (10\%)$ වේ.
   - පළමුව $g = \text{A}^*$ පරීක්ෂා කරමු: $\text{CDF}(\text{A}^*) = 0.05$. නමුත් $0.05 < 0.10$ වේ! (එනම් පාසලේ ඓතිහාසික A* කෝටාව $5\%$ ක් පමණක් නිසා දෙවන සිසුවාට A* දිය නොහැක!).
   - ඊළඟට $g = \text{A}$ පරීක්ෂා කරමු: $\text{CDF}(\text{A}) = P_s(\text{A}^*) + P_s(\text{A}) = 0.05 + 0.15 = 0.20$.
   - $0.20 \ge 0.10$ කොන්දේසිය සත්‍ය වන පළමු ලකුණ **A** බැවින්, $k=2$ සිසුවාව **A* සිට A දක්වා Downgrade කරනු ලැබේ!**

---

### 3.5 Equation 3: The Cohort-Size Switching Rule (ඇයි පෞද්ගලික පාසල්වලට වාසි වුණේ?)
කුඩා පන්තිවල සංඛ්‍යානමය නියැදිය ප්‍රමාණවත් නොවන බව පවසමින් Ofqual ආයතනය පහත නීතිය (**Cohort-Size Rule**) පැනවීය:

$$\text{Final Grade Mode} = \begin{cases} \text{100% Teacher CAG (No Algorithmic Downgrade!)} & \text{if } n < 5 \\ \text{Weighted Blend of CAG and Statistical Model} & \text{if } 5 \le n \le 15 \\ \text{100% Pure Statistical Model } P_s(g) & \text{if } n > 15 \end{cases}$$

- **Structural Socio-Economic Bias:** ධනවත් පෞද්ගලික පාසල්වල (**Private Independent Schools**) Classics, Latin, Music, Further Maths වැනි විෂයයන්හි පන්ති බොහෝ විට ඉතා කුඩා ($n < 5$ හෝ $5 \le n \le 15$) වූ නිසා ඔවුන්ට ගුරුවරුන් දුන් ඉහළ ලකුණු (**CAGs**) කිසිදු කප්පාදුවකින් තොරව ලැබුණි!
- නමුත් රජයේ පාසල් සහ Sixth-Form Colleges වල පන්ති විශාල ($n > 15$) වූ නිසා ඔවුන්ගේ සිසුන් සම්පූර්ණයෙන්ම ඓතිහාසික කෝටා යන්ත්‍රයට හසු වී ලකුණු කප්පාදු විය!

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
ඔබ Ofqual 2020 ඇල්ගොරිතමය පරීක්ෂා කරන Data Scientist කෙනෙකි. සිසුන් $n = 25$ ක් සිටින රජයේ පාසලක (`State_School_A`) පසුගිය වසර 3 ක ඓතිහාසික ලකුණු ව්‍යාප්තිය $H_s(g)$ සහ Prior Attainment ගැලපීම $\Delta Q_s(g) = Q_{s,2020}(g) - Q_{s,\text{hist}}(g)$ පහත දී ඇත:
- Grades: `["A*", "A", "B", "C", "D", "E", "U"]`
- $H_s(g) = [0.04, 0.12, 0.24, 0.32, 0.16, 0.08, 0.04]$
- $\Delta Q_s(g) = [0.00, 0.04, 0.00, -0.04, 0.00, 0.00, 0.00]$

මෙම පන්තියේ මුල් සිසුන් 6 දෙනාටම ($k = 1, 2, 3, 4, 5, 6$) ගුරුවරයා විසින් ලබා දුන් **Teacher CAG** ලකුණු පිළිවෙලින්: `["A*", "A*", "A*", "A", "A", "A"]` වේ.

### Step-by-Step Tasks
1. Equation 1 භාවිතා කර $P_s(g) = H_s(g) + \Delta Q_s(g)$ සහ එහි සමුච්චිත ව්‍යාප්තිය (**CDF**) ගණනය කරන්න.
2. Equation 2 ($\sum_{h \le g} P_s(h) \ge k/n$) ක්‍රියාත්මක කරන Python ශ්‍රිතයක් ලියා $k = 1 \dots 6$ සිසුන්ට ලැබෙන Algorithmic Grade එක සොයන්න.
3. ගුරුවරයාගේ ලකුණට (CAG) සාපේක්ෂව සිසුන් කී දෙනෙකුගේ ලකුණු Downgrade වී ඇත්දැයි පෙන්වන්න.

### Starter Code
```python
grades = ["A*", "A", "B", "C", "D", "E", "U"]
H_s = [0.04, 0.12, 0.24, 0.32, 0.16, 0.08, 0.04]
delta_Q = [0.00, 0.04, 0.00, -0.04, 0.00, 0.00, 0.00]
n = 25
teacher_cags = {1: "A*", 2: "A*", 3: "A*", 4: "A", 5: "A", 6: "A"}

# TODO: Compute P_s(g), cumulative sum CDF, and assign grades for k = 1..6
```

### Reference Solution & Expected Output
```python
import numpy as np

grades = ["A*", "A", "B", "C", "D", "E", "U"]
H_s = np.array([0.04, 0.12, 0.24, 0.32, 0.16, 0.08, 0.04])
delta_Q = np.array([0.00, 0.04, 0.00, -0.04, 0.00, 0.00, 0.00])
n = 25
teacher_cags = {1: "A*", 2: "A*", 3: "A*", 4: "A", 5: "A", 6: "A"}

P_s = H_s + delta_Q
cdf = np.cumsum(P_s)

print("Grade | P_s(g) | CDF")
for g, p, c in zip(grades, P_s, cdf):
    print(f"  {g:2s}  |  {p:.2f}  | {c:.2f}")

print("\nPupil Rank (k) | Quantile (k/n) | Teacher CAG | Algorithmic Grade | Status")
for k, cag in teacher_cags.items():
    q = k / n
    # Find first grade where cdf >= q (using 1e-9 tolerance for floating point)
    idx = np.where(cdf + 1e-9 >= q)[0][0]
    algo_grade = grades[idx]
    status = "UNCHANGED" if algo_grade == cag else f"DOWNGRADED ({cag} -> {algo_grade})"
    print(f"     k={k}       |      {q:.2f}      |     {cag:2s}      |        {algo_grade:2s}         | {status}")
```

**Expected Output:**
```text
Grade | P_s(g) | CDF
  A*  |  0.04  | 0.04
  A   |  0.16  | 0.20
  B   |  0.24  | 0.44
  C   |  0.28  | 0.72
  D   |  0.16  | 0.88
  E   |  0.08  | 0.96
  U   |  0.04  | 1.00

Pupil Rank (k) | Quantile (k/n) | Teacher CAG | Algorithmic Grade | Status
     k=1       |      0.04      |     A*      |        A*         | UNCHANGED
     k=2       |      0.08      |     A*      |        A          | DOWNGRADED (A* -> A)
     k=3       |      0.12      |     A*      |        A          | DOWNGRADED (A* -> A)
     k=4       |      0.16      |     A       |        A          | UNCHANGED
     k=5       |      0.20      |     A       |        A          | UNCHANGED
     k=6       |      0.24      |     A       |        B          | DOWNGRADED (A -> B)
```
- **Analysis:** පන්තියේ 2 වන සහ 3 වන ස්ථානවල සිටි දක්ෂ සිසුන් දෙදෙනාම ($k=2, 3$) A* සිට A දක්වාත්, 6 වන සිසුවා ($k=6$) A සිට B දක්වාත් කප්පාදු වී ඇත! නමුත් මෙම සිසුන් 6 දෙනාම සිසුන් 4 දෙනෙකුගේ කුඩා පෞද්ගලික පාසල් පන්තියක ($n < 5$) සිටියේ නම්, කිසිවෙකුගේ ලකුණක් කප්පාදු නොවේ!

---

## 📝 Exam Revision Cheat Sheet

| Mathematical Concept | Formula | Key Takeaway for Exams |
| :--- | :--- | :--- |
| **Individual Fairness (Dwork et al., 2012)** | $d_Y(\hat{Y}(x), \hat{Y}(x')) \le L \cdot d_X(x, x')$ | **Lipschitz Continuity:** Similar individuals ($d_X \approx 0$) must receive similar predictions. Violated by Ofqual's school-history & cohort-size jumps. |
| **Counterfactual Fairness (Kusner et al., 2017)** | $\hat{Y}_{A \leftarrow a}(U=u) = \hat{Y}_{A \leftarrow a'}(U=u)$ | A decision is fair if it would be identical in a counterfactual world where the individual belonged to a different demographic group or school. |
| **Ofqual Target Distribution** | $P_s(g) = H_s(g) + [Q_{s,2020}(g) - Q_{s,\text{hist}}(g)]$ | Anchors 2020 grades to the school's 2017–2019 historical ceiling $H_s(g)$. |
| **Ofqual Quantile Assignment** | $\text{Grade}(k) = \text{best } g \text{ s.t. } \sum_{h \le g} P_s(h) \ge \frac{k}{n}$ | Maps teacher rank $k$ to the cumulative distribution step function; downgrades outlier high-achievers in historically low-scoring schools. |
| **Ofqual Cohort Switching Rule** | $n < 5 \implies \text{CAG}; \; n > 15 \implies \text{Algorithm}$ | Created a $2.35\times$ top-grade advantage for small private-school cohorts over large state comprehensives. |

---

## 🔗 Bidirectional Links to Course Modules

- **Previous Lessons in This Series:**
  - [01_Conditional_Probability_and_Confusion_Matrices_in_AI.md](01_Conditional_Probability_and_Confusion_Matrices_in_AI.md)
  - [02_Group_Fairness_Metrics_and_Impossibility_Theorem.md](02_Group_Fairness_Metrics_and_Impossibility_Theorem.md)
- **Next Dependency Series:** [Dep_03: Explainable AI (LIME, SHAP & Counterfactuals)](../Dep_03_Explainable_AI_LIME_SHAP_and_Counterfactuals/01_White_Box_Interpretability_vs_Black_Box_Opacity.md)
- **Connected Core Module Lessons:**
  - [Lesson 2.1: Sources of Algorithmic Bias & Fairness Metrics](../../Module_02_Bias_and_Fairness_in_AI/Lesson_2.1_Sources_of_Algorithmic_Bias_and_Fairness_Metrics.md)
  - [Lesson 6.3: Capstone Case Study — The Exam Nobody Took (Ofqual 2020)](../../Module_06_Sectoral_International_Regulation_and_Ofqual_Case_Study/Lesson_6.3_Capstone_Case_Study_The_Exam_Nobody_Took_Ofqual_2020.md)
