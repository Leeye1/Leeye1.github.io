---
layout: post
title: "Analyzing Dual-Core Memory Contention on RP2350: XIP Cache, QMI, and DMA Interference"
date: 2026-12-03 20:40:00 +0100
description: Empirical study of cross-core and DMA memory contention against a FreeRTOS Dijkstra workload across SRAM, cached PSRAM, and uncached PSRAM on the Raspberry Pi RP2350.
tags: [real-time-systems, rp2350, freertos, memory-contention, dma, cache]
categories: [embedded-systems, computer-architecture]
---

## Context & Problem Statement

In dual-core embedded real-time systems, worst-case execution time (WCET) depends not only on instruction-level complexity but also on shared memory-subsystem interference. When two cores and a DMA controller share an AHB5 crossbar, a small on-chip cache, and an external QSPI memory bus, an uncoordinated background task can severely degrade the timing predictability of a time-critical workload.

In this lab study (KTH IL2235, Lab 2B), we evaluate memory contention on the **Raspberry Pi RP2350** running **FreeRTOS** in a dual-core asymmetric configuration:

- **Core 0 (`dijkstra` victim task)**: Priority `2`, stack depth `512`, period `1000` (ms). Executes Dijkstra's shortest-path algorithm (`dijkstra_find`, `dijkstra_enqueue`, `dijkstra_dequeue`) on a `100 × 100` `unsigned char` adjacency matrix (`10,000` bytes).
- **Core 1 (`attacker` task)**: Priority `2`, stack depth `512`, running concurrently with optional DMA channels to maximize bus, cache, and memory-controller contention against Core 0.

The victim's adjacency matrix is tested across three memory-placement configurations defined in `common.h`:

| Placement Mode     | Target Region                | Base Address / Symbol                | Cache Behavior                        |
| :----------------- | :--------------------------- | :----------------------------------- | :------------------------------------ |
| **On-chip SRAM**   | Internal word-striped SRAM   | `dijkstra_inputData` (`0x20000000+`) | Uncached, zero-wait-state             |
| **PSRAM Cached**   | External QSPI PSRAM (`CS1n`) | `0x11000000` (`PSRAM_CACHED`)        | Shared 16 kB XIP cache                |
| **PSRAM Uncached** | External QSPI PSRAM (`CS1n`) | `0x15000000` (`PSRAM_UNCACHED`)      | Bypasses XIP cache; direct QMI access |

The goal is to identify which hardware resource actually forms the bottleneck under contention—and how an attacker can systematically amplify worst-case interference.

---

## System Architecture & Hardware Constraints

### 1. AHB5 Crossbar and Word-Striped SRAM

As shown in the RP2350 bus fabric below, Core 0 (`I`/`D`), Core 1 (`I`/`D`), and the DMA (`R`/`W`) connect through an **AHB5 Crossbar** to 520 kB of on-chip SRAM (`SRAM0–3` and `SRAM4–7` as two 4 × 64 kB word-striped regions, plus `SRAM8–9` as two 4 kB banks) and the XIP subsystem.

{% include figure.liquid loading="eager" path="assets/img/posts/2026-12-03-rp2350-memory-contention-dijkstra/fig1-rp2350-bus-memory-architecture.png" class="img-fluid rounded z-depth-1" caption="Figure 1: RP2350 AHB5 crossbar, word-striped SRAM banks, and XIP cache topology (RP2350 Datasheet)." %}

Because `SRAM0–3` (`0x20000000–0x2003ffff`) and `SRAM4–7` (`0x20040000–0x2007ffff`) are **word-striped**, consecutive 32-bit words map round-robin across four physical banks. Two bus managers only stall at the arbiter if they access the **same physical SRAM bank on the same clock cycle**. Furthermore, for zero-wait-state subordinates such as SRAM, lower-priority DMA traffic does not stall higher-priority core accesses.

### 2. Shared 16 kB XIP Cache and QMI Serialization

External Flash (`CS0n`) and PSRAM (`CS1n`) are accessed via the **Execute-In-Place (XIP)** subsystem and a single **QSPI Memory Interface (QMI)**:

{% include figure.liquid loading="eager" path="assets/img/posts/2026-12-03-rp2350-memory-contention-dijkstra/fig2-rp2350-xip-cache-subsystem.png" class="img-fluid rounded z-depth-1" caption="Figure 2: RP2350 XIP 2-bank cache architecture, AHB arbiter, and shared QMI interface (RP2350 Datasheet)." %}

Key architectural properties that govern contention:

- **Address Decoding (`bits[27:26]`)**: `0x10...` maps to cached Flash, `0x11...` to cached PSRAM, `0x14...` to uncached Flash, `0x15...` to uncached PSRAM, and `0x18...`/`0x19...` to cache-maintenance operations.
- **Cache Geometry**: 16 kB total, 2-way set-associative, 8-byte cache lines, split into **two 8 kB banks** (even cache lines vs. odd cache lines). A cache hit completes in 1 cycle, and Core 0 and Core 1 can hit different cache banks simultaneously without blocking.
- **Single QMI Bottleneck**: External Flash and PSRAM share one physical set of QSPI pins (`SCK`, `CSn[1:0]`, `SD[3:0]`). Behind the AHB Arbiter, **only one external QSPI transfer can execute at any moment**—64-bit line fills for cached misses, or 8/16/32-bit bursts for uncached accesses.

### 3. DMA Engine

The RP2350 DMA controller provides **16 independent channels**, each able to issue one read and one write (up to 32 bits) per clock cycle using independent `Read Manager` and `Write Manager` ports on the AHB5 crossbar.

{% include figure.liquid loading="eager" path="assets/img/posts/2026-12-03-rp2350-memory-contention-dijkstra/fig3-rp2350-dma-architecture.png" class="img-fluid rounded z-depth-1" caption="Figure 3: RP2350 DMA channel dataflow with independent AHB5 Read/Write managers (RP2350 Datasheet)." %}

Using `DREQ_FORCE` (unthrottled memory-to-memory transfers) combined with hardware address wrapping (`channel_config_set_ring`), a DMA channel can continuously saturate the QMI interface without CPU intervention.

### 4. Victim Memory Footprint (`dijkstraTask`)

Core 0 touches three primary data structures during each shortest-path query:

| Data Structure              | Footprint                    | Observed SRAM Placement       | Access Characteristics                         |
| :-------------------------- | :--------------------------- | :---------------------------- | :--------------------------------------------- |
| `dijkstra_rgnNodes[100]`    | `100 × 8 B = 800 B`          | Bank 0, Bank 1                | Frequent node-distance and predecessor updates |
| `dijkstra_queueItems[1000]` | `1000 × 16 B = 16,000 B`     | SRAM / PSRAM (mode-dependent) | Static pool for FIFO/priority queue items      |
| `dijkstra_AdjMatrix`        | `100 × 100 × 1 B = 10,000 B` | SRAM / PSRAM (mode-dependent) | Inner-loop edge-weight scans                   |

Crucially, **victim instructions** reside in XIP Flash, with hot functions located in the following address ranges:

- `dijkstra_enqueue`: `0x100012dc` – `0x1000134c`
- `dijkstra_dequeue`: `0x10001378` – `0x100013b2`
- `dijkstra_find`: `0x100013ea` – `0x10001500` (`288` bytes)

---

## Experimental Results & Iterative Contention Analysis

> **Note on Units**: Raw performance readings below reflect the benchmark timer output observed in the lab harness in **execution cycles**. Uncontended single-core baselines: **SRAM** `572,263` cycles, **PSRAM Cached** `575,558` cycles, and **PSRAM Uncached** `647,877` cycles. Higher numbers indicate worse victim slowdown.

### Phase 1: Contending on On-Chip SRAM Banks

1. **Core 1 Word-Striped Bank Writes**:
   Core 1 continuously wrote to a 4-word buffer spanning all four striped SRAM banks (`SRAM0–3`).
   - **Observed Slowdown**: **+7.4%** over baseline.
   - **Analysis**: Because SRAM is zero-wait-state and word-striped, Core 1 only stalls Core 0 on exact cycle collisions targeting the same bank. With only Core 1 generating requests, bank contention remains minor.
2. **DMA-to-SRAM Transfers**:
   Adding DMA writes to SRAM produced negligible additional slowdown because the AHB5 crossbar isolates high-priority core requests from lower-priority DMA accesses on zero-wait-state subordinates.

### Phase 2: Targeting XIP Instruction Cache & QMI (Victim Data in SRAM)

Even when `dijkstra_AdjMatrix` is placed in fast SRAM, Core 0's **instruction fetches** still pass through the shared 16 kB XIP cache and QMI.

From the cache geometry (8-byte line = 3 offset bits; 2 banks = 1 bank bit; 512 sets/bank = 9 index bits):

- `0x100013ea` maps to set/line **318** (Bank 1), and `0x10001500` maps to set/line **336** (Bank 0).
- The `dijkstra_find` loop spans `288` bytes (`36` sets). By accessing addresses separated by an `8 kB` (`0x2000`) way-stride across those sets, Core 1 can evict both ways of Core 0's hot instruction lines.

Combining Core 1 cache-line thrashing with DMA QMI saturation produced a steep escalation in victim execution time:

| Step | Attacker Strategy (`SRAM` Data Mode)                                                                  | Measured Cost (cycles) | Key Insight                                                  |
| :--- | :---------------------------------------------------------------------------------------------------- | :--------------------- | :----------------------------------------------------------- |
| 1    | Core 1 XIP thrashing (`dijkstra_find` range) + DMA reading uncached Flash $\rightarrow$ SRAM          | `37,955,127`           | Cache misses force Core 0 onto the QMI bus against DMA       |
| 2    | Core 1 writing directly to PSRAM addresses                                                            | `51,444,894`           | Adds Core 1 QMI write traffic alongside XIP misses           |
| 3    | Core 1 XIP thrashing + DMA reading uncached Flash (Even port) $\rightarrow$ uncached PSRAM (Odd port) | `63,035,395`           | Both DMA read and write saturate the shared QMI bus          |
| 4    | Expanded eviction coverage (`Pages = 4`: `enqueue` + `dequeue` + `find`)                              | `65,414,498`           | Evicts auxiliary queue-management code as well               |
| 5    | _(Regression)_ DMA uncached PSRAM $\rightarrow$ uncached PSRAM                                        | `54,621,856`           | Less effective than Flash-to-PSRAM DMA contention            |
| 6    | Tightened eviction coverage (`Pages = 3`)                                                             | `68,911,696`           | Higher eviction frequency per loop iteration                 |
| 7    | **Removed `dequeue`; targeted `enqueue` and `find` separately (`Pages = 3`)**                         | **`69,512,348`**       | Focuses thrashing bandwidth on the hottest instruction lines |

### Phase 3: External PSRAM Data Modes (`PSRAM_CACHED` & `PSRAM_UNCACHED`)

Applying the finalized Phase 2 attacker (targeted `enqueue`/`find` XIP thrashing + Flash-to-PSRAM uncached DMA) to the two PSRAM data placements yielded:

| Victim Data Placement             | Baseline (cycles) | Contended Cost (cycles) | Slowdown   | Contention Mechanism                                                                  |
| :-------------------------------- | :---------------- | :---------------------- | :--------- | :------------------------------------------------------------------------------------ |
| **On-chip SRAM**                  | `572,263`         | `69,512,348`            | **121.5×** | Instruction-fetch XIP misses competing for QMI                                        |
| **PSRAM Cached (`0x11000000`)**   | `575,558`         | **`70,394,957`**        | **122.3×** | Both instructions and the `10,000 B` matrix share the 16 kB XIP cache and QMI         |
| **PSRAM Uncached (`0x15000000`)** | `647,877`         | **`70,330,583`**        | **108.6×** | Matrix accesses bypass cache and collide directly on QMI with DMA & instruction fills |

---

## Debugging Notes & Design Trade-offs

1. **Crossbar Isolation Stops at the QSPI Pins**:
   On-chip word-striped SRAM absorbed cross-core interference well (`7.4%` gain in our initial SRAM test). In contrast, once execution depended on external QSPI memory (either for unpinned Flash instructions or PSRAM data), the shared 16 kB cache and single QMI interface became an acute serialization bottleneck (`> 1.8×` increase from step 1 to step 7).
2. **Targeted Cache Eviction Beats Broad Sweeps**:
   Sweeping 4 pages across `dijkstra_enqueue`, `dijkstra_dequeue`, and `dijkstra_find` (`65.4M`) was outperformed by tightly targeting `enqueue` and `find` with 3 pages (`69.5M`). Smaller, hotter eviction footprints increase the probability that a victim line is evicted _before_ its next loop iteration.
3. **Real-Time Mitigation Strategies on RP2350**:
   To preserve bounded WCET for hard real-time tasks when a second core or DMA uses QMI:
   - **Relocate time-critical code to SRAM** (e.g., `__not_in_flash_func`) so instruction fetches never traverse XIP/QMI.
   - **Use XIP Cache Pinning (`0x18000000 | 0x7`)**: RP2350 supports locking specific Flash address ranges into a cache way (`Pinned` state), preventing background core or DMA traffic from evicting deterministic control loops.
   - **Isolate Trace Buffers**: When profiling with tools like RT-Trace, store trace buffers in core-local SRAM (`scratch_x` / `scratch_y`) rather than PSRAM to avoid introducing extra QMI probe interference.
