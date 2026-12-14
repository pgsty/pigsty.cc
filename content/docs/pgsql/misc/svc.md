---
title: 服务/接入
weight: 1403
description: 分离读写操作，正确路由流量，稳定可靠地交付 PostgreSQL 集群提供的能力。
icon: fa-solid fa-arrow-down-up-across-line
module: [PGSQL]
categories: [参考]
---

> 分离读写操作，正确路由流量，稳定可靠地交付 PostgreSQL 集群提供的能力。

[服务](#服务概述) 是一种抽象：它是数据库集群对外提供能力的形式，并封装了底层集群的细节。

服务对于生产环境中的 [稳定接入](#接入服务) 至关重要，在 [高可用](/docs/concept/ha) 集群自动故障时方显其价值，[单机用户](#单机用户) 通常不需要操心这个概念。


---------------

## 单机用户

“服务” 的概念是给生产环境用的，个人用户/单机集群可以不折腾，直接拿实例名/IP 地址访问数据库。

例如，Pigsty 默认的单节点 `pg-meta`.`meta` 数据库，就可以直接用下面三个不同的用户连接上去。

```bash
psql postgres://dbuser_dba:DBUser.DBA@10.10.10.10/meta     # 直接用 DBA 超级用户连上去
psql postgres://dbuser_meta:DBUser.Meta@10.10.10.10/meta   # 用默认的业务管理员用户连上去
psql postgres://dbuser_view:DBUser.Viewer@pg-meta/meta     # 用默认的只读用户走实例域名连上去
```


---------------

## 服务概述

在真实世界生产环境中，我们会使用基于复制的主从数据库集群。集群中有且仅有一个实例作为领导者（[主库](/docs/pgsql/config/cluster#读写主库)）可以接受写入。
而其他实例（[从库](/docs/pgsql/config/cluster#只读从库)）则会持续从集群领导者获取变更日志，与领导者保持一致。同时，从库还可以承载只读请求，在读多写少的场景下可以显著分担主库的负担，
因此对集群的写入请求与只读请求进行区分，是一种十分常见的实践。

此外对于高频短连接的生产环境，我们还会通过连接池中间件（Pgbouncer）对请求进行池化，减少连接与后端进程的创建开销。但对于 ETL 与变更执行等场景，我们又需要绕过连接池，直接访问数据库。
同时，高可用集群在故障时会出现故障切换（Failover），故障切换会导致集群的领导者出现变更。因此高可用的数据库方案要求写入流量可以自动适配集群的领导者变化。
这些不同的访问需求（读写分离，池化与直连，故障切换自动适配）最终抽象出 **服务** （Service）的概念。

通常来说，数据库集群都必须提供这种最基础的服务：

- **读写服务（primary）**：可以读写数据库

对于生产数据库集群，至少应当提供这两种服务：

- **读写服务（primary）**：写入数据：只能由主库所承载。
- **只读服务（replica）** 承载读流量，默认也允许主库通过健康检查。

此外，根据具体的业务场景，可能还会有其他的服务，例如：

- **默认直连服务（default）**：允许（管理）用户，绕过连接池直接访问数据库的服务
- **离线从库服务（offline）** 用于 ETL 与分析查询，优先直连指定的健康从库。
- **同步从库服务（standby）** 可按需定义，优先将查询路由到 [同步备库](/docs/pgsql/config/cluster#同步备库)。
- **延迟从库服务（delayed）**：访问同一个集群在一段时间之前的旧数据，由 [延迟从库](/docs/pgsql/config/cluster#延迟集群) 来处理



---------------

## 默认服务

Pigsty 默认为每个 PostgreSQL 数据库集群提供四种不同的服务，以下是默认服务及其定义：

| 服务                    | 端口   | 描述                    |
|-----------------------|------|-----------------------|
| [primary](#primary服务) | 5433 | 生产读写，连接到主库连接池（6432）   |
| [replica](#replica服务) | 5434 | 读流量，连接到可读节点的连接池（6432） |
| [default](#default服务) | 5436 | 管理，ETL 写入，直接访问主库（5432） |
| [offline](#offline服务) | 5438 | 离线查询，直接访问合格的从库（5432） |
{.full-width}

在默认的单节点 `pg-meta` 集群中，`5433` 和 `5434` 都通向主库的连接池，`5436` 直连主库。**`5438` 没有可用后端**，因为集群里没有从库。

以下示例使用 [`ha/full`](/docs/conf/full/) 中的三节点 `pg-test` 集群，假定域名已解析，并已通过 `PGUSER` 等方式指定有相应权限的用户。

```bash
psql -h pg-test -p 5433 -d test  # 读写，经过主库连接池
psql -h pg-test -p 5434 -d test  # 读流量，默认经过连接池
psql -h pg-test -p 5436 -d test  # 管理与批量写入，直连主库
psql -h pg-test -p 5438 -d test  # 离线查询，优先直连 pg-test-3
```

从示例集群 [架构图](/docs/concept/arch/pgsql) 上可以看出这四种服务的工作方式：

[![pigsty-ha.png](/img/pigsty/ha.png)](/docs/concept/ha)

集群域名的目标由 [`pg_dns_target`](/docs/pgsql/param#pg_dns_target) 决定。默认的 `auto` 在启用 L2 VIP 时指向 VIP，否则指向清单主实例的 IP。`ha/full` 为 `pg-test` 配置了 VIP `10.10.10.3`。



---------------

## 服务实现

在 Pigsty 中，服务使用 [节点](/docs/node) 上的 [haproxy](/docs/node/param#haproxy) 来实现，通过主机节点上的不同端口进行区分。

Pigsty 所纳管的每个节点上都默认启用了 Haproxy 以对外暴露服务，而数据库节点也不例外。
集群中的节点尽管从数据库的视角来看有主从之分，但从服务的视角来看，每个节点都是相同的：
这意味着即使您访问的是从库节点，只要使用正确的服务端口，就依然可以使用到主库读写的服务。
这样的设计可以屏蔽复杂度：所以您只要可以访问 PostgreSQL 集群上的任意一个实例，就可以完整的访问到所有服务。


这样的设计类似于 Kubernetes 中的 NodePort 服务，同样在 Pigsty 中，每一个服务都包括以下两个核心要素：

1. 通过 NodePort 暴露的访问端点（端口号，从哪访问？）
2. 通过 Selectors 选择的目标实例（实例列表，谁来承载？）

Pigsty 的服务交付边界止步于集群的 HAProxy，用户可以用各种手段访问这些负载均衡器，请参考 [接入服务](#接入服务)。

所有的服务都通过配置文件进行声明，例如，PostgreSQL 默认服务就是由 [`pg_default_services`](/docs/pgsql/param#pg_default_services) 参数所定义的：

```yaml
pg_default_services:
- { name: primary ,port: 5433 ,dest: default  ,check: /primary   ,selector: "[]" }
- { name: replica ,port: 5434 ,dest: default  ,check: /read-only ,selector: "[]" , backup: "[? pg_role == `primary` || pg_role == `offline` ]" }
- { name: default ,port: 5436 ,dest: postgres ,check: /primary   ,selector: "[]" }
- { name: offline ,port: 5438 ,dest: postgres ,check: /replica   ,selector: "[? pg_role == `offline` || pg_offline_query ]" , backup: "[? pg_role == `replica` && !pg_offline_query]"}
```

您也可以在 [`pg_services`](/docs/pgsql/param#pg_services) 中定义额外的服务，参数 `pg_default_services` 与 `pg_services` 都是由 [服务定义](#定义服务) 对象组成的数组。


---------------

## 定义服务

Pigsty 允许您定义自己的服务：

- [`pg_default_services`](/docs/pgsql/param#pg_default_services)：所有 PostgreSQL 集群统一对外暴露的服务，默认有四个。
- [`pg_services`](/docs/pgsql/param#pg_services)：额外的 PostgreSQL 服务，可以视需求在全局或集群级别定义。
- [`haproxy_services`](/docs/node/param#haproxy_services)：直接定制 HAProxy 服务内容，可以用于其他组件的接入

对于 PostgreSQL 集群来说，通常只需要关注前两者即可。
每一条服务定义都会在所有相关 HAProxy 实例的配置目录下生成一个新的配置文件：[`/etc/haproxy/conf.d/<pg_cluster>-<service>.cfg`](https://github.com/pgsty/pigsty/blob/main/roles/pgsql/templates/service.cfg)
下面的 `standby` 服务优先使用同步备库，并允许主库作为备用后端。可将这条记录加入 [`pg_services`](/docs/pgsql/param#pg_services)。

```yaml
- name: standby                   # 必选，服务名称，最终的 svc 名称会使用 `pg_cluster` 作为前缀，例如：pg-meta-standby
  port: 5435                      # 必选，暴露的服务端口（作为 kubernetes 服务节点端口模式）
  ip: "*"                         # 可选，服务绑定的 IP 地址，默认情况下为所有 IP 地址
  selector: "[]"                  # 必选，服务成员选择器，使用 JMESPath 来筛选配置清单
  backup: "[? pg_role == `primary`]"  # 将清单中标为 primary 的实例列为备用后端
  dest: default                   # 可选，目标端口，default|postgres|pgbouncer|<port_number>，默认为 'default'，即由 pg_default_service_dest 决定
  check: /read-only-sync          # 允许同步备库和主库，若只允许同步备库则使用 /sync
  maxconn: 5000                   # 可选，允许的前端连接最大数，默认为5000
  balance: roundrobin             # 可选，haproxy 负载均衡算法（默认为 roundrobin，其他选项：leastconn）
  options: 'inter 2s fastinter 1s downinter 2s rise 3 fall 3 on-marked-down shutdown-sessions slowstart 30s maxconn 3000 maxqueue 128 weight 100'
```

而上面的服务定义，在样例的三节点 `pg-test` 上将会被转换为 HAProxy 配置文件 `/etc/haproxy/conf.d/pg-test-standby.cfg`：

```text
#---------------------------------------------------------------------
# service: pg-test-standby @ 10.10.10.11:5435
#---------------------------------------------------------------------
# service instances 10.10.10.11, 10.10.10.13, 10.10.10.12
# service backups   10.10.10.11
listen pg-test-standby
    bind *:5435            # <--- 绑定了所有IP地址上的 5435 端口
    mode tcp               # <--- 负载均衡器工作在 TCP 协议上
    maxconn 5000           # <--- 最大连接数为 5000，可按需调大
    balance roundrobin     # <--- 负载均衡算法为 rr 轮询，还可以使用 leastconn 
    option httpchk         # <--- 启用 HTTP 健康检查
    option http-keep-alive # <--- 保持HTTP连接
    http-check send meth OPTIONS uri /read-only-sync
    http-check expect status 200             # <---- 健康检查返回代码 200 代表正常
    default-server inter 2s fastinter 1s downinter 2s rise 3 fall 3 on-marked-down shutdown-sessions slowstart 30s maxconn 3000 maxqueue 128 weight 100
    # 健康检查只放行主库和同步备库
    server pg-test-1 10.10.10.11:6432 check port 8008 weight 100 backup
    server pg-test-3 10.10.10.13:6432 check port 8008 weight 100
    server pg-test-2 10.10.10.12:6432 check port 8008 weight 100
```

`selector: "[]"` 把三个实例都写入 HAProxy 配置。初始拓扑下，`pg-test-1` 带有 `backup` 标记，因此先使用通过检查的同步备库。没有合格的非备用后端时，仍可使用通过检查的主库。

[Patroni 健康检查](https://patroni.readthedocs.io/en/latest/rest_api.html#health-check-endpoints) 中，`/sync` 只接受同步备库，`/read-only-sync` 还接受主库。同步备库收到 WAL 后可能尚未完成回放。要求立即读到刚提交的变更时，可在主库上读取。


---------------

## Primary服务

Primary 服务可能是生产环境中最关键的服务，它在 5433 端口提供对数据库集群的读写能力，服务定义如下：

```yaml
- { name: primary ,port: 5433 ,dest: default  ,check: /primary   ,selector: "[]" }
```

- 选择器参数 `selector: "[]"` 意味着所有集群成员都将被包括在 Primary 服务中
- 但只有主库能够通过健康检查（`check: /primary`），实际承载 Primary 服务的流量。
- 目的地参数 `dest: default` 意味着 Primary 服务的目的地受到 [`pg_default_service_dest`](/docs/pgsql/param#pg_default_service_dest) 参数的影响
- `dest` 默认值 `default` 会被替换为 `pg_default_service_dest` 的值，默认为 `pgbouncer`。
- 默认情况下 Primary 服务的目的地默认是主库上的连接池，也就是由 [`pgbouncer_port`](/docs/pgsql/param#pgbouncer_port) 指定的端口，默认为 6432

如果 `pg_default_service_dest` 的值为 `postgres`，那么 primary 服务的目的地就会绕过连接池，直接使用 PostgreSQL 数据库的端口（[`pg_port`](/docs/pgsql/param#pg_port)，默认值 5432），对于一些不希望使用连接池的场景，这个参数非常实用。

> [!DETAILS]- 示例：pg-test-primary 的 haproxy 配置
> ```text
> listen pg-test-primary
>     bind *:5433         # <--- primary 服务默认使用 5433 端口
>     mode tcp
>     maxconn 5000
>     balance roundrobin
>     option httpchk
>     option http-keep-alive
>     http-check send meth OPTIONS uri /primary # <--- primary 服务默认使用 Patroni RestAPI /primary 健康检查
>     http-check expect status 200
>     default-server inter 2s fastinter 1s downinter 2s rise 3 fall 3 on-marked-down shutdown-sessions slowstart 30s maxconn 3000 maxqueue 128 weight 100
>     # servers
>     server pg-test-1 10.10.10.11:6432 check port 8008 weight 100
>     server pg-test-3 10.10.10.13:6432 check port 8008 weight 100
>     server pg-test-2 10.10.10.12:6432 check port 8008 weight 100
> ```

Patroni 的 `/primary` 检查要求 PostgreSQL 处于主库角色，且 Patroni 持有领导者锁。故障切换期间可能暂时没有合格后端。HAProxy 按健康检查结果转发新连接，客户端需要在连接中断后重连。防止双主还取决于 [高可用机制](/docs/concept/ha) 和故障节点隔离。




---------------

## Replica服务

Replica 服务在生产环境中的重要性仅次于 Primary 服务，它在 5434 端口提供对数据库集群的只读能力，服务定义如下：

```yaml
- { name: replica ,port: 5434 ,dest: default  ,check: /read-only ,selector: "[]" , backup: "[? pg_role == `primary` || pg_role == `offline` ]" }
```

- `selector: "[]"` 选中所有成员。清单中的 `primary` 和 [`offline`](/docs/pgsql/config/cluster#离线从库) 实例标为 `backup`，仅在没有合格的非备用后端时参与路由。
- `/read-only` 允许主库及符合条件的副本通过检查。HAProxy 使用 [`pg_default_service_dest`](/docs/pgsql/param#pg_default_service_dest) 指定的后端，默认为 PgBouncer（`6432`）。

> [!DETAILS]- 示例：pg-test-replica 的 haproxy 配置
> ```ini
> listen pg-test-replica
>     bind *:5434
>     mode tcp
>     maxconn 5000
>     balance roundrobin
>     option httpchk
>     option http-keep-alive
>     http-check send meth OPTIONS uri /read-only
>     http-check expect status 200
>     default-server inter 2s fastinter 1s downinter 2s rise 3 fall 3 on-marked-down shutdown-sessions slowstart 30s maxconn 3000 maxqueue 128 weight 100
>     # servers
>     server pg-test-1 10.10.10.11:6432 check port 8008 weight 100 backup
>     server pg-test-3 10.10.10.13:6432 check port 8008 weight 100
>     server pg-test-2 10.10.10.12:6432 check port 8008 weight 100
> ```

**`5434` 不强制只读。** 以一主一从为例，初始主库标为 `backup`，正常情况下流量走从库。若从库被提升为主库，Patroni 的健康检查会随之变化，但 HAProxy 配置中的 `backup` 标记会保留。新主库仍可能优先承担读流量。

需要限制写入时，请为客户端分配只读权限。若只允许连接从库，可通过 [`pg_services`](/docs/pgsql/param/#pg_services) 另建使用 `check: /replica` 的服务，并考虑没有合格从库时的连接失败。



---------------

### Default服务

Default 服务在 5436 端口上提供服务，它是 Primary 服务的变体。

Default 服务总是绕过连接池直接连到主库上的 PostgreSQL，这对于管理连接、ETL 写入、CDC 数据变更捕获等都很有用。

```yaml
- { name: default ,port: 5436 ,dest: postgres ,check: /primary   ,selector: "[]" }
```

如果 `pg_default_service_dest` 被修改为 `postgres`，那么可以说 Default 服务除了端口和名称内容之外，与 Primary 服务是完全等价的。在这种情况下，您可以考虑将 Default 从默认服务中剔除。

> [!DETAILS]- 示例：pg-test-default 的 haproxy 配置
> ```ini
> listen pg-test-default
>     bind *:5436         # <--- 除了监听端口/目标端口和服务名，其他配置和 primary 服务一模一样
>     mode tcp
>     maxconn 5000
>     balance roundrobin
>     option httpchk
>     option http-keep-alive
>     http-check send meth OPTIONS uri /primary
>     http-check expect status 200
>     default-server inter 2s fastinter 1s downinter 2s rise 3 fall 3 on-marked-down shutdown-sessions slowstart 30s maxconn 3000 maxqueue 128 weight 100
>     # servers
>     server pg-test-1 10.10.10.11:5432 check port 8008 weight 100
>     server pg-test-3 10.10.10.13:5432 check port 8008 weight 100
>     server pg-test-2 10.10.10.12:5432 check port 8008 weight 100
> ```




---------------

### Offline服务

Offline 服务在 5438 端口上提供服务，它绕开连接池直接访问 PostgreSQL 数据库，通常用于慢查询/分析查询/ETL 读取/个人用户交互式查询，其服务定义如下：

```yaml
- { name: offline ,port: 5438 ,dest: postgres ,check: /replica   ,selector: "[? pg_role == `offline` || pg_offline_query ]" , backup: "[? pg_role == `replica` && !pg_offline_query]"}
```

- **首选后端** 为清单中 [`pg_role`](/docs/pgsql/param#pg_role) 等于 `offline` 或 [`pg_offline_query`](/docs/pgsql/param#pg_offline_query) 为 `true` 的实例。
- **备用后端** 为 `pg_role: replica` 且未启用 `pg_offline_query` 的实例。首选后端都不可用时，HAProxy 才选用备用后端。
- 两组都必须通过 `/replica` 检查。当前主库无法通过检查，因此只有主库时没有可用后端。

在 `ha/full` 模板中，`pg-test-3` 是带有 `pg_offline_query: true` 标记的普通副本，既是 `5438` 的首选后端，也正常承载 `5434` 的读流量。若将它改为 `pg_role: offline`，它在 `5434` 上就会成为备用后端。

> [!DETAILS]- 示例：pg-test-offline 的 haproxy 配置
> ```ini
> listen pg-test-offline
>     bind *:5438
>     mode tcp
>     maxconn 5000
>     balance roundrobin
>     option httpchk
>     option http-keep-alive
>     http-check send meth OPTIONS uri /replica
>     http-check expect status 200
>     default-server inter 2s fastinter 1s downinter 2s rise 3 fall 3 on-marked-down shutdown-sessions slowstart 30s maxconn 3000 maxqueue 128 weight 100
>     # servers
>     server pg-test-3 10.10.10.13:5432 check port 8008 weight 100
>     server pg-test-2 10.10.10.12:5432 check port 8008 weight 100 backup
> ```

Offline 服务提供受限的只读服务，通常用于两类查询：交互式查询（个人用户），慢查询长事务（分析/ETL）。

Offline 服务需要额外的维护照顾：HAProxy 的 `/replica` 健康检查会在主从切换后自动拒绝新主库，但 `selector` 使用的是配置清单中的静态 `pg_role` / `pg_offline_query` 标签。对于一主一从、仅从库承载 Offline 查询的精简集群，切换后可能暂时没有合格后端。
仅重载未修改的清单并不会把原主库加入 Offline 后端。需要先按新的规划调整清单标签（或 `pg_offline_query`）再 [重载服务](/docs/pgsql/admin/cluster#刷新服务)，或者将主库切回原节点。

如果您的业务模型较为简单，您可以考虑剔除 Default 服务与 Offline 服务，使用 Primary 服务与 Replica 服务直连数据库。



---------------

## 重载服务

当集群成员发生变化（添加/删除副本）、服务定义或静态选择标签变化、相对权重调整时，需要 [重载服务](/docs/pgsql/admin/cluster#刷新服务)。Primary/Replica 服务的正常主备切换由 Patroni 健康检查自动接管，不需要为此单独重载。

```bash
bin/pgsql-svc <cls> [ip...]         # 为 lb 集群或 lb 实例重载服务
# ./pgsql.yml -t pg_service         # 重载服务的实际 ansible 任务
```


---------------

## 接入服务

Pigsty 的服务交付边界止步于集群的 HAProxy，用户可以用各种手段访问这些负载均衡器。

典型的做法是使用 DNS 或 VIP 接入，将其绑定在集群所有或任意数量的负载均衡器上。

![pigsty-access.jpg](/img/pigsty/access.jpg)

你可以使用不同的 主机 & 端口 组合，它们以不同的方式提供 PostgreSQL 服务。

**主机**

| 类型        | 样例            | 描述                                       |
|-----------|---------------|------------------------------------------|
| 集群域名      | `pg-test`     | 通过集群域名访问（由 dnsmasq @ infra 节点解析）         |
| 集群 VIP 地址 | `10.10.10.3`  | 通过由 `vip-manager` 管理的 L2 VIP 地址访问，绑定到主节点 |
| 实例主机名     | `pg-test-1`   | 通过任何实例主机名访问（由 dnsmasq @ infra 节点解析）      |
| 实例 IP 地址  | `10.10.10.11` | 访问任何实例的 IP 地址                            |
{.full-width}

**端口**

Pigsty 使用不同的 **端口** 来区分 [pg services](#服务概述)

| 端口   | 服务        | 类型  | 描述                          |
|------|-----------|-----|-----------------------------|
| 5432 | postgres  | 数据库 | 直接访问 postgres 服务器           |
| 6432 | pgbouncer | 中间件 | 访问 postgres 前先通过连接池中间件      |
| 5433 | primary   | 服务  | 访问主 pgbouncer (或 postgres)  |
| 5434 | replica   | 服务  | 读流量，主库也可通过健康检查 |
| 5436 | default   | 服务  | 访问主 postgres                |
| 5438 | offline   | 服务  | 离线查询，仅直连合格的从库 |
{.full-width}

**组合**


```bash
# 通过集群域名访问（以下示例假定已启用 L2 VIP；未启用时默认指向清单主实例 IP）
postgres://test@pg-test:5432/test # DNS -> L2 VIP -> 主直接连接
postgres://test@pg-test:6432/test # DNS -> L2 VIP -> 主连接池 -> 主
postgres://test@pg-test:5433/test # DNS -> L2 VIP -> HAProxy -> 主连接池 -> 主
postgres://test@pg-test:5434/test # DNS -> L2 VIP -> HAProxy -> 备份连接池 -> 备份
postgres://dbuser_dba@pg-test:5436/test # DNS -> L2 VIP -> HAProxy -> 主直接连接 (用于管理员)
postgres://dbuser_stats@pg-test:5438/test # DNS -> L2 VIP -> HAProxy -> 离线直接连接 (用于 ETL/个人查询)

# 通过集群 VIP 直接访问
postgres://test@10.10.10.3:5432/test # L2 VIP -> 主直接访问
postgres://test@10.10.10.3:6432/test # L2 VIP -> 主连接池 -> 主
postgres://test@10.10.10.3:5433/test # L2 VIP -> HAProxy -> 主连接池 -> 主
postgres://test@10.10.10.3:5434/test # L2 VIP -> HAProxy -> 备份连接池 -> 备份
postgres://dbuser_dba@10.10.10.3:5436/test # L2 VIP -> HAProxy -> 主直接连接 (用于管理员)
postgres://dbuser_stats@10.10.10.3:5438/test # L2 VIP -> HAProxy -> 离线直接连接 (用于 ETL/个人查询)

# 直接指定任何集群实例名
postgres://test@pg-test-1:5432/test # DNS -> 数据库实例直接连接 (单例访问)
postgres://test@pg-test-1:6432/test # DNS -> 连接池 -> 数据库
postgres://test@pg-test-1:5433/test # DNS -> HAProxy -> 连接池 -> 数据库读/写
postgres://test@pg-test-1:5434/test # DNS -> HAProxy -> 连接池 -> 数据库只读
postgres://dbuser_dba@pg-test-1:5436/test # DNS -> HAProxy -> 数据库直接连接
postgres://dbuser_stats@pg-test-1:5438/test # DNS -> HAProxy -> 数据库离线只读

# 直接指定任何集群实例 IP 访问
postgres://test@10.10.10.11:5432/test # 数据库实例直接连接 (直接指定实例, 没有自动流量分配)
postgres://test@10.10.10.11:6432/test # 连接池 -> 数据库
postgres://test@10.10.10.11:5433/test # HAProxy -> 连接池 -> 数据库读/写
postgres://test@10.10.10.11:5434/test # HAProxy -> 连接池 -> 数据库只读
postgres://dbuser_dba@10.10.10.11:5436/test # HAProxy -> 数据库直接连接
postgres://dbuser_stats@10.10.10.11:5438/test # HAProxy -> 数据库离线只读

# 智能客户端：自动进行读写分离
postgres://test@10.10.10.11:6432,10.10.10.12:6432,10.10.10.13:6432/test?target_session_attrs=primary
postgres://test@10.10.10.11:6432,10.10.10.12:6432,10.10.10.13:6432/test?target_session_attrs=prefer-standby
```



---------------

## 覆盖服务

你可以通过多种方式覆盖默认的服务配置，一种常见的需求是让 [Primary服务](#primary服务) 与 [Replica服务](#replica服务) 绕过 Pgbouncer 连接池，直接访问 PostgreSQL 数据库。

为了实现这一点，你可以将 [`pg_default_service_dest`](/docs/pgsql/param#pg_default_service_dest) 更改为 `postgres`，这样所有服务定义中 `svc.dest='default'` 的服务都会使用 `postgres` 而不是默认的 `pgbouncer` 作为目标。

如果您已经将 [Primary服务](#primary服务) 指向了 PostgreSQL，那么 [default服务](#default服务) 就会比较多余，可以考虑移除。

如果您不需要区分个人交互式查询，分析/ETL 慢查询，可以考虑从默认服务列表 [`pg_default_services`](/docs/pgsql/param#pg_default_services) 中移除 [Offline服务](#offline服务)。

如果您不需要只读从库来分担在线只读流量，也可以从默认服务列表中移除 [Replica服务](#replica服务)。


---------------

## 委托服务

Pigsty 通过节点上的 haproxy 暴露 PostgreSQL 服务。整个集群中的所有 haproxy 实例都使用相同的 [服务定义](#定义服务) 进行配置。

但是，你可以将 pg 服务委托给特定的节点分组（例如，专门的 haproxy 负载均衡器集群），而不是 PostgreSQL 集群成员上的 haproxy。

为此，你需要使用 [`pg_default_services`](/docs/pgsql/param#pg_default_services) 覆盖默认的服务定义，并将 [`pg_service_provider`](/docs/pgsql/param#pg_service_provider) 设置为代理组名称。

例如，此配置将在端口 10013 的 `proxy` haproxy 节点组上公开 pg 集群的主服务。

```yaml
pg_service_provider: proxy       # 使用端口 10013 上的 `proxy` 组的负载均衡器
pg_default_services:  [{ name: primary ,port: 10013 ,dest: postgres  ,check: /primary   ,selector: "[]" }]
```

用户需要确保每个委托服务的端口，在代理集群中都是 **唯一** 的。

使用 `sslmode=verify-full` 时，HAProxy 透传后端的 PostgreSQL 证书。各成员证书自动包含专用代理节点的 IP 及已启用的节点 VIP。多个集群共用代理 IP 时，可为每个集群分配独立的业务域名，并将该域名加入对应集群的 [`pg_sans`](/docs/pgsql/param/#pg_sans)。

在 20 节点生产环境仿真 [**沙箱**](/docs/deploy/sandbox) 中提供了一个使用专用负载均衡器集群的例子：[`conf/ha/simu.yml`](https://github.com/pgsty/pigsty/blob/main/conf/ha/simu.yml)
