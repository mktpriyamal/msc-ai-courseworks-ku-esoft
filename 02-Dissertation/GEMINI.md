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

## Teaching, Spoken Sinhala & `discussion/` Rules
- **Check `../discussion/INDEX.md` first:** If the question was already answered, show the saved file in `../discussion/` instead of regenerating it (save tokens).
- **Sources:** Gather facts from both local lessons/materials in this repo and the web.
- **Style:** Explain so simply that a **Grade 5 student** can understand, using **simple spoken Sinhala (සරල කතා කරන සිංහලෙන්)** like a teacher talking to a student (keep key English technical terms in parentheses).
- **Visuals:** Always include clear **Mermaid diagrams** and relevant **images** (from repo `images/` or generated visuals).
- **Save Q&As:** Save every new question & answer to `../discussion/YYYY-MM-DD_<topic-slug>.md` and update `../discussion/INDEX.md`.

## Student Profile, Documents & Fact-Checking
- **Student Details (Never Ask Again):** Mahamada Kalapuwage Thisara Priyamal (`Thisara Priyamal`) | KU ID: `K2703519` | ESOFT ID: `E311976` | Email: `k.thisara@gmail.com` | GitHub: `mktpriyamal`
- **Documents:** Always create formal documents in **Markdown (`.md`) format** and in **English**.
- **No AI Co-Author:** Never put any AI agent as `Co-Authored-By` or co-author in documents, commits, or metadata—use `Thisara Priyamal` only.
- **100% Fact-Check:** Always search the web and 100% fact-check before answering; provide only verified, true answers.
