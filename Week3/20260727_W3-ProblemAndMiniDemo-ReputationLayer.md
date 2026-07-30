# Problem & Mini Demo Card — Monad Agent Reputation Layer

## 目标用户

AI Agent 的使用者和开发者——他们需要用 Agent 完成链上操作，但不知道哪个 Agent 更可靠、更稳定、更值得信任

## 核心问题

目前的 AI Agent 通过 Demo 页面和自定义指标来展示能力，缺少统一的评价标准和公开可查的历史表现记录。用户无法判断：这个 Agent 的准确率是多少、有没有翻车过、之前的表现是否稳定。Agent 的能力靠「自我声明」，不是靠可验证的数据

## 当前解决方式

- 看 Agent 的宣传文案和 Demo 视频
- 在社区问用过的用户的体验
- 自己测试几轮，凭主观感觉选一个
- 没有公开的、客观的、链上可查的信誉记录

## 我们的方案

为 AI Agent 建立一套标准化的 Benchmark 评测体系：每个 Agent 完成三个标准任务（链上信息理解 / 链上执行 / 链上数据推理），评测引擎自动打分，Reputation Proof 上链存到 Monad。用户以后查 Agent 的信誉就是查链上这条记录——不是看谁吹，是看公开可验证的结果

## Mini Demo 核心功能

**只做：** 一个 Agent 完成一次 Benchmark → 评分计算 → Report Hash 写入 Monad 的完整流程

- 一个内置 Agent（Alpha Agent）跑通三个标准任务
- 评分引擎计算综合分数
- 分数和 Report Hash 写入 Monad Testnet
- 一个简单的展示页面显示评分结果

## 本周不做

- ❌ 不做多 Agent 对比排行的完整界面
- ❌ 不做 Agent 历史信誉档案的可视化展示
- ❌ 不做用户注册和 Agent 自主注册系统
- ❌ 不做 Beta Agent 和 Gamma Agent 的接入
- ❌ 不做信誉 Token 经济模型
