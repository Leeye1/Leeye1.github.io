# ASSETS_INDEX.md — Repository & Site Asset Inventory

_Last Updated: 2026-12-05_

## 1. Core Control, Rules, Workflows & SSOT (Excluded from Jekyll Build)

- `AGENTS.md` — Universal agent operating protocol and guardrails (excluded in `_config.yml`).
- `.agents/rules/portfolio-maintainer.md` — Antigravity Always-On rule binding `AGENTS.md`.
- `.agents/skills/al-folio-bootstrap/SKILL.md` — Upstream `al-folio` v1.x customization skill.
- `.agents/skills/al-folio-v1-migration/SKILL.md` — Upstream `al-folio` v1.x migration skill.
- `.agents/workflows/audit-site.md` — Workflow for template cleanup, meta-audit, and `_profile/ASSETS_INDEX.md` reconciliation (`/audit-site`).
- `.agents/workflows/digest-obsidian.md` — Workflow for digesting technical notes & images from `F:\MEGA\Obsidian\My creation` (`/digest-obsidian`).
- `.agents/workflows/sync-resume.md` — Workflow for syncing dual LaTeX resumes and web CV data (`/sync-resume`).
- `.agents/workflows/update-content.md` — Workflow for adding/updating content + syncing SSOT (`/update-content`).
- `_profile/PROFILE.md` — Structured candidate profile, metrics, gap radar, and changelog (excluded in `_config.yml`).
- `_profile/ASSETS_INDEX.md` — This disk-reconciled asset inventory (excluded in `_config.yml`).

## 2. Public Website Pages (`_pages/`)

- `_pages/about.md` — Main landing page (`https://leeye1.github.io/`), PhD research positioning (`profile.image: prof_pic.jpg`, `latest_posts.enabled: false`, `selected_papers: true`).
- `_pages/projects.md` — Projects showcase page (`nav: true`, `nav_order: 2`, `title: Projects`).
- `_pages/cv.md` — CV viewer page (`nav: true`, `nav_order: 3`, `cv_pdf: academic_cv.pdf`, `cv_format: rendercv`).
- `_pages/blog.md` — Notes/Blog page (`nav: true`, `nav_order: 4`, `/blog/`, `title: Notes`); enabled in navbar with the RP2350 memory contention post.
- `_pages/repositories.md` — GitHub Repositories page (`nav: false`, `/repositories/`).
- `_pages/publications.md` — Publications page (`nav: false`, `/publications/`).
- `_pages/404.md` — Not-found fallback page.

## 3. Dual-Track LaTeX Resumes & CV Data (`_resume/`, `_data/`, `assets/`)

- `_resume/academic_cv.tex` -> `assets/pdf/academic_cv.pdf` (Academic CV, 1–2 pages; synced with `PROFILE.md` including `FreeRTOS`, `RP2350`, `DE10-Lite FPGA`, updated `Research Interests`, and Dual-Issue RISC-V & BTB project; PDF rebuilt by `.github/workflows/build-resume.yml` on push to `_resume/**`).
- `_resume/industry_resume.tex` -> `assets/pdf/industry_resume.pdf` (Industry Resume, strictly 1 page; synced with `PROFILE.md` including Dual-Issue RISC-V & BTB, `rCore`, `FreeRTOS`, `RP2350`, and `DE10-Lite FPGA`; PDF rebuilt by `.github/workflows/build-resume.yml` on push to `_resume/**`).
- `_data/cv.yml` — RenderCV source driving `/cv/` web view (synced with `PROFILE.md` and `academic_cv.tex`).
- `assets/json/resume.json` — JSON Resume data (synced with `PROFILE.md` and `academic_cv.tex`, `basics.image` pointing to `prof_pic.jpg`).
- `assets/rendercv/design.yaml`, `assets/rendercv/locale.yaml`, `assets/rendercv/settings.yaml` — RenderCV configuration used by `.github/workflows/render-cv.yml`.
- `assets/rendercv/rendercv_output/Yi_Ling_CV.pdf`, `assets/rendercv/rendercv_output/Yi_Ling_CV.typ` — RenderCV generated output artifacts.

## 4. Projects, Bibliography, Site Data & Media (`_projects/`, `_bibliography/`, `_data/`, `_posts/`, `assets/img/`)

- `_projects/underwater-robotics.md` — Underwater Robotics Software Integration (KTH Robotics Society Submarine Team).
- `_projects/aquaculture-control.md` — Closed-Loop Jellyfish Tank System (B.Sc. thesis, ESP32-S3).
- `_projects/pim-architecture.md` — Processing-in-Memory Computer Architecture (`gem5`).
- `_projects/rcore-os.md` — rCore Operating System (Rust / RISC-V / `QEMU`).
- `_projects/waste-classification.md` — Intelligent Waste Classification Bin (STM32 / Raspberry Pi).
- `_bibliography/papers.bib` — Contains `ling2026natech` (JLPPI 2026, `selected = {true}`).
- `_data/repositories.yml` — Lists GitHub user `Leeye1` and repos (`Leeye1/jellyfish-esp32`, `Leeye1/Mini_Kernel`).
- `_data/socials.yml` — Author social links (`cv_pdf: /assets/pdf/academic_cv.pdf`, `email`, `linkedin_username`).
- `_data/citations.yml`, `_data/coauthors.yml`, `_data/venues.yml` — Clean empty YAML maps (`{}`).
- `assets/img/prof_pic.jpg` — Profile portrait displayed on `_pages/about.md` (`https://leeye1.github.io/`).
- `_posts/2026-12-03-rp2350-memory-contention-dijkstra.md` — Published technical blog post analyzing dual-core memory contention (XIP cache, QMI, DMA) on RP2350 (IL2235 Lab 2B; baselines and cycle units verified).
- `assets/img/posts/2026-12-03-rp2350-memory-contention-dijkstra/` — Staged RP2350 figures (`fig1-rp2350-bus-memory-architecture.png`, `fig2-rp2350-xip-cache-subsystem.png`, `fig3-rp2350-dma-architecture.png`).
- `_posts/2026-12-05-riscv-branch-target-prediction.md` — Published technical blog post analyzing 1-bit and 2-bit RISC-V Branch Target Buffers (2–512 entries) on an RV32I 5-stage pipeline (IS2202 Advanced Project on DE10-Lite FPGA with `starfield.bin`: IPC, $F_{\max}$, MIPS throughput, critical path, and logic-cell scaling).
- `assets/img/posts/2026-12-05-riscv-branch-target-prediction/` — Staged BTB figures (`fig1-unrolling-motivation.png`, `fig2-bht-pipeline-architecture.png`, `fig3-btb-pipeline-integration.png`, `fig4-btb-lookup-structure.png`, `fig5-2bit-saturating-counter.png`, `fig6-btb-performance-scaling.png`, `fig7-btb-resource-scaling.png`, `fig8-btb-performance-area-tradeoff.png`).
- _Removed empty collection directories (2026-12-03)_: `_news/`, `_books/`, `_teachings/`.

## 5. External Repositories

- `https://github.com/Leeye1/Leeye1.github.io` — Main website & SSOT repository.
- `https://github.com/Leeye1/jellyfish-esp32` — Closed-loop smart aquaculture ESP32-S3 firmware.
- `https://github.com/Leeye1/Mini_Kernel` — Kernel repository listed in `_data/repositories.yml`.
- `https://github.com/Leeye1/Time-Countdown-App` — Legacy Python desktop utility (excluded from academic spotlight).
