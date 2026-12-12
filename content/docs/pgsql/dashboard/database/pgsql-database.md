---
title: PGSQL Database
weight: 1
description: 单个 PGSQL 数据库的主仪表板
---

> 单个 PGSQL 数据库的主仪表板：[Demo](https://demo.pigsty.cc/ui/d/pgsql-database)

PGSQL Database 是单个 PostgreSQL 数据库的主仪表板，提供数据库级别的核心指标概览。

`Query RT (1m)` 对比最近一分钟内每次调用的平均执行时间、PgBouncer 平均查询时间和 PostgreSQL 每笔已提交事务的平均活跃时间。`Blocks Access (1h)` 按查询汇总最近一小时读取和命中的共享块，单位为字节。

[![pgsql-database](/img/panel/pgsql-database.webp)](https://demo.pigsty.cc/ui/d/pgsql-database)
