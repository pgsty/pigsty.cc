---
title: 扩展插件
weight: 2100
description: 利用 PostgreSQL 扩展的协同超能力
icon: fas fa-puzzle-piece
module: [PGSQL]
categories: [参考]
---

[**PIG 1.14.1**](https://pig.pgsty.com/zh/release/pig-1.14.1/) 的内嵌目录共有 **637** 项，其中 **629** 项标注支持 PG18，**563** 项标注支持 PG19。新增的 `pg_pinecone` 0.15.0 依赖 `vector`，支持 PG17–19。请用 `pig ext avail` 核对目标系统与架构的可用性。

在 [**扩展目录**](/ext/list/) 中可以按类别查找扩展。单个软件包可能提供多个扩展。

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
