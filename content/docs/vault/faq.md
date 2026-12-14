---
title: 常见问题
weight: 4988
description: Pigsty VAULT 模块常见问题答疑
icon: fa-solid fa-circle-question
module: [VAULT]
categories: [参考]
---


--------

## VAULT 模块起什么作用？

VAULT 是整套 Pigsty 部署的 KMS（密钥管理服务）与机密存储。它主要服务于三类场景：

- **透明数据加密**：为 PGSQL `pg_tde` 保存主密钥，数据盘与数据库备份泄露时，没有 VAULT 中的密钥就无法解密；
- **对象存储加密**：为 MINIO（Silo）的 KES 服务端加密保存密钥；
- **业务机密管理**：业务应用通过 KV、Transit 与 AppRole 保存与使用密码、API 密钥，或者调用加密服务。

单节点 `fork/mimus` 与 `fork/pgtde` 可在部署同机 OpenBao 后运行 [`pgsql-tde.yml`](/docs/pgsql/admin/tde/)。三成员 VAULT 和 KES 需要自行配置接入。业务应用可在部署后按 [使用方法](/docs/vault/usage) 分配权限。




--------

## 为什么使用 OpenBao，而不是 HashiCorp Vault？

2023 年，HashiCorp 将 Vault 的许可证改为 BSL，此后的版本不再是开源软件，Pigsty 无法将其打包分发。
OpenBao 是在许可证变更之前分叉出来的社区版本，由 Linux 基金会托管，使用 MPL-2.0 许可证，API 与 Vault 基本兼容，Vault 的客户端库、工具与大部分文档都可以直接参考。

模块名使用 VAULT 而不是 OPENBAO，是因为它描述的是“密钥保险库”这一能力，而不是某个具体的引擎，这与 MINIO 模块使用 Silo 引擎的做法一致。




--------

## VAULT 集群使用多大规模合适？

开发、测试与演示使用 1 个成员即可；生产环境使用 3 个成员，按需配置本地 HAProxy 或 L2 VIP 作为高可用入口，参见 [集群配置](/docs/vault/config)。

VAULT 使用 Raft 共识，可用成员未超过半数时，集群将无法提供服务。3 个成员可以容忍 1 个成员故障。
2 个成员的集群不能容忍任何故障，可用性比单节点更低，剧本会打印警告，请把它当作扩缩容过程中的临时状态。




--------

## VAULT 不可用会有什么影响？

影响取决于消费者如何使用密钥：

- 已经在运行、并且已在内存中缓存了密钥的消费者，通常可以继续工作；
- 需要重新获取密钥的操作会失败：例如 `pg_tde` 加密的 PostgreSQL 重启，或者 KES 需要获取新的数据密钥时；
- 业务应用的机密读取与加解密请求都会失败。

因此，生产环境中 VAULT 的可用性应当不低于依赖它的数据库。VAULT 的告警 `VaultDown`、`VaultVipDown` 与 `VaultNoLeader` 都是 CRIT 级别。




--------

## 自动解封安全吗？

VAULT 使用 OpenBao 的 static seal：一把 32 字节的解封密钥保存在管理节点的 `files/pki/vault/unseal.key`，并分发到每个成员的 `/etc/openbao/unseal.key`，成员重启后自动解封，不需要人工输入密钥分片。

| 场景 | 能否防护 |
|:---|:---|
| 数据库磁盘、数据库备份、对象存储磁盘泄露 | **能**，没有 VAULT 中的密钥无法解密，这也是“密钥与数据分离”的核心 |
| VAULT 快照泄露 | **能**，没有 `unseal.key` 无法解开快照 |
| VAULT 成员节点被攻破 | 不能，自动解封的密钥就在节点上；没有 HSM 时，任何自动解封方案都是如此 |
| 管理节点被攻破 | 不能，这与 Pigsty 的现状一致，CA 私钥与全部密码本来就在管理节点上 |
| 数据库运行时被拿到 root 或超级用户权限 | 不能，透明加密只保护静态数据 |
{.full-width}

这是在可运维性与安全性之间的取舍：数据库重启不必等待人工解封。如果您的合规要求更严格，可以在部署后自行改用人工解封或外部 KMS 作为 seal，但这超出了当前 VAULT 模块的自动化范围。




--------

## 哪些文件必须备份？

请备份管理节点上的整个 `files/pki/` 目录，并把 VAULT 快照复制到异地：

- `files/pki/vault/unseal.key`：解封密钥，**丢失后所有快照都无法解开**；
- `files/pki/vault/init.json`：root token 与恢复密钥，是恢复后取得管理权限的凭据；
- `files/pki/ca/`：Pigsty CA，VAULT 的服务端证书由它签发；
- 任意一份较新的 Raft 快照：各成员的 `/data/vault/backup/`，或管理节点的 `files/pki/vault/backup/`。

定时快照留在各成员本地，管理节点只自动取回初始和最终快照。请把近期快照与匹配的 `unseal.key` 分开保管。详见 [**备份**](/docs/vault/admin#备份) 和 [**恢复快照**](/docs/vault/admin#恢复快照)。




--------

## 为什么执行 bao status 报 permission denied？

v4.7.0 的 `/etc/profile.d/bao.sh` 优先选择可读的 `/etc/pki/ca.crt`。如果当前会话仍使用旧设置，或公共 CA 文件不可读，`BAO_CACERT` 可能指向受限目录中的 `/etc/openbao/tls/ca.crt`，普通用户会看到以下错误：

```text
failed to read environment: Error loading CA File: open /etc/openbao/tls/ca.crt: permission denied
```

确认 `/etc/pki/ca.crt` 可读后，执行 `source /etc/profile.d/bao.sh` 并重试 `bao status`。




--------

## 为什么 vault.yml 拒绝初始化集群？

先检查网络、Raft 数据目录和挂载。若没有成员报告已初始化，且还有成员不可达，剧本无法安全判断集群状态，会停止初始化。

即使所有成员都报告未初始化，管理节点 `files/pki/vault/` 中只要有 `init.json`、`backup.token` 或 `backup/vault-*.snap`，也会阻止重新引导。只移走 `init.json` 不够。引导成员的 `/root/vault-init.json` 或同名 `.tmp` 也可能来自一次中断的初始化，请先 [**核对副本**](/docs/vault/playbook#vaultyml)。

已确认全损时，请按 [**从快照重建集群**](/docs/vault/admin#从快照重建集群数据全部丢失) 操作。若确实要创建 [**全新空集群**](/docs/vault/admin#销毁集群)，请先归档三项旧材料，保留原 `unseal.key`。




--------

## 为什么 vault-rm.yml 默认会被中止？

[`vault_safeguard`](/docs/vault/param#vault_safeguard) 与 `MYSQL` 模块的 `mysql_safeguard` 一样默认为 `true`。删除 VAULT 意味着删除其中全部密钥，使用这些密钥加密的数据与 **全部备份** 都会永久无法解密，影响范围远大于删除任何单个数据库集群。

确认目标与快照之后，请在命令行显式覆盖：`./vault-rm.yml -l <exact-target> -e vault_safeguard=false`，或者使用 `bin/vault-rm` 脚本。




--------

## 为什么指标抓取不需要令牌，又为什么走 HTTPS？

OpenBao 的 `/v1/sys/metrics` 默认需要令牌。VAULT 在监听器上开启了 `unauthenticated_metrics_access`，这样监控系统不需要持有任何 VAULT 凭据。
指标中只包含计数与状态，不包含任何机密内容。

OpenBao 的监听器只提供 TLS，指标与业务 API 共用 `8200` 端口。为了指标单独开放一个明文端口既增加暴露面，也没有必要，因此 VictoriaMetrics 直接使用 Pigsty CA 通过 HTTPS 抓取。




--------

## 为什么会出现 VaultBackupStale 告警？

某成员上次成功快照距今超过 26 小时，或没有成功时间指标，持续 5 分钟就会触发告警。

1. 检查 `systemctl is-active cron`（EL 上为 `crond`）与 `sudo journalctl -t vault-backup`。最小化镜像可能只有任务文件，没有运行中的调度服务。
2. 在该成员运行 `sudo /usr/local/bin/vault-backup`，检查能否找到 active、磁盘空间是否充足。令牌失效时先放回原 `init.json`，再按 [**修复备份**](/docs/vault/admin#修复备份) 操作。
3. 若快照已生成，检查 `/var/lib/node_exporter/textfile/vault.prom` 的成功时间和 node_exporter 的 textfile 采集器。必要时运行 `./node.yml -l vault -t node_exporter`。等下一轮采集与规则计算后再检查告警。




--------

## leader 频繁切换怎么办？

Raft 的 leader 依靠心跳维持任期，心跳超时就会触发重新选举。常见原因是成员之间网络抖动、磁盘延迟过高，或者宿主机负载过高导致进程长时间得不到调度（在资源超卖的虚拟机上尤其常见）。

可以在 Vault Overview 面板的 **Leader Elections**、**Follower Last Heartbeat** 与 **Raft Commit Time** 中观察选举次数、心跳间隔与提交延迟，再结合节点的 CPU、磁盘与网络监控定位原因。
偶尔的 leader 切换不会影响数据一致性，standby 会把请求转发给新的 active 成员。




--------

## 审计日志在哪里？

每个成员都启用了文件审计设备，审计日志写入本地的 `/var/log/openbao/audit.log`，由 logrotate 每天轮转，默认保留 7 份轮转文件，可以通过 [`vault_audit_retention`](/docs/vault/param#vault_audit_retention) 调整。审计日志中的敏感字段会由 OpenBao 进行 HMAC 处理。

standby 将业务请求转发给 active，由 active 记录审计；尚未担任过 active 的成员可能还没有 `audit.log`，这不表示审计配置失效。

审计日志不会被采集到 VictoriaLogs，移除 VAULT 时仍会保留。收到 `VaultAuditFailure` 时先检查空间和权限。**响应审计失败时，HTTP 500 也可能对应一次成功写入**。恢复审计后先核对实际结果，再决定是否重试。参见 [**审计故障处理**](/docs/vault/monitor#日志)。




--------

## 可以使用外部已有的 Vault 吗？

目前不可以。VAULT 模块只管理由 Pigsty 部署的 OpenBao 集群，不支持接入外部或托管的 HashiCorp Vault、OpenBao 以及云厂商 KMS。

业务应用可以直接访问已有的 Vault 服务。外部服务不在 Pigsty 的部署、监控和 `pgsql-tde.yml` 管理范围内。
