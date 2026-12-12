---
title: PGSQL Persist
weight: 4
description: 持久性指标：WAL、XID、检查点、存档、IO
---

> 持久性指标：WAL、XID、检查点、存档、IO：[Demo](https://demo.pigsty.cc/ui/d/pgsql-persist)

PGSQL Persist 仪表板关注持久性相关指标：WAL、XID、检查点、存档和 IO。

`Buffer Allocation Rate` 显示最近一分钟每秒分配的缓冲区字节数，按实例块大小换算。缺少块大小指标时按 8192 字节计算。

[![pgsql-persist](/img/panel/pgsql-persist.webp)](https://demo.pigsty.cc/ui/d/pgsql-persist)
