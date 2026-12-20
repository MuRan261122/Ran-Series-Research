# Ran Series — Public Research & Engineering Report
# Ran Series — 公开研究与工程报告

> **Release scope / 发布范围**
>
> This page presents selected, project-reported results from the Ran Series research program. It is a public research summary, not a complete reproduction package or independent third-party audit. Every result is limited to the workload, checkpoint, hardware, software, and test conditions stated in its source record.
>
> 本页面展示 Ran Series 研发项目中经过筛选的实验结果。本文属于公开研究摘要，不是完整复现包，也不代表第三方独立审计。所有结果均受其原始记录中的工作负载、检查点、硬件、软件及测试条件限制。

## Project identity / 项目标识

**Ran Series** is the umbrella name for this research program.

- **Ran-V1** — model project.
- **Ran-Mixed-CGP** — model-architecture research project.
- **Ran-UTB-AMD** — native C++/HIP training and execution infrastructure.

Ran Series 是本研究项目的统一名称。

- **Ran-V1**：模型项目。
- **Ran-Mixed-CGP**：模型架构研究项目。
- **Ran-UTB-AMD**：原生 C++/HIP 训练与执行基础设施。

This public page intentionally describes these projects only at a high level. It does not publish internal architecture topology, expert organization, routing or coordination rules, private interfaces, state formats, kernel implementations, model weights, tokenizer assets, or training data.

本公开页面仅以高层次方式介绍各项目，不公开内部架构拓扑、专家组织方式、路由或协调规则、私有接口、状态格式、内核实现、模型权重、Tokenizer 资产或训练数据。

---

## Research and engineering overview / 研究与工程概览

Ran Series investigates model architecture and training infrastructure as related but separately evaluated research areas.

Ran Series 将模型架构与训练基础设施作为相互关联、但分别评估的两个研究方向。

| Area / 领域 | Public description / 公开说明 | Evidence status / 证据状态 |
|---|---|---|
| Model architecture / 模型架构 | Expert-based model organization and information-processing experiments / 基于专家的模型组织与信息处理实验 | Selected experiments completed / 部分实验已完成 |
| Training infrastructure / 训练基础设施 | Native C++/HIP execution, dispatch optimization, validation and checkpoint workflows / 原生 C++/HIP 执行、派发优化、验证与检查点流程 | Selected engineering tests completed / 部分工程测试已完成 |
| Reliability / 可靠性 | Integrity checks, recovery validation and fault-related experiments / 完整性核验、恢复验证及故障相关实验 | Verified only within stated test scope / 仅在明确测试范围内验证 |
| Resource efficiency / 资源效率 | Measured dispatch and runtime costs; memory claims require matched measurements / 已测派发与运行成本；显存结论需要同条件测量 | Partial / 部分完成 |

![Ran Series public overview](images/01_ran_series_public_overview_zh-en.png)

---

## Experimental Environment & Hardware Configuration / 实验环境与硬件配置

Ran Series includes engineering validation on an AMD Radeon RX 6700 XT platform using a native C++/HIP software stack. The hardware and software details below describe the documented validation environment; they should not be interpreted as proof that every historical benchmark used an identical configuration.

Ran Series 已在 AMD Radeon RX 6700 XT 平台上开展原生 C++/HIP 工程验证。以下硬件与软件信息描述的是已有记录支持的验证环境，不应理解为所有历史基准测试均使用完全相同的配置。

### Hardware / 硬件配置

| Component / 组件 | Documented configuration / 已记录配置 |
|---|---|
| CPU (post-upgrade runs) / CPU（升级后测试） | Intel Core i5-14600KF |
| Earlier CPU / 前期 CPU | Intel Core i5-14490F (used through Round 38) / 使用至第 38 轮 |
| GPU | AMD Radeon RX 6700 XT |
| GPU architecture / GPU 架构 | AMD RDNA 2 |
| VRAM / 显存 | 12 GB GDDR6 |

The hardware record documents a CPU transition: the earlier run series used an Intel Core i5-14490F through Round 38; subsequent same-week 16-thread testing was performed after replacement with an Intel Core i5-14600KF. Later benchmark figures should be associated with the post-upgrade platform only where their run logs confirm that configuration.

硬件记录显示 CPU 曾发生更换：前期实验使用 Intel Core i5-14490F，持续至第 38 轮；更换为 Intel Core i5-14600KF 后，同周进行了相同 16 线程条件下的测试。后续基准数据仅在对应运行日志确认配置时，才归入升级后的平台。

### Software stack / 软件环境

| Component / 组件 | Documented configuration / 已记录配置 |
|---|---|
| Operating system / 操作系统 | Windows 11 |
| Programming language / 编程语言 | C++ |
| GPU compute interface / GPU 计算接口 | HIP |
| Driver, runtime and compiler versions / 驱动、运行时与编译器版本 | Reported per experiment where available / 按各实验记录分别注明 |

### Benchmark interpretation / 基准测试说明

Published throughput, dispatch, numerical-validation and recovery results must be read together with their individual experiment conditions. GPU model alone is not sufficient to reproduce a result: driver/runtime versions, compiler settings, workload shape, precision, batch size and host configuration can all affect measured performance.

公开的吞吐量、派发、数值验证与恢复结果，均应结合各自实验条件理解。仅凭 GPU 型号不足以复现实验结果；驱动与运行时版本、编译参数、工作负载形状、数值精度、Batch Size 及主机配置都可能影响测量结果。

The RX 6700 XT entry documents a tested development platform, not a universal hardware-compatibility claim or a guarantee of identical performance on other systems.

RX 6700 XT 条目用于说明已有测试记录支持的研发平台，不代表对所有硬件的普遍兼容性声明，也不保证其他系统能够获得相同性能。

---

## 1. Training infrastructure performance / 训练基础设施性能

### Reported throughput / 已报告吞吐量

The Round 41 report recorded a six-round mean ordinary training throughput of **16.41 step/s**, with a reported range of **16.17–16.51 step/s**.

第 41 轮报告记录的普通训练吞吐量为六轮平均 **16.41 step/s**，报告范围为 **16.17–16.51 step/s**。

The cited report had not completed a one-hour sustained stability test. The figure should therefore be described as a six-round measured mean, not as a long-duration stability certification.

对应报告形成时尚未完成一小时持续稳定性测试。因此，该数字应表述为六轮实测均值，而不是长时间稳定性认证。

![Ran-UTB-AMD throughput milestones](images/02_utb_performance_milestones_zh-en.png)

### Dispatch and data movement / 派发与数据搬运

In one specified benchmark, the optimized dispatch path reduced host readback count from **304 to 16**. In that same reported test:

在一组指定基准测试中，优化派发路径将主机读回次数从 **304 次降至 16 次**。同一测试记录中：

| Test mode / 测试模式 | Original path / 原路径 | Optimized path / 优化路径 |
|---|---:|---:|
| Static inference / 静态推理 | 80.01 ms | 36.59 ms |
| Dynamic role-switch test / 动态角色换位测试 | 79.04 ms | 39.41 ms |

These are workload-specific measurements. They must not be generalized into a universal speedup claim across batch sizes, sequence lengths, devices, or model configurations.

以上为特定工作负载下的测量结果，不应泛化为适用于所有 Batch Size、序列长度、设备或模型配置的普遍加速结论。

![Dispatch and data movement comparison](images/03_dispatch_data_movement_zh-en.png)

---

## 2. Model comparison / 模型对照实验

A controlled comparison evaluated three model configurations with approximately **62.4 million trainable parameters each**. The reported setup used 3,000 updates, 522 training dialogue groups, 73 held-out groups, one training seed, and a 20-prompt response sample per model.

一组对照实验评估了三种模型配置，每种模型约有 **6,240 万可训练参数**。报告设置为训练 3,000 步、522 组训练对话、73 组留出数据、一个训练种子，并对每个模型抽取 20 个提示进行回复观察。

| Metric / 指标 | Ran configuration / Ran 配置 | Conventional MoE / 传统 MoE | Dense baseline / Dense 基线 |
|---|---:|---:|---:|
| Final CE / 最终 CE | 6.6877 | **6.6405** | 6.7770 |
| Ordinary throughput / 普通训练吞吐 (step/s) | 3.85 | **4.51** | 2.77 |
| Repetition loops / 重复循环 (20 prompts) | **1** | 9 | 8 |
| Natural endings / 自然收尾 (20 prompts) | **7** | 6 | 5 |

In this small response sample, the Ran configuration had fewer repetition-loop flags and more natural endings. Conventional MoE had lower final CE and higher ordinary throughput. The experiment used one training seed, the response sample was small, and no human blind review was completed. These results do not establish general architectural superiority or conversational-quality superiority.

在这组小样本回复观察中，Ran 配置的重复循环告警较少、自然收尾较多。传统 MoE 的最终 CE 更低、普通训练吞吐更高。该实验仅使用一个训练种子，回复样本量较小，且尚未完成人工盲审。因此，这些结果不能证明架构具有普遍优势，也不能证明对话质量全面优于基线。

![Model comparison](images/04_model_comparison_public_zh-en.png)

---

## 3. Gate distribution diagnostics / Gate 分布诊断

The reported configurations showed gate entropy between **0.69304 and 0.69313**, variance between **0.00003 and 0.00017**, and **0% observed saturation** under the report's threshold of `|tanh| ≥ 0.95`.

报告中的相关配置显示，Gate 熵介于 **0.69304–0.69313**，方差介于 **0.00003–0.00017**；按照报告采用的 `|tanh| ≥ 0.95` 阈值，观测饱和比例为 **0%**。

These are gate-distribution diagnostics. They do not, by themselves, demonstrate that expert collapse, functional collapse, routing collapse, or long-run collapse cannot occur. Gate statistics, expert utilization, expert functional diversity, and long-duration training stability are distinct evaluation dimensions.

这些数据属于 Gate 分布诊断。它们本身不能证明专家塌缩、功能塌缩、路由塌缩或长期训练塌缩不会发生。Gate 统计、专家利用率、专家功能多样性和长时间训练稳定性是不同的评估维度。

![Gate distribution diagnostics](images/05_gate_distribution_diagnostics_zh-en.png)

---

## 4. Direction-sensitive evaluation / 方向敏感评估

A frozen-checkpoint evaluation used **three seeds**, **16,142 windows**, and **156 source groups**. The matched condition recorded mean CE of **5.202324**, compared with **5.206988** for the reference condition.

一组冻结检查点评估使用 **三个种子**、**16,142 个窗口**和 **156 个来源组**。匹配条件的平均 CE 为 **5.202324**，参考条件为 **5.206988**。

The paired source-group 95% interval for the CE difference was **[-0.0052650, -0.0040443]**. This result concerns next-token prediction under the specified evaluation protocol; it is not a direct measure of generated-response quality.

来源组配对 CE 差值的 95% 区间为 **[-0.0052650, -0.0040443]**。该结果反映指定评估协议下的下一 Token 预测表现，并非生成回复质量的直接度量。

---

## 5. Reliability, isolation and recovery / 可靠性、隔离与恢复

The public evidence distinguishes architecture-level recovery experiments from training-infrastructure checkpoint and integrity workflows. They are separate mechanisms and must not be combined into one generalized fault-tolerance claim.

公开证据将架构层恢复实验与训练基础设施的检查点、完整性工作流区分开来。它们属于不同机制，不能合并成一个泛化的容错能力结论。

### Architecture-level recovery / 架构层恢复

In the reported P4-R test, the severe-fault extra CE for the Ran branch decreased from **3.7346 to 0.5795**, a reported **84.48% reduction** relative to the passive Ran result. Recovery success and post-recovery score checks were **327/327 in each tested condition**.

在已报告的 P4-R 测试中，Ran 分支在重度故障下的额外 CE 从 **3.7346 降至 0.5795**，相对 Ran 被动故障结果报告降低 **84.48%**。每种已测条件下，恢复成功检查和恢复后评分检查均为 **327/327**。

Important limitation: the active recovery mechanism was tested on the Ran branch; the MoE and Dense controls did not receive the same active-recovery mechanism. This is not an equal-protection three-way comparison.

重要限制：主动恢复机制仅在 Ran 分支上进行了测试；MoE 和 Dense 对照组没有获得相同的主动恢复机制。因此，这不是三种架构在相同防护条件下的三方比较。

### Training-infrastructure recovery and integrity / 训练基础设施恢复与完整性

Separate project records report an interrupted training run that was resumed and a recovery verification in which parameter updates remained at **zero**. A historical archive integrity check reported **1,870 files verified**.

另有项目记录报告了一次中断训练任务的恢复续跑；在对应恢复核验期间，参数更新次数保持为 **0**。一项历史归档完整性检查报告 **1,870 份文件通过核验**。

These records support the specific resume and archive-integrity workflows tested. They do not establish universal automatic GPU/device fault isolation, arbitrary process recovery, or guaranteed recovery from every failure mode.

这些记录支持的是已测试的续跑流程和历史归档完整性核验，不能据此认定已经具备通用 GPU/设备自动隔离、任意进程恢复或所有故障模式下的保证恢复能力。

![Recovery and integrity evidence](images/06_recovery_integrity_evidence_zh-en.png)

---

## 6. Parameter efficiency and memory accounting / 参数效率与显存核算

The project explores model designs with attention to computational efficiency. This public snapshot does not disclose private parameter counts, expert counts, or routing configuration.

本项目探索兼顾计算效率的模型设计。本公开版本不披露私有参数规模、专家数量或路由配置。

Model parameter activity and total memory consumption are different quantities. Actual memory use depends on resident weights, gradients, optimizer states, activations, caches, temporary workspaces, allocator reserve, precision, sequence length, batch size, and implementation details.

模型参数参与计算的范围与总显存占用是不同概念。实际内存使用还取决于驻留权重、梯度、优化器状态、激活、缓存、临时工作区、分配器预留、数值精度、序列长度、Batch Size 及具体实现。

![Parameter activation and memory accounting](images/07_parameter_activation_memory_accounting_zh-en.png)

No numerical VRAM-saving claim is made here because a fully matched public baseline for peak allocated memory, peak reserved memory, and workload configuration has not been established in this README.

由于本 README 尚未建立峰值已分配显存、峰值预留显存及工作负载配置均完全匹配的公开基线，因此这里不宣称具体显存节省比例。

---

## 7. Evidence labels / 证据状态标记

| Label / 标记 | Meaning / 含义 |
|---|---|
| **MEASURED** | A numerical result was recorded under a stated test / 在明确测试条件下记录了数值结果 |
| **VERIFIED WITHIN SCOPE** | Passed the stated test fixture and validation scope / 在明确测试夹具和验证范围内通过 |
| **PARTIAL** | Some workflow stages were tested; broader guarantees are not established / 部分工作流已测试，但更广泛的保证尚未建立 |
| **TARGET / RESEARCH DIRECTION** | A design target or research direction, not a measured result / 设计目标或研究方向，不是实测结果 |
| **NOT YET VALIDATED** | Sufficient supporting evidence is not available in this public report / 本公开报告中尚无充分支持证据 |

---

## 8. Public disclosure boundary / 公开披露边界

This repository snapshot intentionally excludes:

- Source code and proprietary kernel implementations.
- Detailed model topology and internal expert organization.
- Routing, coordination, arbitration, and handoff algorithms.
- Internal state formats, checkpoint layouts, and private APIs.
- Model weights, tokenizer assets, training corpus, raw private samples, and labels.
- Credentials, local machine paths, host identifiers, and unreviewed raw logs.

本公开版本刻意不包含：

- 源代码及专有内核实现。
- 详细模型拓扑及内部专家组织方式。
- 路由、协调、仲裁和信息交接算法。
- 内部状态格式、检查点布局及私有 API。
- 模型权重、Tokenizer 资产、训练语料、私有原始样本及标签。
- 凭据、本地机器路径、主机标识及未经审查的原始日志。

Only sanitized aggregate results and high-level descriptions are intended for this public snapshot. Detailed claims should link to separately reviewed evidence summaries rather than exposing private experiment directories.

本公开版本仅计划发布脱敏后的汇总结果和高层描述。详细结论应链接至经过单独审查的证据摘要，而不是暴露私有实验目录。

---

## 9. Reproduction and release metadata / 复现与发布元数据

The figures in this report are project-reported. A future reproducibility release should provide, where disclosure is approved:

- Public release tag and exact commit identifier.
- Hardware model and relevant device configuration.
- OS, driver, runtime, compiler, and build settings.
- Benchmark input geometry, batch size, sequence/window length, and precision.
- Sanitized experiment identifiers and evidence manifests.
- A clear distinction between measured results, engineering validation, and planned work.

本文数据均为项目方报告结果。未来如需发布可复现材料，并经公开范围审查批准，应补充：

- 公开 Release 标签及精确 Commit 标识。
- 硬件型号及相关设备配置。
- 操作系统、驱动、运行时、编译器和构建设置。
- 基准输入形状、Batch Size、序列/窗口长度及数值精度。
- 脱敏后的实验编号和证据清单。
- 明确区分实测结果、工程验证和计划工作。

**This README is a public research summary, not a claim that every component of the project is complete or independently reproduced.**

**本 README 是公开研究摘要，不代表项目所有组件均已完成，也不代表所有结果均已由第三方独立复现。**
