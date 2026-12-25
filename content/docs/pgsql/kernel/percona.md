---
title: Percona
weight: 2108
description: 支持 TDE 透明加密的 Percona Postgres 发行版
icon: fa-solid fa-lock
module: [PGSQL]
categories: [概念]
---

[Percona Postgres](https://www.percona.com/postgresql/software/postgresql-distribution) 是一个带有 [`pg_tde`](https://docs.percona.com/pg-tde/index.html)（透明数据加密）扩展的补丁 Postgres 内核。

`fork/pgtde` 默认安装 Percona Server for PostgreSQL 19.0.1（PG19，`pg_tde` 2.3）。需要 PG18 时使用 `./configure -c fork/pgtde -v 18`，在 EL8 上请选择 PG18。EL10 和 Debian 13 的 PG18 包对应 Percona Server for PostgreSQL 18.7.1。内核与 contrib 安装在 `/usr/pgtde-$v`，模板通过 `pgsql` 仓库获取配套包。 [**完整版本字符串**](/docs/pgsql/kernel/#percona) · [**pg_tde 2.3.0 中文手册**](https://doc.pg.center/pg_tde/zh/v2.3/)

- [Percona 透明数据加密（TDE）性能测试](https://andreas.scherbaum.la/post/2025-06-30_performance-test-for-percona-transparent-data-encryption-tde/)


------

## 快速开始

在管理节点 [**安装 Pigsty**](/docs/deploy/install/)，然后选择 [`fork/pgtde`](/docs/conf/pgtde/) 配置模板（[`conf/fork/pgtde.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/pgtde.yml)，`-c pgtde` 与 `-c fork/pgtde` 等价）：

```bash
cd ~/pigsty
./configure -c fork/pgtde -g
./deploy.yml -i pigsty.yml -l 'localhost,pg-meta'
```

此时 PostgreSQL 已预加载 `pg_tde`，新建普通表仍使用 `heap`。要启用加密，请按 [单节点透明加密指南](/docs/pgsql/admin/tde/) 运行 `vault.yml` 和 `pgsql-tde.yml`，再单独启用 WAL 加密。



------

## 配置

此示例用 `cmdb.sql` 初始化空的 `meta` 库。更新已有库前请先移除 [`baseline`](/docs/pgsql/config/db/#baseline)，以免重建 `pigsty` 和 `pglog` 两个模式。

需要调整以下参数来部署 Percona 集群：

```yaml
pg-meta:
  hosts:
    10.10.10.10: { pg_seq: 1, pg_role: primary }
  vars:
    pg_mode: pgtde
    pg_version: 19
    pg_cluster: pg-meta
    pg_users:
      - { name: dbuser_meta ,password: DBUser.Meta   ,pgbouncer: true ,roles: [dbrole_admin   ] ,comment: pigsty admin user }
      - { name: dbuser_view ,password: DBUser.Viewer ,pgbouncer: true ,roles: [dbrole_readonly] ,comment: read-only viewer  }
    pg_databases:
      - name: meta
        baseline: cmdb.sql
        comment: pigsty tde database
        schemas: [pigsty]
        extensions: [ vector, postgis, pg_tde ,pgaudit, { name: pg_stat_monitor, schema: monitor } ]
    pg_hba_rules:
      - { user: all ,db: all ,addr: intra ,auth: pwd ,title: 'everyone intranet access with password' ,order: 800 }
    pg_crontab: [ '00 01 * * * /pg/bin/pg-backup full' ] # 每天凌晨 1 点进行全量备份

    # Percona PostgreSQL TDE 内核设置
    pg_packages: [ pgtde, pgsql-common ]
    pg_libs: 'pg_tde, pgaudit, pg_stat_statements, pg_stat_monitor, auto_explain'
```

`pgtde` 软件包由 Pigsty 的 `pgsql` 仓库模块提供，此模板不再依赖旧的
`percona` 仓库模块。

保留备份时使用的主密钥。Patroni 通过 `/pg/bin/pg-tde-basebackup` 检查 `pg_tde.wal_requires_tde`，据此选择 `fetch` 或 `stream`。`pgtde` 模式已设置 `checksum-page=n`。 启用 WAL 加密时，请先保护备份仓库并配置 [**`pgbackrest_tde_wal`**](/docs/pgsql/param/#pgbackrest_tde_wal)。 [**Percona WAL 加密指南**](https://docs.percona.com/pg-tde/wal-encryption.html) · [**恢复加密备份**](https://docs.percona.com/pg-tde/how-to/restore-backups.html)


------

## 可用扩展

下表为早期 PG18 包的示例。请在目标实例 [**查询当前版本**](/docs/pgsql/kernel/#extensions)。

| 扩展名                                                                 | 版本号     | 说明                                                                                                                                                                                                                                                        |
|:--------------------------------------------------------------------|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [address_standardizer](/ext/e/address_standardizer)                 | `3.5.7` | Used to parse an address into constituent elements. Generally used to support geocoding address normalization step.                                                                                                                                       |
| [address_standardizer_data_us](/ext/e/address_standardizer_data_us) | `3.5.7` | Address Standardizer US dataset example                                                                                                                                                                                                                   |
| [pg_repack](/ext/e/pg_repack)                                       | `1.5.3` | Reorganize tables in PostgreSQL databases with minimal locks                                                                                                                                                                                              |
| [pg_stat_monitor](/ext/e/pg_stat_monitor)                           | `2.3.2` | The pg_stat_monitor is a PostgreSQL Query Performance Monitoring tool, based on PostgreSQL contrib module pg_stat_statements. pg_stat_monitor provides aggregated statistics, client information, plan details including plan, and histogram information. |
| [pg_tde](/ext/e/pg_tde)                                             | `2.2.1` | pg_tde access method                                                                                                                                                                                                                                      |
| [pgaudit](/ext/e/pgaudit)                                           | `18.0`  | provides auditing functionality                                                                                                                                                                                                                           |
| [postgis](/ext/e/postgis)                                           | `3.5.7` | PostGIS geometry and geography spatial types and functions                                                                                                                                                                                                |
| [postgis_raster](/ext/e/postgis_raster)                             | `3.5.7` | PostGIS raster types and functions                                                                                                                                                                                                                        |
| [postgis_sfcgal](/ext/e/postgis_sfcgal)                             | `3.5.7` | PostGIS SFCGAL functions                                                                                                                                                                                                                                  |
| [postgis_tiger_geocoder](/ext/e/postgis_tiger_geocoder)             | `3.5.7` | PostGIS tiger geocoder and reverse geocoder                                                                                                                                                                                                               |
| [postgis_topology](/ext/e/postgis_topology)                         | `3.5.7` | PostGIS topology spatial types and functions                                                                                                                                                                                                              |
| [set_user](/ext/e/set_user)                                         | `4.2.0` | similar to SET ROLE but with added logging                                                                                                                                                                                                                |
| [vector](/ext/e/vector)                                             | `0.8.3` | vector data type and ivfflat and hnsw access methods                                                                                                                                                                                                      |
{.full-width .wide .expand}

------

## 关键特性

- **透明数据加密**：使用 pg_tde 扩展提供静态数据加密
- **内核版本**：PG19 或 PG18，依目标平台选择。
- **企业级扩展**：包含 pgaudit、pg_stat_monitor 等企业级功能
- **完整生态**：支持 pgvector、PostGIS 等流行扩展

> **注意**：目前处于稳定阶段 - 在生产使用前请彻底评估。
