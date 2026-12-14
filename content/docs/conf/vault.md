---
title: demo/vault
weight: 1048
description: 四节点 VAULT 示例，一个 INFRA 节点和三个 OpenBao 成员，每台节点通过本地 HAProxy 访问主节点。
icon: fas fa-vault
categories: [参考]
---

`demo/vault` 在四台主机上部署 INFRA、NODE 与 VAULT。每台主机的 HAProxy 都在回环地址上提供 OpenBao 入口，应用通过本机代理访问当前的 active 成员。


--------

## 配置概览

- 配置名称：`demo/vault`
- 节点数量：4 个
- `infra`：`10.10.10.10`，提供监控和告警
- `vault`：`10.10.10.11` 到 `10.10.10.13` 三个成员，可以容忍一个成员故障
- 本机入口：`https://127.0.0.1:18200`，仅限在这四台主机上使用
- 模块状态：VAULT GA

在全新环境的管理节点上运行以下命令。`-s` 会保留示例地址，`-g` 会生成随机密码。

```bash
./bootstrap
./configure -s -g -c demo/vault
```

编辑 `pigsty.yml`，核对主机地址和 `admin_ip`。如果更换了成员地址，请同步修改 `haproxy_services` 中 `openbao` 服务的 `servers` 列表，并更换 [**仍在使用的示例凭据**](/docs/setup/security/)。

```bash
bin/validate pigsty.yml
./deploy.yml -i pigsty.yml -l 'localhost,all' --list-hosts --list-tasks
./deploy.yml -i pigsty.yml -l 'localhost,all'
./vault.yml -i pigsty.yml -l vault --list-hosts
./vault.yml -i pigsty.yml -l vault
```

`deploy.yml` 准备 INFRA 与 NODE，随后由 `vault.yml` 部署 OpenBao。

模板设置 `repo_enabled: false`，所有节点直接使用 `node_repo_modules: node,infra,pgsql` 指定的上游仓库。清单未定义 PG 集群。离线部署时请在 [**本地仓库**](/docs/setup/offline/) 中准备 `openbao`。

在四台主机上分别验证本机入口。正常时返回 HTTP `200`，`initialized` 为 `true`，`sealed` 和 `standby` 均为 `false`。

```bash
export BAO_ADDR=https://127.0.0.1:18200 BAO_CACERT=/etc/pki/ca.crt
curl -fsS --cacert "$BAO_CACERT" "$BAO_ADDR/v1/sys/health"
```


--------

## 配置内容

源文件地址：[`pigsty/conf/demo/vault.yml`](https://github.com/pgsty/pigsty/blob/main/conf/demo/vault.yml)

{{< include file="yaml/demo/vault.yml" code=true lang="yaml" >}}


--------

## 配置解读

- 全局 [`haproxy_services`](/docs/node/param/#haproxy_services) 定义 `openbao` 服务。HAProxy 将客户端 TLS 连接透传到成员的 `8200` 端口，独立发起 HTTPS 健康检查，使用 Pigsty CA 校验 `vault.pigsty`。
- `/v1/sys/health` 仅在 active 成员上返回 `200`。standby 返回 `429`，不会被选为后端。发生选主时，旧连接可能断开，客户端需要重连。
- 成员增减或地址变更后，修改 `servers`，在管理节点执行 `./node.yml -i pigsty.yml -l all -t haproxy_config`，然后重新检查各节点的入口。
- 对没有本地代理的客户端，可选用 [**L2 VIP**](/docs/vault/config/#三节点)。模板中 `vip_enabled`、`vip_vrid`、`vip_address` 和 `node_etc_hosts` 默认均已注释，启用前请核对地址、网卡和 VRID。
- 改为单成员实验时，使用模板中注释掉的 `vault` 分组，将 `servers` 缩减为 `10.10.10.10:8200` 一个后端。
- 需要更长的审计日志留存期时，设置 [`vault_audit_retention`](/docs/vault/param#vault_audit_retention)。
- 部署完成后，解封密钥、root token 与初始快照保存在管理节点的 `files/pki/vault/`，请立即备份。
- 模板中的地址和密码均为演示值，部署前应按实际拓扑与安全要求修改。

更多说明参见 [VAULT 模块](/docs/vault/)。
