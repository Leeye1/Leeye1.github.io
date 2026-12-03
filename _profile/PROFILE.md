# PROFILE.md — Single Source of Truth (SSOT)

*Last Updated: 2026-12-03*

## 1. Identity & Positioning
- **Name**: Yi Ling
- **Location**: Stockholm, Sweden
- **Website**: `https://leeye1.github.io/`
- **GitHub**: `https://github.com/Leeye1`
- **Contact / Links**: Email `[TBD]` | LinkedIn `[TBD]` | Google Scholar `[TBD]`
- **Primary Track (Academic CV — 1–2 pages)**:
  - Target: European position-based PhD (Doctoral Candidate / R1), **Summer/Fall 2028 intake** (main application window: Fall 2027 – Spring 2028).
  - Target Research Groups / Ecosystem: KTH (e.g., Matthias Becker), MDU, Scuola Superiore Sant'Anna (ReTiS Lab), TU/e, TU Delft, FAU, MPI-SWS, ETH Zurich.
- **Secondary Track (Industry Resume — strictly 1 page)**:
  - Target: Embedded Software Engineer, RTL / Hardware Verification Engineer, Edge AI & Robotics Systems Engineer.

## 2. Research Interests
- Real-Time Systems & Timing Analysis (WCET, WCRT, End-to-End Task-Chain Latency, Scheduling)
- Heterogeneous Computing & Real-Time GPU Scheduling (Embedded GPUs, CUDA Streams, Predictable DNN Inference)
- Computer Architecture & Hardware/Software Co-Design (RISC-V Microarchitecture, Superscalar Pipelines)
- Operating Systems & Formal Verification (RTOS, Embedded Linux, Model Checking with CBMC / UPPAAL, Assume-Guarantee Contracts)

## 3. Education
- **KTH Royal Institute of Technology** | Stockholm, Sweden
  - *M.Sc. in Embedded Systems* | Aug 2026 – Expected Jun 2028 (Year 1)
  - Core Coursework: Superscalar Processor Architecture, Operating Systems, Edge AI, Embedded Software.
  - Methods Applied: Design Structure Matrix (DSM), Assume-Guarantee Contracts.
  - Metrics: GPA `[TBD]` | Course Codes `[TBD]`
- **[TBD: Undergraduate University Name]** | `[TBD: City, Country]`
  - *B.Eng. in Electronic Information Engineering* | Graduated Jun 2026
  - Undergraduate Thesis: *Traditional and AI Design Comparison: A Case Study on Jellyfish Tank* (Collaborator: Wang Li).
  - Metrics: GPA / Honors `[TBD]`

## 4. Projects & Research Experience
### 4.1 Underwater Robotics Software & ROS 2 Integration
- **Affiliation**: Submarine Team Member, KTH Robotics Society (2026 – Present)
- **Summary**: Developing end-to-end simulation and hardware-in-the-loop testing pipelines bridging Ground Control Station, ROS / BlueOS middleware, and ArduSub firmware; investigating ROS 2 extensions for BlueOS to support deterministic telemetry and autonomous control.
- **Quantified Metrics**: Control loop frequency `[TBD]` | Telemetry latency `[TBD]`
- **Boundary**: Proprietary team code remains private; public portfolio shows sanitized architecture and benchmarking methodology only.

### 4.2 Dual-Issue Superscalar RISC-V Processor Pipeline
- **Context**: KTH Core Course Project (Fall 2026)
- **Summary**: Designed and verified a dual-issue superscalar RISC-V processor pipeline in SystemVerilog using Questa for waveform/functional simulation. Applied Design Structure Matrix (DSM) and Assume-Guarantee Contracts to analyze module coupling and microarchitectural timing contracts.
- **Quantified Metrics**: Supported ISA subset `[TBD]` | Critical path frequency `[TBD]` | IPC gain over single-issue `[TBD]`
- **Boundary**: Do not publish full KTH assignment solution code; public repo/notes focus on sanitized architecture diagrams, verification methodology, and benchmark analysis.

### 4.3 Automated Closed-Loop Smart Aquaculture Prototype (B.Eng. Thesis)
- **Context**: Undergraduate Graduation Project (Apr 2026 – Jun 2026)
- **Summary**: Built a real-time multi-sensor monitoring and actuation hardware prototype tracking pH, temperature, salinity, and dissolved oxygen with Kreisel flow regulation. Implemented MCU firmware, local LCD UI, and Node-RED telemetry dashboards; evaluated classical PID/rule-based baselines against AI-driven regulation strategies.
- **Quantified Metrics**: MCU model `[TBD]` | Sampling interval `[TBD]` | Steady-state control error `[TBD]`

### 4.4 Auxiliary Open-Source Utility (Low Academic Priority)
- **`Leeye1/Time-Countdown-App`**: Python (`tkinter`) desktop countdown utility with public issue maintenance history. Keep off main PhD landing page to maintain domain focus.

## 5. Technical Skills
- **Languages**: C, C++, Python, SystemVerilog / Verilog, Bash
- **Systems & Middleware**: Embedded Linux, WSL, ROS / ROS 2, BlueOS, ArduSub, RTOS concepts
- **Hardware & EDA Tools**: Intel Quartus Prime, Questa, ESP32, Raspberry Pi, Arduino, JTAG debugging
- **Formal & System Modeling**: Assume-Guarantee Contracts, Design Structure Matrix (DSM)
- **Workflow & Research Stack**: Git, GitHub Actions (CI/CD), Docker, Node-RED, LaTeX, Zotero (Better BibTeX)

## 6. Portfolio Gap Radar (Target Milestones for 2027)
1. **[Gap 1] Empirical Timing & Microarchitectural Profiling**: Add a public benchmark repo/note measuring end-to-end latency distributions (P50 / P99 / Max Jitter) on ROS 2 / Embedded Linux or cycle-accurate IPC/cache stats on RISC-V (e.g., via Verilator + Embench).
2. **[Gap 2] Lightweight Formal Verification Artifact**: Publish a reproducible model-checking note/repo using **CBMC** (bounded model checking on C scheduling/concurrency code) or **UPPAAL** (timed automata for task-chain latency).
3. **[Gap 3] Visual System Architecture Anchors**: Add clean block/pipeline diagrams for the RISC-V processor and Underwater Robotics/Aquaculture systems to `_projects/`.

## 7. Changelog
- **2026-12-03**: Initialized `_profile/PROFILE.md` as the repository Single Source of Truth (SSOT) alongside `AGENTS.md` and `.agent/` workflows.