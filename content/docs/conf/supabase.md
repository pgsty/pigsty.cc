---
title: supabase
aliases: [/docs/conf/supa/]
weight: 805
description: 使用 Pigsty 托管的 PostgreSQL 自建 Supabase 开源 Firebase 替代方案
icon: fa-solid fa-bolt
categories: [参考]
---

`supabase` 配置模板提供了自建 Supabase 的参考配置，使用 Pigsty 托管的 PostgreSQL 作为底层存储。

更多细节，请参考 **[Supabase 自建教程](/docs/app/supabase/)**


--------

## 配置概览

- 配置名称： `supabase`（别名：`supa`、`app/supa`）
- 节点数量： 单节点
- 配置说明：使用 Pigsty 托管的 PostgreSQL 自建 Supabase
- 适用系统：`el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- 适用架构：`x86_64`, `aarch64`
- PostgreSQL：默认 PG18，可选 PG15–19（EL8 最高 PG18）
- Supabase：`self-hosted/v0.8.6` 配套应用镜像集合
- API 网关：默认使用 Envoy（`api-gw`），可选 Kong 覆盖配置
- 相关配置：[`meta`](/docs/conf/meta/)，[`rich`](/docs/conf/rich/)

启用方式：

```bash
./configure -c supabase -g         # 默认 PG18
# ./configure -c supabase -g -v 19  # 新装选用 PG19 时改用此命令
```

`-g` 仅用于全新安装。下方是生成凭据前的公开示例，不能直接用于生产。请将生成的 `pigsty.yml` 安全地备份到其他主机，升级时沿用原有清单与密钥。


--------

## 配置内容

源文件地址：[`pigsty/conf/supabase.yml`](https://github.com/pgsty/pigsty/blob/main/conf/supabase.yml)，与同版本的 `app/supabase/` 配套使用。网关切换与版本升级说明见 [**应用说明**](/docs/app/supabase/)。

{{< include file="yaml/supabase.yml" code=true lang="yaml" >}}

--------

## 安装过程

{{< asciinema file="demo/supabase.cast" markers="0:检查环境,11:安装,43:配置,307:Docker,321:域名,340:App,350:检查" speed="1.3" autoplay="true" loop="true" >}}


--------

## 配置解读

`supabase` 模板提供了完整的 Supabase 自建方案，让您可以在自己的基础设施上运行这个开源 Firebase 替代品。

**架构组成**：
- **PostgreSQL**：Pigsty 托管的生产级 PostgreSQL（支持高可用）
- **Docker 容器**：Supabase 无状态服务（Auth、Storage、Realtime、Edge Functions 等）
- **API 网关**：`api-gw` 默认运行 Envoy，绑定 `127.0.0.1:8000`，由本机 Nginx 提供 HTTPS 入口。可选的 Kong 覆盖配置还绑定 `127.0.0.1:8844`。
- **Silo**：由 MINIO 模块部署的 S3 兼容对象存储，用于文件存储和 PostgreSQL 备份
- **Nginx**：反向代理和 HTTPS 终止

**关键特性**：
- 使用 Pigsty 管理的 PostgreSQL 替代 Supabase 自带的数据库容器
- 默认使用外置 PG18
- 支持 PostgreSQL 高可用（可扩展为三节点集群）
- 安装 pg_net、pgjwt、pg_graphql、vector 等扩展包，按需启用 `pg_graphql`
- 使用独立的 `_supabase` 数据库存储内部日志分析数据，并由 `supa-kick` 定时推进处理
- 集成 Silo 对象存储用于文件上传和备份
- 支持 HTTPS 和 Let's Encrypt 自动证书

**部署步骤**：

先在管理节点 [**安装 Pigsty**](/docs/deploy/install/)。

```bash
cd ~/pigsty
./configure -c supabase -g                # 全新安装时生成凭据
vi pigsty.yml                             # 核对域名、外部 URL 和证书
./deploy.yml                              # 安装 Pigsty、PostgreSQL、Silo
./docker.yml -l supabase                  # 在 supabase 组安装 Docker
./app.yml -l supabase                     # 在 supabase 组启动容器
```

**访问方式**

通过配置的 HTTPS 域名（默认 `https://supa.pigsty`）登录 Studio，用户名为 `supabase`，密码取自清单中的 `DASHBOARD_PASSWORD`。网关只监听宿主机回环地址。
需要直连数据库时，可使用 `psql -h 10.10.10.10 -U supabase_admin -d postgres -W`，按提示输入密码。


**适用场景**：
- 需要自建 BaaS (Backend as a Service) 平台
- 希望完全掌控数据和基础设施
- 需要企业级 PostgreSQL 高可用和备份
- 对 Supabase 云服务有合规或成本考虑

**注意事项**：
- `-g` 生成 `JWT_SECRET` 及配套的 `ANON_KEY`、`SERVICE_ROLE_KEY`，两枚 HS256 令牌有效期为五年。服务角色密钥仅供服务器端使用。
- 生成的 [`pg_secret_key`](/docs/pgsql/param/#pg_secret_key) 与 pgBackRest 仓库加密密码需与加密数据一起长期保管。
- `SUPABASE_PUBLIC_URL` 填写网关的 HTTPS 根地址，`SITE_URL` 填写前端地址，`API_EXTERNAL_URL` 保留 `/auth/v1` 后缀。
- 清单默认关闭公开注册、邮件自动确认、手机注册和手机自动确认。开放注册前请配置 SMTP 和允许的回调地址。
- Docker 网络需要能访问 PostgreSQL；模板中的 Docker HBA 范围为 `172.16.0.0/12`，应根据实际容器网络调整
- 升级前核对目标版本的迁移步骤，不要在既有数据库上重放新库基线 `files/supabase.sql`
