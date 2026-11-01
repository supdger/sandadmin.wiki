# 版本与验证范围

版本号、源码 commit、Composer 包版本和插件版本是不同身份，不能混用。

## 当前指南的来源

本页是本 Wiki 与仓库 README 的唯一版本来源；其他页面引用本页，不各自维护版本号。以下版本于 **2026-11-01** 按公开 GitHub Release、tag 和已发布的 `server/composer.lock` 核对。正常 Composer 消费、实际发布文件和运行结果分别记录，版本存在不代替实际安装。

| 对象 | 公开版本 | 范围 |
| --- | --- | --- |
| SandAdmin 宿主最新发行 | `0.2.3`（2026-10-05） | 该发行的 `server/composer.lock` 锁定 Sand Core `0.2.4`、SandPackage `0.2.4` |
| Sand Core 最新发行 | `0.2.5`（2026-11-01） | 管理端白屏兜底；系统更新契约 `host_min 0.2.0`，无 schema/skeleton 变更 |
| SandPackage 最新发行 | `0.2.15`（2026-11-01） | 系统更新健壮性与安装生命周期加固；`host_min 0.2.0`，无 schema/skeleton 变更 |
| 宿主主线依赖约束 | Core、SandPackage 均为 `^0.2.4` | 实际锁定版本以所用 revision 的 `server/composer.lock` 为准，不以约束推定 |
| 前端 packageManager | `pnpm@11.19.0` | 当前安装须使用该固定版本；pnpm 9 不能替代 |
| 前端 engines 声明 | Node.js `>=20.19.0`、pnpm `>=11.19.0` | 这是声明下限，不是推荐值 |
| 推荐 Node.js | 22 系列（至少 `22.12.0`） | 推荐值不扩大也不替代上面的 engines 声明 |

来源：[宿主 0.2.3](https://github.com/supdger/sandadmin/tree/0.2.3)、[Core 全部发行](https://github.com/supdger/sand-core/releases)、[SandPackage 全部发行](https://github.com/supdger/sand-package/releases)、[宿主 0.2.3 的 composer.lock](https://github.com/supdger/sandadmin/blob/0.2.3/server/composer.lock)。

Core 与 SandPackage 独立发行，版本号不同步；它们可能高于宿主最新发行所锁定的版本。基础包发行不会自动升级已有部署，宿主需要先更新约束与锁文件、重新发布并构建管理端，再按自己的组合验收。

已记录的运行结果限于其对应版本：宿主 `0.2.1` 组合在 macOS 完成正常 Composer 安装与受管前端发布校验，在 Windows 完成新空测试库的真实安装和开发模式登录。这些结果不自动覆盖当前版本组合，也不构成生产部署或全平台结论。

## 历史快照：2026-09-30

以下值仅记录当时指南来源，不用于当前安装要求：

| 对象 | 核查值 | 说明 |
| --- | --- | --- |
| 最新公开宿主 Release | `0.1.1`，2026-09-27 发布 | 无 Release 附件；不能据此推定所有主线修改已进入该版本 |
| 本 Wiki 操作指南来源 | `276c89e188c5346df8535eb9b90608f189a3e572` | 核查时公开 `main`，固定 SHA 便于复核 |
| 主线锁定核心 | `sand-core 0.1.8`，`43b547a5651ec8912ad28792a577c5ea7f05de38` | 由 `server/composer.lock` 确认 |
| 主线锁定安装器 | `sand-package 0.1.9`，`3d5a25363ff75298b7e2fa4689984cb8ac89a287` | 与核心包分开版本化 |
| 主线 Webman framework | `v2.2.4` | 不是宿主版本号 |
| 主线前端声明 | Node.js `>=20.19.0`，pnpm `>=8.8.0` | 未声明 `packageManager`；声明下限不足以证明锁定依赖可用 |
| 实际锁文件约束 | `lockfileVersion: 9.0`，Vite `7.1.7` | pnpm 8 不兼容 v9 锁文件；Vite 要求 Node `^20.19.0 || >=22.12.0` |
| 当时指南选定组合 | Node.js 22 系列 `>=22.12.0`，pnpm `9.15.9` | 依据工具链约束选定，未宣称已完成平台运行验收 |

来源：[公开 Release](https://github.com/supdger/sandadmin/releases/tag/0.1.1)、[固定主线](https://github.com/supdger/sandadmin/tree/276c89e188c5346df8535eb9b90608f189a3e572)、[Composer 锁文件](https://github.com/supdger/sandadmin/blob/276c89e188c5346df8535eb9b90608f189a3e572/server/composer.lock)、[前端声明](https://github.com/supdger/sandadmin/blob/276c89e188c5346df8535eb9b90608f189a3e572/sandadmin-artd/package.json)。

工具链依据：[公开 pnpm 锁文件](https://github.com/supdger/sandadmin/blob/276c89e188c5346df8535eb9b90608f189a3e572/sandadmin-artd/pnpm-lock.yaml)、[pnpm 9 锁格式常量](https://github.com/pnpm/pnpm/blob/v9.0.0/packages/constants/src/index.ts)、[pnpm 8 锁格式常量](https://github.com/pnpm/pnpm/blob/v8.8.0/packages/constants/src/index.ts)、[Vite 7.1.7 Node 要求](https://github.com/vitejs/vite/blob/v7.1.7/packages/vite/package.json)。

## 候选与正式版本

未提交源码、开发候选、公开主线和 Release 可能使用不同工具链与基础包组合。选择候选时应另行记录 revision、依赖锁文件和实际验收，不能把候选版本作为公开 Release 的安装要求，也不能为了追随文档而降级已锁定的基础包。

## 验证范围

此指南的依据是公开锁定源码、配置和接口契约，不提供当前组合的全平台运行或生产就绪保证。PHP/前端构建、macOS/Windows/Linux 启动、数据库初始化、登录、插件升级卸载与业务链均须在实际环境验证，并分别记录结果。历史页面所列环境与结果仅适用于其原版本，不能自动覆盖当前组合。

插件 `host_min` / `host_max` 声明兼容范围，真实验收记录须另外绑定宿主 revision、插件版本、平台、生命周期和业务路径。页面中的设计契约也不表示相应自动化入口已经实现，特别是[前端载荷激活](frontend-plugin-activation)。
