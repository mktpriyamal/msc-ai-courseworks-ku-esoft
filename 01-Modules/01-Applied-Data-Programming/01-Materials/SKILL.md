---
name: msc-sinhala-lesson-generator
description: >-
  Use this skill when the user wants to study a course/subject from lecture notes
  (PDFs, slides, Jupyter notebooks, datasets, or code files)—starting from scratch,
  incrementally updating when new lecture PDFs/files are added, OR auditing and
  upgrading existing lessons—by performing a curriculum & dependency gap analysis,
  creating an English Master Syllabus, and using parallel subagents to generate
  maximum-detail Sinhala blog lessons AND dedicated zero-to-hero lesson series
  inside the main lessons dependencies folder (learnings/dependencies/) for every
  external library or foundational concept dependency (e.g., NumPy, Pandas,
  Vectors, Standard Deviation).
---

# MSc Lecture-to-Sinhala Blog Lesson Generator (`msc-sinhala-lesson-generator`)

This skill defines the complete, end-to-end multi-agent workflow for transforming raw university/MSc lecture materials (PDF slides, `.ipynb` notebooks, code scripts, and datasets) into:
1. A gap-analyzed **English Master Syllabus** (`<Subject_Name>_Syllabus.md`),
2. A complete set of self-study **Sinhala blog-style Module Lessons** (`learnings/Module_XX_.../`), AND
3. Complete **Zero-to-Hero Dependency Lesson Series** organized centrally inside the main lessons dependencies directory (`learnings/dependencies/<Dependency_Name>/`) for every external library, tool, or foundational mathematical/theoretical concept used across the course that a beginner might not know.

---

## Mode Detection: Initial Run vs. Incremental Update vs. Gap-Fix Upgrade (CRITICAL)

Before starting, inspect `<Subject_Name>_Syllabus.md` and `learnings/` in the workspace to determine which mode applies:

### Mode A: Initial Run (Starting a New Subject)
- If no syllabus or `learnings/` folder exists yet, the **Main Coordinator Agent** runs Phase 1 (Extraction, Gap Analysis & Dependency Identification) and Phase 2 (Master Syllabus Creation), and then spawns **parallel Subagents** in Phase 3 to generate all modules (`learnings/Module_XX_.../`) and centralized dependency lesson series (`learnings/dependencies/Dep_XX_.../`) simultaneously.

### Mode B: Incremental Update (When New PDFs / Files Are Added Later)
When the user adds new future lecture PDFs, notebooks, or datasets to an existing subject folder:
1. **Audit & Compare (Find Unused Files, Missing Lessons & New Dependencies):**
   - Scan all `.pdf`, `.ipynb`, `.py`, `.csv`, `.xlsx`, etc. files in the workspace (and subdirectories).
   - Read the existing `*_Syllabus.md` and inspect all existing `learnings/` files.
   - Identify **Unused / Newly Added PDFs, Notebooks, or Datasets**, any **Planned Syllabus Lessons** not yet generated, and any **new library or concept dependencies** introduced in those files.
2. **Update the Master Syllabus (`*_Syllabus.md`):**
   - Extract 100% of the content from the newly added/unused files, perform a **Gap & Dependency Analysis**, and append the new lessons, modules, and dependency series to `*_Syllabus.md`.
3. **Spawn Parallel Subagents Only for New / Missing Content:**
   - Do **NOT** overwrite existing completed modules unless requested; spawn parallel Subagents to generate images, main lesson `.md` files, and `learnings/dependencies/` series only for the new/missing content.

### Mode C: Audit & Gap-Fix Upgrade of Existing Lessons (Fixing Missing Gaps & Adding Dependency Series in Existing `learnings/`)
When the user asks to fix missing gaps or apply updated skill standards to already-generated lessons:
1. **Spawn Parallel Subagents (Module Subagents + Dependency Subagent):**
   - The Main Coordinator Agent launches one Subagent (`TypeName: "self"`, `Workspace: "inherit"`) per existing Module (`Module_01` through `Module_0N`) and dedicated Subagent(s) for `learnings/dependencies/` in parallel.
2. **Audit, Upgrade & Build Dependency Series:**
   - **Creates Centralized Dependency Lesson Series (`learnings/dependencies/<Dependency_Name>/`):** Identifies every external library (e.g., `NumPy`, `Pandas`, `Matplotlib`, `SciPy`) and foundational concept (e.g., `Vectors`, `Matrices`, `Standard Deviation`, `Probability Distributions`, `Hypothesis Testing`) used across the modules, creates a dedicated subfolder in `learnings/dependencies/`, and generates a complete multi-lesson Zero-to-Hero Sinhala tutorial series for each.
   - Links each main module lesson to its relevant dependency series using relative paths (`../dependencies/Dep_XX_.../`) inside clear callout boxes (`> [!TIP] 📚 Prerequisite / Dependency Lesson Series`).
   - Adds missing **Topic Gap Analysis** explanations.
   - Replaces awkward literary Sinhala technical translations with natural **English technical terms** (e.g., `Classic Case Studies`, `Independent Copy / Deep Copy`, `Binary Operations`).
   - Formats all mathematical/statistical terms with **English Primary (`English Term (සිංහල තේරුම)`)**.
   - Ensures every applicable lesson (both main lessons and dependency lessons) ends with a **"🛠️ Practical Task / Hands-On Exercise"** section.

---

## Phase 1: Comprehensive Material Discovery, Gap Analysis & Dependency Mapping (Main Coordinator Agent)

1. **Scan the Subject Workspace:**
   - Locate all lecture files in the target folder, including `.pdf` slide decks, `.ipynb` Jupyter notebooks, `.py` scripts, `.csv`/`.xlsx`/`.txt` datasets, and subdirectories.
   - Identify and deduplicate identical files across root and subdirectories.
2. **Extract 100% of Source Content:**
   - Extract text from every page/slide of all target PDFs and inspect all markdown and code cells of every `.ipynb` notebook or script so subagents can read them directly.
3. **Perform a Topic Gap Analysis (CRITICAL):**
   - Lecture slides are often bullet-point summaries and may skip foundational bridges, intermediate mathematical steps, edge cases, or modern library replacements.
   - Identify what critical concepts, prerequisites, intuitive explanations, or practical steps are **missing** or only briefly mentioned in the slides, and include them in the syllabus and lessons.
4. **Identify All Library & Concept Dependencies (CRITICAL):**
   - University lectures frequently assume the student already knows external libraries or foundational math/statistics concepts.
   - Catalog every **External Library / Tool Dependency** (e.g., `NumPy`, `Pandas`, `Matplotlib`, `SciPy`, `Jupyter/IPython`, `SQL`, etc.) and every **Foundational Concept Dependency** (e.g., `Vectors & Linear Algebra`, `Matrices & Determinants`, `Standard Deviation & Variance`, `Normal Distribution & Z-Scores`, `Confidence Intervals & Hypothesis Testing`, etc.) used across the course.
   - Plan a complete, self-contained **Dependency Lesson Series** (3 to 6 progressive lessons from absolute basics to course-level mastery) for each identified dependency directly inside the main `learnings/dependencies/` directory so all modules can cleanly share and link to them without duplication.

---

## Phase 2: Master Syllabus Creation / Update (In English — Main Coordinator Agent)

1. **Determine Logical Study Order:**
   - Group the source PDFs, companion notebooks, gap-analysis additions, and dependency lesson series into a logical progression of **Modules** and a dedicated **Dependencies Section**.
2. **Create or Update `<Subject_Name>_Syllabus.md` in English:**
   - Explicitly list which source PDFs, notebooks, and data files are mapped to each Module.
   - Break down the syllabus into:
     - **Core Module Lessons (`Lesson X.Y`)** with slide ranges, notebook sections, formulas, and Gap-Analysis additions.
     - **Centralized Dependency Lesson Series (`learnings/dependencies/<Dependency_Name>/`)** listing the individual zero-to-hero lessons created for each external library or foundational concept.
   - Include a recommended step-by-step study path showing when to study each Dependency Series before or alongside the Core Module Lessons.

---

## Phase 3: Multi-Agent Parallel Module & Dependency Generation (`learnings/`)

Create (or update) the `learnings/` directory in the subject folder with a root `dependencies/` folder alongside module-wise subdirectories:

```text
learnings/
├── dependencies/                                         <-- Centralized in main learnings/ folder
│   ├── Dep_01_<Library_or_Concept_Name>/
│   │   ├── images/
│   │   │   └── dep_01_01_<visual>.png
│   │   ├── 01_<Foundational_Lesson_1>.md
│   │   ├── 02_<Foundational_Lesson_2>.md
│   │   └── 03_<Advanced_Application_Lesson_3>.md
│   ├── Dep_02_<Library_or_Concept_Name>/
│   │   ├── images/
│   │   ├── 01_<Lesson_1>.md
│   │   └── ...
│   └── Dep_03_<Library_or_Concept_Name>/
│       ├── images/
│       └── ...
├── Module_01_<Module_Name>/
│   ├── images/
│   │   └── lesson_1_1_<topic>.png
│   ├── Lesson_1.1_<Lesson_Title>.md
│   └── Lesson_1.2_<Lesson_Title>.md
├── Module_02_<Module_Name>/
│   ├── images/
│   ├── Lesson_2.1_<Lesson_Title>.md
│   └── ...
...
```

### 1. Multi-Agent Parallel Execution Architecture (CRITICAL)
- **Parallel Subagents for Modules and Dependencies:**
  - Once `<Subject_Name>_Syllabus.md` is finalized, the Main Coordinator Agent invokes **separate Subagents in parallel** (`invoke_subagent` with `TypeName: "self"`, `Workspace: "inherit"`):
    - Subagents dedicated to individual Modules (`learnings/Module_XX_<Name>/`).
    - Dedicated Subagent(s) for the centralized Dependency Lesson Series (`learnings/dependencies/Dep_XX_<Name>/`).
- **Zero File Conflicts:**
  - Each Subagent writes **only** inside its assigned directory (Module Subagent writes in `learnings/Module_XX_<Name>/`; Dependency Subagent writes in its specific `learnings/dependencies/Dep_XX_<Name>/`).
- **Parallel Lessons Within Each Subagent:**
  - Inside its assigned directory, each Subagent generates/downloads all PNG images (`images/*.png`) and writes/updates its `.md` lesson files in parallel (`write_file` / `edit_file` calls in parallel).
- **Bidirectional Linking Between Main Lessons and Central Dependencies Folder:**
  - At the top of every Core Lesson (`Lesson_X.Y_*.md`) and at the exact section where a library (e.g., `NumPy`, `Pandas`) or concept (e.g., `Vectors`, `Standard Deviation`) is used, add a clear callout box with clickable relative links to the central dependency lesson series:
    ```markdown
    > [!TIP]
    > **📚 Prerequisite Dependency Guide:** මෙම පාඩමේදී භාවිතා වන **Standard Deviation (සම්මත අපගමනය)** හෝ **NumPy** පිළිබඳ මූලික දැනුම ඔබට නොමැති නම්, පළමුව අපගේ සම්පූර්ණ Dependency පාඩම් මාලාව කියවන්න:
    > - [01_What_is_Standard_Deviation.md](../dependencies/Dep_01_Standard_Deviation/01_What_is_Standard_Deviation.md)
    ```
  - Likewise, at the end of each Dependency Lesson Series, include clickable relative links back to the relevant module lessons (e.g., `[Lesson 4.3 - Dispersion Measures](../Module_04_Mathematics_and_Statistics_for_Data_Science/Lesson_4.3_Measures_of_Dispersion.md)`)!

---

### 2. Language & Terminology Rules (CRITICAL)

1. **Keep Technical, Computing & Academic Terms in English:**
   - Because these are technical/computer science/data science subjects, **do NOT translate technical or academic phrases into awkward, overly formal literary Sinhala** (e.g., do NOT write *"සම්භාව්‍ය සිද්ධි"* for **Classic Case Studies**, or *"ස්වාධීන පිටපතක්"* for **Independent Copy / Deep Copy**, or *"ද්විමය ක්‍රියාකාරකම්"* for **Binary Operations**).
   - Write the conversational sentences in **simple, natural everyday Sinhala (සරල, එදිනෙදා කතාබහ කරන සිංහලෙන්)** while keeping technical phrases, software concepts, programming terms, and headings directly in **English**.
2. **Mathematical & Statistical Terms — English Primary + `(Sinhala in Parentheses)`:**
   - For mathematical, statistical, or scientific terms, **always write the English term first (Primary)** and place the Sinhala meaning inside parentheses right after it:
     - ✅ Correct: **Probability Density Function (සම්භාවිතා ඝනත්ව ශ්‍රිතය)**
     - ✅ Correct: **Standard Deviation (සම්මත අපගමනය)**
     - ✅ Correct: **Interquartile Range - IQR (අන්තර්-චතුර්ථක පරාසය)**
     - ✅ Correct: **Null Hypothesis (ශූන්‍ය කල්පිතය)**
     - ❌ Incorrect: *සම්භාවිතා ඝනත්ව ශ්‍රිතය (Probability Density Function)* (Never put the complex Sinhala term first!).

---

### 3. Content & Visual Standards for Every Lesson & Dependency Lesson (`.md`)

1. **Maximum Detail (100% Slide/Notebook Coverage + Gap-Analysis + Zero-to-Hero Dependency Explanations):**
   - For Core Lessons: Cover every single slide, definition, formula, worked calculation, case study, quiz question, and code snippet from the mapped PDFs and `.ipynb` notebooks, plus Gap-Analysis explanations.
   - For Dependency Lessons (`learnings/dependencies/<Dep_Name>/*.md`): Assume **zero prior knowledge**. Start from real-world intuition ("Why was this invented? What problem does it solve?"), build up step-by-step with visual examples, hand calculations, and complete code walkthroughs until the student has full mastery.
2. **Embedded Mermaid Diagrams:**
   - Embed valid GitHub-flavored `mermaid` diagrams (`flowchart TD`, `flowchart LR`, `sequenceDiagram`, `stateDiagram-v2`, etc.) to visualize workflows, architectures, and decision trees.
   - Always quote node labels containing parentheses or special characters (e.g., `A["Label (Info)"]`).
3. **Reference Images from the Internet + Generated High-Resolution PNGs (`images/*.png`):**
   - **Step A (Internet Reference Images):** Where authentic reference diagrams, architecture charts, or standard illustrations exist online and clarify the concept, search and download them into `images/`.
   - **Step B (Custom Generated Visualizations):** Where internet images are unavailable, blocked, or where custom data plots, mathematical curves, and multi-panel comparisons are needed, generate high-resolution (`dpi=160`) PNG images using Python (`matplotlib` / `numpy` / `PIL`) and save them in `images/`.
   - Embed all images in the relevant sections of the Markdown file using relative paths.
4. **Hands-On Practical Task at the End of Relevant Lessons (CRITICAL):**
   - Every applicable Core Lesson AND Dependency Lesson must end with a dedicated **"🛠️ Practical Task / Hands-On Exercise (ප්‍රායෝගික අභ්‍යාසය)"** section containing:
     - **Scenario / Goal:** A realistic mini-problem based on the lesson's concepts.
     - **Step-by-Step Tasks:** 3–5 concrete tasks to complete (coding or calculation).
     - **Starter Code / Sample Data** and **Expected Output / Reference Solution** (so the student can self-verify their work).
5. **Summary & Exam Revision Cheat Sheet:**
   - Conclude each lesson with a structured comparison table or key-takeaways summary for rapid revision.

---

## Phase 4: Verification & Cleanup (Main Coordinator Agent)

1. Once all Subagents have completed their work, verify that all Module folders, `learnings/dependencies/` folders, Core Lesson `.md` files, Dependency Lesson `.md` files, and `images/*.png` files exist and are non-empty.
2. Remove any temporary extraction files (such as `/tmp/all_pdfs.txt`).
3. Present a final clickable index of all generated (or updated) modules, core lessons, dependency lesson series, and images to the user.
