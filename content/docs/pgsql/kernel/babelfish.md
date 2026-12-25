---
title: Babelfish
weight: 2104
description: 使用 Babelfish 提供 SQL Server 协议与 T-SQL 兼容能力，了解部署模板与各内核包的版本
icon: fab fa-microsoft
module: [PGSQL]
categories: [概念]
---

[Babelfish](https://babelfishpg.org/) 是一个提供 MS SQL Server 线缆协议兼容性的内核分支 + 扩展，由 AWS 开源。

--------

## 概览

Pigsty 允许您使用 `mssql` 模式部署 Babelfish 内核，在 PostgreSQL 上提供：

- SQL Server 线缆协议兼容（TDS 协议，`1433` 端口）
- T-SQL 语法兼容
- 与 Pigsty 现有能力（高可用、备份、监控、IaC）统一集成

EL10 和 Debian 13 的仓库提供 Babelfish 5.7.0（PostgreSQL 17.11）、6.2.0（18.6）以及预发布的 7.0.0-alpha1（19.0）。 [**完整版本字符串**](/docs/pgsql/kernel/#babelfish) · [**Babelfish 6.1.0 中文手册**](https://doc.pg.center/babelfish/zh/v6/)

`fork/mssql` 模板支持 PG17 和 PG18，默认选用 PG18。使用 `./configure -c fork/mssql -v 17` 可生成 PG17 配置。其他平台的包见 [**软件包清单**](/docs/repo/pgsql/)。


--------

## 快速开始

使用 Pigsty 内置的 [`fork/mssql`](/docs/conf/mssql/) 配置模板（[`conf/fork/mssql.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/mssql.yml)，`-c mssql` 与 `-c fork/mssql` 等价）：

```bash
./configure -c fork/mssql
./deploy.yml
```

部署完成后可直接使用 SQL Server 客户端连接：

```bash
sqlcmd -S <ip>,1433 -U dbuser_mssql -P DBUser.MSSQL -d mssql
```


--------

## 关键配置

`mssql` 模板中的核心参数如下：

```yaml
pg_mode: mssql
pg_version: 18
pg_packages: [ babelfish, pgsql-common, sqlcmd ]
pg_libs: 'babelfishpg_tds, pg_stat_statements, auto_explain'

pg_databases:
  - name: mssql
    baseline: mssql.sql
    extensions:
      - { name: uuid-ossp }
      - { name: babelfishpg_common }
      - { name: babelfishpg_tsql }
      - { name: babelfishpg_tds }
      - { name: babelfishpg_money }
    parameters: { 'babelfishpg_tsql.migration_mode': 'multi-db' }

pg_hba_rules:
  - { user: all, db: mssql, addr: localhost, auth: md5, order: 520 }
  - { user: all, db: mssql, addr: intra, auth: md5, order: 525 }
  - { user: all, db: all, addr: intra, auth: md5, order: 800 }

pg_default_services:
  - { name: primary, port: 5433, dest: 1433 }
  - { name: replica, port: 5434, dest: 1433 }
```


--------

## 连接与端口

Babelfish 集群会同时提供两类访问：

- PostgreSQL 协议：`5432`
- SQL Server 协议（TDS）：`1433`

通过 Pigsty 服务抽象，还可使用：

- `5433` 固定路由到主库 `1433`
- `5434` 路由到可读节点 `1433`

```bash
# 主库写入
sqlcmd -S <任意节点IP>,5433 -U dbuser_mssql -P DBUser.MSSQL

# 读库查询
sqlcmd -S <任意节点IP>,5434 -U dbuser_mssql -P DBUser.MSSQL
```


--------

## 注意事项

- 本机与内网的 TDS 客户端连接 `mssql` 时可匹配顺序为 520、525 的 `md5` 规则。演示模板还保留了顺序为 800 的内网通用规则。
- 默认迁移模式为 `multi-db`，如需 `single-db` 可修改 `babelfishpg_tsql.migration_mode`。
- 并非所有原生 PostgreSQL 扩展都可直接在 Babelfish 内核使用；请以包可用性与兼容性测试为准。
- 生产环境请收紧 HBA 与网络暴露策略，不要沿用演示级开放配置。


--------

## 相关文档

- [`mssql` 配置模板](/docs/conf/mssql/)
- [PGSQL 内核模式说明](/docs/pgsql/config/kernel/)
- [SQL Server 官方 `sqlcmd` 文档](https://learn.microsoft.com/en-us/sql/tools/sqlcmd/sqlcmd-utility)


--------

## 可用扩展

下表列出 PG18 的 Babelfish 6.2.0 包捆绑的四个扩展。可在目标实例上 [**查询已安装的扩展版本**](/docs/pgsql/kernel/#extensions)。

| 扩展名                                             | 版本号     | 说明                            |
|:------------------------------------------------|:--------|:------------------------------|
| [babelfishpg_common](/ext/e/babelfishpg_common) | `6.2.0` | Transact SQL Datatype Support |
| [babelfishpg_money](/ext/e/babelfishpg_money)   | `1.1.0` | babelfishpg_money             |
| [babelfishpg_tds](/ext/e/babelfishpg_tds)       | `1.0.0` | TDS protocol extension        |
| [babelfishpg_tsql](/ext/e/babelfishpg_tsql)     | `6.2.0` | Transact SQL compatibility    |
{.full-width}
