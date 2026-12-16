---
title: mimus
weight: 495
description: 单节点安装 Mimus 19、contrib 和全部 17 个扩展包，在演示库启用 pg_tde 和 pg_mysql
icon: fa-solid fa-microchip
categories: [参考]
---

`mimus` 模板安装 Mimus 19、contrib 和全部 17 个 Mimus 扩展包。演示库 `mimus` 默认启用 `pg_tde` 和 `pg_mysql`。PostgreSQL 使用 5432 端口，MySQL 监听 `127.0.0.1:3306`。


--------

## 配置概览

- 配置名称： `mimus`（显式路径：`fork/mimus`）
- 节点数量： 单节点
- 配置说明：Mimus 19 全量安装，通过 MySQL 建立加密表，再用 PostgreSQL 读回
- 适用系统：`el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- 适用架构：`x86_64`, `aarch64`
- 相关配置：[`pg19`](/docs/conf/pg19/)、[`meta`](/docs/conf/meta/)

Pigsty 的 `pgsql` 仓库在上述 14 个系统与架构组合上提供 `mimus-19`、`mimus-19-contrib` 和全部 17 个 `mimus-extra` 扩展包。请在含有 `conf/fork/mimus.yml` 的 Pigsty v4.7 源码目录中执行以下命令。

```bash
./bootstrap
./configure -c fork/mimus -g
./deploy.yml -i pigsty.yml -l 'localhost,pg-meta'
```

Mimus 只有 PostgreSQL 19 一个大版本，`-v` 只接受 `19`。正常探测到 EL8 时，`configure` 会拒绝此模板。


--------

## 配置内容

源码路径为 `conf/fork/mimus.yml`。下方是完整清单。

{{< include file="yaml/fork/mimus.yml" code=true lang="yaml" >}}


--------

## 配置解读

模板设置 `pg_mode: mimus`。`pg_packages` 中的 `mimus` 安装 `mimus-19` 和 `mimus-19-contrib`，`pg_extensions` 中的 `mimus-extra` 安装针对 `/usr/mimus-19` 构建的 17 个扩展包。Pigsty 将 `/usr/pgsql` 链接到这个安装目录。

**与原生 PostgreSQL 19 的差异**：

- Mimus 19 提供原生 `REPACK`，默认扩展列表不包含 `pg_repack`。
- 实例预加载 `pg_tde`、`pg_mysql`、`pg_stat_statements` 和 `auto_explain`。其余专用包可按需使用，例如在目标库执行 `CREATE EXTENSION vector`。
- Patroni 通过 `/pg/bin/pg-tde-basebackup` 建立副本。源库的 `mimus_wal_requires_tde` 为 `on` 时使用 `fetch`，为 `off` 时使用 `stream`。 启用 WAL 加密时，请先保护备份仓库并配置 [**`pgbackrest_tde_wal`**](/docs/pgsql/param/#pgbackrest_tde_wal)。
- pgBackRest 在 `mimus` 模式下设置 `checksum-page=n`。修改此项后执行 `pg-backup full`。 [备份机制](/docs/pgsql/backup/mechanism/)
- 构建本地仓库时，模板通过 `repo_extra_packages` 下载 `mimus` 和 `mimus-extra` 两个包组。[参数说明](/docs/infra/param/#repo_extra_packages)

## 从 MySQL 写入加密表

> 如果使用 OpenBao，请先按 [单节点透明加密指南](/docs/pgsql/admin/tde/) 为 `mimus` 库的 `dbuser_mimus` 配置密钥。跳过下方的本地文件密钥步骤，从 MariaDB 客户端连接开始验证。两种密钥方案请使用各自独立的实例。

在新部署的数据库节点上检查三个值，预期依次为 `tde,mysql`、`heap` 和 `off`。模板通过 `mimus_required_features` 声明启动所需的特性。普通表默认使用 `heap`，WAL 加密默认关闭。

```bash
sudo -iu postgres psql -X -d mimus -c 'SHOW mimus_required_features' -c 'SHOW default_table_access_method' -c 'SHOW pg_tde.wal_encrypt'
```

在这个单节点演示库中执行一次以下命令。文件提供者在数据目录外生成并保存数据库主密钥。备份演示数据时，另外保管该密钥环，恢复时也需要它。

```bash
sudo install -d -m 0700 -o postgres -g postgres /var/lib/mimus-keys
sudo -iu postgres psql -X -v ON_ERROR_STOP=1 -d mimus <<'SQL'
SELECT pg_tde_add_database_key_provider_file('demo', '/var/lib/mimus-keys/demo.per');
SELECT pg_tde_create_key_using_database_key_provider('demo_key', 'demo');
SELECT pg_tde_set_key_using_database_key_provider('demo_key', 'demo');
SQL
```

本示例使用模板的口令认证规则，客户端须校验服务端证书。在同一节点安装 MariaDB 命令行客户端（Debian 和 Ubuntu 上为 `mariadb-client`）。运行以下命令，按提示输入生成的 `pigsty.yml` 里 `dbuser_mimus` 的口令。`mysql.database` 将连接送到 PostgreSQL 库 `mimus`，客户端选中的 `app` 是该角色拥有的 schema。

```bash
mariadb --protocol=TCP -h 127.0.0.1 -P 3306 -u dbuser_mimus -p \
  --ssl-ca=/etc/pki/ca.crt --ssl-verify-server-cert app
```

```sql
CREATE TABLE payments (id INT PRIMARY KEY) ENCRYPTION='Y';
INSERT INTO payments VALUES (42);
```

用 PostgreSQL 读取同一行。预期 `id = 42`，`encrypted = t`。

```bash
sudo -iu postgres psql -X -d mimus -c \
  "SELECT id, pg_tde_is_encrypted('app.payments'::regclass) AS encrypted FROM app.payments"
```
