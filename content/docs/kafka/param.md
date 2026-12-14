---
title: 参数参考
weight: 4903
description: KAFKA 模块 19 项公开参数（16 项部署配置 + 3 项下线移除）与临时受保护运维变量。
icon: fa-solid fa-sliders
module: [KAFKA]
categories: [参考]
aliases: [/docs/pilot/kafka/param]
---

KAFKA 模块共有 **19** 项 CMDB 公开参数，分为两组：

- [**`KAFKA`**](#参数概览)：16 项集群部署与配置参数，拓扑、Listener、安全实现、存储子目录、复制安全与 Exporter 放置等细节由角色统一推导，不能作为额外持久变量覆盖
- [**`KAFKA_REMOVE`**](#移除参数)：3 项集群与成员下线参数（`kafka_safeguard`、`kafka_rm_data`、`kafka_rm_pkg`），可在 `pigsty.yml` 中配置，也可在执行 `kafka-rm.yml` 时通过 `-e` 覆盖

滚动重启、凭据与证书轮换、故障替换使用 [临时受保护运维变量](#临时受保护运维变量)，通过命令行 `-e` 传入。


--------

## 参数概览

`KAFKA` 参数组（16 项）：

| 参数                                                         | 类型       | 层级    | 默认值             | 说明                                 |
|:-----------------------------------------------------------|:---------|:-----:|:----------------|:-----------------------------------|
| [`kafka_cluster`](#kafka_cluster)                          | `string` | `C`   | 必填              | Kafka 集群身份                         |
| [`kafka_seq`](#kafka_seq)                                  | `int`    | `I`   | 必填              | 集群内唯一 KRaft `node.id`              |
| [`kafka_role`](#kafka_role)                                | `enum`   | `I`   | `combined`      | `combined`、`broker` 或 `controller` |
| [`kafka_cluster_id`](#kafka_cluster_id)                    | `string` | `C/A` | 未设置             | 接管/恢复断言；新集群随机生成                    |
| [`kafka_data`](#kafka_data)                                | `path`   | `C`   | `/data/kafka`   | 角色自有数据根目录                          |
| [`kafka_heap_opts`](#kafka_heap_opts)                      | `arg`    | `C/I` | `-Xms1G -Xmx1G` | Kafka JVM Heap                     |
| [`kafka_port`](#kafka_port)                                | `port`   | `C`   | `9092`          | Broker/client 端口                   |
| [`kafka_controller_port`](#kafka_controller_port)          | `port`   | `C`   | `9093`          | KRaft Controller 端口                |
| [`kafka_parameters`](#kafka_parameters)                    | `dict`   | `C`   | `{}`            | 非角色自有服务端参数                         |
| [`kafka_exporter_port`](#kafka_exporter_port)              | `port`   | `C`   | `9308`          | 协议 Exporter HTTP 端口                |
| [`kafka_jmx_exporter_enabled`](#kafka_jmx_exporter_enabled)| `bool`   | `C`   | `true`          | 启用内嵌 JMX Exporter Java Agent       |
| [`kafka_jmx_exporter_port`](#kafka_jmx_exporter_port)      | `port`   | `C`   | `9404`          | JMX Exporter HTTP 端口               |
| [`kafka_security`](#kafka_security)                        | `enum`   | `C`   | `plaintext`     | `plaintext` 或生产 `scram` 档位         |
| [`kafka_users`](#kafka_users)                              | `user[]` | `C`   | `[]`            | 用户凭据、ACL 与 Quota                   |
| [`kafka_topics`](#kafka_topics)                            | `topic[]`| `C`   | `[]`            | 声明式 Topic                          |
| [`kafka_rack`](#kafka_rack)                                | `string` | `I`   | 未设置             | Broker 故障域标签                       |
{.full-width .wide .expand}

`KAFKA_REMOVE` 参数组（3 项）：

| 参数                                      | 类型     | 层级      | 默认值     | 说明                          |
|:----------------------------------------|:-------|:-------:|:--------|:----------------------------|
| [`kafka_safeguard`](#kafka_safeguard)   | `bool` | `G/C/A` | `false` | 防止误删运行中的 Kafka 集群           |
| [`kafka_rm_data`](#kafka_rm_data) | `bool` | `G/C/A` | `null` | 整组默认删除，单成员默认保留 |
| [`kafka_rm_pkg`](#kafka_rm_pkg)         | `bool` | `G/C/A` | `false` | 移除时是否卸载 `kafka-stack` 软件包    |
{.full-width .wide .expand}

`kafka_cluster` 与 `kafka_seq` 必须定义；`kafka_role` 有真实默认值。集群角色要么全部省略，要么全部显式声明。


--------

## 身份与拓扑

### `kafka_cluster`

必填的集群身份。必须以字母或数字开头，只能包含字母、数字、下划线和连字符，最长 51 字符（保证按集群隔离的节点证书 `CN=pigsty-kafka-<cluster>` 不超过 X.509 64 字符上限）：

```yaml
kafka_cluster: kf-main
```

它用于发现完整集群成员、生成实例名和定位 Bootstrap Manifest。每次 `kafka.yml` 运行中被选中的集群都必须包含其全部成员：部分选择会被拒绝，选择多个完整集群或不加 `-l` 裸跑全部集群都是允许的。


### `kafka_seq`

必填的非负整数，在同一 `kafka_cluster` 中唯一，直接成为 KRaft `node.id`：

```yaml
10.10.10.11: { kafka_seq: 1 }
```

实例名派生为 `${kafka_cluster}-${kafka_seq}`。节点格式化后不要修改或复用仍有关联数据的序号。


### `kafka_role`

默认 `combined`，只接受：

| 值            | Kafka `process.roles` | 语义                     |
|:-------------|:----------------------|:-----------------------|
| `combined`   | `broker,controller`   | Broker 与 Controller 合设 |
| `broker`     | `broker`              | 纯 Broker               |
| `controller` | `controller`          | 纯 Controller           |
{.full-width}

集群所有成员都省略时一致使用 `combined`；只要任一成员显式设置，所有成员都必须显式设置。不提供旧角色别名。


### `kafka_cluster_id`

默认未设置，仅用于接管或恢复时断言现有集群身份，必须是 22 字符 Kafka UUID：

```yaml
kafka_cluster_id: MkU3OEVBNTcwNTJENDM2Qk
```

普通新建集群不要设置。角色会随机生成 Cluster ID，并写入每个成员的 `/etc/kafka/manifest.yml`。该参数不会重新标记现有数据；与 Manifest 或 `meta.properties` 冲突时会失败关闭。


### `kafka_rack`

可选的 Broker 故障域标签，渲染为 `broker.rack`：

```yaml
10.10.10.21: { kafka_seq: 4, kafka_role: broker, kafka_rack: az-a }
```

所有 Broker-capable 节点必须全部声明或全部省略。纯 Controller 不使用该值。修改 Rack 属于静态变化，会进入严格滚动，但不会重新分配既有副本。


--------

## 存储、JVM 与网络

### `kafka_data`

数据根目录，默认 `/data/kafka`：

```yaml
kafka_data: /data/kafka
```

角色固定派生 `${kafka_data}/data` 与 `${kafka_data}/metadata`。该路径必须是专用绝对路径，不能是 `/`、`/data`、`/var`、`/etc`、`/opt`、`/usr`、`/home`、`/root` 或 `/pg`。 不要在此混放其他文件。清理规则见 [`kafka_rm_data`](#kafka_rm_data)。


### `kafka_heap_opts`

Kafka JVM Heap，默认：

```yaml
kafka_heap_opts: '-Xms1G -Xmx1G'
```

生产应根据负载与内存压测设置，通常保持 `Xms` 与 `Xmx` 相同，并为操作系统 Page Cache 与其他进程留出足够内存。


### `kafka_port`

Broker/client 监听端口，默认 `9092`，只在 Broker-capable 节点监听。`plaintext` 模式使用 PLAINTEXT；`scram` 模式使用 SASL_SSL + SCRAM-SHA-512。


### `kafka_controller_port`

KRaft Controller 监听端口，默认 `9093`（Kafka KRaft 惯例端口），只在 Controller-capable 节点监听。与其他服务共用节点时请自行确认端口无冲突，角色不会自动检测跨服务端口占用。


四个公开端口必须彼此不同。Broker listener 绑定 `0.0.0.0`，Controller listener、Broker advertised address 与 Controller bootstrap address 固定使用 `inventory_hostname`，不另设地址参数。


--------

## `kafka_parameters`

默认 `{}`，是唯一的 Kafka 服务端参数逃生舱。所有键值对都会渲染到 Broker-capable 节点（`combined` / `broker`）；若其中包含 `num.partitions`，该键也会同时渲染到纯 Controller 节点（`controller`），保证控制面创建 Topic 时的默认分区数一致：

```yaml
kafka_parameters:
  num.partitions: 12
  num.network.threads: 6
  num.io.threads: 16
  log.retention.hours: 168
  log.segment.bytes: 1073741824
```

以下键或模式由角色拥有，不能通过该映射覆盖：

```text
process.roles
node.id
controller.quorum.*
listeners
advertised.listeners
listener.security.protocol.map
inter.broker.listener.name
controller.listener.names
log.dirs
metadata.log.dir
min.insync.replicas
default.replication.factor
offsets.topic.replication.factor
transaction.state.log.replication.factor
transaction.state.log.min.isr
share.coordinator.state.topic.replication.factor
share.coordinator.state.topic.min.isr
broker.rack
authorizer.class.name
super.users
allow.everyone.if.no.acl.found
sasl.*
ssl.*
listener.*
```

身份、监听器、安全、存储与复制策略必须保持单一权威；包含保留键时预检会直接失败。


--------

## 可观测性

### `kafka_jmx_exporter_enabled`

是否在该实例的 Kafka JVM 中启用 JMX Exporter Java Agent，默认 `true`。设为 `false` 后不加载 Java Agent，也不注册该实例的 JMX 抓取目标；独立的协议 Exporter 仍按原有规则运行。

修改此参数后需要针对完整集群运行 `./kafka.yml -l <cls>`，让 JVM 通过滚动重启加载新配置。只运行 `-t register` 仅更新监控目标，不会改变已经运行的 JVM。

关闭后，该实例的 JVM、KRaft、Broker 内部状态与实例存活指标及相应告警不可用。若整个集群都关闭 JMX，该集群还会从 Kafka Overview / Kafka Instance 的发现列表中消失，`KafkaDown` 无法继续检测它；Topic、Partition 与 Consumer Group 指标仍由协议 Exporter 提供。生命周期健康门禁使用 Kafka CLI/metadata 通道，不依赖 JMX。


### `kafka_jmx_exporter_port`

JMX Exporter HTTP 端口，默认 `9404`。仅在 [`kafka_jmx_exporter_enabled`](#kafka_jmx_exporter_enabled) 为 `true` 时监听并注册为 `job=kafka`。Infra 监控节点必须可以访问该端口；端点不因 `kafka_security: scram` 自动启用 HTTPS，应通过监控网络和防火墙保护。


### `kafka_exporter_port`

协议型 `kafka_exporter` HTTP 端口，默认 `9308`。角色只在按 `kafka_seq` 排序后的前两个 Broker-capable 节点配置、启动与注册；单 Broker 集群只运行一个。每次完整运行都会按当前放置刷新监控 Target 文件，并自动停止、禁用且删除未被选中节点上残留的 `kafka_exporter` 服务与单元文件。

Exporter 使用的 Kafka 协议版本、TLS/SCRAM 参数和副本放置均为角色内部约定，没有额外公开开关或 options 参数。


--------

## 安全与资源

### `kafka_security`

默认 `plaintext`，只接受：

| 值           | Broker/client            | Controller | 授权                      | 用途        |
|:------------|:-------------------------|:-----------|:------------------------|:----------|
| `plaintext` | PLAINTEXT                | PLAINTEXT  | 无                       | 开发或可信隔离网络 |
| `scram`     | SASL_SSL + SCRAM-SHA-512 | 双向 TLS     | StandardAuthorizer，默认拒绝 | 生产安全基线    |
{.full-width .wide .expand}

`scram` 同时配置 Pigsty CA 签发的节点证书、角色自有管理/监控/内部身份、TLS/SCRAM 与 ACL 启用顺序。安全模式写入 Bootstrap Manifest；集群格式化后，普通重跑不能把 `plaintext` 切换成 `scram`，也不能反向切换。

节点证书的有效期沿用 Pigsty 共享的 CA 参数 [`cert_validity`](/docs/infra/param#cert_validity)（默认 `7300d`），KAFKA 模块不提供独立的证书有效期参数。


### `kafka_users`

默认 `[]`，仅允许在 `scram` 模式声明。集合必须是对象列表，每个对象只接受 `name`、`password`、`acls`、`quota`；非对象条目或未知顶层字段会在资源收敛前失败：

```yaml
kafka_users:
  - name: order-service
    password: "{{ vault_kafka_order_password }}"
    acls:
      - resource: topic
        name: order.
        pattern: prefixed
        operations: [Read, Write, Describe]
      - resource: group
        name: order.
        pattern: prefixed
        operations: [Read]
      - resource: transactional_id
        name: order.
        pattern: prefixed
        operations: [Write, Describe]
    quota:
      producer_byte_rate: 10485760
      consumer_byte_rate: 20971520
```

约束：

- `name` 在列表中唯一，且不能使用角色保留的 `pigsty-monitor`、`pigsty-broker-a`、`pigsty-broker-b`；`password` 必填且必须是长度至少 12 个字符的引号字符串，应引用秘密管理系统；
- ACL `resource` 为 `topic`、`group`、`transactional_id`、`cluster`；
- `pattern` 为 `literal`（默认）或 `prefixed`；
- 操作为 `Read`、`Write`、`Create`、`Delete`、`Alter`、`Describe`、`ClusterAction`、`DescribeConfigs`、`AlterConfigs`、`IdempotentWrite`；
- Quota 键为 `producer_byte_rate`、`consumer_byte_rate`、`request_percentage`、`controller_mutation_rate`。

角色收敛声明用户的 SCRAM 密码，以及受支持资源上主机为 `*` 的 `ALLOW` 授权。先添加缺少的授权，再撤销多余的授权。**保留用户却省略 `acls` 等同于 `acls: []`，会撤销这些受管授权**。省略的 Quota 字段保持原值。从 `kafka_users` 中移除用户条目会停止管理该用户，已有凭据和授权仍在。


### `kafka_topics`

默认 `[]`。集合必须是对象列表，每个对象只接受 `name`、`partitions`、`replication_factor`、`config`；非对象条目或未知顶层字段会在资源收敛前失败：

```yaml
kafka_topics:
  - name: order.events
    partitions: 12
    replication_factor: 3
    config:
      min.insync.replicas: 2
      cleanup.policy: delete
      retention.ms: 604800000
```

预检（包括 `--check`）检查名称唯一性，要求分区数、RF 与 minISR 都是正整数，且 `minISR ≤ RF ≤ Broker 数`。minISR 优先读取 Topic 的 `config`，省略时沿用集群冻结值。多副本 Topic 若 `minISR = RF`，声明可以通过，但滚动重启会被阻止。实际执行时还会检查现有 Topic。

- Topic 不存在时幂等创建；
- Partition 只允许增加，减少会失败；
- RF 与现场不同时拒绝普通收敛，并要求显式 Reassignment；
- 只更新 `config` 中声明的键；
- 从列表中移除 Topic 永远不会删除 Topic。


--------

## 移除参数

以下 3 项参数属于 `KAFKA_REMOVE` 参数组（层级 `G/C/A`），用于控制 `kafka-rm.yml` 的行为；既可以在 `pigsty.yml` 中持久化配置（例如全局或集群级启用 `kafka_safeguard: true`），也可以在命令行通过 `-e` 临时覆盖。执行前必须显式确认目标集群与备份/重建意图，命令与完整语义见 [预置剧本](/docs/kafka/playbook)。


### `kafka_safeguard`

仅供 `kafka-rm.yml` 使用，层级 `G/C/A`，默认 `false`。设为 `true` 时，移除角色会在注销、退群、停服和删除之前直接中止；这是布尔保护开关，不会探测集群是否存活。


### `kafka_rm_data`

仅供 `kafka-rm.yml` 使用，层级 `G/C/A`，默认 `null`。整组下线默认删除，单成员缩容默认保留。`false` 同时保留数据和 `/etc/kafka` 恢复文件（包括 Manifest 和凭据副本）。`true` 允许清理经核验的存储和恢复文件，挂载点仅清理其下的 `data`、`metadata`。故障替换禁止清盘。详见 [集群下线](/docs/kafka/playbook#集群下线)。


### `kafka_rm_pkg`

仅供 `kafka-rm.yml` 使用，层级 `G/C/A`，默认 `false`。设为 `true` 时卸载平台映射中的 `kafka-stack` 软件包（Kafka、Kafka Exporter 与 JMX Exporter 载荷）；共享的 Java Runtime 不会被卸载。


--------

## 临时受保护运维变量

以下变量只通过命令行 `-e` 用于一次性运维动作，不属于持久配置参数，也不应写入 `pigsty.yml`：

| 动作     | 剧本          | 临时变量                                                              | 保护条件                                    |
|:-------|:------------|:------------------------------------------------------------------|:----------------------------------------|
| 门控滚动重启 | `kafka.yml` | `kafka_restart=true`（集群级 extra-var 或单主机变量）                        | 完整集群；经 Quorum 与 minISR 前后置门禁逐节点滚动（如升级包后） |
| 轮换内部凭据 | `kafka.yml` | `kafka_rotate_credentials=true`、`kafka_rotate_confirm=<cluster>`  | 健康、全员已格式化且无未完成旧轮换的 `scram` 集群          |
| 轮换证书   | `kafka.yml` | `kafka_rotate_certificates=true`、`kafka_rotate_confirm=<cluster>` | 健康、全员已格式化的 `scram` 集群                   |
| 故障替换 | `kafka-rm.yml` | `kafka_replace=true` | 仅一个成员，保留数据和软件包，每个受影响分区都有其他在线 ISR |
{.full-width .wide .expand}

两种轮换动作互斥，且必须以精确完整集群为目标。命令与完整语义见 [预置剧本](/docs/kafka/playbook)。
