# Admin & Resources — Workspace Guide

When working inside this subfolder (even if opened as the workspace root in Claude Code or Antigravity), **always follow the repository-wide rules in `../CLAUDE.md`** (and `00-Admin-and-Resources/General-Templates/master_s_degree_folder_structure_guide.md`).

## Subfolder Structure
- `Academic-Calendar/` — Official KU MSc intake calendar
- `Admin-and-Receipts/` — Receipts & raw archives (`*.zip` git-ignored)
- `General-Templates/` — Registration templates, folder structure & gitignore guides
- `Syllabus-and-Handbooks/` — Course handbook and `CI*` module descriptors

## Key Rules
- Keep materials, recordings (`02-Recordings/` / `06-Recordings/`), code, assignments (`Brief-and-Rubric/`, `Work-In-Progress/`, `Final-Submission/`), and Markdown notes strictly separated.
- **Never commit/push** recordings, `*.csv`, `*.zip`, `*.gz`, `*.gzip`, `.venv/`, or PDFs > 10 MB.
- Use `YYYY-MM-DD_` prefixes for dated lectures, recordings, and meeting notes.
