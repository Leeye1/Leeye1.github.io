---
description: Synchronize dual LaTeX resumes (_resume/academic_cv.tex and _resume/industry_resume.tex) with _profile/PROFILE.md.
---

1. Read `_profile/PROFILE.md`, `_resume/academic_cv.tex`, and `_resume/industry_resume.tex`.
2. Align both `.tex` files with the latest verified facts in `_profile/PROFILE.md`:
   - `academic_cv.tex` (1–2 pages): Prioritize `Research Interests`, formal/architectural modeling depth, and reproducible research artifacts.
   - `industry_resume.tex` (strictly 1 page): Prioritize concise engineering impact bullets (`Action + Tech Stack + Quantified Metric`) and hands-on hardware/embedded software delivery.
3. Ensure no `[TBD]` placeholders are accidentally compiled into final PDFs without warning the user.
4. Update `_profile/PROFILE.md` (`Changelog`) and `_profile/ASSETS_INDEX.md` to record the resume revision.