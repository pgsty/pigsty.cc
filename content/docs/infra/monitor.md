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
| [VictoriaMetrics Instance（定义）](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/grafana/infra/vmetrics-instance.json) | VictoriaMetrics 抓取/查询状态 |
| [VMAlert Instance（定义）](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/grafana/infra/vmalert-instance.json) | 告警规则执行情况 |
| [Alertmanager Instance（定义）](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/grafana/infra/alertmanager-instance.json) | 告警聚合与通知 |
| [VictoriaLogs Instance（定义）](https://github.com/pgsty/pigsty/blob/main/files/grafana/infra/vlogs-instance.json) | 日志写入、查询与索引 |
| [Logs Instance（定义）](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/grafana/infra/logs-instance.json) | 查阅单个节点上的日志信息 |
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

| 告警 | 级别 | 持续时间 | 触发条件 | 说明 |
|---|:---:|:---:|---|---|
| `InfraDown` | CRIT | 1m | `infra_up < 1` | 基础设施抓取目标不可用 |
| `AgentDown` | CRIT | 1m | `agent_up < 1` | 代理抓取目标不可用 |
{.full-width}

`InfraDown` 使用 `infra` 抓取任务的 `ins` 与 `instance` 定位实例。`AgentDown` 的覆盖范围取决于 [`agent_up` 的排除列表](/docs/infra/metric#当前记录规则)，检查时还要核对采集任务的 `job` 标签。

可在 [`files/victoria/rules/infra.yml`](https://github.com/pgsty/pigsty/blob/main/files/victoria/rules/infra.yml) 中修改或添加新的基础设施告警规则。


### 告警规则配置

```yaml
- name: infra-alert
  rules:


    #==============================================================#
    #                       Infra Aliveness                        #
    #==============================================================#
    # infrastructure target down for 1m
    - alert: InfraDown
      expr: infra_up < 1
      for: 1m
      labels: { level: 0, severity: CRIT, category: infra }
      annotations:
        summary: "CRIT InfraDown {{ $labels.ins }}@{{ $labels.instance }}"
        description: |
          infra_up[ins={{ $labels.ins }}, instance={{ $labels.instance }}] = {{ $value  | printf "%.2f" }} < 1

    #==============================================================#
    #                       Agent Aliveness                        #
    #==============================================================#

    # agent_up selects scrape targets outside the dedicated jobs listed above
    - alert: AgentDown
      expr: agent_up < 1
      for: 1m
      labels: { level: 0, severity: CRIT, category: infra }
      annotations:
        summary: 'CRIT AgentDown {{ $labels.ins }}@{{ $labels.instance }}'
        description: |
          agent_up[ins={{ $labels.ins }}, instance={{ $labels.instance }}] = {{ $value  | printf "%.2f" }} < 1
```


### 更新并重载规则

在管理节点修改 `files/victoria/rules/*.yml` 后，先核对目标和任务，再分发规则。

```bash
./infra.yml -i pigsty.yml -l infra -t vmetrics_config --list-hosts --list-tasks
./infra.yml -i pigsty.yml -l infra -t vmetrics_config
```

`vmetrics_config` 同时更新 VictoriaMetrics 的配置、脚本和 `/infra/rules/` 中的规则。`vmalert_config` 只渲染 VMAlert 的服务与环境文件。若删除或重命名了源文件，请核对每台机器上是否还留有旧的 `.yml` 文件。

在每个启用 VMAlert 的 INFRA 节点上校验规则。校验通过后重载，再用默认端口查询实际加载的规则。

```bash
sudo -u victoria /usr/bin/vmalert -dryRun -rule='/infra/rules/*.yml' &&
  sudo systemctl reload vmalert
curl -fsS http://127.0.0.1:8880/api/v1/rules |
  jq '[.data.groups[].rules[]] | {total: length, unhealthy: [.[] | select(.health != "ok") | .name]}'
```

等待一次规则求值后，确认修改已生效，`unhealthy` 为空。默认规则集共 **872** 条，包括 **791** 条记录规则和 **81** 条告警规则。自定义规则会改变总数。
