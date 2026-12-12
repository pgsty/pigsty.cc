---
title: PGSQL Query
weight: 6
description: 单类查询的详细信息（QPS/RT）
---

> 单类查询的详细信息：[Demo](https://demo.pigsty.cc/ui/d/pgsql-query)

PGSQL Query 展示单类查询的每秒调用次数（QPS）和响应时间。

`Query Response Time (1m)` 以一分钟为窗口，对比单次查询平均执行时间、PgBouncer 平均查询时间和 PostgreSQL 每笔已提交事务的平均活跃时间。

共享块按实例实际块大小换算为字节。`per Call` 表示每次调用的平均字节数，`per Second` 表示每秒字节数。读写对比图将写入画在零轴下方，命中与弄脏对比图将弄脏的字节数画在零轴下方。`Shared Block Access (1h)` 合计一小时内读取与命中的字节数。

[![pgsql-query](/img/panel/pgsql-query.webp)](https://demo.pigsty.cc/ui/d/pgsql-query)
