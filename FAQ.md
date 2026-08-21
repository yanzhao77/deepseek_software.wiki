# FAQ

## 这个项目和"帮我写代码的 Agent"有什么区别？
它不是一次性生成代码，而是完整的生产系统：需求→设计→架构→实现→测试→安全→构建→部署→交付，带状态机、质量门槛、失败恢复、需求变更影响分析。

## 我该用哪个预设？
「软件工厂模式」（software-factory）——它从官方 standard 复制而来，具备完整编码能力 + Factory Manager 职责。

## 工厂能把代码写到我的仓库吗？
可以：每个项目有独立 workspace（独立 git 仓库），产物自动提交；工厂自身的项目状态在 `projects/<id>/`。

## 为什么角色是"子代理"而不是独立进程？
Harness 的 continuable 子代理提供持久会话、动态创建、可复用/可打断——正好是角色 Agent 需要的，无需自建 Agent Runtime。

## 需求变了怎么办？
走需求变更引擎：影响分析 → 变更计划 → 确认 → 增量执行，只重跑受影响任务（见 Requirement Change）。

## 生产部署安全吗？
遵守 Harness 沙箱/审批；危险操作只在 Factory Manager 层；子代理 approval 固定 never。已知低危项见 Security Model 的遗留清单。

## 能同时跑多个项目吗？
架构支持（每项目独立目录/状态/workspace/预算），多用户组织模型是 Roadmap 项。

## 为什么 workspace 被工厂仓库忽略？
被生产的软件是独立产品，有它自己的 git 仓库与历史；工厂仓库只管工厂本身（状态/模板/脚本/报告）。
