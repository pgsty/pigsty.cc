---
title: 管理预案
weight: 4984
description: VAULT 集群管理 SOP：创建、检查、扩缩容、重建成员、更新配置与证书、备份、恢复、升级与销毁。
icon: fa-solid fa-building-columns
module: [VAULT]
categories: [任务]
---

以下是一些常见的 VAULT 管理任务 SOP（预案）：

- [创建集群](#创建集群)：如何初始化 VAULT 集群？
- [检查状态](#检查状态)：如何查看集群、成员与 Raft 的状态？
- [管理员凭据](#管理员凭据)：如何安全地使用 root token？
- [添加成员](#添加成员)：如何向现有集群添加新成员，或从单节点扩容到三节点？
- [移除成员](#移除成员)：如何从集群中摘除老成员？
- [重建成员](#重建成员)：成员数据损坏或更换硬件时如何处理？
- [更新配置](#更新配置)：如何刷新配置与证书？
- [本地代理](#本地代理)：如何更新四节点示例的 HAProxy 后端？
- [VIP 入口](#vip-入口)：持有 VIP 的成员故障、或者要摘除它时如何处理？
- [备份](#备份)：快照如何生成，如何手工备份与异地保存？
- [恢复快照](#恢复快照)：如何回滚数据，或在数据全部丢失后重建集群？
- [升级版本](#升级版本)：如何升级 OpenBao 软件包？
- [销毁集群](#销毁集群)：如何销毁 VAULT 集群，以及之后如何重新创建？

更多问题请参考 [FAQ：VAULT](/docs/vault/faq)。


------

## 创建集群

使用 [`demo/vault`](/docs/conf/vault/) 时，按模板页部署和验证 [**本地代理**](#本地代理)。下面演示另一种接入方式，在 [**配置清单**](/docs/setup/config) 中为 `vault` 分组启用 L2 VIP，并通过 `node_etc_hosts` 解析 [**服务域名**](/docs/vault/config/#服务域名)。

```yaml
vault:
  hosts:
    10.10.10.11: { vault_seq: 1 }
    10.10.10.12: { vault_seq: 2 }
    10.10.10.13: { vault_seq: 3 }
  vars: { vault_cluster: vault, node_cluster: vault, vip_enabled: true, vip_vrid: 129, vip_address: 10.10.10.8 }
```

确保这些节点已经完成 NODE 纳管（包括 VIP），然后执行 [`vault.yml`](/docs/vault/playbook#vaultyml) 剧本即可：

```bash
./node.yml  -l vault               # 纳管节点，并在 vault 节点集群上配置 L2 VIP
./node.yml  -t node_hosts          # 将 vault.pigsty 写入所有节点的 /etc/hosts
./vault.yml -l vault               # 创建 vault 集群，也可以使用 bin/vault-add
```

剧本完成后，请立即备份管理节点的配置清单与 `files/pki/`，将快照和解封密钥分开保管。核实 [**定时备份**](#备份) 能运行，并在隔离环境演练恢复。





------

## 检查状态

`bao` 客户端的环境变量由 `/etc/profile.d/bao.sh` 设置：`BAO_ADDR` 指向本机的 `https://127.0.0.1:8200`，`BAO_CACERT` 优先使用全局可读的 `/etc/pki/ca.crt`，缺失时回退到 `/etc/openbao/tls/ca.crt`。
在已部署 NODE CA 的成员节点上，登录会话（如 `dba` 或 `root`）可直接执行无需令牌的状态检查：

```bash
bao status                         # 无需令牌：初始化、封印、HA 角色与 Raft 索引
```

一个正常的 standby 成员会输出类似如下的信息：

```text
Key                      Value
---                      -----
Seal Type                static
Recovery Seal Type       shamir
Initialized              true
Sealed                   false
Total Recovery Shares    5
Threshold                3
Version                  2.7.3
Storage Type             raft
Cluster Name             vault
HA Enabled               true
HA Mode                  standby
Active Node Address      https://10.10.10.13:8200
Raft Committed Index     1150
Raft Applied Index       1150
```

若节点未安装全局 `/etc/pki/ca.crt`，`/etc/openbao/tls/ca.crt` 仅对 `root` 与 `openbao` 组可读，此时需切换到 `root`（`sudo -i`）执行。

查看 Raft 成员与 Autopilot 健康状态需要管理员令牌（参见 [管理员凭据](#管理员凭据)）：

```bash
bao operator raft list-peers                 # Raft 成员列表：node_id、地址、角色、是否 voter
bao operator raft autopilot state            # Autopilot 视角：集群健康、容错数、各成员健康状态
```

健康检查接口无需令牌。已经配置域名解析的节点可以通过 VIP 检查，使用本地代理的节点请按 [**本地代理**](#本地代理) 一节检查。

```bash
curl -s --cacert /etc/pki/ca.crt 'https://vault.pigsty:8200/v1/sys/health?standbyok=true'   # 应答的成员已解封即返回 200
curl -s --cacert /etc/pki/ca.crt https://vault.pigsty:8200/v1/sys/leader                    # 当前 active 成员地址
```

不带 `standbyok=true` 时，只有 active 成员返回 `200`，standby 返回 `429`，被封印的成员返回 `503`。经 VIP 访问时，应答的成员可能是 standby，探活请带上这个参数。

在 Grafana 中，**Vault Overview** 面板展示了成员列表、角色、封印状态、Raft 复制延迟、快照时间等关键信息，参见 [监控告警](/docs/vault/monitor)。





------

## 管理员凭据

管理节点的 `files/pki/vault/init.json` 包含 root token 和恢复密钥。请通过安全渠道取用令牌，避免将其打印到日志或写入命令行。在成员上交互输入，完成操作后执行 `unset BAO_TOKEN`。

```bash
sudo -i
read -rs -p 'BAO_TOKEN> ' BAO_TOKEN && export BAO_TOKEN      # 粘贴 root token 后回车，输入不回显
bao operator raft list-peers
```

root token 拥有全部权限，请只在管理操作中短暂使用。日常给业务应用发放凭据时，请创建权限最小的 policy 与 AppRole，参见 [使用方法](/docs/vault/usage#为应用发放凭据)。

恢复密钥（5 份，阈值 3）在 auto-unseal 模式下 **不能用来解封**，它们用于 `bao operator generate-root` 等需要法定人数授权的操作，例如在 root token 遗失时重新生成一个。





------

## 添加成员

### 推荐方式：使用便捷脚本

```bash
# 首先在配置清单的 vault 分组中添加新成员定义（vault_seq 不能与现有成员重复），然后执行：
bin/vault-add 10.10.10.14
```

脚本会执行 `./vault.yml -l 10.10.10.14`：新成员签发证书、获取解封密钥，通过 Raft `retry_join` 加入现有集群并自动解封，同时注册到监控系统。
本例中新成员的序号大于原引导成员，不会执行初始化。

完成后，刷新现有成员的配置与证书（启用了 VIP 时一并刷新 keepalived 对端列表）：

```bash
./vault.yml -l 'vault,!10.10.10.14' -t vault_config,vault_launch
./node.yml  -l vault -t vip_refresh                # 若已启用 vip_enabled
```

配置或证书发生变化时，`vault_launch` 会逐个重启现有成员，使更新立即生效。


### 从单节点扩容到三节点

若扩容时决定改用 VIP，服务入口将从“域名指向成员”变成“域名指向 VIP”，现有成员的证书需要加入 VIP 地址：

1. 在配置清单中添加两个新成员，并在 `vault` 分组上配置 `node_cluster`、`vip_enabled`、`vip_vrid` 与 `vip_address`；
2. 纳管新节点并配置 VIP：`./node.yml -l vault`（已纳管的节点只需执行 `./node.yml -l vault -t node_vip`）；
3. 添加新成员：`bin/vault-add 10.10.10.12 10.10.10.13`；
4. 刷新原有成员的证书与配置，证书变化会触发它的重启：

   ```bash
   ./vault.yml -l 10.10.10.11 -t vault_config,vault_launch
   ```

5. 将 `node_etc_hosts` 中的 `vault.pigsty` 改为指向 VIP，然后执行 `./node.yml -t node_hosts` 刷新所有节点；
6. 检查 `bao operator raft list-peers` 中有三个 voter，`curl` 通过 VIP 访问 `/v1/sys/health?standbyok=true` 返回 `200`（不带这个参数时，VIP 落在 standby 上会返回 `429`）。

证书是否已经包含 VIP，可以在成员上用 `openssl x509 -in /etc/openbao/tls/server.crt -noout -ext subjectAltName` 检查（需要 root 权限）。
如果没有，删除管理节点上对应的 `files/pki/vault/vault-<seq>.crt` 后重新执行第 4 步。





------

## 移除成员

### 推荐方式：使用便捷脚本

执行前将原集群有效的 `files/pki/vault/init.json` 放回管理节点。**保留清单中的所有目标成员**，并确认所选 IP 仍在 `vault` 组内。脚本使用 `vault_rm_member_only=true`，选中整个集群时会中止。若启用 VIP，先按 [**VIP 入口**](#vip-入口) 的说明处理目标节点上的 keepalived。

```bash
bin/vault-rm 10.10.10.13          # 从集群中摘除 10.10.10.13
```

剧本先在一个保留成员上核对所有目标的节点 ID 与 Raft 地址。发现不匹配时不改成员表。预检通过后逐个执行 `bao operator raft remove-peer`，遇到无法摘除的成员就停止，不再处理后续成员或清理本地数据。此前成功的摘除不会回滚，重试前请用 `bao operator raft list-peers` 核实。

成功后，编辑配置清单删除该成员，再刷新其余成员的配置（启用 VIP 时一并刷新 keepalived 对端列表；详见 [永久退出 VIP 组](#vip-入口)）：

```bash
vi pigsty.yml                     # 从 vault 分组中删除 10.10.10.13
./vault.yml -l vault -t vault_config,vault_launch
./node.yml  -l vault -t vip_refresh                # 若已启用 vip_enabled
```

> [!WARNING] 注意容错能力
> 从三节点集群中摘除一个成员后，剩下的两个成员 **没有任何容错能力**。如果是为了替换故障节点，请尽快补充新成员；
> 生产环境更稳妥的做法是先添加新成员（临时变成四节点），再摘除老成员。

> [!WARNING] 启用了 VIP 时
> `vault-rm` 只移除 VAULT，不会改动节点上的 VIP。如果被移除的成员正持有 VIP，入口会立即中断，请先 [让出 VIP](#vip-入口)。
> 永久摘除成员后，还要让它所在的节点 [退出 VIP 组](#vip-入口)，这是 NODE 模块的操作。

> [!TIP] 摘除 active 成员前先让位
> 先在 active 成员上用管理员令牌执行 `bao operator step-down`。确认选出新的 active 后再摘除旧成员。Raft 让位与 VIP 漂移是两个独立操作。


### 手工方式：分步操作

如果需要保留被移除成员的本地数据与快照：

```bash
./vault-rm.yml -l 10.10.10.13 -e vault_safeguard=false -e vault_rm_data=false   # 摘除并停服，保留数据
```





------

## 重建成员

以下操作适用于仍有健康多数派且待重建主机可访问的多成员集群。先确认其余成员可读取原数据，管理节点有有效的 `files/pki/vault/init.json`。若目标持有 VIP，先 [**让出 VIP**](#vip-入口)。单节点故障请参照 [**恢复快照**](#恢复快照)，`bin/vault-rm <ip>` 会拒绝摘除唯一成员。

**重建期间不要修改清单。** 以下命令先将目标从 Raft 摘除，停服并删除该成员的本地 Raft 数据与快照。只有移除成功后，才会用原地址和 `vault_seq` 重新加入。

```bash
bin/vault-rm 10.10.10.13 && bin/vault-add 10.10.10.13
```

重建的成员从 active 同步数据。即使它的 `vault_seq` 最小，只要检测到其他已初始化成员，剧本就不会初始化新集群。确认 `bao operator raft autopilot state` 显示成员恢复健康，再恢复该节点的 VIP 服务。

若原主机彻底失联，先确保它不会重新上线。在健康的存活成员上用管理员令牌执行 `bao operator raft list-peers`，核对节点 ID 和地址。确认失联成员的 ID 确为 `vault-3` 后，才能执行以下命令。随后在管理节点用 `bin/vault-add 10.10.10.13` 加入准备好的同地址空白替代节点。

```bash
bao operator raft remove-peer vault-3
```





------

## 更新配置

VAULT 的配置都由剧本生成，请修改配置清单后重跑剧本，不要手工修改 `/etc/openbao/openbao.hcl`。

```bash
./vault.yml -l vault -t vault_conf,vault_launch     # 刷新配置文件，变化时逐个重启成员
```

`vault_launch` 先并行启动选中范围内已停止的服务。原本运行的成员只有在本次证书、解封密钥、服务配置或 systemd 单元变化时才逐台重启。每次重启已初始化的成员前，剧本检查清单中 **所有成员** 都可达且已解封，恰有一个 active，其余均为 standby。检查持续失败就中止。重启后先等该成员发现 leader，再处理下一台。

若上次运行写入配置后中断，先恢复集群健康，再执行 `./vault.yml -l vault -t vault_restart`。该标签即使文件未变化也会逐台重启原本运行的成员。重启 VIP 持有者时，入口可能短暂中断。

**更新证书**：服务端证书默认有效期为 20 年。如需重新签发（例如更换了 VIP 或域名），删除管理节点上对应的证书后重新执行：

```bash
rm -f files/pki/vault/vault-*.crt                   # 删除旧证书（私钥保留）
./vault.yml -l vault -t vault_cert,vault_launch     # 重新签发、分发，并逐个重启成员
```

**启用或更换 VIP**：VIP 地址会写入成员证书的 SAN。修改 `vip_address` 后先执行 `./node.yml -l vault -t node_vip`，再按上面的方式重新签发证书。





------

## 本地代理

[`demo/vault`](/docs/conf/vault/) 在每台节点的 `127.0.0.1:18200` 提供服务。成员机上的 `bao status` 默认连接本机 OpenBao 的 `8200` 端口，不能据此判断代理是否可用。

新增、摘除成员或更换 IP 后，先确认 Raft 成员列表，再更新清单中 `haproxy_services` 下 `openbao` 服务的 `servers`。在管理节点上对所有使用此代理的主机刷新配置。以下命令的范围对应四节点模板。

```bash
./node.yml -i pigsty.yml -l all -t haproxy_config
```

在每台代理主机上检查入口，正常时返回 `200` 且 `standby` 为 `false`。如连接失败，请分别检查本机 HAProxy、后端地址和端口、证书校验及 Raft 选主状态。

```bash
curl -fsS --cacert /etc/pki/ca.crt https://127.0.0.1:18200/v1/sys/health
```

------

## VIP 入口

启用 VIP 时，`vault.pigsty` 指向 VIP，由持有 VIP 的成员直接应答。VIP 由 NODE 模块的 keepalived 管理，VAULT 不参与：它在节点宕机或 keepalived 故障时自动漂移，但 **不跟随 OpenBao 进程的健康状态**。

进程崩溃时 systemd 会尝试重启 OpenBao 并自动解封。如果 VIP 持有者上的服务持续不可用或处于封印状态，即使 Raft 已选出新主，客户端仍可能无法通过 VIP 访问。`VaultVipDown` 只告警，不会执行切换。

**临时让出 VIP。** 在成员上用 `ip -4 addr` 核实当前持有者。先直连其他成员，确认已解封、有 leader 且能读取已知数据。停用 keepalived 会影响该节点管理的所有 VIP，以下示例适用于专用节点，假设故障节点为 `10.10.10.13`。在管理节点执行并验证入口。

```bash
ansible 10.10.10.13 -b -m systemd -a 'name=keepalived state=stopped'
curl -fsS --cacert files/pki/ca/ca.crt 'https://vault.pigsty:8200/v1/sys/health?standbyok=true'
```

确认入口能读取业务数据。故障成员恢复健康后，再执行 `ansible 10.10.10.13 -b -m systemd -a 'name=keepalived state=started'`。

**永久退出 VIP 组。** `vault-rm` 不会移除 NODE 的 VIP。下线专用节点时，先停用 keepalived，按 [**移除成员**](#移除成员) 完成 Raft 摘除，最后才能修改清单并刷新对端。

```bash
ansible 10.10.10.13 -b -m systemd -a 'name=keepalived state=stopped enabled=no'
```

如果该节点要整体下线，同样在从配置清单删除它之前执行 `bin/node-rm 10.10.10.13`，它会一并停掉 keepalived。





------

## 备份

每个成员从当前 **active** 成员拉取完整的 Raft 快照，默认写入 `/data/vault/backup/`（`vault_data` 下的 `backup/`），权限为 `0600`。
`/etc/cron.d/vault-backup` 按成员本地时间在每天 3 点这一小时内执行，分钟数为 `(vault_seq × 10) % 60`。同一成员上的任务通过 `flock` 串行执行，默认保留最近 7 份。

在任意成员上手工备份，最后一行输出快照路径。可选的正整数只调整本次清理的保留份数，下次定时任务仍按 7 份清理。

```bash
sudo /usr/local/bin/vault-backup
sudo /usr/local/bin/vault-backup 14
sudo journalctl -t vault-backup
```

NODE 默认安装 cron（EL 上为 cronie）和 logrotate。单独部署到最小化系统时，请确认已安装两者，并检查 `systemctl is-active cron`（EL 上为 `crond`）。即使没有调度服务，剧本也能写入定时任务文件并完成首次备份。

**VAULT 剧本会自动取回初始快照和整集群删数据前的最终快照**，保存在 `files/pki/vault/backup/`。首次取回中断后，在管理节点有 `init.json` 且该目录没有 `vault-*.snap` 时，重新运行 `./vault.yml -l vault` 会在最小序号成员上补拍并取回。定时快照留在各成员本地，请另行复制到异地。备份集要包含近期快照、对应的 `unseal.key`、原 `init.json`、配置清单与 CA 材料。请分开保管快照和解封密钥，定期演练恢复。

使用 [单节点 TDE](/docs/pgsql/admin/tde/) 时，初始快照早于密钥生成。`pgsql-tde.yml` 会另外取回 `files/pki/vault/backup/vault-tde-<pg_cluster>.snap`。请在密钥变更后重新备份，并保留可读的异地副本。

> [!CAUTION] 避免循环依赖
> 如果对象存储依赖 VAULT 中的 KES 密钥，请在能独立访问的位置另存一份快照和恢复材料。

### 修复备份

`backup.token` 仅能读取 `sys/storage/raft/snapshot`。成功后脚本更新 `/var/lib/node_exporter/textfile/vault.prom` 中的时间与大小。若成功指标缺失、为空，或令牌、脚本比上次成功的指标文件更新，`vault_backup` 会实际拍摄快照。验证失败后重跑仍会重试。单独运行该标签不会签发令牌，也不保证每次都拍摄快照。

若令牌失效，在管理节点放回原集群有效的 `files/pki/vault/init.json` 后执行以下命令，目标应包含最小序号成员。

```bash
./vault.yml -l vault -t vault_provision,vault_backup
```

令牌缺失、为空、被明确拒绝或策略不符时，剧本会签发新令牌并分发。查询超时等错误会中止执行。修复后在各成员运行 `sudo /usr/local/bin/vault-backup`，确认生成新文件并检查 [**备份指标**](/docs/vault/monitor#指标采集)。


------

## 恢复快照

**先判断故障范围。** 若仍有健康的 Raft 多数派，单个成员损坏时按 [**重建成员**](#重建成员) 处理。失去多数派时先排查节点、网络及数据挂载。全部成员报告未初始化也可能是数据盘没有挂载。

> [!WARNING] 恢复会覆盖集群状态
> 暂停业务写入，核实目标集群和快照时间。快照之后的密钥、令牌及租约变更都会丢失，依赖新密钥的数据可能无法解密。请在隔离环境中演练。始终保留匹配的 `unseal.key` 和原始管理材料。**不要使用 `-force` 跳过密钥检查。**

### 回滚到快照（集群仍然可用）

1. 用 `bao status` 找到 **active** 成员。先把选定的恢复快照复制到该成员上仅 root 可读的 `/root/restore.snap`，核对来源和校验和。恢复文件要放在自动清理目录之外，以免下一次备份淘汰它。
2. 在该成员执行 `sudo /usr/local/bin/vault-backup`，确认成功并异地保存回滚前的状态。使用当前集群的管理员令牌，在该成员的 root 登录终端执行以下命令。

   ```bash
   (
     set -e
     read -rs -p 'BAO_TOKEN> ' BAO_TOKEN
     test -n "$BAO_TOKEN"
     export BAO_TOKEN
     bao operator raft snapshot restore /root/restore.snap
   )
   ```

3. 等待 Raft 同步。恢复后使用快照时间点有效的管理凭据，完成 [**恢复验收**](#恢复验收)。如遇报错，先检查集群状态、快照完整性和解封密钥，再决定下一步。

### 从快照重建集群（数据全部丢失）

仅在确认原数据无法找回、旧成员不会重新上线、目标存储为空时使用。以下命令适用于单节点和按原清单重建的三节点集群。恢复期间隔离业务流量。管理节点上的命令从 Pigsty 项目根目录执行。**任何一步失败都应立即停止，查明原因后再继续。**

1. **准备原集群材料。** 确认有经过核验的原始快照、原清单和 CA，把对应的 32 字节 `unseal.key` 和原 `init.json` 放回 `files/pki/vault/`。若引导成员上还有 `/root/vault-init.json` 或同名 `.tmp`，先按 [**初始化保护**](/docs/vault/playbook#vaultyml) 核实并安全保存，切勿直接删除。

2. **在管理节点归档旧材料。** `init.json`、`backup.token`、`backup/vault-*.snap` 任一存在都会阻止空集群初始化。下例把三项移到活动目录之外，原 `unseal.key` 留在原位。记录输出的归档目录，后续步骤在同一个 Bash 会话中执行。

   ```bash
   pki=files/pki/vault
   archive=$(mktemp -d files/pki/vault-orig.XXXXXXXX) && (
     set -e
     test -s "$pki/init.json"
     test "$(wc -c < "$pki/unseal.key")" -eq 32
     for item in init.json backup.token backup; do
       if [ -e "$pki/$item" ]; then mv "$pki/$item" "$archive/"; fi
     done
     printf '%s\n' "$archive"
   )
   ```

3. **引导临时空集群。** 确认归档成功后，在管理节点运行 `./vault.yml -l vault`。此时新生成的 `init.json` 和初始快照属于临时集群。请使用第 1 步选定的原始快照。

4. **向临时集群恢复。** 将原始快照复制到临时集群 active 成员上的 `/root/restore.snap`，权限设为 `0600`。在 root 登录终端执行以下命令，交互输入 **临时集群** 的 root token。恢复成功后，临时凭据失效，原集群在快照时有效的凭据重新生效。

   ```bash
   (
     set -e
     read -rs -p 'BAO_TOKEN> ' BAO_TOKEN
     test -n "$BAO_TOKEN"
     export BAO_TOKEN
     bao operator raft snapshot restore /root/restore.snap
   )
   ```

5. **逐个重启全部成员。** 确认还原成功后，在管理节点执行以下命令。OpenBao 2.7.3 跨集群恢复后需要重新加载 Raft TLS 身份。此时成员可能暂时无法互认，请等全部成员重启后再检查集群健康。常规 `vault_restart` 的逐台健康检查可能在此期间中止。

   ```bash
   ansible vault -b -f 1 -m systemd -a 'name=openbao state=restarted'
   ```

6. **恢复原管理材料。** 在管理节点确认 `$archive` 指向第 2 步的归档，将临时集群的材料单独保存，放回原 `init.json` 和可用的原备份令牌。若更换了会话，先重新设置 `pki` 和 `archive`。

   ```bash
   (
     set -e
     test -s "${archive:?}/init.json"
     test "${pki:?}" = files/pki/vault
     tmp=$(mktemp -d files/pki/vault-temp.XXXXXXXX)
     mv "$pki/init.json" "$pki/backup.token" "$pki/backup" "$tmp/"
     install -m 0600 "$archive/init.json" "$pki/init.json"
     if [ -s "$archive/backup.token" ]; then
       install -m 0600 "$archive/backup.token" "$pki/backup.token"
     fi
     install -d -m 0700 "$pki/backup"
   )
   ```

### 恢复验收

- 用 `bao status -format=json` 核对 `cluster_id` 是否与原集群一致，确认各成员已解封并检查角色。用原管理凭据检查 `bao operator raft list-peers` 和 `bao operator raft autopilot state`。三节点应有 3 个 voter、1 个 active、`Healthy true` 和 `Failure Tolerance 1`。单节点只有 1 票，容错数为 0。
- 通过每个成员和实际服务入口读取已知的 KV 值，并用 Transit 解密一段快照前生成的密文。确认结果与恢复点一致。
- 在管理节点执行 `./vault.yml -l vault -t vault_provision,vault_backup`。按 [**修复备份**](#修复备份) 验证每个成员都能生成新快照。确认监控正常后再恢复业务流量。

如果解封后初始化失败，检查原审计目录 `/var/log/openbao/` 是否对 `openbao` 可写。快照包含审计设备配置，请勿关闭审计来绕过故障。依赖 VAULT 的服务应在其恢复后依次启动，例如 VAULT → KES → Silo → pgBackRest → PostgreSQL。





------

## 升级版本

`openbao` 软件包由 Pigsty Infra 仓库提供。升级是手工流程，请先更新本地软件仓库，并拍摄一份快照：

1. 在任意成员执行 `sudo /usr/local/bin/vault-backup`，将快照复制到安全位置。
2. 先逐个升级 **standby** 成员：升级软件包，`systemctl restart openbao`，等待 `bao status` 显示已解封，`bao operator raft autopilot state` 显示该成员健康，再处理下一个；
3. 最后升级 **active** 成员。它重启时，集群会选出新的 active 成员。

持有 VIP 的成员重启期间，VIP 入口会短暂不可用，可以先 [让出 VIP](#vip-入口) 再升级它。

```bash
ansible 10.10.10.12 -b -m package -a 'name=openbao state=latest'   # 升级单个成员的软件包
ansible 10.10.10.12 -b -m systemd -a 'name=openbao state=restarted'
```

跨大版本升级前，请阅读 [OpenBao 的发布说明](https://openbao.org/docs/release-notes/) 与升级指南。





------

## 销毁集群

要销毁整个 VAULT 集群，请使用 [`vault-rm.yml`](/docs/vault/playbook#vault-rmyml) 剧本或 `bin/vault-rm` 脚本。

> [!CAUTION] 危险操作
> 若没有可恢复的快照和匹配的解封密钥，销毁 VAULT 将使依赖它的加密数据与备份永久无法解密。
> 执行前请确认：没有任何消费者仍在使用 VAULT；管理节点上的 `files/pki/vault/` 完好。成员上的本地快照会随数据目录一起删除，剧本会先把一份最终快照回收到管理节点。

```bash
bin/vault-rm    # 输入固定字符串 vault 确认整组移除
# ./vault-rm.yml -l vault -e vault_safeguard=false    # 与上一条等价（无集群名交互提示）
```

默认移除整个集群时，剧本尝试列出 `tde/*` 与 `kes/*` 消费者，暂停 5 秒。查询失败只会发出警告，请自行核对依赖。随后核对管理节点和全部成员上的解封密钥均为 32 字节常规文件，且 SHA-256 一致。`--check` 也会校验密钥，但不会生成快照。

删除数据前，剧本先把一份最终快照取回管理节点的 `files/pki/vault/backup/`（`0600`）。停服后只清理 `vault_data` 下的 `raft/`、`backup/` 及受管的服务配置，保留父目录、其中的其他文件、审计日志和管理节点的密钥材料。整组移除不执行 `raft remove-peer`。

最终快照失败会阻止删除。仅当集群已损坏或从未初始化，且明确接受失去最后恢复机会时，才考虑跳过密钥校验和最终快照。

```bash
./vault-rm.yml -l vault -e vault_safeguard=false --skip-tags vault_snapshot   # 不拍最终快照，直接移除
```

**重新创建空集群。** 确认确实要从空状态开始后，参照 [**全损重建**](#从快照重建集群数据全部丢失) 第 2 步，将现有的 `init.json`、`backup.token` 和 `backup/` 归档到 `files/pki/vault/` 之外，再执行 `./vault.yml -l vault`。如原 `init.json` 已离线保管，保持离线并跳过示例中对该文件的存在检查。单独保留 `unseal.key` 不阻止初始化。旧快照仍需要原密钥，请妥善保存。
