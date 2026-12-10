---
title: CA 与证书
weight: 3107
description: 管理 Pigsty 自签名 CA、服务证书与由 lego 管理的公网 HTTPS 证书。
icon: fa-solid fa-shield-halved
categories: [任务]
---

Pigsty 默认在管理节点维护一套自签名证书颁发机构（CA），为 PostgreSQL、Patroni、etcd、Silo、Nginx 和其他内部服务签发证书。面向公网的 Nginx 入口可以按 `infra_portal` 配置使用 lego 向 Let's Encrypt 申请公网证书。

> [!CAUTION] 保护 CA 私钥
> `files/pki/ca/ca.key` 是整个部署的信任根私钥。不要打印、提交、上传或通过不受保护的渠道传输它；应将它与 `ca.crt` 成对加密备份，并严格限制读权限。

--------

## 自签名 CA

`infra.yml` 的 `ca` 阶段在 **执行 Ansible 的管理节点本地** 创建或复用 CA，不是在远端 Infra 节点生成私钥。默认路径如下：

```text
files/pki/
├── ca/                       # CA 私钥、证书与 OpenSSL CA 状态
│   ├── ca.key
│   └── ca.crt
├── csr/                      # 证书签名请求
├── misc/                     # cert.yml 签发的通用证书
├── etcd/
├── infra/
├── kafka/
├── minio/                    # MINIO 模块（Silo）证书
├── mysql/
├── nginx/
├── pgsql/
└── vault/                    # VAULT 模块（OpenBao）证书（0700）
```

核心参数默认值如下：

| 参数                    | 默认值         | 含义                       |
|:----------------------|:------------|:-------------------------|
| `ca_create`           | `true`      | `ca.key` 缺失时是否允许创建       |
| `ca_cn`               | `pigsty-ca` | CA 证书的 Common Name       |
| `cert_validity`       | `7300d`     | 一般内部服务/客户端证书的默认有效期（20 年） |
| `nginx_cert_validity` | `397d`      | Nginx 自签名 HTTPS 证书有效期    |
{.full-width}

CA 证书在角色中固定为 `36500d`（约 100 年）。这些长期证书适用于受控内部信任域，不代表它们会被公网浏览器信任；客户端仍需显式信任 `ca.crt`。公网入口应使用公开受信 CA 签发的证书。

初始化本地 CA 阶段：

```bash
./infra.yml -t ca
```

实际执行 `./infra.yml -t ca` 会在缺失时创建密钥或证书，属于 PKI 状态变更；执行前应确认管理节点、配置与现有 CA 备份。

--------

## 使用外部 CA

如需复用企业 CA：

1. 在 `pigsty.yml` 设置 `ca_create: false`。
2. 在管理节点预先放置匹配的一对 `files/pki/ca/ca.key` 与 `files/pki/ca/ca.crt`。
3. 设置目录/文件权限，并用公钥摘要确认私钥与证书匹配。

```bash
chmod 700 files/pki/ca
chmod 600 files/pki/ca/ca.key
chmod 644 files/pki/ca/ca.crt

# 两条命令输出的公钥摘要应一致；不会输出私钥内容
openssl pkey -in files/pki/ca/ca.key -pubout -outform PEM | openssl sha256
openssl x509 -in files/pki/ca/ca.crt -pubkey -noout | openssl sha256
```

`ca_create: false` 只阻止在私钥缺失时自动生成新私钥。如果 `ca.key` 存在但 `ca.crt` 缺失，角色仍会用该私钥重新生成一个自签名 CA 证书；因此必须成对恢复两者，不要依赖自动补齐证书。

执行 CA 阶段前，应核对将要使用的文件、现有 CA 备份与管理节点。

--------

## 备份与恢复 CA

至少保留以下内容：

- `files/pki/ca/ca.key` 与 `ca.crt`
- `ca.srl`、`index.txt`、CRL 等 CA 状态文件（若已用于签发/撤销管理）
- 备份时间、CA 证书 SHA-256 指纹与恢复说明

```bash
# 只查看公开 CA 证书的标识与指纹
openssl x509 -in files/pki/ca/ca.crt -noout -subject -issuer -dates -fingerprint -sha256
```

备份必须加密并保存到受控的离线介质或密钥管理系统；不要留下未加密的 tar 包。恢复时先放到隔离临时目录，核对文件数量、类型、权限、公钥匹配与证书指纹，再替换目标文件。

丢失 `ca.key` **不会让已签发证书立刻无法验证**：只要客户端仍信任 `ca.crt`，既有证书可继续验证到失效或撤销。但您将无法用原 CA 签发、续发或撤销证书，通常需要建立新 CA、重新签发全部证书并滚动更新信任链。

--------

## 使用 `cert.yml` 签发证书

[`cert.yml`](https://github.com/pgsty/pigsty/blob/main/cert.yml) 只在管理节点本地运行，使用 Pigsty CA 签发通用证书。请显式传入 `cn`，避免使用脚本中的通用默认值：

```bash
./cert.yml -e cn=dbuser_dba
```

默认输出为：

```text
files/pki/misc/<cn>.key   # 0600
files/pki/misc/<cn>.crt   # 0600
files/pki/csr/<cn>.csr
```

| 参数       | 默认值                             | 说明                        |
|:---------|:--------------------------------|:--------------------------|
| `cn`     | `pigsty`                        | Common Name；实际使用时应显式指定    |
| `san`    | `[DNS:localhost, IP:127.0.0.1]` | Subject Alternative Names |
| `org`    | `pigsty`                        | Organization              |
| `unit`   | `pigsty`                        | Organizational Unit       |
| `expire` | `7300d`                         | 有效期                       |
| `key`    | `files/pki/misc/<cn>.key`       | 私钥输出路径                    |
| `crt`    | `files/pki/misc/<cn>.crt`       | 证书输出路径                    |
{.full-width}

高级示例：

```bash
# 签发带 DNS/IP SAN 的证书，SAN 必须使用 JSON 列表传入
./cert.yml -e cn=myservice \
  -e '{"san":["DNS:myservice.local","DNS:myservice","IP:10.10.10.50"]}'

# 签发一年期证书
./cert.yml -e cn=myservice \
  -e '{"san":["DNS:myservice.local","DNS:myservice","IP:10.10.10.50"]}' \
  -e expire=365d

# 自定义 key/crt 时必须同时给出两者
./cert.yml -e cn=custom \
  -e key=/secure/path/custom.key \
  -e crt=/secure/path/custom.crt
```

签发后验证证书，不要查看或复制私钥内容：

```bash
openssl x509 -in files/pki/misc/myservice.crt -noout -subject -issuer -dates -ext subjectAltName
openssl verify -CAfile files/pki/ca/ca.crt files/pki/misc/myservice.crt
```

PostgreSQL 客户端证书的 `cn` 必须与 HBA/cert 认证预期的数据库角色一致。将证书、私钥与根证书安装到客户端时，私钥应为 `0600`，且连接串使用 `sslmode=verify-full` 时，目标主机名或 IP 必须出现在服务器证书 SAN 中。

PostgreSQL 服务端证书（`files/pki/pgsql/<cls>-<seq>.crt`）自动将 `localhost`、`<pg_cluster>`、`<pg_cluster>-<pg_seq>`、`<pg_cluster><pg_dns_suffix>`、实例 IP、集群 VIP（`pg_vip_address`）、节点 VIP（`vip_address`）、[`pg_service_provider`](/docs/pgsql/param#pg_service_provider) 节点组的节点 IP 与 VIP，以及 [`pg_sans`](/docs/pgsql/param#pg_sans) 中的额外域名、IPv4 或 IPv6 地址写入 SAN。`pg_sans` 接受裸值，也接受 `DNS:` 或 `IP:` 前缀。这份 SAN 列表变化后，执行 `./pgsql.yml -l <cls> -t pg_cert,pg_reload` 即可沿用集群原有私钥重签证书并重载 PostgreSQL。

Nginx 自签名证书（`files/pki/nginx/pigsty.crt`）则自动将 `i.pigsty`、`localhost`、`infra_portal` 中的全部 `domain` 与 `domains`、全部 `infra` 节点 IP 以及开启 `vip_enabled` 的节点 `vip_address` 写入 SAN。控制机已有 `pigsty.crt` 时 Nginx 证书任务会跳过重签，变更域名或 VIP 后需先移除 `files/pki/nginx/pigsty.{key,crt}`，再重新执行 `./infra.yml -l infra -t nginx_cert,nginx_reload`。

--------

## 信任 CA 证书

仅分发公开的 `ca.crt`，绝不分发 `ca.key`。安装前先通过独立可信渠道核对 SHA-256 指纹。

### Debian / Ubuntu

```bash
sudo cp ca.crt /usr/local/share/ca-certificates/pigsty-ca.crt
sudo update-ca-certificates
```

### RHEL / Rocky / AlmaLinux

```bash
sudo cp ca.crt /etc/pki/ca-trust/source/anchors/pigsty-ca.crt
sudo update-ca-trust
```

### macOS

```bash
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain ca.crt
```

### Windows（管理员 PowerShell）

```powershell
Import-Certificate -FilePath .\ca.crt -CertStoreLocation Cert:\LocalMachine\Root
```

Infra Nginx 默认可在 `http://<infra_ip>/ca.crt` 提供公开 CA 证书。下载后仍应核对指纹；HTTP 传输本身不能证明证书真实性。

--------

## Nginx 与 Let's Encrypt

从 v4.7 起，Pigsty 使用 **lego 5 或更高版本**，通过 HTTP-01 为 Nginx 门户签发和续期。先将每个域名（含别名）的公网 DNS 指向签发节点，确保外部可以通过 TCP 80 访问 `/.well-known/acme-challenge/`，节点也能访问 ACME 服务。内置模板从 `nginx_home/acme`（默认 `/www/acme`）提供验证文件。自定义门户模板可复用内置的 `http-01.conf.j2` 片段，让验证请求直接读取该目录。即使门户启用了认证或强制跳转 HTTPS，80 端口也要放行这一路径。

未显式指定 `cert` / `key` 的公网 FQDN 门户默认自动登记到以小写主域名命名的证书组（仍兼容显式 `acme: true`）；如需为某个公网门户关闭申请，可设置 `acme: false`（或 `''`）。`*.pigsty` 始终跳过；其他非公网后缀搭配私有 ACME CA 时需显式设置 `acme`。多个门户要共用一张证书，可以像下面这样指定相同的组名，签发脚本会合并各门户的 `domain` 和公网 `domains` 更新 SAN。自备证书的门户请同时指定 `cert` 和 `key`，由运维方负责续期。

```yaml
infra_portal:
  home:
    domain: example.com
    domains: [www.example.com]
    acme: public-web
  grafana:
    domain: grafana.example.com
    endpoint: "${admin_ip}:3000"
    websocket: true
    acme: public-web
```

如果同一台机器还有其他 Certbot 站点，请先为它们安排独立的续期任务。`v4.7.0-b1` 在首次签发前就会尝试停用系统的 Certbot 定时器；从 `e4285df7` 起，主线将此操作延至所有已配置组成功签发并部署之后。两个版本都不会检查同机还有哪些站点依赖这些定时器。

在管理节点的 Pigsty 源码目录触发首次签发：单节点部署可直接执行 `make cert`；若 `infra` 组包含多个节点，多个 INFRA 节点各自在 `/var/lib/lego` 保存证书，请将 IP 替换为承接这些域名 HTTP-01 请求的节点，并为其他 TLS 入口安排证书分发。

```bash
# 单节点可用 make cert；多节点请指定承接 HTTP-01 验证的清单地址。
./infra.yml -i pigsty.yml -l 10.10.10.10 --list-hosts                                      # 多节点先核对目标
./infra.yml -i pigsty.yml -l 10.10.10.10 \
  -t nginx_config,nginx_cert_copy,nginx_reload,nginx_acme \
  --skip-tags nginx_clean,nginx_firewall -e acme_sign=true
```

部署时自动申请可设置 [`acme_sign`](/docs/infra/param/#acme_sign)，默认关闭。首次签发后，`lego.timer` 每天在本机时间 0 点和 12 点触发检查，随机延迟最多一小时。它只续期本机已经签发的证书组，新组仍需首次签发。在签发节点检查定时器、日志和客户端实际收到的证书：

```bash
systemctl list-timers --all lego.timer
journalctl -u lego.service
sudo openssl x509 -in /etc/nginx/conf.d/cert/example.com.crt -noout -dates -ext subjectAltName
openssl s_client -connect example.com:443 -servername example.com -verify_hostname example.com -verify_return_error </dev/null
```

### 从 v4.6 迁移

1. 将门户的 `certbot` 改为 `acme`（公网域名且独立出证时也可直接省略）。有多个域名共用证书时，保留原证书组名。旧清单仍可识别 `certbot` 字段，`acme` 优先级更高，显式 `acme: false` 会关闭该门户的申请。
2. 将 `certbot_sign` 改为 `acme_sign`（旧名仍兼容）。旧 `certbot_email` 与 `certbot_options` 不会传给 lego；需要账户或 CA 选项时，用 lego 的语法填写 [`acme_options`](/docs/infra/param/#acme_options)。
3. 确认节点已安装 lego 5+，在原签发节点运行一次上面的签发命令（单节点 `make cert`，多节点加 `-l` 调用 `infra.yml`）。当 lego 尚无该组证书时，部署脚本可从 `/etc/letsencrypt/live/<组名>/` 接用仍有效的证书。迁移涉及 Pigsty 的旧续期钩子和主机级 `certbot.timer`、`certbot-renew.timer`，停用时机见上文。若已有运维脚本按标签调用剧本，v4.7 推荐 `nginx_acme`，并兼容 `nginx_certbot`。

lego 将原件保存在 `/var/lib/lego/certificates/`。部署脚本校验证书与密钥配对、有效期和门户主域名，再把证书和密钥复制到 `/etc/nginx/conf.d/cert/<域名>.{crt,key}`。无可用新证书时优先保留该门户现有的有效证书，必要时回退到 Pigsty CA 证书。文件发生替换时，脚本先检查 Nginx 配置；服务运行时还会确认新 worker 已启动，失败则还原原文件。签发失败会返回错误，可在修复 DNS 或验证路径后重试。

--------

## 故障排查与验收

| 现象                 | 核对项                                                       |
|:-------------------|:----------------------------------------------------------|
| 浏览器不信任内部证书         | 客户端是否安装了正确 `ca.crt`；主机名是否在 SAN；系统时间是否准确                   |
| `verify-full` 失败   | 连接主机名、证书 SAN、证书链与根证书是否一致                                  |
| lego HTTP-01 失败 | DNS、80 端口、Nginx ACME webroot、代理/CDN 与速率限制                 |
| 客户端仍收到旧证书  | 检查签发节点、证书组、lego 日志，以及每个 TLS 入口当前使用的证书 |
| 权限错误               | 私钥 `0600`（部署后的 Nginx key 为 `0640 root:nginx`）；证书/目录属主是否正确 |
| CA 轮换后服务互信失败       | 是否按客户端信任 → 服务证书 → 服务重载的顺序完成滚动更新                           |
{.full-width}

最终验收应分别证明：证书内容与 SAN 正确、链验证成功、服务实际加载新证书、目标客户端信任、续期定时器已启用并可查看执行结果。生成了文件或 playbook 返回成功，都不能替代这些检查。
