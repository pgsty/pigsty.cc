---
title: 扩展插件
weight: 2100
description: 利用 PostgreSQL 扩展的协同超能力
icon: fas fa-puzzle-piece
module: [PGSQL]
categories: [参考]
---

Pigsty 提供 [**{{< param pgext_count >}} 个已打包扩展**](/ext/list/)，覆盖时序、地理、向量、全文检索、分析、特性增强等 16 大类别。其中 73 个随 PostgreSQL contrib 提供，其余扩展对应 466 个独立包族。同一个包可以包含多个扩展。

PGEXT 1.11.2 目录中，629 个扩展标注支持 PG18，563 个标注支持 PG19。安装前请核对 [**操作系统与架构**](/ext/os/) 和 [**目标大版本的包矩阵**](https://pgext.cloud/matrix)。

独立发行的 [**PIG 1.14.1**](https://pig.pgsty.com/zh/release/pig-1.14.1/) 内嵌同一份打包目录。新增的 `pg_pinecone` 0.15.0 依赖 `vector`，支持 PG17–19。本机若有缓存，请先备份自定义目录，再用 `pig ext reload` 刷新。运行 `pig ext avail` 可查看当前平台的可用包。

在 Pigsty 中使用扩展涉及四个核心步骤：[**下载**](/docs/pgsql/ext/download)、[**安装**](/docs/pgsql/ext/install)、[**配置/加载**](/docs/pgsql/ext/config) 与 [**启用**](/docs/pgsql/ext/create)。

```yaml
pg-meta:
  hosts: { 10.10.10.10: { pg_seq: 1, pg_role: primary } }
  vars:
    pg_cluster: pg-meta
    pg_databases:
      - name: meta
        extensions: [ postgis, timescaledb, vector ]   # 启用：在数据库中创建扩展
    pg_libs: 'timescaledb, pg_stat_statements, auto_explain' # 配置：预加载扩展库
    pg_extensions: [ postgis, timescaledb, pgvector ]  # 安装：安装扩展软件包
```

![Pigsty PostgreSQL 扩展生态](/img/pigsty/ecosystem.png)
