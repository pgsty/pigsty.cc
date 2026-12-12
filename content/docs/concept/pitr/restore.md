---
title: 声明式恢复
linkTitle: 恢复
weight: 214
description: 恢复不该是深夜里的十几步手工操作：用 pg_pitr 参数声明想回到的时刻，由 pgsql-pitr.yml 剧本或 pig 命令行工具编排执行。
icon: fa-solid fa-rotate-left
module: [PGSQL]
categories: [概念]
---

备份系统的全部价值，都在恢复的那一刻兑现。而恢复几乎总是发生在最糟糕的时刻 ——
生产事故、深夜告警、每一分钟都在损失。传统的 PITR 手工流程在这种时刻是残酷的：
停 HA、停库、写恢复配置、执行还原、盯日志、验证位点、重建元数据、拉起集群……十几个步骤环环相扣，任何一步出错都可能雪上加霜。

Pigsty 的答案与 [**声明式配置**](/docs/concept/iac/) 一脉相承：**恢复也是声明式的**。
您描述想回到的时刻，编排工具负责停库、还原、重放与重新接管。


----------------

## 声明恢复目标

恢复目标用 [**`pg_pitr`**](/docs/pgsql/backup/restore/) 参数描述，交给 `pgsql-pitr.yml` 剧本执行。
最常用的形式只有一行 —— 把集群恢复到指定时间点：

```bash
./pgsql-pitr.yml -l pg-meta -e '{"pg_pitr": { "time": "2026-07-11 10:00:00+08", "action": "promote" }}'
```

[**六类恢复目标**](/docs/concept/pitr/mechanism/#目标恢复到哪一刻) 与恢复行为的方方面面，都是这个参数的字段：

```yaml
pg_pitr:
  time: "2026-07-11 10:00:00+08"
  action: pause
  replica: preserve
```

完整的字段说明与用法示例请参阅 [**恢复操作**](/docs/pgsql/backup/restore/)。


----------------

## 剧本如何执行

对目标集群的所有成员使用同一份计划。完整运行会依次执行三个阶段。要在恢复点检查业务记录，可以逐段执行。

| 阶段 | 操作 |
|:---|:---|
| `down` | 暂停 HA，关闭所有成员的 Patroni 和 PostgreSQL |
| `pitr` | 在主库选定起始备份和源时间线，按校验和还原并回放 WAL。显式目标必须命中。`replica: delta` 可在此时并行预还原从库 |
| `up` | 在验证过的位置结束恢复，清理目标的旧 etcd 元数据，将主库交还 Patroni，并让从库接入新时间线 |
{.full-width}

显式目标默认 `action: pause`，可以通过主库本地套接字 `/pg/tmp` 查询恢复后的数据。`shutdown` 在目标处停机，`promote` 在该点提升。命中目标的依据是本次启动的回放日志和实际恢复状态。业务边界由操作者核对，确认后执行 `up`。

默认策略 `replica: preserve` 将从库旧数据保留到 `up`。有兼容备份链时，各从库使用新主库的一份增量备份并行还原，随后验证流复制。关闭归档、目标缺少兼容链，或显式选择 `basebackup` 时，从库通过流式基备接入。启用 `backup: true` 时，剧本会在暂停 Patroni 前确认主库上的 `<data>-backup` 尚不存在，恢复时才移动主库自包含的数据目录。


----------------

## 命令行工具：pig

除了 Ansible 剧本，[**pig**](https://pig.pgsty.com/zh/docs/) 命令行工具提供了单实例粒度的 PITR 编排 ——
适合在数据库节点上直接操作，无需管理节点与剧本环境：

```bash
pig pitr -t "2026-07-11 10:00:00+08"    # 恢复到指定时间点
pig pitr --xid 250000 -X                # 恢复到事务 250000 之前（排除该事务）
pig pitr -d                             # 回放到连续可读的 WAL 末尾（灾难恢复）
pig pitr -I --no-restart                # 只还原并准备 immediate 恢复，PostgreSQL 保持停止
```

[**`pig pitr`**](https://pig.pgsty.com/zh/pitr/) 执行单节点恢复编排：预检（校验目标、stanza、备份存在性）、
停止 Patroni 与 PostgreSQL、执行还原、按参数决定是否启动 PostgreSQL、给出恢复后指引。对于 Patroni 托管的数据目录，
恢复后 Patroni 会保持停止，验证数据后再用 `pig pt start` 恢复 HA 管理；它不会清理 etcd、重建副本或自动重入集群。
默认拒绝任何破坏性的强制停库动作，除非显式指定 `--force-stop`。

更底层的 [**`pig pb`**](https://pig.pgsty.com/zh/pb/) 系列命令封装了 pgBackRest 本身：`pb info` 查看备份、
`pb backup` 触发备份、`pb restore` 执行裸还原。这里有一道有意设置的硬边界：
**当实例仍由 Patroni 托管时，`pig pb restore` 会直接拒绝执行** ——
因为 Patroni 会立刻把恢复到一半的库重新拉起，酿成事故。托管实例的恢复，请始终使用 `pig pitr` 或 `pgsql-pitr.yml`。


----------------

## 原地恢复与克隆恢复

同一套恢复机制，有两种截然不同的用法：

| 维度 | **原地恢复**             | **克隆恢复**                   |
|:---|:---------------------|:---------------------------|
| 做法 | 把生产集群整体回滚到过去         | 用备份把 **另一套集群** 恢复到过去       |
| 停机 | 需要（恢复期间服务不可用）        | 不需要（生产集群不受影响）              |
| 影响 | 目标点之后的 **所有** 写入都被抹去 | 不影响源集群；目标集群会被覆盖，可反复尝试不同时间点 |
| 适用 | 整库损毁、灾难恢复、可接受回滚      | 误删找回、审计取证、恢复演练             |
{.full-width}

克隆恢复的关键是 `pg_pitr` 的 `cluster` 字段 —— 它指定 **从谁的备份** 恢复。
下面的命令把 `pg-meta` 的历史状态恢复到 `pg-test` 集群上，生产库全程无感：

```bash
./pgsql-pitr.yml -l pg-test -e '{"pg_pitr": { "cluster": "pg-meta", "time": "2026-07-11 10:00:00+08", "archive": false, "action": "promote" }}'
```

从克隆集群中把误删的表 `pg_dump` 出来、导回生产，是处理误删除的标准姿势 ——
全库回滚是最后手段，而不是第一反应。克隆恢复的完整流程与善后事项，请参阅 [**克隆数据库集群**](/docs/pgsql/backup/cluster/)。


----------------

## 恢复之后

核对主库上的业务记录、各成员的时间线和流复制状态。跨集群克隆继承源数据库的 system identifier，应先核对目标 stanza。确认 `archive_mode` 与 `archive_command` 后，在目标主库运行 `pgbackrest --stanza=<目标集群> check` 和一次全备。详见 [恢复后处理](/docs/pgsql/backup/restore/#恢复后处理) 和 [克隆善后](/docs/pgsql/backup/cluster/#克隆善后)。

恢复目标与事故场景的选择见 [典型场景](/docs/concept/pitr/scenarios/)。
