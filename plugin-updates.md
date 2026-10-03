# Core、Package 与 SandAI 版本更新

面向准备安装或升级的管理员：先找到要使用的组件，阅读最近公开版本的变化与升级影响，再打开完整历史核对目标版本。以下日期按 Asia/Shanghai 时区记录；公开版本于 **2026-10-03** 核对；源码记录和公开发行均不等于目标宿主已升级或通过业务验收。

## Sand Core：0.1.9 稳定版

[0.1.9 公开版本](https://github.com/supdger/sand-core/releases/tag/0.1.9)（2026-10-03）修复菜单初始化失败后首页或重新登录进入 404 的问题。初始化错误保留为 500，权限拒绝和空授权菜单保留为 403；登录重新初始化路由，忽略旧会话结果，避免快速重新登录后新路由被移除。

升级影响：核对 Composer 锁定的 Core 版本，并使用包内工具发布匹配的管理端源码，再验证登录、首页及菜单加载。本次没有数据库迁移。源码发布和前端构建通过不代替目标宿主登录验收。

完整历史：[Core 更新日志](https://github.com/supdger/sand-core/blob/main/CHANGELOG.md)（当前覆盖 0.1.8、0.1.9） · [全部公开版本](https://github.com/supdger/sand-core/releases)。安装操作沿用 [首次安装](getting-started)。

## Sand Package：0.1.9 稳定版；0.1.10-rc.1 预发布版

稳定版 **0.1.9** 修复 Windows 安装插件时已有后端载荷被误判为“插件后端目录缺失”的问题，原待安装候选可继续预检，无需删除或重新下载。

[0.1.10-rc.1 公开预发布](https://github.com/supdger/sand-package/releases/tag/0.1.10-rc.1)（2026-10-01）增加：

- 通过 `host-payload.json` 精确声明并交付宿主应用和专属配置，校验摘要、归属、冲突，关联安装、升级、卸载和失败恢复。
- 已有 PostgreSQL schema 的只读预检和确认重接；不重放安装 SQL，并保护接管前的数据。带额外宿主应用载荷的组合重接仍拒绝。
- Windows 应用载荷和恢复备份相对路径修复，合法目录尾分隔符修复，以及旧候选复制文件的持久化处理。

升级影响：**稳定消费继续使用 0.1.9**；rc.1 供 SandAI 集成验证，不替代稳定发行。已有 Composer 资产消费和原生 Windows 定向证据，但真实 PostgreSQL 生命周期、HTTP、浏览器、业务及 Windows UNC 共享验收仍未完成。Composer 安装只发布源码，不建库、不执行插件 SQL、不启停服务。

需要验证本预发布版时，在已有宿主的 `server/` 目录运行以下命令，保留现有 Webman 安装/更新钩子并先备份配置和前端修改：

```sh
composer require supdger/sand-package:0.1.10-rc.1 --with-all-dependencies
composer show supdger/sand-package
```

确认版本为 `0.1.10-rc.1` 后，单独安排目标宿主的安装、升级、恢复及卸载验证；依赖更新不执行这些数据库动作。普通稳定版安装入口仍按包 README 操作。

完整历史：[Package 更新日志](https://github.com/supdger/sand-package/blob/main/CHANGELOG.md) · [全部公开版本](https://github.com/supdger/sand-package/releases)。安装与发行操作沿用 [仓库插件分发](repository-plugin-distribution)。

## SandAI：0.1.0 公开预览包

[最近公开预览包 sand-ai-v0.1.0-preview-2821503](https://github.com/supdger/sand-ai/releases/tag/sand-ai-v0.1.0-preview-2821503)（2026-09-21）从独立 SandAI 仓库重新构建，并在包文档中明确源码归属。该包采用插件独立布局，不含当前统一宿主应用载荷候选；模型、文件、解析、任务、用量及追溯由插件内代码承担，身份与服务授权依赖 SandIAM。

升级影响：这是开发与隔离测试预览包，真实宿主升级和完整业务链验收仍未完成，暂不建议用于正式环境。由维护者先核实 SandAdmin、SandPackage、SandIAM 的版本组合和包摘要；不能仅凭版本号相近认定兼容。当前工作区的 0.1.2、0.1.3 及可续跑会议模式属于未发布源码候选，不能从本公开预览包获得，也不能拿候选教程操作旧包。

完整公开历史：[SandAI 全部发布记录](https://github.com/supdger/sand-ai/releases)。使用目标预览包前阅读 [该版本源码 README](https://github.com/supdger/sand-ai/blob/sand-ai-v0.1.0-preview-2821503/README.md)，安装边界以对应版本为准。

## 其他组件与宿主

- [SandAdmin 宿主版本更新](changelog)
- [SandIAM 版本更新](https://github.com/supdger/sand-iam/wiki/Changelog)
- [SandWorkflow 版本更新](https://github.com/supdger/sand-workflow/wiki/Changelog)

回到 [Wiki 首页](Home)。
