# DeepSeek Software Factory — Wiki

> 基于 **DeepSeek Harness / Cordis Runtime** 构建的 **AI Software Factory V0.1**：
> 把自然语言软件需求自动转化为**可运行、可测试、可构建、可部署**的真实软件项目。

**一句话**：这不是一个"帮你写代码的 Agent"，而是一个**软件生产系统**——需求进来，可运行的产品出去。

## 快速导航
| 主题 | 页面 |
|---|---|
| 系统怎么运作 | [Architecture](Architecture) |
| Factory Manager 预设 | [Agent Preset](AgentPreset) |
| 一条软件是怎么被生产出来的 | [Production Pipeline](ProductionPipeline) |
| 角色 Agent 团队 | [Agent Roles](AgentRoles) |
| 质量门槛 | [Quality Gates](QualityGates) |
| 项目状态机 | [Project State Machine](ProjectStateMachine) |
| 需求改了怎么办 | [Requirement Change](RequirementChange) |
| 人类怎么介入 | [Human in the Loop](HumanInTheLoop) |
| 安全边界 | [Security Model](SecurityModel) |
| 第一个真实案例 | [Case Study: p-001 Todo SaaS](CaseStudyP001) |
| 常见问题 | [FAQ](FAQ) |
| 接下来做什么 | [Roadmap](Roadmap) |

## 核心承诺
- **Evidence over claims**：任务完成与否由独立验证决定（测试/构建/审查），角色自述不算数
- **Artifact-first**：阶段之间靠产物交接，不靠聊天
- **可恢复**：项目状态持久化，会话重启后继续而非从头再来
- **人类可控**：随时暂停/恢复/重定向/审批

## 实测战绩（p-001）
- 需求 → 架构 → 实现 → 测试 → 审查 → 部署 全自动闭环
- 真实产出 **React + FastAPI + PostgreSQL + Docker** Todo SaaS，`docker compose up` 即可运行
- pytest **63 passed**；安全审计 **25 项检查 PASS**；Review 发现 15 项问题全部修复后 approve
