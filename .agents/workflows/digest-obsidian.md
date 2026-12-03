---
description: Digest technical and lab notes (including images) from the local MEGA-synced Obsidian vault into a blog post draft and sync _profile/ SSOT.
---

# Workflow: Digest Obsidian Vault into Academic Blog & SSOT (`/digest-obsidian`)

## 1. Pre-Flight & Read-First
1. Read `AGENTS.md`, `_profile/PROFILE.md`, and `_profile/ASSETS_INDEX.md` in the repository root.
2. Locate the user's Obsidian vault at `F:\MEGA\Obsidian\My creation`.
3. **STRICT READ-ONLY RULE**: Treat `F:\MEGA\Obsidian\My creation` as 100% read-only. NEVER create, edit, rename, move, or delete any file inside the Obsidian vault.

## 2. Privacy & Noise Filter (Personal & Credentials Only)
When scanning or traversing `[[wikilinks]]`, **automatically skip** ONLY the following non-technical or private items:
- **System & Empty Folders**: `.obsidian/`, `.trash/`, `Idea/`, and any `*conflict*` files.
- **Personal Management & Private Life/Career Notes**:
  - Everything inside `个人管理/` and `Project/Archive/`.
  - `Project/求职.md`, `Project/Pending/读书笔记.md`, `Project/Pending/Cubase.md`.
  - Any file in `Note/` matching `*求职*`, `*公司调研*`, `*领英*`, `*租房*`, `*欲望清单*`, `*Learning Profile*`, `*学术追踪*`, `*内倾社交指南*`, or `读书笔记：*`.
- **Host Credentials & Private Network Configs**:
  - Skip `Reference/SSH Reference.md`, `Note/KTH 平台.md`, `Note/Network.md`, and `Note/Setup Environment.md`.
  - Strip any personal `kth.se` usernames/emails, private IP addresses, SSH ports, or local `F:\` file paths from extracted text.
- **Stub & Base64 Guard**:
  - Ignore empty stub notes with `< 100` non-whitespace characters.
  - Skip raw inline `data:image/` Base64 text blobs (e.g., in `Quartus Prime Reference.md`) rather than pasting them as raw text.

## 3. Primary Technical Sources & Graph Traversal
1. **Prioritize Lab & Engineering Hubs**: Treat `Project/Lab.md` (`IL2206`, `IL2235`, `IS2202`, etc.), `Project/Courses.md`, `Project/Research.md`, `Project/Robotics.md`, `Project/Degree Project.md`, and all technical notes in `Note/` and `Reference/` as primary source material for technical blog drafts.
2. **Hub-to-Leaf Resolution**:
   - Parse `[[wikilinks]]` (`[[Note Name]]` and `[[Folder/Note Name|Alias]]`) up to **2 hops deep** (3 hops max if starting from a `Project/` MOC) using a visited set to avoid cycles.
   - Convert unresolved internal wikilinks into clean plain text in the generated draft.
3. **Image Extraction & Staging (User as Final Judge)**:
   - Detect all image embeds (`![[Pasted image ...png]]` or standard Markdown image links) referenced in the traversed notes.
   - Copy the referenced `.png` files from `F:\MEGA\Obsidian\My creation\Note Attachment\` into `assets/img/posts/YYYY-MM-DD-<slug>/` using clean, descriptive filenames (e.g., `fig1-pipeline-waveform.png`).
   - Embed them directly into the draft post using `al-folio`'s responsive figure tag (`{% include figure.liquid loading="eager" path="assets/img/posts/YYYY-MM-DD-<slug>/<filename>" class="img-fluid rounded z-depth-1" %}`) or standard Markdown image syntax so the user can visually review, keep, or replace them during final editing.

## 4. Draft Generation & Final Review Checklist
1. Synthesize the gathered lab/technical notes into a clear, empirical English technical post saved at `_posts/YYYY-MM-DD-<slug>.md` (with valid `al-folio` YAML frontmatter: `layout: post`, `title`, `date`, `description`, `tags`, `categories`).
2. Structure the article logically:
   - **Context & Problem Statement**
   - **System Architecture / Implementation Details**
   - **Experimental Results, Logs & Waveforms**
   - **Debugging Notes & Design Trade-offs**
3. Maintain a calm, technical Nordic academic tone. Mark any missing quantitative metrics with `[TBD]`.
4. **Present Review Notes to User**: In your response, clearly list:
   - All copied images placed in `assets/img/posts/YYYY-MM-DD-<slug>/` for the user's visual approval.
   - Any included KTH coursework code blocks or robotics diagrams so the user can do a final check before pushing to GitHub.
   - A reminder to set `nav: true` in `_pages/blog.md` if the blog tab is still hidden.

## 5. SSOT Synchronization (Mandatory Loop)
Once the user finishes reviewing/editing the post:
1. Update `_profile/ASSETS_INDEX.md` to register the new `_posts/YYYY-MM-DD-<slug>.md` post and its image directory.
2. Update `_profile/PROFILE.md` (add newly demonstrated tools/methods under `## 6. Technical Skills & Languages`, update `## 7. Portfolio Gap Radar` if applicable, and append a dated entry to `## 8. Changelog`).
3. Summarize all created/modified files for `git commit`.