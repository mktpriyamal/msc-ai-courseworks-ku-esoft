# CLAUDE.md

This file provides guidance to Claude Code (and other AI assistants) when working across the root and subfolders of the **MSC_ARTIFICIAL_INTELLIGANCE** repository.

## Repository Overview

This repository stores coursework, lecture materials, Jupyter notebooks, study notes, and dissertation artifacts for the **MSc in Artificial Intelligence (Kingston University / ESOFT)**.

> **Scope Rule:** Only MSc AI modules (`01`–`04`), dissertation (`CI7000`), admin resources, and cross-module self-study belong in this repository. Modules from other MSc programs are stored separately outside this repo in `../Other-MSc-Programs/`.

---

## Directory Architecture

```text
MSC_ARTIFICIAL_INTELLIGANCE/
├── .gitignore
├── CLAUDE.md
├── readme.md
├── 00-Admin-and-Resources/
│   ├── Academic-Calendar/              # Official KU MSc intake calendar
│   ├── Admin-and-Receipts/             # Payment receipts & raw archives (zip files git-ignored)
│   ├── General-Templates/              # Project registration template, folder structure & gitignore guides
│   └── Syllabus-and-Handbooks/         # C4 MSc AI handbook, CI* module descriptors, delivery schedule
├── 01-Modules/
│   ├── 01-Applied-Data-Programming/    # CI7340
│   │   ├── 01-Materials/               # Lecture PDFs, syllabus, datasets, prompt/skill guides
│   │   ├── 02-Recordings/              # Video/audio recordings (GIT-IGNORED)
│   │   ├── 03-Labs-and-Code/           # Jupyter notebooks (.ipynb), Python scripts, notebook.sh
│   │   ├── 04-Assignments/
│   │   │   └── 01-CW1-Group-Assignment/
│   │   │       ├── Brief-and-Rubric/   # Assignment brief PDF
│   │   │       ├── Work-In-Progress/   # Drafts, docs, ADP-CW01-Group-17 (embedded git repo)
│   │   │       └── Final-Submission/   # Final uploaded deliverable only
│   │   └── 05-Learnings-and-Notes/     # Module_01..06 Sinhala/English lessons & dependencies/
│   ├── 02-Ethics-and-Regulation-of-AI/ # CI7522
│   │   ├── 01-Materials/               # Lecture PDFs, case studies, Ethics_and_Regulation_of_AI_Syllabus.md
│   │   ├── 02-Recordings/              # Video & ElevenLabs audio (GIT-IGNORED)
│   │   ├── 03-Assignments/
│   │   │   └── 01-Group-Presentation/  # Slides (.pptx/.pdf) and transcript.md
│   │   └── 04-Learnings-and-Notes/     # Synthesized study notes
│   ├── 03-Big-Data-and-Data-Mining/    # CI7524
│   │   ├── 01-Materials/               # Big_Data_and_Data_Mining_Syllabus.md, practice CSV, lecture slides
│   │   ├── 02-Recordings/              # Video recordings (GIT-IGNORED)
│   │   ├── 03-Labs-and-Code/
│   │   ├── 04-Assignments/
│   │   │   └── 01-CW1/
│   │   │       ├── Brief-and-Rubric/   # CI7524_Assessment_2025_6v2.docx
│   │   │       ├── Work-In-Progress/
│   │   │       └── Final-Submission/
│   │   └── 05-Learnings-and-Notes/     # Synthesized study notes
│   └── 04-Data-Analytics-and-Data-Visualization/ # CI7330
│       ├── 01-Materials/               # CI7330 Lecture 1–9 PDFs
│       ├── 02-Recordings/              # Video recordings (GIT-IGNORED)
│       ├── 03-Labs-and-Code/           # data_analytics_complete_demo (1).ipynb
│       ├── 04-Assignments/
│       └── 05-Learnings-and-Notes/
├── 02-Dissertation/                    # CI7000 Project Dissertation
│   ├── 01-Proposal-and-Ethics/         # Project proposals, registration forms, _archive/
│   ├── 02-Literature-Review/
│   │   ├── Papers-PDF/
│   │   └── Synthesis-Matrix/           # Background_Research markdowns (00_README_Index.md .. 13_Dataset_Download_Sources.md)
│   ├── 03-Implementation/
│   ├── 04-Data-and-Evaluations/
│   ├── 05-Thesis-Drafts/
│   └── 06-Recordings/                  # Topic selection & supervisor recordings (GIT-IGNORED)
└── 03-Cross-Module-Learnings/
    ├── Math-and-Stats-Foundations/
    ├── Research-Methodology/
    ├── Prompts-and-AI-Workflows/
    └── SELF-STUDY/                     # Complete courses: geopandas, MatPlotLib, NumPy, pandas, seaborn
```

---

## Working Conventions & Rules

1. **Follow the Folder Structure Guide**
   - Reference `00-Admin-and-Resources/General-Templates/master_s_degree_folder_structure_guide.md` when adding new modules, assignments, or dissertation artifacts.
   - Keep `01-Materials/` (read-only lecture inputs), `02-Recordings/` (media), `03-Labs-and-Code/` (executable code/notebooks), `04-Assignments/` (`Brief-and-Rubric/`, `Work-In-Progress/`, `Final-Submission/`), and `05-Learnings-and-Notes/` (Markdown study notes) strictly separated.

2. **Chronological Naming**
   - Prefix dated lectures, recordings, and meeting notes with `YYYY-MM-DD_` (e.g., `2026-11-14_Lecture-05_Slides.pdf`).

3. **Empty Directories**
   - Place a `.gitkeep` file inside any intentionally empty directory you want tracked in Git (do **not** add `.gitkeep` inside `02-Recordings/` or `06-Recordings/`).

4. **Module Syllabi & Study Notes**
   - Each active module has a syllabus markdown in `01-Materials/` (e.g., `Applied_Data_Programming_Syllabus.md`, `Ethics_and_Regulation_of_AI_Syllabus.md`, `Big_Data_and_Data_Mining_Syllabus.md`). Check the syllabus before generating or updating lessons in `05-Learnings-and-Notes/` (or `04-Learnings-and-Notes/`).
   - Shared Python/DS library courses live in `03-Cross-Module-Learnings/SELF-STUDY/` (`NumPy`, `pandas`, `MatPlotLib`, `seaborn`, `geopandas`).

5. **Dissertation Workflow (`02-Dissertation/`)**
   - Active proposals and signed registration forms are in `01-Proposal-and-Ethics/`.
   - Literature synthesis and dataset research notes are indexed in `02-Literature-Review/Synthesis-Matrix/00_README_Index.md`.

---

## Git & `.gitignore` Guardrails

**Never commit or push:**
- Recordings (`**/02-Recordings/`, `**/06-Recordings/`, `*.mp4`, `*.mkv`, `*.mov`, `*.avi`, `*.webm`, `*.mp3`, `*.wav`, `*.m4a`)
- Datasets & model weights (`*.csv`, `*.tsv`, `*.parquet`, `*.feather`, `*.h5`, `*.pkl`, `*.pt`, `*.pth`, `*.onnx`, `*.safetensors`, `*.bin`, `*.sqlite`, `*.db`)
- Archives (`*.zip`, `*.gz`, `*.gzip`, `*.tar`, `*.tar.gz`, `*.tgz`, `*.7z`, `*.rar`) — including inside `Final-Submission/`
- Python environments & checkpoints (`.venv/`, `venv/`, `env/`, `__pycache__/`, `.ipynb_checkpoints/`)
- Large PDFs (> 10 MB): keep oversized textbooks/PDFs out of Git by adding their path to `.gitignore` if needed
- IDE/agent metadata (`.idea/`, `.vscode/`, `.claude/`, `.agents/`, `.playwright-mcp/`)

### Notes for Local Tooling
- **Mounted Drive Ownership:** This workspace resides on `/mnt/D/`. If Git reports `detected dubious ownership`, run Git with `-c safe.directory='*'` or configure `safe.directory`.
- **Embedded Repository:** `01-Modules/01-Applied-Data-Programming/04-Assignments/01-CW1-Group-Assignment/Work-In-Progress/ADP-CW01-Group-17` has its own `.git` directory. Manage commits inside that folder directly when working on CW1 Group 17 code.
- **Jupyter Environment:** `01-Modules/01-Applied-Data-Programming/03-Labs-and-Code/notebook.sh` activates `myenv/bin/activate` and launches `jupyter notebook`.

---

## Student & Author Profile (Never Ask Again)

Use these details automatically whenever filling headers, cover sheets, registration forms, git commits, or document metadata—do **not** ask the user for them again:
- **Full Name (Formal):** Mahamada Kalapuwage Thisara Priyamal
- **Preferred / Author Name:** Thisara Priyamal
- **Kingston University Student ID:** `K2703519`
- **ESOFT ID Number:** `E311976`
- **Email:** `k.thisara@gmail.com`
- **GitHub Username:** `mktpriyamal`

---

## Document, Authorship & Commit Rules

1. **Documents Always in English Markdown (`.md`)**
   - When creating any formal document (reports, assignments, proposals, briefs, documentation), always write it in **Markdown (`.md`) format** and in **English**.
   - *(Note: Interactive chat explanations and `discussion/` study Q&As use simple spoken Sinhala as defined below, whereas formal documents are always English Markdown.)*

2. **Strictly No AI Co-Author Anywhere**
   - **Never** add Claude, Gemini, Antigravity, or any AI agent as `Co-Authored-By`, co-author, or contributor in git commits, document frontmatter, cover pages, or anywhere else.
   - Always use the user's name (`Thisara Priyamal` / `Mahamada Kalapuwage Thisara Priyamal` / `mktpriyamal <k.thisara@gmail.com>`) as the sole author.

---

## Teaching, Explanation & `discussion/` Cache Rules

Whenever the user asks a question or asks to explain any concept from the root or **any subfolder** of this repository, **always** follow this workflow:

1. **Check `discussion/` Cache First (Save Tokens)**
   - Before doing deep research or generating a long answer, check `discussion/INDEX.md` and existing `.md` files in `discussion/`.
   - **If the question/topic was already answered:** Do **not** waste tokens regenerating it. Point directly to the existing file in `discussion/` and summarize/present its saved explanation.

2. **100% Web Fact-Checking + Local Lessons**
   - Always **search the web** and **100% fact-check** every claim against authoritative sources alongside local repo materials (`01-Modules/*/01-Materials/`, `05-Learnings-and-Notes/` or `04-Learnings-and-Notes/`, `03-Cross-Module-Learnings/SELF-STUDY/`, `02-Dissertation/`).
   - Provide **only verified, true answers**—never guess, extrapolate, or state unverified facts.

3. **Grade-5 Simplicity + Simple Spoken Sinhala (Teacher Style)**
   - Explain every concept so simply that **even a Grade 5 student can understand it**—use everyday Sri Lankan analogies and step-by-step intuition before technical details.
   - Write explanations in **simple, natural spoken Sinhala (සරල කතා කරන සිංහලෙන්)** in a warm, encouraging tone—just like a good teacher talking to a student. Keep key English technical terms in parentheses so the student learns the exact academic/industry terminology too.

4. **Always Include Diagrams & Visuals**
   - Use **Mermaid diagrams** (`flowchart`, `sequenceDiagram`, `mindmap`, etc.) to visualize processes, architectures, and relationships.
   - Reference or embed relevant **images** from the repository (e.g., `images/*.png` inside `learnings/` or `SELF-STUDY/`) or generate helpful diagrams/visuals whenever they make the explanation clearer.

5. **Save New Q&As into `discussion/`**
   - For every newly answered question (from root or any subfolder), save the full Q&A into `discussion/YYYY-MM-DD_<topic-slug>.md` (include the question, simple Sinhala teacher-style explanation, Mermaid diagrams/image links, and source references).
   - Add a new row to `discussion/INDEX.md` so future questions on the same topic can reuse it immediately.
