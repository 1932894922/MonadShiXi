# Week 4 Hackathon Start Card — Monad Agent Reputation Layer

## 一、项目信息

**项目名称（暂定）：** Monad Agent Reputation Layer

**一句话介绍：** 给 AI Agent 做链上信誉系统——标准化 Benchmark 评测 Agent 能力，ReputationProof 写入 Monad 链上，让 Agent 的信誉从「自我声明」变成「可验证数据」

**目标用户：** 使用 AI Agent 完成链上操作的用户和开发者

**想解决的问题：** 用户无法判断哪个 Agent 可靠——目前只能靠宣传页面和自我声明，缺少统一评价标准和公开可查的历史记录

## 二、Demo 计划

**用户可以完成的一个核心动作：**
> 在 Demo 页面查看 Alpha / Beta / Gamma 三个 Agent 跑同一组 Benchmark 的评分对比，点击「验证链上记录」跳转 Monad Testnet 浏览器，亲眼确认评分对应的 ReputationProof 真实存在链上

**为什么适合 Monad：**
- Agent 生态会产生大量自动化链上交互，信誉记录需要高频、低成本写入——Monad 的并行执行和高吞吐正好承载
- ReputationProof 上链本身是 EVM 合约，Monad 的 EVM 兼容让合约直接可用
- Monad 官方在推 Agent 方向（Moss 也是 Monad 生态），信誉基础设施是生态刚需

**是否使用 Moss：**
- 暂不直接集成 Moss。Moss 解决「Agent 交易安全」，我们解决「Agent 信誉评价」，是相邻但独立的问题
- 未来如果做「Agent 链上执行能力评测」，可以用 Moss 的安全模拟层作为评测环境，让 Agent 在不签名的情况下完成链上任务评测

## 三、开发范围

**本次一定要完成什么：**
1. 三 Agent（Alpha/Beta/Gamma）跑通同一组 Benchmark，输出评分
2. 评分 + Report Hash 写入 Monad Testnet（ReputationRegistry 合约）
3. 对比评分卡片页面（分数/准确率/可靠性/链上状态）
4. 链上验证按钮（跳转 Monad 浏览器展示 ReputationProof）
5. Demo 演示流程 + 录屏

**哪些部分可以使用组件 / Mock：**
- 三 Agent 的评测逻辑用统一引擎 + 不同配置实现（真实，非 Mock）
- 前端页面可用组件库搭建（评分卡片、按钮）
- 历史信誉时间线：Mock 或不做（单轮评测无历史数据）
- 用户注册：Mock 跳过，Demo 用内置三 Agent

**本次明确不做什么：**
- ❌ 不做多次评测的历史时间线（需数据积累）
- ❌ 不做用户注册 / Agent 自主注册系统
- ❌ 不做信誉 Token 经济模型
- ❌ 不做链下任务评测（聚焦链上三个 Benchmark 任务）
- ❌ 不接 Moss 集成（未来规划）

## 四、团队信息

**团队成员与分工：**

| 成员            | 角色           | 分工                                 |
| ------------- | ------------ | ---------------------------------- |
| 10yu7ian      | Dev（队长）      | 系统架构、Benchmark 引擎、合约、评测上链          |
| Pan（arcnapan） | Ops + Dev 辅助 | 前端页面、链上验证按钮、Demo 文档、演示视频、项目介绍、用户测试 |

**下一步最先完成什么：**
1. 确认三 Agent 评分差异是否明显（若 Alpha/Beta/Gamma 得分太接近，对比效果不直观）
2. 完成 Demo 录屏（8/9 Demo Day 前）
3. 邀请 2 名测试者走通完整流程，收集「评分是否帮助决策」反馈

**当前最大风险是什么：**
1. **评分差异不明显**：不同取向的 Agent 跑同一任务，如果得分太接近，三 Agent 对比的展示效果就失去了意义——需要用不同难度的任务或不同评测指标拉出差异
2. **Demo 现场上链验证依赖网络**：跳转 Monad 浏览器查询需要网络顺畅，演示现场不能卡在这一步——需要提前确认查询路径和缓存

## 提交材料

- GitHub Repo: https://github.com/10yu7ian/Monad-Agent-Reputation-Layer
- 个人文档归档: https://github.com/arcnapan/MonadShiXi/tree/main/Week4
