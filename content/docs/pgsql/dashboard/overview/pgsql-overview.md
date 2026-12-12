---
title: PGSQL Overview
weight: 1
description: PGSQL 模块的主仪表板
---

> PGSQL 模块的主仪表板：[Demo](https://demo.pigsty.cc/ui/d/pgsql-overview)

PGSQL Overview 是 PostgreSQL 模块的主仪表板，提供整个 PGSQL 模块的全局概览视图。

`Instances by Component` 分别显示 PostgreSQL、PgBouncer、Patroni、采集器和 VIP 探测状态。深红色表示对应检查失败。PgBouncer 排队指标取各集群等待客户端数的最大值，无数据表示未采集到业务连接池样本。

[![pgsql-overview](/img/panel/pgsql-overview.webp)](https://demo.pigsty.cc/ui/d/pgsql-overview)
