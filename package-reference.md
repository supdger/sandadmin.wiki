# SandPackage：应用载荷、schema 重接与兼容声明

本页保存基础包的详细操作参考。内容依据公开源码主线读取：[sand-package README](https://github.com/supdger/sand-package/blob/main/README.md)。当前操作范围和版本状态见 [版本更新](plugin-updates)，版本号见 [版本与验证范围](version-scope)，首次准备宿主见 [本地运行与首次安装](getting-started)。具体宿主操作由拥有相应权限的管理员执行。

本页所述的源码检查、只读预检和录制式验证都不代替目标宿主上的真实安装、升级与业务验收；验收层级的统一说明见 [版本与验证范围](version-scope#验证范围)。

## 受控宿主应用载荷（集成验证候选）

插件 ZIP 可通过根 `host-payload.json` 精确声明随包交付的 `app/**` 和 `config/<plugin>_*.php` 文件及 SHA-256（`<plugin>` 为该插件自己的配置前缀）。安装器校验清单与 ZIP 实际文件一致，检查目标归属和冲突，并在安装、升级、卸载及失败恢复中处理这些文件。没有清单的普通插件继续按原有目录安装；不能从源码拉取或手工复制宿主文件来冒充安装结果。

这项能力目前仅完成源码与录制式生命周期验证。Composer 依赖安装与数据库初始化是不同操作；本包不选择或创建 SandAdmin 数据库。

## 已有 PostgreSQL schema 重接

插件可以在 ZIP 根目录附带 `existing-schema.json`，声明对应版本的 `install.sql` 摘要、迁移账本、表集合与 PostgreSQL 结构指纹。普通安装仍走原有路径。已有数据库必须使用专门的重接入口，不能重放 `install.sql`。

1. 上传插件 ZIP，保留待安装候选。
2. 超级管理员调用 `POST /app/sandpackage/install/inspectExistingSchemaAttach`，提交 `appName` 和当前数据库名 `database`。预检核对候选包、数据库身份、迁移账本、表集合和结构指纹，返回绑定这些内容的 `confirmation`。
3. 超级管理员调用 `POST /app/sandpackage/install/attachExistingSchema`，提交相同 `appName`、`database` 和完整 `confirmation`。安装器重新核对后部署文件并登记插件，全程不执行 `install.sql`；完成前再次核对数据库结构。此入口不重启服务，服务重载需在另行授权的宿主操作中完成。

重接登记带有 `existing_schema_attached` 标记。普通卸载和自动异常清理会拒绝删除接管前就存在的数据。重接文件采用逐文件事务，部分复制可在核对摘要后继续，外部改动会拒绝。失败后由超级管理员调用 `POST /app/sandpackage/install/inspectExistingSchemaAttachRecovery`（`appName`），取得绑定当前候选、数据库和文件现场的 `confirmation`，再调用 `POST /app/sandpackage/install/continueExistingSchemaAttach`（`appName`、`confirmation`）；管理页面提供相同操作。此恢复只处理没有额外 `host-payload.json` 的重接包，不执行数据库脚本或服务重载。

## 插件宿主版本声明

ZIP 根 `info.ini` 的 `support` 使用实际 SandAdmin 宿主版本：`>=0.1.0` 声明包含最低版本，可写 `>=0.1.0 <=0.2.0` 加包含最高版本。上下界使用稳定三段版本；无上界时达到最低版本的未来主版本也满足声明。

安装器出于历史兼容仍能解析 `6.x`、`0.1.x` 通配符和 `|` 分支并集（`6.x` 只匹配 6 主版本），但新发布不得使用通配符：它会隐式添加一个未经验证的上限。新包一律写 `>=<host_min>`，只有确有经过验证的上界才显式补 `<=`。

非法声明、缺失宿主版本或并集中任一非法分支均拒绝。宿主 build 信息不影响判断，`0.1.0-rc.1` 尚未达到 `>=0.1.0`。后端安装在处理插件依赖或数据库脚本前检查声明，管理页面同样检查；插件作者应同时更新发布包与 catalog 的范围。

本地行为检查：`php server/tests/SandPackage/HostVersionCompatibilityTest.php`、`php server/tests/SandPackage/HostCompatibilityInstallPreflightTest.php`。前端使用同一 JSON 数据集核验真实 helper。

[返回 Wiki 首页](Home)。
