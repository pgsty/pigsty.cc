---
title: 监控告警
weight: 3450
description: etcd 监控面板，指标，以及告警规则。
icon: fa-solid fa-binoculars
module: [ETCD]
categories: [参考]
---


--------

## 监控面板

ETCD 模块提供了一个监控面板：Etcd Overview。


### ETCD Overview Dashboard

[ETCD Overview](https://demo.pigsty.cc/ui/d/etcd-overview)：ETCD 集群概览

这个监控面板提供了 ETCD 状态的关键信息：最值得关注的是 ETCD Aliveness，它显示了 ETCD 集群整体的服务状态。

红色的条带标识着实例不可用的时间段，而底下蓝灰色的条带标识着整个集群处于不可用的时间段。

[![etcd-overview.jpg](/img/dashboard/etcd-overview.jpg)](https://demo.pigsty.cc/ui/d/etcd-overview)




---------

## 告警规则

Pigsty 针对 Etcd 提供了以下五条预置告警规则，定义于 [`files/victoria/rules/etcd.yml`](https://github.com/pgsty/pigsty/blob/main/files/victoria/rules/etcd.yml)

| 告警 | 级别 | 持续时间 | 触发条件 | 说明 |
|---|:---:|:---:|---|---|
| `EtcdServerDown` | CRIT | 1m | `etcd_up < 1` | 成员不可用 |
| `EtcdNoLeader` | CRIT | 15s | `min(etcd_server_has_leader) by (cls) < 1` | 至少一个上报的成员看不到 Leader |
| `EtcdQuotaFull` | WARN | 1m | `etcd:cls:quota_usage > 0.90` | 集群配额使用率超过 90% |
| `EtcdNetworkPeerRTSlow` | INFO | 1m | `etcd:ins:network_peer_rt_p95_5m > 0.200` | 近 5 分钟成员间 RTT 的 P95 超过 200 ms |
| `EtcdWalFsyncSlow` | INFO | 1m | `etcd:ins:wal_fsync_rt_p95_5m > 0.050` | 近 5 分钟 WAL 刷盘耗时的 P95 超过 50 ms |
{.full-width}

```yaml
#==============================================================#
#                         Aliveness                            #
#==============================================================#
# etcd server instance down
- alert: EtcdServerDown
  expr: etcd_up < 1
  for: 1m
  labels: { level: 0, severity: CRIT, category: etcd }
  annotations:
    summary: "CRIT EtcdServerDown {{ $labels.ins }}@{{ $labels.instance }}"
    description: |
      etcd_up[ins={{ $labels.ins }}, instance={{ $labels.instance }}] = {{ $value }} < 1
      /ui/d/etcd-overview

#==============================================================#
#                         Error                                #
#==============================================================#
# Etcd no Leader triggers a P0 alert immediately
# if dcs_failsafe mode is not enabled, this may lead to global outage
- alert: EtcdNoLeader
  expr: min(etcd_server_has_leader) by (cls) < 1
  for: 15s
  labels: { level: 0, severity: CRIT, category: etcd }
  annotations:
    summary: "CRIT EtcdNoLeader: {{ $labels.cls }} {{ $value }}"
    description: |
      etcd_server_has_leader[cls={{ $labels.cls }}] = {{ $value }} < 1
      /ui/d/etcd-overview?from=now-5m&to=now&var-cls={{$labels.cls}}

#==============================================================#
#                        Saturation                            #
#==============================================================#
- alert: EtcdQuotaFull
  expr: etcd:cls:quota_usage > 0.90
  for: 1m
  labels: { level: 1, severity: WARN, category: etcd }
  annotations:
    summary: "WARN EtcdQuotaFull: {{ $labels.cls }}"
    description: |
      etcd:cls:quota_usage[cls={{ $labels.cls }}] = {{ $value | printf "%.3f" }} > 90%

#==============================================================#
#                         Latency                              #
#==============================================================#
# etcd network peer rt p95 > 200ms for 1m
- alert: EtcdNetworkPeerRTSlow
  expr: etcd:ins:network_peer_rt_p95_5m > 0.200
  for: 1m
  labels: { level: 2, severity: INFO, category: etcd }
  annotations:
    summary: "INFO EtcdNetworkPeerRTSlow: {{ $labels.cls }} {{ $labels.ins }}"
    description: |
      etcd:ins:network_peer_rt_p95_5m[cls={{ $labels.cls }}, ins={{ $labels.ins }}] = {{ $value }} > 200ms
      /ui/d/etcd-overview?from=now-10m&to=now&var-cls={{ $labels.cls }}

# Etcd wal fsync rt p95 > 50ms
- alert: EtcdWalFsyncSlow
  expr: etcd:ins:wal_fsync_rt_p95_5m > 0.050
  for: 1m
  labels: { level: 2, severity: INFO, category: etcd }
  annotations:
    summary: "INFO EtcdWalFsyncSlow: {{ $labels.cls }} {{ $labels.ins }}"
    description: |
      etcd:ins:wal_fsync_rt_p95_5m[cls={{ $labels.cls }}, ins={{ $labels.ins }}] = {{ $value }} > 50ms
      /ui/d/etcd-overview?from=now-10m&to=now&var-cls={{ $labels.cls }}
```
