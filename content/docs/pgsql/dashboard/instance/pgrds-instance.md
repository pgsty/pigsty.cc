---
title: PGRDS Instance
weight: 2
description: PGSQL Instance 的 RDS 版本，专注于 PostgreSQL 本身的指标
---

> PGSQL Instance 的 RDS 版本：[Demo](https://demo.pigsty.cc/ui/d/pgrds-instance)

PGRDS Instance 是 PGSQL Instance 的 RDS 版本，专注于所有 PostgreSQL 本身的指标，适用于云数据库 RDS 监控场景。

`Buffer Allocation Rate` 按所选实例的块大小换算最近一分钟每秒分配的缓冲区字节数。缺少块大小指标时按 8192 字节计算。

[![pgrds-instance](/img/panel/pgrds-instance.webp)](https://demo.pigsty.cc/ui/d/pgrds-instance)
