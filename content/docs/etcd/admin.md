---
title: 管理预案
weight: 3430
description: etcd 集群管理 SOP：创建，销毁，扩缩容，更新配置，RBAC 配置的详细说明。
icon: fa-solid fa-building-columns
module: [ETCD]
categories: [任务]
---


以下是一些常见的 etcd 管理任务 SOP（预案）：

- [创建集群](#创建集群)：如何初始化 etcd 集群？
- [销毁集群](#销毁集群)：如何销毁 etcd 集群？
- [环境变量](#环境变量)：如何配置 etcd 客户端，以访问 etcd 服务器集群？
- [RBAC 认证](#rbac-认证)：如何使用 etcd 的 RBAC 认证？
- [重载配置](#重载配置)：如何更新客户端使用的 etcd 服务器成员列表？
- [添加成员](#添加成员)：如何向现有 etcd 集群添加新成员？
- [移除成员](#移除成员)：如何从 etcd 集群移除老成员？
- [便捷脚本](#便捷脚本)：使用 `bin/etcd-add` 和 `bin/etcd-rm` 简化操作

更多问题请参考 [FAQ：ETCD](/docs/etcd/faq/)。


------

## 创建集群

要创建一个集群，首先需要在 [**配置清单**](/docs/setup/config/) 中定义 `etcd` 集群：

```yaml
etcd:
  hosts:
    10.10.10.10: { etcd_seq: 1 }
    10.10.10.11: { etcd_seq: 2 }
    10.10.10.12: { etcd_seq: 3 }
  vars: { etcd_cluster: etcd }
```

执行 [`etcd.yml`](/docs/etcd/playbook#etcdyml) 剧本即可。

```bash
./etcd.yml  # 初始化 etcd 集群
```

> [!NOTE] 架构变化：Pigsty v3.6+
> 自 Pigsty v3.6 起，`etcd.yml` 剧本专注于集群安装和成员添加，不再包含移除功能。所有移除操作请使用独立的 `etcd-rm.yml` 剧本。

对于已初始化的生产环境 etcd 集群，可以打开防误删保护 [`etcd_safeguard`](/docs/etcd/param#etcd_safeguard)，避免误删现有的 etcd 实例。





------

## 销毁集群

要销毁一个 Etcd 集群，请使用独立的 [`etcd-rm.yml`](/docs/etcd/playbook#etcd-rmyml) 剧本。默认的 `etcd_rm_data: true` 会删除本机数据与配置；请先确认没有 PostgreSQL 集群仍将它用作 DCS，并核验近期备份和精确目标名。

```bash
./etcd-rm.yml -l etcd                            # 确认后销毁整个 etcd 集群
./etcd-rm.yml -l etcd -e etcd_safeguard=false   # 仅在清单已启用保险时显式覆盖
```

或使用便捷脚本：

```bash
bin/etcd-rm                           # 移除整个 etcd 集群
```

移除剧本会尊重 [`etcd_safeguard`](/docs/etcd/param#etcd_safeguard) 防误删保险的配置。如果该参数设置为 `true`，剧本将在退群、注销、停服和删除之前中止；其默认值为 `false`，不能把未显式覆盖保险当作一次确认。

> [!WARNING] 注意
> 在移除 etcd 集群之前，请确保没有 PostgreSQL 集群正在使用该 etcd 作为 DCS 服务。否则会导致 PostgreSQL 高可用功能失效。




------

## 环境变量

Pigsty 默认使用 etcd v3 API（v3.6+ 已移除 v2 API 支持）。Pigsty 会在 etcd 节点上自动配置环境变量脚本 `/etc/profile.d/etcdctl.sh`，登录后会自动加载。

以下是 etcd 客户端配置环境变量的示例：

```bash
alias e="etcdctl"
alias em="etcdctl member"
export ETCDCTL_ENDPOINTS=https://10.10.10.10:2379
export ETCDCTL_CACERT=/etc/etcd/ca.crt
export ETCDCTL_CERT=/etc/etcd/server.crt
export ETCDCTL_KEY=/etc/etcd/server.key
```

Pigsty 自 v4.0 起为 etcd 默认启用 RBAC 认证，当前版本仍需配置用户认证：

```bash
export ETCDCTL_USER="root:$(cat /etc/etcd/etcd.pass)"
```

配置好客户端环境变量后，你可以使用以下命令进行 etcd CRUD 操作：

```bash
e put a 10 ; e get a; e del a   # 基本 KV 操作
e member list                    # 列出集群成员
e endpoint health                # 检查端点健康状态
e endpoint status                # 查看端点状态
```



------

## RBAC 认证

Pigsty 自 v4.0 起默认启用 etcd 的 RBAC（基于角色的访问控制）认证机制。在集群初始化时，`etcd_auth` 任务会自动创建 root 用户并启用认证。

**root 用户密码** 由 [`etcd_root_password`](/docs/etcd/param#etcd_root_password) 参数指定，默认值为 `Etcd.Root`。密码存储在 `/etc/etcd/etcd.pass` 文件中，权限为 `0640`（root 所有，etcd 组可读）。

**在生产环境中，强烈建议在全局配置（`all.vars`）中修改默认密码**：

```yaml
all:
  vars:
    etcd_root_password: 'YourSecurePassword'  # 全局参数（级别 G），修改默认密码

etcd:
  hosts:
    10.10.10.10: { etcd_seq: 1 }
    10.10.10.11: { etcd_seq: 2 }
    10.10.10.12: { etcd_seq: 3 }
  vars:
    etcd_cluster: etcd
```

**客户端认证方式**：

```bash
# 方式一：使用环境变量（推荐，已自动配置在 /etc/profile.d/etcdctl.sh）
export ETCDCTL_USER="root:$(cat /etc/etcd/etcd.pass)"

# 方式二：在命令行中指定
etcdctl --user root:YourSecurePassword member list
```

**Patroni 与 etcd 认证**：

Patroni 使用 [`pg_etcd_password`](/docs/pgsql/param#pg_etcd_password) 作为连接 etcd 的密码。如果留空，Citus 使用 `pg_shard` 作为密码，其他模式使用 `pg_cluster`。在生产环境中，建议为每个 PostgreSQL 集群单独设置 etcd 密码。



------

## 重载配置

如果 etcd 集群的成员发生变化（添加或移除成员），我们需要刷新对 etcd 服务端点的引用。目前 Pigsty 中有以下几处 etcd 引用需要更新：

| 配置位置            | 配置文件                                               | 更新方式                                                         |
|:----------------|:---------------------------------------------------|:-------------------------------------------------------------|
| etcd 成员配置与环境变量  | `/etc/etcd/etcd.conf`、`/etc/profile.d/etcdctl.sh`  | `./etcd.yml -l '<member-ip>' -t etcd_conf,etcd_launch` |
| INFRA 客户端配置     | `/etc/profile.d/etcdctl.sh`、`/infra/conf/patronictl.yml` | `./infra.yml -t env_etcd,env_patroni`                        |
| Patroni DCS 配置  | `/etc/patroni/patroni.yml`                         | `./pgsql.yml -t pg_conf,patroni_reload -e pg_reload=true`    |
| VIP-Manager 配置  | `/etc/default/vip-manager.yml`                     | `./pgsql.yml -t pg_vip -e pg_reload=true`                                      |
{.full-width .wide .expand}

**刷新现有 etcd 成员配置与客户端环境变量**：

每次只操作一个现有成员。将 `<member-ip>` 替换为该成员在清单中的 IP。每次重启后，在已配置 etcd 凭据的节点上运行 `etcdctl endpoint health --cluster`，确认所有端点健康后再操作下一个成员。

```bash
./etcd.yml -l '<member-ip>' -t etcd_conf,etcd_launch         # 刷新配置并重启这一个成员
./etcd.yml -t etcd_conf                                      # 仅刷新 /etc/etcd/etcd.conf、etcd.pass、etcd.service 与 /etc/profile.d/etcdctl.sh
```

`env_etcd` 在独立的 INFRA 节点上更新 `/etc/profile.d/etcdctl.sh`，在同时属于 `etcd` 组的节点上保留已有文件。同机部署时用 `etcd_conf` 刷新成员端点、证书路径和认证环境。若新登录后出现 `etcdserver: user name is empty`，先核对成员身份与文件读取权限，在该成员上重跑 `etcd_conf` 并重新登录。`env_patroni` 负责更新 `/infra/conf/patronictl.yml`。

**刷新 INFRA 节点客户端配置**：

```bash
./infra.yml -t env_etcd,env_patroni                          # 刷新 INFRA 节点的 /etc/profile.d/etcdctl.sh 与 /infra/conf/patronictl.yml
```

**更新 Patroni DCS 端点配置**：

```bash
./pgsql.yml -t pg_conf,patroni_reload -e pg_reload=true      # 重新生成并重载 patroni 配置
```

**更新 VIP-Manager 端点配置**（仅当使用 PGSQL L2 VIP 时需要）：

```bash
./pgsql.yml -t pg_vip -e pg_reload=true                      # 重新生成并重启 vip-manager
```

> [!NOTE] 提示
> 使用 `bin/etcd-add` 和 `bin/etcd-rm` 便捷脚本时，脚本会在操作完成后提示您需要执行的配置刷新命令。



------

## 添加成员

每次只扩一个节点。先确认现有投票成员健康，新节点已完成 [NODE 初始化](/docs/node/) 且目标数据目录为空。在 `etcd` 组中加入本次扩容的 IP，分配唯一的 `etcd_seq`。不要提前把尚未加入的其他新节点列入本次清单。剧本根据组内成员生成 `initial-cluster`。

### 推荐方式：使用便捷脚本

`bin/etcd-add` 校验目标并使用 `etcd_init=existing` 调用剧本。默认的 `etcd_learner: false` 会直接添加投票成员。若要先同步数据、再改变仲裁成员数，使用下面的分步流程。两种方式任选其一。

```bash
bin/etcd-add 10.10.10.11
```

### 手动方式：分步操作

以下示例在管理节点将 `10.10.10.11` 作为学习者加入。`etcd_member` 任务会执行 `etcdctl member add --learner=true`，不用另行添加。先确认只有新节点被选中。

```bash
./etcd.yml -i pigsty.yml -l 10.10.10.11 -e etcd_init=existing -e etcd_learner=true --list-hosts --list-tasks
./etcd.yml -i pigsty.yml -l 10.10.10.11 -e etcd_init=existing -e etcd_learner=true
```

在已配置 [客户端环境](#环境变量) 的现有投票成员上执行 `etcdctl member list -w table`。按名称和 Peer URL 核对新成员，记录它的十六进制 ID。确认它已启动、`IS LEARNER` 为 `true`，并在监控中检查该成员的 `etcd_server_has_leader` 为 1、`etcd_server_proposals_applied_total` 正在追平 Leader。新目标的首条采样可能稍有延迟。

启用认证时，尚未提升的学习者可能拒绝部分请求，导致 `endpoint status --cluster` 失败。使用现有投票成员的端点执行提升。将 `<member-id>` 替换成已核对的十六进制 ID。若 etcd 报告学习者尚未同步，等待追平后再试。

```bash
etcdctl member promote '<member-id>'
etcdctl member list -w table
etcdctl endpoint health --cluster
etcdctl endpoint status --cluster -w table
```

确认新成员的 `IS LEARNER` 已变为 `false`，所有端点健康且选出了同一位 Leader。直接添加投票成员时跳过 `member promote`，仍需完成这三项检查。随后按 [重载配置](#重载配置) 更新端点列表。

从一个投票成员扩到三个时，经过两票阶段需要两票全部在线。先完成第三个成员的添加和提升，再安排滚动重启。另见 [etcd 运行时成员管理](https://etcd.io/docs/v3.6/op-guide/runtime-configuration/#add-a-new-member)。


--------

## 移除成员

### 推荐方式：使用便捷脚本

使用 `bin/etcd-rm` 脚本是从 etcd 集群移除成员的 **推荐方式**：

```bash
bin/etcd-rm <ip>              # 移除指定成员
bin/etcd-rm <ip1> <ip2> ...   # 移除多个成员
bin/etcd-rm                   # 移除整个 etcd 集群
```

脚本会依次尝试以下操作：
- 从集群中优雅地移除成员
- 停止并禁用 etcd 服务
- 清理数据和配置文件
- 从监控系统中注销

底层移除角色会容忍部分退群与清理错误，因此脚本结束后仍必须核对 `etcdctl member list`、端点健康、剩余仲裁，以及目标服务和数据目录的实际状态。

### 手动方式：分步操作

要从 etcd 集群中删除一个成员实例，通常需要以下步骤：

1. **保持成员仍在配置清单中**：移除剧本需要清单里的 `etcd_seq`、集群成员和连接端点信息
2. **清理实例**：对目标运行 `etcd-rm.yml`；剧本会先尝试 `member remove`，再停服并按参数清理
3. **更新配置清单**：成功后再从配置清单中注释或删除该实例
4. **重载引用**：按 [重载配置](#重载配置) 刷新其余 etcd 成员及 Patroni/VIP-Manager 的端点

```bash
# 此时 <ip> 必须仍在 etcd 清单组中
./etcd-rm.yml -l <ip>                  # 自动退出集群并清理实例
# 成功后编辑 pigsty.yml 删除该成员，再刷新其余成员与客户端配置
```

不要在运行移除剧本前先从清单删除目标；`etcd-rm.yml` 的 `hosts: etcd` 将无法再选中它，也无法从清单推导实例身份和集群端点。
也不需要在移除剧本前后额外重复执行 `etcdctl member remove`。

> [!DETAILS]- 详细步骤：从 etcd 集群移除成员
> 让我们以一个 3 节点的 etcd 集群为例，从中移除 3 号实例。
>
> **方法一：使用便捷脚本（推荐）**
>
> ```bash
> $ bin/etcd-rm 10.10.10.12
> ```
>
> 脚本会尝试从集群中移除成员、停止服务并清理数据；结束后仍需按上文检查成员列表、仲裁与目标文件状态。
>
> **方法二：手动操作**
>
> 首先保持待删除成员仍在清单中，使用移除剧本：
>
> ```bash
> $ ./etcd-rm.yml -l 10.10.10.12
> ```
>
> 剧本会依次尝试以下操作：
> 1. 获取成员列表并找到对应的成员 ID
> 2. 执行 `etcdctl member remove` 从集群中踢除
> 3. 停止 etcd 服务
> 4. 清理数据和配置文件
>
> 剧本会自动查询成员 ID 并执行 `member remove`。只有在排障时需要手工完成这一步：
>
> ```bash
> $ etcdctl member list
> 429ee12c7fbab5c1, started, etcd-1, https://10.10.10.10:2380, https://10.10.10.10:2379, false
> 33631ba6ced84cf8, started, etcd-2, https://10.10.10.11:2380, https://10.10.10.11:2379, false
> 93fcf23b220473fb, started, etcd-3, https://10.10.10.12:2380, https://10.10.10.12:2379, false  # <--- 移除这个
>
> $ etcdctl member remove 93fcf23b220473fb  # 从集群中踢除
> Member 93fcf23b220473fb removed from cluster 6646fbcf5debc68f
> ```
>
> 手工踢除后仍需在目标尚存于清单时运行 `./etcd-rm.yml -l 10.10.10.12` 完成停服、注销和清理；其退出步骤找不到已删除的成员时会跳过。
>
> 确认成员已经离开现场集群、剩余成员保持仲裁且目标服务与文件符合预期后，才从配置清单中删除 `10.10.10.12`，并按 [重载配置](#重载配置) 刷新其余 Etcd 成员和所有客户端引用，移除成员至此完成。
>
> 重复以上步骤，可以移除更多成员，与 [添加成员](#添加成员) 配合使用，可以对 etcd 集群进行滚动升级搬迁。



------

## 便捷脚本

Pigsty v3.6+ 提供了便捷脚本简化 etcd 集群的扩容和缩容操作：

### `bin/etcd-add`

向现有 etcd 集群添加新成员：

```bash
bin/etcd-add <ip>              # 添加单个新成员
bin/etcd-add <ip1> <ip2> ...   # 添加多个新成员
```

脚本功能：
- 验证 IP 地址格式
- 自动设置 `etcd_init=existing` 参数
- 执行 `etcd.yml` 剧本完成成员添加
- 操作完成后提示配置刷新命令

### `bin/etcd-rm`

从 etcd 集群移除成员或整个集群：

```bash
bin/etcd-rm <ip>              # 移除指定成员
bin/etcd-rm <ip1> <ip2> ...   # 移除多个成员
bin/etcd-rm                   # 移除整个 etcd 集群
```

脚本功能：
- 提供安全警告和确认倒计时
- 自动执行 `etcd-rm.yml` 剧本
- 优雅地从集群中移除成员
- 清理数据和配置文件


--------

## 管理 Etcd 密码

[**`etcd_root_password`**](/docs/etcd/param#etcd_root_password) 参数定义了 etcd 集群的 root 用户密码。

要修改此密码，你需要访问到 etcd 端点，例如在 [**INFRA节点**](/docs/concept/arch/node#infra节点) 与 [**ETCD节点**](/docs/concept/arch/node#etcd节点) 上使用 [**管理用户**](/docs/deploy/admin) 执行：

```bash
e user passwd root  # 修改 etcd root 用户密码
```

然后你应该刷新所有对 etcd root 密码的引用，包括 INFRA 节点上的 Patroni 客户端配置与 etcdctl 客户端环境变量：

```bash
./infra.yml -t env_patroni    # 刷新 /infra/conf/patronictl.yml 对 etcd root 密码的引用
./etcd.yml  -t etcd_conf      # 刷新 /etc/etcd/etcd.pass 与 /etc/profile.d/etcdctl.sh
```
