# Week 5 Hackathon Final Submission — Monad Agent Reputation Layer

## 项目名称与一句话介绍

**Monad Agent Reputation Layer** — 给 AI Agent 做链上信誉系统：标准化 Benchmark 评测 Agent 能力，ReputationProof 写入 Monad 链上，让 Agent 的信誉从「自我声明」变成「可验证数据」。

## Demo 链接 / 演示录屏

- **Demo 录屏：**(https://drive.google.com/file/d/16fI5NP2kXJym2BWOn-tIMNkK1IfDYuke/view)
- **Demo 页面：**https://veris-flame-nu.vercel.app/
- **项目 Repo：** https://github.com/10yu7ian/Monad-Agent-Reputation-Layer


## Monad 的具体使用方式

1. **链上信誉存储**：ReputationProof（Agent ID / 评分 / Report Hash / 时间戳）通过 ReputationRegistry 合约写入 Monad Testnet——这是信誉记录的「锚点」，公开可验证、防篡改
2. **高频写入支撑**：Agent 信誉记录是高频、低成本、小体积的写入场景，Monad 的并行执行架构和高吞吐天然适合
3. **EVM 兼容**：合约直接用 Solidity 编写部署，Monad 字节码级 EVM 兼容让开发零迁移成本
4. **Demo 展示网络**：评分对比页面与 Monad Testnet 浏览器联动，用户可点击验证链上记录

## 团队成员与分工

| 成员    | 角色           | 分工                                                                           |
| ----- | ------------ | ---------------------------------------------------------------------------- |
| Clara | Dev（队长）      | 系统架构、Benchmark 引擎、三 Agent 配置、合约开发（AgentRegistry + ReputationRegistry）、评测结果上链 |
| Pan   | Ops + Dev 辅助 | 对比评分卡片 UI、链上验证按钮（反馈改进）、Demo 流程文档、演示视频、项目介绍文案、用户测试组织、反馈收集与落地                  |

## 已实现功能

| 功能 | 状态 | 说明 |
|---|---|---|
| 三 Agent Benchmark 评测 | ✅ 真实运行 | Alpha（准确优先）/ Beta（速度优先）/ Gamma（成本优先）跑同一组任务（链上信息理解 / 链上执行 / 链上数据推理） |
| 评测结果上链 | ✅ 真实运行 | ReputationProof 写入 Monad Testnet，浏览器可查 |
| 评分对比页面 | ✅ 真实运行 | 三 Agent 评分卡片（综合评分 / 准确率 / 可靠性 / Report Hash） |
| 链上验证按钮 | ✅ 真实运行 | 点击跳转 Monad 浏览器展示 ReputationProof 记录（Week 3 反馈改进落地） |
| Demo 流程文档 | ✅ 已完成 | 怎么跑 / 每步看什么 / 怎么验证链上记录 |
| 演示录屏 | ⏳ 完成中 | 8/7 截止前提交 |

## Mock 部分与 Known Issues

| 项                 | 状态    | 说明                              |
| ----------------- | ----- | ------------------------------- |
| 多次评测历史时间线         | ❌ 未实现 | 需多轮评测数据积累，当前 Demo 为单轮           |
| 用户注册 / Agent 自主注册 | ❌ 未实现 | Demo 使用内置三 Agent                |
| 信誉 Token 经济模型     | ❌ 未实现 | 不在本次范围                          |
| 链下任务评测            | ❌ 未实现 | 聚焦链上三个 Benchmark 任务             |
| Moss 集成           | ❌ 未实现 | 相邻但独立，未来可将 Moss 安全模拟层作为链上执行评测环境 |

**Known Issues：**
1. 评分差异依赖任务设计——若某类任务下三个 Agent 得分接近，对比效果会弱（已通过任务集和指标设计缓解）
2. 链上验证跳转依赖网络顺畅，Demo 现场需提前确认 Testnet 浏览器可达
3. Report Hash 展示为截断格式（前 6 + 后 4 位），完整记录需点击跳转查看

## 个人贡献说明（Pan / arcnapan）

- 前端开发
- 路演PPT设计和demo演示视频录制
