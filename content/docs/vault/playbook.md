---
title: 预置剧本
weight: 4983
description: 如何使用预置的 Ansible 剧本管理 VAULT 集群，常用管理命令速查。
icon: fa-solid fa-scroll
module: [VAULT]
categories: [任务]
---

VAULT 模块提供了两个剧本：[`vault.yml`](#vaultyml) 用于创建、更新与扩容 VAULT 集群，[`vault-rm.yml`](#vault-rmyml) 用于移除 VAULT 成员或整个集群。
此外还有两个便捷脚本 [`bin/vault-add`](#便捷脚本) 与 [`bin/vault-rm`](#便捷脚本)，对剧本做了简单封装。


--------

## `vault.yml`

剧本原始文件：[`vault.yml`](https://github.com/pgsty/pigsty/blob/main/vault.yml)

执行本剧本，将会在硬编码的固定分组 `vault` 上安装、配置并启动 OpenBao 集群。剧本是幂等的：重复执行只会收敛配置差异，不会重新初始化集群。

在 [`vault.yml`](https://github.com/pgsty/pigsty/blob/main/vault.yml) 中，提供了以下可用的任务子集：

- `id`：通过 `node_id` 角色推导节点身份与变量
- `vault_assert`：校验成员编号、数据目录、端口与审计日志保留期，推导实例名与成员列表（总是执行）
- `vault_install`：安装 `openbao` 软件包，确保 `openbao` 系统用户存在
- `vault_dir`：核实已有目录的用途，拒绝符号链接或缺少 OpenBao 所属 `raft/` 的非空目录，再创建所需目录
- `vault_config`：生成 VAULT 配置
  - `vault_cert`：签发并分发 TLS 证书
    - `vault_cert_issue`：在管理节点上用 Pigsty CA 签发服务端证书
    - `vault_cert_copy`：将 CA 证书、服务端证书与私钥复制到成员
  - `vault_seal`：生成并分发 static seal 解封密钥；成员上已有的密钥与管理节点不一致时立即中止
  - `vault_conf`：渲染 `openbao.hcl`、systemd 单元、`bao` 客户端环境与日志轮转配置
- `vault_launch`：并行启动已停服的成员，仅逐台重启本次证书、解封密钥、服务配置或 systemd 单元有变化且原先运行的成员
- `vault_restart`：显式逐台重启已运行的成员，适用于上次写入配置后中断的情况。两种标签在重启已初始化的成员前，都要求全组恰有一个 active，其余均为 standby
- `vault_init`：由最小序号成员执行一次性初始化。等待选中成员解封并发现 leader，多成员时比对集群 ID
- `vault_provision`：在最小序号成员上配置 `secret/`（KV v2）、`transit/`、AppRole 和备份令牌。已有挂载类型或 KV 版本冲突时中止，保留原挂载
- `vault_backup`：分发非空的备份令牌，安装脚本和定时任务。首次及令牌或脚本变更后实际备份，失败后重跑会重试。详见 [**修复备份**](/docs/vault/admin#修复备份)
- `vault_register`（别名 `register`、`add_metrics`）：将 VAULT 成员注册到 VictoriaMetrics 监控

`vault_init` 只有在以下条件 **全部** 满足时才会执行 `bao operator init`：

1. 当前成员的 `vault_seq` 在 `vault` 分组中最小；
2. 所有成员均可访问，且都报告“尚未初始化”；
3. 管理节点的 `files/pki/vault/` 下没有 `init.json`、`backup.token` 或 `backup/vault-*.snap`，且引导成员上没有待处理的初始化文件。

仅保留原 `unseal.key` 可以继续首次部署。若有历史材料，剧本不会自动补造丢失的解封密钥。初始化状态不明时，先检查网络、数据目录和挂载。确认数据全部丢失后再按 [**恢复快照**](/docs/vault/admin#恢复快照) 处理。

引导成员先以 `umask 077` 写入 `/root/vault-init.json.tmp`，再重命名为 `/root/vault-init.json`。若来不及取回，重跑即可续传。管理节点上的 `init.json` 权限为 `0600`。删除成员副本前会检查 `root_token` 和 `recovery_keys_b64` 中的 5 份非空恢复密钥。两份文件校验和不同时保留双方副本并中止。若只留下 `.tmp`，请先人工核实完整性和来源，再以 `0600` 保存为正式文件。

首次配置完成并取得 `backup.token` 后，可将 `init.json` 离线保管。此时完整部署会提示并跳过 `vault_provision`。修复令牌或摘除成员前需放回有效的 `init.json`。`--check` 不会实际初始化、重启或拍摄快照。



--------

## `vault-rm.yml`

剧本原始文件：[`vault-rm.yml`](https://github.com/pgsty/pigsty/blob/main/vault-rm.yml)

用于移除 VAULT 成员或整个集群的专用剧本。在 [`vault-rm.yml`](https://github.com/pgsty/pigsty/blob/main/vault-rm.yml) 中，提供了以下可用的任务子集：

- `vault_safeguard`：默认拒绝移除。请显式设置 `vault_safeguard=false`。拼写错误或跳过 `vault_safeguard` 标签不会解除默认保护
- `vault_consumer`：整组移除前尝试列出 `tde/*` 和 `kes/*` 消费者。查询失败仅警告，请自行核对依赖
- `vault_pause`：暂停 5 秒，允许用户使用 Ctrl-C 中止执行
- `vault_snapshot`：整组移除且删除数据时，检查全部成员与管理节点的解封密钥均为 32 字节常规文件且 SHA-256 一致。实际执行会取回最终快照到管理节点的 `files/pki/vault/backup/`（`0600`），失败即中止。`--check` 只校验密钥
- `vault_leave`：部分移除时，在同一个保留成员上先核对所有目标的节点 ID 与 Raft 地址，再逐个摘除。重试失败即停止，不处理后续成员或清理本地数据。已完成的摘除不会回滚
- `vault_deregister`（别名 `deregister`、`rm_metrics`）：从 VictoriaMetrics 监控目标中移除成员
- `vault_svc`：删除备份定时任务与备份指标，停止并禁用 `openbao` 服务
- `vault_data`：删除 `vault_data` 下的 `raft/` 和 `backup/` 以及受管服务文件，保留父目录和其他文件。单独指定此标签仍包含消费者提示、暂停、快照或摘除及停服。删除数据时如指定 `--skip-tags vault_svc`，剧本会中止
- `vault_pkg`：卸载 `openbao` 软件包（需通过 `vault_rm_pkg=true` 显式启用）

移除剧本使用 [`vault_remove`](https://github.com/pgsty/pigsty/blob/main/roles/vault_remove) 角色，支持以下可配置参数：

- [`vault_safeguard`](/docs/vault/param#vault_safeguard)：设置为 `true` 时阻止移除，默认为 `true`
- [`vault_rm_data`](/docs/vault/param#vault_rm_data)：控制是否删除 VAULT 数据，默认为 `true`
- [`vault_rm_pkg`](/docs/vault/param#vault_rm_pkg)：控制是否卸载 `openbao` 软件包，默认为 `false`

剧本判断移除范围的方式是：如果本次执行覆盖了 `vault` 分组的全部成员，就视为移除整个集群；否则视为移除部分成员，需要先将它们从 Raft 中摘除。
开始移除前，本次选中的成员必须全部可达；有成员无法连接时，剧本会中止。
摘除操作使用管理节点 `init.json` 中的 root token，因此被移除的成员在执行期间 **必须仍然保留在配置清单的 `vault` 分组中**。

> [!CAUTION] 危险操作
> 移除整个 VAULT 集群，等于销毁其中保存的全部密钥：使用这些密钥加密的数据库、对象及其 **全部备份** 都将永久无法解密，除非您能用快照与 `files/pki/vault/unseal.key` 恢复 VAULT。
> `vault_rm_data` 默认为 `true`，成员上的本地快照会随数据目录一起删除，因此剧本会先把一份最终快照回收到管理节点。执行前请确认管理节点上的 `files/pki/vault/` 完好。
> `--skip-tags vault_snapshot` 会跳过密钥校验和最终快照。只有确认集群损坏或从未初始化，且接受无法恢复的风险后才考虑使用。

管理节点上的 `files/pki/vault/`（解封密钥、初始化材料、初始快照与最终快照）与成员上的审计日志 `/var/log/openbao/`，在任何情况下都不会被删除。



--------

## 命令速查

**VAULT 安装与配置：**

```bash
./vault.yml -l vault                              # 创建或更新 vault 集群
./vault.yml -l vault --check                      # 预检：查看将要发生的变更
./vault.yml -l vault -t vault_conf,vault_launch   # 刷新配置，按需逐个重启成员
./vault.yml -l vault -t vault_cert,vault_launch   # 重新签发并分发证书，按需逐个重启成员
./vault.yml -l vault -t vault_restart    # 集群健康后完成中断的滚动更新
./vault.yml -l vault -t vault_backup    # 分发现有备份令牌、脚本与定时任务
./vault.yml -l vault -t vault_provision,vault_backup    # 修复令牌并分发，需有 init.json
./vault.yml -l vault -t vault_register            # 重新注册监控目标
./vault.yml -l 10.10.10.14                        # 扩容：将新成员加入现有集群
```

**VAULT 移除与清理：**

```bash
./vault-rm.yml -l 10.10.10.13 -e vault_safeguard=false                       # 摘除成员，停服并删除本机数据
./vault-rm.yml -l 10.10.10.13 -e vault_safeguard=false -e vault_rm_data=false # 摘除成员并停服，保留本机数据
./vault-rm.yml -l vault -e vault_safeguard=false                             # 销毁整个 vault 集群
./vault-rm.yml -l vault -e vault_safeguard=false -e vault_rm_pkg=true        # 销毁集群，同时卸载软件包
```



--------

## 便捷脚本

```bash
bin/vault-add                  # 创建或更新整个 vault 集群，等价于 ./vault.yml -l vault
bin/vault-add 10.10.10.14      # 向现有集群添加新成员（可指定多个 IP）
bin/vault-rm                   # 销毁整个 vault 集群（需交互输入集群名 vault 确认并倒计时）
bin/vault-rm 10.10.10.13       # 仅摘除指定成员（可指定多个 IP，附带 -e vault_rm_member_only=true，覆盖全集群时中止）
```

两个脚本都逐个核对 `vault` 清单成员的完整 IPv4 地址。多个地址以空格分隔，任一参数无效就中止。无参数的 `bin/vault-rm` 要求输入固定字符串 `vault`。带 IP 的调用只允许摘除部分成员，选中整组或单节点集群的唯一成员时会中止。
使用 [`demo/vault`](/docs/conf/vault/) 时，成员变更后还要手动更新 `haproxy_services` 的后端列表，按 [**本地代理**](/docs/vault/admin/#本地代理) 刷新所有代理节点。

添加或摘除成员后，脚本会提示刷新其余成员的 OpenBao 配置；若启用了 VIP，还会提示刷新 keepalived 对端列表：

```bash
./vault.yml -l 'vault,!10.10.10.14' -t vault_config,vault_launch
./node.yml  -l vault -t vip_refresh   # 启用了 vip_enabled 时同步刷新 VIP 单播对端
```



--------

## 保护机制

VAULT 在部署与移除两个方向上都设置了护栏：

| 护栏 | 作用 |
|:---|:---|
| 初始化保护 | 所有成员均可达且未初始化，管理节点没有历史材料，引导成员没有待处理文件 |
| 解封密钥校验 | 成员上已有的解封密钥与管理节点不一致时立即中止，避免用错误的密钥封装数据 |
| 串行重启 | 先启动已停止的成员，集群健康后再逐台重启 |
| 防误删保险 | `vault_safeguard` 默认为 `true`，必须在命令行显式覆盖才能移除 |
| 消费者提示 | 整组移除前尝试列出 `tde/*` 与 `kes/*` 消费者，查询失败仅警告 |
| 摘除失败即中止 | `raft remove-peer` 失败时不再删除数据，避免残留的死成员悄悄吃掉集群的容错能力 |
| 信任根不删除 | 移除剧本不删除管理节点上的 `files/pki/vault/`，并向其中回收最终快照 |
{.full-width}

无论保护开关取值如何，真实运行后都要重新检查 `bao status`、Raft 成员列表与集群的容错能力；剧本返回成功不能替代这些运行态验收。
