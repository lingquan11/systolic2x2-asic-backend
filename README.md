[English](#english) | [中文](#中文)

![Verilog](https://img.shields.io/badge/Verilog-111111?style=flat-square) ![SKY130](https://img.shields.io/badge/SKY130-555555?style=flat-square) ![License: MIT](https://img.shields.io/badge/License:_MIT-555555?style=flat-square)

---

## English

# systolic2x2: Open-Source SKY130 ASIC Backend Flow for a 2×2 Systolic Array

**Contents**

- [What This Is](#what-this-is)
- [Backend Flow](#backend-flow)
- [Results by Stage](#results-by-stage)
- [Known Issues and Limitations](#known-issues-and-limitations)
- [Repository Layout](#repository-layout)
- [How to Reproduce (Read Before You Run)](#how-to-reproduce-read-before-you-run)
- [What the Repository Contains](#what-the-repository-contains)
- [Personal Note](#personal-note)

## What This Is

A 2×2 output-stationary systolic array in Verilog (8-bit signed inputs, 32-bit signed outputs). After the front end (spec, RTL, functional verification, and generic logic synthesis) passed acceptance, the design was taken through an end-to-end open-source ASIC backend flow on the SKY130 PDK: formal equivalence → technology mapping → STA → placement and routing → GDS → DRC/LVS.

## Backend Flow

![ASIC backend flow](docs/backend-flow.svg)

*Stages of the SKY130 backend run; setup timing is the one stage that did not fully close (see [Known Issues and Limitations](#known-issues-and-limitations)).*

Toolchain: Yosys/eqy (OSS CAD Suite), OpenSTA, OpenROAD, Magic, Netgen, and KLayout on `sky130A` (`sky130_fd_sc_hd`, single `tt_025C_1v80` corner).

1. Formal equivalence (`eqy` + register-cut combinational proof): In the initial unflattened `eqy` run, partitioning split aliased physical nets into independent inputs and produced false counterexamples on 28 partitions. Flattening merged those aliases: 17 of 21 partitions passed, while the 4 accumulator partitions timed out in ABC's PDR engine without converging. To close the gap, we cut at register boundaries (`expose -cut -dff`) and proved every register's next-state function combinationally (checked with a fault-injected negative control), establishing sequential equivalence by cycle induction.
2. Technology mapping: Because the front-end handoff netlist (`synth/systolic2x2_netlist.v`) still contains behavioral Verilog constructs, it was re-synthesized and mapped to `sky130_fd_sc_hd` standard cells (2243 cells, 19215 µm² cell area, 182 flip-flops).
3. Static timing analysis (STA): Analyzed in OpenSTA at the single `tt_025C_1v80` corner under a 10 ns trial SDC clock (an exploratory target, not a design spec).
4. Place and route: LibreLane was incompatible with the machine's older 2022 OpenROAD build, so physical implementation ran via a direct OpenROAD Tcl script: floorplan (216.64 × 216.64 µm) → tapcells → PDN → placement → `repair_design` → CTS → `repair_timing` → routing. Detailed routing violations dropped from 984 to 0. Magic wrote the final DEF out to GDS (7.37 MB), and KLayout confirmed the GDS top-level instance count matches the DEF.
5. DRC and LVS: Magic ran full DRC under `sky130A` rules; for LVS, Magic extracted SPICE from the layout and Netgen compared it against the post-route netlist exported from the final DEF.

## Results by Stage

- Formal equivalence: PASS (under the partitioned + register-cut combinational argument; caveats below)
- Technology mapping: complete — 2243 cells, 19215 µm²
- STA: complete, but setup timing did not close. Pre-layout (post-synthesis) WNS was −1.69 ns; post-route WNS is −0.25 ns under our primary parasitic estimate (`-placement` + `met2` wire RC; `-global_routing` gives −0.50 ns, while `+0.001 ns` omits wire capacitance and is untrustworthy). Hold timing is met (+0.31 ns), giving an implied post-route fmax of ~97.6 MHz. The critical path runs through the multiplier into a 23-stage `maj3_1` carry chain feeding the 32-bit accumulator, and every violating endpoint sits in upper accumulator bits.
- Place and route: complete — 0 routing violations, GDS written
- DRC: 0 violations
- LVS: `Circuits match uniquely` (devices 2295 = 2295, nets 2332 = 2332)
- DFT: not performed

## Known Issues and Limitations

1. Setup timing not closed: Post-route timing still misses the 10 ns target by 0.25 ns (WNS −0.25 ns). Neither relaxing the clock constraint nor rerunning stronger timing repair was attempted. The bottleneck is the combinational multiply-into-32-bit-accumulate carry chain; the proper architectural fix is adding a pipeline register between multiply and accumulate, which was left undone.
2. Not foundry sign-off: DRC and LVS use open-source rule decks, without antenna or metal-density sign-off checks. STA ran at a single `tt` corner using estimated parasitics (no post-route SPEF/RC extraction), and the 10 ns SDC is a trial assumption rather than a system requirement.
3. Stitched equivalence proof: `eqy` never reported a single full-chip PASS; equivalence combines 17 `eqy` partitions with register-cut combinational proofs on the 4 accumulators. Moreover, no formal check was run between `synth/systolic2x2_netlist.v` and the re-synthesized `sky130` mapped netlist, and LVS compared layout against the DEF-exported post-route netlist rather than the pre-layout mapped netlist.
4. Fill-cell modification during LVS extraction: LVS extracted against a copy of the standard-cell GDS with `li1`/`mcon` shapes stripped from 8 fill cells. Whether fill-cell `li1` shapes in the actual GDS create unintended connectivity is not covered by this LVS check.
5. Fragile, ad-hoc flow scripts: Physical design used a custom Tcl script on an older 2022 OpenROAD build rather than LibreLane. Operational hiccups along the way (a zero-byte Tcl file exiting with code 0, overwritten logs, and a redirected `report_design_area` failing at the end of `flow.tcl`) are documented candidly in the session records.
6. Toy scale: This is a classroom-sized 2×2 array and does not test larger arrays or high core utilization.

## Repository Layout

| Path | Contents |
|---|---|
| [rtl/](rtl/) | RTL (`systolic2x2.v`), self-checking testbench (`tb_systolic2x2.v`), golden model (`golden.py`), test vectors |
| [synth/](synth/) | Yosys synthesis script (`synth.ys`), cell statistics, generic netlist |
| [backend/](backend/) | OpenROAD script (`flow.tcl`), SDC, mapped `sky130` netlist, STA/DRC/LVS reports, final DEF |
| [docs/](docs/) | `SPEC.md` (spec), `RESULT.md` (front-end results), `BACKEND_RESULT.md` (backend results & tool versions, in Chinese) |

## How to Reproduce (Read Before You Run)

- Tool versions (Section 2 of [docs/BACKEND_RESULT.md](docs/BACKEND_RESULT.md)): Yosys 0.70, OpenSTA 2.3.1, OpenROAD `2.0_3175` (2022 build), Magic 8.3.678, Netgen 1.5.272, KLayout 0.30.13, PDK `sky130A`.
- Front-end simulation (run inside `rtl/`, since the testbench loads `vectors.hex` from the working directory): `iverilog -g2005 -o sim tb_systolic2x2.v systolic2x2.v && vvp sim`. This command is written to match the directory layout and **has not been re-run in this standalone repo**; [docs/RESULT.md](docs/RESULT.md) records the original `iverilog` 12.0 run.
- Generic synthesis (run inside `rtl/`, where `../synth/synth.ys` reads `systolic2x2.v` and writes `logs/`): `mkdir -p logs && yosys ../synth/synth.ys`. (Compile and generic synthesis smoke-check in `.github/workflows/ci.yml`.)
- Backend: `backend/flow.tcl` hardcodes `/home/hatch/workspace/...` paths from the original machine and will fail out of the box unless pointed to your local `PDK_ROOT` and work directory. **There is no one-command build**; this repository archives the scripts and evidence rather than a portable turnkey flow.

## What the Repository Contains

Included here: RTL, testbench, golden model, generic synthesis netlist, mapped `sky130` netlist, STA/DRC/LVS reports, and the final DEF. Because the final GDS is a 7.37 MB binary, it is kept in the external archive `systolic2x2_full.zip` rather than committed to git; round-by-round backend logs listed in [docs/BACKEND_RESULT.md](docs/BACKEND_RESULT.md) also live outside this repository.

## Personal Note

A coding agent executed this backend flow under AI orchestration while I set the goals, defined the acceptance criteria, and reviewed the results. Along the way, I let the agent handle many intermediate details without working through them myself: why unflattened `eqy` partitioning produced false counterexamples, how register-cut equivalence is modeled, what each OpenROAD Tcl command does, and how the Magic/Netgen DRC and LVS setups were debugged. For now, this repository is archived purely as evidence that the end-to-end flow made it from RTL to GDS. My next step is to block out a full day and rerun RTL-to-GDS by hand so those skipped pieces become my own understanding. Until I do that, I will not claim to have mastered this backend flow independently.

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
