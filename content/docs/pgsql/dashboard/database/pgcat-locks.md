---
title: PGCAT Locks
weight: 8
description: 直接从数据库目录获取的关于活动与锁等待的信息
---

> 直接从数据库目录获取的关于活动与锁等待的信息：[Demo](https://demo.pigsty.cc/ui/d/pgcat-locks)

PGCAT Locks 仪表板展示直接从数据库系统目录获取的关于活动与锁等待的信息。

在锁等待表中，`Block By` 列出阻塞当前会话的进程，`Block N` 表示当前会话阻塞了多少个会话。最近 100 条等待采样与最近一秒的采样来自整个实例。历史记录不含数据库标识，点击查询链接只会在当前选中的数据库中查找。

[![pgcat-locks](/img/panel/pgcat-locks.webp)](https://demo.pigsty.cc/ui/d/pgcat-locks)
