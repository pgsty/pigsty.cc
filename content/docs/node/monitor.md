---
title: 监控告警
weight: 3260
description: 如何在 Pigsty 中监控 Node？如何使用 Node 本身的管控面板？有哪些告警规则值得关注？
icon: fa-solid fa-binoculars
modules: [NODE]
categories: [参考]
---

Pigsty 当前在 NODE 仪表盘目录中提供 10 个监控面板和完善的告警规则。


----------------

## 监控面板

NODE 仪表盘目录当前包含 10 个监控仪表板；其中 JuiceFS 与 Claude Code 面板只有在部署并产生相应指标后才会有数据。

### NODE Overview

展示当前环境所有主机节点的总体情况概览。

`Normalized Load (1m)` 用节点最近一分钟的平均负载除以 CPU 核数，方便比较不同规格的主机。HAProxy 按服务汇总所有代理上的会话数和 `UP` 路由数。

[![node-overview.jpg](/img/dashboard/node-overview.jpg)](https://demo.pigsty.cc/ui/d/node-overview)


### NODE Cluster

显示特定主机集群的详细监控数据。

[![node-cluster.jpg](/img/dashboard/node-cluster.jpg)](https://demo.pigsty.cc/ui/d/node-cluster)


### Node Instance

呈现单个主机节点的详细监控信息。

[![node-instance.jpg](/img/dashboard/node-instance.jpg)](https://demo.pigsty.cc/ui/d/node-instance)


### NODE Alert

集中展示环境中所有主机的告警信息。

告警计数取所选时间范围结束时的 `Firing` 和 `Pending` 数量。按名称和级别分组的列表只显示当时仍在触发的告警，已恢复的告警可在历史图中查看。

[![node-alert.jpg](/img/dashboard/node-alert.jpg)](https://demo.pigsty.cc/ui/d/node-alert)


### NODE VIP

监控 L2 虚拟 IP 的详细状态。

[![node-vip.jpg](/img/dashboard/node-vip.jpg)](https://demo.pigsty.cc/ui/d/node-vip)


### Node Haproxy

`Service Status` 统计处于 `UP` 状态的前端和后端数量，后端画在零轴下方。`Server Status by Service` 按服务区分同一后端的状态，`1` 表示可用，`0` 表示不可用。

`Route Matrix` 汇总集群内各代理上报的路由。绿色表示至少一个代理报告该路由为 `UP`，灰色表示有上报但没有代理报告 `UP`，空白表示没有该路由的样本。判断路由是否可用时，即使当前会话数为零，也要查看健康状态。

[![node-haproxy.jpg](/img/dashboard/node-haproxy.jpg)](https://demo.pigsty.cc/ui/d/node-haproxy)


### Node Disk

聚焦单盘 I/O 延迟、吞吐与队列深度等存储指标。

[![node-disk.webp](/img/panel/node-disk.webp)](https://demo.pigsty.cc/ui/d/node-disk)


### Node Vector

查看 Vector 采集与转发状态，以及日志管道健康度。

输入速率只统计 `source` 接收的事件和字节，输出速率只统计 `sink` 发送的事件和字节，均取最近一分钟的每秒速率。中间转换组件的流量不会重复计入。

[![node-vector.webp](/img/dashboard/node-vector.webp)](https://demo.pigsty.cc/ui/d/node-vector)


### Node JuiceFS

查看 JuiceFS 客户端的缓存、对象存储、元数据操作与读写性能。

[打开 Node JuiceFS Dashboard](https://demo.pigsty.cc/ui/d/node-juice)


### Claude Code

查看 Claude Code 通过 OpenTelemetry 上报的会话、Token、成本与日志数据。

[**Claude Code 仪表盘定义**](https://github.com/pgsty/pigsty/blob/c55b8c41feb6428d8d37573f8b9a07a60fc1725e/files/grafana/node/claude-code.json)


----------------

## 告警规则

以下为 [NODE 规则文件](https://github.com/pgsty/pigsty/blob/main/files/victoria/rules/node.yml) 中的 16 条告警。持续时间是条件保持为真的时间，与指标本身的计算窗口分开计算。

### 可用性告警

| 告警 | 级别 | 持续时间 | 触发条件 | 说明 |
|---|:---:|:---:|---|---|
| `NodeDown` | CRIT | 1m | `node_up < 1` | 节点离线 |
| `HaproxyDown` | CRIT | 1m | `haproxy_up < 1` | HAProxy 服务离线 |
| `VectorDown` | WARN | 1m | `vector_up < 1` | 日志收集代理离线（Vector） |
| `DockerDown` | WARN | 1m | `docker_up < 1` | 容器引擎离线 |
| `KeepalivedDown` | WARN | 1m | `keepalived_up < 1` | Keepalived 守护进程离线 |
{.full-width}

### CPU 告警

| 告警 | 级别 | 持续时间 | 触发条件 | 说明 |
|---|:---:|:---:|---|---|
| `NodeCpuHigh` | WARN | 1m | `node:ins:cpu_usage_1m > 0.70` | CPU 使用率超过 70% |
{.full-width}

### 调度告警

| 告警 | 级别 | 持续时间 | 触发条件 | 说明 |
|---|:---:|:---:|---|---|
| `NodeLoadHigh` | WARN | 1m | `node:ins:stdload1 > 1` | 标准化负载超过 100% |
{.full-width}

### 内存告警

| 告警 | 级别 | 持续时间 | 触发条件 | 说明 |
|---|:---:|:---:|---|---|
| `NodeOutOfMem` | WARN | 1m | `node:ins:mem_avail < 0.10` | 可用内存少于 10% |
| `NodeMemSwapped` | WARN | 5m | `node:ins:swap_usage > 0.01` | Swap 使用率超过 1% |
{.full-width}

### 文件系统告警

| 告警 | 级别 | 持续时间 | 触发条件 | 说明 |
|---|:---:|:---:|---|---|
| `NodeFsSpaceFull` | WARN | 1m | `node:fs:space_usage > 0.90` | 磁盘使用率超过 90% |
| `NodeFsFilesFull` | WARN | 1m | `node:fs:inode_usage > 0.90` | Inode 使用率超过 90% |
| `NodeFdFull` | WARN | 1m | `node:ins:fd_usage > 0.90` | 文件描述符使用率超过 90% |
{.full-width}

### 磁盘告警

| 告警 | 级别 | 持续时间 | 触发条件 | 说明 |
|---|:---:|:---:|---|---|
| `NodeDiskSlow` | INFO | 1m | `device="dfa"` 的 1 分钟平均读或写延迟 > 32 ms | 核对设备名与读写负载 |
{.full-width}

> [!NOTE] 确认磁盘告警覆盖的设备
> `NodeDiskSlow` 只匹配 `device="dfa"`。在 VictoriaMetrics 中查询 `count by (device) (node:dev:disk_read_rt_1m)`，核对实际设备名。只有 `vda`、`vdb` 或 `nvme0n1` 等其他设备时，这条规则不会触发。按实际数据盘调整读、写两个选择器，并评估告警量。

### 网络协议告警

| 告警 | 级别 | 持续时间 | 触发条件 | 说明 |
|---|:---:|:---:|---|---|
| `NodeTcpErrHigh` | WARN | 1m | `rate(node:ins:tcp_error[1m]) > 1` | TCP 错误率超过 1/秒 |
| `NodeTcpRetransHigh` | INFO | 1m | `node:ins:tcp_retrans_ratio1m > 1e-2` | TCP 重传率超过 1% |
{.full-width}

### 时间同步告警

| 告警 | 级别 | 持续时间 | 触发条件 | 说明 |
|---|:---:|:---:|---|---|
| `NodeTimeDrift` | WARN | 1m | `node_timex_sync_status != 1` | 系统时间未同步 |
{.full-width}
