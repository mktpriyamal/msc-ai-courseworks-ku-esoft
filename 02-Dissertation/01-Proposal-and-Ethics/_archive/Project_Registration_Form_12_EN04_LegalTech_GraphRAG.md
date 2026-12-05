# FACULTY OF SCIENCE, ENGINEERING AND COMPUTING
## Kingston University London

### **Project Registration Form**

---

**Course:** MSc in Artificial Intelligence / MSc in Data Science / MSc in Software Engineering

| **Student Name:** | `[Your Full Name]` | **Esoft ID Number:** | `[Your Esoft ID]` |
| :--- | :--- | :--- | :--- |

**Project Title:** Hierarchical Legal Knowledge Graphs and Cross-Lingual Retrieval-Augmented Generation for Automated Contract Risk Analysis under Sri Lankan Law

---

### **Overview:** *(350 words max)*

Automated contract risk review and regulatory auditing have gained significant momentum with the advancement of Large Language Models (LLMs). However, conventional vector-based Retrieval-Augmented Generation (RAG) architectures struggle in specialized legal domains due to multi-hop statutory cross-references, hierarchical clause dependencies, temporal legislative amendments, and the critical risk of legal hallucinations. This challenge is particularly pronounced in Sri Lanka, which operates a complex pluralistic legal system blending Roman-Dutch law, English common law, statutory Acts of Parliament, Government Gazettes, and Supreme Court precedents documented in the New Law Reports (NLR) and Sri Lanka Law Reports (SLR). Existing global LegalTech models lack domain grounding in Sri Lankan jurisprudence and cannot reliably verify commercial or employment contract clauses against domestic statutes and binding case law across English and Sinhala legal terminology.

This research proposes a Hierarchical Legal Knowledge Graph (LKG) and Cross-Lingual GraphRAG framework for automated contract risk analysis under Sri Lankan law. Utilizing 100% publicly accessible legal corpora—including Sri Lankan Acts, Legislative Enactments, and Supreme Court judgments sourced from LawNet and CommonLII—the proposed pipeline models explicit legal relationships such as statutory hierarchies, section-level obligations, judicial interpretations, and precedent citations. When evaluating an input contract, a hybrid graph-vector retriever traverses both semantic embeddings and structural graph paths to retrieve applicable statutory provisions and case precedents. Furthermore, a Natural Language Inference (NLI) citation verification module validates each generated risk assessment against source provisions to guarantee zero-hallucination compliance reporting.

The proposed system will be rigorously benchmarked against standard dense vector RAG and zero-shot LLM baselines using Precision@K, Recall@K, F1-score on contract risk detection, and Citation Faithfulness metrics, delivering a verifiable LegalTech decision-support platform for legal practitioners and corporate compliance teams. *(284 words)*

---

### **Aims and Objectives:** *(About 100 words)*

**Main Aim:**
To design, implement, and evaluate a Hierarchical Legal Knowledge Graph and Cross-Lingual GraphRAG framework for automated contract risk detection and judicial precedent retrieval under Sri Lankan law.

**Specific Objectives:**
1. Curate a structured legal corpus from public Sri Lankan statutes, Acts, and Supreme Court judgments (NLR/SLR) alongside annotated commercial contract clauses.
2. Construct a hierarchical Legal Knowledge Graph modeling statutory dependencies, judicial citations, and cross-lingual (Sinhala-English) legal concepts.
3. Develop a hybrid GraphRAG and Natural Language Inference (NLI) citation verification pipeline to flag high-risk contract clauses without hallucinations.
4. Evaluate retrieval precision, risk classification F1-score, and citation faithfulness against baseline RAG architectures. *(105 words)*

---

**Supervisor’s Name:** `........................................`

*(continues overleaf)*

---

### *Member of staff only*

**The above project topic is approved and I agree to supervise this project.**

| | |
| :--- | :--- |
| `........................................` | `........................................` |
| *Supervisor’s Signature* | *Date* |

**Remarks:**
> 
