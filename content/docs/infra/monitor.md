---
title: 监控告警
weight: 3050
description: 如何在 Pigsty 中对基础设施进行自监控？
icon: fa-solid fa-binoculars
categories: [参考]
---


本文介绍 Pigsty 中 INFRA 模块的监控面板与告警规则。


----------------

## 监控面板

当前 [`files/grafana/infra`](https://github.com/pgsty/pigsty/tree/main/files/grafana/infra) 包含 **12 个** 监控面板；下表还列出根目录的 **Pigsty Home**。全站仪表盘与规则统计见 [**监控体系**](/docs/concept/monitor/)，指标入口与标签见 [**指标列表**](/docs/infra/metric/)。

| 面板 | 描述 |
|:-----|:-----|
| [Pigsty Home](https://demo.pigsty.cc/ui/d/pigsty) | Pigsty 监控系统主页 |
| [INFRA Overview](https://demo.pigsty.cc/ui/d/infra-overview) | Pigsty 基础设施自监控概览 |
| [Nginx Instance](https://demo.pigsty.cc/ui/d/nginx-instance) | Nginx 监控指标与日志 |
| [Grafana Instance](https://demo.pigsty.cc/ui/d/grafana-instance) | Grafana 监控指标与日志 |
| [VictoriaMetrics Instance（定义）](https://github.com/pgsty/pigsty/blob/3b8a69c73808f0462a4044c3d0dbb789265057b4/files/grafana/infra/vmetrics-instance.json) | VictoriaMetrics 抓取/查询状态 |
| [VMAlert Instance（定义）](https://github.com/pgsty/pigsty/blob/3b8a69c73808f0462a4044c3d0dbb789265057b4/files/grafana/infra/vmalert-instance.json) | 告警规则执行情况 |
| [Alertmanager Instance（定义）](https://github.com/pgsty/pigsty/blob/3b8a69c73808f0462a4044c3d0dbb789265057b4/files/grafana/infra/alertmanager-instance.json) | 告警聚合与通知 |
| [VictoriaLogs Instance（定义）](https://github.com/pgsty/pigsty/blob/main/files/grafana/infra/vlogs-instance.json) | 日志写入、查询与索引 |
| [Logs Instance（定义）](https://github.com/pgsty/pigsty/blob/3b8a69c73808f0462a4044c3d0dbb789265057b4/files/grafana/infra/logs-instance.json) | 查阅单个节点上的日志信息 |
| [VictoriaTraces Instance（定义）](https://github.com/pgsty/pigsty/blob/main/files/grafana/infra/vtraces-instance.json) | Trace 存储与查询 |
| [Inventory CMDB（定义）](https://github.com/pgsty/pigsty/blob/main/files/grafana/infra/inventory-cmdb.json) | 从 CMDB 视图查看 PostgreSQL 集群、实例、服务、数据库和 Redis 集群、实例、节点 |
| [ETCD Overview](https://demo.pigsty.cc/ui/d/etcd-overview) | etcd 集群监控 |
| [Vault Overview](https://demo.pigsty.cc/ui/d/vault-overview) | Vault（OpenBao）密钥服务集群监控 |
{.full-width .wide .expand}

Pigsty Home 的 `Instances` 区域用深红色标出检查失败的实例。同一主机上的 PostgreSQL 和 Node 分别检查，点击对应色块可进入实例面板。

Pigsty Home 和 INFRA Overview 的告警计数取所选时间范围结束时的 `Firing` 和 `Pending` 数量。按名称和级别分组的列表只显示当时仍在触发的告警，已恢复的告警可在历史图中查看。

- **Nginx Instance** 的运行时长从 Nginx Exporter 启动时算起。`stub_status` 不提供 Nginx 进程的启动时间。
- **Grafana Instance** 按数据源插件统计 `queryData` 请求速率、平均耗时和平均请求大小。一次请求可包含多条查询。
- **VictoriaLogs 和 VictoriaTraces** 的查询请求速率包含 `/select/` 下的元数据请求。并发查询数只统计正在执行的查询。一次 Trace 写入请求可携带多个 Span，请分别查看每秒请求数和每秒写入的 Span 数。


----------------

## 告警规则

Pigsty 针对 INFRA 模块提供了以下两条告警规则：

| 告警规则 | 描述 |
|:---------|:-----|
| `InfraDown` | 基础设施组件出现宕机 |
| `AgentDown` | 监控 Agent 代理出现宕机 |
{.full-width}

两条告警都在对应记录指标 `<1` 持续 1 分钟时触发，级别为 `CRIT`。其中 `AgentDown` 的范围由 `agent_up` 的实际排除列表决定，详见 [**当前记录规则**](/docs/infra/metric#当前记录规则)；不是所有 Exporter 都由这条告警覆盖。源码注释和告警摘要中仍有旧组件名称与 `type` 标签，当前注册模板使用 `cls` / `ins`，排查时以表达式和实际标签为准。

可在 [`files/victoria/rules/infra.yml`](https://github.com/pgsty/pigsty/blob/main/files/victoria/rules/infra.yml) 中修改或添加新的基础设施告警规则。


### 告警规则配置

```yaml
################################################################
#                Infrastructure Alert Rules                    #
################################################################
- name: infra-alert
  rules:

    #==============================================================#
    #                       Infra Aliveness                        #
    #==============================================================#
    # infra components (prometheus,grafana) down for 1m triggers a P1 alert
    - alert: InfraDown
      expr: infra_up < 1
      for: 1m
      labels: { level: 0, severity: CRIT, category: infra }
      annotations:
        summary: "CRIT InfraDown {{ $labels.type }}@{{ $labels.instance }}"
        description: |
          infra_up[type={{ $labels.type }}, instance={{ $labels.instance }}] = {{ $value  | printf "%.2f" }} < 1

    #==============================================================#
    #                       Agent Aliveness                        #
    #==============================================================#

    # agent aliveness are determined directly by exporter aliveness
    # including: node_exporter, pg_exporter, pgbouncer_exporter, haproxy_exporter
    - alert: AgentDown
      expr: agent_up < 1
      for: 1m
      labels: { level: 0, severity: CRIT, category: infra }
      annotations:
        summary: 'CRIT AgentDown {{ $labels.ins }}@{{ $labels.instance }}'
        description: |
          agent_up[ins={{ $labels.ins }}, instance={{ $labels.instance }}] = {{ $value  | printf "%.2f" }} < 1
```
