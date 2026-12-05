# Trawl

工作开始及交付或关闭 Issue 前，阅读[PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)。该文件是组织级治理权威；本文件只规定 Trawl 的仓库边界与工程约束。

## Question

如何以 perish.code 可枚举的域内需求，构造面向外部世界的定向采集与检索闭环，并逐步形成可供多个消费者使用的信息面？

## Responsibility

Trawl 拥有从定向外部采集压力到可检索、可消费信息面的完整路径及其运行连续性；即使所有下游消费者离线，也必须独立有用。长远方向是小型 Google 式发现与检索，并允许采集超越 HTTP；这只是演进上限，不是 Day 0 功能清单。

## Invariants

每项新能力都须闭合至少一个 perish.code 内可枚举的采集场景。首个场景须形成最小有用闭环：定向需求→采集→可检索材料→消费→反馈至后续采集；冷启动讨论决定该闭环的最小原子与能力边界。场景特有行为先保持局部，只有重复消费者证明机制稳定后才抽象。协议、适配器、索引、排序、调度或分发能力不得仅因大型搜索系统具备而引入。

采集材料可投影给多个消费者，但生产方契约不得采用单一消费者的词汇。消费者定义材料在各自域中的含义；Noema 可将选定材料纳入思想拓扑，搜索、告警、归档、BI、出版或 Santi souls 也可消费各自投影，这些均不因此成为 Trawl 模块。

## Non-goals

Trawl 不承载 Noema 拓扑、Santi cognition、出版工作流、BI 展示或下游行动语义。Source、Attempt、Observation、Artifact 与发现身份，corpus、索引、查询、排序及变更语义，HTTP、browser、API、Git、feed、filesystem 等适配器，调度、frontier、重试、凭据、预算、礼貌策略，交付、重放、订阅、checkpoint，以及 binary、API、存储、部署、发布和界面，均待真实场景压力裁定；当前不得假定其契约已定。

## Authorities

`README.md` 是公开简介及当前阶段说明；`crates/trawl` 是有意保持空置的 Rust library 锚点。产品词汇与法则归本仓库，仓库机制由 Plumb 管理并可修订。组织级工作与交付治理见开篇所链接的 PerishLab 治理文件。

## Verification

遵循 Plumb 对仓库结构与 charter 的约束。变更结构或身份声明后运行 `plumb affirm --write` 更新 `.plumb/affirmed.toml`，并运行 `runseal :liberte plumb doctor .` 检查结构及文档契约；交付前确认验证证据覆盖变更。

## Exit

交付物须继续满足独立闭环与场景驱动边界；任何未由已识别场景确定的模型或扩展机制，留待冷启动讨论及后续证据裁定。
