# Master's Degree Folder Structure & Organization Guide

A clean, scalable directory architecture for your **MSc in Artificial Intelligence** keeps course deliverables, heavy media files, code repositories, and synthesized study notes separate while maintaining chronological order via zero-padded prefixes.

---

## Root Directory Architecture

```text
MSc-Artificial-Intelligence/
├── .gitignore
├── README.md
├── 00-Admin-and-Resources/
│   ├── Syllabus-and-Handbooks/
│   ├── Academic-Calendar/
│   └── General-Templates/              # IEEE/APA LaTeX templates, cover sheets
├── 01-Modules/
│   ├── 01-Applied-Data-Programming/
│   │   ├── 01-Materials/               # Lecture slides, reading lists, datasets
│   │   ├── 02-Recordings/              # Recorded lectures & lab sessions (Git-ignored)
│   │   ├── 03-Labs-and-Code/           # Jupyter notebooks, Python scripts
│   │   ├── 04-Assignments/
│   │   │   ├── 01-CW1-Data-Pipeline/
│   │   │   │   ├── Brief-and-Rubric/
│   │   │   │   ├── Work-In-Progress/
│   │   │   │   └── Final-Submission/
│   │   │   └── 02-CW2-Analysis/
│   │   └── 05-Learnings-and-Notes/     # Markdown summaries, flashcards, exam prep
│   ├── 02-AI-Ethics-and-Regulation/
│   │   ├── 01-Materials/
│   │   ├── 02-Recordings/
│   │   ├── 03-Assignments/
│   │   │   └── 01-Group-Presentation/  # Slide decks, speaker scripts, references
│   │   └── 04-Learnings-and-Notes/
│   └── 03-[Next-Module-Name]/
├── 02-Dissertation/
│   ├── 01-Proposal-and-Ethics/         # Research proposal, ethics approval forms
│   ├── 02-Literature-Review/
│   │   ├── Papers-PDF/
│   │   └── Synthesis-Matrix/
│   ├── 03-Implementation/              # Core dissertation codebase & experiments
│   ├── 04-Data-and-Evaluations/        # Benchmarks, logs, test results
│   └── 05-Thesis-Drafts/               # Versioned chapters & final manuscript
└── 03-Cross-Module-Learnings/
    ├── Math-and-Stats-Foundations/
    ├── Research-Methodology/
    └── Prompts-and-AI-Workflows/
```

---

## Naming & Storage Conventions

1. **Date-First Naming for Chronological Files**
   Prefix lectures, recordings, and meeting notes with `YYYY-MM-DD` so your file manager sorts them automatically:
   * `2026-11-14_Lecture-05_Transformers.mp4`
   * `2026-11-14_Lecture-05_Slides.pdf`

2. **Isolate Heavy Media (`02-Recordings`)**
   Keeping video files in a dedicated subfolder makes it effortless to exclude them from GitHub (via `.gitignore`) and cloud sync quotas while keeping your code, assignments, and Markdown notes safely backed up.

3. **Separate `Work-In-Progress` from `Final-Submission`**
   Inside every assignment folder, keep raw drafts, scratch scripts, and test outputs inside `Work-In-Progress/`. Place only the exact zipped archive or PDF uploaded to your university portal inside `Final-Submission/` using the required naming convention (e.g., `StudentID_ModuleCode_CW1.pdf`).

4. **Track Empty Folders in Git with `.gitkeep`**
   Git ignores empty directories by default. If you want to push the clean skeleton structure to GitHub before adding files, place a blank `.gitkeep` file inside empty subdirectories.

5. **Markdown for `05-Learnings-and-Notes`**
   Store personal study notes in plain `.md` files (compatible with Obsidian, VS Code, or GitHub's web viewer) so you can easily search across all modules or feed them into local RAG tools when revising.

---

## Quick Setup Script (macOS / Linux)

Run the following command in your terminal inside your root directory to scaffold the folders automatically:

```bash
mkdir -p MSc-Artificial-Intelligence/{00-Admin-and-Resources/{Syllabus-and-Handbooks,Academic-Calendar,General-Templates},01-Modules/01-Module-Template/{01-Materials,02-Recordings,03-Labs-and-Code,04-Assignments/01-CW1/{Brief-and-Rubric,Work-In-Progress,Final-Submission},05-Learnings-and-Notes},02-Dissertation/{01-Proposal-and-Ethics,02-Literature-Review/{Papers-PDF,Synthesis-Matrix},03-Implementation,04-Data-and-Evaluations,05-Thesis-Drafts},03-Cross-Module-Learnings/{Math-and-Stats-Foundations,Research-Methodology,Prompts-and-AI-Workflows}}
```