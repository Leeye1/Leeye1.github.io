# PROFILE.md — Single Source of Truth (SSOT)

_Last Updated: 2026-12-05_

## 1. Identity & Positioning

- **Name**: Yi Ling
- **Location**: Stockholm, Sweden
- **Website**: `https://leeye1.github.io/`
- **GitHub**: `https://github.com/Leeye1`
- **Contact / Links**: Email `ly1379391339@gmail.com` | LinkedIn `https://www.linkedin.com/in/yi-ling-3501ba278/` | Google Scholar `[TBD]`
- **Primary Track (Academic CV — 1–2 pages)**:
  - Target: European position-based PhD (Doctoral Candidate / R1), **Summer/Fall 2028 intake** (main application window: Fall 2027 – Spring 2028).
  - Target Research Groups / Ecosystem: KTH (e.g., Matthias Becker), MDU, Scuola Superiore Sant'Anna (ReTiS Lab), TU/e, TU Delft, FAU, MPI-SWS, ETH Zurich.
- **Secondary Track (Industry Resume — strictly 1 page)**:
  - Target: Embedded Software Engineer, RTL / Hardware Verification Engineer, Edge AI & Robotics Systems Engineer.

## 2. Research Interests

- Real-Time Systems & Timing Analysis (WCET, WCRT, End-to-End Task-Chain Latency, Scheduling)
- Heterogeneous Computing & Real-Time GPU Scheduling (Embedded GPUs, CUDA Streams, Predictable DNN Inference)
- Computer Architecture & Hardware/Software Co-Design (RISC-V Microarchitecture, Superscalar Pipelines, Processing-in-Memory)
- Operating Systems & Formal Verification (RTOS, Embedded Linux, Model Checking with CBMC / UPPAAL, Assume-Guarantee Contracts)

## 3. Education

- **KTH Royal Institute of Technology** | Stockholm, Sweden
  - _M.Sc. in Embedded Systems_ | Aug 2026 – Expected Jun 2028 (Year 1)
  - Core Coursework: Superscalar Processor Architecture, Operating Systems, Edge AI, Embedded Software.
  - Methods Applied: Design Structure Matrix (DSM), Assume-Guarantee Contracts.
  - Metrics: GPA `[TBD]` | Course Codes `[TBD]`
- **Sichuan University** | Chengdu, China
  - _B.Sc. in Electrical and Computer Engineering_ | Sep 2022 – Jun 2026
  - Undergraduate Thesis: _Traditional and AI Design Comparison: A Case Study on Jellyfish Tank_ (Collaborator: Wang Li).
  - Metrics: CGPA `3.78/4.00` (top 29% in major)
  - Core Coursework: Digital Circuits, Data Structures and Algorithms, Embedded Processors, Computer Architecture, Computer Networks.

## 4. Projects & Research Experience

### 4.1 Underwater Robotics Software & ROS 2 Integration

- **Affiliation**: Submarine Team Member, KTH Robotics Society (2026 – Present)
- **Summary**: Developing end-to-end simulation and hardware-in-the-loop testing pipelines bridging Ground Control Station, ROS 2 / BlueOS middleware, and ArduSub flight-controller firmware; investigating ROS 2 extensions for BlueOS to support deterministic telemetry and autonomous control.
- **Quantified Metrics**: Control loop frequency `[TBD]` | Telemetry latency `[TBD]`
- **Boundary**: Proprietary team code remains private; public portfolio shows sanitized architecture and benchmarking methodology only.

### 4.2 Dual-Issue Superscalar RISC-V Processor Pipeline

- **Context**: KTH Core Course Project (Fall 2026)
- **Summary**: Designed and verified a dual-issue superscalar RISC-V processor pipeline in SystemVerilog using Questa for waveform/functional simulation, and completed an IS2202 Advanced Project evaluating 1-bit and 2-bit Branch Target Buffers (2–512 entries) on the 5-stage RV32I baseline synthesized for the DE10-Lite FPGA in Intel Quartus Prime (`starfield.bin` benchmark). Applied Design Structure Matrix (DSM) and Assume-Guarantee Contracts to analyze module coupling and microarchitectural timing contracts.
- **Quantified Metrics**: Supported ISA subset `RV32I` (plus custom `selb` extension experiments) | Single-issue baseline `61.32 MHz` / `0.756` IPC / `46.36 MIPS` (`3,863` LCs) | Peak BTB throughput `50.21 MIPS` at `64`-entry 2-bit BTB (`0.908` IPC, `55.30 MHz`, `6,007` LCs, `starfield.bin` on DE10-Lite) | Dual-issue critical path frequency `[TBD]` | Dual-issue IPC gain over single-issue: up to `1.247×` (`crc32` unrolled: `0.960 -> 1.197`) and `1.101×` (`crc32` non-unrolled: `0.816 -> 0.899`)
- **Boundary**: Do not publish full KTH assignment solution code; public repo/notes focus on sanitized architecture diagrams, verification methodology, and benchmark analysis.

### 4.3 Processing-in-Memory Computer Architecture

- **Context**: Course Project Leader
- **Summary**: Designed a processing-in-memory (PIM) architecture with custom ISA extensions and compiler support, evaluated in `gem5`. Led a four-person team in architecture design, workflow documentation, and technical reporting.
- **Quantified Metrics**: Up to 3x speedup over baseline on SPEC benchmarks (`gem5` simulation); specific benchmark breakdown `[TBD]`.

### 4.4 rCore Operating System

- **Context**: Systems Course / Independent OS Implementation
- **Summary**: Implemented a UNIX-like OS kernel in Rust, C, and RISC-V assembly supporting batch execution, preemptive scheduling, a simple file system, and inter-process communication; validated in `QEMU`.
- **Quantified Metrics**: Context-switch / syscall latency `[TBD]`.

### 4.5 Automated Closed-Loop Smart Aquaculture Prototype (B.Sc. Thesis)

- **Context**: Undergraduate Graduation Project (Apr 2026 – Jun 2026), `https://github.com/Leeye1/jellyfish-esp32`
- **Summary**: Built a real-time multi-sensor monitoring and actuation hardware prototype tracking pH, temperature, salinity, and dissolved oxygen with Kreisel flow regulation. Implemented embedded firmware (ESP32-S3, RS485/Modbus, ADC, MQTT), local LCD UI, and Node-RED telemetry dashboards; evaluated classical PID/rule-based baselines against AI-driven regulation strategies.
- **Quantified Metrics**: MCU model `ESP32-S3` | Sampling interval `[TBD]` | Steady-state control error `[TBD]`

### 4.6 Intelligent Waste Classification Bin

- **Context**: Team Project (Aug 2024 – Dec 2024)
- **Summary**: Built an embedded waste-classification system with bin-full alerts using STM32CubeMX, C, Python, and Raspberry Pi, integrating GPIO sensors and UART communication with a Python monitoring interface.

### 4.7 Auxiliary Utilities (Excluded from Academic Spotlight)

- **`Leeye1/Time-Countdown-App`**: Python (`tkinter`) desktop countdown utility with public issue maintenance history. Keep off main PhD landing page to maintain domain focus.
- **`StudyMate Pomodoro Clock`**: C++/Qt desktop timer removed from `_projects/` and CV tracks on 2026-12-03 to keep the portfolio focused on embedded/real-time/architecture research.

## 5. Publications & Awards

- **Journal Article (2026)**: Jingjing He, Peiyi Zhao, **Yi Ling**, Yiyang Cai, Haozhou Gao, and Xiaolong Luo. _"Comprehensive performance evaluation framework for deep learning models in Natech events extraction and classification."_ _Journal of Loss Prevention in the Process Industries_, vol. 99, article 105831, Jan 2026. DOI: `10.1016/j.jlp.2025.105831`.
- **Awards**:
  - Excellent Paper Award, 9th International Symposium on Natural Hazard-Triggered Technological Accidents (NATECH 2025), Beijing, China.
  - Provincial Third Prize, Smart+ Track, Sichuan Undergraduate Engineering Practice and Innovation Ability Competition.
  - Provincial Third Prize, Chip Application Track (Southwest Division), 8th National Undergraduate Embedded System and Chip Design Competition.
  - Provincial Third Prize, May 1st Mathematical Modeling Competition.

## 6. Technical Skills & Languages

- **Languages**: C, C++, Rust, Python, Java, SystemVerilog / Verilog, RISC-V assembly, Bash
- **Systems & Middleware**: Embedded Linux, WSL, ROS / ROS 2, BlueOS, ArduSub, FreeRTOS, RTOS concepts, QEMU, gem5
- **Hardware & EDA Tools**: Intel Quartus Prime, Questa, DE10-Lite FPGA, STM32CubeMX, Keil, ESP32-S3, RP2350, Raspberry Pi, Arduino, JTAG debugging
- **Formal & System Modeling**: Assume-Guarantee Contracts, Design Structure Matrix (DSM)
- **Workflow & Research Stack**: Git, GitHub Actions (CI/CD), Docker, Node-RED, MQTT, LaTeX, Zotero (Better BibTeX)
- **Human Languages**: Mandarin Chinese (Native); English (TOEFL iBT 105: R28 / L29 / S21 / W27)

## 7. Portfolio Gap Radar (Target Milestones for 2027)

1. **[Gap 1] Empirical Timing & Microarchitectural Profiling**: Add a public benchmark repo/note measuring end-to-end latency distributions (P50 / P99 / Max Jitter) on ROS 2 / Embedded Linux or cycle-accurate IPC/cache stats on RISC-V (e.g., via Verilator + Embench).
2. **[Gap 2] Lightweight Formal Verification Artifact**: Publish a reproducible model-checking note/repo using **CBMC** (bounded model checking on C scheduling/concurrency code) or **UPPAAL** (timed automata for task-chain latency).
3. **[Gap 3] Visual System Architecture Anchors**: Add clean block/pipeline diagrams for the RISC-V processor and Underwater Robotics/Aquaculture systems to `_projects/`.

## 8. Changelog

- **2026-12-03**: Initialized `_profile/PROFILE.md` as the repository Single Source of Truth (SSOT) alongside `AGENTS.md` and `.agents/` workflows.
- **2026-12-03**: Completed `/audit-site` cleanup: deleted `al-folio` template leftovers (`_posts/`, `_news/`, `_books/`, `_teachings/`, unused `_pages/`, sample `assets/`, and template `_data/` entries), streamlined navbar to `About / Projects / CV` (keeping `blog`, `publications`, and `repositories` accessible with `nav: false`), fixed `cv_pdf: academic_cv.pdf` in `_pages/cv.md`, rewrote `_pages/about.md` for PhD research positioning, removed `StudyMate Pomodoro Clock`, and back-synced Sichuan University (`B.Sc. in Electrical and Computer Engineering`), CGPA, contact links, publications, awards, and existing projects into `_profile/PROFILE.md`.
- **2026-12-03**: Executed `/audit-site` meta-audit and SSOT reconciliation: standardized `.agents/` paths across `AGENTS.md`, `_config.yml`, `audit-site.md`, and `_profile/PROFILE.md`; aligned `PROFILE.md` section numbering across workflows; extended `sync-resume.md` to cover `_data/cv.yml` and `assets/json/resume.json`; added `baseurl: ""` warning to `CLAUDE.md`; removed public phone `+64 727710687` and deprecated `Qt` skill while syncing full verified skills into `_data/cv.yml`, `assets/json/resume.json`, `_resume/academic_cv.tex`, and `_resume/industry_resume.tex`; removed empty `_news/`, `_books/`, and `_teachings/` directories; and rebuilt `_profile/ASSETS_INDEX.md` directly from disk.
- **2026-12-03**: Executed `/digest-obsidian` for KTH IL2235 Lab 2B: drafted `_posts/2026-12-03-rp2350-memory-contention-dijkstra.md` from Obsidian vault notes (`Lab2 Report.md`, `RP2350 Memory.md`, `RP2350 DMA.md`), staged 3 RP2350 architecture figures under `assets/img/posts/2026-12-03-rp2350-memory-contention-dijkstra/`, added `FreeRTOS` and `RP2350` to `## 6. Technical Skills & Languages`, and updated `_profile/ASSETS_INDEX.md` (with `[TBD]` units/baselines flagged for user review prior to enabling `_pages/blog.md`).
- **2026-12-03**: Completed review and finalized `_posts/2026-12-03-rp2350-memory-contention-dijkstra.md` with verified execution-cycle units and uncontended single-core baselines (`SRAM`: `572,263`; `PSRAM Cached`: `575,558`; `PSRAM Uncached`: `647,877`), enabled `Notes` in the top navbar (`nav: true`, `nav_order: 4` in `_pages/blog.md`), and synced `_profile/PROFILE.md` and `_profile/ASSETS_INDEX.md`.
- **2026-12-05**: Executed `/digest-obsidian` for KTH IS2202 Advanced Project (RISC-V Branch Target Prediction): finalized `_posts/2026-12-05-riscv-branch-target-prediction.md` from Obsidian notes (`RISCV Branch Target Prediction.md`, `branch-prediction buffer.md`, `RISCV Pipeline Processor Example.md`) and Quartus synthesis/IPC spreadsheet data (2–512 entry 1-bit & 2-bit BTB sweep on DE10-Lite FPGA with `starfield.bin`), staged 8 approved figures under `assets/img/posts/2026-12-05-riscv-branch-target-prediction/`, kept verified SystemVerilog snippets, updated Section 4.2 (`RV32I`, BTB synthesis metrics, and Lab 1 vs. Lab 2 IPC comparison) and Section 6 (`DE10-Lite FPGA`), and synced `_profile/ASSETS_INDEX.md`.
- **2026-12-05**: Executed `/update-content`: staged profile portrait at `assets/img/prof_pic.jpg` and enabled it in `_pages/about.md`; performed four-way CV synchronization across `_resume/academic_cv.tex`, `_resume/industry_resume.tex` (1-page layout), `_data/cv.yml`, and `assets/json/resume.json` (aligned `Research Interests`, added KTH IS2202 Dual-Issue RISC-V & BTB project, and synced `FreeRTOS`, `RP2350`, and `DE10-Lite FPGA` skills); codified the four-way PDF & Web CV synchronization rule in `.agents/rules/portfolio-maintainer.md` (Rule 5) and `AGENTS.md`; and updated `_profile/ASSETS_INDEX.md`.
