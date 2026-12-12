---
title: PGCAT Query
weight: 7
description: 直接从数据库目录获取的单类查询的详细信息
---

> 直接从数据库目录获取的单类查询的详细信息：[Demo](https://demo.pigsty.cc/ui/d/pgcat-query)

PGCAT Query 仪表板展示直接从数据库系统目录获取的单类查询的详细信息，包括 SQL 和统计信息。

`Statement Detail` 在当前数据库中按查询 ID 查找 `pg_stat_statements` 记录，按平均执行时间降序列出最多 100 条。同一查询由多个用户执行时，可能返回多条记录。

[![pgcat-query](/img/panel/pgcat-query.webp)](https://demo.pigsty.cc/ui/d/pgcat-query)
