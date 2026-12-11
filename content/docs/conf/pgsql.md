---
title: pgsql
weight: 410
description: 原生 PostgreSQL 内核，默认 PG18，可从稳定仓库安装 PG19
icon: fa-brands fa-linux
categories: [参考]
---

`fork/pgsql` 使用原生 PostgreSQL，默认大版本为 18。EL8 的包别名覆盖 PG15–18，其余受支持的平台覆盖 PG15–19。PG19 单节点示例见 [**`pg19`**](/docs/conf/pg19/)。


--------

## 配置概览

- 配置名称： `pgsql`（显式路径：`fork/pgsql`）
- 节点数量： 单节点
- 配置说明：原生 PostgreSQL 内核配置模板
- 适用系统：`el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- 适用架构：`x86_64`, `aarch64`
- 相关配置：[`meta`](/docs/conf/meta/)

启用方式：

```bash
./configure -c pgsql [-i <primary_ip>]
```

如需指定非默认 PostgreSQL 版本（如 16）：

```bash
./configure -c pgsql -v 16
```


--------

## 配置内容

源文件地址：[`pigsty/conf/fork/pgsql.yml`](https://github.com/pgsty/pigsty/blob/main/conf/fork/pgsql.yml)

{{< include file="yaml/fork/pgsql.yml" code=true lang="yaml" >}}


--------

## 配置解读

`pgsql` 模板是 Pigsty 的 **标准内核配置**，使用社区原生 PostgreSQL。

**版本支持**：
- PostgreSQL 18（默认）
- PostgreSQL 17、16、15（因模板启用了 `timescaledb`，不直接支持 PG 19；PostgreSQL 19 请使用 [`pg19`](/docs/conf/pg19/) 模板 `./configure -c pg19`）

**适用场景**：
- 需要使用原生 PostgreSQL 内核与常用扩展（`postgis`、`timescaledb`、`pgvector`、`pg_wait_sampling`）
- 需要最广泛的扩展支持
- 与 `fork/` 下其他数据库内核模板对照测试或部署标准环境

**与 `meta` 的区别**：
- `fork/pgsql` 安装并预加载 `timescaledb` 与 `pg_wait_sampling`（`pg_libs` 包含 `timescaledb, pg_stat_statements, auto_explain, pg_wait_sampling`），并在 `meta` 数据库中创建 `timescaledb`；`meta` 仅默认安装 `postgis` 与 `pgvector`
- 受 `timescaledb` 兼容性限制，`fork/pgsql` 支持 PostgreSQL 15–18，不支持 PG 19（PG 19 请使用 [`pg19`](/docs/conf/pg19/) 模板）
- `fork/pgsql` 省略了 `meta` 中的 `app`（Docker / pgAdmin）分组与额外演示默认项，聚焦原生内核基础配置
