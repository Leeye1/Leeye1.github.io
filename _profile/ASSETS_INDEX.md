# ASSETS_INDEX.md — Repository & Site Asset Inventory

_Last Updated: 2026-12-03_

## 1. Core Control & Profile Files (Excluded from Jekyll Build)

- `AGENTS.md` — Universal agent operating protocol and guardrails.
- `.agents/rules/portfolio-maintainer.md` — Antigravity Always-On rule binding `AGENTS.md`.
- `.agent/workflows/update-content.md` — Workflow for adding/updating content + syncing SSOT.
- `.agent/workflows/sync-resume.md` — Workflow for syncing dual LaTeX resumes.
- `.agent/workflows/audit-site.md` — Workflow for template cleanup and portfolio audits.
- `_profile/PROFILE.md` — Structured candidate profile, metrics, and gap radar.
- `_profile/ASSETS_INDEX.md` — This asset inventory.

## 2. Public Website Pages (`_pages/`)

- `_pages/about.md` — Main landing page (`https://leeye1.github.io/`). **Status**: Rewritten for PhD positioning (`latest_posts: false`, `selected_papers: true`).
- `_pages/projects.md` — Projects showcase page (`nav: true`, `nav_order: 2`). **Status**: Active (`title: Projects`); `studymate-pomodoro.md` removed; pending addition of RISC-V superscalar pipeline project and architecture diagrams.
- `_pages/cv.md` — CV viewer page (`nav: true`, `nav_order: 3`, `cv_pdf: academic_cv.pdf`). **Status**: Active; `cv_pdf` double-prefix fixed; `_data/cv.yml` and `assets/json/resume.json` synced.
- `_pages/blog.md` — Notes/Blog page (`nav: false`, `/blog/`). **Status**: Retained with `nav: false` and cleared demo tags; awaiting first real technical note before enabling in navbar.
- `_pages/repositories.md` — GitHub Repositories page (`nav: false`, `/repositories/`). **Status**: Retained with `nav: false` for direct linking (`_data/repositories.yml`).
- `_pages/publications.md` — Publications page (`nav: false`, `/publications/`). **Status**: Retained with `nav: false`; `_bibliography/papers.bib` contains `ling2026natech`.
- `_pages/404.md` — Not-found fallback page.
- _Removed template pages_: `books.md`, `dropdown.md`, `news.md`, `plugins.md`, `teaching.md`.

## 3. Dual-Track LaTeX Resumes (`_resume/` -> `assets/pdf/`)

- `_resume/academic_cv.tex` -> `assets/pdf/academic_cv.pdf` (PhD track, 1–2 pages). **Status**: Synced (removed `StudyMate Pomodoro Clock`); awaiting `[TBD]` metrics.
- `_resume/industry_resume.tex` -> `assets/pdf/industry_resume.pdf` (Industry track, 1 page). **Status**: Synced (`Sichuan University — B.Sc. in Electrical and Computer Engineering`); compiled PDF updates via GitHub Actions on push to `_resume/**`.

## 4. Projects, Bibliography & Notes (`_projects/`, `_bibliography/`, `_posts/`)

- `_projects/underwater-robotics.md` — Underwater Robotics Software Integration (KTH Robotics Society Submarine Team).
- `_projects/aquaculture-control.md` — Closed-Loop Jellyfish Tank System (B.Sc. thesis, ESP32-S3).
- `_projects/pim-architecture.md` — Processing-in-Memory Computer Architecture (`gem5`).
- `_projects/rcore-os.md` — rCore Operating System (Rust / RISC-V / `QEMU`).
- `_projects/waste-classification.md` — Intelligent Waste Classification Bin (STM32 / Raspberry Pi).
- `_bibliography/papers.bib` — Contains `ling2026natech` (JLPPI 2026).
- `_posts/` — Cleaned of all 33 `al-folio` template demo posts; empty pending first technical note.
- `_news/`, `_books/`, `_teachings/`, `_data/featured_plugins.yml`, sample `assets/` — Template leftovers removed (`_data/coauthors.yml` and `_data/venues.yml` reset to `{}`).

## 5. External Repositories

- `https://github.com/Leeye1/Leeye1.github.io` — Main website & SSOT repository.
- `https://github.com/Leeye1/jellyfish-esp32` — Closed-loop smart aquaculture ESP32-S3 firmware.
- `https://github.com/Leeye1/Mini_Kernel` — Kernel repository listed in `_data/repositories.yml`.
- `https://github.com/Leeye1/Time-Countdown-App` — Legacy Python desktop utility (excluded from academic spotlight).
