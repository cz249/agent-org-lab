# AgentOrgLab

**用 LLM 多智能体模拟一家 Valve 式的超级扁平公司** — 不是讨论"该不该扁平"，而是把扁平组织原样造出来，看它在哪里坏掉，再找出让扁平化真正可运行的最小管理规则。

> English summary: AgentOrgLab builds a faithful LLM-agent simulation of a Valve-style radically flat organization (project-attraction labor market, no managers, peer-review compensation, everyone hires). We observe which practical problems emerge — decision deadlock, hidden hierarchy, project abandonment, hiring drift, newcomer neglect — and then test minimal management "patches" to find the smallest set of rules that makes flat management actually work.

## 研究动机

Valve 的员工手册描绘了一个无老板、自选项目、桌子带轮子的乌托邦；但前员工的爆料（隐性层级、小圈子、硬件团队被整体裁撤）和 Valve 自身的产出史（《半条命 3》永远跳票）都表明扁平化有大量"手册没写"的现实问题。

本课题的做法：**模拟实践找问题**——

1. **造**：按 Valve 手册的机制规则，搭建一个可运行的扁平 agent 公司
2. **看**：在重复运行和压力条件下，观察哪些实际问题自发涌现
3. **修**：逐个引入"最小侵入"的管理补丁，测哪些能修复问题又不破坏自治

最终产出是一份**扁平化管理的实证问题清单 + 最小规则集**，可供真实小团队参考。

## 要验证的"已疑问题"清单

来自 Valve 手册自承的弱点、前员工爆料与组织学文献，模拟中将逐一检验：

| 疑似的现实问题 | 来源 | 模拟中的观测指标 |
| --- | --- | --- |
| 决策死锁：方案争吵无人拍板，组织偏袒"不决定" | 民主集中之争；《半条命 3》现象 | 平均决策轮次、无决议率 |
| 隐性层级：名义平等，实则资历/声望者掌权，且不可问责 | Jeri Ellsworth 爆料 | 声望方差、决策影响力集中度 |
| 小圈子与站队 | 同上："felt like high school" | 协作网络模块化系数 |
| 项目烂尾：靠吸引力活着的项目随兴趣漂移而死 | Valve 产出史 | 项目完成率、中途流失率 |
| 重要但不性感的事没人做（带新人、维护、长期规划） | 手册自承 | "脏活"任务的认领率 |
| 招聘标准漂移：人人可招人，无统一把关 | 手册机制推演 | 新成员能力分布随时间的变化 |
| 互评薪酬变人气竞赛 | People Make Games 调查 | 薪酬评分与产出的相关性 vs 与社交度的相关性 |

## 与现有工作的关系

| 相关工作 | 做了什么 | 与本项目的区别 |
| --- | --- | --- |
| [ChatDev](https://github.com/OpenBMB/ChatDev) / [MetaGPT](https://github.com/geekan/MetaGPT) | 虚拟软件公司工程框架 | 固定流程写代码，不研究组织机制本身 |
| [The Agent Company](https://the-agent-company.com/) | 公司化 agent 基准测试 | 测 agent 能力，不测管理规则 |
| [Drop the Hierarchy and Roles](https://arxiv.org/abs/2603.28990) | 2.5 万任务：自组织 vs 强加层级 | 回答"要不要层级"；本项目回答"选了扁平之后，具体怎么管" |
| [I Want to Break Free!](https://arxiv.org/html/2410.07109v3) | 权力不对称下的 agent 行为 | 激励注入设计的参考 |
| Generative Agents (Stanford) | 记忆-反思-规划架构 | 架构参考 |

**差异化**：现有模拟研究问"哪种结构更好"，本项目问的是实践中更常见的问题——**一个已经选择扁平化的团队，最少需要补上哪几条规则才不会散架**。

## 实验设计（概要）

- **基线**：忠实复刻 Valve 机制——项目靠吸引人力存活（桌子带轮子）、无经理、同事互评定薪、全员可招聘、决策靠共识与资历声望
- **激励注入**：声望竞争、隐藏个人目标、裁员压力（可分组的自变量，用于诱发真实政治行为）
- **压力条件**：规模伸缩、资源削减、需求突变、"脏活"任务注入
- **补丁实验**：逐个引入最小规则（决策时限、cabal 负责人显式化、决策日志与复盘、立项人数门槛、mentor 制度、脏活轮值），测量问题指标的修复程度与自治度损耗

详细设计见 [docs/DESIGN.md](docs/DESIGN.md)。

## 基础设施

- 员工 agent 按能力分层选角：云端旗舰模型扮演精英/资深角色（老炮儿、cabal 负责人、创始人、mentor——隐性层级的核心节点），本地开源模型（Qwen3.8-27B / Qwen4-35B-A3B 等）扮演骨干与普通成员并承担大批量 Monte Carlo 重复——模型能力差异本身成为自变量"人才密度"的载体，用于检验 Valve"扁平只配得上精英"的招聘赌注
- 评判者：云端旗舰模型，负责决策质量与政治行为的语义级分析
- 编排层：自研薄脚手架（世界状态外置 + 轮次调度 + 机制插件接口）

## 路线图

- [x] 研究定位与问题清单（来自 Valve 一手资料与文献）
- [ ] 脚手架 v0：Valve 基线机制跑通（选人、选项目、讨论、决策、互评）
- [ ] 基线问题观察：重复实验，产出问题清单的实证版
- [ ] 激励注入与压力条件
- [ ] 补丁实验：最小规则集筛选
- [ ] 技术报告：《扁平化管理实证手册——什么问题会出现，最少几条规则能防住》

## 伦理声明

全部使用虚构任务与类型化人设，不涉及任何真实个人或机构数据；模拟结论描述 LLM 多智能体系统的行为规律与机制逻辑，向人类组织外推时需谨慎。

## License

MIT
