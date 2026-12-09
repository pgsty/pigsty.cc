---
title: mssql
weight: 420
description: 默认使用 PostgreSQL 18 兼容的 Babelfish 内核，提供 SQL Server 协议与 T-SQL 兼容能力
icon: fa-brands fa-windows
categories: [参考]
---

`mssql` 配置模板（`conf/fork/mssql.yml`，可通过 `-c mssql` 或 `-c fork/mssql` 选择）使用 Babelfish 内核替代原生 PostgreSQL，提供 Microsoft SQL Server 线缆协议（TDS）与 T-SQL 语法兼容能力。软件仓库提供 PG17、PG18 兼容包，模板默认选择 `pg_version: 18`；具体平台的可用版本见 [**软件包清单**](/docs/repo/pgsql/)。

`./configure -c fork/mssql -v 17` 可选用 PG17。默认 PG18；两种写法（`mssql` 和 `fork/mssql`）都将所选大版本写入集群及全局清单。

从 Pigsty v4.2 以来，Babelfish 由 Pigsty 直接构建，不再使用 WiltonDB 仓库，可在所有 [支持的 Linux 平台](/docs/ref/linux) 上使用。

完整教程请参考：**[Babelfish (MSSQL) 内核使用说明](/docs/pgsql/kernel/babelfish/)**


--------

## 配置概览

- 配置名称： `mssql`
- 节点数量： 单节点
- 配置说明：Babelfish（PG18）配置模板，提供 SQL Server 协议兼容
- 适用系统：`el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- 适用架构：`x86_64`, `aarch64`
- 相关配置：[`meta`](/docs/conf/meta/)

启用方式：

```bash
./configure -c mssql [-i <primary_ip>]
```


--------

## 配置内容

源文件地址：[`pigsty/conf/fork/mssql.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/mssql.yml)

{{< include file="yaml/fork/mssql.yml" code=true lang="yaml" >}}


--------

## 配置解读

`mssql` 模板让您可以使用 SQL Server Management Studio (SSMS) 或其他 SQL Server 客户端工具连接 PostgreSQL（Babelfish 协议层）。

**关键特性**：
- 使用 TDS 协议（端口 1433），兼容 SQL Server 客户端
- 支持 T-SQL 语法，迁移成本低
- 保留 PostgreSQL 的 ACID 特性和扩展生态（当前模板底层为 PG18）
- 支持 `multi-db` 和 `single-db` 两种迁移模式
- 默认包组为 `babelfish + pgsql-common + sqlcmd`
- 默认创建扩展：`uuid-ossp`、`babelfishpg_common`、`babelfishpg_tsql`、`babelfishpg_tds`、`babelfishpg_money`
- v4.2.0 起支持主流平台全覆盖（EL8/9/10、Debian 12/13、Ubuntu 22/24/26；`x86_64` / `aarch64`）

**连接方式**：

```bash
# 使用 sqlcmd 命令行工具
sqlcmd -S 10.10.10.10,1433 -U dbuser_mssql -P DBUser.MSSQL -d mssql

# 使用 SSMS 或 Azure Data Studio
# Server: 10.10.10.10,1433
# Authentication: SQL Server Authentication
# Login: dbuser_mssql
# Password: DBUser.MSSQL
```

**适用场景**：
- 从 SQL Server 迁移到 PostgreSQL
- 需要同时支持 SQL Server 和 PostgreSQL 客户端的应用
- 希望利用 PostgreSQL 生态同时保持 T-SQL 兼容性

**注意事项**：
- 默认模板使用 PostgreSQL 18 兼容内核；切换版本后，部署前检查生成清单中的 `pg_version` 与软件包支持范围
- 默认迁移模式为 `multi-db`（`babelfishpg_tsql.migration_mode`），可按需改为 `single-db`
- 部分 T-SQL 语法可能存在兼容性差异，请参考 Babelfish 兼容性文档
- `mssql` 库的本机与内网 TDS 连接匹配顺序为 520、525 的 `md5` 规则。普通连接按各自匹配的 HBA 规则认证，模板还提供顺序为 800 的内网 `md5` 规则。
