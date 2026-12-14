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

> [!WARNING] 两个剧本的目标规则不同
> `kafka.yml` 要求选中每个目标集群的全部成员，省略 `-l` 时处理所有集群。`kafka-rm.yml` 必须指定单个集群的精确组名，或多节点集群中的一个成员。


--------

## `kafka.yml`

```bash
./kafka.yml --check -l kf-main                  # 先空跑
./kafka.yml -l kf-main                          # 创建或收敛单个集群
./kafka.yml                                     # 裸跑：一次创建/收敛清单中的所有 Kafka 集群
./kafka.yml -l kf-main -e kafka_restart=true    # 经门禁逐节点滚动重启全集群（如升级软件包后）
./kafka.yml -l kf-main -t kafka_provision      # 仅应用在线资源变更，不触发滚动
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
| `kafka_retire` | 通过幸存节点核对副本，移除 Voter，停服并注销 Broker |
| `kafka_deregister` / `deregister` / `rm_metrics` | 移除 VictoriaMetrics 文件发现 Target           |
| `kafka`                                         | 停止并禁用 `kafka_exporter` 与 `kafka` 服务      |
| `kafka_config`                                  | 停止并禁用服务，并删除 Exporter 配置、Systemd 单元/环境文件与健康脚本 |
| `kafka_data` | 成员退役时包含退群与停服。按移除策略处理数据与恢复文件 |
| `kafka_pkg`                                     | 按 `kafka_rm_pkg` 卸载 `kafka-stack` 软件包    |
{.full-width}

静态配置变更运行完整的 `kafka.yml`。单独安装和监控注册可分别用 `kafka_install` 与 `register`。不要单跑 `kafka_config` 绕过生命周期检查。

`./kafka.yml -l kf-main -t kafka_provision` 适合单独应用资源变更，例如在滚动重启前修正 Topic 的 `min.insync.replicas`。须选中完整、已投用的集群，成员状态可读且有可用的管理 Broker。不要同时指定重启或轮换。这个入口会按需更新管理 Broker 上的辅助脚本、应用已冻结的集群 minISR、收敛用户（`scram` 模式含监控用户）和 Topic。它不会渲染静态配置、重启服务或刷新监控目标。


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

`--check` 会读取成员状态并在控制机上校验资源声明，跳过在线资源收敛。实际执行时，资源脚本先逐个检查所有声明的 Topic，遇到分区缩减或 RF 不符会在写入资源前失败。后续变更逐项生效，失败不会自动回滚。完整剧本在集群恢复健康后依次执行以下操作。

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

[移除剧本](https://github.com/pgsty/pigsty/blob/main/kafka-rm.yml) 要求显式指定非空 `-l`。先保留原始清单，核对目标、备份和维护窗口，再对相同的参数执行 `--check`。设置 `kafka_safeguard: true` 会阻止移除。通过 `kafka_rm_data` 和 `kafka_rm_pkg` 控制清理范围，跳过关键移除阶段会被拒绝。

| 目的 | 选择目标 | 数据与 `/etc/kafka` 恢复文件 |
|:---|:---|:---|
| 集群下线 | 精确的同名清单组 `-l kf-main` | 默认删除，`-e kafka_rm_data=false` 可保留 |
| 永久缩容 | 只选一个已迁空副本的成员 | 默认保留，可显式指定 `-e kafka_rm_data=true` |
| 故障替换 | 只选一个成员并加 `-e kafka_replace=true` | 必须保留，软件包也必须保留 |
{.full-width .wide .expand}

### 集群下线

`-l` 必须与 `kafka_cluster` 字面相同，组内主机和选中主机必须恰好是全部成员。单机集群也使用组名。列出所有 IP、用通配符或组合多个组都不能代替组名。

```bash
./kafka-rm.yml -l kf-main --check
```

> [!DANGER] 整组下线默认删除数据
> 真正执行 `./kafka-rm.yml -l kf-main` 前先停止业务并确认可恢复。没有第二次交互确认。整组清盘时会强制结束 Kafka 主进程。需要保留数据时，把 `-e kafka_rm_data=false` 同时加到预检和执行命令中。

剧本检查成员身份、专用路径以及数据和元数据目录，停用 Kafka 与 Exporter，注销监控并清理运行文件。清盘时删除经核验的数据目录与 `/etc/kafka`。若数据根目录本身是挂载点，只删 `data` 和 `metadata`，保留挂载点与 `lost+found`。无关文件会阻止清盘。默认保留软件包，`kafka_rm_pkg=true` 可卸载 Kafka 栈，保留共享 Java 运行时。

整组清盘强制停止主进程后，systemd 可能保留 `ActiveState=failed` 和 `Result=signal`。用 `systemctl show kafka -p MainPID -p ActiveState -p Result` 确认 `MainPID=0`，再按所选策略核对数据、恢复文件和软件包。若进程仍在运行，请先排查停服失败的原因。

### 成员退役

每次只选一个成员。剩余清单中至少有一个 Broker 和一个 Controller，同一台 Combined 可以兼任。角色委托剩余 Broker 核对集群身份、Voter 集合、追平的多数派和副本分配。`--check` 也会做在线预检。变更期间暂停其他成员变更和分区迁移。

- **缩容** 前迁走全部副本，包括内部 Topic。任何残留分配都会阻止退役。
- **替换** 前隔离旧主机，保留副本分配。每个受影响的分区都必须另有一个在线的同步副本。无法访问的旧机不会被清理，不能让它重新上线。

若目标是 Voter，先在幸存成员上执行 `remove-controller`。随后停止目标服务，注销 Broker，再清理监控和运行文件，最后按策略处理数据与软件包。执行后核对 Quorum、Broker 注册和 ISR。参见 [缩容集群](/docs/kafka/admin#缩容集群) 与 [替换故障节点](/docs/kafka/admin#替换故障节点)。


--------

## 剧本边界

两个剧本都不会自动完成 Partition Reassignment 与数据均衡、Topic/用户删除、`plaintext` 到 `scram` 的在线迁移、版本升级与 Feature Level 终结、数据备份与灾难恢复，也不部署 Connect、Schema Registry、MirrorMaker、Cruise Control 等生态组件。完整清单见 [模块边界](/docs/kafka#当前边界)；日常只读检查和资源管理见 [日常管理](/docs/kafka/admin)。
