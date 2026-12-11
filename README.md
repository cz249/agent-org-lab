# AgentOrgLab

**LLM 多智能体组织决策机制模拟实验** — 用计算实验回答一个管理学老问题：一个团队里的"民主"与"集中"应该如何配比？

> English summary: AgentOrgLab is a computational experiment framework that simulates a small project team of LLM agents under different decision-making protocols (flat self-organization, designated decision-maker, experiment-based arbitration, and a democratic-centralist hybrid), with injected incentives (reputation, hidden goals, layoff pressure) to induce realistic organizational politics. We quantitatively compare decision quality, convergence speed, rework rate, and robustness under shocks.

## 研究问题

管理学中关于"扁平自组织"（以 Valve 公司为代表）与"民主集中制"的争论长期停留在定性层面。本课题把争论变成可重复实验：

- 同一批具有角色分工、持久记忆与声望机制的 agent 组成虚拟项目组
- 在相同任务上运行**不同的决策协议**（机制级变量，而非单纯的拓扑变量）
- 每组协议 Monte Carlo 重复，定量比较决策质量、收敛轮次、返工率与极端条件下的鲁棒性

## 与现有工作的关系

本项目站在以下工作的肩膀上，差异化在于**把真实管理实践中的决策机制当成实验变量**：

| 相关工作 | 做了什么 | 与本项目的区别 |
| --- | --- | --- |
| [ChatDev](https://github.com/OpenBMB/ChatDev) | 虚拟软件公司，角色 + 瀑布聊天链 | 工程框架，固定流程，不测管理机制 |
| [MetaGPT](https://github.com/geekan/MetaGPT) | SOP 约束的多智能体协作 | 同上，SOP 是产物规范不是决策机制 |
| [The Agent Company](https://the-agent-company.com/) | 公司化层级 agent 基准测试 | 测 agent 能力，不测组织结构 |
| [Drop the Hierarchy and Roles](https://arxiv.org/abs/2603.28990) | 2.5 万任务对比自组织 vs 强加层级 | 测拓扑；本项目测机制级协议 + 激励注入 |
| [I Want to Break Free!](https://arxiv.org/html/2410.07109v3) | 权力不对称诱发 agent 反社会行为 | 启发本项目的"激励/权力注入"设计 |
| Generative Agents (Stanford) | 记忆-反思-规划的小镇模拟 | 架构参考，研究目标不同 |

**三个差异化：**

1. **机制级变量**：DRI 拍板、disagree-and-commit、实验裁决、争论时限——从 Valve / Apple / Amazon 实践中抽取的可操作协议
2. **激励注入**：声望值、隐藏个人目标、裁员压力——现有模拟的 agent 都是"无私的天堂居民"，无法涌现组织政治
3. **混合算力架构**：本地小模型承担大批量重复实验，强模型仅承担评判者与关键角色（<5% token 量）

## 实验设计（概要）

四种决策协议对比：

- **P1 扁平自由讨论**：无拍板人，讨论直到共识或轮次耗尽
- **P2 DRI（Directly Responsible Individual）**：预先指定领域拍板人，讨论后由其拍板
- **P3 实验裁决**：分歧各方产出原型/论据，由客观指标裁决
- **P4 民主集中混合**：限时民主讨论 → 拍板人集中决策 → 异议存档 → 执行承诺

任务选取有客观优劣的领域（嵌入式硬件选型、架构取舍），评价结合 ground truth 与强模型评判。

详细设计见 [docs/DESIGN.md](docs/DESIGN.md)。

## 基础设施

- 员工 agent：本地开源模型（Qwen3.8-27B / Qwen4-35B-A3B 等），OpenAI 兼容接口
- 评判者与关键角色：旗舰模型（StepFun Step 系列 / DeepSeek 等）
- 编排层：自研薄脚手架（世界状态外置 + 轮次调度 + 协议插件接口）

## 路线图

- [x] 实验设计与相关工作调研
- [ ] 脚手架 v0：单协议、单任务跑通
- [ ] 协议插件化 + 评价指标落地
- [ ] 激励注入（声望 / 隐藏目标 / 裁员）
- [ ] 全量实验（4 协议 × 多任务 × Monte Carlo 重复）
- [ ] 技术报告与结果发布

## 伦理声明

本实验全部使用虚构任务与类型化人设，不涉及任何真实个人或机构数据。

## License

MIT
