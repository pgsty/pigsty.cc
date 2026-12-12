---
title: PGSQL Service
weight: 5
description: 关注 PGSQL 集群服务、代理、路由和负载均衡
---

> 关注 PGSQL 集群服务、代理、路由和负载均衡：[Demo](https://demo.pigsty.cc/ui/d/pgsql-service)

PGSQL Service 仪表板关注 PGSQL 集群的服务、代理、路由和负载均衡状态。

按服务查看所有代理上的会话数和 `UP` 路由数，再按代理或后端检查所选服务。多个代理指向同一个后端时，每个代理上可用的路由都会计数，因此路由数可能大于后端实例数。

[![pgsql-service](/img/panel/pgsql-service.webp)](https://demo.pigsty.cc/ui/d/pgsql-service)
