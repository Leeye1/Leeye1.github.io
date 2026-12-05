---
layout: post
title: "Evaluating a RISC-V Branch Target Buffer on FPGA: IPC Gains vs. Fmax and Area Scaling"
date: 2026-12-05 21:30:00 +0100
description: Design and FPGA synthesis evaluation of 1-bit and 2-bit Branch Target Buffers (2 to 512 entries) on a 5-stage RV32I pipeline, quantifying IPC, Fmax, effective MIPS throughput, and logic-cell overhead.
tags: [computer-architecture, risc-v, branch-prediction, btb, systemverilog, fpga]
categories: [computer-architecture, hardware-design]
---

## Context & Problem Statement

In a classic 5-stage RV32I pipelined processor (`IF`, `ID`, `EX`, `MEM`, `WB`) where branch conditions and target addresses are resolved in the Execute (`EX`) stage, control hazards create a major throughput bottleneck. Under a static **predict-not-taken** policy, sequential fall-through instructions (`PC + 4`, `PC + 8`) enter `IF` and `ID` before `EX` resolves the branch. Every taken branch or jump therefore forces a 2-cycle pipeline flush—discarding two cycles of work.

Earlier IS2202 experiments on loop unrolling across six embedded benchmarks (`crc32`, `fib`, `matmul`, `memcpy`, `sieve`, `sort`)—comparing the single-issue Lab 1 baseline against a dual-issue extension—showed that reducing dynamic branch frequency via unrolling substantially increased IPC (e.g., `crc32` rose from `0.816` to `0.960` on the single-issue core and from `0.899` to `1.197` on the dual-issue core; `sieve` rose from `0.680` to `0.824`).

{% include figure.liquid loading="eager" path="assets/img/posts/2026-12-05-riscv-branch-target-prediction/fig1-unrolling-motivation.png" class="img-fluid rounded z-depth-1" caption="Figure 1: Benchmark IPC comparison with and without loop unrolling across single-issue (Lab 1) and dual-issue (Lab 2) RISC-V cores, illustrating the impact of branch frequency." %}

While software loop unrolling reduces the number of dynamic branches, hardware **dynamic branch prediction** targets the 2-cycle penalty directly. In this advanced project, we design, integrate, and synthesize a **Branch Target Buffer (BTB)** with both **1-bit** and **2-bit saturating counter** predictors, sweeping buffer capacity from **2 to 512 entries** on a **DE10-Lite FPGA** (`riscv_0` baseline with an 8 kB M9K scratchpad memory).

> **Evaluation Target & Workload**: All BTB IPC, $F_{\max}$, effective throughput, and resource-utilization measurements below were collected using the **`starfield.bin`** binary benchmark (`5,190` bytes) running on the `riscv_0` core synthesized for the **DE10-Lite** FPGA in Intel Quartus Prime.

---

## System Architecture & Implementation Details

### 1. Why a BTB Instead of a Tagless BHT?

A **Branch History Table (BHT)**—shown below—indexes a table of 2-bit counters using only the low bits of the instruction `PC`. Because it stores **no tags** and **no target addresses**, the processor cannot redirect `PC` until the instruction is decoded in `ID` and its branch offset is added to `PC`. Even when a taken branch is predicted accurately, the `PC + 4` instruction fetched in Cycle 2 must still be flushed, leaving a **1-cycle penalty**.

{% include figure.liquid loading="eager" path="assets/img/posts/2026-12-05-riscv-branch-target-prediction/fig2-bht-pipeline-architecture.png" class="img-fluid rounded z-depth-1" caption="Figure 2: Tagless Branch History Table (BHT) architecture. Target computation in ID still leaves a 1-cycle penalty on correctly predicted taken branches." %}

By contrast, a **Branch Target Buffer (BTB)** acts as a small hardware cache located directly in the **`IF` stage** and accessed in parallel with instruction memory fetch:

{% include figure.liquid loading="eager" path="assets/img/posts/2026-12-05-riscv-branch-target-prediction/fig3-btb-pipeline-integration.png" class="img-fluid rounded z-depth-1" caption="Figure 3: Pipeline integration of the Branch Target Buffer (BTB) in the IF stage with EX-stage resolution, target update, and misprediction redirect." %}

Because each BTB entry stores the **branch `PC` tag**, the **predicted target `PC`**, and optional **prediction state bits**, a tag match in `IF` immediately supplies `next_pred_pc` by the end of the fetch cycle:

{% include figure.liquid loading="eager" path="assets/img/posts/2026-12-05-riscv-branch-target-prediction/fig4-btb-lookup-structure.png" class="img-fluid rounded z-depth-1" caption="Figure 4: BTB lookup flow—matching the fetched PC against stored branch tags to select either the predicted target PC (hit) or PC + 4 (miss)." %}

This eliminates the `ID`-stage delay completely and reduces the correctly predicted taken-branch penalty to **0 cycles**:

| Prediction    | Actual Outcome | BHT Penalty (ID Target) | BTB Penalty (IF Target) | Pipeline Behavior (BTB)                                                 |
| :------------ | :------------- | :---------------------- | :---------------------- | :---------------------------------------------------------------------- |
| **Not Taken** | **Not Taken**  | `0` cycles              | `0` cycles              | Sequential `PC + 4`, `PC + 8` fetch confirmed in `EX`                   |
| **Taken**     | **Taken**      | `1` cycle               | **`0` cycles**          | `IF` fetches directly from `predicted` target in the next cycle         |
| **Not Taken** | **Taken**      | `2` cycles              | `2` cycles              | `EX` detects `untaken_miss`, flushes `IF` and `ID`, redirects to target |
| **Taken**     | **Not Taken**  | `2` cycles              | `2` cycles              | `EX` detects `taken_miss`, flushes `IF` and `ID`, redirects to `PC + 4` |

### 2. Pipeline Interface & Packet Extensions

To let `EX` verify whether `IF`'s speculative fetch was correct, `pred_next_pc` propagates alongside `pc` through the `IF/ID` and `ID/EX` pipeline packets. In `EX`, the actual resolved outcome and target are compared against `decoded.pred_next_pc`, producing a `Redirect` packet back to `IF` and the `BTB`:

```systemverilog
typedef struct packed {
  logic [BTB_TAG_SIZE : 0] tag;       // [TAG : index : 2 LSB] <= pc address
  logic [11:0]             predicted; // PC[13:2]; 4-byte aligned within 8 kB scratchpad space
} BTB_Entry;

typedef enum logic [2:0] {
  TAKEN_MISS,
  UNTAKEN_MISS,
  TAKEN_HIT,
  UNTAKEN_HIT,
  UPDATE_NONE
} Update_t;

typedef struct packed {
  logic    taken;
  Word     pc;
  Word     target;
  Update_t update;
} Redirect;
```

Note that storing `target[13:2]` (12 bits, leveraging 4-byte instruction alignment in the scratchpad memory space) avoids storing redundant full 32-bit target words in every BTB entry.

### 3. 1-Bit vs. 2-Bit Prediction Update Logic

#### 1-Bit Direct-Mapped BTB

In the 1-bit design, each entry carries a single `valid_bits[index]` bit indicating whether a tag-matched branch should be predicted taken. Because a correct prediction leaves the state unchanged, **updates only occur when `redirect.taken` is asserted** (i.e., on misprediction). Non-branch instructions never trigger a redirect and therefore never pollute the BTB:

```systemverilog
always_ff @(posedge clk) begin
  if (reset) begin
    valid_bits <= '0;
  end else if (redirect.taken) begin
    if (redirect.update == TAKEN_MISS) begin
      // Predicted taken, actually not taken -> invalidate entry
      valid_bits[write_index] <= 1'b0;
    end else begin
      // Predicted not taken (or wrong target), actually taken -> allocate/update entry
      valid_bits[write_index]        <= 1'b1;
      entries[write_index].tag       <= redirect.pc[BTB_TAG_MSB : BTB_TAG_LSB];
      entries[write_index].predicted <= redirect.target[13:2];
    end
  end
end
```

#### 2-Bit Saturating Counter BTB

For nested loops, a 1-bit predictor suffers **two mispredictions** per outer-loop iteration (once on loop exit, and again on loop re-entry). Replacing the single valid bit with a 2-bit saturating counter (`11` Strong Taken, `10` Weak Taken, `01` Weak Not Taken, `00` Strong Not Taken) adds hysteresis so a single anomalous branch exit does not flip the prediction:

{% include figure.liquid loading="eager" path="assets/img/posts/2026-12-05-riscv-branch-target-prediction/fig5-2bit-saturating-counter.png" class="img-fluid rounded z-depth-1" caption="Figure 5: 2-bit saturating counter state transition diagram used per BTB entry." %}

Unlike the 1-bit predictor, a 2-bit BTB **must update its counter even on correct predictions** (`TAKEN_HIT` strengthens `10 -> 11`; `UNTAKEN_HIT` strengthens `01 -> 00`). At the same time, `EX` must explicitly filter out non-branch instructions (`UPDATE_NONE`) because ordinary sequential instructions share `pred_next_pc == pc + 4` and `!taken` with `UNTAKEN_HIT`:

```systemverilog
assign is_branch_inst = decoded.valid && (decoded.jump != J_NONE) && (decoded.jump != J_HALT) && !hold;
assign taken_miss     = (decoded.pred_next_pc != decoded.pc + 4) & !taken;
assign untaken_miss   = (decoded.pred_next_pc != redirect.target) & taken;

always_comb begin
  redirect.target = taken ? branch_target : (decoded.pc + 32'd4);
  redirect.pc     = decoded.pc;
  redirect.taken  = decoded.valid & (taken_miss | untaken_miss | (decoded.jump == J_HALT)) & ~hold;
  redirect.update = !is_branch_inst ? UPDATE_NONE :
                    untaken_miss    ? UNTAKEN_MISS :
                    taken_miss      ? TAKEN_MISS :
                    taken           ? TAKEN_HIT : UNTAKEN_HIT;
end
```

When `redirect.update != UPDATE_NONE`:

- If `write_tag_match` holds, `pred_bits[write_index]` transitions via the 2-bit FSM (`next_state`), and `entries[write_index].predicted` is refreshed if `redirect.taken && redirect.update == UNTAKEN_MISS` (handling indirect `JALR` target changes).
- If the tag misses and `redirect.taken && redirect.update == UNTAKEN_MISS`, a newly encountered taken branch is allocated into the slot with state initialized to `2'b11`.

```systemverilog
always_comb begin
  next_state = write_state;
  case (write_state)
    2'b01: next_state = (redirect.update == UNTAKEN_HIT) ? 2'b00 : 2'b11;
    2'b00: next_state = (redirect.update == UNTAKEN_HIT) ? 2'b00 : 2'b01;
    2'b10: next_state = (redirect.update == TAKEN_HIT)   ? 2'b11 : 2'b00;
    2'b11: next_state = (redirect.update == TAKEN_HIT)   ? 2'b11 : 2'b10;
  endcase
end

always_ff @(posedge clk) begin
  if (reset) begin
    for (int i = 0; i < BTB_SIZE; i++) begin
      pred_bits[i]         <= 2'b01;
      entries[i].tag       <= '0;
      entries[i].predicted <= '0;
    end
  end else if (redirect.update != UPDATE_NONE) begin
    if (write_tag_match) begin
      pred_bits[write_index] <= next_state;
      if (redirect.taken && redirect.update == UNTAKEN_MISS) begin
        entries[write_index].predicted <= redirect.target[13:2];
      end
    end else if (redirect.taken && redirect.update == UNTAKEN_MISS) begin
      pred_bits[write_index]         <= 2'b11;
      entries[write_index].tag       <= redirect.pc[BTB_TAG_MSB : BTB_TAG_LSB];
      entries[write_index].predicted <= redirect.target[13:2];
    end
  end
end
```

---

## Experimental Results & Scaling Analysis

We synthesized and evaluated **19 processor configurations** in Intel Quartus Prime targeting the **DE10-Lite** FPGA on the `starfield.bin` benchmark: the baseline `Lab 1` core without BTB, plus **1-bit** and **2-bit** BTB variants across **2, 4, 8, 16, 32, 64, 128, 256, and 512 entries**.

### 1. IPC, Maximum Clock Frequency ($F_{\max}$), and Effective Throughput (IPS)

{% include figure.liquid loading="eager" path="assets/img/posts/2026-12-05-riscv-branch-target-prediction/fig6-btb-performance-scaling.png" class="img-fluid rounded z-depth-1" caption="Figure 6: BTB scaling across 2–512 entries: (a) IPC saturation around 128 entries, (b) Fmax degradation and critical-path shift, and (c) inverted-U effective throughput peaking at 50.21 MIPS (64-entry, 2-bit)." %}

| Configuration               | IPC         | $F_{\max}$ (MHz) | Throughput (MIPS) | Synthesis Critical Path                                                                       |
| :-------------------------- | :---------- | :--------------- | :---------------- | :-------------------------------------------------------------------------------------------- |
| **Lab 1 — Without BTB**     | `0.756`     | **`61.32`**      | `46.36`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect to IF.pc`      |
| **1-bit BTB — 2 Entries**   | `0.870`     | `56.93`          | `49.53`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect to IF.pc`      |
| **1-bit BTB — 4 Entries**   | `0.873`     | `54.91`          | `47.94`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect to IF.pc`      |
| **1-bit BTB — 8 Entries**   | `0.873`     | `54.84`          | `47.88`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |
| **1-bit BTB — 16 Entries**  | `0.878`     | `56.76`          | `49.84`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect to IF.pc`      |
| **1-bit BTB — 32 Entries**  | `0.883`     | `54.90`          | `48.48`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |
| **1-bit BTB — 64 Entries**  | `0.890`     | `53.87`          | `47.94`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |
| **1-bit BTB — 128 Entries** | `0.892`     | `53.38`          | `47.61`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |
| **1-bit BTB — 256 Entries** | `0.892`     | `51.87`          | `46.27`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |
| **1-bit BTB — 512 Entries** | `0.892`     | `50.30`          | `44.87`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |
| **2-bit BTB — 2 Entries**   | `0.873`     | `53.96`          | `47.11`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |
| **2-bit BTB — 4 Entries**   | `0.874`     | `54.44`          | `47.58`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect to IF.pc`      |
| **2-bit BTB — 8 Entries**   | `0.878`     | `55.22`          | `48.48`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |
| **2-bit BTB — 16 Entries**  | `0.890`     | `54.58`          | `48.58`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |
| **2-bit BTB — 32 Entries**  | `0.902`     | `55.50`          | `50.06`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |
| **2-bit BTB — 64 Entries**  | `0.908`     | `55.30`          | **`50.21`**       | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |
| **2-bit BTB — 128 Entries** | **`0.911`** | `53.38`          | `48.63`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |
| **2-bit BTB — 256 Entries** | `0.910`     | `53.30`          | `48.50`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |
| **2-bit BTB — 512 Entries** | **`0.911`** | `50.57`          | `46.07`           | `MEM (Scratchpad load) -> WB (Data Align) -> Fwd to EX Branch Eval -> Redirect update to BTB` |

Three clear patterns emerge from the measured data:

1. **IPC Saturates at 128 Entries**: Adding even a 2-entry BTB immediately lifts IPC from `0.756` to `0.870` (1-bit) and `0.873` (2-bit). Beyond `128` entries, IPC flattens completely at **`0.892`** (1-bit, **+18.0%**) and **`0.911`** (2-bit, **+20.5%**), showing that 128 slots already cover the active branch working set without capacity conflicts.
2. **Critical-Path Shift Drives** $F_{\max}$ **Downward**: While the baseline core achieves `61.32 MHz`, scaling the BTB shifts the slowest combinational path from the `IF.pc` redirect multiplexer onto the **`Redirect update to BTB buffer`** write/comparison network. By 512 entries, $F_{\max}$ drops by roughly **18%** (`50.30 MHz` for 1-bit; `50.57 MHz` for 2-bit).
3. **Inverted-U Net Throughput** ($\text{IPS} = \text{IPC} \times F_{\max}$): Effective instruction throughput peaks at **64-entry 2-bit (`50.21 MIPS`, +8.3% over baseline)**, closely followed by **32-entry 2-bit (`50.06 MIPS`)**. At 256 and 512 entries, IPC gains vanish while $F_{\max}$ continues to fall, pulling 512-entry throughput (`44.87 MIPS` 1-bit; `46.07 MIPS` 2-bit) **below the unpredicted `46.36 MIPS` baseline**.

### 2. FPGA Resource Scaling & Performance–Area Trade-off

{% include figure.liquid loading="eager" path="assets/img/posts/2026-12-05-riscv-branch-target-prediction/fig7-btb-resource-scaling.png" class="img-fluid rounded z-depth-1" caption="Figure 7: FPGA resource scaling across BTB capacities: (a) total core logic cells (riscv_0) and (b) exponential growth of BTB logic cells and flip-flop registers." %}

| BTB Entries | 1-bit Core LCs (Overhead) | 1-bit Core Regs (Overhead) | 1-bit BTB LCs / Regs | 2-bit Core LCs (Overhead) | 2-bit Core Regs (Overhead) | 2-bit BTB LCs / Regs | Memory Bits / M9K |
| :---------- | :------------------------ | :------------------------- | :------------------- | :------------------------ | :------------------------- | :------------------- | :---------------- |
| **No BTB**  | `3,863` (`+0`)            | `1,743` (`+0`)             | `0 / 0`              | `3,863` (`+0`)            | `1,743` (`+0`)             | `0 / 0`              | `131,072` / `16`  |
| **2**       | `4,032` (`+169`)          | `1,855` (`+112`)           | `126 / 54`           | `4,126` (`+263`)          | `1,764` (`+21`)            | `149 / 50`           | `131,072` / `16`  |
| **4**       | `4,106` (`+243`)          | `1,857` (`+114`)           | `182 / 96`           | `4,183` (`+320`)          | `1,811` (`+68`)            | `223 / 96`           | `131,072` / `16`  |
| **8**       | `4,201` (`+338`)          | `1,950` (`+207`)           | `308 / 193`          | `4,319` (`+456`)          | `1,899` (`+156`)           | `359 / 184`          | `131,072` / `16`  |
| **16**      | `4,406` (`+543`)          | `2,121` (`+378`)           | `496 / 357`          | `4,451` (`+588`)          | `2,103` (`+360`)           | `580 / 352`          | `131,072` / `16`  |
| **32**      | `4,839` (`+976`)          | `2,395` (`+652`)           | `917 / 665`          | `5,060` (`+1,197`)        | `2,385` (`+642`)           | `1,093 / 672`        | `131,072` / `16`  |
| **64**      | `5,535` (`+1,672`)        | `3,012` (`+1,269`)         | `1,672 / 1,257`      | `6,007` (`+2,144`)        | `2,997` (`+1,254`)         | `2,069 / 1,280`      | `131,072` / `16`  |
| **128**     | `6,907` (`+3,044`)        | `4,166` (`+2,423`)         | `3,067 / 2,405`      | `7,631` (`+3,768`)        | `4,216` (`+2,473`)         | `3,774 / 2,435`      | `131,072` / `16`  |
| **256**     | `9,706` (`+5,843`)        | `6,151` (`+4,408`)         | `5,855 / 4,386`      | `11,332` (`+7,469`)       | `6,388` (`+4,645`)         | `7,490 / 4,610`      | `131,072` / `16`  |
| **512\***   | `14,438` (`+10,575`)      | `10,031` (`+8,288`)        | `10,607 / 8,261`     | `16,718` (`+12,855`)      | `10,488` (`+8,745`)        | `12,899 / 8,714`     | `131,072` / `16`  |

_\*Note: In the raw Quartus summary CSV, the 512-entry 1-bit configuration row carried a duplicate `BTB 256 Entries` label; its resource counts (`14,438` LCs / `10,031` Regs) correspond to the 512-entry synthesis point._

Because **Memory Bits (`131,072`)** and **M9K Blocks (`16`)** remain constant across every single configuration, Quartus synthesized the entire BTB array out of **distributed flip-flops and combinational logic cells** rather than block RAM. At 512 entries, the 2-bit BTB alone consumes `12,899` logic cells—more than **3.3× the size of the entire baseline CPU core** (`3,863` LCs).

{% include figure.liquid loading="eager" path="assets/img/posts/2026-12-05-riscv-branch-target-prediction/fig8-btb-performance-area-tradeoff.png" class="img-fluid rounded z-depth-1" caption="Figure 8: Performance–area Pareto frontier plotting effective throughput (MIPS) against total core logic cells (riscv_0)." %}

Evaluating **effective throughput per logic cell** places the Pareto sweet spot cleanly at **32–64 entries with 2-bit prediction** (or **16-entry 1-bit** under strict area budgets):

- **32-entry 2-bit**: `50.06 MIPS` at `5,060` LCs (`+31.0%` core area vs. No BTB).
- **64-entry 2-bit**: **`50.21 MIPS`** peak at `6,007` LCs (`+55.5%` core area vs. No BTB).
- **16-entry 1-bit**: `49.84 MIPS` at `4,406` LCs (`+14.1%` core area vs. No BTB).

---

## Debugging Notes & Design Trade-offs

1. **Synthesizing BTB as Registers vs. M9K BRAM**:
   Distributed flip-flops allow synchronous single-cycle reset (`for (int i = 0; i < BTB_SIZE; i++)`) and asynchronous combinational read-modify-write during `IF` and `EX`. However, large register arrays force wide multiplexers on both lookup and `EX` update paths, explaining why `Redirect update to BTB buffer` becomes the timing bottleneck once capacity reaches 8–32 entries. Scaling a BTB beyond 64–128 entries on an FPGA requires mapping the tag/target arrays onto **dual-port M9K BRAM** (one port for `IF` read, one port for `EX` update) and handling initialization without single-cycle bulk clear.
2. **Preventing Non-Branch Corruption in 2-Bit Predictors**:
   In a 1-bit BTB, updating only on `redirect.taken` implicitly isolates the buffer from non-branch instructions. In a 2-bit BTB, correct predictions (`TAKEN_HIT`, `UNTAKEN_HIT`) must also update the saturating counter. Without gating updates via `is_branch_inst` (`UPDATE_NONE` for ALU/load/store instructions), ordinary fall-through instructions (`pred_next_pc == pc + 4` and `!taken`) would falsely register as `UNTAKEN_HIT` events.
3. **IPC Alone Misleads Microarchitectural Sizing**:
   If evaluated solely by cycle-level IPC, the 512-entry 2-bit BTB (`0.911` IPC) looks optimal. When combined with FPGA synthesis timing (`50.57 MHz`) and area (`16,718` LCs), it delivers **lower wall-clock throughput (`46.07 MIPS`) than the unpredicted baseline (`46.36 MIPS`)** while quadrupling core logic usage. Co-optimizing IPC, $F_{\max}$, and LE footprint identifies **32–64 entries (2-bit)** as the practical hardware optimum.
