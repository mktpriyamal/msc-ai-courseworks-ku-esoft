# CI7000 Project Dissertation — Workspace Guide

When working inside this subfolder (even if opened as the workspace root in Claude Code or Antigravity), **always follow the repository-wide rules in `../CLAUDE.md`** (and `00-Admin-and-Resources/General-Templates/master_s_degree_folder_structure_guide.md`).

## Subfolder Structure
- `01-Proposal-and-Ethics/` — Proposals, signed registration forms, `_archive/`
- `02-Literature-Review/` — `Papers-PDF/` and `Synthesis-Matrix/` (indexed in `00_README_Index.md`)
- `03-Implementation/` — Core codebase & experiments
- `04-Data-and-Evaluations/` — Benchmarks, logs, test results (`*.csv` git-ignored)
- `05-Thesis-Drafts/` — Versioned chapters & manuscript
- `06-Recordings/` — Meeting recordings (git-ignored)

## Key Rules
- Keep materials, recordings (`02-Recordings/` / `06-Recordings/`), code, assignments (`Brief-and-Rubric/`, `Work-In-Progress/`, `Final-Submission/`), and Markdown notes strictly separated.
- **Never commit/push** recordings, `*.csv`, `*.zip`, `*.gz`, `*.gzip`, `.venv/`, or PDFs > 10 MB.
- Use `YYYY-MM-DD_` prefixes for dated lectures, recordings, and meeting notes.
