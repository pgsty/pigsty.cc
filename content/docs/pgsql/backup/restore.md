---
title: 恢复操作
weight: 1705
description: 执行时间点恢复：pgsql-pitr.yml 剧本、pig pitr 命令与 pig pb restore 原语，恢复目标、分步执行与完整参数参考。
icon: fa-solid fa-rotate-left
categories: [任务]
---

Pigsty 提供三个层次的恢复入口，共用 [**同一套参数语义**](/docs/pgsql/backup/mechanism/#参数如何映射)，按场景选用：

| 入口                                           | 适用场景            | 特点                                |
|:---------------------------------------------|:----------------|:----------------------------------|
| [**`pgsql-pitr.yml`**](#快速上手) 剧本             | 生产集群恢复          | 编排整个集群：HA 暂停、多节点、etcd 清理、恢复控制信息输出 |
| [**`pig pitr`**](#单实例pig-pitr) 命令            | 单节点集群 / 节点本机操作  | 无需管理节点，在数据库节点上直接编排执行              |
| [**`pig pb restore`**](#原语pig-pb-restore) 原语 | 非 Patroni 托管的实例 | pgbackrest restore 的直接封装，最精细的控制   |
{.full-width}

手把手的沙箱演练教程请参阅 [**手工恢复**](/docs/pgsql/tutorial/pitr)；
用恢复克隆出新集群（不影响生产的推荐姿势）请参阅 [**克隆数据库集群**](/docs/pgsql/backup/cluster/)。

> [!CAUTION] PITR 会覆盖目标集群
> `pgsql-pitr.yml` 会暂停 HA、停止 Patroni/PostgreSQL、以 `pgbackrest --delta restore` 还原目标数据目录，
> 随后删除目标集群的 etcd 前缀并重建 HA；它打印计划后直接执行。
> 执行任何实质恢复前，必须先用 `pig pg list <目标集群>` 核对当前拓扑、用 `pig pb info` 核对近期备份与恢复窗口，
> 由操作者复述并确认精确的目标集群与恢复点。生产恢复仍应安排维护窗口并保留独立、已验证的备份。


--------

## 快速上手

`pgsql-pitr.yml` 在交还 Patroni 之前核验显式恢复目标。目标不可达时，集群保持在维护状态。要在开放写流量前自行核对业务数据，可按 [**分步执行**](#分步执行) 在目标处暂停。

要将 `pg-meta` 集群回滚到之前的时间点，声明 [**`pg_pitr`**](#pitr-参数定义) 参数并运行剧本：

```yaml
pg-meta:
  hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }
  vars:
    pg_cluster: pg-meta
    pg_pitr: { time: '2025-07-13 10:00:00+00', action: promote }   # 一步执行：到达目标后显式提升
```

```bash
pig pg list pg-meta
pig pb info
./pgsql-pitr.yml -l pg-meta
```

参数也可以通过命令行临时传入，两种方式等价：

```bash
./pgsql-pitr.yml -l pg-meta -e '{"pg_pitr": { "time": "2025-07-13 10:00:00+00", "action": "promote" }}'
```

> [!NOTE] 命令行传参请使用合法 JSON
> 用 `-e` 在命令行传入内联 JSON 时，键与字符串值都要加双引号，例如 `{"pg_pitr": {"time": "...", "archive": true}}`。
> 布尔值不加引号，字符串必须加 —— 引号缺失会导致参数解析失败或静默取错值。

剧本暂停 HA，停止所有成员，在清单指定的主库上按校验和还原文件并回放 WAL。显式目标不可达时，剧本报错，集群保持在维护状态。要在接管前查询数据，请按 [分步执行](#分步执行) 选择 `action: pause`。


--------

## 恢复目标

`pg_pitr` 支持 [**六类恢复目标**](/docs/concept/pitr/mechanism/#目标恢复到哪一刻)，其中四类目标值互斥，只能指定一个：

```yaml {tab="default/latest"}
pg_pitr: { }  # 回放到连续可读的 WAL 末尾
```

```yaml {tab="time"}
pg_pitr: { time: "2025-07-13 10:00:00+00" }
```

```yaml {tab="lsn"}
pg_pitr: { lsn: "0/4001C80" }
```

```yaml {tab="xid"}
pg_pitr: { xid: "250000" }
```

```yaml {tab="name"}
pg_pitr: { name: "some_restore_point" }
```

```yaml {tab="immediate"}
pg_pitr: { type: "immediate" }
```

省略目标时，PostgreSQL 顺序回放连续可读的 WAL。达到一致点后，即使仓库还有更晚的 WAL，缺段也可能让恢复正常结束。必须恢复到某个业务位置时，使用已知的 LSN 或命名恢复点。`immediate` 在所选备份首次达到一致状态时停止。

### 按时间恢复

最常用的目标。时间应为合法的 PostgreSQL [`TIMESTAMP`](https://www.postgresql.org/docs/current/datatype-datetime.html#DATATYPE-DATETIME-INPUT-TIME-STAMPS) 格式，建议带时区：`YYYY-MM-DD HH:MM:SS+TZ`：

```bash
./pgsql-pitr.yml -l pg-meta -e '{"pg_pitr": { "time": "2025-07-13 10:00:00+00", "action": "promote" }}'
```

### 按名称恢复

在高危变更前用 [`pg_create_restore_point`](https://www.postgresql.org/docs/current/functions-admin.html#id-1.5.8.34.5.5.2.2.1.1.1.1) 打点，恢复时便有了无歧义的目标：

```sql
SELECT pg_create_restore_point('before_migration');
```

```bash
./pgsql-pitr.yml -l pg-meta -e '{"pg_pitr": { "name": "before_migration", "action": "promote" }}'
```

### 按事务 ID 恢复

`xid` 必须是 `1` 到 `4294967295` 之间的十进制整数。建议使用带引号的数字字符串，例如 `"250000"`，不要加前导零、符号或小数点。

如果误删数据的事务号已知（从监控仪表盘或 CSVLOG 的 `TXID` 字段获取），
设置 `exclusive` 可停在该事务的提交记录之前：

```bash
./pgsql-pitr.yml -l pg-meta -e '{"pg_pitr": { "xid": "250000", "exclusive": true, "action": "promote" }}'
```

### 按 LSN 恢复

[LSN](https://www.postgresql.org/docs/current/datatype-pg-lsn.html)（日志序列号）标识 WAL 流中的精确位置，
可从 Pigsty 仪表盘的 PG LSN 面板获取。`lsn` 必须由两段各 1 至 8 位的十六进制数字组成，中间用 `/` 分隔，大小写均可。请勿附加空格或其他字符。需要时可以用 `timeline` 指定目标时间线（默认 `latest`）。

```bash
./pgsql-pitr.yml -l pg-meta -e '{"pg_pitr": { "lsn": "0/4001C80", "timeline": "1", "action": "promote" }}'
```

> [!NOTE] 包含与排除
> 恢复目标默认是"包含"（inclusive）的：目标点上的事务会被重放。
> 例如 `xid: "250000", exclusive: true` 会排除该事务的提交。其他事务是否保留取决于提交记录在 WAL 中的位置。
> 仅适用于 `time`、`xid`、`lsn` 目标，对应 PostgreSQL 的 [`recovery_target_inclusive`](https://www.postgresql.org/docs/current/runtime-config-wal.html#RECOVERY-TARGET-INCLUSIVE)。


--------

## 恢复来源

默认从本集群自己的备份恢复，三个字段可以改变恢复来源：

- `cluster`：源 stanza —— 使用共享仓库中 **其他集群** 的备份恢复（[**克隆集群**](/docs/pgsql/backup/cluster/) 的基础）
- `repo`：临时指定备份仓库定义（格式同 [**`pgbackrest_repo`**](/docs/pgsql/param#pgbackrest_repo) 的仓库条目），例如从旧仓库或异地仓库恢复
- `set` 指定起始备份标签。`time` 和 `lsn` 可让 pgBackRest 选取合适的备份。使用 `name`、`xid` 或恢复旧分支时，从 `pgbackrest info` 选择目标点之前已完成且位于其历史上的备份，必要时指定 `timeline`。

```bash
./pgsql-pitr.yml -l pg-meta2 -e '{"pg_pitr": { "cluster": "pg-meta", "archive": false }}'           # 用 pg-meta 的备份恢复 pg-meta2
./pgsql-pitr.yml -l pg-meta2 -e '{"pg_pitr": { "cluster": "pg-meta", "time": "2025-07-14 08:00:00+00", "archive": false, "action": "promote" }}' # 并指定时间点
```


--------

## 分步执行

在管理节点将目标保存为 `pitr.yml`。三个阶段复用同一份文件，`-l` 选中目标集群的所有成员。

```yaml
pg_pitr:
  time: "2025-07-13 10:00:00+00"
  action: pause
  replica: preserve
```

```bash
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml --list-hosts
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml --check
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml -t down
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml -t pitr
```

`down` 停止各成员的 Patroni 和 PostgreSQL。`pitr` 在主库上启动 pgBackRest 还原，读取实际选中的备份标签，确定时间线，再让需要并行还原的从库使用同一份备份。

如果主库还原命令在读取标签前就以非零状态退出，剧本会报告退出码和日志中的 `ERROR:` 或 `PITR:` 信息。若无法确定唯一的备份标签，剧本也会中止。此时请先排查源仓库、备份集和目标参数，修正后重新执行 `pitr`，不要直接执行 `up`。

显式目标默认暂停，在主库以 `postgres` 用户检查本次日志、回放状态及目标前后的业务记录。

```bash
tail -n 30 /pg/tmp/recovery.log
psql -X -h /pg/tmp -p 5432 -d postgres -c \
  'SELECT pg_is_in_recovery(), pg_get_wal_replay_pause_state(), pg_last_wal_replay_lsn()'
```

`action: shutdown` 在目标处停机，此时查看本次日志中的目标和停机记录。若目标有误，更新计划后重跑 `pitr`。确认目标正确后，保持主库当前状态，回到管理节点执行接管。`up` 会结束恢复，无需手工调用 `pg_wal_replay_resume()` 或执行提升。

```bash
./pgsql-pitr.yml -i pigsty.yml -l pg-meta -e @pitr.yml -t up
```

`up` 在验证过的目标处结束恢复，按需提升主库，清理目标集群的旧 etcd 元数据，然后启动 Patroni。剧本先等待 Patroni 的 `/primary` 返回 200，再通过本机 SQL 连接确认 PostgreSQL 已退出恢复且 `transaction_read_only` 为 `off`。主库的恢复目录与端口须与 Patroni 配置一致。

从库策略可按成员配置。

| `replica` | `pitr` 阶段 | `up` 阶段 |
|:---|:---|:---|
| `preserve`（默认） | 保留原数据 | 有兼容备份链时，按校验和从新时间线的备份还原 |
| `delta` | 原地恢复并保留归档时，与主库并行还原同一源备份。有显式目标时回放到目标后停机 | 与 `preserve` 使用同一份新时间线备份 |
| `basebackup` | 保留原数据 | 从新主库执行流式基备 |
{.full-width}

有兼容备份链时，新主库为所有走备份还原的从库做 **一次** 增量备份。各从库并行还原，剧本验证新时间线上的流复制和回放位置。在同一次恢复中重试 `up`，剧本会复用已发布的备份，跳过已完成的从库克隆。

关闭归档或目标仓库没有兼容备份链时，从库改用流式基备。若仓库不可达，或者本次恢复已发布的备份丢失，剧本会报错。先检查目标仓库的访问权限、保留策略和备份标签。用其他主库目录或端口进行探索性恢复时，`pitr` 阶段保留从库原数据。


### 混用从库策略

以 `ha/full` 的 `pg-test` 为例，主库和两台从库必须使用相同的备份来源和目标。将以下内容保存为 `pitr-hosts.yml`，替换地址、备份标签和恢复点名。`10.10.10.12` 在 `pitr` 阶段预还原，`10.10.10.13` 保留原数据直到 `up` 执行流式基备。

```yaml
all:
  hosts:
    10.10.10.11:
      pg_pitr: &plan { set: "20261210-145322F", name: drill_after_200, action: pause }
    10.10.10.12:
      pg_pitr: { <<: *plan, replica: delta }
    10.10.10.13:
      pg_pitr: { <<: *plan, replica: basebackup }
```

把它作为第二份清单加载。`-e @pitr.yml` 中统一的 `pg_pitr` 会覆盖主机级设置，因此以下命令不带该选项。确认只选中这三个成员，再按上面的分步流程执行，每个阶段都保留两个 `-i` 和相同的 `-l`。

```bash
./pgsql-pitr.yml -i pigsty.yml -i pitr-hosts.yml -l pg-test --list-hosts --list-tasks
./pgsql-pitr.yml -i pigsty.yml -i pitr-hosts.yml -l pg-test --check
```


--------

## PITR 参数定义

以下示例选择时间目标。`name`、`xid`、`lsn` 和 `time` 互斥。

```yaml
pg_pitr:
  cluster: pg-meta                 # 源 stanza，默认取目标的 pg_cluster
  time: "2025-07-13 10:00:00+00"   # 也可选择 name、xid、lsn 之一，或单独使用 type: immediate
  set: latest                      # 起始备份标签，time 和 lsn 可由 pgBackRest 选取
  timeline: latest                 # 目标时间线，可指定时间线编号
  exclusive: false                 # 仅对 time、xid、lsn 有效
  action: pause                    # 显式目标可选 pause、promote 或 shutdown
  replica: preserve                # preserve、delta 或 basebackup
  repo_shared: false               # 所有成员在同一路径挂载同一 POSIX 仓库时设为 true
  archive: true                    # 保留归档配置，探索性恢复可设为 false
  backup: false                    # 将主库自包含的数据目录改名为 <data>-backup，要求该路径空缺
  db_include: []                   # 选择性恢复的数据库
  db_exclude: []                   # 排除的数据库
  link_map: {}                     # PGDATA 软链接映射，如 pg_wal
  process: 4                       # 恢复并行度，默认取节点 CPU 核数
  repo: {}                         # 临时恢复源仓库，默认使用 pgbackrest_repo[pgbackrest_method]
  data: /pg/data                   # 恢复目录，默认取 pg_data
  port: 5432                       # 恢复端口，默认取 pg_port
```

设置 `backup: true` 后，剧本在 **暂停 Patroni 或停止服务前** 检查清单主库上的 `<data>-backup`。路径已存在时，`down` 会直接退出。单独执行 `-t pitr` 或 `-t backup` 时也会检查。实际改名发生在恢复阶段，只能保留主库自包含的数据目录。外置 WAL、表空间和挂载点需另行备份。

如果上次恢复已留下副本，需要同时保留当前目录时，先检查磁盘空间并将旧副本改名。确认可以覆盖当前目录后，也可改用 `backup: false` 原地重试。pgBackRest 会使用 `--delta` 恢复，保留已有的 `<data>-backup`。

节点本地 POSIX 仓库默认由从库通过 pgBackRest SSH 访问主库，对象仓库由各节点直接访问。

[参数映射](/docs/pgsql/backup/mechanism/#参数如何映射)


--------

## 单实例：pig pitr

在数据库节点上，[**`pig pitr`**](https://pig.pgsty.com/zh/pitr/) 无需 Ansible 环境即可执行单节点恢复编排：
预检（校验目标、stanza 与备份存在性）→ 停止 Patroni 与 PostgreSQL → 执行还原 → 按参数决定是否启动 PostgreSQL → 恢复后指引。

```bash
pig pitr -t "2025-07-13 10:00:00+00"    # 恢复到时间点
pig pitr --xid 250000 -X                # 恢复到事务 250000 之前（-X = --exclusive）
pig pitr --name before_migration        # 恢复到命名还原点
pig pitr -d                             # 回放到连续可读的 WAL 末尾（--default）
pig pitr -I --no-restart                # 只还原并准备 immediate 恢复，PostgreSQL 保持停止
pig pitr -t "..." --plan                # 只显示执行计划，不实际执行
```

常用选项：`-b/--set` 指定备份集，`-T/--target-timeline` 指定时间线，`--target-action` 指定到达目标后的动作，
`-D/--data` 恢复到其他数据目录（此时必须配合 `--no-restart`）。
默认只用安全的 fast 模式停库，失败即中止 —— 除非显式给出 `--force-stop`，才允许升级为强制停库。
对于 Patroni 托管的数据目录，命令恢复后会让 Patroni 保持停止；验证数据后再执行 `pig pt start`。
`pig pitr` 不清理 etcd、不重建副本，也不会自动把实例重新加入 HA 集群。
完整选项参阅 [**pig pitr 命令手册**](https://pig.pgsty.com/zh/pitr/)。


--------

## 原语：pig pb restore

对于 **不由 Patroni 托管** 的实例（或已明确停管的场景），可以使用最底层的恢复原语 ——
它是 [**`pgbackrest restore`**](https://doc.pg.center/pgbackrest/zh/v2.60/command/restore/) 的直接封装，自动处理 stanza、DBSU 与时间格式，
执行前显示恢复计划并要求确认：

```bash
pig pb restore --time "2025-07-13 10:00"     # 时间可省略时区与秒，自动按本地时区规范化
pig pb restore --set 20250715-013657F        # 从指定备份集恢复
pig pb restore -d                            # 回放到连续可读的 WAL 末尾
```

两道内置的安全边界值得了解：

- **Patroni 托管实例会被硬拒绝**：若 Patroni 服务活跃且目标是其托管的数据目录，`pig pb restore` 直接报错退出 ——
  因为 Patroni 会立刻把恢复到一半的实例重新拉起。托管实例请使用 `pig pitr` 或 `pgsql-pitr.yml`。
- **PostgreSQL 必须已停止**：实例仍在运行时拒绝执行。

`--` 之后可透传原生 pgbackrest 选项（如 `--tablespace-map`、`--link-all`），
但恢复目标、stanza、仓库等关键选项已被封装接管，不允许透传覆盖。详见 [**pig pb 命令手册**](https://pig.pgsty.com/zh/pb/#pb-restore)。


--------

## 恢复后处理

核对业务数据、Patroni 主库和每个从库的新时间线及复制状态。跨集群恢复时，先核对目标 stanza 与恢复后的 system identifier。若此前设置 `archive: false`，按 [克隆善后](/docs/pgsql/backup/cluster/#克隆善后) 恢复目标归档。

在目标主库以 `postgres` 用户运行以下命令，将 `pg-meta` 替换为目标集群名。`check` 会实际检查 WAL 归档，再做全备，为新时间线建立恢复起点。

```bash
pgbackrest --stanza=pg-meta check
pgbackrest --stanza=pg-meta --type=full backup
pgbackrest --stanza=pg-meta info
```
