---
title: 预置剧本
weight: 4905
description: 使用 kafka.yml 与 kafka-rm.yml 执行动态 KRaft 生命周期、严格滚动、资源收敛、轮换与下线。
icon: fa-solid fa-scroll
module: [KAFKA]
categories: [任务]
aliases: [/docs/pilot/kafka/playbook]
---


KAFKA 模块提供两个剧本：[`kafka.yml`](https://github.com/pgsty/pigsty/blob/main/kafka.yml) 用于部署 Apache Kafka 4.1+ 动态 KRaft 集群并收敛其安全、
资源与监控状态；[`kafka-rm.yml`](https://github.com/pgsty/pigsty/blob/main/kafka-rm.yml) 用于下线集群或移除成员。

> [!WARNING] 集群完整性约束
> 每个被选中的 `kafka_cluster` 必须包含其全部成员：部分选择会在写入前失败；选择一个集群、多个完整集群或不加 `-l` 裸跑全部集群都是允许的。先对完全相同的目标执行 `--check`；真实运行前仍需人工核验备份/重建意图、容量、业务窗口、回退方案与变更批准。


--------

## `kafka.yml`

```bash
./kafka.yml --check -l kf-main                  # 先空跑
./kafka.yml -l kf-main                          # 创建或收敛单个集群
./kafka.yml                                     # 裸跑：一次创建/收敛清单中的所有 Kafka 集群
./kafka.yml -l kf-main -e kafka_restart=true    # 经门禁逐节点滚动重启全集群（如升级软件包后）
./kafka.yml -l kf-main --skip-tags kafka_launch # 节点可达的降级集群下跳过 Kafka 启动/滚动，仅收敛资源与监控
```

Limit 规则是：**每个被选中的集群必须完整**。可以选择一个集群、多个集群，或不加 `-l` 对全部集群裸跑（集群内严格串行、集群间并发推进）；但部分选择某个集群的成员会被直接拒绝。

检查模式验证公开 API、完整集群、角色、Rack、端口、Manifest 与可检查的文件变化，但会跳过格式化、服务启动和实时健康验收。因此 `--check` 成功不等于运行时一定成功。


--------

## 执行阶段

`kafka.yml` 本身是一个薄封装：单一 Play 依次执行 `node_id` 与 `kafka` 两个角色，与 `pgsql.yml` 的结构一致。角色内部把生命周期拆成六个任务阶段；所有跨节点排序（并行 Bootstrap、逐个 Controller 加入、逐个 Broker 准入、严格逐节点滚动）由启动阶段统一负责：

| 阶段   | 标签                | 作用                                                     |
|:-----|:------------------|:-------------------------------------------------------|
| 身份预检 | `kafka-id`        | 派生并断言身份、集群完整性、角色、Rack、端口与保留键                      |
| 安装   | `kafka_install`   | 创建 `kafka` 系统用户，安装 `java-runtime` 与 `kafka-stack` 软件包  |
| 配置   | `kafka_config`    | 读取/恢复/创建 Manifest，安装辅助脚本，签发安全材料，渲染配置，检查静态配置加载状态，判定生命周期路径，格式化空存储 |
| 启动   | `kafka_launch`    | 收敛不健康集群、逐个加入 Controller 与准入 Broker、严格滚动，定型 Manifest 并退役已轮换的备用凭据槽位 |
| 资源收敛 | `kafka_provision` | 收敛动态 minISR、用户凭据、ACL、Quota 与声明式 Topic，报告内部 Topic RF 漂移 |
| 监控   | `kafka_monitor`   | 配置协议 Exporter 并注册 VictoriaMetrics Target               |
{.full-width .wide .expand}

Play 使用 `any_errors_fatal: true`。某个阶段失败时，后续危险推进会停止；修正原因后可以重跑完整集群，角色会从现场状态和 systemd 启动时间戳对比配置文件 mtime 恢复，而不是盲目重复格式化。


--------

## 生命周期路径

配置阶段使用角色自有管理通道判断集群健康，并选择唯一后续路径：

### 冷启动、首次部署或修复

当集群停止或健康谓词不通过时，进入 Converge：

1. 启动所有 Controller-capable 节点；
2. 等待 Controller listener 与动态 Quorum Leader；
3. 首次 Bootstrap 时验证初始 Controller Directory ID 已进入现场 Quorum；若恢复的是全停的已定型集群且存在尚未完成晋升的待加入 Controller Observer，恢复后继续完成 `add-controller` 晋升；
4. 启动纯 Broker；
5. 等待 Broker listener 并要求完整集群健康；
6. 只有集群已通过健康验收（且所有声明的 Controller 均已成为正式 Voter，而非停留在 Observer 状态）后，才完成 Manifest 定型。

JMX 不参与生命周期门禁：启动、准入与滚动的判定完全基于角色自有的 Kafka CLI/metadata 管理通道。


### 健康集群新增 Broker 或 Controller

新格式化的 `kafka_role: broker` 逐个准入：启动后要求它已经注册且未 Fenced 才继续下一个。

新的 Combined/Controller 节点则逐个加入动态 Quorum：已 Commission 的集群以 `--no-initial-controllers` 全新格式化该节点，它以 Observer 身份启动并追平元数据，随后角色执行 `add-controller` 将其提升为 Voter，并用健康后置检查确认它进入 Voter 集合且集群完整健康。加入流程可重入：中断后重跑会从现场状态继续；若其 `node.id` 在 Quorum 中残留着死去前任的 Voter 条目，配置阶段会快速失败并给出先行 `kafka-rm.yml` 退役的确切命令。

准入/加入只证明服务成为成员；已有 Partition 不会自动迁移到新 Broker，必须另行执行显式 Reassignment。


### 健康集群静态变化

当任一静态输入文件的新近时间晚于当前 Kafka 进程启动时间（或显式指定 `kafka_restart=true` / 证书轮换）时，严格滚动每次只处理一个节点：

- 重启前检查 Controller 多数派、全部正式 Voter 最近完成追平（`<= 5000ms`）、Offline Partition、Under Replicated Partition，以及移除目标后各多副本 Partition 的剩余 ISR 是否满足生效的 `min.insync.replicas`（`min(min.insync.replicas, RF)`）；对于 `min.insync.replicas >= RF`（`RF > 1`）的 Topic，预检会立即快速失败并给出修复提示；单副本 Topic（`RF = 1`）打印警告后放行；
- 单 Controller 与单 Broker 豁免相互独立：单 Controller 仅跳过 Controller 多数派检查（仍有其他 Broker 时保留 Broker `min.insync.replicas` 预检），单 Broker 仅跳过 Broker 预检，各自打印短暂中断提示；双 Controller 集群仅在两个声明的 Controller 均已确认为正式活跃 Voter（绝非待晋升 Observer）时跳过 Controller 多数派损失检查（仍保留 Broker `min.insync.replicas` 预检）并输出告警提示；
- 重启后要求目标 Controller 回到 Voter 且重新追平、目标 Broker 注册且未 Fenced、其副本重新进入 ISR；
- 任一门禁失败立即停止后续节点。

如果故障修复与静态变化同时存在，Converge 只启动已停止的成员，不并行重启仍在线成员；Quorum 恢复并追平后，尚未加载的静态变化继续进入严格滚动。

如果没有静态文件晚于进程启动时间，Kafka 不重启。动态资源变化仍会在资源收敛阶段在线生效。


--------

## 任务标签

`kafka.yml` 主要标签（六个阶段按顺序共享前一阶段派生的 fact，因此仅 `kafka_install` 与 `register` 可单独作为入口执行）：

| 标签                                            | 阶段/作用                                                  |
|:----------------------------------------------|:-------------------------------------------------------|
| `id` / `node-id`                              | 通过 `node_id` 角色推导主机身份                                  |
| `kafka-id`                                    | 始终执行的身份、完整集群与拓扑派生断言                                    |
| `kafka_install`                               | 安装阶段总入口，含 `kafka_user`、`kafka_pkg`（可单独运行）              |
| `kafka_config`                                | Manifest、辅助脚本、安全材料、运行配置、静态状态检测、生命周期判定与存储格式化           |
| `kafka_launch`                                | Converge、逐节点入群与门控滚动重启、Manifest 定型与备用凭据退役                |
| `kafka_provision`                             | 动态 minISR、Topic、User、ACL 与 Quota 收敛                    |
| `kafka_monitor` / `monitor`                   | 协议 Exporter 配置与清理（`kafka_exporter`）及监控注册总入口            |
| `kafka_register` / `register` / `add_metrics` | 仅刷新 VictoriaMetrics 文件发现 Target（可单独运行）                  |
{.full-width}

`kafka-rm.yml` 主要标签：

| 标签                                              | 阶段/作用                                    |
|:------------------------------------------------|:-----------------------------------------|
| `kafka-id`                                      | 始终执行的身份与路径安全断言（`always`）                 |
| `kafka_safeguard`                               | 始终执行的防误删保险检查（`always`）                   |
| `kafka_retire`                                  | 真子集退役时经幸存成员摘除 KRaft Voter（停服前）与注销 Broker（停服后） |
| `kafka_deregister` / `deregister` / `rm_metrics` | 移除 VictoriaMetrics 文件发现 Target           |
| `kafka`                                         | 停止并禁用 `kafka_exporter` 与 `kafka` 服务      |
| `kafka_config`                                  | 停止并禁用服务，并删除 Exporter 配置、Systemd 单元/环境文件与健康脚本 |
| `kafka_data`                                    | 真子集时先执行 `kafka_retire`（Voter 与 Broker）并停服，再按 `kafka_rm_data` 删除数据根目录与 `/etc/kafka`（跳过 `kafka_retire` 时拒绝真子集删盘） |
| `kafka_pkg`                                     | 按 `kafka_rm_pkg` 卸载 `kafka-stack` 软件包    |
{.full-width}

正常配置变更应运行完整 `kafka.yml`，让角色自行选择生命周期路径。仅 `kafka_install` 与 `register` 支持作为独立入口；若集群处于降级态（所有选中机器可被 Ansible 访问且至少一台 Broker 可响应管理请求，如进程停止或副本未追平），可通过 `--skip-tags kafka_launch` 跳过 Kafka 启动与滚动重启，继续收敛用户、ACL、Quota、Topic 与监控（监控阶段仍可能更新 `kafka_exporter`），期间渲染的配置会在下一次完整运行时滚动生效。不要用 `-t kafka_config` 或只限制单节点来绕过完整状态机。


--------

## 身份、格式化与 Manifest

角色在写配置前校验：

- 每个被选中的集群包含其全部成员；
- `kafka_seq` 唯一，角色全部省略或全部显式；
- 至少一个 Controller 和一个 Broker；
- Rack 在所有 Broker-capable 节点上全有或全无；
- 端口有效、互不冲突，角色自有键未被 `kafka_parameters` 覆盖；
- Manifest、安全模式、`meta.properties` 与现场集群身份一致。

新集群随机生成 Cluster ID 和初始 Controller Directory ID，并以显式动态 Quorum 模式格式化每个节点。已有 `${kafka_data}/metadata/meta.properties` 时在本地验证 Cluster ID 与 Node ID；初始 Controller Directory ID 只在首次 Bootstrap 启动后与现场 Quorum 比对，Commission 之后成员关系以 Raft 现场状态为准。角色不会自动重新格式化已有存储。

Bootstrap Manifest 的权威副本位于每个集群成员上：

```text
/etc/kafka/manifest.yml
```

`scram` 集群的每个成员另有 `/etc/kafka/secrets.yml`；管理节点不保存任何 Kafka 状态，每次运行时从任一成员副本解析。活集群是运行事实权威，但普通剧本不会在冲突时擅自改写任何一方：

- 所有成员都没有 Manifest 副本而存储已格式化时，失败关闭并提示先在任一成员上恢复该文件；
- 已定型（commissioned）的 Manifest 存在而所有数据盘为空时失败关闭（若仅为首次引导未完成格式化留下的未定型 Manifest，则自动丢弃并重新生成）；
- Cluster ID、安全模式或 Controller Identity 冲突时失败关闭；
- 新节点的 `node.id` 在 Quorum 中残留前任 Voter 条目时快速失败，要求先用 `kafka-rm.yml` 退役。

不要删除 `meta.properties`、Manifest 或 Secret 来绕过保护。


--------

## 静态变更检测与可恢复重跑

Kafka 仅在进程启动时读取静态配置。对每个处于 `active` 状态的节点，角色直接将 `systemd` 记录的 UTC 启动时间（`ExecMainStartTimestamp`）与静态输入文件（`/etc/kafka/server.properties`、`/etc/kafka/log4j2.yaml`、`/etc/kafka/jmx_exporter.yml`、`/etc/default/kafka`、`/etc/systemd/system/kafka.service`，以及 `scram` 模式下的 `/etc/kafka/pki/kafka.pem` 和 `/etc/pki/ca.crt`）的修改时间比对；任一文件晚于进程启动时间即触发门控滚动重启，无需维护额外状态文件。

如果前一次执行在渲染完新配置后于重启前中断，下一次完整重跑仍会自动检出这些较新的配置文件并继续完成滚动。


--------

## 资源收敛与监控注册

完整健康后，资源收敛与监控阶段依次：

1. 收敛角色拥有的动态 cluster minISR；
2. 幂等处理 `kafka_users` 的凭据、ACL 与声明 Quota；
3. 幂等处理 `kafka_topics` 的创建、Partition 增长与显式配置；
4. 检查内部 Topic RF 漂移，但不自动 Reassignment；
5. 在按 `kafka_seq` 排序后的前两个 Broker-capable 节点配置并启动协议 Exporter，同时停止并清理其余节点上残留的旧协议 Exporter 服务；
6. 在全部 Infra 节点刷新文件发现 Target。

每个实例对应一个 Target 文件，启用时的 JMX 目标与（被选中节点的）协议 Exporter 目标都在同一 `kafka` 采集任务下。关闭 JMX 且未放置协议 Exporter 的实例会写入空列表 `[]`：

```text
/infra/targets/kafka/<kafka_instance>.yml
```

Target 文件每次完整运行按当前 Exporter 放置与 JMX 开关刷新；Target 的删除由 `kafka-rm.yml` 的注销步骤完成。修改 `kafka_jmx_exporter_enabled` 后必须完整运行剧本以滚动重启 JVM；单独注册不会改变 Java Agent 的运行状态。


--------

## 受保护轮换

轮换变量是一次性 extra-vars，不应写入 `pigsty.yml`。两种动作互斥，每次只能执行其一；前提是所有成员已格式化、集群健康、安全模式为 `scram`、角色自有 Secret 材料存在，且 `kafka_rotate_confirm` 与集群名完全一致。

### 内部凭据轮换

```bash
./kafka.yml --check -l kf-main \
  -e kafka_rotate_credentials=true \
  -e kafka_rotate_confirm=kf-main

./kafka.yml -l kf-main \
  -e kafka_rotate_credentials=true \
  -e kafka_rotate_confirm=kf-main
```

角色拥有两个超级用户槽位（`pigsty-broker-a|b`，供 Broker 间通信与管理通道复用）及 `pigsty-monitor`（供 `kafka_exporter` 使用）。凭据轮换先通过活管理通道为备用槽位写入新密码并更新 `pigsty-monitor` 密码，随后写回 `/etc/kafka/secrets.yml` 并逐节点严格滚动（滚动期间旧活跃槽位保持有效）；全部节点切到新槽位后，角色将退下的备用槽位重设为一个不落盘的随机密码（**绝不删除**，以规避 [KAFKA-20774](/docs/kafka/faq#为什么-scram-凭据只重设密码而不删除kafka-20774)）。轮换若中途中断，不带轮换参数直接重跑 `./kafka.yml` 即可收尾；在备用槽位仍可登录期间，新的轮换请求会被拒绝。


### 证书轮换

```bash
./kafka.yml --check -l kf-main \
  -e kafka_rotate_certificates=true \
  -e kafka_rotate_confirm=kf-main

./kafka.yml -l kf-main \
  -e kafka_rotate_certificates=true \
  -e kafka_rotate_confirm=kf-main
```

角色使用同一 Pigsty CA 在共享 PKI 树（`files/pki/kafka/`）中就地重签每节点私钥与证书（按集群隔离的 `CN=pigsty-kafka-<cluster>`），更新节点上的 PEM 证书包并进入严格滚动。新旧证书由同一 CA 签发、彼此互信，因此不需要分阶段互换信任；健康预检失败时不会开始轮换，节点上的现有证书保持不变。


--------

## `kafka-rm.yml`

移除动作不在 `kafka.yml` 中，而是使用独立的 [`kafka-rm.yml`](https://github.com/pgsty/pigsty/blob/main/kafka-rm.yml) 剧本。
该剧本 **强制要求非空 `-l/--limit`**，裸跑会在进入角色前失败；`-l` 选中一个集群的 **全部成员** 即为集群下线，选中 **真子集** 即为成员退役，执行顺序如下：

1. 经幸存成员摘除 KRaft Voter 条目（`kafka_retire`，仅真子集退役时执行，且 **在停服与删盘之前运行**；要求 Quorum 可读，若 Quorum 不可读或 `remove-controller` 失败立即终止整个 Play，不继续停服或删除数据）；
2. 注销 VictoriaMetrics Target（`kafka_deregister`）；
3. 停止并禁用 `kafka_exporter` 与 `kafka` 服务（`kafka`）。全集群下线且 `kafka_rm_data=true` 时，会先对 Kafka 发送 `SIGKILL` 立即结束，避免全员同退无 Quorum 响应而触发 180 秒受控停机超时；成员退役与 `kafka_rm_data=false` 仍走优雅停服；
4. 经幸存成员注销 Broker 注册（`kafka_retire`，仅真子集退役时在停服后执行 `kafka-cluster.sh unregister`，仅容忍已未注册的幂等返回，其余错误失败中止）；
5. 删除 Exporter 配置、Systemd 环境/Unit 与辅助脚本（`kafka_config`）；
6. 删除数据目录与节点上的 `/etc/kafka` 恢复状态（`kafka_data`，受 `kafka_rm_data` 控制）；
7. 可选卸载软件包（`kafka_pkg`，受 `kafka_rm_pkg` 控制）。

在任何退群、注销或停服前，角色还会验证 `kafka_data` 是专用的安全绝对路径：不含 `.`/`..` 路径段，且不能是 `/`、`/data`、`/var`、`/etc`、`/opt`、`/usr`、`/home`、`/root` 或 `/pg`。
防误删开关是 `kafka_safeguard`：设置为 `true`（命令行或清单中）时剧本直接中止，不删除任何东西。身份冲突、Exporter 异常或一般启动失败都不是删除数据的理由——先用 [`kafka.yml`](#kafkayml) 收敛并读取失败原因。


### 集群下线

```bash
./kafka-rm.yml -l kf-main                          # 移除集群：注销监控、停服务，默认删除数据与 /etc/kafka 恢复状态
./kafka-rm.yml -l kf-main -e kafka_rm_data=false   # 保留磁盘数据与 /etc/kafka 恢复状态，只移除服务集成
./kafka-rm.yml -l kf-main -e kafka_rm_pkg=true     # 同时卸载 kafka-stack 软件包（共享的 Java 运行时不会卸载）
```

> [!CAUTION] 永久删除
> `kafka_rm_data` 默认为 `true`：一次默认参数的 `kafka-rm.yml` 就会删除所选节点的数据/KRaft 元数据与 `/etc/kafka` 恢复状态。剧本没有确认字符串等额外闸门，执行前必须人工核对 `-l` 目标、备份或明确重建意图，并评估生产者/消费者影响。


### 成员退役

```bash
./kafka-rm.yml -l 10.10.10.13                      # 退役单个成员：先摘除 Voter 条目，再停服、注销 Broker 并清理本机
```

部分退役要求 `-l` 之外至少保留一个 Broker-capable（`combined`/`broker`）成员和一个 Controller-capable（`combined`/`controller`）成员；
两者可以是同一台 Combined 节点。缺少任一幸存锚点时，剧本会在退群、注销或停服前失败。
剧本先在目标服务尚未被停服前通过幸存成员执行 `remove-controller` 摘除目标的 KRaft Voter 条目（多成员时严格串行，支持将双 Voter 缩容为单 Voter；若集群中同时存在已死节点与存活待缩容节点，必须先退役已死节点以恢复 Quorum 可写），成功后再注销监控、停止本机服务，最后通过幸存成员执行 `unregister` 注销 Broker 注册并清理本机数据。
元数据操作委派给幸存成员，因此对已经死亡、无法连接的目标节点同样适用——这也是 [替换故障节点](/docs/kafka/admin#替换故障节点) 的第一步。
Voter 摘除与 Broker 注销均采用失败关闭（fail-closed）策略，仅容忍目标已不在 Voter 列表或已未注册（`no longer registered` / `IdNotRegisteredException`）的幂等重入场景；真实运行后仍应检查现场 Quorum、Broker 注册和副本健康。

退役自动化不等于免除规划：缩容后剩余 Controller 应保持奇数并构成多数派，剩余 Broker 数不能低于现有 Topic 的最大 RF；若被退役 Broker 仍持有 Partition 副本，剧本会打印警告——计划内缩容应当先完成 Reassignment 排空。


--------

## 剧本边界

两个剧本都不会自动完成 Partition Reassignment 与数据均衡、Topic/用户删除、`plaintext` 到 `scram` 的在线迁移、版本升级与 Feature Level 终结、数据备份与灾难恢复，也不部署 Connect、Schema Registry、MirrorMaker、Cruise Control 等生态组件。完整清单见 [模块边界](/docs/kafka#当前边界)；日常只读检查和资源管理见 [日常管理](/docs/kafka/admin)。
