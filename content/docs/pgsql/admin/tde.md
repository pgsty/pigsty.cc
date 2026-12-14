---
title: 用 OpenBao 管理 PostgreSQL 透明加密密钥
linkTitle: 透明数据加密
weight: 85
description: 在单节点 Mimus 或 Percona 上配置 pg_tde，分别验证表和 WAL 加密，并为恢复保留密钥和备份。
icon: fa-solid fa-lock
module: [PGSQL]
categories: [任务]
---

在新建的单节点集群上，可以让 [OpenBao](/docs/vault/) 保管 `pg_tde` 的数据库密钥和 WAL 密钥。
请选择一个模板。两者都把 PostgreSQL、OpenBao 和本地备份仓库放在同一台主机上。

| 模板 | 目标数据库 `tde_database` | 登录角色 `tde_user` |
|:---|:---|:---|
| [`fork/mimus`](/docs/conf/mimus/) | `mimus` | `dbuser_mimus` |
| [`fork/pgtde`](/docs/conf/pgtde/) | `meta` | `dbuser_meta` |

**先明确哪些数据需要加密。** 第一步完成后，备份仓库已经加密，普通表仍使用 `heap`。
第三步改变指定账号在指定库中新建持久表的默认存储方式。第四步才启用 WAL 加密。
如果第一笔业务写入就必须受保护，请在完成第四步并验证备份后再开放业务流量。

## 1. 部署 PostgreSQL

在管理节点的 Pigsty 目录中执行。以下命令选择 Mimus，使用 Percona 时把模板改为 `fork/pgtde`。生成清单后，先核对主机、域名和 [凭据](/docs/setup/security/)。

```bash
./bootstrap
./configure -c fork/mimus -g
```

```bash
bin/validate pigsty.yml
./deploy.yml -i pigsty.yml -l 'localhost,pg-meta'
sudo -u postgres pgbackrest --stanza=pg-meta info
```

保留 `localhost` 以执行 CA 任务。确认初始全量备份可用，另行保管 `files/pki/pgbackrest/pg-meta/cipher`。
这是本地 pgBackRest 仓库的加密口令。迁移管理节点时必须先恢复原文件。

使用 `fork/pgtde` 时，首次部署会用 `cmdb.sql` 初始化 `meta`。完成后请从该库条目移除 [`baseline`](/docs/pgsql/config/db/#baseline)，避免后续重新置备时清空 `pigsty` 和 `pglog` 两个模式。后面两步分别使用 `vault.yml` 和 `pgsql-tde.yml`。

## 2. 部署同机 OpenBao

两个模板都已定义 `vault` 分组和 `vault.pigsty` 域名。`deploy.yml` 不会执行 `vault.yml`。

```bash
./vault.yml -i pigsty.yml -l vault
curl -fsS --cacert /etc/pki/ca.crt https://vault.pigsty:8200/v1/sys/health
```

确认 `initialized` 为 `true`、`sealed` 为 `false`。此时 OpenBao 的初始快照还没有 TDE 密钥。

## 3. 为指定登录角色启用表加密

[`pgsql-tde.yml`](/docs/pgsql/playbook/#pgsql-tdeyml) 要求 `pg-meta` 与 `vault` 分组只包含同一台主机，PostgreSQL 为主库，目标用户可登录且不是超级用户。
请使用原始 CA、`files/pki/vault/init.json` 和仓库口令。请勿在已使用本地文件密钥或未加密仓库的实例上运行本流程。

```bash
./pgsql-tde.yml -i pigsty.yml -l pg-meta --check
./pgsql-tde.yml -i pigsty.yml -l pg-meta
```

`--check` 检查清单、本地文件、数据库状态和已有密钥提供者。正式执行时请运行完整剧本，不要拆分标签。

1. 在 `tde/<pg_cluster>` 下创建 KV v2 挂载，分别保存数据库和 WAL 的 32 字节密钥。已有密钥不会被覆盖。
2. 安装只读令牌，注册数据库和全局密钥提供者，验证两把密钥。数据库只保存令牌和 CA 文件的路径。
3. 保存一份包含密钥的 Raft 快照，检查 pgBackRest 和 WAL 归档，再设置目标角色的登录参数。

重新建立业务连接，连接池也要回收旧连接。在目标库中使用表格中的业务账号检查以下设置。仅用 `SET ROLE` 切换身份不会重新加载登录参数。

```sql
SHOW default_table_access_method;  -- tde_heap
SHOW pg_tde.enforce_encryption;    -- on
```

其他账号、其他数据库、临时对象和已有普通表保持原状。可用 `public.pg_tde_is_encrypted('schema.table'::regclass)` 核对具体表或索引。
迁移旧表需要单独规划表重写、锁、可用空间和 WAL 用量。

## 4. 启用 WAL 加密

模板中的 [`pgbackrest_tde_wal`](/docs/pgsql/param/#pgbackrest_tde_wal) 已设为 `true`。它启用归档和恢复辅助程序，归档前解密 WAL，恢复时重新加密。因此必须保护备份仓库。
核实服务器密钥已注册后，取消 `pigsty.yml` 中 `pg_parameters` 下 `pg_tde.wal_encrypt: 'on'` 的注释，保留其他参数。

**单节点重启会中断服务。** 请在维护窗口执行。

```bash
bin/validate pigsty.yml
./pgsql.yml -i pigsty.yml -l pg-meta -t pg_param
sudo -u postgres patronictl -c /etc/patroni/patroni.yml restart pg-meta --force
sudo -u postgres patronictl -c /etc/patroni/patroni.yml list
```

等 Patroni 确认主库就绪再检查。以下命令针对 Mimus，Percona 请将 `-d mimus` 改为 `-d meta`。

```bash
sudo -u postgres /usr/pgsql/bin/psql -X -d mimus -v ON_ERROR_STOP=1 \
  -c 'SELECT pg_is_in_recovery()' \
  -c 'SHOW pg_tde.wal_encrypt' -c 'SHOW archive_command' \
  -c 'SELECT public.pg_tde_verify_key(), public.pg_tde_verify_server_key()'
```

确认 `pg_is_in_recovery()` 返回 `false`，WAL 加密为 `on`，归档命令含 `pg_tde_archive_decrypt`，两项密钥检查均成功。随后新做一次全量备份，旧备份和历史 WAL 的加密状态不会改变。

```bash
sudo -u postgres pgbackrest --stanza=pg-meta check
sudo -u postgres pgbackrest --stanza=pg-meta --type=full --no-expire-auto backup
sudo -u postgres pgbackrest --stanza=pg-meta verify
```

## 密钥保管与恢复演练

| 材料 | 保管与恢复要求 |
|:---|:---|
| `files/pki/pgbackrest/<pg_cluster>/cipher` | 在管理节点之外单独保存仓库口令，恢复原文件时使用 `0600`。 |
| `files/pki/vault/backup/vault-tde-<pg_cluster>.snap` | 剧本在配置密钥后取回的快照。复制到异地，每次密钥变更后更新快照。 |
| `files/pki/vault/unseal.key`、原 CA 与证书 | 将匹配的解封密钥与快照分开保管。`init.json` 包含高权限凭据，配置完成后离线保管，重跑剧本前恢复。 |
| `/etc/pg-tde/openbao.token` | 数据库只读令牌，管理节点副本为 `files/pki/vault/<pg_cluster>.token`。申请期限为一年，剧本要求至少剩余 30 天。提前轮换两份文件，验证密钥及恢复后再撤销旧令牌。 |
{.full-width}

重跑时剧本会检查已有密钥和策略。发现密钥缺失、密钥名或提供者不匹配时，先查明原因。**不要用旧名字重新生成丢失的密钥。** 保留最早可用备份及其 WAL 需要的所有密钥版本。

先 [恢复 OpenBao](/docs/vault/admin/#恢复快照)，再核对 TLS、令牌路径、仓库口令与密钥读取权限，最后启动数据库。在隔离环境做冷恢复演练。
从启用加密前的备份重放 WAL 后，表可能已加密，而 `pg_tde.wal_encrypt` 仍为 `off`。应再次核对第四步的设置。
Mimus 恢复实例必须加载原数据目录要求的特性。例如，`fork/mimus` 声明 `mimus_required_features: tde,mysql`，恢复时也要加载 `pg_tde` 和 `pg_mysql`。在同一主机上做隔离演练时，还要避开原有的 PostgreSQL 和 MySQL 端口。

使用一张非空加密表验证真实读取。下面以 `app.heartbeat` 为例，请换成目标库中实际存在的表。

```bash
sudo -u postgres /usr/pgsql/bin/psql -X -d mimus \
  -v probe_schema=app -v probe_table=heartbeat < roles/pgsql/test/tde-readiness.sql
```

恢复业务前也要验证写入。单节点的数据库、密钥和本地备份会一起受主机故障影响。
若要部署高可用集群，请独立规划 [三成员 VAULT](/docs/conf/vault/)、加密的共享备份仓库以及每个成员克隆前的密钥访问。`pgsql-tde.yml` 会拒绝多成员拓扑。

[源码操作说明](https://github.com/pgsty/pigsty/blob/main/conf/fork/tde.md) · [只读验证脚本](https://github.com/pgsty/pigsty/blob/main/roles/pgsql/test/tde-readiness.sql)
