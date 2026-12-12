---
title: Nginx 管理
weight: 3103
description: Nginx 管理，Web 门户配置，Web Server，暴露上游服务
icon: fa-solid fa-door-open
categories: [任务]
---


Pigsty 在 INFRA 节点上安装 Nginx 作为所有 Web 服务的入口，默认监听在 80/443 标准端口上。

在 Pigsty 中，你可以通过修改配置清单，让 nginx 对外提供多种服务：

- 对外暴露 Grafana、VictoriaMetrics（VMUI）、Alertmanager、VictoriaLogs 等监控组件的 Web 界面
- 提供静态文件服务（如软件仓库、文档站，网站等）
- 代理自定义的应用服务（如内部应用、数据库管理界面，Docker 应用的界面等）
- 默认使用本地 CA 签发的 HTTPS 证书，或者使用 lego 申请免费的 Let's Encrypt 证书
- 通过不同的子域名，使用单一端口对外暴露服务


----------------

## 基础配置

您可以通过 [`infra_portal`](/docs/infra/param#infra_portal) 参数定制 Nginx 的行为：

```yaml
infra_portal:
  home: { domain: i.pigsty }
```

`infra_portal` 是一个字典，每个键定义一个服务，值为服务的配置选项。
只有定义了 `domain` 的服务才会生成对应的 Nginx 配置文件。

- **`home`**：特殊的默认服务器，用于处理首页和内置监控组件的反向代理
- **代理服务**：通过 `endpoint` 指定上游服务地址进行反向代理（默认 `endpoint.conf` 自动向上游传递 `Host $host`、`X-Real-IP`、`X-Forwarded-For`、`X-Forwarded-Host $http_host` 与 `X-Forwarded-Proto $scheme`，保留客户端访问的公开主机名、非标准端口与协议）
- **静态服务**：通过 `path` 指定本地目录，提供静态文件服务


----------------

## 服务器参数

### 基本参数

| 参数         | 说明                       |
|------------|--------------------------|
| `domain`   | 可选的代理域名                  |
| `endpoint` | 上游服务地址（IP:PORT 或 socket） |
| `path`     | 静态内容的本地目录                |
| `scheme`   | 协议类型（http/https），默认 http |
| `domains`  | 额外的域名列表（别名）              |
{.full-width}

### SSL/TLS 选项

| 参数              | 说明                           |
|-----------------|------------------------------|
| `acme`          | 公网域名默认自动启用 HTTP-01；可设为证书组名共用 SAN，或设为 `false` 关闭 |
| `cert`          | 自定义证书文件路径                    |
| `key`           | 自定义私钥文件路径                    |
| `enforce_https` | 强制跳转 HTTPS（301 重定向）          |
{.full-width}

### 高级设置

| 参数          | 说明               |
|-------------|------------------|
| `conf`      | 指定 `roles/infra/templates/nginx` 中的模板文件 |
| `cache_dir` | 门户缓存目录；非空时由角色自动创建（`nginx:nginx`、`0750`） |
| `config`    | 通用模板中的自定义 Nginx 配置片段 |
| `index`     | 启用目录列表（用于静态服务）   |
| `log`       | 自定义日志文件名称        |
| `websocket` | 启用 WebSocket 支持  |
| `overwrite_forwarded_headers` | 用本机请求信息重写转发头，默认 `false` |
| `proxy_read_timeout` | 上游响应两次读取之间的超时秒数，默认 `120` |
| `auth`      | 启用 Basic Auth 认证 |
| `realm`     | Basic Auth 认证提示语 |
{.full-width}

指定 `conf` 时优先使用该模板；未指定时，角色才根据 `home`、`path`、`endpoint` 自动选择通用模板。

`endpoint.conf` 默认保留 `$http_host`，并将客户端地址追加到 `X-Forwarded-For`。
当 Pigsty Nginx 直接终止客户端 TLS 时，[**Keycloak**](/docs/app/keycloak/) 和 [**Supabase**](/docs/app/supabase/) 模板启用 `overwrite_forwarded_headers`。此时 `X-Forwarded-Host`、`X-Forwarded-Proto`、`X-Forwarded-Port`、`X-Forwarded-For` 分别取 `$host`、`$scheme`、`$server_port`、`$remote_addr`，并清除 `X-Forwarded-Prefix`。
如果 TLS 在前置负载均衡器上终止，先核对代理链，否则应用可能收到错误的协议、端口或客户端地址。

`proxy_read_timeout` 限制的是读取间隔。Supabase 门户设置为 `300` 秒，以匹配 Envoy 的空闲超时。

----------------

## 配置示例

### 反向代理服务

```yaml
grafana: { domain: g.pigsty, endpoint: "${admin_ip}:3000", websocket: true }
pgadmin: { domain: adm.pigsty, endpoint: "127.0.0.1:8885" }
```

### 静态文件与目录列表

```yaml
repo: { domain: repo.pigsty.cc, path: "/www/repo", index: true }
```

### 自定义 SSL 证书

```yaml
secure_app:
  domain: secure.pigsty.cc
  endpoint: "${admin_ip}:8443"
  cert: "/etc/ssl/certs/custom.crt"
  key: "/etc/ssl/private/custom.key"
```

### 使用 Let's Encrypt 证书

```yaml
grafana:
  domain: demo.pigsty.cc
  endpoint: "${admin_ip}:3000"
  websocket: true
  acme: pigsty.demo    # 证书名称，多个域名可共用同一证书
```

### 强制 HTTPS 跳转

```yaml
web.io:
  domain: en.pigsty.cc
  path: "/www/web.io"
  acme: pigsty.doc
  enforce_https: true
```

### 自定义配置片段

```yaml
web.cc:
  domain: pigsty.cc
  path: "/www/web.cc"
  domains: [ zh.pigsty.cc ]
  acme: pigsty.doc
  config: |
    # rewrite /zh/ to /
        location /zh/ {
            rewrite ^/zh/(.*)$ /$1 permanent;
        }
```


----------------

## 管理命令

```bash
./infra.yml -t nginx           # 完整重新配置 Nginx
./infra.yml -t nginx_config    # 重新生成配置文件
./infra.yml -t nginx_launch    # 启动 Nginx，已运行时加载配置
./infra.yml -t nginx_cert      # 签发并分发自签名 SSL 证书（若控制节点已存在 files/pki/nginx/pigsty.{key,crt} 则跳过签发，强制重签需先删除）
# 单节点可用 make cert；多节点请指定承接 HTTP-01 验证的清单地址。
./infra.yml -i pigsty.yml -l 10.10.10.10 \
  -t nginx_config,nginx_reload,nginx_acme -e acme_sign=true
./infra.yml -t nginx_reload    # 重新加载 Nginx 配置
```


----------------

## 域名解析

有三种方式将域名解析到 Pigsty 服务器：

1. **公网域名**：通过 DNS 服务商配置
2. **内网 DNS 服务器**：配置内部 DNS 解析
3. **本地 hosts 文件**：修改 `/etc/hosts`

本地开发时，在 `/etc/hosts` 中添加：

```text
<your_public_ip_address> i.pigsty
```

Pigsty 内置了 dnsmasq 服务，可以通过 [`dns_records`](/docs/infra/param#dns_records) 参数配置内部 DNS 解析。


----------------

## HTTPS 配置

通过 [`nginx_sslmode`](/docs/infra/param#nginx_sslmode) 参数配置 HTTPS：

| 模式        | 说明                                     |
|-----------|----------------------------------------|
| `disable` | 仅监听 HTTP（`nginx_port`）                 |
| `enable`  | 同时监听 HTTPS（`nginx_ssl_port`），默认签发自签名证书 |
| `enforce` | 强制跳转到 HTTPS，通用静态及反代门户对普通 HTTP 请求返回 301，保留 HTTP-01 验证路径；默认 `home` 服务器仍同时监听 80 与 443 |
{.full-width}

对于自签名证书，有以下几种访问方式：

- 在浏览器中信任自签名 CA（下载地址 `http://<ip>/ca.crt`）
- 使用浏览器安全绕过（Chrome 中输入 "thisisunsafe"）
- 为生产环境配置正规 CA 签发的证书或使用 Let's Encrypt


----------------

## ACME 证书 {#certbot-证书}

未指定 `cert` / `key` 的公网 FQDN 门户默认使用 lego 为该域名申请 Let's Encrypt 证书（仍兼容显式 `acme: true`，设为 `acme: false` 可关闭）。使用同一字符串作为多个门户的 `acme` 值时，它们共享一张 SAN 证书。首次签发前，确认所有域名的公网 DNS 和 TCP 80 都能到达签发节点。

单节点部署可直接执行 `make cert`；多节点部署请把下面的地址替换为承接验证请求的节点清单地址。部署期间自动签发可设置 [`acme_sign`](/docs/infra/param/#acme_sign)。首次签发后，`lego.timer` 每日检查两次。详见 [**证书验证与 Certbot 迁移**](/docs/infra/admin/cert/#nginx-与-lets-encrypt)。

```bash
# 单节点可用 make cert；多节点请指定承接 HTTP-01 验证的清单地址。
./infra.yml -i pigsty.yml -l 10.10.10.10 \
  -t nginx_config,nginx_reload,nginx_acme -e acme_sign=true
```

----------------

## 默认首页

Pigsty 的默认首页 `home` 服务器提供以下内置路由：

| 路径                    | 说明                       |
|-----------------------|--------------------------|
| `/`                   | 首页导航                     |
| `/zh`                 | 中文首页                     |
| `/ui/`                | Grafana 监控面板             |
| `/vmetrics/`          | VictoriaMetrics VMUI     |
| `/vlogs/`             | VictoriaLogs 日志查询        |
| `/vtraces/`           | VictoriaTraces 链路追踪      |
| `/vmalert/`           | VMAlert 告警规则             |
| `/alertmgr/`          | AlertManager 告警管理        |
| `/blackbox/`          | Blackbox Exporter        |
| `/code/`              | Code-Server（默认端口 8443）  |
| `/jupyter/`           | JupyterLab（默认端口 8888）   |
| `/pev`                | PostgreSQL Explain 可视化工具 |
| `/haproxy/<cluster>/` | HAProxy 管理界面（如有）         |
{.full-width .wide .expand}

这些路由允许通过单一入口访问所有监控与开发组件，无需配置多个域名。自 v4.7.0 起，默认首页（`/` 与 `/zh`）还内置浅色/深色主题切换开关，并提供指向当前发行版对应的版本化文档与发布说明链接（`https://doc.pigsty.io/v4.7/...`）。


----------------

## 最佳实践

- 使用域名而非 IP:PORT 访问服务
- 正确配置 DNS 解析或 hosts 文件
- 为实时应用启用 WebSocket（如 Grafana、Jupyter）
- 生产环境启用 HTTPS
- 使用有意义的子域名组织服务
- 监控 Let's Encrypt 证书过期时间
- 利用 `config` 参数添加自定义 Nginx 配置


----------------

## 完整示例

下例假设 Nginx 与 Supabase、Keycloak 位于同一台主机，并由 Nginx 直接终止 TLS。请按实际部署替换域名和证书。

```yaml
infra_portal:
  home         : { domain: i.pigsty }
  cc           : { domain: pigsty.cc      ,path: "/www/pigsty.cc"   ,cert: /etc/cert/pigsty.cc.crt ,key: /etc/cert/pigsty.cc.key }
  minio        : { domain: m.pigsty.cc    ,endpoint: "${admin_ip}:9001" ,scheme: https ,websocket: true }
  postgrest    : { domain: api.pigsty.cc  ,endpoint: "127.0.0.1:8884" }
  pgadmin      : { domain: adm.pigsty.cc  ,endpoint: "127.0.0.1:8885" }
  pgweb        : { domain: cli.pigsty.cc  ,endpoint: "127.0.0.1:8886" }
  bytebase     : { domain: ddl.pigsty.cc  ,endpoint: "127.0.0.1:8887" }
  jupyter      : { domain: lab.pigsty.cc  ,endpoint: "127.0.0.1:8888" ,websocket: true }
  gitea        : { domain: git.pigsty.cc  ,endpoint: "127.0.0.1:8889" }
  wiki         : { domain: wiki.pigsty.cc ,endpoint: "127.0.0.1:9002" }
  noco         : { domain: noco.pigsty.cc ,endpoint: "127.0.0.1:9003" }
  supa         : { domain: supa.pigsty.cc ,endpoint: "127.0.0.1:8000" ,websocket: true ,enforce_https: true ,overwrite_forwarded_headers: true ,proxy_read_timeout: 300 }
  keycloak     : { domain: sso.pigsty.cc  ,endpoint: "127.0.0.1:8891" ,enforce_https: true ,overwrite_forwarded_headers: true }
  dify         : { domain: dify.pigsty.cc ,endpoint: "10.10.10.10:8001" ,websocket: true }
  odoo         : { domain: odoo.pigsty.cc ,endpoint: "127.0.0.1:8069"   ,websocket: true }
  mm           : { domain: mm.pigsty.cc   ,endpoint: "10.10.10.10:8065" ,websocket: true }
```

----------------

## 专用站点模板

除 `home.conf`、`path.conf`、`endpoint.conf` 通用门户模板外，`roles/infra/templates/nginx/` 还随源码提供一套面向公共仓库、镜像缓存与社区站点的专用模板。普通门户使用前面的通用配置即可。

<details>
<summary>专用站点模板及迁移注意事项</summary>

| `conf` | 用途与配置 |
|:---|:---|
| `repo.conf` | 公共软件仓库；`path` 指向发布目录，只公开模板列出的目录和文件，关闭目录列表，拒绝未知 Host / SNI |
| `beta.conf` | Pigsty、PGDG、发行版与 Docker 仓库代理缓存；`cache_dir` 指定缓存目录，缓存上限 80 GiB，保留至少 100 GiB 空闲空间 |
| `demo.conf` | 演示服务反向代理；使用 `endpoint`，启用 WebSocket，读写超时 1 小时，关闭响应缓冲 |
| `pgext.conf` | 扩展目录应用反向代理；使用 `endpoint`，启用连接复用与响应缓冲 |
| `pgweb.conf` | PostgreSQL 中文社区站点；使用 `endpoint`，可另设 `admin_static`、`media_root`、`files_root` 三个静态目录 |
{.full-width}

上述模板文件均位于 `roles/infra/templates/nginx/`，默认都将 HTTP 重定向至 HTTPS，并保留 ACME 验证路径。`beta.conf` 的上游域名、缓存限制及 CA 文件路径是模板内配置；其中 CA 默认路径为 EL 的 `/etc/pki/tls/certs/ca-bundle.crt`，迁移到 Debian / Ubuntu 前应适配模板。`pgweb.conf` 服务的是社区网站，并非同名的 PostgreSQL 数据浏览器应用。

`repo.conf` 自带默认服务器与 `127.0.0.1:9180/nginx` 状态端点，部署时不要同时生成占用同一监听地址的 `home.conf` 默认服务器。使用此模板时应设置 `nginx_exporter_scrape_uri: http://127.0.0.1:9180/nginx`；若覆盖模板使用的 `nginx_status_port`，也要同步调整抓取地址。

```yaml
# 专用公共仓库节点的示例
nginx_exporter_scrape_uri: http://127.0.0.1:9180/nginx
infra_portal:
  repo:
    domain: repo.example.com
    conf: repo.conf
    path: /data/nginx/repo
    acme: repo.example.com
```

缓存目录只会在配置中显式提供非空 `cache_dir` 时由角色创建。使用 `beta.conf` 时建议显式配置该字段，例如 `/data/beta`；设置前需确认数据盘有足够空间。

</details>
