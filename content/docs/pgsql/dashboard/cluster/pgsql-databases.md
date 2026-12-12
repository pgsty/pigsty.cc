---
title: PGSQL Databases
weight: 6
description: 关注所有实例的数据库 CRUD、慢查询和表统计信息
---

> 关注所有实例的数据库 CRUD、慢查询和表统计信息：[Demo](https://demo.pigsty.cc/ui/d/pgsql-databases)

PGSQL Databases 仪表板关注集群中所有实例的数据库 CRUD、慢查询和表统计信息。

`Rows Modified` 显示所选数据库在主库上的每秒插入、更新、删除行数。`TPS` 按实例统计每秒提交和回滚的事务总数。两者都取最近五分钟的平均速率。最长活跃事务只统计 `active` 状态，锁数量按锁模式汇总。

[![pgsql-databases](/img/panel/pgsql-database.webp)](https://demo.pigsty.cc/ui/d/pgsql-databases)
