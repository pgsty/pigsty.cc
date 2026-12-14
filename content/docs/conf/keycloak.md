---
title: app/keycloak
weight: 902
description: 在单台主机上部署 Keycloak、Nginx 和 Pigsty 托管的 PostgreSQL。
icon: fa-solid fa-key
categories: [参考]
---

使用 [**`app/keycloak`**](/docs/app/keycloak/) 在全新主机上部署单节点身份服务。模板默认使用 PostgreSQL 18，常规 Linux 部署可选 PG15–18。

```bash
./configure -c app/keycloak -g
```

## 配置内容

[**`conf/app/keycloak.yml`**](https://github.com/pgsty/pigsty/blob/main/conf/app/keycloak.yml) 中的数据库属主和临时管理员密码由 `-g` 分别生成。部署前请设置实际域名和证书。

{{< include file="yaml/app/keycloak.yml" code=true lang="yaml" >}}

## 配置解读

- `keycloak` 组运行 Docker Compose。Nginx 将 `https://sso.pigsty` 转发到同机的 `127.0.0.1:8891`。
- `pg-meta` 组提供独立的 UTF-8 数据库及同名属主 `keycloak`。应用走主库服务 `5436`，绕过 PgBouncer。拆分节点时，请核对 HAProxy 的来源地址、HBA 规则和 PostgreSQL 证书。
- [**`files/keycloak.sql`**](https://github.com/pgsty/pigsty/blob/main/files/keycloak.sql) 在首次迁移前收紧共享角色的权限。更改数据库或角色名时，同步修改基线 SQL。导入已有库时另行核对既有对象的授权。

部署及临时账号清理步骤见 [**Keycloak 应用文档**](/docs/app/keycloak/)。
