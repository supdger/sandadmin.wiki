# SandAdmin 版本更新

本页是 SandAdmin 宿主发行的索引页。Sand Core、SandPackage 与 SandAI 的变化见 [版本更新](plugin-updates)，当前版本号见 [版本与验证范围](version-scope)。

每个版本的完整变化以[仓库 CHANGELOG](https://github.com/supdger/sandadmin/blob/main/CHANGELOG.md)和对应 Release 说明为准，Wiki 不复制维护另一套更新日志。

## 发行索引

| 版本 | 发布日期 | 记录 |
| --- | --- | --- |
| `0.2.3` | 2026-10-05 | [Release](https://github.com/supdger/sandadmin/releases/tag/0.2.3) |
| `0.2.2` | 2026-10-05 | [Release](https://github.com/supdger/sandadmin/releases/tag/0.2.2) |
| `0.2.1` | 2026-10-04 | [Release](https://github.com/supdger/sandadmin/releases/tag/0.2.1) |
| `0.2.0` | 2026-10-03 | [Release](https://github.com/supdger/sandadmin/releases/tag/0.2.0) |
| `0.1.1` | 2026-09-27 | [Release](https://github.com/supdger/sandadmin/releases/tag/0.1.1) |
| `0.1.0` | 2026-09-21 | [Release](https://github.com/supdger/sandadmin/releases/tag/0.1.0) |
| `0.1.0-rc.1` | 2026-09-21 | [预发布](https://github.com/supdger/sandadmin/releases/tag/0.1.0-rc.1) |

`0.2` 系列均不执行数据库迁移，也不自动升级已有部署；每次发行都需要更新依赖、重新构建并发布管理端。各版本锁定的 Sand Core 与 SandPackage 版本以该 tag 的 `server/composer.lock` 为准。

## 早期版本说明

### 0.1.1 · 2026-09-27

[公开 Release](https://github.com/supdger/sandadmin/releases/tag/0.1.1)调整源码下载内容及已有 Webman 的默认基础包安装入口。该 Release 没有附件，源码快照不等于 ZIP 业务插件包。之后主线的锁文件和代码变化不自动属于 0.1.1。

### 0.1.0 · 2026-09-21

[公开 Release](https://github.com/supdger/sandadmin/releases/tag/0.1.0)属于早期发布路线。历史上 `supdger/sandadmin` Composer 包的安装说明只用于追溯旧消费者，当前入口见[首次安装](getting-started)，不要照旧版本说明混装基础包。

### 0.1.0-rc.1 · 2026-09-21

[预发布记录](https://github.com/supdger/sandadmin/releases/tag/0.1.0-rc.1)保留候选阶段的包装与验证限制。预发布构建或离线验证不等于数据库、插件生命周期和生产业务链验收。

上游继承来源和授权见[来源与许可证](upstream-and-licensing)。现有更名地址继续保留在[兼容通知](sandadmin-rename-notice)，升级前按实际锁定版本核对。
