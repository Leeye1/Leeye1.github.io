---
description: Add or update a project, technical note, or site section and automatically sync _profile/ SSOT and resumes.
---

1. Read `_profile/PROFILE.md` and `_profile/ASSETS_INDEX.md` to check current positioning, naming conventions, and existing assets.
2. Review the new material, experiment notes, or project details provided by the user.
   - Check against KTH academic integrity and KTH Robotics Society confidentiality boundaries in `AGENTS.md`.
   - Flag any missing quantitative metrics with `[TBD]` rather than guessing.
3. Create or update the target webpage file (`_projects/<slug>.md`, `_posts/YYYY-MM-DD-<slug>.md`, or `_pages/about.md`) in a calm, quantitative academic tone.
4. Update `_profile/PROFILE.md` (Skills, Projects & Research, Portfolio Gap Radar if a gap is closed, and `Changelog`).
5. Update `_profile/ASSETS_INDEX.md` with the new/modified file path and status.
6. Check if `_resume/academic_cv.tex` or `_resume/industry_resume.tex` should incorporate this update; if yes, propose or apply the sync while keeping `industry_resume.tex` strictly 1 page.
7. Summarize all modified files for user review before git commit/push.