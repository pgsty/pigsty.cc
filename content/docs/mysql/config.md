---
title: 集群配置
weight: 5011
description: 规划 MySQL 拓扑与身份，声明业务数据库、用户、参数覆盖与备份策略。
icon: fa-solid fa-code
module: [MYSQL]
categories: [参考]
---

MYSQL 模块通过清单（Inventory）声明集群，`mysql.yml` 将现场收敛到声明状态。本页介绍拓扑规划与全部配置项的写法；参数细节见 [参数参考](/docs/mysql/param)。


--------

## 部署前检查

- 目标节点已完成 [`NODE`](/docs/node) 纳管，共享 CA 已安装到 `/etc/pki/ca.crt`（由 `node_ca` 负责，MySQL 角色只签发叶证书）；
- 使用 [演示模板](/docs/conf/mysql84/) 的在线仓库，或先在管理节点准备包含 MySQL 的本地仓库。
- 平台在支持矩阵内：`x86_64` 的 EL 8/9/10、Debian 12/13、Ubuntu 22/24，或 `aarch64` 的 EL 9/10；
- 三个平台密码（`mysql_root_password`、`mysql_monitor_password`、`mysql_cluster_password`）已改为生产值——预检会拒绝 `CHANGE_ME` 开头的占位密码，且 `mysql_monitor_password` 禁止包含 `%(...)s` 形式的 INI 插值表达式。

### 选择软件源

在线安装时，演示模板设置 `repo_enabled: false` 和 `node_repo_modules: node,infra,pgsql,mysql`。切换到本地仓库时，在 `all.vars` 中用以下四项替换这两项。

```yaml
repo_enabled: true
repo_modules: node,infra,pgsql,mysql
repo_extra_packages: [mysql]
node_repo_modules: local
```

`repo_modules` 指定管理节点构建仓库时使用的上游源。默认包清单依赖 `pgsql` 源中的工具和依赖包，启用此源不会创建 PostgreSQL 实例。`repo_extra_packages` 中的 `mysql` 是一组软件包的别名。先按目标系统和架构 [构建本地仓库](/docs/infra/admin/repo/)，再让节点使用 `local`。


--------

## 身份参数

每套集群由清单分组声明，两个身份参数必填：

| 参数              | 层级 | 说明                                           |
|:----------------|:--:|:---------------------------------------------|
| `mysql_cluster` | 集群 | 集群名，必须与清单分组名一致（成员须位于同名分组）；也是备份子目录与监控 `cls` 标签 |
| `mysql_seq`     | 实例 | 单机为 `1`；HA 为连续的 `1..3`（用于生成实例名与确定首次引导协调者）     |
{.full-width .wide .expand}

拓扑由成员数量决定：**1 个成员是单机，3 个成员是 InnoDB Cluster**，其他数量会被预检拒绝。`mysql_seq=1` 只是首次引导协调者，不代表运行时主库；实例 `server_id` 由成员 IPv4 地址按 32 位无符号整数自动推导（非 IPv4 主机名取 SHA-1 前 32 位），无需手工指定。

实例名为 `{{ mysql_cluster }}-{{ mysql_seq }}`（如 `my-test-1`）。清单中的主机地址（IP 或可解析主机名）就是 MySQL 与 MGR 的通告地址，部署后不可通过普通重跑变更。


--------

## 单机实例

最小可用的单机声明：

```yaml
my-meta:
  hosts:
    10.10.10.10: { mysql_seq: 1 }
  vars:
    mysql_cluster: my-meta
```

单机没有 Router（`6446/6447` 不存在），客户端直连 `3306`。备份、监控、TLS 与 HA 模式完全一致。


--------

## 三节点 InnoDB Cluster

```yaml
my-test:
  hosts:
    10.10.10.11: { mysql_seq: 1 }
    10.10.10.12: { mysql_seq: 2 }
    10.10.10.13: { mysql_seq: 3 }
  vars:
    mysql_cluster: my-test
    mysql_databases:
      - { name: app }
    mysql_users:
      - name: app
        host: '%'
        password: DBUser.App
        connlimit: 20
        priv: { 'app.*': 'ALL PRIVILEGES' }
```

部署后形成单主 MGR：一个 PRIMARY 可写，两个 SECONDARY 只读，容忍一台故障。每个成员运行 Router，从任一成员的 `6446` 都能到达当前主库。若同组启用了 [`NODE`](/docs/node) 模块的二层 VIP（`vip_enabled: true`、`vip_address`、`vip_vrid`），VIP 会自动加入各成员 TLS 叶证书 SAN，客户端可直接通过统一入口 `<vip>:6446`（读写）与 `<vip>:6447`（只读）接入。

> [!WARNING] 集群收敛与单成员限域规则
> 完整部署、引导和配置变更要选中集群的全部成员。`mysql_provision`（含 `mysql_db`、`mysql_user`、`mysql_platform_user`）允许限制到部分成员，实际执行时必须包含当前 PRIMARY。`mysql_backup`、`mysql_monitor`（别名 `monitor`）、`mysql_exporter` 也可单独选择成员。仅使用 `mysql_register`、`register` 或 `add_metrics` 时，剧本按清单校验身份并在 INFRA 更新监控目标，不登录 MySQL 节点。


--------

## 业务数据库

`mysql_databases` 是增量声明的数据库列表：

```yaml
mysql_databases:
  - { name: app }                                              # 默认 utf8mb4 / utf8mb4_0900_ai_ci
  - { name: app2, encoding: utf8mb4, collate: utf8mb4_general_ci }
```

| 字段         | 默认值                  | 说明                           |
|:-----------|:---------------------|:-----------------------------|
| `name`     | 必填                   | 库名，`[A-Za-z0-9_$-]`，不能使用系统库名 |
| `encoding` | `utf8mb4`            | 字符集                          |
| `collate`  | `utf8mb4_0900_ai_ci` | 排序规则                         |
{.full-width}

每个条目只接受以上三个字段；额外字段会在预检阶段被拒绝。

声明是 **增量收敛**：重跑会创建缺失的库，但从列表删除条目不会 DROP 数据库。删除数据属于手工运维操作。

> [!NOTE] 所有表都必须有主键
> 平台默认启用 `sql_require_primary_key=ON`：创建无主键表会报 `ERROR 3750`。这不是刁难——无主键表在 MGR 下只读不可写，还会在灾难恢复时阻塞 AdminAPI 重建集群。请为所有表定义主键（或使用不可见列主键）；确有特殊需要时可通过 `mysql_parameters` 关闭。


--------

## 业务用户

`mysql_users` 是增量声明的用户与授权列表：

```yaml
mysql_users:
  - name: app                        # 用户名
    host: '%'                        # 授权来源，默认 '%'
    password: DBUser.App             # 必填，支持特殊字符
    connlimit: 20                    # MAX_USER_CONNECTIONS，0 为不限
    priv:                            # 授权映射：'库.表' -> 权限列表
      'app.*': 'ALL PRIVILEGES'
      'app2.*': 'SELECT, INSERT, UPDATE, DELETE'
```

授权范围写作 `'库.表'`，两侧都可以用 `*` 通配（如 `'*.*'`、`'app.*'`）；权限值为逗号分隔的权限名。预检会校验用户名、host、权限范围与权限词的合法性，拒绝畸形声明。

行为约定：

- 用户不存在则创建，存在则按声明更新密码与连接数上限；
- `priv` 中的授权会被执行（GRANT），但 **移除映射不会自动 REVOKE**；
- 不能声明 `root`、`dbuser_monitor`、`dbuser_cluster`、`dbuser_backup` 这些平台身份；
- 服务端强制 TLS：客户端默认的 `PREFERRED` 模式会自动协商加密，明文连接（`DISABLED`）会被拒绝；建议显式使用 `VERIFY_CA` 校验证书。


--------

## 参数覆盖

`mysql_parameters` 用于覆盖 `[mysqld]` 配置，追加渲染在托管配置末尾（同名参数后写生效）：

```yaml
my-test:
  vars:
    mysql_cluster: my-test
    mysql_parameters:
      max_connections: 500
      long_query_time: 2
      innodb_print_all_deadlocks: true   # 布尔渲染为 ON/OFF
```

规则与安全边界：

- 键名须为普通选项名（字母开头，可含 `._-`），值必须是单行标量；
- 渲染后的配置仍会经过 `mysqld --validate-config` 校验，非法参数在部署阶段即失败，不会影响运行中的服务；
- **平台保留参数不可覆盖**：身份与协议（`user`、`pid_file`、`server_id`、`datadir`、`socket`、`port`、`bind_address`、`mysqlx_bind_address`、`report_host`、`mysqlx` 等）、复制与插件（`gtid_mode`、`enforce_gtid_consistency`、`log_bin`、`relay_log`、`plugin_load*`、`clone`、`plugin_clone`、`plugin_mysqlx`、`group_replication_*` 等）以及 TLS（`require_secure_transport`、`ssl_*`）由角色统一管理，声明即拒绝；
- 参数变更会触发 [编排式滚动重启](/docs/mysql/admin#修改集群参数)：从库先行、主库殿后。

内存基线无需手工配置：在独占 MySQL 节点上，缓冲池（`innodb_buffer_pool_size`）默认为节点物理内存的 **50%**；与 PostgreSQL 混部（节点定义了 `pg_cluster`）时自动收敛为 **25%**，同时始终为系统保留至少 `1 GiB` 内存（下限 `256 MiB`）。Redo 容量（`innodb_redo_log_capacity`）默认为缓冲池的一半（限制在 `128 MiB`–`4 GiB`），默认 `max_connections` 为 `1000`，复制并行度按 CPU 核数推导。需要精确控制时用 `mysql_parameters` 覆盖对应参数即可。


--------

## 数据目录与备份配置

```yaml
mysql_data: /data/mysql               # MySQL 数据目录（含 binlog 与 tmp 子目录）
mysql_backup_enabled: true            # 默认开启每日全量备份
mysql_backup_dir: /data/backups/mysql # 本地备份根目录（禁止与 mysql_data 重叠）
mysql_backup_retention: 3             # 保留最近 3 份已提交全量备份
```

数据目录约定：

- `mysql_data` 默认为 `/data/mysql`（Binlog 与临时文件分别位于其下 `binlog/` 与 `tmp/` 子目录），不可放在 `/etc`、`/usr`、`/var`、`/tmp` 等系统保留路径下（唯一例外是兼容旧版原地管理的 `/var/lib/mysql`）；
- Debian/Ubuntu 节点会自动渲染 `/etc/apparmor.d/local/usr.sbin.mysqld` 放行自定义 `mysql_data` 与 `/etc/pki/ca.crt`；
- 若主机 `/var/lib/mysql` 下已存在初始化过的旧库而 `mysql_data` 配为其他路径，预检会主动拦截，避免在旧库旁误初始化空库。

> [!IMPORTANT] 旧参数 `mysql_backup_repo` 已废弃并会触发预检失败
> 请统一使用扁平参数 `mysql_backup_dir` 与 `mysql_backup_retention`；若清单残留 `mysql_backup_repo`，`mysql_check` 会直接报错退出。

备份契约（详见 [日常管理](/docs/mysql/admin#管理备份)）：

- 每日一次 XtraBackup **全量物理备份**，备份后立即执行 `--prepare`。第一次运行或本机找不到可复用的同源备份时，`mysql_backup` 还会尝试建立基线。
- 单机在本机备份；HA 由每个成员的定时器各自触发，但 **只有当前可写 PRIMARY 真正执行**，其余成员自动跳过；
- 目录为 `<mysql_backup_dir>/<mysql_cluster>/<UTC 时间戳>/`，`latest` 原子切换。`mysql_backup_retention` 默认在每台机器上按来源 UUID 保留最近 3 份已提交的全备。
- 每次成功备份后向 `/var/lib/node_exporter/textfile/mysql.prom` 写入最新成功时间戳与体积指标，供 `MySQLBackupStale` 告警巡检；
- 没有增量链、Binlog 归档与 PITR；单机场景的恢复点就是最近一次备份。

> [!WARNING] 备份位置跟随主库
> 主从切换后，备份写到新主库的本地磁盘。恢复前核对所有成员上的 `latest`、`source_uuid` 和准备状态，选择来自目标复制组且符合恢复时间要求的备份。异地副本需另行安排，例如定时用 rclone 或 rsync 同步。


--------

## 平台凭据

```yaml
mysql_root_password: MySQL.Root          # 本地 root（root@localhost，仅本机套接字）
mysql_monitor_password: MySQL.Monitor    # Exporter 监控身份
mysql_cluster_password: MySQL.Cluster    # AdminAPI / Router / 备份身份
```

凭据的生命周期约定：

- 密码不能包含换行，不能保留 `CHANGE_ME` 前缀，预检强制校验；
- `mysql_monitor_password` 写入 Go INI 格式的 `/etc/mysqld_exporter.cnf`（`"""..."""` 字面量会自动将 `$` 转义为 `$$`），因此 **禁止包含 `%(...)s` 形式的 INI 插值子串**（如 `%(host)s`）；
- **HA 集群的 `mysql_cluster_password` 不能通过普通重跑轮换**：它已写入集群 Metadata 与 Router 密钥环，隐式轮换会被预检拒绝（单机实例无此绑定，改清单重跑即生效）；
- **`mysql_root_password` 同样不能隐式重置**：现场 root 密码与声明不一致时任务会明确报错，避免误配置静默改密。

凭据材料落盘在 `/etc/mysql/pigsty/`（root 属主：目录 `0700`、文件 `0600`），同时节点会自动安装 `/etc/profile.d/mysql.sh` 交互式管理快捷方式：

```bash
my                                                            # 等价于 sudo mysql --defaults-extra-file=/etc/mysql/pigsty/root.cnf
mysh                                                          # HA 节点快捷 AdminAPI，默认打印 dba.getCluster().status()
mysql --defaults-extra-file=/etc/mysql/pigsty/cluster.cnf     # 经本机 Router 的集群会话（仅 HA 成员）
```

> [!TIP] 手工调用 `mysqlsh` 请始终加上 `--no-defaults`
> 软件包自带的客户端配置可能包含 MySQL Shell 不识别的选项，直接运行手工 `mysqlsh` 命令时请显式传入 `mysqlsh --no-defaults ...`（`mysh` 函数与内置维护脚本已自动附带）。


--------

## 完整示例

单机加三节点的完整参考（对应四节点沙箱）：

```yaml
all:
  children:
    infra:
      hosts:
        10.10.10.10: { infra_seq: 1 }

    my-meta:
      hosts:
        10.10.10.10: { mysql_seq: 1 }
      vars: { mysql_cluster: my-meta, node_cluster: my-meta }

    my-test:
      hosts:
        10.10.10.11: { mysql_seq: 1 }
        10.10.10.12: { mysql_seq: 2 }
        10.10.10.13: { mysql_seq: 3 }
      vars:
        mysql_cluster: my-test
        node_cluster: my-test
        mysql_databases:
          - { name: app }
        mysql_users:
          - { name: app, password: DBUser.App, priv: { 'app.*': 'ALL PRIVILEGES' } }
        mysql_parameters:
          max_connections: 500

  vars:
    version: v4.7.0
    admin_ip: 10.10.10.10
    region: china                        # 中国大陆使用 USTC/腾讯镜像
    repo_enabled: false
    node_repo_modules: node,infra,pgsql,mysql
    node_tune: oltp

    mysql_root_password: MySQL.Root
    mysql_monitor_password: MySQL.Monitor
    mysql_cluster_password: MySQL.Cluster
```

完整模板见 [`conf/demo/mysql.yml`](https://github.com/pgsty/pigsty/blob/main/conf/demo/mysql.yml)。注意 [`conf/fork/halo.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/halo.yml) 是 OpenHalo（PostgreSQL 内核的 MySQL 协议兼容方案）模板，与原生 MYSQL 模块无关。
