---
title: 监控告警
weight: 3850
description: 如何监控 redis？有哪些告警规则值得关注？
icon: fa-solid fa-binoculars
module: [REDIS]
categories: [参考]
---


--------

## 监控面板

REDIS 模块提供了 3 个监控面板

- Redis Overview：redis 集群概览
- Redis Cluster：redis 集群详情
- Redis Instance：redis 实例详情

Redis Overview 和 Redis Cluster 的告警计数取所选时间范围结束时的 `Firing` 和 `Pending` 数量。按名称和级别分组的列表只显示当时仍在触发的告警，已恢复的告警可在历史图中查看。


----------------

## 监控

Pigsty 提供了三个与 [`REDIS`](/docs/redis) 模块有关的监控仪表盘：

----------------

### Redis Overview

[Redis Overview](https://demo.pigsty.cc/ui/d/redis-overview)：关于所有 Redis 集群/实例的详细信息

[![redis-overview.jpg](/img/dashboard/redis-overview.jpg)](https://demo.pigsty.cc/ui/d/redis-overview)

----------------

### Redis Cluster

[Redis Cluster](https://demo.pigsty.cc/ui/d/redis-cluster)：关于单个 Redis 集群的详细信息

> [!DETAILS]- Redis Cluster Dashboard
> [![redis-cluster.jpg](/img/dashboard/redis-cluster.jpg)](https://demo.pigsty.cc/ui/d/redis-cluster)

----------------

### Redis Instance

[Redis Instance](https://demo.pigsty.cc/ui/d/redis-instance)： 关于单个 Redis 实例的详细信息

> [!DETAILS]- Redis Instance Dashboard
> [![redis-instance](/img/dashboard/redis-instance.jpg)](https://demo.pigsty.cc/ui/d/redis-instance)




---------

## 告警规则

Pigsty 针对 redis 提供了以下六条预置告警规则，定义于 [`files/victoria/rules/redis.yml`](https://github.com/pgsty/pigsty/blob/main/files/victoria/rules/redis.yml)

| 告警 | 级别 | 持续时间 | 触发条件 | 说明 |
|---|:---:|:---:|---|---|
| `RedisDown` | CRIT | 1m | `redis_up < 1` | Redis 实例不可用 |
| `RedisRejectConn` | CRIT | 即时 | `redis:ins:conn_reject > 0` | 最近一分钟的拒绝连接速率大于零 |
| `RedisRTHigh` | WARN | 1m | `redis:ins:rt > 0.00016` | 平均命令耗时超过 160 µs |
| `RedisCPUHigh` | WARN | 1m | `redis:ins:cpu_usage > 0.70` | Redis 进程 CPU 用量超过 0.7 核 |
| `RedisMemHigh` | WARN | 1m | `redis:ins:mem_usage > 0.70` | 已用内存超过 `maxmemory` 的 70% |
| `RedisQPSHigh` | INFO | 5m | `redis:ins:qps > 32000` | 每秒处理的命令数超过 32000 |
{.full-width}

`RedisRejectConn` 没有 `for`，命中时在本次评估就能触发。`RedisMemHigh` 的分母是 `redis_memory_max_bytes`。排查此告警时，先确认实例设置了非零的 `maxmemory`。

```yaml
- alert: RedisDown
  expr: redis_up < 1
  for: 1m
  labels: { level: 0, severity: CRIT, category: redis }
  annotations:
    summary: "CRIT RedisDown: {{ $labels.ins }} {{ $labels.instance }} {{ $value }}"
    description: |
      redis_up[ins={{ $labels.ins }}, instance={{ $labels.instance }}] = {{ $value }} < 1
      /ui/d/redis-instance?from=now-5m&to=now&var-id={{ $labels.ins }}

# rejected connections per second over the last minute
- alert: RedisRejectConn
  expr: redis:ins:conn_reject > 0
  labels: { level: 0, severity: CRIT, category: redis }
  annotations:
    summary: "CRIT RedisRejectConn: {{ $labels.ins }} {{ $labels.instance }} {{ $value }}"
    description: |
      redis:ins:conn_reject[cls={{ $labels.cls }}, ins={{ $labels.ins }}] = {{ $value }} > 0
      /ui/d/redis-instance?from=now-10m&to=now&viewPanel=88&fullscreen&var-id={{ $labels.ins }}



#==============================================================#
#                         Latency                              #
#==============================================================#
# redis avg query response time > 160 µs
- alert: RedisRTHigh
  expr: redis:ins:rt > 0.00016
  for: 1m
  labels: { level: 1, severity: WARN, category: redis }
  annotations:
    summary: "WARN RedisRTHigh: {{ $labels.cls }} {{ $labels.ins }}"
    description: |
      redis:ins:rt[cls={{ $labels.cls }}, ins={{ $labels.ins }}] = {{ $value }}s > 0.00016s (160µs)
      /ui/d/redis-instance?from=now-10m&to=now&viewPanel=97&fullscreen&var-id={{ $labels.ins }}



#==============================================================#
#                        Saturation                            #
#==============================================================#
# redis cpu usage more than 70% for 1m
- alert: RedisCPUHigh
  expr: redis:ins:cpu_usage > 0.70
  for: 1m
  labels: { level: 1, severity: WARN, category: redis }
  annotations:
    summary: "WARN RedisCPUHigh: {{ $labels.cls }} {{ $labels.ins }}"
    description: |
      redis:ins:cpu_usage[cls={{ $labels.cls }}, ins={{ $labels.ins }}] = {{ $value }} > 0.70 (70%)
      /ui/d/redis-instance?from=now-10m&to=now&viewPanel=43&fullscreen&var-id={{ $labels.ins }}

# redis mem usage more than 70% for 1m
- alert: RedisMemHigh
  expr: redis:ins:mem_usage > 0.70
  for: 1m
  labels: { level: 1, severity: WARN, category: redis }
  annotations:
    summary: "WARN RedisMemHigh: {{ $labels.cls }} {{ $labels.ins }}"
    description: |
      redis:ins:mem_usage[cls={{ $labels.cls }}, ins={{ $labels.ins }}] = {{ $value }} > 0.70 (70%)
      /ui/d/redis-instance?from=now-10m&to=now&viewPanel=7&fullscreen&var-id={{ $labels.ins }}

#==============================================================#
#                         Traffic                              #
#==============================================================#
# redis qps more than 32000 for 5m
- alert: RedisQPSHigh
  expr: redis:ins:qps > 32000
  for: 5m
  labels: { level: 2, severity: INFO, category: redis }
  annotations:
    summary: "INFO RedisQPSHigh: {{ $labels.cls }} {{ $labels.ins }}"
    description: |
      redis:ins:qps[cls={{ $labels.cls }}, ins={{ $labels.ins }}] = {{ $value }} > 32000
      /ui/d/redis-instance?from=now-10m&to=now&viewPanel=96&fullscreen&var-id={{ $labels.ins }}
```
