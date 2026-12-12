---
title: 常见问题
weight: 3070
description: Pigsty INFRA 基础设施模块常见问题答疑
icon: fa-solid fa-circle-question
module: [PIGSTY]
categories: [参考]
---



----------------

## INFRA 模块中包含了哪些组件？

严格按当前源码区分，`infra` 角色直接管理以下组件：

- **Nginx**：暴露 Grafana、VictoriaMetrics（VMUI）、Alertmanager 等 WebUI，并托管本地 YUM/APT 仓库。
- **DNSMasq**：提供 DNS 注册与解析。
- **VictoriaMetrics 套件**：VictoriaMetrics、VMAlert、VictoriaLogs 与 VictoriaTraces。
- **Alertmanager、Blackbox Exporter 与 Grafana**：告警分发、黑盒探测与可视化。

`infra.yml` 还会串联 CA、软件仓库、NODE、HAProxy 与节点监控角色，因此会在 Infra 节点上配置自签名 CA、Chronyd、Node Exporter 和 Vector 等配套能力。ETCD、PostgreSQL 与 Docker 是独立模块，不由 `infra.yml` 部署；应分别运行 `etcd.yml`、`pgsql.yml` 与 `docker.yml`。



----------------

## 如何重新向 VictoriaMetrics 注册监控目标？

VictoriaMetrics 通过 `/infra/targets/<job>/*.yml` 目录进行静态服务发现。如果目标文件被误删，可使用如下命令重新注册：

```bash
./infra.yml  -t infra_register   # 重新渲染 Infra 自监控目标
./node.yml   -t node_register    # 重新渲染节点 / HAProxy / Vector 目标
./etcd.yml   -t etcd_register    # 重新渲染 Etcd 目标
./minio.yml  -t minio_register   # 重新渲染 Silo 模块目标
./pgsql.yml  -t pg_register      # 重新渲染 PGSQL/Patroni 目标
./redis.yml  -t redis_register   # 重新渲染 Redis 目标
```

其他模块（如 `pgsql-monitor.yml`、`mysql.yml`）也提供了对应的 `*_register` 标签，可按需执行。






----------------

## 如何重新向 Grafana 注册 PostgreSQL 数据源？

在 [`pg_databases`](/docs/pgsql/param#pg_databases) 中定义的 PGSQL 数据库默认会被注册为 Grafana 数据源（以供 PGCAT 应用使用）。

如果你不小心删除了在 Grafana 中注册的 postgres 数据源，你可以使用以下命令再次注册它们：


```bash
# 将所有（在 pg_databases 中定义的） pgsql 数据库注册为 grafana 数据源
./pgsql.yml -t add_ds
```






----------------

## 如何重新向 Nginx 注册节点的 Haproxy 管控界面？

如果你不小心删除了 `/etc/nginx/conf.d/haproxy` 中的已注册 haproxy 代理设置，你可以使用以下命令再次恢复它们：

```bash
./node.yml -t register_nginx     # 在 infra 节点上向 nginx 注册所有 haproxy 管理页面的代理设置
```






----------------

## 如何恢复 DNSMASQ 中的域名注册记录？

PGSQL 集群/实例域名默认注册到 infra 节点的 `/etc/dnsmasq.d/pigsty/<name>`。你可以使用以下命令再次恢复它们：

```bash
./pgsql.yml -t pg_dns    # 在 infra 节点上向 dnsmasq 注册 pg 的 DNS 名称
```




----------------

## Infra 节点上的 dnsmasq 把查询转发给自己，导致解析超时怎么办？

如果 Infra 节点的地址所在网卡晚于 dnsmasq 启动才出现（例如 WireGuard、Tailscale 等叠加网络，或以 VIP 作为节点地址），dnsmasq 启动时认不出 `/etc/resolv.conf` 中的本机地址，会把它当作上游服务器。
批量查询（例如 `apt update`）期间，内部域名与外部域名可能一起超时数十秒到一分钟，随后自行恢复。可以从 dnsmasq 日志确认：

```bash
journalctl -u dnsmasq | grep nameserver    # 出现 "using nameserver <本机地址>#53" 即为此问题
```

为 dnsmasq 显式指定上游即可解决。在配置清单中设置 [`dns_upstreams`](/docs/infra/param#dns_upstreams)，填写本站可达的上游 DNS 服务器 IP：

```yaml
dns_upstreams: [ 10.0.0.53 ]
```

然后重新生成配置并重启 dnsmasq：

```bash
./infra.yml -t dns_config,dns_launch
```

如果此前在 `/etc/dnsmasq.d/` 下手工放置过 `no-resolv` 与 `server=` 配置，改用参数后请移除手工文件，避免两处的 `server=` 叠加生效。




----------------

## 如何使用Nginx对外暴露新的上游服务？

尽管您可以直接通过 IP:Port 的方式访问服务，但我们依然建议收敛访问入口，使用域名并统一从 Nginx 代理访问各类带有 Web 界面的服务。
这样有利于统一收口访问，减少暴露的端口，便于进行访问控制与审计。

如果你希望通过 Nginx 门户公开新的 WebUI 服务，你可以将服务定义添加到 [`infra_portal`](/docs/infra/param#infra_portal) 参数中。
下例假设 Nginx 与 Supabase、Keycloak 位于同一台主机，并由 Nginx 直接终止 TLS。请按实际部署替换域名和证书。

```yaml
infra_portal:
  home         : { domain: home.pigsty.cc }
  grafana      : { domain: demo.pigsty.cc ,endpoint: "${admin_ip}:3000" ,websocket: true }
  vmetrics     : { domain: p.pigsty.cc ,endpoint: "${admin_ip}:8428" }
  alertmanager : { domain: a.pigsty.cc ,endpoint: "${admin_ip}:9059" }
  blackbox     : { endpoint: "${admin_ip}:9115" }
  vmalert      : { endpoint: "${admin_ip}:8880" }
  # 新增的 Web 门户
  minio        : { domain: m.pigsty.cc ,endpoint: "${admin_ip}:9001" ,scheme: https ,websocket: true }
  postgrest    : { domain: api.pigsty.cc  ,endpoint: "127.0.0.1:8884"   }
  pgadmin      : { domain: adm.pigsty.cc  ,endpoint: "127.0.0.1:8885"   }
  pgweb        : { domain: cli.pigsty.cc  ,endpoint: "127.0.0.1:8886"   }
  bytebase     : { domain: ddl.pigsty.cc  ,endpoint: "127.0.0.1:8887"   }
  gitea        : { domain: git.pigsty.cc  ,endpoint: "127.0.0.1:8889"   }
  wiki         : { domain: wiki.pigsty.cc ,endpoint: "127.0.0.1:9002"   }
  noco         : { domain: noco.pigsty.cc ,endpoint: "127.0.0.1:9003"   }
  supa         : { domain: supa.pigsty.cc ,endpoint: "127.0.0.1:8000" ,websocket: true ,enforce_https: true ,overwrite_forwarded_headers: true ,proxy_read_timeout: 300 }
  keycloak     : { domain: sso.pigsty.cc  ,endpoint: "127.0.0.1:8891" ,enforce_https: true ,overwrite_forwarded_headers: true }
```

完成 Nginx 上游服务定义后，使用以下命令重新渲染配置并重载 Nginx：

```bash
./infra.yml -t nginx_config,nginx_reload  # 重新渲染 Nginx 配置并安全重载
```

如果您希望通过自签名 HTTPS 访问新域名，需先删除控制节点上的 `files/pki/nginx/pigsty.{key,crt}`，再执行 `./infra.yml -t nginx_cert,nginx_reload` 重新签发包含新域名的证书。
对于公网域名，推荐直接通过 lego ACME 自动签发 Let's Encrypt 证书（单节点执行 `make cert`，多节点执行 `./infra.yml -l <ip> -t nginx_config,nginx_reload,nginx_acme -e acme_sign=true`）；如需使用已有第三方 CA 证书，请不要手工修改 `/etc/nginx/conf.d/<name>.conf`，而应在 [`infra_portal`](/docs/infra/param#infra_portal) 中直接通过 `cert` 与 `key` 指定证书路径，再执行 `./infra.yml -t nginx_config,nginx_reload` 生效。



----------------

## 如何手动向节点添加上游仓库的Repo文件？

Pigsty 有一个内置的包装脚本 `bin/repo-add`，它将调用 ansible 剧本 `node.yml` 来将 repo 文件添加到相应的节点。

```bash
bin/repo-add <selector> [modules]
bin/repo-add 10.10.10.10           # 为节点 10.10.10.10 添加 local 源（默认）
bin/repo-add infra   node,infra    # 为 infra 分组添加 node 和 infra 源
bin/repo-add infra   node,local    # 为 infra 分组添加节点仓库和本地pigsty源
bin/repo-add pg-test node,pgsql    # 为 pg-test 分组添加 node 和 pgsql 源
```
