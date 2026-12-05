# Dependency Lesson 01: Conditional Probability & Confusion Matrices in AI

> [!NOTE]
> **🎯 Purpose of This Zero-to-Hero Dependency Guide:**
> **Algorithmic Bias & Fairness (Module 02)** සහ **Ofqual 2020 Capstone Case Study (Module 06)** වලදී අපි නිතරම $P(\hat{Y}=1 \mid Y=0, A=a)$, **False Positive Rate (FPR)**, **True Positive Rate (TPR)**, සහ **Positive Predictive Value (PPV / Calibration)** වැනි සමීකරණ භාවිතා කරනවා. ඔබට **Probability (සම්භාවිතාව)** හෝ **Confusion Matrix (ව්‍යාකූලත්ව න්‍යාසය)** පිළිබඳ මූලික දැනුමක් නොමැති නම්, මෙම පාඩමෙන් අපි මුල සිටම අතින් ගණනය කරන උදාහරණ (**Step-by-Step Hand Calculations**) සහ Python කේත ආධාරයෙන් ඒ සියල්ල ඉතාම සරලව ඉගෙන ගනිමු.

---

## 1. මූලික සංකේත: $X, A, Y,$ සහ $\hat{Y}$ යනු මොනවාද?

Fairness in Machine Learning සමීකරණ කියවීමට පෙර එහි භාවිතා වන ප්‍රධාන සංකේත 4 හඳුනා ගනිමු:

| Symbol (සංකේතය) | English Term (Sinhala Meaning) | Concrete Example (COMPAS Bail Risk AI) | Concrete Example (Loan Approval AI) |
| :---: | :--- | :--- | :--- |
| **$X$** | **Input Features (ආදාන ලක්ෂණ)** | වයස, පෙර වැරදි ගණන (**Prior convictions**). | මාසික ආදායම, Credit Score, රැකියා කාලය. |
| **$A$** | **Protected / Sensitive Attribute (ආරක්ෂිත ලක්ෂණය)** | ජාතිය (**Race**: $A=0$ White, $A=1$ Black) හෝ Gender. | ස්ත්‍රී/පුරුෂ භාවය හෝ සමාජ පන්තිය (**SES**). |
| **$Y \in \{0, 1\}$** | **Ground Truth / Actual Outcome (සැබෑ ප්‍රතිඵලය)** | $Y=1$: වසර 2 ක් තුළ නැවත වරදක් කළා.<br/>$Y=0$: නැවත වරදක් කළේ නැත. | $Y=1$: ණය නිසි ලෙස ගෙව්වා.<br/>$Y=0$: ණය පැහැර හැරියා (**Default**). |
| **$\hat{Y} \in \{0, 1\}$** | **Algorithmic Prediction (ඇල්ගොරිතමයේ පුරෝකථනය)** | $\hat{Y}=1$: High Risk ලෙස නම් කිරීම.<br/>$\hat{Y}=0$: Low Risk ලෙස නම් කිරීම. | $\hat{Y}=1$: ණය අනුමත කිරීම.<br/>$\hat{Y}=0$: ණය ප්‍රතික්ෂේප කිරීම. |

---

## 2. Probability (සම්භාවිතාව), Base Rate, සහ Conditional Probability

### 2.1 Marginal Probability & Base Rate / Prevalence (මූලික අනුපාතය)
මුළු ජනගහනයෙන් ($N$) කොපමණ ප්‍රතිශතයකට සැබෑවටම $Y=1$ ලක්ෂණය තිබේද යන්න **Base Rate / Prevalence (මූලික අනුපාතය)** ලෙස හැඳින්වේ:

$$p = P(Y = 1) = \frac{\text{Number of Actual Positives }(Y=1)}{\text{Total Population }(N)}$$

උදාහරණයක් ලෙස, අධිකරණයකට ඉදිරිපත් කළ සැකකරුවන් $N = 1,000$ ක් අතරින් සැබෑවටම නැවත වරදක් කළ පිරිස ($Y=1$) $400$ ක් නම්, එම ජනගහනයේ **Base Rate** එක:
$$p = P(Y = 1) = \frac{400}{1000} = 0.40 \quad (40\%)$$

### 2.2 Conditional Probability (කොන්දේසි සහිත සම්භාවිතාව) — $P(\text{Event} \mid \text{Condition})$
Fairness සමීකරණවල ඇති සිරස් ඉර **`|`** කියවන්නේ **"Given that" (යන කොන්දේසිය යටතේ / දී ඇති විට)** ලෙසයි!

$$P(E \mid C) = \frac{P(E \text{ and } C)}{P(C)} = \frac{\text{Count of people where BOTH } E \text{ and } C \text{ are true}}{\text{Total count of people where CONDITION } C \text{ is true}}$$

> [!IMPORTANT]
> **The Golden Rule of Reading `|` (සිරස් ඉර කියවීමේ රන් රීතිය):**
> සිරස් ඉරට **දකුණු පසින් (Right side of `|`)** ඇති කොන්දේසිය සෑම විටම ඔබගේ භාගයේ **හරය (Denominator / Bottom Number)** බවට පත් වේ!
> - $P(\hat{Y}=1 \mid Y=0)$ යන්නෙහි තේරුම: *"අපි බලන්නේ **සැබෑවටම නිර්දෝෂී ($Y=0$) පුද්ගලයින් දෙස පමණයි** (Denominator = Total $Y=0$). ඔවුන් අතරින් කී දෙනෙකුව AI එක විසින් වැරදිකරුවන් ($\hat{Y}=1$) ලෙස නම් කළාද?"*
> - $P(Y=1 \mid \hat{Y}=1)$ යන්නෙහි තේරුම: *"අපි බලන්නේ **AI එක විසින් High Risk ($\hat{Y}=1$) ලෙස නම් කළ පුද්ගලයින් දෙස පමණයි** (Denominator = Total $\hat{Y}=1$). ඔවුන් අතරින් කී දෙනෙක් සැබෑවටම වැරදිකරුවන් ($Y=1$) වුණාද?"*

---

## 3. The 2x2 Confusion Matrix (ව්‍යාකූලත්ව න්‍යාසය)

Binary Classifier එකක ($\hat{Y} \in \{0, 1\}$) පුරෝකථනයන් සැබෑ ප්‍රතිඵලය ($Y \in \{0, 1\}$) සමඟ සැසඳූ විට ප්‍රතිඵල වර්ග 4 ක් ලැබේ:

![Confusion Matrix and Derived Conditional Rates](images/dep_02_confusion_matrix_and_rates.png)

```mermaid
flowchart TD
    Pop["Total Defendants Evaluated (N = 1,000)"] --> ActPos["Actual Positive: Re-offended (Y = 1)<br/>Total = 400 (Base Rate p = 40%)"]
    Pop --> ActNeg["Actual Negative: Did NOT Re-offend (Y = 0)<br/>Total = 600 (1 - p = 60%)"]

    ActPos --> TP["True Positive (TP = 280)<br/>Predicted Ŷ = 1 | Actual Y = 1<br/>TPR = 280 / 400 = 70%"]
    ActPos --> FN["False Negative (FN = 120)<br/>Predicted Ŷ = 0 | Actual Y = 1 (Type II Error)<br/>FNR = 120 / 400 = 30%"]

    ActNeg --> FP["False Positive (FP = 180)<br/>Predicted Ŷ = 1 | Actual Y = 0 (Type I Error!)<br/>FPR = 180 / 600 = 30%"]
    ActNeg --> TN["True Negative (TN = 420)<br/>Predicted Ŷ = 0 | Actual Y = 0<br/>TNR = 420 / 600 = 70%"]
```

### 3.1 කොටු 4 හි අර්ථය (The Four Quadrants)
1. **True Positive — TP (සත්‍ය ධනාත්මක):** සැබෑවටම $Y=1$ වූ සහ AI එක මඟින්ද නිවැරදිව $\hat{Y}=1$ ලෙස හඳුනාගත් ගණන ($TP = 280$).
2. **False Positive — FP / Type I Error (ව්‍යාජ ධනාත්මක / අසත්‍ය අනතුරු ඇඟවීම):** සැබෑවටම නිර්දෝෂී ($Y=0$) වුවත්, AI එක මඟින් වැරදි ලෙස High Risk ($\hat{Y}=1$) ලෙස ලේබල් කළ ගණන ($FP = 180$).
   - *Ethical Impact:* නිර්දෝෂී පුද්ගලයෙකුට ඇප ලබා නොදී සිරගත කිරීම (COMPAS) හෝ නිර්දෝෂී පුරවැසියෙකුව Facial Recognition වරදකින් අත්අඩංගුවට ගැනීම (Robert Williams).
3. **False Negative — FN / Type II Error (ව්‍යාජ සෘණාත්මක / මඟහැරී යාම):** සැබෑවටම $Y=1$ වුවත්, AI එක මඟින් වැරදි ලෙස $\hat{Y}=0$ ලෙස ලේබල් කළ ගණන ($FN = 120$).
   - *Ethical Impact:* දරුණු පිළිකා රෝගියෙකුට "ඔබට රෝගයක් නැත" යැයි කියා ප්‍රතිකාර අහිමි කිරීම (Obermeyer et al., 2019 Healthcare AI).
4. **True Negative — TN (සත්‍ය සෘණාත්මක):** සැබෑවටම $Y=0$ වූ සහ AI එක මඟින්ද නිවැරදිව $\hat{Y}=0$ ලෙස හඳුනාගත් ගණන ($TN = 420$).

---

## 4. Confusion Matrix එකෙන් ගොඩනගන ප්‍රධාන අනුපාත 5 (Step-by-Step)

ඉහත $N = 1,000$ උදාහරණය ($TP=280, FP=180, FN=120, TN=420$) භාවිතා කර සෑම අනුපාතයක්ම අතින් ගණනය කරමු:

| Metric Name (English + Sinhala) | Conditional Probability Formula | Confusion Matrix Formula | Hand Calculation ($N=1,000$) | Intuitive Meaning in AI Ethics |
| :--- | :---: | :---: | :---: | :--- |
| **1. True Positive Rate (TPR) / Recall / Sensitivity (සත්‍ය ධනාත්මක අනුපාතය)** | $P(\hat{Y}=1 \mid Y=1)$ | $\frac{\text{TP}}{\text{TP} + \text{FN}}$ | $\frac{280}{280 + 120} = \frac{280}{400} = \mathbf{0.70} \ (70\%)$ | සැබෑවටම සුදුසුකම් ලත් (හෝ අවදානම්) පිරිසගෙන් කොපමණ ප්‍රතිශතයක් AI එක නිවැරදිව හඳුනා ගත්තාද? (**Equal Opportunity** සඳහා භාවිතා වේ). |
| **2. False Negative Rate (FNR) / Miss Rate (ව්‍යාජ සෘණාත්මක අනුපාතය)** | $P(\hat{Y}=0 \mid Y=1)$ | $\frac{\text{FN}}{\text{TP} + \text{FN}} = 1 - \text{TPR}$ | $\frac{120}{400} = \mathbf{0.30} \ (30\%)$ | සැබෑ $Y=1$ පිරිසගෙන් කොපමණ ප්‍රතිශතයක් AI එකට මඟහැරී ගියාද? |
| **3. False Positive Rate (FPR) / False Alarm Rate (ව්‍යාජ ධනාත්මක අනුපාතය)** | $P(\hat{Y}=1 \mid Y=0)$ | $\frac{\text{FP}}{\text{FP} + \text{TN}}$ | $\frac{180}{180 + 420} = \frac{180}{600} = \mathbf{0.30} \ (30\%)$ | **සැබෑවටම නිර්දෝෂී ($Y=0$) පිරිසගෙන්** කොපමණ ප්‍රතිශතයක් AI එක විසින් අසාධාරණ ලෙස වැරදිකරුවන් කළාද? (**ProPublica COMPAS critique**). |
| **4. True Negative Rate (TNR) / Specificity (සත්‍ය සෘණාත්මක අනුපාතය)** | $P(\hat{Y}=0 \mid Y=0)$ | $\frac{\text{TN}}{\text{FP} + \text{TN}} = 1 - \text{FPR}$ | $\frac{420}{600} = \mathbf{0.70} \ (70\%)$ | සැබෑ නිර්දෝෂී පිරිසගෙන් කොපමණ ප්‍රතිශතයක් නිවැරදිව නිදහස් කළාද? |
| **5. Positive Predictive Value (PPV) / Precision (ධනාත්මක පුරෝකථන අගය)** | $P(Y=1 \mid \hat{Y}=1)$ | $\frac{\text{TP}}{\text{TP} + \text{FP}}$ | $\frac{280}{280 + 180} = \frac{280}{460} \approx \mathbf{0.609} \ (60.9\%)$ | **AI එක High Risk ($\hat{Y}=1$) යැයි නම් කළ පිරිස අතරින්** සැබෑවටම කී දෙනෙක් වැරදිකරුවන් වුණාද? (**Northpointe COMPAS defence**). |

> [!WARNING]
> **Never Confuse FPR with $(1 - \text{PPV})$! (විභාගයේදී බොහෝ සිසුන් වරද්දන තැනක්):**
> - **FPR** යනු $P(\hat{Y}=1 \mid Y=0) = \frac{FP}{FP + TN}$ (හරය = මුළු සැබෑ නිර්දෝෂී පිරිස).
> - **False Discovery Rate ($1 - \text{PPV}$)** යනු $P(Y=0 \mid \hat{Y}=1) = \frac{FP}{TP + FP}$ (හරය = AI එක විසින් High Risk ලෙස නම් කළ මුළු පිරිස).
> COMPAS විවාදයේදී ProPublica ආයතනය බැලුවේ **FPR** සහ **FNR** දෙස වන අතර, COMPAS නිර්මාණය කළ Northpointe සමාගම බැලුවේ **PPV (Calibration)** දෙසයි!

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
ඔබ **COMPAS Recidivism Algorithm** එක වැනි අධිකරණ ඇප තීරණ ගන්නා AI පද්ධතියක් ජන කණ්ඩායම් දෙකක් (**Group 0: White Defendants**, **Group 1: Black Defendants**) සඳහා පරීක්ෂා කරයි. සැකකරුවන් $1,000$ බැගින් වූ කණ්ඩායම් දෙකේ Confusion Matrix දත්ත පහත දැක්වේ:
- **Group 0 ($N_0 = 1,000$):** $TP = 120, FP = 140, FN = 180, TN = 560$
- **Group 1 ($N_1 = 1,000$):** $TP = 320, FP = 220, FN = 180, TN = 280$

### Step-by-Step Tasks
1. කණ්ඩායම් දෙකේම **Base Rate ($p$)**, **Overall Accuracy**, **TPR**, **FPR**, **FNR**, සහ **PPV** ගණනය කරන්න.
2. නිර්දෝෂී කළු ජාතික සැකකරුවෙකු (**Group 1, $Y=0$**) වැරදි ලෙස High Risk ලෙස නම් වීමේ සම්භාවිතාව (**FPR**), නිර්දෝෂී සුදු ජාතික සැකකරුවෙකුට (**Group 0, $Y=0$**) වඩා කී ගුණයකින් වැඩිද?

### Starter Code
```python
groups = {
    "Group_0_White": {"TP": 120, "FP": 140, "FN": 180, "TN": 560},
    "Group_1_Black": {"TP": 320, "FP": 220, "FN": 180, "TN": 280},
}

# TODO: Compute Base Rate, Accuracy, TPR, FPR, FNR, and PPV for each group
```

### Reference Solution & Expected Output
```python
groups = {
    "Group_0_White": {"TP": 120, "FP": 140, "FN": 180, "TN": 560},
    "Group_1_Black": {"TP": 320, "FP": 220, "FN": 180, "TN": 280},
}

results = {}
for name, c in groups.items():
    TP, FP, FN, TN = c["TP"], c["FP"], c["FN"], c["TN"]
    N = TP + FP + FN + TN
    p = (TP + FN) / N
    acc = (TP + TN) / N
    tpr = TP / (TP + FN)
    fpr = FP / (FP + TN)
    fnr = FN / (TP + FN)
    ppv = TP / (TP + FP)
    results[name] = {"p": p, "acc": acc, "tpr": tpr, "fpr": fpr, "fnr": fnr, "ppv": ppv}
    print(f"{name}: BaseRate={p:.1%} | Acc={acc:.1%} | TPR={tpr:.1%} | FPR={fpr:.1%} | FNR={fnr:.1%} | PPV={ppv:.1%}")

fpr_ratio = results["Group_1_Black"]["fpr"] / results["Group_0_White"]["fpr"]
print(f"\nFPR Disparity Ratio (Black vs. White innocent defendants): {fpr_ratio:.2f}x higher!")
```

**Expected Output:**
```text
Group_0_White: BaseRate=30.0% | Acc=68.0% | TPR=40.0% | FPR=20.0% | FNR=60.0% | PPV=46.2%
Group_1_Black: BaseRate=50.0% | Acc=60.0% | TPR=64.0% | FPR=44.0% | FNR=36.0% | PPV=59.3%

FPR Disparity Ratio (Black vs. White innocent defendants): 2.20x higher!
```
- **Observation:** මෙය හරියටම 2016 ProPublica COMPAS පරීක්ෂණයේදී හෙළි වූ රටාවට සමාන වේ: නිර්දෝෂී කළු ජාතිකයින්ගේ **False Positive Rate ($44.0\%$)** සුදු ජාතිකයින්ගේ **FPR ($20.0\%$)** මෙන් **2.2 ගුණයකින්** වැඩිය!

---

## 📝 Exam Revision Cheat Sheet

| Metric | Symbol / Formula | Conditioned On (Denominator) | Ethical Meaning |
| :--- | :--- | :--- | :--- |
| **Base Rate (මූලික අනුපාතය)** | $p = P(Y=1) = \frac{TP+FN}{N}$ | Entire Population ($N$) | Underlying prevalence of the positive outcome in the group. |
| **True Positive Rate (TPR)** | $P(\hat{Y}=1 \mid Y=1) = \frac{TP}{TP+FN}$ | Actual Positives ($Y=1$) | Fraction of truly qualified/high-risk people correctly flagged. |
| **False Positive Rate (FPR)** | $P(\hat{Y}=1 \mid Y=0) = \frac{FP}{FP+TN}$ | Actual Negatives ($Y=0$) | Fraction of innocent/unqualified people falsely flagged (Type I Error). |
| **False Negative Rate (FNR)** | $P(\hat{Y}=0 \mid Y=1) = \frac{FN}{TP+FN}$ | Actual Positives ($Y=1$) | Fraction of truly positive people missed by the model (Type II Error). |
| **Positive Predictive Value (PPV)** | $P(Y=1 \mid \hat{Y}=1) = \frac{TP}{TP+FP}$ | Predicted Positives ($\hat{Y}=1$) | Trustworthiness/Calibration of a positive prediction. |

---

## 🔗 Bidirectional Links to Course Modules

- **Next Lesson in This Dependency Series:** [02_Group_Fairness_Metrics_and_Impossibility_Theorem.md](02_Group_Fairness_Metrics_and_Impossibility_Theorem.md)
- **Connected Core Module Lessons:**
  - [Lesson 2.1: Sources of Algorithmic Bias & Fairness Metrics](../../Module_02_Bias_and_Fairness_in_AI/Lesson_2.1_Sources_of_Algorithmic_Bias_and_Fairness_Metrics.md)
  - [Lesson 2.2: Bias and Fairness Case Studies (COMPAS, Gender Shades, Obermeyer)](../../Module_02_Bias_and_Fairness_in_AI/Lesson_2.2_Bias_and_Fairness_Case_Studies.md)
  - [Lesson 6.3: Capstone Case Study — The Exam Nobody Took (Ofqual 2020)](../../Module_06_Sectoral_International_Regulation_and_Ofqual_Case_Study/Lesson_6.3_Capstone_Case_Study_The_Exam_Nobody_Took_Ofqual_2020.md)
