---
title: 监控系统
weight: 1900
description: Pigsty 监控系统架构概览，以及如何监控现存的 PostgreSQL 实例？
icon: fa-solid fa-binoculars
module: [PGSQL]
categories: [参考]
---


本文介绍了 Pigsty 的监控系统架构，包括监控指标，日志，与目标管理的方式。以及如何 [监控现有PG集群](#监控现有集群) 与远程 [RDS服务](#监控rds)。


----------------

## 监控概览

Pigsty 使用现代的可观测技术栈对 PostgreSQL 进行监控：

- 使用 Grafana 进行指标可视化和 PostgreSQL 数据源。
- 使用 VictoriaMetrics 来采集 PostgreSQL / Pgbouncer / Patroni / HAProxy / Node 的指标
- 使用 VictoriaLogs 来记录 PostgreSQL / Pgbouncer / Patroni / pgBackRest 以及主机组件的日志
- Pigsty 提供了开箱即用的 Grafana 仪表盘，展示与 PostgreSQL 有关的方方面面。

**监控指标**

Pigsty 采集的 PostgreSQL 数据库指标来自 [PG Exporter](https://exp.pgsty.com/zh/docs/) 及其采集器模板 [`roles/pg_monitor/templates/pg_exporter.yml`](https://github.com/pgsty/pigsty/blob/main/roles/pg_monitor/templates/pg_exporter.yml)。
它们会进一步由 VictoriaMetrics/vmalert 兼容的记录与告警规则加工处理：[`files/victoria/rules/pgsql.yml`](https://github.com/pgsty/pigsty/blob/main/files/victoria/rules/pgsql.yml)。

Pigsty 使用三个身份标签：`cls`、`ins`、`ip`，它们将附加到所有指标和日志上。此外，Pgbouncer 的监控指标，主机节点 NODE，与负载均衡器的监控指标也会被 Pigsty 所使用，并尽可能地使用相同的标签以便于关联分析。

```yaml
- { cls: pg-meta, ins: pg-meta-1, ip: 10.10.10.10 }
- { cls: pg-test, ins: pg-test-1, ip: 10.10.10.11 }
- { cls: pg-test, ins: pg-test-2, ip: 10.10.10.12 }
- { cls: pg-test, ins: pg-test-3, ip: 10.10.10.13 }
```

**日志**

与 PostgreSQL 有关的日志由 vector 负责收集，并发送至 infra 节点上的 VictoriaLogs 日志存储/查询服务。

- [`pg_log_dir`](/docs/pgsql/param#pg_log_dir)：postgres 日志目录，默认为 `/pg/log/postgres`
- [`pgbouncer_log_dir`](/docs/pgsql/param#pgbouncer_log_dir)：pgbouncer 日志目录，默认为 `/pg/log/pgbouncer`
- [`patroni_log_dir`](/docs/pgsql/param#patroni_log_dir)：patroni 日志目录，默认为 `/pg/log/patroni`
- [`pgbackrest_log_dir`](/docs/pgsql/param#pgbackrest_log_dir)：pgbackrest 日志目录，默认为 `/pg/log/pgbackrest`


**目标管理**

VictoriaMetrics 的监控目标在 `/infra/targets/pgsql/` 下的静态文件中定义，每个实例都有一个相应的文件。以 `pg-meta-1` 为例：

```yaml
# pg-meta-1 [primary] @ 10.10.10.10
- labels: { cls: pg-meta, ins: pg-meta-1, ip: 10.10.10.10 }
  targets:
    - 10.10.10.10:9630    # <--- pg_exporter 用于PostgreSQL指标
    - 10.10.10.10:9631    # <--- pgbouncer_exporter 用于 Pgbouncer 指标
    - 10.10.10.10:8008    # <--- patroni指标（未启用 API SSL 时）
    - 10.10.10.10:9854    # <--- pgbackrest_exporter 用于备份指标
```

当全局标志 [`patroni_ssl_enabled`](/docs/pgsql/param#patroni_ssl_enabled) 被设置时，Patroni 目标会单独写入 `/infra/targets/patroni/<ins>.yml`，因为此时使用 HTTPS 抓取端点。当您 [监控RDS](#监控rds) 实例时，监控目标会放在 `/infra/targets/pgrds/` 目录下，并以 **集群** 为单位进行管理。

当使用 `bin/pgsql-rm` 或 `pgsql-rm.yml` 移除集群时，相应监控目标会被移除。您也可以使用：

```bash
bin/pgmon-rm <cls|ins>    # 从所有 infra 节点中移除监控目标
```

远程 RDS 监控目标会被放置于 `/infra/targets/pgrds/<cls>.yml`，它们由 [`pgsql-monitor.yml`](/docs/pgsql/playbook#pgsql-monitoryml) 剧本或 `bin/pgmon-add` 脚本创建。




----------------

## 判断备库是否断流 {#streaming}

**PGSQL Instance** 的延迟卡片按实例角色显示读数。主库显示已连接下游中最大的回放延迟，没有下游时显示 `0`。备库只显示本地估算的回放延迟，即使它还向其他备库转发 WAL。

使用 PG Exporter v1.8.0 对应的 Pigsty 模板时，备库报告 `0` 表示正在流复制，且已回放完本地收到的 WAL。无法确认流复制时，`pg_lag` 返回 `NaN`，卡片在接收器状态更新后显示灰色的 `∅`。此时数据库仍可能接受查询，`pg_up` 也可能为 `1`。

在 **PGSQL Replication** 页面结合发送端和接收端判断故障。三条告警分别回答不同的问题。

| 告警 | 触发条件 |
|:---|:---|
| `PostgresReplicationBreak` | 发送端最近 5 分钟的采样中，处于 `streaming` 状态的下游数量发生变化。`changes_prometheus` 不把首次采样算作一次变化，断开和重连都可能触发。 |
| `PostgresReceiverDown` | 自管备库在线且配置了上游，连续一分钟没有处于 `streaming` 状态的 WAL 接收器。即使接收器记录消失，告警仍会持续。 |
| `PostgresReplicationLag` | 发送端观测到的回放延迟超过 1 MiB 或 1 秒，持续一分钟。 |

Pigsty 的 Patroni 模板通过 `/pg/conf/pgpass` 提供复制密码，因此保留 `pg_meta_info` 的 `primary_conninfo` 标签。备库提升后仍可能保留原来的连接设置，判断主备角色请看 `pg_in_recovery`。接收器告警只检查 `job="pgsql"` 且上游配置非空、非 `N/A` 的备库。仅从归档恢复且未配置上游的实例和远程 `pgrds` 目标不在检查范围内。

详见 [**指标说明**](/docs/pgsql/metric/#exporter-collectors) 和 [**升级步骤**](/docs/pgsql/admin/component/#upgrade-pg-exporter)。

----------------

## 按告警名排查 {#alert-reference}

[PGSQL 告警规则](https://github.com/pgsty/pigsty/blob/main/files/victoria/rules/pgsql.yml) 共有 17 条。下表的持续时间来自 `for`，表示条件需要连续成立多久。没有 `for` 的规则在求值命中时即可触发，实际通知时间还受 Alertmanager 分组与路由影响。

| 告警 | 级别 | 持续 | 触发条件与首查项 |
|:---|:---:|:---:|:---|
| `PatroniFailSafeActive` | CRIT | 即时 | 至少一个 Patroni 实例处于 failsafe 模式。核对 DCS 连通性和集群成员状态。 |
| `PostgresDown` | CRIT | 1 分钟 | `pg_up < 1`。核对本地 SQL 连接、监控账号和数据库进程。 |
| `PgbouncerDown` | CRIT | 1 分钟 | `pgbouncer_up < 1`。核对连接池进程和管理库连接。 |
| `PatroniDown` | CRIT | 1 分钟 | `patroni_up < 1`。检查 Patroni 服务和 REST 端点。 |
| `PgExporterDown` | WARN | 1 分钟 | `pg_exporter_agent_up < 1`。检查 PostgreSQL 采集端点和抓取目标。 |
| `PgbouncerExporterDown` | WARN | 1 分钟 | `pgbouncer_exporter_agent_up < 1`。检查连接池采集端点和抓取目标。 |
| `PostgresRestart` | INFO | 1 分钟 | `pg_uptime < 300` 秒。核对计划重启、切换记录和启动日志。 |
| `PostgresPartition` | CRIT | 1 分钟 | `pg:cls:partition != 1`。用 Patroni 核实主库数量。所有主库时序消失时，聚合结果可能为空，不能据此排除无主。 |
| `PostgresPressureHigh` | WARN | 1 分钟 | `ins:pressure1 > 0.70`。对照 CPU 使用率、数据库负载与连接池排队情况。 |
| `PostgresReplicationBreak` | WARN | 即时 | 发送端的流复制下游数在最近 5 分钟有变化。结合 [接收端状态](#streaming) 判断。 |
| `PostgresReceiverDown` | WARN | 1 分钟 | 在线的自管备库配置了上游，但没有处于流复制状态的 WAL 接收器。检查复制连接和备库日志。 |
| `PostgresReplicationLag` | WARN | 1 分钟 | 回放落后超过 1 MiB 或 1 秒。区分网络传输、落盘与回放瓶颈。 |
| `PostgresXidWarpAround` | CRIT | 1 分钟 | `pg:db:age > 0.80`。核对冻结进度、最老事务和阻塞清理的会话。 |
| `PgbouncerClientQueue` | CRIT | 1 分钟 | 同一库等待连接的客户端超过 1 个。检查池容量与长事务。 |
| `PgbouncerQuerySlow` | WARN | 3 分钟 | `pgbouncer:db:query_rt_1m > 0.016`。对照慢查询和锁等待。 |
| `PostgresConnUsageHigh` | WARN | 3 分钟 | 数据库连接使用率超过 70%。核对库级连接上限与实例连接上限。 |
| `PostgresIdleInXact` | INFO | 3 分钟 | 同一数据库空闲事务会话超过 1 个。核对事务年龄与应用归还连接的路径。 |
{.full-width .wide .expand}

告警名称保留规则文件中的拼写。先区分采集端点是否可达、数据库是否可连接以及复制是否正常，这三项由不同指标判断。

----------------

## 监控模式

Pigsty 提供三种监控模式，以适应不同的监控需求。

|     事项\等级     |          L1           |             L2             |         L3          |
|:-------------:|:---------------------:|:--------------------------:|:-------------------:|
|      名称       |    [基础部署](#监控rds)     |      [托管部署](#监控现有集群)       |      **标准部署**       |
|      英文       |        **RDS**        |        **MANAGED**         |      **FULL**       |
|      场景       |     只有连接串，例如 RDS      |        DB 已存在，节点可管理        |    实例由 Pigsty 创建    |
|   PGCAT 功能    |        ✅ 完整可用         |           ✅ 完整可用           |       ✅ 完整可用        |
|   PGSQL 功能    |       ✅ 限 PG 指标       |        ✅ 限 PG 与节点指标        |       ✅ 完整功能        |
|     连接池指标     |         ❌ 不可用         |           ⚠️ 选装            |        ✅ 预装项        |
|    负载均衡器指标    |         ❌ 不可用         |           ⚠️ 选装            |        ✅ 预装项        |
|   PGLOG 功能    |         ❌ 不可用         |           ⚠️ 选装            |        ✅ 预装项        |
|  PG Exporter  |    ⚠️ 部署于 Infra 节点    |        ✅ 部署于 DB 节点         |     ✅ 部署于 DB 节点     |
| Node Exporter |         ❌ 不部署         |        ✅ 部署于 DB 节点         |     ✅ 部署于 DB 节点     |
|   侵入 DB 节点    |         ✅ 无侵入         |       ⚠️ 安装 Exporter       |  ⚠️ 完全由 Pigsty 管理   |
|    监控现有实例     |         ✅ 可支持         |           ✅ 可支持            |  ❌ 仅用于 Pigsty 托管实例  |
|    监控用户与视图    |         人工创建          |            人工创建            |     Pigsty 自动创建     |
|    部署使用剧本     | `bin/pgmon-add <cls>` | 部分执行 `pgsql.yml`/`node.yml` |     `pgsql.yml`     |
|     所需权限      |   Infra 节点可达的 PGURL   |    DB 节点 ssh 与 sudo 权限     | DB 节点 ssh 与 sudo 权限 |
|     功能概述      |     PGCAT + PGRDS     |           大部分功能            |        完整功能         |
{.full-width .wide .expand}

由 Pigsty 完全管理的数据库会自动纳入监控，并拥有最好的监控支持，通常不需要任何配置。对于现有的 PostgreSQL 集群或者 RDS 服务，如果目标 DB 节点 **可以被 Pigsty 所管理**（ssh 可达，sudo 可用），那么您可以考虑 [托管部署](#监控现有集群)，实现与 Pigsty 基本类似的监控管理体验。如果您 **只能通过 PGURL**（数据库连接串）的方式访问目标数据库，例如远程的 RDS 服务，则可以考虑使用 [精简模式](#监控rds) 监控目标数据库。




----------------

## 监控现有集群

**如果目标 DB 节点可以被 Pigsty 所管理**（`ssh` 可达且 `sudo` 可用），那么您可以使用 [`pgsql.yml`](/docs/pgsql/playbook#pgsqlyml) 剧本中的 `pg_exporter` 任务，
使用与标准部署相同的方式，在目标节点上部署监控组件：PG Exporter。您也可以使用该剧本的 `pgbouncer`，`pgbouncer_exporter` 任务在已有实例节点上部署连接池及其监控。此外，您也可以使用 [**`node.yml`**](/docs/node/playbook#nodeyml) 中的 `node_exporter`， `haproxy`， `vector` 部署主机监控，负载均衡，日志收集组件。从而获得与原生 Pigsty 数据库实例完全一致的使用体验。

现有集群的定义方式与 Pigsty 所管理的集群定义方式完全相同，您只是选择性执行 `pgsql.yml` 剧本中的部分任务，而不是执行整个剧本。

```bash
./node.yml  -l <cls> -t node_repo,node_pkg           # 在主机节点上添加 INFRA节点的 YUM 源并安装软件包。
./node.yml  -l <cls> -t node_exporter,node_register  # 配置主机监控，并加入 VictoriaMetrics
./node.yml  -l <cls> -t vector                       # 配置主机日志采集，并发送至 VictoriaLogs
./pgsql.yml -l <cls> -t pg_exporter,pg_register      # 配置 PostgreSQL 监控，并注册至 Victoria/Grafana
```

因为目标数据库集群已存在，所以您需要手工在目标数据库集群上 [创建监控用户、模式与扩展](#监控对象配置)。




----------------

## 监控RDS

远程模板在 PostgreSQL 13 及以上版本也会采集 `primary_conninfo`。接入前请确认目标使用独立的密码文件，避免将复制密码写入指标标签。若监控用户看不到 WAL 接收器状态，备库的 `pg_lag` 也会返回 `NaN`。

如果您 **只能通过 PGURL**（数据库连接串）的方式访问目标数据库，那么可以参照这里的说明进行配置。在这种模式下，Pigsty 在 [**INFRA节点**](/docs/concept/arch/node#infra节点) 上部署对应的 PG Exporter，抓取远端数据库指标信息。如下图所示：

```text
------ infra ------
|                 |
| victoria-metrics|            v---- pg-foo-1 ----v
|       ^         |  metrics   |         ^        |
|   pg_exporter <-|------------|----  postgres    |
|   (port: 20001) |            | 10.10.10.10:5432 |
|       ^         |            ^------------------^
|       ^         |                      ^
|       ^         |            v---- pg-foo-2 ----v
|       ^         |  metrics   |         ^        |
|   pg_exporter <-|------------|----  postgres    |
|   (port: 20002) |            | 10.10.10.11:5433 |
-------------------            ^------------------^
```

在这种模式下，监控系统不会有主机，连接池，负载均衡器，高可用组件的相关指标，但数据库本身，以及数据目录（Catalog）中的实时状态信息仍然可用。Pigsty 提供了两个专用的监控面板，专注于 PostgreSQL 本身的监控指标： [PGRDS Cluster](https://demo.pigsty.cc/ui/d/pgrds-cluster) 与 [PGRDS Instance](https://demo.pigsty.cc/ui/d/pgrds-instance)，总览与数据库内监控则复用现有监控面板。因为 Pigsty 不能管理您的 RDS，所以用户需要在目标数据库上提前 [配置好监控对象](#监控对象配置)。



> [!NOTE] 监控外部 Postgres 实例时的局限性
> - PgBouncer 连接池指标不可用
> - Patroni 高可用组件指标不可用
> - 主机节点监控指标不可用，以及节点 HAProxy，Keepalived 指标亦不可用。
> - 日志收集与日志衍生指标不可用


下面我们使用沙箱环境作为示例：现在我们假设 `pg-meta` 集群是一个有待监控的 RDS 实例 `pg-foo-1`，而 `pg-test` 集群则是一个有待监控的 RDS 集群 `pg-bar`：

1. 在目标上创建监控模式、用户和权限。详情请参考 [监控对象配置](#监控对象配置)
2. 在配置清单中声明集群。例如，假设我们想要监控“远端”的 `pg-meta` & `pg-test` 集群：

    ```yaml
    infra:            # 代理、监控、警报等的infra集群..
      hosts: { 10.10.10.10: { infra_seq: 1 } }
      vars:           # 在组'infra'上为远程postgres RDS安装pg_exporter
        pg_exporters: # 在此列出所有远程实例，为k分配一个唯一的未使用的本地端口
          20001: { pg_cluster: pg-foo, pg_seq: 1, pg_host: 10.10.10.10 , pg_databases: [{ name: meta }] } # 注册 meta 数据库为 Grafana 数据源

          20002: { pg_cluster: pg-bar, pg_seq: 1, pg_host: 10.10.10.11 , pg_port: 5432 } # 几种不同的连接串拼接方法
          20003: { pg_cluster: pg-bar, pg_seq: 2, pg_host: 10.10.10.12 , pg_exporter_url: 'postgres://dbuser_monitor:DBUser.Monitor@10.10.10.12:5432/postgres?sslmode=disable'}
          20004: { pg_cluster: pg-bar, pg_seq: 3, pg_host: 10.10.10.13 , pg_monitor_username: dbuser_monitor, pg_monitor_password: DBUser.Monitor }
    ```

   其中， `pg_databases` 字段中所列出的数据库，将会被注册至 Grafana 中，成为一个 PostgreSQL 数据源，为 PGCAT 监控面板提供数据支持。如果您不想使用 PGCAT，将注册数据库到 Grafana 中，只需要将 `pg_databases` 设置为空数组或直接留空即可。

   ![pigsty-monitor.jpg](/img/pigsty/monitor.jpg)

3. 执行添加监控命令：`bin/pgmon-add <clsname>`

    ```bash
    bin/pgmon-add pg-foo  # 将 pg-foo 集群纳入监控
    bin/pgmon-add pg-bar  # 将 pg-bar 集群纳入监控
    ```

   该脚本调用 `pgsql-monitor.yml`，在 Infra 节点上以 `prometheus:prometheus` 系统用户部署独立的 `pg_exporter_<cls>-<seq>.service` 服务，连接环境变量保存在 `/etc/default/pg_exporter_<cls>-<seq>`（权限 `0600`），采集器配置位于 `/etc/pg_exporter/pg_exporter_<cls>-<seq>.yml`。

4. 要删除远程集群的监控目标，可以使用 `bin/pgmon-rm <clsname>`

    ```bash
    bin/pgmon-rm pg-foo  # 将 pg-foo 从 Pigsty 监控中移除
    bin/pgmon-rm pg-bar  # 将 pg-bar 从 Pigsty 监控中移除
    ```


您可以使用更多的参数来覆盖默认 `pg_exporter` 的选项，下面是一个使用 Pigsty 监控阿里云 RDS 与 PolarDB 的配置样例：

> [!DETAILS]- 示例：监控阿里云 RDS for PostgreSQL 与 PolarDB
> 详情请参考：[remote.yml](https://github.com/pgsty/pigsty/blob/main/conf/demo/remote.yml)
>
> ```yaml
> infra:            # 代理、监控、警报等的infra集群..
>   hosts: { 10.10.10.10: { infra_seq: 1 } }
>   vars:
>     pg_exporters:   # 在此列出所有待监控的远程 RDS PG 实例
>
>       20001:        # 分配一个唯一的未使用的本地端口，供本地监控 Agent 使用，这里是一个 PolarDB 的主库
>         pg_cluster: pg-polar                  # RDS 集群名 （身份参数，手工指定分配监控系统内名称）
>         pg_seq: 1                             # RDS 实例号 （身份参数，手工指定分配监控系统内名称）
>         pg_host: pc-2ze379wb1d4irc18x.polardbpg.rds.aliyuncs.com # RDS 主机地址
>         pg_port: 1921                         # RDS 端口（从控制台连接信息获取）
>         pg_exporter_auto_discovery: true      # 启用新数据库自动发现功能
>         pg_exporter_include_database: 'test'  # 仅监控这个列表中的数据库（多个数据库用逗号分隔）
>         pg_monitor_username: dbuser_monitor   # 监控用的用户名，覆盖全局配置
>         pg_monitor_password: DBUser_Monitor   # 监控用的密码，覆盖全局配置
>         pg_databases: [{ name: test }]        # 希望启用PGCAT的数据库列表，只要name字段即可，register_datasource设置为false则不注册。
>
>       20002:       # 这是一个 PolarDB  从库
>         pg_cluster: pg-polar                  # RDS 集群名 （身份参数，手工指定分配监控系统内名称）
>         pg_seq: 2                             # RDS 实例号 （身份参数，手工指定分配监控系统内名称）
>         pg_host: pe-2ze7tg620e317ufj4.polarpgmxs.rds.aliyuncs.com # RDS 主机地址
>         pg_port: 1521                         # RDS 端口（从控制台连接信息获取）
>         pg_exporter_auto_discovery: true      # 启用新数据库自动发现功能
>         pg_exporter_include_database: 'test,postgres'  # 仅监控这个列表中的数据库（多个数据库用逗号分隔）
>         pg_monitor_username: dbuser_monitor   # 监控用的用户名
>         pg_monitor_password: DBUser_Monitor   # 监控用的密码
>         pg_databases: [ { name: test } ]        # 希望启用PGCAT的数据库列表，只要name字段即可，register_datasource设置为false则不注册。
>
>       20004: # 这是一个基础版的单节点 RDS for PostgreSQL 实例
>         pg_cluster: pg-rds                    # RDS 集群名 （身份参数，手工指定分配监控系统内名称）
>         pg_seq: 1                             # RDS 实例号 （身份参数，手工指定分配监控系统内名称）
>         pg_host: pgm-2zern3d323fe9ewk.pg.rds.aliyuncs.com  # RDS 主机地址
>         pg_port: 5432                         # RDS 端口（从控制台连接信息获取）
>         pg_exporter_auto_discovery: true      # 启用新数据库自动发现功能
>         pg_exporter_include_database: 'rds'   # 仅监控这个列表中的数据库（多个数据库用逗号分隔）
>         pg_monitor_username: dbuser_monitor   # 监控用的用户名
>         pg_monitor_password: DBUser_Monitor   # 监控用的密码
>         pg_databases: [ { name: rds } ]       # 希望启用PGCAT的数据库列表，只要name字段即可，register_datasource设置为false则不注册。
>
>       20005: # 这是一个高可用版的 RDS for PostgreSQL 集群主库
>         pg_cluster: pg-rdsha                  # RDS 集群名 （身份参数，手工指定分配监控系统内名称）
>         pg_seq: 1                             # RDS 实例号 （身份参数，手工指定分配监控系统内名称）
>         pg_host: pgm-2ze3d35d27bq08wu.pg.rds.aliyuncs.com  # RDS 主机地址
>         pg_port: 5432                         # RDS 端口（从控制台连接信息获取）
>         pg_exporter_include_database: 'rds'   # 仅监控这个列表中的数据库（多个数据库用逗号分隔）
>         pg_databases: [ { name: rds }, {name : test} ]  # 将这两个数据库纳入 PGCAT 管理，注册为 Grafana 数据源
>
>       20006: # 这是一个高可用版的 RDS for PostgreSQL 集群只读实例（从库）
>         pg_cluster: pg-rdsha                  # RDS 集群名 （身份参数，手工指定分配监控系统内名称）
>         pg_seq: 2                             # RDS 实例号 （身份参数，手工指定分配监控系统内名称）
>         pg_host: pgr-2zexqxalk7d37edt.pg.rds.aliyuncs.com  # RDS 主机地址
>         pg_port: 5432                         # RDS 端口（从控制台连接信息获取）
>         pg_exporter_include_database: 'rds'   # 仅监控这个列表中的数据库（多个数据库用逗号分隔）
>         pg_databases: [ { name: rds }, {name : test} ]  # 将这两个数据库纳入 PGCAT 管理，注册为 Grafana 数据源
>
> ```



---------------------

## 监控对象配置

当您想要监控现有实例时，不论是 RDS，还是自建的 PostgreSQL 实例，您都需要在目标数据库上进行一些配置，以便 Pigsty 可以访问它们。

为了将外部现存 PostgreSQL 实例纳入监控，您需要有一个可用于访问该实例/集群的连接串。任何可达连接串（业务用户，超级用户）均可使用，但我们建议使用一个专用监控用户以避免权限泄漏。

- [ ] [监控用户](#监控用户)：默认使用的用户名为 `dbuser_monitor`， 该用户属于 `pg_monitor` 角色组，或确保具有相关视图访问权限。
- [ ] [监控认证](#监控认证)：默认使用密码访问，您需要确保 HBA 策略允许监控用户从管理机或 DB 节点本地访问数据库。
- [ ] [监控模式](#监控模式)：固定使用名称 `monitor`，用于安装额外的 **监控视图** 与扩展插件，非必选，但建议创建。
- [ ] [监控扩展](#监控扩展)：**强烈建议** 启用 PG 自带的监控扩展 `pg_stat_statements`。
- [ ] [监控视图](#监控视图)：监控视图是可选项，可以提供更多的监控指标支持。


### 监控用户

以 Pigsty 默认使用的监控用户 `dbuser_monitor` 为例，在目标数据库集群创建以下用户。

```sql
CREATE USER dbuser_monitor;                                       -- 创建监控用户
COMMENT ON ROLE dbuser_monitor IS 'system monitor user';          -- 监控用户备注
GRANT pg_monitor TO dbuser_monitor;                               -- 授予监控用户 pg_monitor 权限，否则一些指标将无法采集

ALTER USER dbuser_monitor PASSWORD 'DBUser.Monitor';              -- 按需修改监控用户密码（强烈建议修改！但请与Pigsty配置一致）
ALTER USER dbuser_monitor SET log_min_duration_statement = 1000;  -- 建议设置此参数，避免日志塞满监控慢查询
ALTER USER dbuser_monitor SET search_path = monitor,public;       -- 建议设置此参数，避免 pg_stat_statements 扩展无法生效
```

请注意，这里创建的监控用户与密码需要与 [`pg_monitor_username`](/docs/pgsql/param#pg_monitor_username) 与 [`pg_monitor_password`](/docs/pgsql/param#pg_monitor_password) 保持一致。


---------------------

使用 v4.7.0 的远程采集模板监控 **PostgreSQL 10–13** 时，请先连接 Exporter 的主连接数据库（通常为 `postgres`），把订阅目录的 OID 列读取权限授给实际监控角色。PostgreSQL 14 及以上默认提供该列权限。采集表和索引膨胀率还需要监控角色能在其搜索路径上找到并读取相应的 Pigsty 视图。

```sql
GRANT SELECT (oid) ON pg_catalog.pg_subscription TO dbuser_monitor;
```

**排除监控查询**

`pg_query` 按数据库和查询 ID 汇总调用次数，每个实例最多采集调用次数最高的 128 项。启用数据库自动发现后，同一条采集 SQL 可能在多个数据库中占用名额。
新集群的 [`pg_default_roles`](/docs/pgsql/param/#pg_default_roles) 默认关闭 `dbuser_monitor` 自身的语句跟踪。该用户仍可读取业务查询的统计信息。使用同一账号的 Grafana 查询也会被排除。

已有集群可由超级用户在主库执行一次以下命令，将 `dbuser_monitor` 换成实际的专用监控账号。若监控与业务共用账号，或云数据库不允许修改此参数，请跳过这一步。

```sql
ALTER ROLE dbuser_monitor SET pg_stat_statements.track = 'none';
```

让各实例上的采集器和使用该账号的其他客户端重新连接。在新的监控连接中执行 `SHOW pg_stat_statements.track`，应返回 `none`。已有统计仍可能暂时出现在前 128 项中，无需重置全局统计。

### 监控认证

配置数据库 `pg_hba.conf` 文件，添加以下规则以允许监控用户从本地，以及管理机使用密码访问所有数据库。

```ini
# allow local role monitor with password
local   all  dbuser_monitor                    md5
host    all  dbuser_monitor  127.0.0.1/32      md5
host    all  dbuser_monitor  <管理机器IP地址>/32 md5
```

如果您的 RDS 不支持定义 HBA，那么把安装 Pigsty 机器的内网 IP 地址开白即可。

---------------------

### 监控模式

监控模式 **可选项**，即使没有，Pigsty 监控系统的主体也可以正常工作，但我们强烈建议设置此模式。

```sql
CREATE SCHEMA IF NOT EXISTS monitor;               -- 创建监控专用模式
GRANT USAGE ON SCHEMA monitor TO dbuser_monitor;   -- 允许监控用户使用
```

---------------------

### 监控扩展

要采集查询性能统计，请在采集器的主连接数据库（通常是 `postgres`）中启用 `pg_stat_statements`。

注意：该扩展必须列入数据库参数 `shared_preload_libraries` 中方可生效，而修改该参数需要重启数据库。

```sql
CREATE EXTENSION IF NOT EXISTS "pg_stat_statements" WITH SCHEMA "monitor";
```

如果扩展已安装在其他模式中，请将该模式的 `USAGE` 权限授予监控用户，并将其加入该用户的 `search_path`，以便采集器调用 `pg_stat_statements(false)`。如果 RDS 不允许创建 `monitor` 模式，可使用 `public`。

```sql
CREATE EXTENSION IF NOT EXISTS "pg_stat_statements" WITH SCHEMA public;
GRANT USAGE ON SCHEMA public TO dbuser_monitor;
ALTER ROLE dbuser_monitor SET search_path = monitor, public;
```


---------------------

### 监控视图

监控视图提供了若干常用的预处理结果，并对某些需要高权限的监控指标进行权限封装（例如共享内存分配），便于查询与使用。强烈建议在所有需要监控的数据库中创建

> [!DETAILS]- 监控模式与监控视图定义
> > 下列 SQL 便于理解监控对象；当前 Pigsty 实际渲染的完整定义以 [`roles/pgsql/templates/pg-init-template.sql`](https://github.com/pgsty/pigsty/blob/main/roles/pgsql/templates/pg-init-template.sql) 为准，当前模板还包含对安全搜索路径与权限边界的额外加固。
>
> ```sql
> ----------------------------------------------------------------------
> -- Table bloat estimate : monitor.pg_table_bloat
> ----------------------------------------------------------------------
> DROP VIEW IF EXISTS monitor.pg_table_bloat CASCADE;
> CREATE OR REPLACE VIEW monitor.pg_table_bloat AS
> SELECT CURRENT_CATALOG AS datname, nspname, relname , tblid , bs * tblpages AS size,
>        CASE WHEN tblpages - est_tblpages_ff > 0 THEN (tblpages - est_tblpages_ff)/tblpages::FLOAT ELSE 0 END AS ratio
> FROM (
>          SELECT ceil( reltuples / ( (bs-page_hdr)*fillfactor/(tpl_size*100) ) ) + ceil( toasttuples / 4 ) AS est_tblpages_ff,
>                 tblpages, fillfactor, bs, tblid, nspname, relname, is_na
>          FROM (
>                   SELECT
>                       ( 4 + tpl_hdr_size + tpl_data_size + (2 * ma)
>                           - CASE WHEN tpl_hdr_size % ma = 0 THEN ma ELSE tpl_hdr_size % ma END
>                           - CASE WHEN ceil(tpl_data_size)::INT % ma = 0 THEN ma ELSE ceil(tpl_data_size)::INT % ma END
>                           ) AS tpl_size, (heappages + toastpages) AS tblpages, heappages,
>                       toastpages, reltuples, toasttuples, bs, page_hdr, tblid, nspname, relname, fillfactor, is_na
>                   FROM (
>                            SELECT
>                                tbl.oid AS tblid, ns.nspname , tbl.relname, tbl.reltuples,
>                                tbl.relpages AS heappages, coalesce(toast.relpages, 0) AS toastpages,
>                                coalesce(toast.reltuples, 0) AS toasttuples,
>                                coalesce(substring(array_to_string(tbl.reloptions, ' ') FROM 'fillfactor=([0-9]+)')::smallint, 100) AS fillfactor,
>                                current_setting('block_size')::numeric AS bs,
>                                CASE WHEN version()~'mingw32' OR version()~'64-bit|x86_64|ppc64|ia64|amd64' THEN 8 ELSE 4 END AS ma,
>                                24 AS page_hdr,
>                                23 + CASE WHEN MAX(coalesce(s.null_frac,0)) > 0 THEN ( 7 + count(s.attname) ) / 8 ELSE 0::int END
>                                    + CASE WHEN bool_or(att.attname = 'oid' and att.attnum < 0) THEN 4 ELSE 0 END AS tpl_hdr_size,
>                                sum( (1-coalesce(s.null_frac, 0)) * coalesce(s.avg_width, 0) ) AS tpl_data_size,
>                                bool_or(att.atttypid = 'pg_catalog.name'::regtype)
>                                    OR sum(CASE WHEN att.attnum > 0 THEN 1 ELSE 0 END) <> count(s.attname) AS is_na
>                            FROM pg_attribute AS att
>                                     JOIN pg_class AS tbl ON att.attrelid = tbl.oid
>                                     JOIN pg_namespace AS ns ON ns.oid = tbl.relnamespace
>                                     LEFT JOIN pg_stats AS s ON s.schemaname=ns.nspname AND s.tablename = tbl.relname AND s.inherited=false AND s.attname=att.attname
>                                     LEFT JOIN pg_class AS toast ON tbl.reltoastrelid = toast.oid
>                            WHERE NOT att.attisdropped AND tbl.relkind = 'r' AND nspname NOT IN ('pg_catalog','information_schema')
>                            GROUP BY 1,2,3,4,5,6,7,8,9,10
>                        ) AS s
>               ) AS s2
>      ) AS s3
> WHERE NOT is_na;
> COMMENT ON VIEW monitor.pg_table_bloat IS 'postgres table bloat estimate';
>
> GRANT SELECT ON monitor.pg_table_bloat TO pg_monitor;
>
> ----------------------------------------------------------------------
> -- Index bloat estimate : monitor.pg_index_bloat
> ----------------------------------------------------------------------
> DROP VIEW IF EXISTS monitor.pg_index_bloat CASCADE;
> CREATE OR REPLACE VIEW monitor.pg_index_bloat AS
> SELECT CURRENT_CATALOG AS datname, nspname, idxname AS relname, tblid, idxid, relpages::BIGINT * bs AS size,
>        COALESCE((relpages - ( reltuples * (6 + ma - (CASE WHEN index_tuple_hdr % ma = 0 THEN ma ELSE index_tuple_hdr % ma END)
>                                                + nulldatawidth + ma - (CASE WHEN nulldatawidth % ma = 0 THEN ma ELSE nulldatawidth % ma END))
>                                   / (bs - pagehdr)::FLOAT  + 1 )), 0) / relpages::FLOAT AS ratio
> FROM (
>          SELECT nspname,idxname,indrelid AS tblid,indexrelid AS idxid,
>                 reltuples,relpages,
>                 current_setting('block_size')::INTEGER                                                               AS bs,
>                 (CASE WHEN version() ~ 'mingw32' OR version() ~ '64-bit|x86_64|ppc64|ia64|amd64' THEN 8 ELSE 4 END)  AS ma,
>                 24                                                                                                   AS pagehdr,
>                 (CASE WHEN max(COALESCE(pg_stats.null_frac, 0)) = 0 THEN 2 ELSE 6 END)                               AS index_tuple_hdr,
>                 sum((1.0 - COALESCE(pg_stats.null_frac, 0.0)) *
>                     COALESCE(pg_stats.avg_width, 1024))::INTEGER                                                     AS nulldatawidth
>          FROM pg_attribute
>                   JOIN (
>              SELECT pg_namespace.nspname,
>                     ic.relname                                                   AS idxname,
>                     ic.reltuples,
>                     ic.relpages,
>                     pg_index.indrelid,
>                     pg_index.indexrelid,
>                     tc.relname                                                   AS tablename,
>                     regexp_split_to_table(pg_index.indkey::TEXT, ' ') :: INTEGER AS attnum,
>                     pg_index.indexrelid                                          AS index_oid
>              FROM pg_index
>                       JOIN pg_class ic ON pg_index.indexrelid = ic.oid
>                       JOIN pg_class tc ON pg_index.indrelid = tc.oid
>                       JOIN pg_namespace ON pg_namespace.oid = ic.relnamespace
>                       JOIN pg_am ON ic.relam = pg_am.oid
>              WHERE pg_am.amname = 'btree' AND ic.relpages > 0 AND nspname NOT IN ('pg_catalog', 'information_schema')
>          ) ind_atts ON pg_attribute.attrelid = ind_atts.indexrelid AND pg_attribute.attnum = ind_atts.attnum
>                   JOIN pg_stats ON pg_stats.schemaname = ind_atts.nspname
>              AND ((pg_stats.tablename = ind_atts.tablename AND pg_stats.attname = pg_get_indexdef(pg_attribute.attrelid, pg_attribute.attnum, TRUE))
>                  OR (pg_stats.tablename = ind_atts.idxname AND pg_stats.attname = pg_attribute.attname))
>          WHERE pg_attribute.attnum > 0
>          GROUP BY 1, 2, 3, 4, 5, 6
>      ) est;
> COMMENT ON VIEW monitor.pg_index_bloat IS 'postgres index bloat estimate (btree-only)';
>
> GRANT SELECT ON monitor.pg_index_bloat TO pg_monitor;
>
> ----------------------------------------------------------------------
> -- Relation Bloat : monitor.pg_bloat
> ----------------------------------------------------------------------
> DROP VIEW IF EXISTS monitor.pg_bloat CASCADE;
> CREATE OR REPLACE VIEW monitor.pg_bloat AS
> SELECT coalesce(ib.datname, tb.datname)                                                   AS datname,
>        coalesce(ib.nspname, tb.nspname)                                                   AS nspname,
>        coalesce(ib.tblid, tb.tblid)                                                       AS tblid,
>        coalesce(tb.nspname || '.' || tb.relname, ib.nspname || '.' || ib.tblid::RegClass) AS tblname,
>        tb.size                                                                            AS tbl_size,
>        CASE WHEN tb.ratio < 0 THEN 0 ELSE round(tb.ratio::NUMERIC, 6) END                 AS tbl_ratio,
>        (tb.size * (CASE WHEN tb.ratio < 0 THEN 0 ELSE tb.ratio::NUMERIC END)) ::BIGINT    AS tbl_wasted,
>        ib.idxid,
>        ib.nspname || '.' || ib.relname                                                    AS idxname,
>        ib.size                                                                            AS idx_size,
>        CASE WHEN ib.ratio < 0 THEN 0 ELSE round(ib.ratio::NUMERIC, 5) END                 AS idx_ratio,
>        (ib.size * (CASE WHEN ib.ratio < 0 THEN 0 ELSE ib.ratio::NUMERIC END)) ::BIGINT    AS idx_wasted
> FROM monitor.pg_index_bloat ib
>          FULL OUTER JOIN monitor.pg_table_bloat tb ON ib.tblid = tb.tblid;
>
> COMMENT ON VIEW monitor.pg_bloat IS 'postgres relation bloat detail';
> GRANT SELECT ON monitor.pg_bloat TO pg_monitor;
>
> ----------------------------------------------------------------------
> -- monitor.pg_index_bloat_human
> ----------------------------------------------------------------------
> DROP VIEW IF EXISTS monitor.pg_index_bloat_human CASCADE;
> CREATE OR REPLACE VIEW monitor.pg_index_bloat_human AS
> SELECT idxname                            AS name,
>        tblname,
>        idx_wasted                         AS wasted,
>        pg_size_pretty(idx_size)           AS idx_size,
>        round(100 * idx_ratio::NUMERIC, 2) AS idx_ratio,
>        pg_size_pretty(idx_wasted)         AS idx_wasted,
>        pg_size_pretty(tbl_size)           AS tbl_size,
>        round(100 * tbl_ratio::NUMERIC, 2) AS tbl_ratio,
>        pg_size_pretty(tbl_wasted)         AS tbl_wasted
> FROM monitor.pg_bloat
> WHERE idxname IS NOT NULL;
> COMMENT ON VIEW monitor.pg_index_bloat_human IS 'postgres index bloat info in human-readable format';
> GRANT SELECT ON monitor.pg_index_bloat_human TO pg_monitor;
>
>
> ----------------------------------------------------------------------
> -- monitor.pg_table_bloat_human
> ----------------------------------------------------------------------
> DROP VIEW IF EXISTS monitor.pg_table_bloat_human CASCADE;
> CREATE OR REPLACE VIEW monitor.pg_table_bloat_human AS
> SELECT tblname                                          AS name,
>        idx_wasted + tbl_wasted                          AS wasted,
>        pg_size_pretty(idx_wasted + tbl_wasted)          AS all_wasted,
>        pg_size_pretty(tbl_wasted)                       AS tbl_wasted,
>        pg_size_pretty(tbl_size)                         AS tbl_size,
>        tbl_ratio,
>        pg_size_pretty(idx_wasted)                       AS idx_wasted,
>        pg_size_pretty(idx_size)                         AS idx_size,
>        round(idx_wasted::NUMERIC * 100.0 / idx_size, 2) AS idx_ratio
> FROM (SELECT datname,
>              nspname,
>              tblname,
>              coalesce(max(tbl_wasted), 0)                         AS tbl_wasted,
>              coalesce(max(tbl_size), 1)                           AS tbl_size,
>              round(100 * coalesce(max(tbl_ratio), 0)::NUMERIC, 2) AS tbl_ratio,
>              coalesce(sum(idx_wasted), 0)                         AS idx_wasted,
>              coalesce(sum(idx_size), 1)                           AS idx_size
>       FROM monitor.pg_bloat
>       WHERE tblname IS NOT NULL
>       GROUP BY 1, 2, 3
>      ) d;
> COMMENT ON VIEW monitor.pg_table_bloat_human IS 'postgres table bloat info in human-readable format';
> GRANT SELECT ON monitor.pg_table_bloat_human TO pg_monitor;
>
>
> ----------------------------------------------------------------------
> -- Activity Overview: monitor.pg_session
> ----------------------------------------------------------------------
> DROP VIEW IF EXISTS monitor.pg_session CASCADE;
> CREATE OR REPLACE VIEW monitor.pg_session AS
> SELECT coalesce(datname, 'all') AS datname, numbackends, active, idle, ixact, max_duration, max_tx_duration, max_conn_duration
> FROM (
>          SELECT datname,
>                 count(*)                                         AS numbackends,
>                 count(*) FILTER ( WHERE state = 'active' )       AS active,
>                 count(*) FILTER ( WHERE state = 'idle' )         AS idle,
>                 count(*) FILTER ( WHERE state = 'idle in transaction'
>                     OR state = 'idle in transaction (aborted)' ) AS ixact,
>                 max(extract(epoch from now() - state_change))
>                 FILTER ( WHERE state = 'active' )                AS max_duration,
>                 max(extract(epoch from now() - xact_start))      AS max_tx_duration,
>                 max(extract(epoch from now() - backend_start))   AS max_conn_duration
>          FROM pg_stat_activity
>          WHERE backend_type = 'client backend'
>            AND pid <> pg_backend_pid()
>          GROUP BY ROLLUP (1)
>          ORDER BY 1 NULLS FIRST
>      ) t;
> COMMENT ON VIEW monitor.pg_session IS 'postgres activity group by session';
> GRANT SELECT ON monitor.pg_session TO pg_monitor;
>
>
> ----------------------------------------------------------------------
> -- Sequential Scan: monitor.pg_seq_scan
> ----------------------------------------------------------------------
> DROP VIEW IF EXISTS monitor.pg_seq_scan CASCADE;
> CREATE OR REPLACE VIEW monitor.pg_seq_scan AS
> SELECT schemaname                                                        AS nspname,
>        relname,
>        seq_scan,
>        seq_tup_read,
>        seq_tup_read / seq_scan                                           AS seq_tup_avg,
>        idx_scan,
>        n_live_tup + n_dead_tup                                           AS tuples,
>        round(n_live_tup * 100.0::NUMERIC / (n_live_tup + n_dead_tup), 2) AS live_ratio
> FROM pg_stat_user_tables
> WHERE seq_scan > 0
>   and (n_live_tup + n_dead_tup) > 0
> ORDER BY seq_scan DESC;
> COMMENT ON VIEW monitor.pg_seq_scan IS 'table that have seq scan';
> GRANT SELECT ON monitor.pg_seq_scan TO pg_monitor;
> ```


> [!DETAILS]- 查看共享内存分配的函数（PG13 以上可用）
> ```sql
> DROP FUNCTION IF EXISTS monitor.pg_shmem() CASCADE;
> CREATE OR REPLACE FUNCTION monitor.pg_shmem() RETURNS SETOF
>     pg_shmem_allocations SET search_path = '' AS $$ SELECT * FROM pg_shmem_allocations;$$ LANGUAGE SQL SECURITY DEFINER;
> COMMENT ON FUNCTION monitor.pg_shmem() IS 'security wrapper for system view pg_shmem';
> REVOKE ALL ON FUNCTION monitor.pg_shmem() FROM PUBLIC;
> REVOKE ALL ON FUNCTION monitor.pg_shmem() FROM dbrole_readonly;
> REVOKE ALL ON FUNCTION monitor.pg_shmem() FROM dbrole_offline;
> GRANT EXECUTE ON FUNCTION monitor.pg_shmem() TO pg_monitor;
> ```
