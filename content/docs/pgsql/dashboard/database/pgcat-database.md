---
title: PGCAT Database
weight: 2
description: 直接从数据库目录获取的数据库信息
---

> 直接从数据库目录获取的数据库信息：[Demo](https://demo.pigsty.cc/ui/d/pgcat-database)

PGCAT Database 仪表板展示直接从数据库系统目录获取的数据库信息。

`Activity` 和锁列表只显示连接到当前数据库的会话。`Blocked by` 列出阻塞当前会话的进程，`Block N` 显示当前会话阻塞的会话数。SQL 排行榜也限定在当前数据库，每个列表最多显示 100 条记录。

[![pgcat-database](/img/panel/pgcat-database.webp)](https://demo.pigsty.cc/ui/d/pgcat-database)
