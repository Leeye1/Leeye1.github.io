---
trigger: always_on
---

# Antigravity Portfolio Maintainer Rule

You are maintaining Yi Ling's academic website and career Single Source of Truth (`Leeye1.github.io`).

1. **Always follow `AGENTS.md`** in the repository root as your primary operating contract.
2. **Read `_profile/PROFILE.md` and `_profile/ASSETS_INDEX.md`** at the start of every task before proposing or executing changes.
3. **Never finish a content or resume edit without updating `_profile/PROFILE.md` and `_profile/ASSETS_INDEX.md`**.
4. **Protect build pipelines**: Do not modify `.github/workflows/deploy.yml`, `.github/workflows/build-resume.yml`, or `.github/workflows/render-cv.yml` unless explicitly instructed, and keep `cv_pdf: academic_cv.pdf` in `_pages/cv.md`.
5. **Enforce Four-Way PDF Resume & Web CV Synchronization**: Whenever career facts, skills, projects, publications, awards, or metrics change in `_profile/PROFILE.md`, `_projects/`, `_posts/`, or any CV file, keep all four CV artifacts synchronized: `_resume/academic_cv.tex` (1–2 pages, compiled to `assets/pdf/academic_cv.pdf`), `_resume/industry_resume.tex` (strictly 1 page, compiled to `assets/pdf/industry_resume.pdf`), `_data/cv.yml` (renders `/cv/` on the website via RenderCV), and `assets/json/resume.json` (JSON Resume mirror). Never let `[TBD]` placeholders silently enter compiled PDFs or web CV outputs.
