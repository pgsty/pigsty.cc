---
title: app/insforge
weight: 880
description: 使用 Pigsty 托管的 PostgreSQL 部署 InsForge 后端即服务平台
icon: fa-solid fa-layer-group
categories: [参考]
---

`app/insforge` 配置模板用于部署 InsForge OSS，并使用 Pigsty 托管的 PostgreSQL 作为外部数据库。

2026-11-30 的 amd64 启动验证使用 InsForge `v2.3.5`、PostgreSQL 18.7 和 `insforge_pg_utils`。API 与 Deno 运行时均通过健康检查。

更多细节请参考：**[InsForge 部署教程](/docs/app/insforge/)**


--------

## 配置概览

- 配置名称： `app/insforge`
- 节点数量：单节点
- 配置说明：部署 InsForge App、PostgREST、Deno Runtime，并创建所需 PostgreSQL 用户、角色、数据库与扩展
- 适用系统：`el8`, `el9`, `el10`, `d12`, `d13`, `u22`, `u24`, `u26`
- 适用架构：`x86_64`, `aarch64`
- 相关配置：[`meta`](/docs/conf/meta/)、[`supabase`](/docs/conf/supabase/)

启用方式：

```bash
./configure -c app/insforge [-i <primary_ip>]
```


--------

## 配置内容

源文件地址：[`pigsty/conf/app/insforge.yml`](https://github.com/pgsty/pigsty/blob/main/conf/app/insforge.yml)

{{< include file="yaml/app/insforge.yml" code=true lang="yaml" >}}


--------

## 配置解读

`app/insforge` 模板默认部署：

- InsForge 主服务：`ghcr.io/insforge/insforge-oss:v2.3.5`，端口 `7130`
- PostgREST：`postgrest/postgrest:v12.2.12`，回环入口 `127.0.0.1:5430`
- Deno Runtime：`denoland/deno:alpine-2.0.6`，回环入口 `127.0.0.1:7133`
- PostgreSQL 数据库：`insforge`
- 扩展：`pgcrypto`、`http`、`pg_cron`；另需在每个数据库节点安装并预加载 `insforge_pg_utils`
- PostgreSQL 18，并为 `project_admin` 开启 `BYPASSRLS`
- 本机 Docker 网段 HBA：`172.16.0.0/12`
- Nginx 入口：`isf.pigsty` -> `10.10.10.10:7130`

首次部署须先初始化 INFRA，再安装 PostgreSQL 软件包和 `pgutils` 工具库，最后初始化数据库，详见 [部署步骤](/docs/app/insforge/#快速开始)。既有库升级到 v2.3.5 时由应用自动执行迁移 065（v2.3.3 引入）与 066，不重放 `files/insforge.sql`。

**访问方式**：

```bash
http://<IP>:7130
http://isf.pigsty
```

默认管理员账号为 `admin@example.com` / `pigsty`。生产环境必须修改 `JWT_SECRET`、`ENCRYPTION_KEY`、`ROOT_ADMIN_PASSWORD` 与数据库密码；这些值还要与 `pg_parameters` 中的加密及授权设置保持一致。
