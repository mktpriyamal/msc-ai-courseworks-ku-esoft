# Dep 04 - Lesson 01: Anonymisation Failures, Re-Identification Attacks & k-Anonymity (නිර්නාමිකකරණයේ අසාර්ථකත්වය සහ k-Anonymity)

> [!TIP]
> **🔗 Bidirectional Module Link (ආපසු ප්‍රධාන පාඩමට):**
> මෙම Zero-to-Hero Dependency පාඩම **CI7522: Ethics and Regulation of AI** පාඨමාලාවේ **Module 03 (Data Privacy & PETs)** සඳහා අත්‍යවශ්‍ය මූලික පදනම සපයයි:
> - [Lesson 3.1: Privacy Foundations, Data Ethics & Data Protection Laws](../../Module_03_Privacy_and_Data_Protection_in_AI/Lesson_3.1_Privacy_Foundations_Data_Ethics_and_Data_Protection_Laws.md)
> - [Lesson 3.2: Privacy Tensions, PETs & Surveillance Case Studies](../../Module_03_Privacy_and_Data_Protection_in_AI/Lesson_3.2_Privacy_Tensions_PETs_and_Surveillance_Case_Studies.md)
> - [02_Differential_Privacy_and_Federated_Learning_From_Scratch.md](./02_Differential_Privacy_and_Federated_Learning_From_Scratch.md)
> - [03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md](./03_GDPR_Article_22_and_Global_Data_Protection_Architecture.md)

---

## 1. හැඳින්වීම: "නම සහ ජාතික හැඳුනුම්පත් අංකය මැකුවාම Privacy ආරක්ෂා වෙනවාද?" (Why Naive Anonymisation Fails!)

රෝහලක් හෝ බැංකුවක් තම පාරිභෝගික දත්ත AI පර්යේෂකයන්ට ලබා දීමට පෙර Database එකේ තියෙන `Name` (නම), `NIC / SSN` (හැඳුනුම්පත් අංකය), සහ `Phone Number` (දුරකථන අංකය) යන තීරු (Columns) මකා දමා *"දැන් මේ දත්ත 100%ක්ම Anonymous (නිර්නාමිකයි)!"* කියලා ප්‍රසිද්ධියට පත් කරනවා යැයි සිතන්න.

පරිගණක විද්‍යාවේ සහ Data Privacy ඉතිහාසයේ සිදු වූ විශාලතම වරද මෙයයි! මෙලෙස නම සහ ID අංකය පමණක් ඉවත් කිරීම **Naive Anonymisation / De-identification (සරල නිර්නාමිකකරණය)** ලෙස හැඳින්වෙන අතර, වෙනත් ප්‍රසිද්ධ දත්ත කට්ටලයක් (**Auxiliary Public Dataset**) සමඟ සම්බන්ධ කිරීමෙන් (**Linkage Attack**) තත්පර කිහිපයකින් එම පුද්ගලයන් කවුදැයි නැවත හඳුනාගත හැකිය (**Re-identification**).

මෙය තේරුම් ගැනීමට නම් පළමුව දත්ත වගුවක ඇති Attributes (ගුණාංග) වර්ග 3 හඳුනාගත යුතුය:

```mermaid
flowchart TD
    Data["Tabular Personal Dataset<br/>(පුද්ගල දත්ත වගුව)"] --> D1["1. Direct Identifiers (PII)<br/>(සෘජු හඳුනාගැනීමේ දත්ත)<br/>Name, NIC/Passport, Phone, Email"]
    Data --> D2["2. Quasi-Identifiers (QIs)<br/>(අර්ධ-හඳුනාගැනීමේ දත්ත)<br/>ZIP/Postcode, Birth Date, Gender, Job"]
    Data --> D3["3. Sensitive Attributes (SAs)<br/>(සංවේදී පෞද්ගලික දත්ත)<br/>Medical Diagnosis, Salary, Political View"]
    
    D1 -->|"Removed in Naive Anonymisation"| Attack["Linkage Attack!<br/>QIs matched against Voter Roll / IMDb"]
    D2 --> Attack
    Attack --> Breach["Full Re-identification of Sensitive Attributes!"]
```

1. **Direct Identifiers / PII (සෘජු හඳුනාගැනීමේ දත්ත):** තනිවම ගත් විට පුද්ගලයෙකු සෘජුවම හඳුනාගත හැකි දත්ත (උදා: සම්පූර්ණ නම, NIC අංකය, විදේශ ගමන් බලපත්‍ර අංකය, ඊමේල් ලිපිනය).
2. **Quasi-Identifiers - QIs (අර්ධ-හඳුනාගැනීමේ දත්ත):** තනි තනිව ගත් විට පුද්ගලයෙකු හඳුනාගත නොහැකි වුවත්, **කිහිපයක් එකට එකතු කළ විට (Combined)** පුද්ගලයෙකු අනන්‍ය ලෙස (**Uniquely**) වෙන් කර හඳුනාගත හැකි දත්ත! (උදා: `5-Digit ZIP Code / Postcode` + `Date of Birth` + `Gender`).
3. **Sensitive Attributes (සංවේදී පෞද්ගලික දත්ත):** පුද්ගලයා ලෝකයෙන් සැඟවීමට කැමති රහස්‍ය තොරතුරු (උදා: `HIV/Cancer Diagnosis`, `Salary`, `Credit Default`).

![Privacy Enhancing Technologies: k-Anonymity, Differential Privacy, and Federated Learning](images/dep_04_pets_kanonymity_dp_federated.png)

---

## 2. ලෝකයම කැළඹූ සැබෑ Re-Identification ප්‍රහාර දෙක (Famous Real-World Attacks)

### 2.1 Latanya Sweeney (2000) — ආණ්ඩුකාර William Weld ගේ රෝහල් වාර්තාව හෙළිදරව් කිරීම
1990 දශකයේදී ඇමරිකාවේ Massachusetts ප්‍රාන්තයේ **Group Insurance Commission (GIC)** ආයතනය රජයේ සේවකයන්ගේ රෝහල් වාර්තා පර්යේෂකයන්ට නොමිලේ ලබා දීමට තීරණය කළා. ඔවුන් රෝගීන්ගේ නම්, ලිපින, සහ Social Security Numbers (SSN) සියල්ල මකා දමා, ඉතිරි කළේ රෝගියාගේ **5-Digit ZIP Code**, **Date of Birth (උපන් දිනය)**, සහ **Sex (ස්ත්‍රී/පුරුෂ භාවය)** පමණයි. එවකට Massachusetts ආණ්ඩුකාරවරයා වූ **William Weld** මහජනතාවට සහතික වුණා මේ දත්ත සම්පූර්ණයෙන්ම ආරක්ෂිත බවට!

එවකට MIT හි ආචාර්ය උපාධි ශිෂ්‍යාවක් වූ **Latanya Sweeney** කළේ කුමක්ද?
1. ඇය **ඩොලර් 20ක් ($20)** ගෙවා Cambridge නගරයේ ප්‍රසිද්ධ **Voter Registration Roll (ඡන්ද හිමි නාමලේඛනය)** මිලදී ගත්තාය.
2. ඡන්ද නාමලේඛනයේ සෑම පුරවැසියෙකුගේම **Name** එක සමඟ **ZIP Code**, **Date of Birth**, සහ **Sex** යන Quasi-Identifiers තුනම අඩංගු විය!
3. ආණ්ඩුකාර William Weld ගේ උපන් දිනය (July 31, 1945) සහ ඔහු ජීවත් වූ ZIP Code එක (02138) ඇතුළත් කළ විට:
   - GIC නිර්නාමික රෝහල් දත්ත කට්ටලය තුළ එම ZIP Code එකේ එම උපන් දිනය ඇති පිරිමි පුද්ගලයන් සිටියේ **එක් අයෙකු (1 record)** පමණි!
4. Sweeney විසින් ආණ්ඩුකාරවරයාගේ සම්පූර්ණ රහස්‍ය වෛද්‍ය වාර්තා සහ බෙහෙත් තුණ්ඩු ඔහුගේ කාර්යාලයටම තැපැල් කර යැව්වාය!

> [!CAUTION]
> **📊 Latanya Sweeney (2000) ගේ ඓතිහාසික සංඛ්‍යානමය සොයාගැනීම (Exam Must-Know Stat):**
> ඇමරිකානු ජන සංගණන දත්ත විශ්ලේෂණය කළ Sweeney ඔප්පු කළේ ඇමරිකානු ජනගහනයෙන් **87%ක්ම** හුදෙක් කරුණු 3කින් — එනම් **5-Digit ZIP Code + Full Date of Birth + Sex** — මුළු රටෙන්ම අනන්‍ය ලෙස (**Uniquely Identifiable**) හඳුනාගත හැකි බවයි! (ඉහත රූපයේ Panel 1 බලන්න).

### 2.2 Narayanan & Shmatikov (2008) — The Netflix Prize De-Anonymisation Attack
2006 දී **Netflix** සමාගම තම Movie Recommendation Algorithm එක 10%කින් දියුණු කරන කණ්ඩායමකට **ඩොලර් මිලියනයක ($1,000,000)** ත්‍යාගයක් පිරිනමමින් පරිශීලකයන් **480,000කගේ** චිත්‍රපට ශ්‍රේණිගත කිරීම් (**100 Million Movie Ratings** with dates) ප්‍රසිද්ධ කළේය. පරිශීලක නම් සියල්ල ඉවත් කර අහඹු අංක යොදා තිබුණි.

ටෙක්සාස් විශ්වවිද්‍යාලයේ පර්යේෂකයන් වන **Arvind Narayanan සහ Vitaly Shmatikov (2008)** පෙන්වා දුන්නේ **High-Dimensional Sparse Data (චිත්‍රපට දහස් ගණනක් අතරින් පුද්ගලයෙකු බැලූ චිත්‍රපට කිහිපය)** තුළ සෑම මිනිසෙකුගේම රසඥතාවය ඇඟිලි සලකුණක් මෙන් අනන්‍ය බවයි!
- පුද්ගලයෙකු **IMDb** වෙබ් අඩවියේ හෝ කාර්යාලයේදී තමා නැරඹූ ප්‍රසිද්ධ නොවන චිත්‍රපට **6ක් හෝ 8ක්** පිළිබඳව (දින වකවානුවල ආසන්න දින 14ක දෝෂයක් සහිතව වුවද) ප්‍රසිද්ධියේ සඳහන් කර තිබුණේ නම්, **99%ක නිරවද්‍යතාවයකින්** Netflix දත්ත ගබඩාවෙන් ඔහුගේ සම්පූර්ණ රහසිගත චිත්‍රපට ලැයිස්තුව (දේශපාලන, ආගමික හෝ ලිංගික නැඹුරුතාවයන් හෙළි කරන චිත්‍රපට ඇතුළුව) සොයාගත හැකි විය!

---

## 3. ගණිතමය ආරක්ෂණ ක්‍රම: $k$-Anonymity, $l$-Diversity, සහ $t$-Closeness

Linkage Attacks වළක්වා ගැනීම සඳහා Latanya Sweeney සහ Pierangela Samarati (1998/2002) විසින් ඉදිරිපත් කළ පළමු ගණිතමය ආරක්ෂණ ආකෘතිය වන්නේ **$k$-Anonymity ($k$-නිර්නාමිකතාවය)** යි.

### 3.1 $k$-Anonymity යනු කුමක්ද? (Mathematical Definition)
දත්ත වගුවක් **$k$-Anonymity** තෘප්තිමත් කරයි නම්, එම වගුවේ ඇති Quasi-Identifiers (QIs) වල ඕනෑම සංයෝජනයක් ගත් විට, හරියටම එකම QI අගයන් සහිත පේළි (**Equivalence Class / සමතුල්‍ය පන්තිය**) අවම වශයෙන් **$k$ ගණනක්වත්** ($\ge k$ indistinguishable records) තිබිය යුතුය!
- එවිට ප්‍රහාරකයෙකු පුද්ගලයෙකුගේ QIs දැන සිටියත්, ඔහුව සමූහයේ අනෙක් $k-1$ දෙනාගෙන් වෙන් කර හඳුනාගත නොහැක (හඳුනාගැනීමේ සම්භාවිතාව $\le \frac{1}{k}$).

**$k$-Anonymity ලබා ගන්නා තාක්ෂණික ක්‍රම 2:**
1. **Suppression (මර්දනය කිරීම / තරු ලකුණු යෙදීම):** අනන්‍ය අගයන් හෝ ZIP Code එකේ අවසාන ඉලක්කම් `*` ලකුණින් ආවරණය කිරීම (උදා: `02138` $\to$ `021**`).
2. **Generalisation (සාමාන්‍යකරණය කිරීම / පරාසයන් යෙදීම):** නිශ්චිත අගයක් වෙනුවට පුළුල් පරාසයක් ආදේශ කිරීම (උදා: `Age = 24` $\to$ `Age = [20–30]`).

### 3.2 Worked Table Example: Raw Table vs. $3$-Anonymous Table ($k = 3$)

**වගුව A — Raw De-Identified Hospital Table (අනාරක්ෂිත වගුව — $k = 1$):**

| Row | ZIP Code (QI) | Age (QI) | Sex (QI) | Medical Diagnosis (Sensitive Attribute) |
| :---: | :---: | :---: | :---: | :--- |
| 1 | 02138 | 22 | M | HIV Positive |
| 2 | 02138 | 27 | M | HIV Positive |
| 3 | 02139 | 29 | M | HIV Positive |
| 4 | 02141 | 43 | F | Cancer |
| 5 | 02142 | 47 | F | Flu |
| 6 | 02142 | 49 | F | Diabetes |

*(මෙහි සෑම පේළියකම QI සංයෝජනය අනන්‍ය වේ! 22 හැවිරිදි 02138 හි පදිංචි පිරිමි ඡන්දදායකයා Row 1 බව 100%ක් තහවුරු වේ).*

**වගුව B — $3$-Anonymous Table ($k = 3$ via Suppression & Generalisation):**

| Row | Equivalence Class | ZIP Code (QI) | Age (QI) | Sex (QI) | Medical Diagnosis (Sensitive Attribute) |
| :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | **Class 1 ($n=3$)** | `0213*` | `20–30` | `M` | HIV Positive |
| 2 | **Class 1 ($n=3$)** | `0213*` | `20–30` | `M` | HIV Positive |
| 3 | **Class 1 ($n=3$)** | `0213*` | `20–30` | `M` | HIV Positive |
| 4 | **Class 2 ($n=3$)** | `0214*` | `40–50` | `F` | Cancer |
| 5 | **Class 2 ($n=3$)** | `0214*` | `40–50` | `F` | Flu |
| 6 | **Class 2 ($n=3$)** | `0214*` | `40–50` | `F` | Diabetes |

### 3.3 ඇයි $k$-Anonymity විතරක් මදි වෙන්නේ? ($l$-Diversity සහ $t$-Closeness)
ඉහත **වගුව B** දෙස හොඳින් බලන්න! එය $k = 3$ කොන්දේසිය 100%ක් සපුරයි. නමුත් ඔබේ මිතුරා **Kasun** (වයස 25, පිරිමි, ZIP `02138`) එම රෝහලට ගිය බව ඔබ දන්නවා යැයි සිතන්න.
- Kasun අයත් වන්නේ **Class 1 (Rows 1, 2, 3)** වලින් කුමන පේළියටදැයි ඔබට හරියටම කිව නොහැක.
- **නමුත් Class 1 හි පේළි තුනේම රෝග විනිශ්චය `HIV Positive` වේ!** එබැවින් Kasun කුමන පේළියේ සිටියත් ඔහුට `HIV Positive` බව 100%ක්ම හෙළිදරව් වේ! මෙයට **Homogeneity Attack (සමජාතීයතා ප්‍රහාරය)** යැයි කියනු ලැබේ.

මෙම දුර්වලතාවය විසඳීමට පහත වැඩිදියුණු කිරීම් දෙක හඳුන්වා දෙන ලදී:
1. **$l$-Diversity (Machanavajjhala et al., 2007):** සෑම Equivalence Class එකක් තුළම Sensitive Attribute එක සඳහා අවම වශයෙන් **වෙනස් අගයන් $l$ ගණනක්වත්** ($\ge l$ well-represented distinct sensitive values) තිබිය යුතුය. (ඉහත වගුව B හි Class 2 තුළ `Cancer, Flu, Diabetes` ලෙස වෙනස් රෝග 3ක් ඇති නිසා එය $3$-Diverse වේ; නමුත් Class 1 හි ඇත්තේ එක් රෝගයක් පමණක් නිසා එය $1$-Diverse වේ!).
2. **$t$-Closeness (Li, Li, & Venkatasubramanian, 2007):** Equivalence Class එකක් තුළ Sensitive Attribute එකක අගයන් 3ක් තිබුණත් ඒ තුනම එකම වර්ගයේ දරුණු රෝග නම් (උදා: `Stomach Cancer`, `Liver Cancer`, `Colon Cancer`) තවමත් පෞද්ගලිකත්වය බිඳ වැටේ (**Semantic Similarity / Skewness Attack**). එබැවින් $t$-Closeness නියම කරන්නේ සෑම Equivalence Class එකක් තුළම ඇති Sensitive Attribute හි ව්‍යාප්තිය (**Probability Distribution**) සහ සමස්ත වගුවේම ව්‍යාප්තිය අතර දුර (**Earth Mover's Distance - EMD**) $t$ අගයට වඩා අඩු විය යුතු බවයි ($\text{EMD}(P, Q) \le t$).

---

## 4. Python කේතය මගින් $k$-Anonymity සහ $l$-Diversity පරීක්ෂා කිරීම

```python
import pandas as pd

# Raw Hospital Dataset
raw_data = pd.DataFrame({
    "ZIP": ["02138", "02138", "02139", "02141", "02142", "02142"],
    "Age": [22, 27, 29, 43, 47, 49],
    "Sex": ["M", "M", "M", "F", "F", "F"],
    "Disease": ["HIV+", "HIV+", "HIV+", "Cancer", "Flu", "Diabetes"]
})

def audit_privacy(df, qi_cols, sensitive_col):
    grouped = df.groupby(qi_cols)[sensitive_col].agg(
        count="count",
        distinct_sensitive="nunique"
    ).reset_index()
    k_val = grouped["count"].min()
    l_val = grouped["distinct_sensitive"].min()
    return k_val, l_val, grouped

k_raw, l_raw, _ = audit_privacy(raw_data, ["ZIP", "Age", "Sex"], "Disease")
print(f"Raw Table        -> k-Anonymity = {k_raw}, l-Diversity = {l_raw} (VULNERABLE!)")

# Apply Generalisation & Suppression
anon_data = raw_data.copy()
anon_data["ZIP"] = anon_data["ZIP"].str[:4] + "*"
anon_data["Age"] = anon_data["Age"].apply(lambda a: "20-30" if a < 35 else "40-50")

k_anon, l_anon, eq_classes = audit_privacy(anon_data, ["ZIP", "Age", "Sex"], "Disease")
print(f"Generalised Table -> k-Anonymity = {k_anon}, l-Diversity = {l_anon}\n")
print("=== Equivalence Classes Audit ===")
print(eq_classes.to_string(index=False))
```

---

## 🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)

### Scenario / Goal
ඔබ ශ්‍රී ලංකාවේ බැංකුවක **Data Protection Engineer** කෙනෙකි. පහත දැක්වෙන පේළි 6කින් යුත් ණය ඉල්ලුම්කරුවන්ගේ වගුව (`Postal_Code`, `Age`, `Salary_Status`) පර්යේෂණ කණ්ඩායමකට ලබා දීමට පෙර එය **$k = 3$ Anonymity** සහ **$l = 2$ Diversity** සපුරන බවට පත් කළ යුතුය:

| Row | Postal_Code (QI) | Age (QI) | Salary_Status (Sensitive) |
| :---: | :---: | :---: | :--- |
| 1 | 10100 | 24 | Low |
| 2 | 10115 | 28 | High |
| 3 | 10120 | 26 | Low |
| 4 | 20400 | 52 | High |
| 5 | 20450 | 55 | High |
| 6 | 20480 | 58 | High |

### Step-by-Step Tasks
1. `Postal_Code` හි අවසාන ඉලක්කම් තුන `*` ලකුණින් Suppress කර (`10***`, `20***`), `Age` එක දශක පරාසයන්ට (`20-30`, `50-60`) Generalise කළ විට ලැබෙන $k$-Anonymity අගය කීයද?
2. ඉහත පියවරෙන් පසු සෑදෙන Equivalence Classes දෙකෙන් **Homogeneity Attack** එකකට ගොදුරු වන (එනම් $l$-Diversity $= 1$ වන) Class එක කුමක්ද?
3. එම Class එක $l = 2$ Diversity බවට පත් කිරීමට නම් Row 6 හි `Salary_Status` අගය කුමක් විය යුතුදැයි Python මගින් පෙන්වන්න.

### Starter Code
```python
import pandas as pd

df = pd.DataFrame({
    "Postal_Code": ["10100", "10115", "10120", "20400", "20450", "20480"],
    "Age": [24, 28, 26, 52, 55, 58],
    "Salary_Status": ["Low", "High", "Low", "High", "High", "High"]
})
# TODO: Generalise Postal_Code and Age, and check k and l!
```

### Expected Output / Reference Solution
```python
import pandas as pd

df = pd.DataFrame({
    "Postal_Code": ["10100", "10115", "10120", "20400", "20450", "20480"],
    "Age": [24, 28, 26, 52, 55, 58],
    "Salary_Status": ["Low", "High", "Low", "High", "High", "High"]
})

df["Postal_Code"] = df["Postal_Code"].str[:2] + "***"
df["Age"] = df["Age"].apply(lambda x: "20-30" if x < 40 else "50-60")

summary = df.groupby(["Postal_Code", "Age"])["Salary_Status"].agg(k="count", l="nunique")
print("=== Before Fixing Class 2 ===")
print(summary)
print(f"Overall k = {summary['k'].min()}, Overall l = {summary['l'].min()} (Class 20*** has l=1 -> Vulnerable to Homogeneity Attack!)")
```

---

## 📝 Summary & Exam Revision Cheat Sheet (විභාග කෙටි සටහන)

| Privacy Model / Attack | Key Definition / Rule (මූලික අර්ථ දැක්වීම) | Famous Case / Vulnerability (ප්‍රසිද්ධ උදාහරණය / දුර්වලතාවය) |
| :--- | :--- | :--- |
| **Quasi-Identifiers (QIs)** | ZIP Code + Birth Date + Sex වැනි එකතු වූ විට පුද්ගලයෙකු අනන්‍ය කරන දත්ත. | **Latanya Sweeney (2000):** ඇමරිකානු ජනගහනයෙන් **87%ක්** QIs 3කින් අනන්‍ය වේ (Gov. William Weld). |
| **High-Dimensional Sparsity** | චිත්‍රපට/ගනුදෙනු දත්තවල ඇති අනන්‍ය රටාවන් මගින් පුද්ගලයන් හඳුනා ගැනීම. | **Narayanan & Shmatikov (2008):** Netflix Prize දත්ත IMDb සමඟ ගළපා Re-identify කිරීම. |
| **$k$-Anonymity (Sweeney, 2002)** | සෑම QI Equivalence Class එකකම අවම වශයෙන් පේළි $k$ ගණනක් ($\ge k$) තිබිය යුතුය. | **Homogeneity Attack** (සියලුම පේළිවල එකම Sensitive අගය තිබීම) හමුවේ අසාර්ථක වේ. |
| **$l$-Diversity & $t$-Closeness** | සෑම Class එකකම අවම වශයෙන් වෙනස් Sensitive අගයන් $l$ ක් සහ සමස්ත ව්‍යාප්තියට $\le t$ සමීපතාවයක් තිබිය යුතුය. | High-dimensional AI training datasets වලදී Utility (නිරවද්‍යතාවය) විශාල ලෙස අඩු කරයි $\implies$ **Differential Privacy** අවශ්‍ය වේ! |
