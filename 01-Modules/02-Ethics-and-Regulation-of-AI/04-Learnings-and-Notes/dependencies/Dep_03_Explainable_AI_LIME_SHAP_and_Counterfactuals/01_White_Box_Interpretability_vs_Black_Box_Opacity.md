# Dep 03 - Lesson 01: White-Box Interpretability vs. Black-Box Opacity (විනිවිද පෙනෙන ආකෘති සහ කළු-පෙට්ටි ආකෘති අතර වෙනස)

> [!TIP]
> **🔗 Bidirectional Module Link (ආපසු ප්‍රධාන පාඩමට):**
> මෙම Zero-to-Hero Dependency පාඩම **CI7522: Ethics and Regulation of AI** පාඨමාලාවේ **Module 04** සඳහා අත්‍යවශ්‍ය මූලික පදනම සපයයි. මෙය හැදෑරීමෙන් පසු ප්‍රධාන පාඩම වෙත යාමට පහත සබැඳිය භාවිතා කරන්න:
> - [Lesson 4.1: Transparency, Explainable AI (XAI) & The Right to Explanation](../../Module_04_Accountability_Transparency_Explainability_and_Safety/Lesson_4.1_Transparency_Explainable_AI_and_Right_to_Explanation.md)
> - [02_Local_Surrogate_Models_LIME_and_Game_Theory_SHAP.md](./02_Local_Surrogate_Models_LIME_and_Game_Theory_SHAP.md)
> - [03_Counterfactual_Explanations_and_Adversarial_Gaming.md](./03_Counterfactual_Explanations_and_Adversarial_Gaming.md)

---

## 1. හැඳින්වීම: ඇයි අපිට AI තීරණ තේරුම් ගන්න ඕනේ? (Why Do We Need to Understand AI Decisions?)

ඔබ බැංකුවකට ගිහින් නිවාස ණයක් (**Mortgage Loan**) ඉල්ලුම් කරනවා කියලා හිතන්න. විනාඩි දෙකකින් බැංකුවේ AI පද්ධතිය ඔබේ ඉල්ලුම්පත ප්‍රතික්ෂේප කරනවා (**Loan Rejected**). ඔබ බැංකු නිලධාරියාගෙන් අහනවා *"ඇයි මගේ ණය ප්‍රතික්ෂේප වුණේ?"* කියලා. නිලධාරියා කියනවා නම්, *"අපේ Deep Neural Network එකේ තියෙන මිලියන 500ක් වන **Weights (බර අගයන්)** සහ **Non-linear Activation Functions (රේඛීය නොවන සක්‍රියන ශ්‍රිත)** හරහා ගණනය කළාම $0.20$ ක අගයක් ආවා, ඒ නිසා ප්‍රතික්ෂේප වුණා, ඊට වඩා දෙයක් මම දන්නේ නැහැ"* කියලා — ඔබට මොකද හිතෙන්නේ?

මෙන්න මේ ගැටලුවට තමයි අපි AI Ethics සහ AI Regulation වලදී **The Black-Box Problem (කළු-පෙට්ටි ගැටලුව)** කියලා කියන්නේ. 

සාමාන්‍ය ජීවිතයේදී Spam Email එකක් Filter කරනකොට හෝ Netflix එකේ චිත්‍රපටියක් Recommend කරනකොට AI එක ඇතුළේ වෙන දේ හරියටම තේරුම් ගන්න බැරි වුණාට ලොකු හානියක් වෙන්නේ නැහැ. නමුත් පහත දැක්වෙන **High-Stakes Decisions (ඉහළ අවදානම් සහිත තීරණ)** ගන්නා අවස්ථාවලදී AI එකක් "ඇයි" එහෙම තීරණයක් ගත්තේ කියලා පැහැදිලි කරන්න බැරි වීම බරපතල සදාචාරාත්මක සහ නීතිමය වරදක් වෙනවා:
1. **Criminal Justice (අපරාධ යුක්ති විනිශ්චය):** සැකකරුවෙකුට ඇප ලබා දෙනවාද නැද්ද යන්න තීරණය කිරීම (උදා: COMPAS Algorithm).
2. **Healthcare (සෞඛ්‍ය සේවා):** රෝගියෙකුට පිළිකාවක් ඇත්දැයි හඳුනා ගැනීම හෝ ICU ඇඳක් ලබා දීම.
3. **Finance & Banking (මූල්‍ය සහ බැංකු):** Credit Scoring සහ Loan Approvals.
4. **Public Administration & Education (රාජ්‍ය පරිපාලනය සහ අධ්‍යාපනය):** සමාජ සුබසාධන දීමනා (Dutch Childcare Benefits) හෝ විභාග ලකුණු තීරණය කිරීම (UK Ofqual 2020 Grading Algorithm).

මෙම පාඩමේදී අපි **Explainable AI (XAI)** පිළිබඳ කිසිදු මූලික දැනුමක් නැති කෙනෙකුට වුවද මුල සිට සරලව තේරුම් ගත හැකි ලෙස **Intrinsic Interpretability (සහජ අර්ථකථන හැකියාව / White-Box Models)** සහ **Post-Hoc Explainability (පසු-විශ්ලේෂණ පැහැදිලි කිරීමේ හැකියාව / Black-Box Models)** අතර වෙනස ගැඹුරින් ඉගෙන ගනිමු.

![Explainable AI Overview: Glass-Box vs Black-Box, LIME, SHAP, and Counterfactuals](images/dep_03_xai_lime_shap_counterfactuals.png)

---

## 2. මූලික අර්ථ දැක්වීම්: Interpretability vs. Explainability

බොහෝ දෙනෙක් **Interpretability** සහ **Explainability** යන වචන දෙක එකම තේරුමෙන් භාවිතා කළත්, Machine Learning සහ AI Regulation තුළ මේ දෙක අතර ඉතාම වැදගත් තාක්ෂණික වෙනසක් තියෙනවා:

```mermaid
flowchart TD
    Root["AI Model Understanding<br/>(AI ආකෘති තේරුම් ගැනීම)"] --> WB["1. Intrinsic Interpretability<br/>(සහජ අර්ථකථන හැකියාව)<br/>White-Box / Glass-Box Models"]
    Root --> BB["2. Post-Hoc Explainability<br/>(පසු-විශ්ලේෂණ පැහැදිලි කිරීම)<br/>Black-Box Models + XAI Translators"]
    
    WB --> WB1["Linear & Logistic Regression<br/>(Credit Scorecards)"]
    WB --> WB2["Shallow Decision Trees<br/>(නොගැඹුරු තීරණ ගස්)"]
    WB --> WB3["Rule Lists / GAMs<br/>(IF-THEN නීති පද්ධති)"]
    
    BB --> BB1["Deep Neural Networks (DNNs / LLMs)<br/>(බිලියන ගණනක Weights)"]
    BB --> BB2["Random Forests & XGBoost<br/>(ගස් සිය ගණනක Ensembles)"]
    BB --> BB3["Post-Hoc Translators:<br/>LIME, SHAP, Counterfactuals"]
```

### 2.1 Intrinsic Interpretability (සහජ අර්ථකථන හැකියාව — White-Box / Glass-Box Models)
යම්කිසි Machine Learning ආකෘතියක් නිර්මාණය කර ඇති ආකාරය අනුවම (**By Design**), වෙනත් කිසිදු අමතර මෙවලමක (External Tool) උදව්වක් නැතිව මිනිසෙකුට එහි ඇතුළත ගණිතමය ක්‍රියාවලිය සෘජුවම කියවා තේරුම් ගත හැකි නම්, එයට **Intrinsic Interpretability (සහජ අර්ථකථන හැකියාව)** යැයි කියනු ලැබේ. මේවා විනිවිද පෙනෙන වීදුරු පෙට්ටියක් වැනි නිසා **Glass-Box Models** හෝ **White-Box Models** ලෙස හඳුන්වනවා.

### 2.2 Post-Hoc Explainability (පසු-විශ්ලේෂණ පැහැදිලි කිරීමේ හැකියාව — Black-Box Models)
ආකෘතිය ඇතුළත සිදුවන ගණනය කිරීම් මිනිස් මොළයකට තේරුම් ගත නොහැකි තරම් සංකීර්ණ වූ විට (උදා: Deep Neural Network එකක් හෝ ගස් 1,000ක් ඇති Random Forest එකක්), එම ආකෘතිය තීරණයක් ගත් **පසුව (Post-Hoc / After the fact)**, වෙනත් දෙවැනි සරල ආකෘතියක් හෝ ගණිතමය ක්‍රමවේදයක් (LIME, SHAP වැනි "Translator" එකක්) පාවිච්චි කරලා *"බොහෝ දුරට මේ නිසා වෙන්න ඇති මේ තීරණය ගත්තේ"* කියලා ආසන්න පැහැදිලි කිරීමක් ලබා දීම **Post-Hoc Explainability (පසු-විශ්ලේෂණ පැහැදිලි කිරීමේ හැකියාව)** ලෙස හඳුන්වනවා.

---

## 3. Glass-Box (White-Box) Models ගණිතමයව වැඩ කරන හැටි

ඇයි අපි Linear Regression, Logistic Regression Scorecards, සහ Shallow Decision Trees වලට "Glass-Box" කියන්නේ? අපි උදාහරණ 3ක් බලමු.

### 3.1 Linear Regression (රේඛීය ප්‍රතිගමනය)
පුද්ගලයෙකුට ලබා දිය හැකි උපරිම ණය සීමාව (**Credit Limit** $\hat{y}$) තීරණය කිරීමට පහත **Linear Regression (රේඛීය ප්‍රතිගමනය)** සමීකරණය භාවිතා කරනවා යැයි සිතන්න:

$$\hat{y} = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \beta_3 x_3$$

මෙහි:
- $x_1 =$ වාර්ෂික ආදායම (Annual Income in £1,000s)
- $x_2 =$ වත්මන් ණය ප්‍රමාණය (Existing Debt in £1,000s)
- $x_3 =$ මීට පෙර ණය ගෙවීම් පැහැර හැර ඇති වාර ගණන (Missed Payments Count)
- **Feature Weights / Coefficients (ලක්ෂණ බර අගයන්):** $\beta_0 = 500$, $\beta_1 = +200$, $\beta_2 = -150$, $\beta_3 = -800$ යැයි සිතමු:

$$\text{Credit Limit } (\hat{y}) = 500 + 200(\text{Income}) - 150(\text{Debt}) - 800(\text{Missed Payments})$$

**මෙය 100%ක්ම Interpretable වන්නේ ඇයි?**
- $\beta_1 = +200$ දෙස බැලූ සැණින් අපට කිව හැකියි: *"අනෙක් සියලුම සාධක නියතව තිබියදී, ඔබේ වාර්ෂික ආදායම £1,000 කින් වැඩි වන සෑම විටම ඔබේ Credit Limit එක හරියටම £200 කින් වැඩි වෙනවා."*
- $\beta_3 = -800$ දෙස බැලූ සැණින් කිව හැකියි: *"ඔබ ණය වාරිකයක් පැහැර හරින සෑම වතාවකම ඔබේ Credit Limit එක හරියටම £800 කින් අඩු වෙනවා."*
- මෙහි කිසිදු සැඟවුණු රහසක් නැත!

### 3.2 Logistic Regression Credit Scorecards (ලොජිස්ටික් ප්‍රතිගමන ලකුණු පත්‍රිකා)
ණයක් අනුමත කරනවාද ($Y=1$) නැද්ද ($Y=0$) යන **Binary Classification (ද්විමය වර්ගීකරණ)** ගැටලුව සඳහා බැංකු දශක ගණනාවක් තිස්සේ භාවිතා කරන්නේ **Logistic Regression (ලොජිස්ටික් ප්‍රතිගමනය)** මත පදනම් වූ **Credit Scorecards** ය.

මෙහිදී පළමුව **Log-Odds / Logit (ලඝු-අනුපාතය)** අගය $z$ ගණනය කරයි:

$$z = \ln\left(\frac{p}{1 - p}\right) = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_d x_d$$

ඉන්පසු එය **Sigmoid Function (සිග්මොයිඩ් ශ්‍රිතය)** හරහා $0$ සහ $1$ අතර **Probability (සම්භාවිතාවක්)** බවට පත් කරයි:

$$p = P(Y = 1 \mid x) = \frac{1}{1 + e^{-z}}$$

බැංකුවක සාම්ප්‍රදායික **Transparent Credit Scorecard** එකක් පහත වගුවේ ආකාරයට ඉතාම පැහැදිලිව ලකුණු ලබා දෙයි:

| Feature (ලක්ෂණය) | Applicant Condition (ඉල්ලුම්කරුගේ තත්ත්වය) | Scorecard Points (ලැබෙන ලකුණු) |
| :--- | :--- | :---: |
| **Annual Income** | $> £50,000$ | $+40$ points |
| **Annual Income** | $£25,000 - £50,000$ | $+20$ points |
| **Annual Income** | $< £25,000$ | $+5$ points |
| **Credit History** | No Missed Payments | $+35$ points |
| **Credit History** | $1$ or more Missed Payments | $-25$ points |
| **Debt-to-Income Ratio** | $< 30\%$ | $+25$ points |
| **Debt-to-Income Ratio** | $\ge 30\%$ | $-15$ points |
| **Approval Rule (අනුමත කිරීමේ නීතිය)** | **Total Score $\ge 50$ Points $\implies$ LOAN APPROVED** | — |

ඉල්ලුම්කරුවෙකුට ලකුණු $35$ක් ලැබී ණය ප්‍රතික්ෂේප වුවහොත්, බැංකුවටත් ඉල්ලුම්කරුටත් තත්පරයකින් පෙනෙනවා ලකුණු අඩු වුණේ කොතැනින්ද සහ ලකුණු $50$ සීමාව පසු කිරීමට තව ලකුණු $15$ක් ගන්නේ කොහොමද කියලා!

### 3.3 Shallow Decision Trees & Rule Lists (නොගැඹුරු තීරණ ගස් සහ නීති ලැයිස්තු)
තට්ටු 3ක් හෝ 4ක් පමණක් ඇති (**Depth $\le 3$**) **Shallow Decision Tree (නොගැඹුරු තීරණ ගසක්)** හෝ **CORELS (Certifiably Optimal Rule Lists)** වැනි ආකෘතියක් `IF-THEN-ELSE` නීති මාලාවක් ලෙස ඕනෑම විනිසුරුවරයෙකුට හෝ වෛද්‍යවරයෙකුට කියවා තේරුම් ගත හැකිය:
- `IF (Prior Arrests > 3) AND (Age between 18–20) THEN Predict High Risk`
- `ELSE IF (Prior Failure to Appear >= 2) THEN Predict High Risk`
- `ELSE Predict Low Risk`

---

## 4. Black-Box Models කළු-පෙට්ටියක් වන්නේ ඇයි? (Why Are Black-Box Models Opaque?)

එහෙනම් ඇයි Data Scientists ලා හැමතිස්සෙම මේ සරල Glass-Box Models පාවිච්චි නොකර **Black-Box Models** වලට යන්නේ? ඊට හේතුව සැබෑ ලෝකයේ රූප (Images), හඬ (Audio), ස්වභාවික භාෂාව (Text/LLMs) සහ සංකීර්ණ දත්තවල තියෙන **Non-Linear Feature Interactions (රේඛීය නොවන ලක්ෂණ අන්තර්ක්‍රියා)** අල්ලා ගැනීමට සරල රේඛාවකට නොහැකි වීමයි.

නමුත් එම සංකීර්ණ ආකෘතිවල පහත ගැටලු පවතී:
1. **Deep Neural Networks (DNNs) & Transformers:** තට්ටු (Layers) සිය ගණනක් හරහා මිලියන හෝ බිලියන ගණනක් වූ Matrices ගුණ කරමින්, $\text{ReLU}(W_L \dots \text{ReLU}(W_1 x + b_1) \dots + b_L)$ ලෙස ගණනය කරයි. එක් තනි Weight එකකට ($w_{ij}$) මිනිස් භාෂාවෙන් කිසිදු තේරුමක් දිය නොහැක.
2. **Ensemble Models (Random Forests & Gradient Boosted Trees - XGBoost/LightGBM):** තනි Decision Tree එකක් තේරුම් ගන්න පුළුවන් වුණත්, ගස් 500ක් හෝ 1,000ක් එකතු කරලා ඒ හැම ගසකම ඡන්දයේ එකතුව ගන්නා විට, මිනිස් මොළයකට ගස් 1,000ක තීරණ මාර්ග (Paths) එකවර කියවා තේරුම් ගත නොහැක.
3. **Proprietary Secrecy (ව්‍යාපාරික රහස්‍යභාවය / Trade Secrets):** සමහරවිට Model එක ගණිතමයව සරල වුණත්, එය නිර්මාණය කළ සමාගම (උදා: COMPAS නිර්මාණය කළ Northpointe ආයතනය) එහි සූත්‍රය **Trade Secret (වෙළඳ රහසක්)** ලෙස සඟවා තබා ගන්නා නිසා එය නීතිමය වශයෙන් **Black-Box** එකක් බවට පත් වේ.

---

## 5. Accuracy vs. Interpretability Trade-off සහ Cynthia Rudin (2019) ගේ විප්ලවීය තර්කය

සාම්ප්‍රදායික Machine Learning පොත්පත්වල කියැවුණු මතයක් තමයි **The Accuracy–Interpretability Trade-off (නිරවද්‍යතාවය සහ අර්ථකථන හැකියාව අතර හුවමාරුව)** — එනම් *"Model එකක් වඩාත් නිවැරදි (Accurate) වන තරමට එය වඩාත් සංකීර්ණ (Black-Box) විය යුතුයි"* යන්නයි (ඉහත රූපයේ Panel 1 බලන්න).

නමුත් 2019 දී Duke විශ්වවිද්‍යාලයේ මහාචාර්ය **Cynthia Rudin** විසින් *Nature Machine Intelligence* සඟරාවට ලියන ලද ඉතාම ප්‍රසිද්ධ පර්යේෂණ පත්‍රිකාවෙන් (*"Stop explaining black box machine learning models for high stakes decisions and use interpretable models instead"*) මෙම මිථ්‍යාව දැඩි ලෙස අභියෝගයට ලක් කළා!

> [!IMPORTANT]
> **📌 Cynthia Rudin (2019) ගේ ප්‍රධාන තර්ක 4 (Exam High-Yield Concept):**
> 1. **Tabular Data වලදී Accuracy වෙනසක් නැති තරම්ය:** රෝහල් වාර්තා, බැංකු ණය දත්ත, සහ අධිකරණ දත්ත වැනි **Structured / Tabular Data (ව්‍යුහගත වගු දත්ත)** සඳහා හොඳින් Feature Engineering කළ විට, සරල Glass-Box Model එකක් (ලකුණු පත්‍රිකාවක් හෝ කුඩා Rule List එකක්) සහ Black-Box Deep Neural Network එකක් ලබා දෙන්නේ එකම Accuracy එකකි! (උදා: Northpointe ගේ රහසිගත COMPAS Black-Box ආකෘතියේ නිරවද්‍යතාවය සහ පේළි 3ක සරල CORELS Rule List එකක නිරවද්‍යතාවය සමාන බව Rudin ඔප්පු කළාය).
> 2. **Post-Hoc Explanations කිසිවිටෙක 100%ක් විශ්වාසවන්ත (Faithful) නැත:** Black-Box එකක් පැහැදිලි කරන්න වෙනම Post-Hoc XAI Model එකක් දැම්මොත්, ඒ පැහැදිලි කිරීම 100%ක්ම මුල් Model එකට සමාන නම් අපිට මුල් Black-Box එක ඕන වෙන්නේ නැහැ, කෙලින්ම ඒ පැහැදිලි කරන සරල Model එකම පාවිච්චි කරන්න පුළුවන්! එසේ නොවේ නම්, Post-Hoc පැහැදිලි කිරීම යම් අවස්ථාවලදී **වැරදි හේතු (Unfaithful Rationalisations)** ඉදිරිපත් කරයි.
> 3. **ද්විත්ව දෝෂ අවදානම (Troubleshooting Nightmare):** Black-Box Model එකකුයි, Post-Hoc Explanation Model එකකුයි දෙකක් පාවිච්චි කරන විට, තීරණය වැරදුණොත් වැරැද්ද තියෙන්නේ Black-Box එකේද නැත්නම් Explanation එකේද කියා සොයාගැනීම දෙගුණයකින් අපහසු වේ.
> 4. **Typo / Data Entry Errors හඳුනාගැනීමේ හැකියාව:** COMPAS නඩුවකදී **Glenn Rodriguez** නමැති සිරකරුවෙකුට අමතර වසර ගණනාවක් සිරගතව සිටීමට සිදු වූයේ ඔහුගේ පෝරමයේ නිලධාරියෙකු අතින් වූ ලිපිකරු දෝෂයක් (Typo Error) නිසා COMPAS ලකුණු වැඩි වීමෙනි. Model එක රහසිගත Black-Box එකක් වූ නිසා එම Typo එක සොයාගත නොහැකි විය! Glass-Box Scorecard එකක් තිබුණා නම් එදිනම එම වරද හඳුනාගත හැකිව තිබුණි.

---

## 6. Python කේතය මගින් Glass-Box Scorecard vs. Black-Box Neural Network සංසන්දනය

අපි දැන් Python භාවිතා කරලා බැංකු ණය අනුමත කිරීමේ දත්ත කට්ටලයක් මත **Glass-Box Logistic Regression Scorecard** එකක් සහ **Black-Box Multi-Layer Perceptron (Neural Network)** එකක් පුහුණු කරලා ඒවායේ Accuracy සහ Interpretability සංසන්දනය කර බලමු.

```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.neural_network import MLPClassifier
from sklearn.metrics import accuracy_score

# 1. Synthetic Credit Approval Dataset නිර්මාණය කිරීම
np.random.seed(42)
N = 1000
income = np.random.uniform(20, 90, N)            # වාර්ෂික ආදායම (£k)
debt_ratio = np.random.uniform(10, 65, N)        # ණය-ආදායම් අනුපාතය (%)
missed_payments = np.random.poisson(0.8, N)      # පැහැර හැරි ණය වාරික ගණන
savings = np.random.uniform(0, 40, N)            # ඉතුරුම් (£k)

X = np.column_stack([income, debt_ratio, missed_payments, savings])
feature_names = ["Income (£k)", "Debt_Ratio (%)", "Missed_Payments", "Savings (£k)"]

# Ground-truth credit rule + non-linear noise
true_logit = 0.06 * income - 0.08 * debt_ratio - 0.95 * missed_payments + 0.05 * savings - 0.2
prob = 1 / (1 + np.exp(-true_logit))
y = (prob + np.random.normal(0, 0.08, N) > 0.5).astype(int)

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42)
scaler = StandardScaler()
X_train_s = scaler.fit_transform(X_train)
X_test_s = scaler.transform(X_test)

# 2. Glass-Box Model: Logistic Regression Scorecard
glass_box = LogisticRegression()
glass_box.fit(X_train_s, y_train)
gb_acc = accuracy_score(y_test, glass_box.predict(X_test_s))

# 3. Black-Box Model: Deep Neural Network (MLP with 2 hidden layers: 64 x 32 neurons)
black_box = MLPClassifier(hidden_layer_sizes=(64, 32), max_iter=500, random_state=42)
black_box.fit(X_train_s, y_train)
bb_acc = accuracy_score(y_test, black_box.predict(X_test_s))

print(f"Glass-Box (Logistic Regression) Accuracy : {gb_acc*100:.2f}%")
print(f"Black-Box (Deep Neural Network) Accuracy : {bb_acc*100:.2f}%\n")

print("=== Glass-Box Exact Feature Weights (100% Transparent) ===")
for name, w in zip(feature_names, glass_box.coef_[0]):
    direction = "Increases Approval (+)" if w > 0 else "Decreases Approval (-)"
    print(f"  {name:18s}: Weight = {w:+.4f}  --> {direction}")

total_nn_weights = sum(w.size for w in black_box.coefs_)
print(f"\n=== Black-Box Neural Network Internal Weights ===")
print(f"  Total Uninterpretable Matrix Weights: {total_nn_weights} parameters across hidden layers!")
```

**Output විශ්ලේෂණය:**
- Glass-Box Model එකේත් Black-Box Neural Network එකේත් Accuracy අගයන් දෙකම `~89%` පමණ වේ (වෙනස $1\%$ කටත් අඩුය!).
- නමුත් Glass-Box Model එකේ parameters $4$ පමණක් ඇති නිසා `Missed_Payments` වල සෘණ බලපෑම සහ `Income` වල ධන බලපෑම ඕනෑම පුද්ගලයෙකුට කෙලින්ම පෙනේ.
- Black-Box Neural Network එක ඇතුළේ Weights `2,300+` ක් තිබුණත්, ඉන් එකකින්වත් ඉල්ලුම්කරුට සෘජු පැහැදිලි කිරීමක් ලබා දිය නොහැක!

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
ඔබ බැංකුවක **AI Ethics Auditor** කෙනෙකි. බැංකුව විසින් භාවිතා කරන **Glass-Box Credit Scorecard** එකක පහත සූත්‍රය තිබේ:

$$\text{Log-Odds } (z) = -1.5 + 0.05 \times (\text{Income in £k}) - 0.06 \times (\text{Debt Ratio \%}) - 0.80 \times (\text{Missed Payments})$$

ණය අනුමත වීමට නම් **Approval Probability** $p = \frac{1}{1 + e^{-z}} \ge 0.50$ (එනම් $z \ge 0$) විය යුතුය.
**Applicant Kavindu** ගේ දත්ත මෙසේය:
- `Income` $= £40\text{k}$
- `Debt Ratio` $= 25\%$
- `Missed Payments` $= 1$

### Step-by-Step Tasks
1. Kavindu ගේ එක් එක් ලක්ෂණයෙන් (Feature) Log-Odds අගයට ලැබෙන දායකත්වය වෙන වෙනම ගණනය කර මුළු $z$ අගය සහ Probability $p$ අගය සොයන්න.
2. Kavindu ගේ ණය අනුමත වේද නැද්ද යන්න තීරණය කර, එයට ප්‍රධානතම හේතුව (Top Negative Factor) පෙන්වා දෙන්න.
3. Kavindu ගේ `Missed Payments` ගණන වෙනස් කළ නොහැකි නම් (Past History), ඔහුගේ ණය අනුමත වීමට ($z = 0$ වීමට) ඔහු තම `Debt Ratio` එක කොපමණ ප්‍රතිශතයක් දක්වා අඩු කරගත යුතුද?

### Starter Code
```python
import numpy as np

# Kavindu's profile
income = 40.0
debt_ratio = 25.0
missed_payments = 1

# TODO: Compute log-odds z, probability p, and required debt_ratio for z >= 0
```

### Expected Output / Reference Solution
```python
import numpy as np

income = 40.0
debt_ratio = 25.0
missed_payments = 1

# Task 1: Contributions & Probability
c_intercept = -1.50
c_income = 0.05 * income              # +2.00
c_debt = -0.06 * debt_ratio           # -1.50
c_missed = -0.80 * missed_payments    # -0.80

z = c_intercept + c_income + c_debt + c_missed
p = 1 / (1 + np.exp(-z))

print(f"1. Log-Odds (z) = {z:.2f} | Approval Probability (p) = {p*100:.2f}%")
print(f"2. Decision: {'APPROVED' if z >= 0 else 'REJECTED'} (Shortfall in z = {0 - z:.2f})")

# Task 3: Required Debt Ratio so that z = 0
# -1.5 + 2.0 - 0.06 * new_debt - 0.8 = 0  =>  -0.3 - 0.06 * new_debt = 0 (Wait: let's check!)
# Actually -1.5 + 2.0 - 0.8 = -0.3, so even at 0% debt z = -0.3!
# How much extra Income is needed at 25% debt?
req_income = (0 - (-1.5 + c_debt + c_missed)) / 0.05
print(f"3. Since -1.5 + 2.0 - 0.8 = -0.30, even 0% debt gives z=-0.30.")
print(f"   To reach z = 0 at 25% debt, Kavindu needs Income = £{req_income:.1f}k (an increase of £{req_income - income:.1f}k).")
```

---

## 📝 Summary & Exam Revision Cheat Sheet (විභාග කෙටි සටහන)

| Feature / Aspect (ලක්ෂණය) | Intrinsic Interpretability (White-Box / Glass-Box) | Post-Hoc Explainability (Black-Box + XAI) |
| :--- | :--- | :--- |
| **Core Mechanism (ක්‍රියාවලිය)** | Model එක නිර්මාණය කර ඇති ව්‍යුහයම මිනිසෙකුට කෙලින්ම කියවා තේරුම් ගත හැකිය. | සංකීර්ණ Model එකක් තීරණය ගත් පසු LIME/SHAP වැනි බාහිර මෙවලමකින් ආසන්න පැහැදිලි කිරීමක් සාදයි. |
| **Classic Examples (උදාහරණ)** | Linear Regression, Logistic Scorecards, Shallow Decision Trees, Rule Lists (CORELS), GAMs. | Deep Neural Networks (DNNs), Transformers (LLMs), Random Forests, XGBoost. |
| **Faithfulness (විශ්වාසවන්තභාවය)** | **100% Faithful** — සූත්‍රය කියන දේම Model එක ඇත්තටම සිදු කරයි. | **Approximate** — සමහරවිට සැබෑ හේතුව වසන් කරන **Unfaithful Rationalisations** ලබා දිය හැක. |
| **Rudin (2019) Recommendation** | **High-Stakes Decisions** (Healthcare, Bail, Credit) සඳහා අනිවාර්යයෙන්ම භාවිතා කළ යුතුය. | Image/Speech/Text වැනි Unstructured Data සඳහා හෝ Black-Box එකක් අනිවාර්ය අවස්ථාවලදී පමණක් භාවිතා කරන්න. |
