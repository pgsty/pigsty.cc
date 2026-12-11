---
title: 监控告警
weight: 4550
description: JUICE 模块监控与指标说明。
icon: fa-solid fa-chart-line
module: [JUICE]
categories: [参考]
---

JuiceFS 实例通过 `juicefs mount --metrics` 暴露 Prometheus 指标。
在 JUICE 模块中，指标监听地址为 `0.0.0.0:<port>`，默认端口 `9567`。

--------

## 监控架构

```text
JuiceFS Mount (metrics: 0.0.0.0:<port>)
    ↓
VictoriaMetrics (scrape)
    ↓
Grafana Dashboard
```

若已部署 [`INFRA`](/docs/infra)，`juice_register` 会自动写入抓取目标：

```text
/infra/targets/juice/<ip>.yml
```

该文件按配置整体重写，只包含 `state: create` 的实例；若该节点上已没有任何 `state: create` 的实例，则会直接删除该文件。执行 `juice_clean` 移除实例时会同步刷新或清理；使用 [`node-rm.yml`](/docs/node/playbook#node-rmyml) 下线节点时也会删除该文件。

当前源码随附 [**Node JuiceFS**](https://demo.pigsty.cc/ui/d/node-juice) 仪表盘（UID：`node-juice`），
用于查看单个节点上各 JuiceFS 挂载实例的容量、缓存、对象存储、元数据事务与客户端资源指标。

--------

## 目标文件示例

```yaml
- labels: { ip: 10.10.10.10, ins: "node-jfs", cls: "jfs" }
  targets: [ 10.10.10.10:9567 ]
```

如需手动注册：

```bash
./juice.yml -l <host> -t juice_register
```

--------

## 关键指标

### 对象存储

| 指标                                                   |    类型     | 说明       |
|:-----------------------------------------------------|:---------:|:---------|
| `juicefs_object_request_durations_histogram_seconds` | histogram | 对象存储请求延迟 |
| `juicefs_object_request_errors`                      |  counter  | 对象存储错误数  |
{.full-width .wide .expand}

### 缓存

| 指标                        |   类型    | 说明      |
|:--------------------------|:-------:|:--------|
| `juicefs_blockcache_hits` | counter | 缓存命中次数  |
| `juicefs_blockcache_miss` | counter | 缓存未命中次数 |
{.full-width}

### 元数据事务

| 指标                                                      |    类型     | 说明           |
|:--------------------------------------------------------|:---------:|:-------------|
| `juicefs_transaction_durations_histogram_seconds`       | histogram | 元数据事务延迟（直方图） |
| `juicefs_transaction_durations_histogram_seconds_count` |  counter  | 元数据事务请求计数    |
{.full-width .wide .expand}

--------

## 常用 PromQL

缓存命中率：

```promql
rate(juicefs_blockcache_hits[5m]) /
(rate(juicefs_blockcache_hits[5m]) + rate(juicefs_blockcache_miss[5m]))
```

对象存储 P99 延迟：

```promql
histogram_quantile(0.99, rate(juicefs_object_request_durations_histogram_seconds_bucket[5m]))
```

--------

## 告警

JuiceFS 目前没有专属告警规则。实例存活由通用的 `AgentDown` 告警覆盖：记录规则 `agent_up` 包含 `job="juice"` 的抓取目标，抓取失败持续 1 分钟即触发 `CRIT` 级别告警，详见 [**INFRA 监控告警**](/docs/infra/monitor/)。

抓取失败不一定意味着挂载失败：指标端口被其他进程占用时，JuiceFS 只会在日志中记录一条 `listen on ... failed` 错误并继续挂载，文件系统可用，只是没有指标。可用 `journalctl -u juicefs-<name>` 排查。
