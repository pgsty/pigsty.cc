---
title: PGSQL Alert
weight: 2
description: PGSQL 的全局关键指标和警报事件
---

> PGSQL 的全局关键指标和警报事件：[Demo](https://demo.pigsty.cc/ui/d/pgsql-alert)

PGSQL Alert 仪表板展示 PGSQL 全局核心指标总览与告警事件一览。

告警计数取所选时间范围结束时的 `Firing` 和 `Pending` 数量。按名称和级别分组的列表只显示当时仍在触发的告警，已恢复的告警可在历史图中查看。

`PgbouncerQuerySlow` 按数据库显示最近一分钟的平均查询耗时。该均值连续三分钟超过 16 毫秒时触发 `WARN` 告警。

[![pgsql-alert](/img/panel/pgsql-alert.webp)](https://demo.pigsty.cc/ui/d/pgsql-alert)
