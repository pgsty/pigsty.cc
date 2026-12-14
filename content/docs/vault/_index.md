---
title: 模块：VAULT
weight: 4980
description: 使用 Pigsty 部署 OpenBao 密钥管理集群，为透明加密、对象加密与业务应用提供统一的 KMS 与机密存储。
icon: fas fa-vault
module: [VAULT]
categories: [参考]
---

[OpenBao](https://openbao.org/) 是 HashiCorp Vault 改为 BSL 许可证之后，由社区分叉并在 Linux 基金会托管的开源密钥与机密管理系统（MPL-2.0），API 与 Vault 基本兼容。
Pigsty 的 **VAULT** 模块在固定分组 `vault` 上部署一套 OpenBao 集群，作为整套部署的 KMS（密钥管理服务）与机密存储，由 Pigsty 统一管理 TLS、自动解封、高可用入口、备份、监控与生命周期。

v4.7.0 的 VAULT 模块已正式可用。OpenBao 直接监听服务端口，四节点示例使用 NODE 管理的本地 HAProxy。

> 在单节点 [Mimus](/docs/conf/mimus/) 或 [Percona](/docs/conf/pgtde/) 上，可用 [`pgsql-tde.yml`](/docs/pgsql/admin/tde/) 将数据库密钥托管给同机 OpenBao。多成员集群与 MINIO KES 仍需手工接入。上线前请演练快照恢复。

VAULT 沿用 MINIO 模块与 Silo 引擎的命名先例：Pigsty 层使用模块名（`vault` 分组、`vault_*` 参数、`vault.yml` 剧本、`files/pki/vault/` 目录），操作系统层使用引擎名（`openbao.service` 服务、`/etc/openbao/` 配置目录、`bao` 命令行）。


--------

## 模块能力

VAULT 模块当前提供：

- **拓扑即模式**：1 个成员为实验环境，3 个成员为生产环境，没有额外的模式参数；使用 OpenBao 内置的 Raft 存储，不依赖 ETCD 或外部数据库
- **自动解封**：使用 static seal，32 字节解封密钥在管理节点生成并分发到各成员，节点重启后自动解封，无需人工输入密钥分片
- **安全初始化**　仅由最小序号成员在全组均可达、均未初始化且没有历史材料时执行一次初始化。详见 [**引导条件**](/docs/vault/playbook#vaultyml)
- **全链路 TLS**：使用 Pigsty CA 签发服务端证书，最低 TLS 1.3；客户端使用 `/etc/pki/ca.crt` 验证服务端身份
- **高可用入口**：[`demo/vault`](/docs/conf/vault/) 在每个节点上配置本地 HAProxy，转发到 active 成员。也可以为外部客户端配置 L2 VIP
- **开箱即用**：默认启用 `secret/`（KV v2）、`transit/`（加密即服务）与 `approle` 认证方式，部署完成即可供业务使用
- **滚动更新**：配置、证书、解封密钥或 systemd 单元变化时，逐个重启成员，并等待其重新入群后再处理下一个
- **每日快照**：每个成员每天从 active 成员拉取一份 Raft 快照，本地保留 7 份；集群首次初始化后立即生成一份快照并回收到管理节点
- **完整可观测性**：Prometheus 指标经 HTTPS 采集，14 条记录规则、7 条告警规则，以及 Vault Overview 监控面板；服务日志与备份日志进入 VictoriaLogs
- **删除护栏**：`vault_safeguard` **默认开启**（与 `MYSQL` 模块的 `mysql_safeguard` 一样默认设为 `true`）；删除时绝不触碰管理节点上的密钥材料


--------

## 模块架构

VAULT 模块依赖 [`NODE`](/docs/node) 模块完成节点纳管、软件仓库、共享 CA 及可选的 HAProxy 或 L2 VIP 配置，依赖 [`INFRA`](/docs/infra) 模块提供 VictoriaMetrics、VictoriaLogs、Grafana 与 Alertmanager。
VAULT 使用内置 Raft 存储，不依赖 [`ETCD`](/docs/etcd) 或 [`PGSQL`](/docs/pgsql)。下图展示三成员部署采用可选 L2 VIP 时的访问路径。`pgsql-tde.yml` 仅支持单节点拓扑。

```mermaid
flowchart LR
    subgraph CONSUMER [消费者]
        app[业务应用]
        tde["PGSQL pg_tde<br>（手工接入）"]
        kes["MINIO KES<br>（手工接入）"]
    end

    subgraph VAULT [VAULT]
        entry["vault.pigsty:8200<br>L2 VIP"]
        bao["OpenBao × 3<br>Raft 共识"]
    end

    subgraph NODE [NODE]
        node["软件仓库 / CA / VIP"]
    end

    CONSUMER -->|HTTPS| VAULT -->|依赖| NODE
    entry --> bao

    style CONSUMER fill:#3E668F,stroke:#2d4a66,color:#fff
    style VAULT fill:#5B9CD5,stroke:#4178a8,color:#fff
    style NODE fill:#FCDB72,stroke:#d4b85e,color:#333

    style app fill:#2d4a66,stroke:#1e3347,color:#fff
    style tde fill:#2d4a66,stroke:#1e3347,color:#fff,stroke-dasharray: 5 5
    style kes fill:#2d4a66,stroke:#1e3347,color:#fff,stroke-dasharray: 5 5
    style entry fill:#4178a8,stroke:#2d5a7a,color:#fff
    style bao fill:#4178a8,stroke:#2d5a7a,color:#fff
    style node fill:#d4b85e,stroke:#b89a4a,color:#333
```

在一套 Pigsty 部署中，只需要一套 VAULT 集群。各消费者可通过本地代理或服务域名访问它，使用各自独立的 mount、policy 与凭据实现隔离。

信任根放在管理节点上：解封密钥、root token 与恢复密钥都保存在 `files/pki/vault/` 目录中，与 Pigsty CA 私钥 `files/pki/ca/ca.key` 放在一起。
这与 Pigsty 既有的安全模型一致：**备份好 `files/pki` 目录，就备份了全部信任根**。


--------

## 组件与端口

| 组件 | 用途 | 端点 |
|:---|:---|:---|
| 本地 HAProxy | [`demo/vault`](/docs/conf/vault/) 中四台主机各自的客户端入口 | `127.0.0.1:18200` |
| OpenBao API | 客户端访问、Prometheus 指标 | `0.0.0.0:8200`（节点 IP、VIP 与回环地址） |
| OpenBao Raft | 成员间 Raft 复制、选举与请求转发 | `<节点IP>:8201` |
| `vault-backup` | 每日 Raft 快照脚本，由 cron 调度 | `/usr/local/bin/vault-backup` |
| `bao` | OpenBao 命令行工具，环境变量由 `/etc/profile.d/bao.sh` 设置 | 本机 |
{.full-width}

OpenBao 监听所有地址：启用 VIP 时，由持有 VIP 的成员直接应答，如果它是 standby，就把请求转发给 active 成员。成员 API 端口由 [`vault_port`](/docs/vault/param/#vault_port) 决定，默认 `8200`。本地代理使用独立的监听端口。
VIP 本身由 NODE 模块管理，VAULT 只负责把它写入证书 SAN。


--------

## 能力边界

VAULT 是一个刻意保持简单的固定平台。以下事项 **当前不做**，使用前请确认可以接受：

- **密钥接入范围**　`vault.yml` 只部署 OpenBao。[单节点 TDE 剧本](/docs/pgsql/admin/tde/) 另行创建 `tde/<pg_cluster>`、只读策略与令牌。请为 KES 保留 `kes/<minio_cluster>`。
- **static seal 的安全边界**：自动解封密钥就在成员节点上，无法防御 VAULT 节点或管理节点被攻破；它保护的是数据盘、备份与快照的泄露（参见 [FAQ](/docs/vault/faq#自动解封安全吗)）
- **长效凭据**　备份令牌有效期为 10 年。首次配置完成后可将 `init.json` 离线保管。修复令牌、摘除成员或重跑 `pgsql-tde.yml` 前需放回有效的原件
- **不提供声明式业务对象**：没有类似 `vault_apps` 的参数，业务应用的 policy 与 AppRole 需要通过 `bao` 命令手工创建
- **日常快照只保存在成员本地**　每个成员默认保留 7 份。VAULT 剧本会取回初始快照和整组删数据前的最终快照。`pgsql-tde.yml` 另行保存在密钥配置后生成的快照。请确认 cron 运行、另做异地备份，并演练 [**手工恢复**](/docs/vault/admin#恢复快照)
- **VIP 不跟随 OpenBao 的健康状态**：VIP 由 NODE 模块的 keepalived 管理，只在节点宕机或 keepalived 故障时漂移；持有 VIP 的成员上 OpenBao 持续不可用时，需要 [手工让出 VIP](/docs/vault/admin#vip-入口)
- **写入报错后先核实结果**　审计盘满时，已提交的写入也可能返回 HTTP 500。详见 [**审计日志**](/docs/vault/monitor#日志)
- **不支持外部 Vault**：不接管已有的 HashiCorp Vault 或托管 KMS


--------

## 平台支持

`openbao` 软件包由 Pigsty Infra 仓库提供（当前版本 `2.7.3`，官方原生构建），包含在 `infra-extra` 软件包别名中（而非默认的 `infra-package`；如需打入离线本地仓库，请将 `openbao` 或 `infra-extra` 加入 [`repo_extra_packages`](/docs/infra/param#repo_extra_packages)），覆盖 Pigsty 支持的全部平台：

| 架构 | 支持的系统 |
|:---|:---|
| `x86_64` | EL 8/9/10、Debian 12/13、Ubuntu 22/24/26 |
| `aarch64` | EL 8/9/10、Debian 12/13、Ubuntu 22/24/26 |
{.full-width}


--------

## 文档目录

| 文档 | 说明 |
|:---|:---|
| [集群配置](/docs/vault/config) | 单节点与三节点拓扑、本地代理与 VIP 入口、域名解析、密钥材料与文件布局 |
| [参数列表](/docs/vault/param) | 9 个公开参数，以及刻意固定的约定 |
| [预置剧本](/docs/vault/playbook) | `vault.yml` 与 `vault-rm.yml` 的任务、标签与命令速查 |
| [管理预案](/docs/vault/admin) | 创建、扩缩容、重建成员、更新证书、备份、恢复与销毁 |
| [使用方法](/docs/vault/usage) | 通过 `bao` 与 HTTP API 使用 KV、Transit 与 AppRole |
| [监控告警](/docs/vault/monitor) | 监控面板、采集方式、日志与告警规则 |
| [指标列表](/docs/vault/metric) | 记录规则与常用原始指标 |
| [常见问题](/docs/vault/faq) | 规模选择、自动解封、初始化保护与排障 |
{.full-width}


--------

## 快速开始

在 [配置清单](/docs/setup/config) 中定义 `vault` 分组，并把服务域名 `vault.pigsty` 解析到该成员：

```yaml
all:
  children:
    vault: { hosts: { 10.10.10.10: { vault_seq: 1 } }, vars: { vault_cluster: vault } }
  vars:
    node_etc_hosts: [ '10.10.10.10 vault.pigsty' ]   # 所有节点通过域名访问 vault
```

完成 [`NODE`](/docs/node) 纳管后，执行 [`vault.yml`](/docs/vault/playbook#vaultyml) 剧本：

```bash
./node.yml  -i pigsty.yml -l all -t node_hosts          # 将 vault.pigsty 写入所有节点的 /etc/hosts
./vault.yml -i pigsty.yml -l vault           # 部署 vault 集群（也可使用 bin/vault-add）
```

即使清单中定义了 `vault` 分组，[`deploy.yml`](/docs/setup/playbook) 也只会准备这些节点。请单独运行 `vault.yml` 部署 OpenBao。

四节点模板 [`demo/vault`](/docs/conf/vault/) 包含一个 INFRA 节点与三个 OpenBao 成员。四台主机都可以通过 `https://127.0.0.1:18200` 访问 active 成员，默认不启用 VIP。

部署完成后，在成员节点上直接执行 `bao status` 检查集群状态（`/etc/profile.d/bao.sh` 优先使用全局可读的 `/etc/pki/ca.crt`，`dba` 与 `root` 均可直接运行）：

```bash
bao status                         # Initialized=true, Sealed=false 即为正常
```

集群的 root token 保存在管理节点的 `files/pki/vault/init.json` 中，请参考 [使用方法](/docs/vault/usage) 开始使用；在 Grafana 中打开 **Vault Overview** 面板即可查看集群状态。
