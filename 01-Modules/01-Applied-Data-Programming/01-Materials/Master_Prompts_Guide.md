# Master Prompts Guide (`msc-sinhala-lesson-generator`)

This file contains the 3 ready-to-use Master Prompts for generating, updating, and upgrading MSc course lessons (including **Zero-to-Hero Dependency Lesson Series** organized centrally inside the main `learnings/dependencies/` folder for every external library or foundational concept) using the [SKILL.md](file:///mnt/D/DOCUMENTS/MSC/Material/Applied%20Data%20Programming/SKILL.md) (`msc-sinhala-lesson-generator`) multi-agent workflow.

> **Tip:** Prefix any prompt below with `/goal ` or `/teamwork ` if you want the agent team to run non-stop until every module, core lesson, and dependency lesson series is 100% completed.

---

## 🅰️ Master Prompt 1: Initial Run (Start a New Subject from Scratch — Mode A)
*Use this when opening a new MSc subject folder for the first time.*

```text
Use the `msc-sinhala-lesson-generator` skill (Mode A) to inspect all lecture PDFs, notebooks, and files in this folder, perform a curriculum and dependency gap analysis, and create the English Master Syllabus grouped by logical modules and centralized dependencies. Then spawn parallel Subagents (dedicated Subagents for each Module and for `learnings/dependencies/`) to generate all Sinhala blog lessons in `learnings/` AND complete Zero-to-Hero Dependency Lesson Series centrally inside `learnings/dependencies/` in parallel, following all rules for English-first technical/mathematical terms, bidirectional dependency links, Mermaid diagrams, reference/generated PNG images, and hands-on practical tasks.
```

### With `/goal` (Uninterrupted Multi-Agent Full Run):
```text
/goal Use the `msc-sinhala-lesson-generator` skill (Mode A) to inspect all lecture PDFs, notebooks, and files in this folder, perform a curriculum and dependency gap analysis, and create the English Master Syllabus grouped by logical modules and centralized dependencies. Then spawn parallel Subagents (dedicated Subagents for each Module and for `learnings/dependencies/`) to generate all Sinhala blog lessons in `learnings/` AND complete Zero-to-Hero Dependency Lesson Series centrally inside `learnings/dependencies/` in parallel, following all rules for English-first technical/mathematical terms, bidirectional dependency links, Mermaid diagrams, reference/generated PNG images, and hands-on practical tasks.
```

---

## 🅱️ Master Prompt 2: Incremental Update (When New Lecture PDFs/Files Are Added — Mode B)
*Use this when you add new future lecture PDFs, Jupyter notebooks, or datasets into an existing subject folder.*

```text
I have added new lecture files to this folder. Use the `msc-sinhala-lesson-generator` skill (Mode B - Incremental Update) to compare the workspace files against the existing syllabus and `learnings/` directory, identify all unused PDFs/notebooks, missing lessons, and new library/concept dependencies, update the Master Syllabus with a gap analysis, and spawn parallel Subagents to generate only the new modules, lessons, and centralized dependency series inside `learnings/dependencies/`.
```

### With `/goal` (Uninterrupted Incremental Run):
```text
/goal I have added new lecture files to this folder. Use the `msc-sinhala-lesson-generator` skill (Mode B - Incremental Update) to compare the workspace files against the existing syllabus and `learnings/` directory, identify all unused PDFs/notebooks, missing lessons, and new library/concept dependencies, update the Master Syllabus with a gap analysis, and spawn parallel Subagents to generate only the new modules, lessons, and centralized dependency series inside `learnings/dependencies/`.
```

---

## 🅲 Master Prompt 3: Audit, Gap-Fix & Dependency Series Upgrade (Upgrade Existing Lessons — Mode C)
*Use this to upgrade already-generated lessons in `learnings/` in parallel—creating dedicated `learnings/dependencies/` lesson series for libraries/concepts (like NumPy, Pandas, Vectors, Standard Deviation) in the main lessons folder, fixing technical terminology formatting, filling missing topic gaps, and adding end-of-lesson practical tasks.*

```text
Use the `msc-sinhala-lesson-generator` skill (Mode C - Audit & Gap-Fix Upgrade) and spawn parallel Subagents (one dedicated Subagent per Module from Module 1 to Module 6, plus dedicated Subagents for `learnings/dependencies/`) to audit and upgrade all existing lessons in `learnings/` in parallel. The agents must: (1) identify all external libraries (e.g., NumPy, Pandas, Matplotlib, SciPy) and foundational concepts (e.g., Vectors, Matrices, Standard Deviation, Normal Distribution, Hypothesis Testing) used across the course and create complete Zero-to-Hero Sinhala lesson series centrally inside `learnings/dependencies/<Dependency_Name>/` with relative bidirectional links (`../dependencies/`) from the main lessons, (2) fix awkward Sinhala technical translations to use English terms, (3) format all mathematical/statistical terms as `English Term (Sinhala meaning)`, (4) fill in any missing topic gaps from the slides, and (5) add a hands-on Practical Task with a reference solution at the end of every lesson.
```

### With `/goal` (Uninterrupted Multi-Agent Upgrade Run):
```text
/goal Use the `msc-sinhala-lesson-generator` skill (Mode C - Audit & Gap-Fix Upgrade) and spawn parallel Subagents (one dedicated Subagent per Module from Module 1 to Module 6, plus dedicated Subagents for `learnings/dependencies/`) to audit and upgrade all existing lessons in `learnings/` in parallel. The agents must: (1) identify all external libraries (e.g., NumPy, Pandas, Matplotlib, SciPy) and foundational concepts (e.g., Vectors, Matrices, Standard Deviation, Normal Distribution, Hypothesis Testing) used across the course and create complete Zero-to-Hero Sinhala lesson series centrally inside `learnings/dependencies/<Dependency_Name>/` with relative bidirectional links (`../dependencies/`) from the main lessons, (2) fix awkward Sinhala technical translations to use English terms, (3) format all mathematical/statistical terms as `English Term (Sinhala meaning)`, (4) fill in any missing topic gaps from the slides, and (5) add a hands-on Practical Task with a reference solution at the end of every lesson.
```
