---
title: 克隆数据库集群
weight: 1706
description: 用 PITR 把一个集群的历史状态恢复到另一个集群：找回误删数据、执行恢复演练，以及必不可少的 Stanza 善后。
icon: fa-solid fa-clone
categories: [任务]
---

克隆是恢复能力最有价值的用法：**不动生产集群**，把它的历史状态恢复到另一套集群上。
误删数据后从克隆库中导回、定期演练验证备份可用性、审计取证查看历史状态、把测试环境重置为生产某刻的快照 ——
这些场景的操作方式完全相同，本页给出完整流程。

目标集群需要能访问源集群的备份仓库、允许被覆盖，并使用兼容的 PostgreSQL 主版本。使用集中式仓库（[**Silo / S3**](/docs/pgsql/backup/repository/)）时，
仓库中以 [**stanza**](/docs/pgsql/backup/mechanism/#stanza集群的备份身份) 隔离的各集群备份，对持有相应凭据的目标集群可见。

> [!CAUTION] 克隆会覆盖目标集群
> 先用 `pig pg list <目标集群>` 核对目标拓扑、用 `pgbackrest --stanza=pg-meta info` 核对源 stanza 的近期备份与恢复窗口，
> 并由操作者确认精确的源集群、目标集群和恢复点后实施恢复。
> 目标集群上原有的数据会被覆盖；生产操作仍需维护窗口和独立、已验证的备份。


--------

## 克隆现有集群

假设四节点沙箱中有 `pg-meta` 与 `pg-test` 两套集群，共享 Silo 备份仓库。
要把 `pg-test` 重置为 `pg-meta` 连续可读 WAL 的末尾，只需在 [**`pg_pitr`**](/docs/pgsql/backup/restore/#pitr-参数定义)
中把恢复来源指向 `pg-meta` 的 stanza：

```bash
pig pg list pg-test
# 在能访问源仓库的数据库节点上以 postgres 身份执行
pgbackrest --stanza=pg-meta info
# 回到管理节点
./pgsql-pitr.yml -l pg-test -e '{"pg_pitr": { "cluster": "pg-meta", "archive": false }}'
```

配合恢复目标，可以克隆到恢复窗口内的 **任意时间点** —— 例如把 `pg-test` 重置为 `pg-meta`
在 2025 年 12 月 26 日 15:30 的状态：

```bash
./pgsql-pitr.yml -l pg-test -e '{"pg_pitr": { "cluster": "pg-meta", "time": "2025-12-26 15:30:00+08", "archive": false, "action": "promote" }}'
```

跨集群克隆显式设置 `archive: false`，在独立恢复阶段关闭归档；Patroni 接管后按下面的步骤处理目标 stanza 与归档。

目标集群也可以是全新创建的空集群：先用标准流程 [**创建集群**](/docs/pgsql/admin/cluster)（如 `pg-meta2`），
再对它执行跨集群 PITR，即完成了"从备份仓库引导新集群"。

pgBackRest 的还原是增量的（`delta`）：只重写与备份不一致的文件。
因此对反复执行的演练、或已通过 [**备份集群**](/docs/pgsql/config/cluster#备份集群)（Standby Cluster）
物理复制拉齐过数据的目标集群，克隆速度会显著快于首次全量还原。

误删数据的典型找回流程到这里只剩最后一步：在克隆集群中验证数据无误后，
用 `pg_dump` 导出受影响的表/库，导回生产集群。全库原地回滚是最后手段，而不是第一反应。


--------

## 克隆善后

`-l pg-test` 选择被覆盖的集群。`pg_pitr.cluster: pg-meta` 与 `pg_pitr.repo` 只指定恢复来源。Patroni 接管后，日常备份与 WAL 归档读取 `/etc/pgbackrest/pgbackrest.conf` 中的目标 stanza `pg-test`。

克隆继承源数据库的 system identifier。即使主库可写、从库已进入 `streaming`，旧目标 stanza 也可能因 system identifier 不匹配而拒绝归档。以 `postgres` 身份在目标主库检查当前实例，核对 `archive_command` 指向目标 stanza，并从 `info --output=json` 的 `db` 历史中检查目标仓库的标识。

```bash
psql -X -c 'SELECT system_identifier FROM pg_control_system()'
psql -X -c 'SHOW archive_mode' -c 'SHOW archive_command'
pgbackrest --stanza=pg-test --output=json info
```

只做数据核查的克隆可以保持 `archive: false`。需要持续备份的目标按下节配置自己的仓库。


--------

## 重建备份身份

如果旧目标 stanza 属于另一个 system identifier，请保留原仓库，在目标集群的 `pgbackrest_repo` 中为所用的仓库条目设置独立、空的 `path`。POSIX 路径需对数据库系统用户可写，对象存储使用独立前缀。在管理节点将日常备份配置应用到目标集群的所有成员。

```bash
./pgsql.yml -i pigsty.yml -l pg-test -t pgbackrest_config
```

在目标主库以 `postgres` 用户初始化这个新位置的 stanza。已有兼容 stanza 的目标可直接进行归档校验。

```bash
pgbackrest --stanza=pg-test stanza-create
```

若恢复时设置了 `archive: false`，检查各成员的 `postgresql.auto.conf`。在有 `archive_mode = off` 覆盖项的成员上执行 `ALTER SYSTEM RESET archive_mode`，确认 Patroni 配置中的 `archive_mode` 已启用，并在维护窗口通过 Patroni 依次重启受影响的成员。再次检查 `SHOW archive_mode` 与 `SHOW archive_command`。

在目标主库验证 WAL 能写入目标 stanza，完成一次全备并核对标签。源仓库和旧目标仓库中的历史仍可按各自的保留策略使用。

```bash
pgbackrest --stanza=pg-test check
pgbackrest --stanza=pg-test --type=full backup
pgbackrest --stanza=pg-test info
```


--------

## 在线副本：备份集群

克隆得到的是 **静态的时间点快照**。如果需要的是持续跟随源集群的 **在线副本**，
应使用 [**备份集群**](/docs/pgsql/config/cluster#备份集群)（Standby Cluster，基于流复制）；
需要"一直落后一小时"的快速反悔窗口，则使用 [**延迟集群**](/docs/pgsql/config/cluster#延迟集群)。

三者互为补充：备份集群提供实时副本，延迟集群提供固定延迟的反悔窗口，
PITR 克隆提供恢复窗口内的历史快照 —— 且不需要提前准备在线副本。


--------

## 恢复演练

克隆是 **不触碰生产集群的恢复演练**：目标集群会被覆盖，但它能端到端验证备份系统的每个环节。
建议将以下演练纳入例行运维（每季度，或每次重大变更后）：

1. 选定演练目标：生产集群恢复窗口内的某个时间点；
2. 向演练集群执行跨集群 PITR，**记录耗时** —— 这就是实测的 PITR RTO；
3. 验证数据完整性：行数抽查、关键业务表校验、应用连通测试；
4. 执行 [**克隆善后**](#克隆善后)，确认演练集群自身备份恢复正常（验证善后流程本身也是演练的一部分）；
5. 记录结果：恢复耗时、发现的问题、文档与实际操作的出入。

沙箱环境中使用 pgbackrest 原语手工执行恢复的完整教程，参阅 [**手工恢复**](/docs/pgsql/tutorial/pitr)；
在同一台机器上用 XFS 快照快速 Fork 实例的进阶技巧，参阅 [**Fork 实例**](/docs/pgsql/tutorial/pg-fork)。
