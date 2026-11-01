# 失败升级恢复契约 v2

> 兼容范围：本文描述旧恢复记录的 `LegacyInstallLogic` 路径。新 `saipackage-pg-v1`
> 普通安装不要求该恢复协议；新包不能调用旧恢复入口。参见
> [SandPackage PostgreSQL 适配](https://github.com/supdger/sandadmin/wiki/saipackage-postgresql-adaptation)。

SandPackage 是通用宿主能力。可恢复候选自带规范化的 `recovery/failed-upgrade.v2.json`；宿主不保存任何插件专属的目录、版本、菜单、迁移或路径 profile。

## 描述符与 profile

描述符绑定 `app`、`from_version`、`to_version`、规范化载荷摘要、`update.sql` 摘要和一份 profile。算法 `sandpackage-normalized-package-manifest/v1` 对形如 `{algorithm, files: {relative_path: sha256}, schema: "sandpackage.normalized-package-manifest/v1"}` 的规范 JSON 取哈希。文件大小不参与序列化；哈希的是候选原始字节，包含 `info.ini`。规范化载荷只排除生成的根描述符文件，以及位于 `plugin/<描述符 app>/recovery/failed-upgrade.v2.json[.sha256]` 的精确镜像；归属其他 app 的、嵌套的或形似的描述符路径仍属于载荷身份。未知算法标识一律失败关闭。

profile 的 `app`、`from_version`、`to_version` 必须与描述符元组完全相等，且目标版本必须大于源版本。profile 是规范 JSON，只允许以下断言类型：`relations_exact`、`relation_absent`、`column_exact`、`constraint_exact`、`index_exact`、`menu_rows_exact`、`ledger_absent`，最多 256 条断言。表标识符使用候选 app 前缀。约束与索引标识符可以在该 app 前缀之前加一个有限的惯例种类前缀（按适用情况为 `ck_`、`fk_`、`pk_`、`uk_`、`uq_`、`ux_`、`idx_`、`ix_`）；任意命名仍然非法。菜单 code 使用 `str_replace('-', '_', app) . ':'`。校验器只执行固定的参数化 PostgreSQL 系统目录查询。

`constraint_exact` 绑定约束类型、名称、校验状态，以及外层去空白后完整的 `pg_get_constraintdef(..., true)` 定义；它不会消除类型转换、分组括号、字面量内部空白或正则语法。SQL、PHP、shell 命令、任意路径、重复键、非规范 JSON、超长值和未知断言词都会被拒绝。

## 恢复接口

恢复接口只返回安全的元组字段。

`inspectFailedUpgradeRecovery` 是只读的，返回 `{app, from_version, to_version, recovery_mode, runtime_restore_required, runtime_drift, allowed_actions, message}`；`runtime_drift` 是布尔值，从不暴露运行时路径。存在运行时漂移或保留的恢复 journal 时，唯一可用动作是 `restore_runtime_from_backup`。运行时文件与身份绑定的升级前清单完全一致后，唯一动作是 `prepare_failed_upgrade_replacement`。历史 `database_update` 失败只有在四个 v2 候选摘要全部缺失时才能进入该引导路径；部分身份一律阻断。随后准备的替换候选绑定已验证的备份，不信任过期的活动候选。

`verifyFailedUpgradeRecovery` 需要 `appName` 和 `replacementId`，返回 `{app, from_version, to_version, replacement_id, profile_hash, verdict, recovery_state, evidence_fingerprint, assertions_total, assertions_passed, failed_assertion_ids, audit_written, allowed_actions, message}`。正式 Gate A 显式初始化名为 `pgsql` 的 Think ORM 连接，把返回的 PDO 交给校验器，在 PostgreSQL 的 `READ ONLY`、`REPEATABLE READ` 事务中执行，且不写入恢复审计状态。只有在元组与 replacement id 一致、两个哈希均为小写 SHA-256、全部断言通过、`failed_assertion_ids` 为空、`audit_written` 为 false、`verdict` 为 `retry_safe`、`allowed_actions` 恰为 `['replace_failed_upgrade_candidate']` 时，前端才可以放开替换操作。

`restoreRuntimeFromBackup` 只接受完全一致的确认串 `RESTORE RUNTIME <app>@<from_version>`。其持久化 `result` 与身份绑定，`presentation` 始终声明 `recovery_mode=verification_required`，下一个动作只能是 `prepare_failed_upgrade_replacement`。它会重新校验备份、登记、部署和运行时清单，暂存私有副本，对文件 fsync，把精确路径写入 journal，隔离当前运行时目标，原子重命名暂存目标，并在下次调用时收敛被中断的事务。它不执行 SQL、不改候选、不修改失败登记结构、不重载服务。成功后状态仍为 `verification_required`；重复提交同一份已确认请求是幂等的。

`prepare` 只做预检并保留候选，返回 `{app, from_version, to_version, replacement_id, profile_hash, message}`。其记录冻结失败尝试的备份 ID、归档、载荷、描述符、profile 和 `update.sql` 哈希。`replace` 与 `retry` 在各自的锁下重新校验运行时就绪状态、包证据和目录状态。确认文本由调用方提供，宿主从不代为生成。所有业务拒绝使用 `plugin\sandadmin\exception\ApiException`，错误码 `400`。

## 组件职责

- `FailedUpgradePackageIdentity`：描述符、规范化载荷、生命周期文件、保留归档及各项摘要计算。
- `FailedUpgradeRecoveryInspector`：只读的失败形态与运行时漂移判定。
- `FailedUpgradeRecoveryVerifier`：固定、参数化、只读的 PostgreSQL 系统目录词汇表。
- `FailedUpgradeRecoveryCoordinator`：`inspect -> restore? -> prepare -> verify -> replace -> retry` 的次序与精确确认串。
- `FailedUpgradeRecoveryFileTransaction`：私有 stage/quarantine 根目录、`0600` 原子 journal、fsync、原子重命名及中断收敛。
- `FailedUpgradeRecoveryAudit`：固定的审计字段白名单与已验证的 Web/OS 操作者身份。
- `InstallLogic`：保留为兼容门面，提供通用宿主生命周期原语；它不选择任何插件专属的恢复 profile。

同一套契约同时通过已鉴权的管理路由和 `php webman sandpackage:recover` 提供；`gate-a` 是只读的“已准备替换候选”校验的显式 CLI 别名。CLI 写操作的审计身份取自实际 OS 账户，可选的显示标签不能替代该身份。

每个 install、update、retry 和 uninstall 脚本都经过 PostgreSQL 生命周期执行器。执行器会分词 PostgreSQL 的单引号、双引号、E 字符串、行注释、嵌套块注释和 dollar quote，拒绝格式错误的输入和 `COPY FROM STDIN`。没有显式事务的脚本被整体包裹一次；带显式事务的脚本保留自身事务块，必须逐块关闭，且不能混用显式与隐式块。任何失败都会回滚当前活动事务。

## 中断的升级前备份恢复

在 `saipackage-pg-v1` 之前的旧实现中，当存储的登记摘要已过期时，一个本身有效的已安装包可能被留在 `runtime/sandpackage/backups/<backup_id>`（旧存储根；现行持久存储根是 `server/storage/sandpackage/`），候选 journal 冻结在 `backed_up`。这与 `database_update` 失败不同：候选 SQL 和文件部署都还没有开始。

支持的修复路径被刻意限定在很窄的范围：

1. 带 `appName` 调用 `POST /app/sandpackage/install/inspectInterruptedPreUpgradeBackup`。该接口只读，会校验 app 与版本、保留的逐文件包清单、过期的登记摘要、实际部署摘要和两个已部署的运行时目标，并返回精确的 `confirmation`。
2. 核对返回的 app、版本、备份 ID 和两个 SHA-256 值。
3. 带 `appName` 和原样未改的 `confirmation` 调用 `POST /app/sandpackage/install/restoreInterruptedPreUpgradeBackup`。
4. 确认结果为 `state=restored` 且 `sql_executed=false`，再刷新插件列表，然后才开始新的上传。

确认串格式为
`RESTORE PRE-UPGRADE <app>@<from_version> <backup_id> <previous_registration_manifest>:<deployment_manifest>`。

写操作会获取该 app 的操作锁，只恢复保留的包目录，把它的登记摘要归一到已经验证过的部署摘要，并持久地移除 journal。它不执行生命周期 SQL、不部署文件、不登记服务、不重载服务。确认串错误、文件漂移、路径冲突或 journal 不完整时，备份和 journal 会原地保留以供诊断。目录重命名之后发生的中断，可以用同一份确认串重试。

不要手工编辑 journal 或摘要、手工重命名备份，也不要把这个入口用于数据库失败。数据库已提交后的续作需要另一套带收据的生命周期契约；本恢复不推断 SQL 是否已提交，也从不跳过或重跑 SQL。
