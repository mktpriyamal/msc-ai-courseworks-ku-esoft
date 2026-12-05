# Dependency Lesson 02: Group Fairness Metrics & The Impossibility Theorem

> [!NOTE]
> **🎯 Purpose of This Zero-to-Hero Dependency Guide:**
> පළමු පාඩමෙන් අපි **Confusion Matrix** සහ **TPR, FPR, FNR, PPV** ඉගෙන ගත්තා. දැන් අපි AI Ethics වල වඩාත්ම තීරණාත්මක ගණිතමය ප්‍රශ්නයට පිවිසෙමු: **"සාධාරණත්වය (Fairness)" යන්න ගණිතමය සමීකරණයකින් අර්ථ දක්වන්නේ කෙසේද?** සහ 2016–2017 දී **Alexandra Chouldechova** සහ **Jon Kleinberg et al.** විසින් ඔප්පු කළ ලෝක ප්‍රසිද්ධ **Fairness Impossibility Theorem (සාධාරණත්ව අසම්භාව්‍යතා ප්‍රමේයය)** මඟින් සියලුම සාධාරණත්ව මිනුම් එකවර තෘප්තිමත් කළ නොහැකි බව ගණිතමයව ඔප්පු කරන්නේ කෙසේද?

---

## 1. Group Fairness Metrics (කණ්ඩායම් සාධාරණත්ව මිනුම්) 4

**Group Fairness (කණ්ඩායම් සාධාරණත්වය)** මඟින් පරීක්ෂා කරන්නේ ජන කණ්ඩායම් දෙකක් (උදා: $A = 0$ සහ $A = 1$) අතර ඇල්ගොරිතමයේ සංඛ්‍යානමය හැසිරීම සමානද යන්නයි. ප්‍රධාන Group Fairness නිර්වචන 4 පහත දැක්වේ:

```mermaid
flowchart TD
    GF["Group Fairness Definitions (කණ්ඩායම් සාධාරණත්ව මිනුම්)"] --> DP["1. Demographic / Statistical Parity<br/>(ජනවිකාස සමානාත්මතාවය)<br/>P(Ŷ = 1 | A = 0) = P(Ŷ = 1 | A = 1)<br/>Independence: Ŷ ⊥ A"]
    GF --> EOpp["2. Equal Opportunity<br/>(සමාන අවස්ථා)<br/>P(Ŷ = 1 | Y = 1, A = 0) = P(Ŷ = 1 | Y = 1, A = 1)<br/>Equal TPR across groups"]
    GF --> EOdds["3. Equalised Odds (Hardt et al., 2016)<br/>(සමාන අවස්ථා අනුපාත)<br/>P(Ŷ = 1 | Y = y, A = 0) = P(Ŷ = 1 | Y = y, A = 1)<br/>Equal TPR AND Equal FPR (Separation: Ŷ ⊥ A | Y)"]
    GF --> PP["4. Predictive Parity / Calibration<br/>(පුරෝකථන සමානාත්මතාවය)<br/>P(Y = 1 | Ŷ = 1, A = 0) = P(Y = 1 | Ŷ = 1, A = 1)<br/>Equal PPV across groups (Sufficiency: Y ⊥ A | Ŷ)"]
```

---

### 1.1 Demographic Parity / Statistical Parity (ජනවිකාස සමානාත්මතාවය)
- **Mathematical Formula:**
  $$P(\hat{Y} = 1 \mid A = 0) = P(\hat{Y} = 1 \mid A = 1)$$
- **Statistical Property:** **Independence ($\hat{Y} \perp A$)** — ඇල්ගොරිතමයේ තීරණය ($\hat{Y}$) පුද්ගලයාගේ ජන කණ්ඩායමෙන් ($A$) සම්පූර්ණයෙන්ම ස්වායත්ත වේ (මෙහිදී සැබෑ $Y$ අගය සලකා බලන්නේ නැත).
- **Intuitive Meaning:** රැකියා සම්මුඛ පරීක්ෂණයකට පැමිණෙන පිරිමි අයදුම්කරුවන්ගෙන් $30\%$ ක් තෝරා ගන්නේ නම්, කාන්තා අයදුම්කරුවන්ගෙන්ද $30\%$ ක්ම තෝරා ගත යුතුය.
- **The US EEOC 80% Disparate Impact Rule (Four-Fifths Rule):**
  ප්‍රායෝගික නීතියේදී (උදා: US Equal Employment Opportunity Commission), කණ්ඩායම් දෙකේ Selection Rates හරියටම දශමයටම සමාන වීම අපේක්ෂා නොකරන අතර, අවාසිදායක කණ්ඩායමේ Selection Rate එක වරප්‍රසාද ලත් කණ්ඩායමේ Selection Rate එකෙන් **අවම වශයෙන් $80\%$ ($4/5 = 0.80$) ක්වත්** විය යුතුය:
  $$\text{Disparate Impact Ratio (DIR)} = \frac{P(\hat{Y} = 1 \mid A = \text{unprivileged})}{P(\hat{Y} = 1 \mid A = \text{privileged})} \ge 0.80$$
- **Ofqual 2020 Violation (Slide 9 Capstone Proof):**
  Ofqual 2020 ඇල්ගොරිතමය මඟින් **Low-SES** සිසුන්ගේ Grade C+ ප්‍රතිශතය **$-10.4\text{ pp}$** කින් අඩු කළ අතර **High-SES** සිසුන්ගේ අඩු කළේ **$-8.3\text{ pp}$** කින් පමණි:
  $$P(\hat{Y}\downarrow \mid A = \text{Low SES}) \ne P(\hat{Y}\downarrow \mid A = \text{High SES})$$
  එබැවින් Ofqual ඇල්ගොරිතමය **Demographic Parity** පරීක්ෂණයෙන් අසමත් විය!

---

### 1.2 Equal Opportunity (සමාන අවස්ථා — Hardt et al., 2016)
- **Mathematical Formula:**
  $$P(\hat{Y} = 1 \mid Y = 1, A = 0) = P(\hat{Y} = 1 \mid Y = 1, A = 1) \quad \Longleftrightarrow \quad \text{TPR}_{A=0} = \text{TPR}_{A=1}$$
- **Intuitive Meaning:** *"සැබෑවටම සුදුසුකම් ලත් ($Y=1$) පුද්ගලයින් අතරින්, කණ්ඩායම් දෙකේම පුද්ගලයින්ට තේරී පත්වීමට සමාන අවස්ථාවක් (**Equal True Positive Rate**) තිබිය යුතුය."*
- **Why It Improves on Demographic Parity:** කණ්ඩායම් දෙකක සැබෑ සුදුසුකම් ප්‍රතිශතය (**Base Rate**) වෙනස් වුවත්, සැබෑවටම දක්ෂ ($Y=1$) සිසුවෙකුට හෝ ණය ගෙවිය හැකි ($Y=1$) අයදුම්කරුවෙකුට තමන්ගේ ජන කණ්ඩායම නිසා දඬුවම් නොලැබෙන බව මෙයින් තහවුරු කරයි.

---

### 1.3 Equalised Odds / Error Rate Balance (සමාන අවස්ථා අනුපාත — Hardt et al., 2016)
- **Mathematical Formula:**
  $$P(\hat{Y} = 1 \mid Y = y, A = 0) = P(\hat{Y} = 1 \mid Y = y, A = 1) \quad \text{for BOTH } y \in \{0, 1\}$$
  එනම්, කණ්ඩායම් දෙකේම **True Positive Rate (TPR)** සහ **False Positive Rate (FPR)** යන දෙකම සමාන විය යුතුය:
  $$\text{TPR}_{A=0} = \text{TPR}_{A=1} \quad \text{AND} \quad \text{FPR}_{A=0} = \text{FPR}_{A=1}$$
- **Statistical Property:** **Separation ($\hat{Y} \perp A \mid Y$)** — පුද්ගලයාගේ සැබෑ තත්ත්වය ($Y$) දන්නා විට, ඇල්ගොරිතමයේ පුරෝකථනය ($\hat{Y}$) ඔහුගේ ජන කණ්ඩායමෙන් ($A$) ස්වායත්ත වේ.
- **COMPAS Connection:** **ProPublica (Angwin et al., 2016)** පෙන්වා දුන්නේ COMPAS ඇල්ගොරිතමය මඟින් නිර්දෝෂී කළු ජාතිකයින්ගේ **FPR ($44.9\%$)** නිර්දෝෂී සුදු ජාතිකයින්ගේ **FPR ($23.5\%$)** මෙන් දෙගුණයක් කර ඇති නිසා එය **Equalised Odds** බරපතල ලෙස උල්ලංඝනය කරන බවයි!
- **Ofqual 2020 Connection (Slide 9):** 2020 දී සිසුන් කිසිවෙකු සැබෑ විභාගයට පෙනී නොසිටි නිසා සැබෑ විභාග ලකුණ (**Ground Truth $Y$**) නොතිබුණි. එබැවින් Ofqual 2020 හි **Equalised Odds** ගණිතමයව පරීක්ෂා කළ නොහැකි (**Untestable**) විය!

---

### 1.4 Predictive Parity / Calibration within Groups (පුරෝකථන සමානාත්මතාවය)
- **Mathematical Formula:**
  $$P(Y = 1 \mid \hat{Y} = 1, A = 0) = P(Y = 1 \mid \hat{Y} = 1, A = 1) \quad \Longleftrightarrow \quad \text{PPV}_{A=0} = \text{PPV}_{A=1}$$
- **Statistical Property:** **Sufficiency ($Y \perp A \mid \hat{Y}$)** — ඇල්ගොරිතමයේ ලකුණ ($\hat{Y}$) දන්නා විට, සැබෑ ප්‍රතිඵලය ($Y$) ජන කණ්ඩායමෙන් ($A$) ස්වායත්ත වේ.
- **Intuitive Meaning:** *"ඇල්ගොරිතමය විසින් 'High Risk ($\hat{Y}=1$)' ලෙස ලකුණු කළ ඕනෑම පුද්ගලයෙකු සැබෑවටම වරදක් කිරීමේ සම්භාවිතාව, ඔහු කළු ජාතිකයෙකු වුවත් සුදු ජාතිකයෙකු වුවත් එක හා සමාන විය යුතුය."*
- **COMPAS Connection:** COMPAS නිර්මාණය කළ **Northpointe (Equivant)** සමාගම තම ඇල්ගොරිතමය සාධාරණ බව තර්ක කළේ මෙම **Predictive Parity** මිනුම පෙන්වමිනි (High Risk ලෙස නම් කළ සුදු ජාතිකයින්ගෙන් $\sim 59\%$ ක් සහ කළු ජාතිකයින්ගෙන් $\sim 63\%$ ක් නැවත වරදක් කර තිබුණි).

---

## 2. The Fairness Impossibility Theorem (Chouldechova, 2017 & Kleinberg et al., 2016)

COMPAS විවාදයේදී Northpointe කියනවා: *"අපේ PPV සමානයි, ඒ නිසා COMPAS සාධාරණයි!"* ProPublica කියනවා: *"නැහැ, ඔබලාගේ FPR සහ FNR අසමානයි, ඒ නිසා COMPAS අසාධාරණයි!"*
ඇයි මේ ඉංජිනේරුවන්ට **PPV (Calibration)** සහ **FPR/FNR (Equalised Odds)** යන දෙකම එකවර සමාන වන ලෙස ඇල්ගොරිතමය හදන්න බැරි වුණේ?

2017 දී **Alexandra Chouldechova** සහ **Jon Kleinberg, Sendhil Mullainathan, Manish Raghavan** යන විද්‍යාඥයින් ගණිතමය වශයෙන් ඔප්පු කළේ **එය කිසිදු මිනිසෙකුට හෝ කිසිදු AI එකකට කළ නොහැකි ගණිතමය අසම්භාව්‍යතාවයක් (Mathematical Impossibility)** බවයි!

![Chouldechova Impossibility Theorem, Lipschitz Fairness, and Quantile CDF](images/dep_02_fairness_impossibility_theorem.png)

### 2.1 Step-by-Step Algebraic Proof of Chouldechova's Identity (අනිවාර්ය විභාග සාධනය)
ඕනෑම ජන කණ්ඩායමක් සඳහා **Base Rate** එක $p = P(Y = 1)$ ලෙස ගනිමු. එවිට $P(Y = 0) = 1 - p$ වේ.
අපි දන්නවා:
- $\text{TP} = N \cdot p \cdot \text{TPR} = N \cdot p \cdot (1 - \text{FNR})$
- $\text{FP} = N \cdot (1 - p) \cdot \text{FPR}$

දැන් **PPV (Precision)** සමීකරණය ලියමු:
$$\text{PPV} = \frac{\text{TP}}{\text{TP} + \text{FP}}$$

දෙපසම උඩු යටිකුරු කර (Reciprocal) සුළු කරමු:
$$\frac{1}{\text{PPV}} = \frac{\text{TP} + \text{FP}}{\text{TP}} = 1 + \frac{\text{FP}}{\text{TP}} \implies \frac{\text{FP}}{\text{TP}} = \frac{1 - \text{PPV}}{\text{PPV}}$$

දැන් $\text{TP}$ සහ $\text{FP}$ අගයන් ආදේශ කරමු:
$$\frac{N \cdot (1 - p) \cdot \text{FPR}}{N \cdot p \cdot (1 - \text{FNR})} = \frac{1 - \text{PPV}}{\text{PPV}}$$

මෙයින් **FPR** උක්ත කළ විට **Chouldechova's Fundamental Fairness Identity** ලැබේ:

$$\boxed{\text{FPR} = \frac{p}{1 - p} \cdot \frac{1 - \text{PPV}}{\text{PPV}} \cdot (1 - \text{FNR})}$$

### 2.2 මෙම සමීකරණයෙන් Impossibility Theorem එක ඔප්පු වන ආකාරය:
දැන් ජන කණ්ඩායම් දෙකක් ($A = 0$ සහ $A = 1$) ගැන සිතන්න. ඓතිහාසික හෝ සමාජ-ආර්ථික හේතූන් මත මෙම කණ්ඩායම් දෙකේ **Base Rates එකිනෙකට වෙනස් ($p_0 \ne p_1$)** යැයි සිතන්න (උදා: COMPAS දත්තවල $p_0 \approx 0.39$ සහ $p_1 \approx 0.51$). තවද අපගේ Classifier එක $100\%$ පරිපූර්ණ නැත ($\text{PPV} < 1, \text{FNR} < 1$).

දැන් ඔබට එකවරම:
1. **Predictive Parity:** $\text{PPV}_0 = \text{PPV}_1$ (දෙපිරිසේම PPV සමාන කිරීමට) සහ
2. **Equalised Odds:** $\text{FNR}_0 = \text{FNR}_1$ සහ $\text{FPR}_0 = \text{FPR}_1$ (දෙපිරිසේම Error Rates සමාන කිරීමට) අවශ්‍ය යැයි සිතන්න!

ඉහත කොටු කළ සමීකරණය දෙස බලන්න:
- දකුණු පස ඇති $\frac{1 - \text{PPV}}{\text{PPV}} \cdot (1 - \text{FNR})$ කොටස කණ්ඩායම් දෙකටම සමාන වේ (මන්ද $\text{PPV}_0 = \text{PPV}_1$ සහ $\text{FNR}_0 = \text{FNR}_1$ නිසා).
- නමුත් එය ගුණ වන්නේ **Base Rate Odds ($\frac{p}{1 - p}$)** ගුණාකාරයෙනි!
- $p_0 \ne p_1$ නිසා අනිවාර්යයෙන්ම $\frac{p_0}{1 - p_0} \ne \frac{p_1}{1 - p_1}$ වේ!
- එබැවින් **අනිවාර්යයෙන්ම $\text{FPR}_0 \ne \text{FPR}_1$ විය යුතුමය!** (වැඩි Base Rate එකක් ඇති කණ්ඩායමට අනිවාර්යයෙන්ම ඉහළ **False Positive Rate** එකක් ලැබේ!).

> [!CAUTION]
> **Philosophical Lesson of the Impossibility Theorem:**
> *"Fairness is not a purely technical property you can simply 'optimise' away — fairness metrics are competing moral philosophies wearing mathematical clothes!"*
> Base rates අසමාන වන සෑම විටම, අපට **Predictive Parity (Calibration)** රකිනවාද නැතිනම් **Equalised Odds (නිර්දෝෂී මිනිසුන්ට වන False Positive හානිය සමාන කිරීම)** රකිනවාද යන්න පිළිබඳව **Normative Ethical & Political තීරණයක්** ගැනීමට සිදු වේ!

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
ඔබගේ AI මॉडलය කණ්ඩායම් දෙකක් සඳහාම **Predictive Parity ($\text{PPV}_0 = \text{PPV}_1 = 0.65$)** සහ **Equal Opportunity ($\text{TPR}_0 = \text{TPR}_1 = 0.70$, එනම් $\text{FNR}_0 = \text{FNR}_1 = 0.30$)** ලබා දෙන ලෙස නිර්මාණය කර ඇත. නමුත් **Group 0** හි Base Rate එක $p_0 = 0.25$ වන අතර **Group 1** හි Base Rate එක $p_1 = 0.50$ වේ.

### Step-by-Step Tasks
1. Chouldechova ගේ සමීකරණය $\text{FPR} = \frac{p}{1-p} \cdot \frac{1-\text{PPV}}{\text{PPV}} \cdot (1-\text{FNR})$ භාවිතා කර $\text{FPR}_0$ සහ $\text{FPR}_1$ ගණනය කරන්න.
2. එක් එක් කණ්ඩායමේ පුද්ගලයින් $N = 1,000$ ක් සිටී නම්, ඔවුන්ගේ සම්පූර්ණ Confusion Matrix ($TP, FP, FN, TN$) ගොඩනගන්න.
3. Selection Rates $P(\hat{Y}=1 \mid A)$ සහ **80% Disparate Impact Ratio** එක ගණනය කරන්න.

### Starter Code
```python
N = 1000
ppv = 0.65
tpr = 0.70
fnr = 1.0 - tpr
base_rates = {"Group_0": 0.25, "Group_1": 0.50}

# TODO: Compute exact FPR using Chouldechova's equation and reconstruct TP, FP, FN, TN
```

### Reference Solution & Expected Output
```python
N = 1000
ppv = 0.65
tpr = 0.70
fnr = 1.0 - tpr
base_rates = {"Group_0": 0.25, "Group_1": 0.50}

sel_rates = {}
for g, p in base_rates.items():
    fpr = (p / (1 - p)) * ((1 - ppv) / ppv) * (1 - fnr)
    TP = N * p * tpr
    FN = N * p * fnr
    FP = N * (1 - p) * fpr
    TN = N * (1 - p) * (1 - fpr)
    sel_rate = (TP + FP) / N
    sel_rates[g] = sel_rate
    print(f"{g} (p={p:.2f}): Required FPR = {fpr:.3f} ({fpr*100:.1f}%) | TP={TP:.0f}, FP={FP:.0f}, FN={FN:.0f}, TN={TN:.0f} | P(Ŷ=1)={sel_rate:.1%}")

dir_ratio = sel_rates["Group_0"] / sel_rates["Group_1"]
print(f"\nFPR_1 / FPR_0 Ratio = {(0.50/0.50) / (0.25/0.75):.2f}x higher FPR for Group_1 despite identical PPV and TPR!")
```

**Expected Output:**
```text
Group_0 (p=0.25): Required FPR = 0.126 (12.6%) | TP=175, FP=94, FN=75, TN=656 | P(Ŷ=1)=26.9%
Group_1 (p=0.50): Required FPR = 0.377 (37.7%) | TP=350, FP=188, FN=150, TN=312 | P(Ŷ=1)=53.8%

FPR_1 / FPR_0 Ratio = 3.00x higher FPR for Group_1 despite identical PPV and TPR!
```
- **Proof Verified:** කණ්ඩායම් දෙකේම PPV ($65\%$) සහ TPR ($70\%$) හරියටම සමාන වුවත්, Group 1 හි නිර්දෝෂී පුද්ගලයින්ගේ **False Positive Rate ($37.7\%$)** Group 0 හි **FPR ($12.6\%$)** මෙන් හරියටම **3 ගුණයකින්** වැඩි වේ!

---

## 📝 Exam Revision Cheat Sheet

| Fairness Metric | Mathematical Condition | Statistical Name | What It Protects |
| :--- | :--- | :--- | :--- |
| **Demographic Parity** | $P(\hat{Y}=1 \mid A=0) = P(\hat{Y}=1 \mid A=1)$ | Independence ($\hat{Y} \perp A$) | Equal representation / selection rate across groups. |
| **80% Disparate Impact Rule** | $\frac{P(\hat{Y}=1 \mid A=0)}{P(\hat{Y}=1 \mid A=1)} \ge 0.80$ | US EEOC Four-Fifths Threshold | Legal threshold for prima facie disparate impact discrimination. |
| **Equal Opportunity** | $\text{TPR}_0 = \text{TPR}_1$ | Positive Class Separation | Truly qualified individuals ($Y=1$) have equal chance of selection. |
| **Equalised Odds** | $\text{TPR}_0 = \text{TPR}_1$ AND $\text{FPR}_0 = \text{FPR}_1$ | Separation ($\hat{Y} \perp A \mid Y$) | Both qualified ($Y=1$) and innocent ($Y=0$) people experience equal error rates. |
| **Predictive Parity (Calibration)** | $\text{PPV}_0 = \text{PPV}_1$ | Sufficiency ($Y \perp A \mid \hat{Y}$) | A positive score means the same probability of truth across groups. |
| **Chouldechova Impossibility** | $\text{FPR} = \frac{p}{1-p}\frac{1-\text{PPV}}{\text{PPV}}(1-\text{FNR})$ | Impossibility Theorem (2017) | If $p_0 \ne p_1$, an imperfect classifier **cannot** satisfy both Predictive Parity and Equalised Odds. |

---

## 🔗 Bidirectional Links to Course Modules

- **Previous Lesson:** [01_Conditional_Probability_and_Confusion_Matrices_in_AI.md](01_Conditional_Probability_and_Confusion_Matrices_in_AI.md)
- **Next Lesson:** [03_Individual_Counterfactual_Fairness_and_Quantile_Standardisation.md](03_Individual_Counterfactual_Fairness_and_Quantile_Standardisation.md)
- **Connected Core Module Lessons:**
  - [Lesson 2.1: Sources of Algorithmic Bias & Fairness Metrics](../../Module_02_Bias_and_Fairness_in_AI/Lesson_2.1_Sources_of_Algorithmic_Bias_and_Fairness_Metrics.md)
  - [Lesson 2.2: Bias and Fairness Case Studies](../../Module_02_Bias_and_Fairness_in_AI/Lesson_2.2_Bias_and_Fairness_Case_Studies.md)
  - [Lesson 6.3: Capstone Case Study — The Exam Nobody Took (Ofqual 2020)](../../Module_06_Sectoral_International_Regulation_and_Ofqual_Case_Study/Lesson_6.3_Capstone_Case_Study_The_Exam_Nobody_Took_Ofqual_2020.md)
