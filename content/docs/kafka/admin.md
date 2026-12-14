---
title: 日常管理
weight: 4904
description: Kafka 集群的状态检查、Topic 与用户管理、配置变更、扩容缩容、故障节点替换与安全轮换。
icon: fa-solid fa-wrench
module: [KAFKA]
categories: [任务]
aliases: [/docs/pilot/kafka/admin]
---


KAFKA 模块把 Kafka 安装在 `/opt/kafka`，使用 Systemd 管理服务，并把持久意图保存在 `pigsty.yml`。节点上的生成文件不应手工修改。

以下 Kafka CLI 示例都使用角色生成的 `/etc/kafka/admin.properties`。即使当前是 `plaintext` 也建议始终保留 `--command-config`：切换到 `scram` 管理通道时命令结构不变。将 `<broker>:9092` 替换为可达的 `inventory_hostname` 与端口。

> [!NOTE] Console 工具的 --command-config 需要 Kafka 4.2+ CLI
> [KIP-1147](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1147:+Improve+consistency+of+command-line+arguments) 从 Kafka 4.2 起把所有 CLI 的配置文件参数统一为 `--command-config`、键值参数统一为 `--command-property`。节点上 `/opt/kafka/bin` 的 CLI 由 Pigsty 仓库提供（当前载荷 4.4.x），可直接使用；若从 4.1 或更早的外部 CLI 执行，Console Producer/Consumer 仍须使用旧名 `--producer.config` / `--consumer.config`。管理类工具（`kafka-topics.sh`、`kafka-configs.sh`、`kafka-acls.sh`、`kafka-consumer-groups.sh`、`kafka-metadata-quorum.sh` 等）一直使用 `--command-config`，不受影响。


--------

## 速查手册

| 操作                                    | 命令                                | 说明                               |
|:--------------------------------------|:----------------------------------|:---------------------------------|
| [**创建集群**](/docs/kafka/start)         | `./kafka.yml -l <cls>`            | 创建或收敛 Kafka 集群，裸跑处理全部集群          |
| [**扩容集群**](#扩容集群)                     | `./kafka.yml -l <cls>`            | 声明新成员后收敛：Broker 准入，Controller 加入 |
| [**缩容集群**](#缩容集群)                     | `./kafka-rm.yml -l <ip>`          | 退役成员：摘除 Voter 条目与 Broker 注册      |
| [**销毁集群**](/docs/kafka/playbook#集群下线) | `./kafka-rm.yml -l <cls>`         | 下线整个集群，默认删除数据                    |
| [**替换故障节点**](#替换故障节点) | `./kafka-rm.yml -l <ip> -e kafka_replace=true` | 先隔离旧机，保留分配，再用新机重入 |
| [**配置集群**](#配置集群)                     | `./kafka.yml -l <cls>`            | 修改清单后在门禁保护下滚动生效                  |
| [**滚动重启**](#配置集群)                     | `./kafka.yml -l <cls> -e kafka_restart=true` | 经门禁逐节点滚动重启全集群（如升级包后）     |
| [**管理 Topic**](#管理-topic)             | `./kafka.yml -l <cls>`            | 声明式创建 Topic、扩分区、改配置              |
| [**管理用户**](#管理用户与权限)                  | `./kafka.yml -l <cls>`            | 声明式收敛用户、ACL 与 Quota              |
| [**轮换密钥证书**](#轮换密钥与证书)                | `./kafka.yml -e kafka_rotate_...` | 受保护的内部凭据 / 证书轮换                  |
{.full-width}

集群定义与参数详见 [**集群配置**](/docs/kafka/config)，剧本语义详见 [**预置剧本**](/docs/kafka/playbook)，监控排障详见 [**监控告警**](/docs/kafka/monitor)。


--------

## 状态检查

在任意 Kafka 节点检查服务与最近日志：

```bash
systemctl status kafka
systemctl is-enabled kafka
journalctl -u kafka --since '-30 min' --no-pager
```

协议 Exporter 只在 `kafka_seq` 最小的至多两个 Broker-capable 节点运行。被选择的节点再检查：

```bash
systemctl status kafka_exporter
journalctl -u kafka_exporter --since '-30 min' --no-pager
```

检查监听器与指标端点：

```bash
ss -lntp | grep -E ':9092|:9093|:9308|:9404'
curl -fsS http://<kafka-ip>:9404/metrics | grep -E '^(jmx_scrape_error|kafka_server_raft_state|kafka_server_broker_messages_in_total)'
curl -fsS http://<exporter-ip>:9308/metrics | grep -E '^(kafka_brokers|kafka_topic_partitions)'
```

`kafka_up` 与 `kafka_exporter_up` 是 VictoriaMetrics 侧的记录指标，不一定出现在原始端点。启用 JMX 时，端点应包含 `jmx_scrape_error 0.0`、JVM 指标和与节点角色匹配的 `kafka_` 指标；若已显式关闭 JMX，跳过 `9404` 检查，并按 [**监控告警**](/docs/kafka/monitor#关闭-jmx-的影响) 核对指标缺失范围。


--------

## 健康检查

角色的生命周期门禁不依赖 JMX，而是通过同一管理通道检查动态 Quorum、不可用 Partition 与副本不足（逐分区 `min.insync.replicas` 校验在滚动预检阶段执行）：

```bash
sudo -u kafka /usr/local/bin/pigsty-kafka-health cluster \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties
```

返回 JSON 中 `healthy: true` 才表示该门禁通过。它适合只读诊断，但不能替代业务端到端验证。

该脚本还内置解析回归自检（`pigsty-kafka-health selftest`），每次剧本运行都会在安装后自动执行；若自检失败说明健康谓词本身不可信，应停止变更并排查。


--------

## KRaft 仲裁状态

从任一可用 Broker 查询动态 Quorum：

```bash
/opt/kafka/bin/kafka-metadata-quorum.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  describe --status
```

重点检查：

- `LeaderId` 存在且对应预期 Controller；
- `CurrentVoters` 与预期成员一致（加入中的新节点会先出现在 `CurrentObservers`）；
- `MaxFollowerLag` 与 `MaxFollowerLagTimeMs` 没有持续增长；
- Dashboard 中恰好有一个 Active Controller。

如需确认动态 Quorum（KIP-853）特性级别，可用 `/opt/kafka/bin/kafka-features.sh ... describe` 查看 `kraft.version`。

查看 Controller 复制状态：

```bash
/opt/kafka/bin/kafka-metadata-quorum.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  describe --replication
```

如果看到没有 Leader、成员长期落后或 Voter 集合与预期不一致，应先停止其他变更，保留日志、Manifest 与 `meta.properties` 证据再分析（`pigsty-kafka-health` 门禁同样直接解析 `describe --replication` 校验全部正式 Voter 在 `5000ms` 内完成拉取与追平，排除尚未晋升的 Observer；空闲 Leader 每 500ms 追加一条 no-op 记录，采样瞬间相差 1 条属于正常现象）。死掉的 Voter 用 [缩容](#缩容集群) 或 [替换故障节点](#替换故障节点) 流程摘除；不要手工改写 quorum 状态。


--------

## 管理 Topic

生产 Topic 应优先在 `pigsty.yml` 的 [`kafka_topics`](/docs/kafka/param#kafka_topics) 中声明：

```yaml
kafka_topics:
  - name: orders
    partitions: 12
    replication_factor: 3
    config:
      min.insync.replicas: 2
      retention.ms: 604800000
```

修改声明后运行剧本收敛：

```bash
./kafka.yml --check -l kf-main
./kafka.yml -l kf-main
```

角色会幂等创建 Topic、只增加 Partition，并只修改声明的配置键。RF 变化会失败并要求显式 Partition Reassignment；从清单中移除条目不会删除 Topic。

只读查看 Topic：

```bash
/opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  --list

/opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  --describe --topic orders
```

临时或外部管理的 Topic 可以使用 Kafka CLI 创建，但不会自动写回 `pigsty.yml`。不要让声明式与手工管理同时拥有同一个 Topic。Topic 删除是业务数据删除动作，必须走独立审批、精确名称确认和恢复方案，本文不提供通用删除命令。


--------

## 管理用户与权限

`kafka_security: scram` 时，应用身份应通过 [`kafka_users`](/docs/kafka/param#kafka_users) 管理：

```yaml
kafka_users:
  - name: order-service
    password: "{{ vault_kafka_order_password }}"
    acls:
      - resource: topic
        name: orders
        operations: [Read, Write, Describe]
      - resource: group
        name: order-worker
        operations: [Read]
    quota:
      producer_byte_rate: 10485760
      consumer_byte_rate: 20971520
```

角色收敛声明用户的 SCRAM 密码，以及受支持资源上主机为 `*` 的 `ALLOW` 授权。先添加缺少的授权，再撤销多余的授权。**保留用户却省略 `acls` 等同于 `acls: []`，会撤销这些受管授权**。省略的 Quota 字段保持原值。从 `kafka_users` 中移除用户条目会停止管理该用户，已有凭据和授权仍在。

请通过受保护的变量提供密码，避免把明文写入仓库或日志。

> [!WARNING] Kafka <= 4.4 切勿手工删除 SCRAM 凭据（KAFKA-20774）
> 在 Kafka 4.4 及以前版本中（上游已在 4.5 作为 [KAFKA-20774](https://issues.apache.org/jira/browse/KAFKA-20774) 修复），执行 `--delete-config SCRAM-SHA-512` 删除 SCRAM 凭据后，任何从空基线重建元数据镜像的 Broker（在下一次元数据快照前重启，或空盘新加入）都可能丢失 **全部** SCRAM 凭据并拒绝所有客户端与节点间认证。废止用户应清空其 ACL 并将密码重设为不落盘的随机串，而非删除凭据。详见 [常见问题：KAFKA-20774](/docs/kafka/faq#为什么-scram-凭据只重设密码而不删除kafka-20774)。


--------

## 验证消息读写

使用测试 Topic 做端到端验证。Console Producer/Consumer 使用同一客户端配置文件：

```bash
/opt/kafka/bin/kafka-console-producer.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  --topic ops-smoke
```

在另一个终端消费：

```bash
/opt/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  --topic ops-smoke \
  --from-beginning \
  --group ops-smoke-check
```

生产验收应从真实客户端网络执行，覆盖 DNS/`advertised.listeners`、证书校验、ACL、生产者 ACK、消费提交与端到端延迟，而不只验证 Broker 本机路径。


--------

## 管理 Consumer Group

列出和查看 Consumer Group：

```bash
/opt/kafka/bin/kafka-consumer-groups.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  --list

/opt/kafka/bin/kafka-consumer-groups.sh \
  --bootstrap-server <broker>:9092 \
  --command-config /etc/kafka/admin.properties \
  --describe --group order-worker
```

Lag 要结合消费速率与业务 SLO 判断：短暂积压可能是批处理行为，持续增长且消费速率低于生产速率才表示无法追平。重置 Offset 可能造成重复消费或跳过消息，必须有独立审批、精确 Group/Topic 确认与回放方案。


--------

## 配置集群

修改 `pigsty.yml` 后以完整集群为目标执行：

```bash
./kafka.yml --check -l kf-main
./kafka.yml -l kf-main
./kafka.yml -l kf-main -e kafka_restart=true      # 经门禁逐节点滚动重启全集群（如升级包后）
./kafka.yml -l kf-main -t kafka_provision        # 仅收敛动态资源
```

角色根据现场健康和 systemd 进程启动时间与静态配置文件修改时间的比对自动选择路径：

- 集群不健康或停止：只启动已停止的 Controller，恢复并追平 Quorum 后再启动 Broker（若恢复前存在挂起的 Controller Observer 晋升，也会继续完成晋升）；若同时存在静态变化，仍在线成员随后进入严格滚动；
- 存在待加入的 Controller-capable 节点：逐个以 Observer 追平后 `add-controller` 提升为 Voter；
- 健康集群新增纯 Broker：逐个格式化、启动并确认注册；
- 健康集群存在静态变化（或指定 `kafka_restart=true`）：严格逐节点滚动，每节点重启前后执行 Controller 多数派与最近追平（`<= 5000ms`）、Offline Partition、Under Replicated Partition、逐分区生效 `min.insync.replicas`（`min(min.insync.replicas, RF)`）与 ISR 追平门禁；`min.insync.replicas >= RF`（`RF > 1`）的 Topic 会立即快速失败并阻断滚动，单副本 Topic 打印告警后放行；单 Controller、单 Broker 与双 Controller（两个声明 Controller 均已是活跃正式 Voter）分别独立豁免对应预检并给出告警提示；
- 没有静态变化：不重启 Kafka。

`./kafka.yml -l kf-main -t kafka_provision` 适合单独应用资源变更，例如在滚动重启前修正 Topic 的 `min.insync.replicas`。须选中完整、已投用的集群，成员状态可读且有可用的管理 Broker。不要同时指定重启或轮换。这个入口会按需更新管理 Broker 上的辅助脚本、应用已冻结的集群 minISR、收敛用户（`scram` 模式含监控用户）和 Topic。它不会渲染静态配置、重启服务或刷新监控目标。


--------

## 扩容集群

健康集群可以直接在清单中声明新成员：`kafka_role: broker`、`combined` 或 `controller` 都可以。为新节点分配从未使用过的 `kafka_seq`（一台主机同一时间只能属于一个 Kafka 集群），确保节点已被 Pigsty [**纳管**](/docs/node/admin#添加节点)，然后仍以完整集群为目标：

```bash
./node.yml  --check -l 10.10.10.14    # 纳管新节点
./kafka.yml --check -l kf-main        # 先空跑
./kafka.yml -l kf-main                # 逐个准入 / 加入新成员
```

角色按成员类型自动选择路径，每次只处理一个新节点：

- **纯 Broker**：格式化、启动，并验证 Broker 已注册且未 Fenced；
- **Combined / Controller**：以 `--no-initial-controllers` 全新格式化、以 Observer 身份启动并追平元数据，再通过 `add-controller` 提升为 Voter，最后验证其已进入 Voter 集合且集群完整健康。

两点提醒：

- 新增 Controller-capable 节点会改变所有成员的 `controller.quorum.bootstrap.servers`，因此存量节点会随之执行一轮门禁保护下的严格滚动，属于预期行为；
- 扩出偶数个 Controller 时角色会打印警告：偶数 Quorum 不提升容错能力，请尽量保持奇数。

新 Broker 加入不会迁移已有 Partition。必须另外生成、评审并监控 `kafka-reassign-partitions.sh` 计划，控制磁盘/网络负载并准备回退。"服务已注册"不等于"扩容完成"。

复制策略也不会随 Broker 数自动放大。尤其是 Kafka 4.x 的
`default.replication.factor` 不能动态修改：由 1 Broker 扩到 3 Broker 后，它仍为初建的
RF=1，未来未显式指定 RF 的 Topic 也仍按 RF=1 创建。应先完成既有 Partition
Reassignment，再规划 Controller 高可用或维护窗口，最后让新的静态默认值通过完整集群
安全滚动生效；不能为了改默认值绕过停机门禁。


--------

## 缩容集群

先把待退役的主机留在清单中。用 `kafka-topics.sh --describe` 检查所有 Topic 的 `Replicas` 列，按迁移计划把该 Broker 上的副本全部迁走，包括内部 Topic。等到迁移完成、ISR 追平后再次检查。只迁走 Leader 仍会留下副本，预检会拒绝退役。

```bash
./kafka-rm.yml -l 10.10.10.13 --check
./kafka-rm.yml -l 10.10.10.13
```

每次只退役一个成员。剩余 Broker、Controller 和 Quorum 必须满足 [成员退役条件](/docs/kafka/playbook#成员退役)。默认保留数据、`/etc/kafka` 和软件包。核实退役成功后才从清单删除该成员，再对剩余完整集群运行 `./kafka.yml -l kf-main`，复核 Voter、Broker、ISR 与监控目标。若要下线最后一个成员，按 [集群下线](/docs/kafka/playbook#集群下线) 操作。


--------

## 替换故障节点

如果只是进程停止且磁盘完好，先对完整集群运行 `kafka.yml` 尝试恢复。确认旧机无法恢复时，**先隔离旧主机**，保留清单中的 IP、`kafka_seq` 和角色。确认每个受影响分区至少还有一个在线的同步副本。

```bash
./kafka-rm.yml -l 10.10.10.13 -e kafka_replace=true --check
./kafka-rm.yml -l 10.10.10.13 -e kafka_replace=true
```

替换模式保留副本分配，拒绝清盘或卸包。旧主机不可达时，剧本通过幸存节点退役旧身份，不会清理旧机。如果仍能检测到不可达节点上的活跃 Kafka 进程，预检会拒绝继续。确保旧主机不能再次入网。

确认退役成功后，在同一 IP 上准备一台空盘新机。先纳管新机，再让整个集群收敛。

```bash
./node.yml -l 10.10.10.13
./kafka.yml -l kf-main
```

核对新节点的注册和已有副本分配，待 ISR 与 Quorum 恢复后再处理下一个成员。


--------

## 变更地址与端口

角色固定使用 `inventory_hostname` 作为 Broker advertised address 与 Controller bootstrap address。修改清单地址、`kafka_port` 或 `kafka_controller_port` 会影响客户端元数据、Broker 通信或 Quorum，属于静态高风险变更；必须同步检查 DNS、证书 SAN、路由、防火墙、Bootstrap 地址、监控 Target 与所有成员。


--------

## 轮换密钥与证书

已格式化且健康的 `scram` 集群支持两种互斥的受保护动作：内部凭据轮换和证书轮换。两者都要求精确完整集群、匹配的 `kafka_rotate_confirm` 确认字符串，并且建议先执行 `--check`。凭据轮换在 `pigsty-broker-a|b` 双槽位间切换并同步轮换 `pigsty-monitor`，全员滚动完成后将退下的备用槽位重设为不落盘的随机密码（绝不删除 SCRAM 凭据，规避 KAFKA-20774）。证书轮换由同一 Pigsty CA 就地重签按集群隔离（`CN=pigsty-kafka-<cluster>`）的节点证书，新旧证书互信，通过严格滚动逐节点生效。

具体命令和失败语义见 [**预置剧本：受保护轮换**](/docs/kafka/playbook#受保护轮换)。安全模式本身是 Bootstrap-only 属性；这些动作不等于支持 `plaintext` 到 `scram` 的在线迁移。


--------

## 数据保护与恢复

Kafka 的数据保护依赖跨故障域副本、正确的 minISR、生产者 ACK 和经过演练的恢复流程。当前角色不提供 Kafka 数据备份、自动 Broker Drain（计划内缩容需先手工 Reassignment）或跨地域灾难恢复。

发生磁盘或节点故障时：

1. 先查看 Kafka Overview/Instance、Quorum、ISR、Offline Partition 与 Under Min ISR；
2. 保存 `journalctl -u kafka`、节点指标、Manifest、`server.properties` 与 `meta.properties` 证据；
3. 确认节点角色、`node.id`、Cluster ID、Directory ID 与剩余副本可用性；
4. 节点确认无法恢复时，先隔离旧机，再按 [替换故障节点](#替换故障节点) 流程使用 `kafka_replace=true`。磁盘尚存时先尝试恢复服务，保留 `meta.properties`。
5. 对 Reassignment、RF 变更等数据搬迁操作仍使用独立评审的运行手册。


--------

## 日志诊断

```bash
journalctl -u kafka -f
journalctl -u kafka_exporter -f
journalctl SYSLOG_IDENTIFIER=kafka --since today
journalctl SYSLOG_IDENTIFIER=kafka_exporter --since today
```

VictoriaLogs/Grafana 查询：

```text
job:syslog unit:kafka
job:syslog app:kafka
job:syslog unit:kafka_exporter
```

常见诊断顺序是：服务日志 → 监听端口 → 管理通道健康 → 动态 Quorum → Broker/Partition/ISR → 客户端地址与证书/ACL → Consumer Lag。详细面板与告警映射见 [**监控告警**](/docs/kafka/monitor)。
