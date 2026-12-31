---
title: 扩展插件
weight: 2100
description: 利用 PostgreSQL 扩展的协同超能力
icon: fas fa-puzzle-piece
module: [PGSQL]
categories: [参考]
---

Pigsty 的 [**打包目录**](/ext/list/) 收录 {{< param pgext_count >}} 个扩展，覆盖时序、地理、向量、全文检索、分析等 16 大类别。其中 73 个随 PostgreSQL contrib 提供，其余扩展对应 467 个独立包族。同一个包可以包含多个扩展。

[**PGEXT 1.12.0**](https://github.com/pgsty/pgext/releases/tag/v1.12.0) 中，630 个扩展标注支持 PG 18，565 个标注支持 PG 19。安装前请核对 [**操作系统与架构**](/ext/os/) 和 [**目标大版本的包矩阵**](https://pgext.cloud/zh/matrix)，用 `pig ext avail` 查看当前平台的可用包。

[**PIG 1.15.0**](https://pig.pgsty.com/zh/release/pig-1.15.0/) 内嵌 638 条目录记录，新增 [`kyber` 0.3.0](https://doc.pgext.cloud/zh/e/kyber/)。如需刷新本地缓存，请先备份自定义目录，再运行 `pig ext reload`。

`pig install` 会优先使用指定或检测到的 PostgreSQL 大版本。新主机未检测到 PostgreSQL 时默认选用 PG 19，EL 8 和 Babelfish 自动选择的上限为 PG 18。为 PG 18 集群安装扩展时，请 [**显式指定版本**](https://pig.pgsty.com/zh/ext/#select-a-postgresql-installation)，例如 `pig install pgvector -v 18`。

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
