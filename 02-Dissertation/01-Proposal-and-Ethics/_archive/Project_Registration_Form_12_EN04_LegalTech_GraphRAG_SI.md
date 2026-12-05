# FACULTY OF SCIENCE, ENGINEERING AND COMPUTING (විද්‍යා, ඉංජිනේරු සහ පරිගණක පීඨය)
## Kingston University London

### **Project Registration Form (ව්‍යාපෘති ලියාපදිංචි කිරීමේ ආකෘති පත්‍රය - සිංහල පරිවර්තනය)**

---

**Course (පාඨමාලාව):** MSc in Artificial Intelligence / MSc in Data Science / MSc in Software Engineering

| **Student Name (ශිෂ්‍යයාගේ නම):** | `[ඔබේ සම්පූර්ණ නම]` | **Esoft ID Number (Esoft හැඳුනුම්පත් අංකය):** | `[ඔබේ Esoft අංකය]` |
| :--- | :--- | :--- | :--- |

**Project Title (ව්‍යාපෘති මාතෘකාව):**
* **English:** Hierarchical Legal Knowledge Graphs and Cross-Lingual Retrieval-Augmented Generation for Automated Contract Risk Analysis under Sri Lankan Law
* **සිංහල අර්ථය:** ශ්‍රී ලංකා නීතිය යටතේ ස්වයංක්‍රීය ගිවිසුම් අවදානම් විශ්ලේෂණය සඳහා ධූරාවලිගත නීතිමය දැනුම් ජාල (Hierarchical Legal Knowledge Graphs) සහ ද්වි-භාෂා Retrieval-Augmented Generation (GraphRAG) පද්ධතිය

---

### **Overview (සමස්ත විශ්ලේෂණය / හැඳින්වීම):** *(උපරිම වචන 350)*

විශාල භාෂා මොඩල (Large Language Models - LLMs) දියුණු වීමත් සමඟ ස්වයංක්‍රීයව ගිවිසුම්වල අවදානම් පරීක්ෂා කිරීම (Automated Contract Risk Review) සහ නීතිමය අනුකූලතා විගණනය (Compliance Auditing) කෙරෙහි දැඩි අවධානයක් යොමු වී ඇත. කෙසේ වෙතත්, සාමාන්‍ය Vector-based Retrieval-Augmented Generation (RAG) පද්ධති නීති ක්ෂේත්‍රය තුළ අසාර්ථක වීමට ප්‍රධාන හේතුව වන්නේ නීති වගන්ති එකිනෙකට බැඳී පැවතීම (Multi-hop statutory cross-references), කාලීනව සිදුවන නීති සංශෝධන සහ AI මගින් අසත්‍ය නීතිමය කරුණු ගොතා කීමේ (Legal Hallucinations) ඉහළ අවදානමයි. රෝම-ලන්දේසි නීතිය, ඉංග්‍රීසි පොදු නීතිය, පාර්ලිමේන්තු පනත් (Acts), ගැසට් නිවේදන සහ New Law Reports (NLR) හා Sri Lanka Law Reports (SLR) හි වාර්තා වන ශ්‍රේෂ්ඨාධිකරණ නඩු තීන්දු එක් වූ සංකීර්ණ නීති පද්ධතියක් ඇති ශ්‍රී ලංකාව තුළ මෙම ගැටලුව වඩාත් තීව්‍ර වේ. පවතින ජාත්‍යන්තර LegalTech මොඩලවලට ශ්‍රී ලංකාවේ නීති පද්ධතිය හෝ සිංහල-ඉංග්‍රීසි ද්වි-භාෂා නීතිමය යෙදුම් පිළිබඳ අවබෝධයක් නොමැති බැවින් වාණිජ හෝ සේවා ගිවිසුම් දේශීය නීතියට අනුකූලදැයි නිවැරදිව තහවුරු කළ නොහැක.

මෙම පර්යේෂණය මගින් ශ්‍රී ලංකා නීතිය යටතේ ස්වයංක්‍රීයව ගිවිසුම් අවදානම් විශ්ලේෂණය කිරීම සඳහා ධූරාවලිගත නීතිමය දැනුම් ජාලයක් (Hierarchical Legal Knowledge Graph - LKG) සහ Cross-Lingual GraphRAG ආකෘතියක් යෝජනා කරයි. LawNet සහ CommonLII හරහා 100% ක්ම ප්‍රසිද්ධියේ ලබාගත හැකි ශ්‍රී ලංකා පනත්, ව්‍යවස්ථා සහ ශ්‍රේෂ්ඨාධිකරණ නඩු තීන්දු (NLR/SLR) භාවිතා කරමින්, නීති වගන්ති අතර සම්බන්ධතා, අධිකරණ අර්ථකථන සහ පූර්වාදර්ශ නඩු තීන්දු Knowledge Graph එකක් ලෙස ගොඩනගනු ලැබේ. ගිවිසුමක් පරීක්ෂා කිරීමේදී Hybrid Graph-Vector Retriever එකක් මගින් අදාළ පනත් වගන්ති සහ නඩු තීන්දු නිවැරදිව සොයා ගන්නා අතර, Natural Language Inference (NLI) Citation Verification මොඩියුලයක් මගින් ලබා දෙන සෑම නීතිමය නිගමනයක්ම මූලික නීති ලේඛන සමඟ සසඳා 100% ක් Hallucination-free (අසත්‍ය කරුණු රහිත) බව තහවුරු කරයි.

යෝජිත පද්ධතිය සාමාන්‍ය Vector RAG සහ Zero-shot LLM මොඩල සමඟ Precision@K, Recall@K, අවදානම් වගන්ති හඳුනාගැනීමේ F1-score සහ Citation Faithfulness යන මිනුම් ඔස්සේ සංසන්දනය කරමින් නීතිඥවරුන් සහ ආයතන සඳහා විශ්වසනීය LegalTech වේදිකාවක් ලෙස ඉදිරිපත් කෙරේ.

---

### **Aims and Objectives (අරමුණු සහ ඉලක්ක):** *(වචන 100 ක් පමණ)*

**Main Aim (ප්‍රධාන අරමුණ):**
ශ්‍රී ලංකා නීතිය යටතේ ස්වයංක්‍රීයව ගිවිසුම්වල අවදානම් හඳුනාගැනීම සහ අදාළ පූර්වාදර්ශ නඩු තීන්දු සොයා ගැනීම සඳහා Hierarchical Legal Knowledge Graph සහ Cross-Lingual GraphRAG පද්ධතියක් සැලසුම් කිරීම, ගොඩනැගීම සහ ඇගයීම.

**Specific Objectives (විශේෂිත ඉලක්ක):**
1. ප්‍රසිද්ධියේ පවතින ශ්‍රී ලංකා පනත්, ව්‍යවස්ථා සහ ශ්‍රේෂ්ඨාධිකරණ නඩු තීන්දු (NLR/SLR) සමඟ ලේබල් කරන ලද වාණිජ ගිවිසුම් වගන්ති එක් කර ව්‍යුහගත නීතිමය දත්ත එකතුවක් (Legal Corpus) සකස් කිරීම.
2. නීති වගන්ති අතර බැඳීම්, නඩු තීන්දු උපුටා දැක්වීම් සහ සිංහල-ඉංග්‍රීසි ද්වි-භාෂා නීතිමය සංකල්ප නිරූපණය කරන Hierarchical Legal Knowledge Graph එකක් ගොඩනැගීම.
3. අසත්‍ය තොරතුරු (Hallucinations) ජනනය වීමකින් තොරව ගිවිසුම්වල අවදානම් වගන්ති හඳුනාගැනීම සඳහා Hybrid GraphRAG සහ Natural Language Inference (NLI) Citation Verification Pipeline එකක් නිර්මාණය කිරීම.
4. සාමාන්‍ය RAG මොඩලවලට සාපේක්ෂව තොරතුරු සෙවීමේ නිරවද්‍යතාවය (Retrieval Precision), අවදානම් වර්ගීකරණ F1-score අගය සහ උපුටා දැක්වීම්වල සත්‍යතාවය (Citation Faithfulness) විද්‍යාත්මකව පරීක්ෂා කිරීම.

---

**Supervisor’s Name (අධීක්ෂකවරයාගේ නම):** `........................................`

*(අනෙක් පිටුවට සම්බන්ධයි)*

---

### *Member of staff only (කාර්ය මණ්ඩල භාවිතය සඳහා පමණි)*

**ඉහත ව්‍යාපෘති මාතෘකාව අනුමත කරන අතර මෙම ව්‍යාපෘතිය අධීක්ෂණය කිරීමට මම එකඟ වෙමි.**

| | |
| :--- | :--- |
| `........................................` | `........................................` |
| *Supervisor’s Signature (අධීක්ෂකවරයාගේ අත්සන)* | *Date (දිනය)* |

**Remarks (සටහන්):**
> 
