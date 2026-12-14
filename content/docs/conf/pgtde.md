---
title: pgtde
weight: 480
description: Percona PostgreSQL 内核，提供透明数据加密 (pg_tde) 能力
icon: fa-solid fa-lock
categories: [参考]
---

`pgtde` 配置模板（`conf/fork/pgtde.yml`，可通过 `-c pgtde` 或 `-c fork/pgtde` 选择）使用 Percona PostgreSQL 数据库内核，提供透明数据加密 (Transparent Data Encryption, TDE) 能力。


--------

## 配置概览

- 配置名称： `pgtde`（显式路径：`fork/pgtde`）
- 节点数量： 单节点
- 配置说明：Percona PostgreSQL 透明数据加密配置
- 适用系统：`el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- 适用架构：`x86_64`, `aarch64`
- 相关配置：[`meta`](/docs/conf/meta/)

启用方式：

```bash
./bootstrap
./configure -c fork/pgtde -g
bin/validate pigsty.yml
./deploy.yml -i pigsty.yml -l 'localhost,pg-meta'
```


--------

## 配置内容

源文件地址：[`pigsty/conf/fork/pgtde.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/pgtde.yml)

{{< include file="yaml/fork/pgtde.yml" code=true lang="yaml" >}}


--------

## 配置解读

`pgtde` 模板设置 `pg_mode: pgtde` 并安装 `pgtde` 包别名。Pigsty 会将私有
FHS 前缀 `/usr/pgtde-$v`（按大版本取 `/usr/pgtde-19` 或 `/usr/pgtde-18`）链接到稳定
入口 `/usr/pgsql`。

## 使用 OpenBao 托管密钥

模板为 `meta` 库安装并预加载 `pg_tde`，为本地 pgBackRest 仓库生成独立口令。普通表和 WAL 的加密仍需单独启用。
请按 [单节点透明加密指南](/docs/pgsql/admin/tde/) 部署 OpenBao、配置密钥并使用 `dbuser_meta` 重新连接 `meta`。确认默认表访问方法为 `tde_heap` 后，再启用 WAL 加密并做新全备。

## 在独立环境试用本地文件密钥

以下示例仅用于另一套全新实例。在 `meta` 库中以数据库管理员身份执行。请先准备由 `postgres` 独占的密钥目录，将示例路径换成数据目录以外的真实文件路径，并单独备份密钥文件。不要在运行过 `pgsql-tde.yml` 的实例上执行此示例。
参见 [密钥管理函数](https://docs.percona.com/pg-tde/functions.html)。

```sql
CREATE EXTENSION IF NOT EXISTS pg_tde;

SELECT pg_tde_add_database_key_provider_file(
    'local-file',
    '/secure/path/pg_tde_keys'
);
SELECT pg_tde_create_key_using_database_key_provider('app-principal-key', 'local-file');
SELECT pg_tde_set_key_using_database_key_provider('app-principal-key', 'local-file');

-- 创建加密表
CREATE TABLE sensitive_data (
    id SERIAL PRIMARY KEY,
    ssn VARCHAR(11)
) USING tde_heap;

-- 或对现有表启用加密
-- ALTER TABLE existing_table SET ACCESS METHOD tde_heap;
```

**注意事项**：
- `fork/pgtde` 默认安装 Percona Server for PostgreSQL 19.0.1（PG19，`pg_tde` 2.3）。需要 PG18 时使用 `./configure -c fork/pgtde -v 18`；在 EL8 上请选择 PG18。内核与 contrib 安装在 `/usr/pgtde-$v`，模板通过 `pgsql` 仓库获取配套包。
- 启用 WAL 加密时，请先保护备份仓库并配置 [**`pgbackrest_tde_wal`**](/docs/pgsql/param/#pgbackrest_tde_wal)。
- 对已有表执行 `ALTER TABLE ... SET ACCESS METHOD tde_heap` 会重写表，需评估锁、空间和 WAL 量。
- 需要妥善管理加密密钥
- 上述发行版均提供 `x86_64` 与 `aarch64` 软件包
