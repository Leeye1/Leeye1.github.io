---
description: Audit website clutter, identity alignment, and Agent rule consistency, and auto-reconcile _profile/ASSETS_INDEX.md directly from disk.
---

# Workflow: Full Site, SSOT & Agent Meta-Audit (`/audit-site`)

## 1. Pre-Flight & Read-First
Read `AGENTS.md`, `_profile/PROFILE.md`, `_profile/ASSETS_INDEX.md`, and `_config.yml` in the repository root.

## 2. Meta-Audit: Agent Rules & Workflows Consistency Check
Inspect `AGENTS.md`, `.agents/rules/*.md`, and all `.agents/workflows/*.md` together to prevent configuration drift:
1. **Policy Contradictions**: Flag any conflicting instructions across files (e.g., differing KTH lab code/image handling policies between `AGENTS.md` and `digest-obsidian.md`, or conflicting resume page-limit rules).
2. **Build & Guardrail Integrity**: Verify `_config.yml` still excludes `AGENTS.md`, `.agents/`, and `_profile/`, keeps `baseurl: ""`, and that `_pages/cv.md` keeps `cv_pdf: academic_cv.pdf`.
3. **Path Validity**: Check that referenced local paths (such as `F:\MEGA\Obsidian\My creation` in `digest-obsidian.md`) and repo paths (`_resume/`, `assets/pdf/`) remain valid.

## 3. Site Clutter & Template Hygiene Audit
Scan `_pages/`, `_projects/`, `_posts/`, `_bibliography/`, and `_data/` for:
- Residual `al-folio` template samples (dummy projects, sample blog posts, placeholder CV entries in `_data/cv.yml` or `assets/json/resume.json`, unused bibliography items).
- Redundant navigation tabs (keep top nav minimal: `About`, `Projects`, `CV`, plus `Blog`/`Notes` only when real posts exist).
- Missing or broken links to compiled resume PDFs (`assets/pdf/academic_cv.pdf`) or post/project images.

## 4. Auto-Reconcile `_profile/ASSETS_INDEX.md` (Disk as Truth)
Treat `_profile/ASSETS_INDEX.md` as a rebuildable cache derived from actual files on disk:
- Scan real files currently present in `.agents/`, `_profile/`, `_pages/`, `_projects/`, `_posts/`, `_resume/`, `assets/pdf/`, and `assets/img/posts/`.
- Identify any stale entries (deleted/renamed files) or untracked files, and prepare a clean, up-to-date rewrite of `_profile/ASSETS_INDEX.md` so the user never has to maintain it manually.

## 5. Identity Alignment & Portfolio Gap Radar
1. Evaluate `_pages/about.md` and `_projects/` against `_profile/PROFILE.md` (KTH Embedded Systems MSc targeting Summer/Fall 2028 European position-based PhD in Real-Time Systems, Heterogeneous/GPU Scheduling, Computer Architecture, OS, and Formal Verification).
2. Review `## 7. Portfolio Gap Radar` in `_profile/PROFILE.md` and propose 1–2 concrete, low-friction tasks (2–4 hours each) for the coming week.

## 6. Report & Approval Gate
Output a structured audit report covering:
1. **Meta-Audit Findings** (any rule conflicts or path drift to fix).
2. **Template Cleanup & Site Restructuring Plan**.
3. **Proposed `_profile/ASSETS_INDEX.md` Reconciliation**.
4. **Next-Week Gap Radar Recommendations**.

Wait for user approval before deleting site files or editing `AGENTS.md`/workflows. Once approved, apply the changes, overwrite `_profile/ASSETS_INDEX.md` from disk, and append a dated entry to `## 8. Changelog` in `_profile/PROFILE.md`.