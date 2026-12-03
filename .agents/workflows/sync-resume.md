---
description: Synchronize dual LaTeX resumes (_resume/academic_cv.tex, _resume/industry_resume.tex) and web CV data (_data/cv.yml, assets/json/resume.json) with _profile/PROFILE.md.
---

1. Read `_profile/PROFILE.md`, `_resume/academic_cv.tex`, `_resume/industry_resume.tex`, `_data/cv.yml`, and `assets/json/resume.json`.
2. Align all four CV/resume artifacts with the latest verified facts in `_profile/PROFILE.md`:
   - `academic_cv.tex` (1–2 pages): Prioritize `Research Interests`, formal/architectural modeling depth, and reproducible research artifacts.
   - `industry_resume.tex` (strictly 1 page): Prioritize concise engineering impact bullets (`Action + Tech Stack + Quantified Metric`) and hands-on hardware/embedded software delivery.
   - `_data/cv.yml` and `assets/json/resume.json`: Keep web CV entries, skills, education, projects, and contact details consistent with `academic_cv.tex` and `_profile/PROFILE.md`.
3. Ensure no `[TBD]` placeholders are accidentally compiled into final PDFs without warning the user.
4. Update `_profile/PROFILE.md` (`## 8. Changelog`) and `_profile/ASSETS_INDEX.md` to record the resume revision.