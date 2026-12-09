---
title: demo/vault
weight: 1048
description: 四节点 VAULT 示例：一个 INFRA 节点，加上三成员 OpenBao 集群，以 L2 VIP 作为服务入口
icon: fas fa-vault
categories: [参考]
---

`demo/vault` 在四个节点上部署一套只包含 INFRA、NODE 与 VAULT 的环境：一个 INFRA 节点，加上三成员的 OpenBao 集群，通过节点 L2 VIP 提供 `vault.pigsty` 入口。


--------

## 配置概览

- 配置名称：`demo/vault`
- 节点数量：4 个
- `infra`：`10.10.10.10`，提供监控、告警与本地软件仓库
- `vault`：`10.10.10.11` 到 `10.10.10.13` 三个成员，可以容忍一个成员故障
- 服务入口：`https://vault.pigsty:8200`，解析到 L2 VIP `10.10.10.8`
- 模块状态：VAULT GA

```bash
./configure -c demo/vault
./deploy.yml
```

`deploy.yml` 会依次完成 INFRA、NODE 与 VAULT 的部署，无需再单独执行 `vault.yml`。本地仓库启用 `infra,node`，从默认包列表中排除 `pgsql-utility`，并额外缓存 `openbao`。


--------

## 配置内容

源文件地址：[`pigsty/conf/demo/vault.yml`](https://github.com/pgsty/pigsty/blob/main/conf/demo/vault.yml)

{{< include file="yaml/demo/vault.yml" code=true lang="yaml" >}}


--------

## 配置解读

- 三个成员使用相同的 `node_cluster: vault`，并在节点集群上启用 L2 VIP；`node_etc_hosts` 把 `vault.pigsty` 解析到这个 VIP。
- OpenBao 监听所有地址，由持有 VIP 的成员直接应答，standby 会把请求转发给 active 成员。
- 只需要单节点实验环境时，改用模板中注释掉的单成员 `vault` 分组，并把 `vault.pigsty` 指向该成员。
- 需要更长的审计日志留存期时，设置 [`vault_audit_retention`](/docs/vault/param#vault_audit_retention)。
- 部署完成后，解封密钥、root token 与初始快照保存在管理节点的 `files/pki/vault/`，请立即备份。
- 模板中的地址和密码均为演示值，部署前应按实际拓扑与安全要求修改。

更多说明参见 [VAULT 模块](/docs/vault/)。
