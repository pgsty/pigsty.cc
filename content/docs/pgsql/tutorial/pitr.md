---
title: 手工 PITR 演练
weight: 1706
description: 在隔离沙箱中分阶段执行、验证并收尾 PostgreSQL 时间点恢复。
icon: fa-solid fa-flask
categories: [任务]
aliases: [/docs/pgsql/tutorial/example/]
---

在四节点沙箱的 `pg-test` 集群上运行 pgbench，记录一个命名恢复点，再把一主两从恢复到该点。用 `pgbench_history` 的行数检验恢复边界，并检查新时间线的复制和归档。

> [!CAUTION] 演练会覆盖 pg-test
> 三个阶段都选中 `pg-test` 的全部成员。执行期间目标集群停服，恢复点之后的写入会被丢弃。


--------

## 准备隔离沙箱

使用已部署的四节点沙箱。`ha/full` 清单中的 `pg-meta` 是单节点集群，`pg-test` 是一主两从，备份存放在 Silo 中。以下管理命令在管理节点的 `~/pigsty` 中执行。SQL、pgbench 和 pgBackRest 命令在 `pg-test` 当前主库以 `postgres` 用户执行。先核对清单中的主库与 Patroni Leader 一致。

```bash
cd ~/pigsty
pig pg list pg-test
./pgsql-pitr.yml -i pigsty.yml -l pg-test --list-hosts
```


--------

## 建立恢复证据

在目标主库新建演练数据库，初始化 pgbench，做一次全备。从 `info` 记下本次全备的标签。

```bash
createdb pitr_drill
pgbench -i -s 1 pitr_drill
pgbackrest --stanza=pg-test --type=full backup
pgbackrest --stanza=pg-test info
```

运行两批事务，在中间建立恢复点。`-n` 保留前一批的交易历史。每次演练使用新的恢复点名称。

```bash
pgbench -n -c 2 -t 100 pitr_drill
psql -X -d pitr_drill -c 'SELECT count(*) FROM pgbench_history'
psql -X -d pitr_drill -c "SELECT pg_create_restore_point('drill_after_200')"
pgbench -n -c 2 -t 150 pitr_drill
psql -X -d pitr_drill -c 'SELECT count(*) FROM pgbench_history'
psql -X -d postgres -c 'SELECT pg_switch_wal()'
pgbackrest --stanza=pg-test check
```

确认两批 pgbench 均为零失败。两次计数应分别是 **200** 和 **500**。


--------

## 声明恢复任务

在管理节点创建 `pitr.yml`，将 `set` 替换为刚刚记录的全备标签。`action: pause` 让主库在命名恢复点暂停，`replica: preserve` 将两个从库的原数据保留到 `up`。

```yaml
pg_pitr:
  set: "20261210-145322F"
  name: drill_after_200
  action: pause
  replica: preserve
```


--------

## 完整预检

```bash
./pgsql-pitr.yml -i pigsty.yml -l pg-test -e @pitr.yml --list-tasks
./pgsql-pitr.yml -i pigsty.yml -l pg-test -e @pitr.yml --check
```

核对三个成员、源 stanza、备份标签、恢复点和目录。`--check` 会渲染计划，实际还原与 WAL 回放在 `pitr` 阶段执行。


--------

## 阶段一：停服

```bash
./pgsql-pitr.yml -i pigsty.yml -l pg-test -e @pitr.yml -t down
```

剧本暂停 HA，依次停止从库和主库的 Patroni。确认三个成员的 `systemctl is-active patroni` 均显示 `inactive`。


--------

## 阶段二：恢复并验证

```bash
./pgsql-pitr.yml -i pigsty.yml -l pg-test -e @pitr.yml -t pitr
```

在清单指定的主库上检查本次启动的回放日志，再通过本地套接字查询。

```bash
tail -n 30 /pg/tmp/recovery.log
psql -X -h /pg/tmp -p 5432 -d pitr_drill -c \
  'SELECT pg_is_in_recovery(), pg_get_wal_replay_pause_state(), count(*) FROM pgbench_history'
```

预期为 `t | paused | 200`。若指定的恢复点不可达，检查归档和备份标签，修正后重新执行 `pitr`。若选择 `action: shutdown`，主库在命中目标后停机，验证依据是本次回放日志中的目标名称和停机记录。


--------

## 提升与阶段三：重建 HA

确认历史表中恰好有 200 笔事务后，保持主库暂停。回到管理节点，用同一份计划执行 `up`，由剧本结束恢复并交还 Patroni。

```bash
./pgsql-pitr.yml -i pigsty.yml -l pg-test -e @pitr.yml -t up
pig pg list pg-test
```

`up` 在已验证的位置结束主库恢复，清理目标集群的旧 etcd 元数据，并确认 Patroni 主库可写。有兼容备份链时，剧本在新时间线上做一次增量备份，两个从库从同一标签并行还原并加入流复制。


--------

## 恢复后验收

在主库和两个从库上分别确认历史表只有 **200** 行，再在两个从库上检查 WAL 接收状态和时间线。

```bash
psql -X -d pitr_drill -c 'SELECT count(*) FROM pgbench_history'
# 仅在从库执行
psql -X -d postgres -c 'SELECT status, received_tli, latest_end_lsn FROM pg_stat_wal_receiver'
```

在主库检查两路复制的发送状态与回放差距（字节）。

```bash
psql -X -d postgres -c '
  SELECT application_name, state, replay_lsn,
         pg_wal_lsn_diff(pg_current_wal_flush_lsn(), replay_lsn) AS lag_bytes
  FROM pg_stat_replication'
```

从库接收端已显示 `streaming` 时，主库发送端仍可能处于 `catchup`。稍后重复查询，确认两路都进入 `streaming`，且回放差距持续收敛。空闲沙箱中差距应降至 0。核对 Patroni 显示的三个成员和两个从库的 `received_tli` 都在同一条新时间线上。若差距持续扩大，检查复制连接、归档与从库日志。

最后在主库确认归档可用，建立并核验恢复后的全备。

```bash
pgbackrest --stanza=pg-test check
pgbackrest --stanza=pg-test --type=full backup
pgbackrest --stanza=pg-test info
pgbackrest --stanza=pg-test verify
```


--------

## 多节点与跨集群恢复

在原地恢复且启用归档时，给从库设置 `replica: delta` 可在 `pitr` 阶段并行预还原，这会覆盖所选从库的旧数据。选择 `basebackup` 的从库在 `up` 时从新主库做流式基备。要观察其他路径或端口的恢复结果，可设置 `data`、`port`，执行到 `pitr` 后通过 `/pg/tmp` 和指定端口检查。Patroni 接管要求使用它配置的数据目录和端口。

跨集群恢复时，`-l` 选择被覆盖的目标集群，`pg_pitr.cluster` 和 `repo` 选择备份来源。目标主库的日常归档使用自己的 stanza。按 [克隆善后](/docs/pgsql/backup/cluster/#克隆善后) 检查目标仓库并建立全备。


--------

## 相关文档

- [恢复操作完整参考](/docs/pgsql/backup/restore/)
- [PITR 原理与目标语义](/docs/concept/pitr/)
- [备份链与恢复窗口](/docs/pgsql/backup/mechanism/)
- [克隆与低层 `pg-pitr`](/docs/pgsql/tutorial/pg-fork/)
- [`pig pitr`](https://pig.pgsty.com/zh/pitr/)
