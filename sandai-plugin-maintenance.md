# SandAI 插件源码维护与验证

本页面向插件维护者，保存公开插件源码的同步与验证入口。管理员安装包的最小步骤见 [SandAI README](https://github.com/supdger/sand-ai)，对应公开版本和统一应用候选的区别见 [版本更新](plugin-updates)。本页描述公开插件形态，不是未发布统一应用载荷的操作指南。

## 边界

安装前，宿主必须已安装 SandIAM。SandIAM 负责身份、application、environment、workload client、
credential、service grant 与访问审计；SandAI 仅消费已验证的上下文，并负责模型、能力路由、私有文件、
解析、任务、用量和来源追溯。

SandAI 的主应用开发、演示和生产运行归维护者指定的独立 SandAI 工作区；本目录仅维护开源插件包及其
SandAdmin 安装验证。发布前必须在可丢弃的 PostgreSQL SandAdmin 宿主完成
`uninstall -> install -> update -> uninstall` 生命周期和真实 API/管理端验收。

修改必须先落在权威仓库，再受控同步到验证宿主；同步后用目录比较确认验证副本与权威源码一致（由维护者在源码树内执行比对，比对结果应报告为字节级一致）。该文件一致性检查不代替 PostgreSQL
生命周期、真实 API 或管理端验收。

[返回 Wiki 首页](Home)。
