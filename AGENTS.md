# Agent Guidelines — Yi Ling's Academic Portfolio & SSOT (`Leeye1.github.io`)

**This file is the authoritative entry point for all coding agents working in this repository.** Read it completely before making any change.

This repository (`https://github.com/Leeye1/Leeye1.github.io/`) is both:

1. **Yi Ling's live academic website** (`https://leeye1.github.io/`), built on **`al-folio` v1.x** (where runtime layouts, includes, Sass, and Liquid tags live in versioned gems under `al-org-dev`).
2. **The Single Source of Truth (SSOT)** for Yi Ling's structured academic background (`_profile/`), technical notes, project documentation, and dual-track LaTeX resumes (`_resume/`).

---

## 1. Mandatory Read-First & Sync-After-Edit Protocol

### Read-First (Before Any Task)

Before proposing or making any modification, you MUST read:

1. `_profile/PROFILE.md` — structured identity, research interests, education, project metrics (`[TBD]` where pending), skills, and gap radar.
2. `_profile/ASSETS_INDEX.md` — current inventory of website pages, projects, notes, and compiled resume PDFs.

### Sync-After-Edit (Mandatory Loop)

Whenever you add, modify, or delete content in `_pages/`, `_projects/`, `_posts/`, `_bibliography/`, `_data/`, or `_resume/`:

1. **Update `_profile/PROFILE.md`**: Sync any new skills, project outcomes, metrics, or positioning updates, and append a dated entry (`YYYY-MM-DD`) to `## Changelog`.
2. **Update `_profile/ASSETS_INDEX.md`**: Reflect all added, modified, or removed assets.
3. **Verify Cross-Consistency (Four-Way CV & Site Sync)**: Ensure `_pages/about.md`, the LaTeX resumes (`_resume/academic_cv.tex`, `_resume/industry_resume.tex`), and the web CV data sources (`_data/cv.yml`, `assets/json/resume.json`) remain consistent with `_profile/PROFILE.md` whenever skills, projects, metrics, publications, or positioning change.

---

## 2. Route Your Change (User Site + `al-folio` v1.x Architecture)

| Your Change                                                | Target Path in This Repo                                                                                |
| :--------------------------------------------------------- | :------------------------------------------------------------------------------------------------------ |
| Personal background, metrics, gap radar, changelog         | `_profile/PROFILE.md` and `_profile/ASSETS_INDEX.md`                                                    |
| Agent rules & Antigravity workflows                        | `AGENTS.md` and `.agents/rules/`, `.agents/workflows/`                                                  |
| Landing page, CV wrapper, navigation pages                 | `_pages/` (`about.md`, `projects.md`, `cv.md`, etc.)                                                    |
| Featured engineering/research projects & tech notes        | `_projects/` and `_posts/`                                                                              |
| Bibliography & structured site data                        | `_bibliography/papers.bib` and `_data/`                                                                 |
| Dual-track LaTeX resumes & web CV data                     | `_resume/academic_cv.tex`, `_resume/industry_resume.tex`, `_data/cv.yml`, and `assets/json/resume.json` |
| Dependency pin, plugin activation, feature flag, `exclude` | `Gemfile` **and** `_config.yml` (both must agree)                                                       |
| CI/CD deployment & LaTeX build workflows                   | `.github/workflows/deploy.yml` and `.github/workflows/build-resume.yml`                                 |

### `al-folio` v1.x Stop Sign (Gem Boundaries)

Do **NOT** create these gem-owned paths in this repo unless explicitly performing a deliberate local override:

```text
_layouts/   _includes/   _sass/   _scripts/   assets/tailwind/   tailwind.config.js   assets/webfonts/
```

If a gem-owned file is ever overridden locally, run `bundle exec al-folio upgrade overrides audit` and review `.al-folio-overrides.yml`.

---

## 3. Silent Failure Modes & Site-Specific Guardrails

1. **User-Site `baseurl` Rule (CRITICAL)**: Unlike the upstream `al-folio` demo repository (`/al-folio`), this user site is deployed at `https://leeye1.github.io/` with `baseurl: ""` in `_config.yml`. **Never** change `baseurl` to `/al-folio`, and never pass `--baseurl /al-folio` when building this site.
2. **Features Fail Silently**: In `al-folio` v1.x, a feature renders only when its gem is loaded in `Gemfile`, enabled in `_config.yml`, and opted-in on the page. Otherwise, Liquid tags emit empty strings without errors.
3. **`Gemfile` and `_config.yml` Must Agree**: Adding or removing a Jekyll plugin requires updating both `Gemfile` (hyphenated repo/gem names) and `_config.yml` (underscored plugin IDs).
4. **CI/CD & Resume Build Protection**:
   - Keep `ruby-version: '3.3'` in `.github/workflows/deploy.yml` (required for `ubuntu-26.04` runners).
   - Do not break `.github/workflows/build-resume.yml`, which compiles `_resume/*.tex` into `assets/pdf/`.
   - In `_pages/cv.md`, `cv_pdf` MUST remain `academic_cv.pdf` (never `/assets/pdf/academic_cv.pdf`, which causes double-prefix broken links).
   - Keep `_resume/industry_resume.tex` strictly within **1 page** (`\pagenumbering{gobble}`).
   - Keep `AGENTS.md`, `.agents/`, and `_profile/` listed under `exclude:` in `_config.yml`.

---

## 4. Academic Integrity, Confidentiality & Style Standards

- **Zero Fabrication**: Never invent GPA, course codes, clock frequencies, latency numbers, paper titles, or lab affiliations. Mark missing metrics as `[TBD]` and prompt the user to supply them.
- **KTH Academic Integrity**: When drafting posts from KTH lab notes, highlight any included assignment code blocks and review all staged lab/robotics images visually so the user can sanitize or trim verbatim homework solutions and sensitive visuals before pushing to GitHub.
- **Team Confidentiality**: Respect KTH Robotics Society confidentiality boundaries; describe only general system integration and public workflows.
- **Audience & Tone**: Target European position-based PhD supervisors (Summer/Fall 2028 intake: Real-Time Systems, Heterogeneous/GPU Scheduling, Computer Architecture, OS, Formal Verification) and embedded systems engineering recruiters. Use a calm, empirical, quantitative Nordic academic tone—avoid hype words (e.g., _passionate, cutting-edge, groundbreaking_).
- **Navigation Hygiene**: Keep top navigation minimal (`About`, `Projects`, `CV`, and `Notes` only when populated). Keep unrelated hobby utilities (e.g., `Time-Countdown-App`) off the main academic landing page.

---

## 5. Local Validation Commands (When Ruby/Node Environment Is Available)

Run from the repository root when testing locally:

```bash
npx prettier . --check          # or: npx prettier . --write
bundle exec jekyll build        # builds with url: [https://leeye1.github.io](https://leeye1.github.io) and baseurl: ""
```
