# SandAdmin 使用文档

SandAdmin 是基于 Webman 的 PostgreSQL 后台宿主，提供账号、权限、系统配置、代码生成、任务调度和可选插件管理。它是独立维护的 SaiAdmin 6.x fork；业务插件各自维护源码、版本和安装说明。

安装指南面向当前已发布的 SandAdmin 宿主发行及其锁定的 Sand Core、SandPackage 版本；具体版本号、工具链和已记录的验收范围统一见[版本与验证范围](version-scope)，本页不另写版本。PHP 要求至少 8.2，前端使用 packageManager 固定的 pnpm 版本并推荐 Node.js 22 系列。

## 版本更新

升级前先看 [Sand Core、SandPackage 与 SandAI 版本更新](plugin-updates)，了解最近公开版本的变化、升级影响和已知限制。

- [SandAdmin 宿主版本更新](changelog)
- [SandIAM 版本更新](https://github.com/supdger/sand-iam/wiki/Changelog)
- [SandWorkflow 版本更新](https://github.com/supdger/sand-workflow/wiki/Changelog)

## 第一次使用

1. [本地运行与首次安装](getting-started)：准备空 PostgreSQL 数据库，启动后端和前端，完成安装并登录。
2. [配置参考](configuration)：核对数据库、端口、缓存与前端代理。
3. [从仓库安装插件](repository-plugin-distribution)：选择独立 Release，完成后端生命周期及管理端验证。
4. [部署与升级](deployment)：保存配置和持久数据，构建并发布前端，在目标环境验收。

遇到问题先看[排障](troubleshooting)。插件自身的配置、业务流程、数据保留和卸载影响以该版本包内 README 为准。

## 开发与维护

- [Package 载荷与重接参考](package-reference)、[SandAI 源码维护](sandai-plugin-maintenance)。
- [架构与插件边界](architecture)及[仓库治理](repository-governance)：判断代码归属和公共契约。
- [插件开发](plugin-development)、[仓库分发](repository-plugin-distribution)、[前端载荷契约](frontend-plugin-activation)：打包、兼容与前端生效边界。
- [宿主消费与同步](host-consumer-sync)：锁定版本并保护消费方数据。
- [PostgreSQL 生命周期适配](saipackage-postgresql-adaptation)与[旧失败升级恢复契约](failed-upgrade-recovery-contract)：维护者处理具体驱动和旧现场。
- [宿主版本更新](changelog)、[更名兼容](sandadmin-rename-notice)、[来源和许可证](upstream-and-licensing)。

安装器会写入数据库并生成 `.env`；执行前应确认目标为空数据库且有初始化权限。实际验证范围见[版本与验证范围](version-scope)。
