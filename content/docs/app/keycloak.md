---
title: Keycloak 身份与访问管理
weight: 619
description: 使用 Pigsty 的单节点模板部署 Keycloak，配置 HTTPS 入口、PostgreSQL 连接和首个管理员。
module: [SOFTWARE]
categories: [参考]
---

[**Keycloak**](https://www.keycloak.org/) 为应用提供单点登录、用户管理和身份认证。Pigsty 的 [**`app/keycloak` 模板**](/docs/conf/keycloak/) 在一台主机上部署 Nginx、Keycloak `26.8.2` 和 PostgreSQL 18。Keycloak 以生产模式（`start`）运行，数据库由 Pigsty 管理。

这套配置适合能接受单机维护停机的环境。即使 PostgreSQL 有备库，单个 Keycloak 实例停机时用户也无法登录。

## 全新安装

在全新主机上 [**安装 Pigsty**](/docs/deploy/install/)，进入 Pigsty 目录生成清单。

```bash
cd ~/pigsty
./configure -c app/keycloak -g
vi pigsty.yml
```

`-g` 分别生成数据库属主密码 `keycloak_db_password` 和临时管理员密码 `KC_BOOTSTRAP_ADMIN_PASSWORD`。原始模板中的两项均为空。请妥善备份生成的清单。

部署前，将 `KC_HOSTNAME`、`infra_portal.keycloak.domain` 和 `node_etc_hosts` 中的 `sso.pigsty` 换成实际域名。`KC_HOSTNAME` 应填写完整的 HTTPS 地址。配置 DNS 和 [**受信任的证书**](/docs/infra/admin/cert/)，确保客户端能够通过这个地址验证令牌签发者（issuer）。

```bash
./deploy.yml
./docker.yml -l keycloak
./app.yml -l keycloak
```

## 接管管理员账号

1. 先将访问范围限制在管理网络。打开 `https://sso.pigsty/admin/`（替换为实际域名），使用 `temp-admin` 和清单中的临时密码登录。
2. 在 `master` 领域创建具名的永久管理员，启用多因素认证。另开会话确认新账号能管理系统，再删除临时账号。
3. 将清单中的 `apps.keycloak.conf.KC_BOOTSTRAP_ADMIN_PASSWORD` 设为 `""`，执行 `./app.yml -l keycloak -t app_config,app_launch` 重建容器。清空配置不会删除用户。临时账号仅在创建 `master` 领域时引导，已有实例请参考 [**管理员恢复流程**](https://www.keycloak.org/server/bootstrap-admin-recovery)。
4. 在应用节点执行 `cd /opt/keycloak && make info` 检查健康状态。通过 HTTPS 访问 `/realms/master/.well-known/openid-configuration`，核对 `issuer`。在单独的业务领域测试登录、刷新令牌和退出。

## 网络与数据库

- [**Nginx 门户**](/docs/infra/admin/portal/) 终止 TLS，重写转发头，代理到 `127.0.0.1:8891`。默认入口也提供管理控制台和 REST API，上线前请限制 `/admin/` 的访问来源。健康检查和指标端口 `9000` 仅在容器回环地址监听。
- Keycloak 通过 `5436` 连接 PostgreSQL 主库服务，使用独立的 `keycloak` 数据库和非超级用户。`KC_DB_TLS_MODE=verify-server` 校验 CA 与服务端身份。每个候选主库的证书都必须覆盖 `KC_DB_URL_HOST`，`KEYCLOAK_CA_FILE` 默认指向宿主机的 `/etc/pki/ca.crt`。
- 模板将容器内存限制为 `2 GiB`，连接池上限为 `20`。扩容时须另外规划负载均衡、缓存发现与数据库连接预算。

## 升级与回退

Keycloak 启动时会执行数据库迁移。升级前备份数据库、清单、证书及自定义主题和提供程序，在恢复的副本上演练。连接生产库启动新版本前先停止旧实例。回退时一并恢复对应版本的数据库、配置和镜像。
