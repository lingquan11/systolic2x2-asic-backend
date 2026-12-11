[English](#english) | [中文](#中文)

![Verilog](https://img.shields.io/badge/Verilog-111111?style=flat-square) ![SKY130](https://img.shields.io/badge/SKY130-555555?style=flat-square) ![License: MIT](https://img.shields.io/badge/License:_MIT-555555?style=flat-square)

---

## English

# systolic2x2: The Full Open-Source ASIC Backend Flow for a 2×2 Systolic Array

**Contents**

- [What This Is](#what-this-is)
- [How the Backend Was Implemented](#how-the-backend-was-implemented)
- [How Far It Got](#how-far-it-got)
- [Defects and Limitations](#defects-and-limitations)
- [Directory](#directory)
- [How to Reproduce (Read Before You Run)](#how-to-reproduce-read-before-you-run)
- [What the Repository Contains](#what-the-repository-contains)
- [My Own Takeaways](#my-own-takeaways)

## What This Is

A digital IC design of a 2×2 output-stationary systolic array (8-bit signed inputs, 32-bit signed outputs). After the front end (SPEC, RTL, functional verification, logic synthesis) was completed and accepted, the backend was run end to end with an open-source EDA toolchain and the SKY130 open PDK: formal equivalence → technology mapping → STA → placement and routing → GDS → DRC/LVS.

## How the Backend Was Implemented

![ASIC backend flow](docs/backend-flow.svg)

*The backend flow and where each stage landed; timing is the one stage not fully closed (see Defects and Limitations).*

Toolchain: Yosys/eqy (OSS CAD Suite), OpenSTA, OpenROAD, Magic, Netgen, KLayout; the PDK is sky130A (sky130_fd_sc_hd library, single tt_025C_1v80 corner).

1. Formal equivalence: eqy partitioned proof. In the first version, partitioning split the same physical net into several unrelated inputs, and 28 partitions reported false counterexamples; after flattening merged the aliased nets, 17 of 21 partitions PASSed, and the remaining 4 accumulation partitions ran the PDR engine for a long time without a conclusion, so a combinational proof cut at register boundaries filled the gap (prove each register's next-state function one by one, with a negative control verifying that the proof flow itself is valid), and sequential equivalence followed by induction over cycles.
2. Technology mapping: the delivered netlist is behavioral, so it was re-synthesized and then mapped to sky130 standard cells: 2243 cells, area 19215 µm², 182 flip-flops.
3. STA: OpenSTA analysis; the SDC is a 10 ns trial assumption (not a design specification), single tt corner.
4. Physical flow: LibreLane was incompatible with the older local OpenROAD, so a direct scripted OpenROAD flow was used instead: floorplan (216.64×216.64 µm) → tapcell → power network → placement → repair_design → CTS → repair_timing → routing; detailed routing violations converged from 984 to 0; the DEF was written out to GDS (7.37 MB) via Magic, and the instance count KLayout read back from the GDS matches the DEF.
5. DRC/LVS: Magic ran a full DRC under the sky130A rules; for LVS, Magic extracted the layout and Netgen compared it against the post-layout netlist exported from the DEF.

## How Far It Got

- Formal equivalence: PASS (under the combinational-argument framing; limitations in the next section)
- Technology mapping: done, 2243 cells / 19215 µm²
- STA: done, but setup did not converge. The directly synthesized WNS was −1.69 ns; after routing, the main figure is −0.25 ns (the other parasitic views are −0.50 ns and +0.001 ns, of which +0.001 ns ignores wire capacitance and is not trustworthy); hold is met; the post-routing equivalent fmax is about 97.6 MHz. The critical path is the 23-level carry chain of the multiplier feeding directly into the 32-bit accumulator, and all violating endpoints are in the accumulator's high bits.
- Physical flow: done, 0 routing violations, GDS produced
- DRC: 0 violations
- LVS: Circuits match uniquely (devices 2295 = 2295, nets 2332 = 2332)
- DFT: not performed

## Defects and Limitations

1. Timing not converged: under the 10 ns target, routing still leaves 0.25 ns; the constraint was not relaxed, and no rerun with stronger timing repair was done either. The root cause is the over-long accumulator carry chain; the structural fix is to add a pipeline stage between the multiply and the accumulate, which was not done.
2. Not a foundry sign-off: the DRC/LVS are open-source rule implementations; no dedicated checks such as antenna or density were done; STA has only the tt corner, the parasitics are estimates (no post-routing RC extraction), and the SDC is a trial assumption rather than a real specification.
3. The equivalence conclusion rests on a combinational argument: eqy itself never reported PASS on the full design; the conclusion is stitched together from the partitioned proofs plus the register-cut proofs; no formal equivalence was run between the mapped netlist and the delivered netlist, and the LVS compared the netlist exported from the DEF, not the mapped netlist.
4. During LVS extraction, the li1/mcon shapes in the fill cell library copies were removed; whether the li1 of the fill cells in the actual GDS causes false connectivity is outside this run's coverage.
5. Low flow engineering maturity: OpenROAD is an old 2022 version with a hand-written script flow, and the standard LibreLane flow was never brought up; operational incidents such as empty runs falsely succeeding and logs being overwritten did occur, and are all recorded as they happened in the process log.
6. Small scale: only a 2×2 teaching-grade design; unverified at larger scales or higher utilization.

## Directory

| Path | Contents |
|---|---|
| `rtl/` | RTL (`systolic2x2.v`), self-checking testbench, golden model `golden.py`, test vectors |
| `synth/` | Yosys synthesis scripts, statistics and the generic netlist |
| `backend/` | Physical flow script `flow.tcl`, SDC, sky130 mapped netlist, STA/DRC/LVS reports, final DEF |
| `docs/` | `SPEC.md` specification, `RESULT.md` front-end results, `BACKEND_RESULT.md` backend results and tool versions |

## How to Reproduce (Read Before You Run)

- Tools and versions are in Section 2 of `docs/BACKEND_RESULT.md`: Yosys 0.70, OpenSTA 2.3.1, OpenROAD 2.0_3175 (old 2022 version), Magic 8.3.678, Netgen 1.5.272, KLayout 0.30.13, PDK sky130A.
- Front-end simulation (in the `rtl/` directory; the testbench reads `vectors.hex` from the current directory): `iverilog -g2005 -o sim tb_systolic2x2.v systolic2x2.v && vvp sim`. The command is given according to the file layout and **has not been re-tested in this repository**; `docs/RESULT.md` records the results from iverilog 12.0.
- Synthesis (in the `rtl/` directory; the script reads `systolic2x2.v` by relative path and writes `logs/`): `mkdir -p logs && yosys ../synth/synth.ys`. Also not re-tested in this repository.
- Backend: the paths in `backend/flow.tcl` (`/home/hatch/workspace/...`) are absolute paths on the author's machine; running it directly will fail — change them to your own PDK and working directory first. **This flow has no one-click reproduction**; the repository preserves evidence and scripts, not a portable flow.

## What the Repository Contains

This repository contains the RTL and testbench, the golden model, the synthesis netlist, the sky130 mapped netlist, the STA/DRC/LVS reports and the final DEF. The GDS is a binary file (7.37 MB) and is not stored in this repository; it is kept in the full delivery package systolic2x2_full.zip; the per-round backend process records are the original logs listed in docs/BACKEND_RESULT.md (not in this repository).

## My Own Takeaways

This backend flow was executed by a Coding Agent under AI orchestration; my role was setting the goals, setting the acceptance criteria, and reading the conclusions. Many steps along the way I had the AI skip past: why the eqy partitioning reported false counterexamples, how the cut proof is modeled, what each step of the OpenROAD script does, how the DRC/LVS configurations are pinned down — I have not walked through these myself. For now this repository is archived as evidence that "the flow ran through"; my next step is to take one full day and rerun this flow by hand from RTL to GDS, turning the skipped parts into my own understanding. Until then, I will not claim this flow as something I have independently mastered.

---

## 中文

# systolic2x2：2×2脉动阵列的开源ASIC后端全流程

**目录**

- [这是什么](#这是什么)
- [后端怎么实现](#后端怎么实现)
- [实现到哪一步](#实现到哪一步)
- [缺陷与限定](#缺陷与限定)
- [目录](#目录)
- [怎么复现（读懂再跑）](#怎么复现读懂再跑)
- [仓库内容说明](#仓库内容说明)
- [关于我自己的沉淀](#关于我自己的沉淀)

## 这是什么

2×2输出驻留脉动阵列（8位有符号输入、32位有符号输出）的数字IC设计。前端（SPEC、RTL、功能验证、逻辑综合）完成并验收后，用开源EDA工具链与SKY130开源PDK把后端完整跑了一遍：形式等价→工艺映射→STA→布局布线→GDS→DRC/LVS。

## 后端怎么实现

![ASIC 后端流程](docs/backend-flow.svg)

*后端流程与每一步的落点；时序是唯一没有完全收敛的一步（见「缺陷与限定」）。*

工具链：Yosys/eqy（OSS CAD Suite）、OpenSTA、OpenROAD、Magic、Netgen、KLayout；PDK为sky130A（sky130_fd_sc_hd库，tt_025C_1v80单角）。

1. 形式等价：eqy分区证明。第一版因分区把同一物理线拆成多个互不相关的输入，28个分区报假反例；flatten合并别名线后，21个分区中17个PASS，剩下4个累加分区PDR引擎长时间无结论，改用寄存器边界切割的组合证明补全（逐个寄存器证明其下一状态函数，并做负对照验证证明流程本身有效），再按拍归纳得到时序等价。
2. 工艺映射：交付网表是行为式的，先重新综合，再映射到sky130标准单元：2243个单元，面积19215µm²，182个触发器。
3. STA：OpenSTA分析，SDC为10ns试跑假设（不是设计规格），tt单角。
4. 物理流程：LibreLane与本机旧版OpenROAD不兼容，改用OpenROAD直接脚本流：floorplan（216.64×216.64µm）→tapcell→电源网络→布局→repair_design→CTS→repair_timing→布线，详细布线违例从984收敛到0；DEF经Magic写出GDS（7.37MB），KLayout读回的实例数与DEF一致。
5. DRC/LVS：Magic按sky130A规则做全量DRC；LVS用Magic提取版图、Netgen比对DEF导出的布局后网表。

## 实现到哪一步

- 形式等价：PASS（组合论证口径，限定见下节）
- 工艺映射：完成，2243个单元/19215µm²
- STA：完成，但setup未收敛。综合直出WNS为−1.69ns；布线后主口径−0.25ns（其余寄生口径−0.50ns与+0.001ns，其中+0.001ns未计线电容、不可信），hold满足；布线后等效fmax约97.6MHz。关键路径是乘法器直串32位累加器的23级进位链，违例端点全在累加器高位。
- 物理流程：完成，布线违例0，GDS已产出
- DRC：0违例
- LVS：Circuits match uniquely（器件2295=2295，线网2332=2332）
- DFT：未执行

## 缺陷与限定

1. 时序未收敛：10ns目标下布线后还差0.25ns，未放宽约束，也未加大时序修复力度重跑。根源是累加器进位链过长，结构性的修法是给乘加之间加流水级，未做。
2. 不是foundry签核：DRC/LVS为开源规则实现，未做antenna、density等专项检查；STA只有tt单角，寄生是估算值（未做布线后RC抽取），SDC是试跑假设而非真实规格。
3. 等价结论带组合论证前提：eqy本身从未对全设计报过PASS，结论靠分区证明加寄存器切割证明拼接；映射网表与交付网表之间未做形式等价，LVS比对的是DEF导出网表而非映射网表。
4. LVS提取时清除了fill单元库副本中的li1/mcon形状，实际GDS里fill的li1是否造成伪连通，不在本次覆盖内。
5. 流程工程化程度低：OpenROAD为2022年旧版、手写脚本流，LibreLane标准流程未跑通；过程中出现过空跑假成功、日志被覆盖等操作事故，均已在过程记录中如实标注。
6. 规模小：仅2×2教学级设计，更大规模、更高利用率下未验证。

## 目录

| 路径 | 内容 |
|---|---|
| `rtl/` | RTL（`systolic2x2.v`）、自检测试台、金标准模型 `golden.py`、测试向量 |
| `synth/` | Yosys 综合脚本、统计与通用网表 |
| `backend/` | 物理流程脚本 `flow.tcl`、SDC、sky130 映射网表、STA/DRC/LVS 报告、最终 DEF |
| `docs/` | `SPEC.md` 规格、`RESULT.md` 前端结果、`BACKEND_RESULT.md` 后端结果与工具版本 |

## 怎么复现（读懂再跑）

- 工具与版本见 `docs/BACKEND_RESULT.md` 第 2 节：Yosys 0.70、OpenSTA 2.3.1、OpenROAD 2.0_3175（2022 年旧版）、Magic 8.3.678、Netgen 1.5.272、KLayout 0.30.13，PDK 为 sky130A。
- 前端仿真（`rtl/` 目录下，测试台从当前目录读 `vectors.hex`）：`iverilog -g2005 -o sim tb_systolic2x2.v systolic2x2.v && vvp sim`。命令按文件结构给出，**未在本仓库中重新实测**；`docs/RESULT.md` 记录的是 iverilog 12.0 的结果。
- 综合（在 `rtl/` 目录下，脚本按相对路径读 `systolic2x2.v` 并写 `logs/`）：`mkdir -p logs && yosys ../synth/synth.ys`。同样未在本仓库重新实测。
- 后端：`backend/flow.tcl` 里的路径（`/home/hatch/workspace/...`）是作者机器上的绝对路径，直接运行会失败，需要先改成自己的 PDK 与工作目录。**这条流程没有一键复现**，仓库保存的是证据与脚本，不是可移植的流程。

## 仓库内容说明

本仓库含RTL与测试台、金标准模型、综合网表、sky130映射网表、STA/DRC/LVS报告与最终DEF。GDS为二进制文件（7.37MB），未存入本仓库，保存在完整交付包systolic2x2_full.zip中；后端逐轮过程记录见docs/BACKEND_RESULT.md所列的原始日志（不在本仓库）。

## 关于我自己的沉淀

这条后端流程是在AI编排下由Coding Agent执行的，我负责定目标、定验收标准和看结论。中间大量环节是我让AI跳过去的：eqy分区为什么会报假反例、切割证明怎么建模、OpenROAD脚本每一步在做什么、DRC/LVS的配置怎么定位，我并没有亲手趟过。这份仓库先作为「流程跑通」的证据存档；下一步我要抽完整的一天，亲手把这条流程从RTL到GDS重跑一遍，把跳过的部分补成自己的理解。在那之前，我不会说这条流程是我独立掌握的。
