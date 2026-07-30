# Week 3 — Team Formation Card

## 团队名称

Monad Agent Reputation Layer

## 团队成员与角色

| 成员 | 角色 | 职责 |
|---|---|---|
| 10yu7ian（队长） | Dev | 系统架构设计、Benchmark Agent 开发、合约审查、技术路线决策 |
| 我（Pan / arcnapan） | Dev 辅助 + Ops | 用 AI 辅助写合约代码并部署到 Monad Testnet、Demo 文档和录屏、项目介绍文案和社区推广 |

（注：团队当前 2 人，其他角色申请加入中）

## 共同关注的问题

**我们如何判断一个 AI Agent 是否可靠？**

随着 Agent 从简单助手变成能自主操作的链上实体，目前没有一个公开的、可验证的信誉系统。大多数 Agent 靠宣传页面展示能力，缺少透明可查的历史表现记录。

Monad Agent Reputation Layer 要做的：标准化 Benchmark 评测 → 打分 → Report Hash 上链 → 建立可累积的 Agent 信誉档案。目标是让 Agent 的信誉从「自我声明」变成「可验证数据」

## 目前缺少的角色

- **产品 / 设计** — 评测结果的可视化展示页面、Benchmark Arena 的交互界面设计
- **Research** — 经济模型设计（Reputation Token 的激励机制、评测加权算法）

## 团队群聊和任务看板

- GitHub Issues → 任务跟踪和分工讨论
- 待补充：Telegram / Discord 团队群（等待团队成员确认后建立）

## 每周同步时间

待定，暂定每周日晚 8 点（北京时间）通过 Discord / Telegram 语音同步进度

## 任务分配和决策方式

- **队长：** 负责技术架构决策、合约审查
- **我：** 负责我能完成的轻量合约（AgentRegistry / ReputationRegistry 等 struct → mapping + event 结构）用 AI 辅助生成 + 部署验证 + Demo 文档

决策方式：技术路线由队长拍板，内容/文档/Demo 由我主导。需要跨角色协调的话题，每周同步会上讨论后由队长最终决定

## 安全边界

- 不共享私钥、助记词
- 所有链上操作只在 Monad Testnet 进行
- API Key 使用环境变量管理，不上传到 GitHub
- Demo 钱包仅使用开发账户（无真实资金）

---

## 我在团队中负责什么

**Dev 辅助 + Ops 方向：**

1. 照着 README 已设计的 AgentRegistry 和 ReputationRegistry struct 结构，用 AI 辅助生成合约代码、审查、部署到 Monad Testnet
2. 编写 Demo 流程的执行文档——包括评测环境的配置步骤、Benchmark 提交方法、链上结果验证方式
3. 录制 Demo 演示视频，走一遍完整的用户操作流程（Agent 提交评测 → 评分显示 → 链上信誉记录）
4. 写项目介绍文案和 X Thread，帮助团队在黑客松展示阶段有清晰的内容输出
5. 辅助队长做代码测试和 Bug 反馈
