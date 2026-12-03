# ASSETS_INDEX.md — Repository & Site Asset Inventory

*Last Updated: 2026-12-03*

## 1. Core Control & Profile Files (Excluded from Jekyll Build)
- `AGENTS.md` — Universal agent operating protocol and guardrails.
- `.agent/rules/portfolio-maintainer.md` — Antigravity Always-On rule binding `AGENTS.md`.
- `.agent/workflows/update-content.md` — Workflow for adding/updating content + syncing SSOT.
- `.agent/workflows/sync-resume.md` — Workflow for syncing dual LaTeX resumes.
- `.agent/workflows/audit-site.md` — Workflow for template cleanup and portfolio audits.
- `_profile/PROFILE.md` — Structured candidate profile, metrics, and gap radar.
- `_profile/ASSETS_INDEX.md` — This asset inventory.

## 2. Public Website Pages (`_pages/`)
- `_pages/about.md` — Main landing page (`https://leeye1.github.io/`). **Status**: Needs identity-focused rewrite (remove template clutter).
- `_pages/projects.md` — Projects showcase page. **Status**: Needs template sample cleanup and real project cards.
- `_pages/cv.md` — CV viewer page (`cv_pdf: academic_cv.pdf`). **Status**: Configured; verify `_data/cv.yml` has no sample leftovers.
- *Other template pages (`publications.md`, `blog.md`, `teaching.md`, `people.md`, `books.md`, `dropdown.md`)* — **Status**: Pending audit/hiding in `/audit-site`.

## 3. Dual-Track LaTeX Resumes (`_resume/` -> `assets/pdf/`)
- `_resume/academic_cv.tex` -> `assets/pdf/academic_cv.pdf` (PhD track, 1–2 pages). **Status**: Active baseline; awaiting `[TBD]` metrics.
- `_resume/industry_resume.tex` -> `assets/pdf/industry_resume.pdf` (Industry track, 1 page). **Status**: Active baseline; awaiting `[TBD]` metrics.

## 4. Projects & Notes (`_projects/`, `_posts/`)
- `_projects/` — **Status**: Pending replacement of `al-folio` sample projects with RISC-V Pipeline, Submarine ROS 2/BlueOS, and Smart Aquaculture systems.
- `_posts/` — **Status**: Pending removal of template sample posts; keep hidden until first technical note is published.

## 5. External Repositories
- `https://github.com/Leeye1/Leeye1.github.io` — Main website & SSOT repository.
- `https://github.com/Leeye1/Time-Countdown-App` — Legacy Python desktop utility (excluded from academic spotlight).