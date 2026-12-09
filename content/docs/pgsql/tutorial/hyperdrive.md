---
title: 将 Cloudflare Hyperdrive 接入 Pigsty 集群
linkTitle: "接入 Hyperdrive"
weight: 2004
icon: fa-brands fa-cloudflare
module: [PGSQL]
categories: [任务]
---

[Cloudflare Hyperdrive](https://developers.cloudflare.com/hyperdrive/) 为 Cloudflare Workers 提供数据库连接池与查询缓存。
它只连接 **一个源站**（一个主机加一个端口），使用 `verify-full` 时会校验 PostgreSQL 证书是否与这个主机名匹配。
本文说明应该接 Pigsty 的哪个入口、证书怎样配置，以及如何经私网或公网接入 Hyperdrive。


------

## Hyperdrive 放在哪里

每个 Hyperdrive 配置连接一个源站。Pigsty 负责根据 Patroni 角色选择主库或副本，Hyperdrive 始终连接同一个稳定入口。

```text
Worker → Hyperdrive →（Tunnel）→ VIP 或域名 → HAProxy :5436 → 当前主库 :5432
```

| 入口                                                          | 端口     | 说明                                                                                     |
|:------------------------------------------------------------|:-------|:---------------------------------------------------------------------------------------|
| HAProxy 节点的 VIP（专用 `pg_service_provider` 节点组，或节点 VIP） | `5436` | **推荐**。`default` 服务检查 `/primary`，直接把流量透传给 PostgreSQL                                  |
| 由 `vip-manager` 绑定在主库上的 [PG VIP](/docs/pgsql/tutorial/pg-vip/) | `5432` | 少一跳 HAProxy                                                                           |
| `primary` 服务                                                 | `5433` | 指向 Pgbouncer，其客户端 TLS 默认关闭（[`pgbouncer_sslmode`](/docs/pgsql/param#pgbouncer_sslmode)）；Hyperdrive 本身已经是连接池 |
{.full-width}

只读流量可单建 Hyperdrive 配置。默认 `5434` 经过 PgBouncer，使用它需要开启客户端 TLS 并允许相应数据库和用户登录。它的 `/read-only` 检查允许回落到主库。若只希望连接副本，可通过 [`pg_services`](/docs/pgsql/param/#pg_services) 定义直达 PostgreSQL 的服务，并使用只读数据库账号。

```yaml
pg_services:
  - { name: hyperdrive-ro, port: 15434, dest: postgres, check: /replica, selector: '[]' }
```

**高可用**：Hyperdrive 自身由 Cloudflare 负责。在您这一侧，源站应当是一个 VIP，或解析到 VIP 的域名；只填某一台 HAProxy 节点的 IP 就是单点。
主库切换时，HAProxy 会断开旧主库上的会话（`on-marked-down shutdown-sessions`），Hyperdrive 重新连接同一个源站，就会落到新主库。
Cloudflare 的说法是 Hyperdrive 能自行发现大多数切换；如果池中连接仍停留在旧主库，可以 [重启连接池](https://developers.cloudflare.com/hyperdrive/concepts/connection-pooling/#restart-the-connection-pool)。


------

## 证书

HAProxy 以 TCP 透传 TLS，证书由 PostgreSQL 自己出示。
使用 `verify-full` 时，源站主机名必须出现在 **每个** 可能应答的成员的证书 SAN 中。
如果源站使用内置的集群域名（如后文的 `pg-meta.db.example.com`），可以复用已覆盖该名称的证书。若业务另用 `writer.example.net`，就在集群层的 [`pg_sans`](/docs/pgsql/param/#pg_sans) 中加入这个名字。下面也列出了直接按地址连接时的 IPv4 和 IPv6 写法，可按实际入口选填。

```yaml
pg-meta:
  vars:
    pg_sans:
      - 'writer.example.net'  # DNS:writer.example.net
      - '203.0.113.10'        # IP:203.0.113.10
      - '2001:db8::10'        # IP:2001:db8::10
```

更新到支持 `pg_sans` 的控制端角色后，若 SAN 集合有变，使用原集群私钥和 CA 重签并重载 PostgreSQL。现有 PostgreSQL 会话可继续运行。

```bash
./pgsql.yml -l pg-meta -t pg_cert,pg_reload
```

通过入口建立一次 **新的** TLS 连接，验证源站域名与证书链。OpenSSL 在校验失败时返回非零退出码。

```bash
openssl s_client -starttls postgres -connect 10.10.10.3:5436 \
  -servername writer.example.net -verify_hostname writer.example.net \
  -verify_return_error -brief -CAfile files/pki/ca/ca.crt </dev/null
```

Hyperdrive 只需要 CA 公钥证书 `files/pki/ca/ca.crt`。切勿上传 `files/pki/ca/ca.key`。

在 [`pg_users`](/docs/pgsql/config/user/) 中为 Hyperdrive 创建专用的数据库用户，例如 `{ name: dbuser_hyperdrive, password: ..., roles: [ dbrole_readwrite ] }`。
它的连接从 HAProxy 节点或 `cloudflared` 所在主机到达 PostgreSQL，默认的内网密码认证 HBA 规则已经允许。


------

## 私网接入：Workers VPC

经 [Workers VPC](https://developers.cloudflare.com/hyperdrive/configuration/connect-to-private-database-vpc/) 接入时，Hyperdrive 通过 Cloudflare Tunnel 访问集群，数据库端口无需暴露到公网。
撰写本文时，Workers VPC 仍处于公开 Beta 阶段。

1. 在两台或更多能访问入口的节点（例如专用 HAProxy 节点）上，为同一条 Tunnel 运行 `cloudflared`，这样单台节点故障不会中断隧道。放行出站 UDP 7844。
2. 为入口准备一个能被 Tunnel 解析器查到的域名。Pigsty 会把 `<pg_cluster><pg_dns_suffix>` 注册到 INFRA 节点的 `dnsmasq`。使用专用 HAProxy 节点组时，可通过 [`pg_dns_target`](/docs/pgsql/param#pg_dns_target) 把这条记录指向该组的 VIP：

   ```yaml
   pg-meta:
     vars:
       pg_dns_suffix: .db.example.com   # 集群域名 pg-meta.db.example.com，已在证书 SAN 中
       pg_dns_target: 10.10.10.3        # 解析到专用 haproxy 节点组的 VIP
       pg_service_provider: proxy
   ```

   对已有集群，更改后缀后用 `pg_cert,pg_reload,pg_dns` 更新证书和 Pigsty 管理的 DNS 记录。仅更改 `pg_dns_target` 时应用 `pg_dns` 即可。若同时改用专用代理组，还需应用 `pg_service` 将服务发布到该组。从 Tunnel 连接器确认域名解析到目标 VIP。

3. 上传 CA，以该域名与 `5436` 端口创建 TCP VPC Service，再基于这个 Service 创建 Hyperdrive。

   ```bash
   wr() { npx wrangler@4.170.0 "$@"; }
   wr cert upload certificate-authority --ca-cert files/pki/ca/ca.crt --name pigsty-ca

   wr vpc service create pg-meta --type tcp --app-protocol postgresql \
     --hostname pg-meta.db.example.com --resolver-ips 10.10.10.10 \
     --tunnel-id "$TUNNEL_ID" --tcp-port 5436 \
     --certificate-authority "$CA_ID" --cert-verification-mode verify_full

   wr hyperdrive create pg-meta --service-id "$VPC_SERVICE_ID" --scheme postgresql \
     --database meta --user dbuser_hyperdrive --password "$DB_PASSWORD"
   ```

`--resolver-ips` 指定连接器使用的 DNS 服务器，本例是 INFRA 节点。需要校验源站身份时，使用私网域名和 `verify_full`。Cloudflare 的 [固定 IP 示例](https://developers.cloudflare.com/hyperdrive/configuration/connect-to-private-database-vpc/#tls-certificate-verification) 使用 `verify_ca`，此模式只校验证书链。


------

## 公网接入

公网入口可以使用已签入 SAN 的 `writer.example.net`。先按上文上传 Pigsty CA 公共证书，把返回的 ID 填入 `CA_ID`，再创建 Hyperdrive。

```bash
npx wrangler@4.170.0 hyperdrive create pg-meta \
  --origin-host writer.example.net --origin-port 5436 --origin-scheme postgresql \
  --database meta --origin-user dbuser_hyperdrive --origin-password "$DB_PASSWORD" \
  --ca-certificate-id "$CA_ID" --sslmode verify-full
```

该主机名必须解析到公网地址。Cloudflare DNS 的代理记录（橙云）不转发 PostgreSQL 流量，请使用仅 DNS 记录。
防火墙只向 [Cloudflare IP 段](https://developers.cloudflare.com/hyperdrive/configuration/firewall-and-networking-configuration/) 开放该端口。这些地址段由所有 Cloudflare 用户共享，谁能登录仍由数据库密码与 HBA 规则决定。


------

## 绑定 Worker

```toml
# wrangler.toml
compatibility_flags = [ "nodejs_compat" ]

[[hyperdrive]]
binding = "HYPERDRIVE"
id = "<HYPERDRIVE_CONFIG_ID>"
```

Worker 使用 `env.HYPERDRIVE.connectionString` 配合 `pg` 等 PostgreSQL 驱动连接数据库。
Hyperdrive 在创建或更新配置时会测试源站连接。切主后经 Worker 执行 `SELECT inet_server_addr(), pg_is_in_recovery()`，核对地址属于新主库且恢复状态为 `false`。
