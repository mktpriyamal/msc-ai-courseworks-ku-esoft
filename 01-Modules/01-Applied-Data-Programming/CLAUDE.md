# CI7340 Applied Data Programming — Workspace Guide

When working inside this subfolder (even if opened as the workspace root in Claude Code or Antigravity), **always follow the repository-wide rules in `../../CLAUDE.md`** (and `00-Admin-and-Resources/General-Templates/master_s_degree_folder_structure_guide.md`).

## Subfolder Structure
- `01-Materials/` — Lecture PDFs, `Applied_Data_Programming_Syllabus.md`, prompt/skill guides
- `02-Recordings/` — Recordings (git-ignored)
- `03-Labs-and-Code/` — Jupyter notebooks, Python scripts, `notebook.sh`
- `04-Assignments/01-CW1-Group-Assignment/` — `Brief-and-Rubric/`, `Work-In-Progress/` (contains embedded repo `ADP-CW01-Group-17`), `Final-Submission/`
- `05-Learnings-and-Notes/` — Module_01..06 lessons & `dependencies/`

## Key Rules
- Keep materials, recordings (`02-Recordings/` / `06-Recordings/`), code, assignments (`Brief-and-Rubric/`, `Work-In-Progress/`, `Final-Submission/`), and Markdown notes strictly separated.
- **Never commit/push** recordings, `*.csv`, `*.zip`, `*.gz`, `*.gzip`, `.venv/`, or PDFs > 10 MB.
- Use `YYYY-MM-DD_` prefixes for dated lectures, recordings, and meeting notes.
