---
title: Supabase 企业级自建
weight: 555
description: 使用 Pigsty 自托管企业级 supabase，带有监控、高可用、PITR、IaC 以及 636 个已打包 PG 扩展。
module: [SOFTWARE]
categories: [参考]
---

Supabase 很好，拥有属于你自己的 supabase 则好上加好。
Pigsty 可以帮助您在自己的服务器上（物理机/虚拟机/云服务器），一键自建企业级 supabase
—— 更多扩展，更好性能，更深入的控制，更合算的成本。

> 截至 2026-08，Supabase 的 [官方自托管文档](https://supabase.com/docs/guides/self-hosting) 推荐 Docker，并将其他实现归为社区项目；Pigsty 是独立的社区集成，目前不在该页面的项目列表中。

本教程需要您有 Linux 基础知识，否则建议直接使用 Supabase 云服务或 “Docker Compose” 自建。

下面的安装命令使用配套的 [**应用文件**](https://github.com/pgsty/pigsty/tree/main/app/supabase) 与 [**配置模板**](https://github.com/pgsty/pigsty/blob/main/conf/supabase.yml)，默认使用 Envoy（`api-gw`）网关和外置 PG18。

模板基于 Supabase [**`self-hosted/v0.8.6`**](https://github.com/supabase/supabase/tree/d65dacdb74d173f73839c98c09d74ddcc88a6502/docker)。以下命令仅用于全新安装。已有部署请先阅读 [**升级说明**](#升级现有部署)，保留原有凭据和加密密钥。



--------

## 简短版本

在 [**兼容的 Linux 主机**](/docs/deploy/prepare) 上 [**安装 Pigsty**](/docs/deploy/install/)，然后使用 `supabase` 模板配置并部署：

```bash
cd ~/pigsty
./configure -c supabase -g # 为全新安装生成凭据
vi pigsty.yml              # 设置域名、外部 URL 和证书
./deploy.yml               # 标准单机部署 pigsty
./docker.yml -l supabase   # 在 supabase 组安装 docker 模块
./app.yml -l supabase      # 在 supabase 组启动无状态容器（可能较慢）
```

通过配置的 HTTPS 门户（默认 `https://supa.pigsty`）访问 Studio。使用 `supabase` 和清单中的 `DASHBOARD_PASSWORD` 登录。网关默认只监听 `127.0.0.1:8000`，公开注册默认关闭。

![Supabase](/img/pigsty/supabase.webp)

{{< asciinema file="demo/supabase.cast" markers="0:检查环境,11:安装,43:配置,307:Docker,321:域名,340:App,350:检查" speed="1.3" autoplay="true" loop="true" >}}



--------

## 检查清单

- [ ] 至少一台 2C4G 的服务器；完整 Supabase 栈建议 4C8G 或更高
- [ ] 带有静态内网 IPv4 地址
- [ ] 安装支持的 [**Linux 发行版**](/docs/ref/linux)
- [ ] [**标准安装**](/docs/setup/install) Pigsty
- [ ] 配置 DNS、受信任的证书和外部 URL，将生成的清单安全地备份到其他主机
- [ ] [**安装 Docker 模块**](/docs/docker)，确保代理/镜像站可用
- [ ] 使用 Pigsty 提供的 [`app.yml`](/docs/docker/playbook) 拉起 Supabase


------

## 目录

- [Supabase是什么？](#supabase是什么)
- [为什么要自建它？](#为什么要自建)
- [单机自建快速上手](#单节点自建快速上手)
- [升级现有部署](#升级现有部署)
- [进阶主题：安全加固](#进阶主题安全加固)
- [进阶主题：域名接入](#进阶主题域名接入)
- [进阶主题：外部对象存储](#进阶主题外部对象存储)
- [进阶主题：使用SMTP](#进阶主题使用smtp)
- [进阶主题：真·高可用](#进阶主题真高可用)

------

## Supabase是什么？

[Supabase](https://supabase.com/) 是一个 BaaS （Backend as Service），开源的 Firebase，是 AI Agent 时代最火爆的数据库 + 后端解决方案。
Supabase 对 PostgreSQL 进行了封装，并提供了身份认证，消息传递，边缘函数，对象存储，并基于 PG 数据库模式自动生成 REST API；按需启用 `pg_graphql` 后，也可以提供 GraphQL API。

Supabase 旨在为开发者提供一条龙式的后端解决方案，减少开发和维护后端基础设施的复杂性。
它能让开发者告别绝大部分后端开发的工作，**只需要懂数据库设计与前端即可快速出活！**
开发者只要用 Vibe Coding 糊个前端与数据库模式设计，就可以快速完成一个完整的应用。

目前，Supabase 是 [PostgreSQL 开源生态](https://ossrank.com/cat/368-postgresql-ecosystem) 中人气最高的开源项目之一；截至 2026-08，其 [GitHub 仓库](https://github.com/supabase/supabase/) 已有超过十万 Star。
Supabase 也提供免费云服务额度；当前 [免费计划](https://supabase.com/pricing) 包含共享 CPU、500 MB 内存、500 MB 数据库额度与 1 GB 文件存储，具体配额以后续官方页面为准。

------

## 为什么要自建？

既然 Supabase 云服务这么香，为什么要自建呢？

最直观的原因是我们在《[云数据库是智商税吗？](https://vonng.com/cloud/rds/)》中提到过的：当数据、计算或可用性需求超出托管服务套餐的适用范围时，成本可能快速增长。
而且在当下，足够可靠的 [本地企业级 NVMe SSD](https://vonng.com/cloud/bonus/) 在性价比上与 [云端存储](https://vonng.com/cloud/ebs/) 有着三到四个数量级的优势，而自建能更好地利用这一点。

另一个重要的原因是 **功能**， Supabase 云服务的功能受限 —— 很多强力 PG 扩展因为多租户安全挑战与许可证的原因无法以云服务的形式。
故而尽管 [扩展是 PostgreSQL 的核心特色](https://vonng.com/pg/pg-eat-db-world)，Supabase 官方当前只承诺 [预配置 50 多个扩展](https://supabase.com/docs/guides/database/extensions)，具体清单还会随平台版本变化。
而通过 Pigsty 自建的 Supabase 则提供了多达 [**{{< param pgext_count >}}**](/ext/list/) 个开箱即用的 PG 扩展。

此外，自主可控与规避供应商锁定也是自建的重要原因 —— 尽管 Supabase 虽然旨在提供一个无供应商锁定的 Google Firebase 开源替代，但实际上自建高标准企业级的 Supabase 门槛并不低。
Supabase 内置了一系列由他们自己开发维护的 PG 扩展。Supabase 在 2024 年收购了 Oriole 团队，并把 [**OrioleDB**](/docs/pgsql/kernel/orioledb) 作为可选 Public Alpha 提供；它不是生产环境默认内核，也不能表述为已计划替换原生 PostgreSQL。部分 Supabase 扩展和带补丁内核不由 PGDG 官方仓库提供。

这实际上是某种隐性的供应商锁定，阻止了用户使用除了 supabase/postgres Docker 镜像之外的方式自建，Pigsty 则提供开源，透明，通用的方案解决这个问题。
我们将 Supabase 自研与用到的 10 个缺失扩展打成开箱即用的 RPM/DEB 包，覆盖当前 `supabase` 模板声明支持的 [Linux 发行版](/docs/ref/linux)：EL 8/9/10、Debian 12/13、Ubuntu 22.04/24.04/26.04，以及 x86_64/aarch64 架构。

| 扩展                                       | 说明                                                         |
|------------------------------------------|------------------------------------------------------------|
| [`pg_graphql`](/ext/e/pg_graphql/)       | 提供 PG 内的 GraphQL 支持 (RUST)，Rust 扩展，由 PIGSTY 提供，按需启用        |
| [`pg_jsonschema`](/ext/e/pg_jsonschema/) | 提供 JSON Schema 校验能力，Rust 扩展，由 PIGSTY 提供                    |
| [`wrappers`](/ext/e/wrappers/)           | Supabase 提供的外部数据源包装器捆绑包，Rust 扩展，由 PIGSTY 提供                |
| [`index_advisor`](/ext/e/index_advisor/) | 查询索引建议器，SQL 扩展，由 PIGSTY 提供                                 |
| [`pg_net`](/ext/e/pg_net/)               | 用 SQL 进行异步非阻塞 HTTP/HTTPS 请求的扩展 (supabase)，C 扩展，由 PIGSTY 提供 |
| [`vault`](/ext/e/supabase_vault/)        | 在 Vault 中存储加密凭证的扩展 (`supabase_vault`)，C 扩展，由 PIGSTY 提供（默认预加载） |
| [`pgjwt`](/ext/e/pgjwt/)                 | JSON Web Token API 的 PG 实现 (supabase)，SQL 扩展，由 PIGSTY 提供   |
| [`pgsodium`](/ext/e/pgsodium/)           | 表数据加密扩展，由 PIGSTY 提供（上游已弃用，模板已切换至 `supabase_vault`）         |
| [`supautils`](/ext/e/supautils/)         | 用于在云环境中确保数据库集群的安全，C 扩展，由 PIGSTY 提供                         |
| [`pg_plan_filter`](/ext/e/plan_filter/)  | 使用执行计划代价过滤阻止特定查询语句，C 扩展，由 PIGSTY 提供                        |
{.full-width .wide .expand}

同时，我们在 Supabase 自建部署中默认 [安装](/docs/pgsql/ext/install) 绝大多数扩展，您可以参考可用扩展列表按需 [启用](/docs/pgsql/ext/create)。
新版模板会安装 `pg_graphql` 扩展包，但不再默认创建 `pg_graphql` 扩展对象；如果需要 GraphQL API，可以在目标数据库中执行 `CREATE EXTENSION IF NOT EXISTS pg_graphql;`，模板中的事件触发器会自动重建 `graphql_public.graphql` 入口与访问权限。

同时，Pigsty 还会负责好底层 [高可用](/docs/concept/ha/) [PostgreSQL](/docs/pgsql/) 数据库集群，高可用 [Silo](/docs/minio/) 对象存储集群的自动搭建，甚至是 [Docker](/docs/docker/) 容器底座的部署与 [Nginx](/docs/infra/admin/portal) 反向代
理，[域名配置](/docs/infra/admin/domain) 与 [HTTPS证书签发](/docs/infra/admin/cert)。 您可以使用 Docker Compose 拉起任意数量的无状态 Supabase 容器集群，并将状态存储在外部 Pigsty 自托管数据库服务中。

在这一自建部署架构中，您获得了使用不同内核的自由（当前模板支持 PG15–19，默认 PG18，EL8 最高 PG18），加装 [**{{< param pgext_count >}}**](/ext/list/) 个扩展的自由，扩容与伸缩 Supabase / Postgres / Silo 的自由，
免于数据库运维杂务的自由，以及免于供应商锁定，本地运行到地老天荒的自由。 而相比于使用云服务需要付出的代价，不过是准备服务器和多敲几行命令而已。


------

## 单节点自建快速上手

让我们先从单节点 Supabase 部署开始，我们会在后面进一步介绍多节点高可用部署的方法。

[准备](/docs/deploy/prepare) 一台全新 [Linux 服务器](/docs/deploy/prepare)，使用 Pigsty 提供的 [`supabase`](/docs/conf/supabase/) 配置模板执行 [标准安装](/docs/setup/install)，
然后运行 [`docker.yml`](/docs/docker/playbook#dockeryml) 和 `app.yml` 拉起 Supabase 容器。Nginx 在同一主机上终止 TLS，将 HTTP 请求重定向到 HTTPS。

```bash
cd ~/pigsty
./configure -c supabase -g # 为全新安装生成凭据
vi pigsty.yml              # 设置域名、外部 URL 和证书
./deploy.yml               # 安装 pigsty
./docker.yml -l supabase   # 在 supabase 组安装 docker compose 组件
./app.yml -l supabase      # 在 supabase 组启动无状态容器
```

执行 `./deploy.yml` 前，请先检查 `pigsty.yml` 中的 [**域名与证书**](#进阶主题域名接入)。`SUPABASE_PUBLIC_URL` 应与网关的 HTTPS 地址一致，`SITE_URL` 指向前端，`API_EXTERNAL_URL` 是带 `/auth/v1` 后缀的 Auth 地址。Silo 端点也需要正确的域名解析和匹配的证书。

`-g` 会生成应用凭据和加密密钥，省略它会保留公开的演示凭据。部署完成后，通过 `SUPABASE_PUBLIC_URL` 登录 Studio。请限制 Studio 和管理接口的访问范围。

![Supabase](/img/pigsty/supabase.webp)

**注意事项：**

- 在中国大陆地区，Pigsty 默认使用 1Panel 与 1ms 提供的 DockerHub 镜像站点下载 Supabase 相关镜像，可能会较慢。
- 你也可以自行配置 [代理](/docs/docker/usage#代理) 与 [镜像站](/docs/docker/usage#镜像站)，`cd /opt/supabase; make pull` 手动拉取镜像。离线导出前先执行 `make pull`，再执行 `make save`，镜像集合以所用版本的 Compose 为准。我们亦提供包含完整离线安装方案的 Supabase 自建专家咨询服务。
- 离线包同时包含 Envoy 与 Kong。即使只启用一个网关，也请先拉取两套镜像。
- 清单默认设置 `DISABLE_SIGNUP: true`，并关闭邮件自动确认、手机注册和手机自动确认。单独使用应用目录中的 `.env` 时，演示默认值仍会自动确认邮箱和手机号。




------

## 自建关键技术决策

以下是一些自建 Supabase 会涉及到的关键技术决策，供您参考：

使用默认的 **单节点部署** Supabase 无法享受到 PostgreSQL / Silo 的高可用能力。
尽管如此，单节点部署相比官方纯 Docker Compose 方案依然要有显著优势： 例如开箱即用的监控系统，自由安装扩展的能力，各个组件的扩缩容能力，以及提供兜底数据库时间点恢复能力等。

Pigsty 的 Supabase 模板不启动上游 Compose 中的 `db` 与 `supavisor` 容器，也不使用 Supabase 自带连接池。
无状态容器直接通过 Pigsty 管理的 PostgreSQL 服务接入数据库；单节点模板中默认使用 `5436` 服务端口，它始终路由到当前主库。

模板中的 Logflare / Analytics 不再写入业务库的 `postgres._analytics`，而是使用独立的 `_supabase` 数据库与其中的 `_analytics` 模式。
这样可以避免 `oban_jobs`、`oban_peers` 等内部调度表落在项目库的 `public` 模式中，触发 Supabase Advisor 的 RLS 告警；相关位置由 `LOGFLARE_DB` 与 `LOGFLARE_SCHEMA` 控制。

Supabase Studio 的 Query Performance 页面会在 `public, extensions` 搜索路径下访问 `pg_stat_statements`。
Pigsty 仍然将 `pg_stat_statements` 扩展对象保留在 `monitor` 模式中，以兼容 `pg_exporter` 与现有监控面板；模板会在 `extensions` 模式中创建兼容视图与函数，供 Studio 使用。

网关服务名为 `api-gw`，默认使用 Envoy `1.39.6`。Kong `3.9.5` 作为过渡选项保留。Studio 镜像版本为 `2026.11.30-sha-2135b29`。

<details>
<summary>网关切换方式</summary>

在已部署的 `/opt/supabase` 目录中执行以下命令可切换到 Kong。后续启动和升级请沿用相同的覆盖文件组合。

```bash
docker compose -f docker-compose.yml -f docker-compose.kong.yml up -d --wait
```

两个网关都通过 `API_GW_HTTP_PORT` 发布 HTTP 端口，清单默认值为 `127.0.0.1:8000`。只有 Kong 额外发布 `KONG_HTTPS_PORT`，默认值为 `127.0.0.1:8844`。

</details>

如果您只有一台服务器，或者选择在云服务器上自建，Pigsty 建议您使用外部的 S3 替代本地的 Silo 作为对象存储，存放 PostgreSQL 的备份，并承载 Supabase Storage 服务。
这样的部署可在单机故障后提供小时级恢复的兜底路径；实际 RPO 取决于最近一次可恢复备份、WAL 归档状态与对象存储可用性，不能仅凭该拓扑承诺固定数值。

在严肃的生产部署中，Pigsty 建议使用至少 3～4 个节点的部署策略，确保 Silo 与 PostgreSQL 都使用满足企业级高可用要求的多节点部署。
在这种情况下，您需要相应准备更多节点与磁盘，并相应调整 `pigsty.yml` 配置清单中的集群配置，以及 supabase 集群配置中的接入信息，使用高可用接入点访问服务。

Supabase 的部分功能需要发送邮件，所以要用到 SMTP 服务。除非单纯用于内网，否则对于严肃的生产部署，建议使用 SMTP 云服务。自建的邮件服务器发送的邮件容易被标记为垃圾邮件导致拒收。

如果您的服务直接向公网暴露，我们强烈建议您使用真正的域名与 HTTPS 证书，并通过 [Nginx 门户](/docs/infra/admin/portal) 访问。

接下来，我们会依次讨论一些进阶主题。如何在单节点部署的基础上，进一步提升 Supabase 的安全性、可用性与性能。


------

## 升级现有部署

部署时使用同一版本的 `app.yml`、`app/supabase/`、`conf/supabase.yml` 和相关 SQL。较早版本请先逐节检查下方迁移要求。

### 从 0.8.4 升级到 0.8.6

**Realtime 和 Logflare 启动时会执行单向迁移。** 安排维护窗口，停止写入，确认 `postgres`、`_supabase`、Silo 或 S3 对象、函数、代码片段、清单、`.env`、证书与本地覆盖文件均可恢复。先在副本上演练。回退时须同时恢复旧镜像、对应的数据和配置。

1. 把新选项合并到原清单，保留所有凭据和加密密钥。升级时不要重跑 `configure -g`、`deploy.yml` 或新库基线 `files/supabase.sql`。
2. 若 Nginx 与网关同机，将 `API_GW_HTTP_PORT` 设为 `"127.0.0.1:8000"`，`KONG_HTTPS_PORT` 设为 `"127.0.0.1:8844"`。旧的纯数字端口会发布到所有网卡。单独更新 [**Nginx 门户**](#进阶主题域名接入)，核对上游地址、HTTPS 跳转和注册策略。
3. 备份自定义函数及本地改动，一起更新 Compose 文件、Realtime 启动脚本、网关模板、完整的 Edge Functions worker 和 Vector 配置。默认 Envoy 与 HS256 组合使用 `./app.yml -l supabase`。使用覆盖文件时，先执行 `./app.yml -l supabase -t app_install,app_config`，再进入 `/opt/supabase`，按原来的 `-f` 组合启动并等待服务就绪。
4. 验证登录、PostgREST、Realtime 订阅、文件上传下载、Edge Functions 和 Studio 日志。门户与 Envoy 的空闲超时为 300 秒。检查网关为 Storage、REST 和函数响应添加的内容安全策略（CSP）。签名上传 URL 默认有效期改为 7200 秒，若要保留旧值，请设 `UPLOAD_SIGNED_URL_EXPIRATION_TIME: 60`。

[**模板升级记录**](https://github.com/pgsty/pigsty/tree/main/app/supabase#existing-deployments) 覆盖了 PostgreSQL 18.7 上 Realtime `v2.148.3 → v2.177.1` 和 Logflare `1.50.15 → 1.56.0` 的独立迁移与还原。完整业务栈仍需单独演练。

<details>
<summary>0.8.4 升级说明：安全更新、单向 Storage 迁移与 Edge Functions</summary>

`self-hosted/v0.8.4` 是安全更新：修复 Storage 签名断点续传（TUS）URL 绕过 RLS、分片上传解析拒绝服务与预签名 URL 重放，修复 Realtime 伪造广播与跨租户频道访问，并包含 Envoy、imgproxy 与 Edge Runtime 的漏洞修复。

**先备份数据库。** Storage `v1.89.12` 启动时会对 `storage` 模式执行单向迁移，之后回退到 Storage `v1.74.0` 会导致所有上传失败。重建容器前用 `pig pb info` 确认存在最近一次可恢复备份。如果实例曾通过手工固定镜像运行过 Storage `v1.72.0`-`v1.72.3`，先应用 [storage#1394](https://github.com/supabase/storage/issues/1394) 中的修复。

本次升级无需变更存量数据库 SQL：上游 `docker/volumes/db/` 与配套的 `supabase/postgres` 镜像在 0.8.2 与 0.8.4 之间完全相同，Auth、Storage 与 Realtime 会在启动时执行各自的模式迁移。全新部署现默认通过 `/pg/bin/pg-getkey` 预加载 `supabase_vault`（`0.3.2+`）替代 `pgsodium`，已运行 `pgsodium` 的存量集群升级 `0.8.4` 无需改动数据库扩展。尚未升级到 0.8.2 的数据库仍需先完成下方的 0.8.2 步骤。

请检查以下行为变化：

- 网关不再为 `/functions/v1/` 应答预检请求或添加 CORS 响应头。从浏览器调用的 Edge Functions 需要自行 [处理 CORS](https://supabase.com/docs/guides/functions/cors)。两个网关都会在该路由上转换 `sb_` publishable/secret key。
- Functions 容器的内存上限由 `FUNCTIONS_MEMORY_LIMIT` 控制（默认 `2g`），由所有 worker 共享，单个 worker 最多 256 MiB。0.8.4 的请求空闲超时为 150 秒，当时 Pigsty 门户的读超时为 120 秒。
- 移除了裸路径 `/.well-known/oauth-authorization-server`。请改用 `/.well-known/oauth-authorization-server/auth/v1`，或不再需要 API Key 的 `/auth/v1/.well-known/oauth-authorization-server` 与 `/auth/v1/.well-known/openid-configuration`。
- Realtime 以 UID 65534 运行，挂载的文件需对该用户可读。Postgres Changes 订阅按模式名与表名精确匹配。
- 0.8.4 使用 Logflare `1.50.15`。升级到 0.8.6 时请按上方步骤处理日志库迁移。

服务名称没有变化。更新文件后，使用原有的 Compose 覆盖文件组合重建即可。完整清单见 [模板升级说明](https://github.com/pgsty/pigsty/tree/main/app/supabase#existing-deployments)。

</details>

<details>
<summary>0.8.2 升级说明：网关、JWT 设置与授权</summary>

升级前备份 PostgreSQL、对象存储和应用卷，并检查本地定制。旧模板的网关服务名为 `kong`，新模板为 `api-gw`；**替换旧 Compose 文件前**，在旧应用目录执行 `docker compose down`，不要加 `-v`，以停止旧网关并释放端口，同时保留卷和外置数据。只用新文件执行 `up -d` 可能留下旧 `kong` 容器并造成端口或容器名冲突。

`files/supabase.sql` 是新安装基线，**不要在现有数据库上整体重放**。仅更新容器不会应用新增 SQL 授权，也不会移除旧数据库设置。`0.8.2` 移除了 SQL 可读的 `app.settings.jwt_secret` 和 PostgREST 的 `PGRST_APP_SETTINGS_JWT_SECRET`；应用层 JWT 验证配置和 `app.settings.jwt_exp` 保留。

先检查依赖 `current_setting('app.settings.jwt_secret')` 的自定义 SQL 函数。如仍需签名密钥，按 [上游迁移说明](https://github.com/supabase/supabase/pull/45003) 改用受限的 Vault secret，仅授权函数所有者读取，避免通过公开 RPC 返回解密后的密钥。

完成配套文件准备、依赖处理和备份后，以数据库管理员身份连接到目标库执行以下窄升级 SQL（它不能单独完成应用升级）：

```bash
psql -X -v ON_ERROR_STOP=1 -d '<target-supabase-database>' <<'SQL'
BEGIN;
DO $$
BEGIN
    EXECUTE format('ALTER DATABASE %I RESET "app.settings.jwt_secret"', current_database());
END
$$;
GRANT USAGE ON SCHEMA extensions TO supabase_functions_admin;
COMMIT;
SQL
```

以上语句只重置当前数据库级别的旧密钥设置，并授予 webhook 所有者 `supabase_functions_admin` 对 `extensions` 模式的 `USAGE`，保留 JWT 过期时间与现有数据。还需从部署清单删除旧参数，更新 Compose 并重建 PostgREST；若曾通过 `ALTER ROLE`、服务器设置或会话 SQL 注入同名密钥，需分别检查和移除这些来源。旧连接可能保留原值，请重新连接，并用普通应用角色在新会话中验证，避免输出密钥：

```sql
SELECT nullif(current_setting('app.settings.jwt_secret', true), '') IS NULL
       AS jwt_secret_removed;
SELECT has_schema_privilege('supabase_functions_admin', 'extensions', 'USAGE')
       AS webhook_extensions_usage;
```

较旧的部署还应检查 `supabase_storage_admin` 是否拥有目标数据库的 `CREATE` 权限，以及是否已应用上游 [2026-07-30 pg_cron 权限迁移](https://github.com/supabase/postgres/blob/develop/migrations/db/migrations/20260730000000_revoke_trigger_on_cron_tables_from_postgres.sql)。具体检查与补齐方法见 [模板升级说明](https://github.com/pgsty/pigsty/tree/main/app/supabase#existing-deployments)。新安装与同版本容器重建验证不能替代现有业务库的升级演练。

</details>


------

## 进阶主题：安全加固

**Pigsty 基础组件**

全新安装请使用 `./configure -c supabase -g`。生成的 `pigsty.yml` 权限为 `0600`，包含数据库角色密码、Silo 和 S3 凭据、[`pg_secret_key`](/docs/pgsql/param/#pg_secret_key) 及 pgBackRest 仓库加密密码。请保留异机备份，已有加密数据仍需使用原来的 Vault 根密钥和备份密码。

多个数据库角色共用 `POSTGRES_PASSWORD`，其中包括超级用户 `supabase_admin`。建议使用独立集群，按实际容器网段收紧 HBA。Vector 需要访问 Docker 套接字，即使只读挂载也具备控制宿主机的能力。仅部署可信的函数代码。

**Supabase 密钥**

`-g` 会生成默认 HS256 模式所需的签名密钥和两枚有效期为五年的 JWT，以及 Studio、Realtime 和 Logflare 凭据。请在到期前安排轮换，切勿将 `SERVICE_ROLE_KEY` 发给浏览器客户端。

- [`JWT_SECRET`](/docs/conf/supabase/)：JWT 签名密钥，长度至少 32 个字符
- [`ANON_KEY`](/docs/conf/supabase/)：匿名用户的 JWT 凭据
- [`SERVICE_ROLE_KEY`](/docs/conf/supabase/)：服务角色的 JWT 凭据
- [`SUPABASE_PUBLISHABLE_KEY`](/docs/conf/supabase/) / [`SUPABASE_SECRET_KEY`](/docs/conf/supabase/)：新版不透明 API Key，未启用时可以留空
- [`JWT_KEYS`](/docs/conf/supabase/) / [`JWT_JWKS`](/docs/conf/supabase/)：非对称 JWT 密钥与 JWKS，未启用时可以留空
- [`ANON_KEY_ASYMMETRIC`](/docs/conf/supabase/) / [`SERVICE_ROLE_KEY_ASYMMETRIC`](/docs/conf/supabase/)：非对称签名 JWT，未启用时可以留空
- [`PG_META_CRYPTO_KEY`](/docs/conf/supabase/)：PostgreSQL Meta 服务的加密密钥，长度至少 32 个字符
- [`SECRET_KEY_BASE`](/docs/conf/supabase/)：Realtime 使用的随机密钥
- [`REALTIME_DB_ENC_KEY`](/docs/conf/supabase/)：Realtime 数据库加密密钥
- [`DASHBOARD_USERNAME`](/docs/conf/supabase/)：Supabase Studio Web 界面的默认用户名，默认为 `supabase`
- [`DASHBOARD_PASSWORD`](/docs/conf/supabase/)：`-g` 为 Studio 生成的登录密码
- [`LOGFLARE_PUBLIC_ACCESS_TOKEN`](/docs/conf/supabase/)：Logflare 公开访问令牌，至少 32 个随机字符
- [`LOGFLARE_PRIVATE_ACCESS_TOKEN`](/docs/conf/supabase/)：Logflare 私有访问令牌，至少 32 个随机字符
- [`LOGFLARE_DB`](/docs/conf/supabase/) / [`LOGFLARE_SCHEMA`](/docs/conf/supabase/)：Logflare / Analytics 使用的内部数据库与模式，默认是 `_supabase` / `_analytics`

若自行配置密钥，请参照 [**Supabase 配置指南**](https://supabase.com/docs/guides/self-hosting/docker#generate-api-keys) 检查各项依赖。

- 使用同一个随机 `JWT_SECRET` 签发 `ANON_KEY` 与 `SERVICE_ROLE_KEY`，三者需配套更新。
- 如果您使用新版不透明 API Key 或非对称 JWT，请同步生成并填写 `SUPABASE_PUBLISHABLE_KEY`、`SUPABASE_SECRET_KEY`、`JWT_KEYS`、`JWT_JWKS` 与对应的非对称 `ANON_KEY` / `SERVICE_ROLE_KEY`。
- 指定一个32个字符以上的随机字符串密钥 `PG_META_CRYPTO_KEY`，用于加密 Studio UI 与 meta 服务的交互
- `SECRET_KEY_BASE` 至少 64 个字符；`REALTIME_DB_ENC_KEY` 必须恰好 16 个字符。
- 为 `S3_PROTOCOL_ACCESS_KEY_ID` 与 `S3_PROTOCOL_ACCESS_KEY_SECRET` 生成独立随机凭据，不要复用对象存储管理员密码。
- 如果您使用的 PostgreSQL 业务用户使用了不同于默认值的密码，请相应修改 [`POSTGRES_PASSWORD`](/docs/conf/supabase/) 的值
- 如果您的对象存储使用了不同于默认值的密码，请相应修改 [`S3_ACCESS_KEY`](/docs/conf/supabase/) 与 [`S3_SECRET_KEY`](/docs/conf/supabase/) 的值
- `FUNCTIONS_VERIFY_JWT` 默认为 `false`。对外开放 Edge Functions 前启用验证，或在每个函数中实施授权，并测试浏览器预检请求和 Webhook。
- `API_EXTERNAL_URL` 需保留 `/auth/v1` 后缀，例如 `https://supa.pigsty.cc/auth/v1`。`SITE_URL` 指向前端，`SUPABASE_PUBLIC_URL` 指向网关根地址。
- 当前模板的 [`PGRST_DB_SCHEMAS`](/docs/conf/supabase/) 默认为 `public,graphql_public`；`storage` 模式由 Storage API 使用，不再通过 PostgREST 默认暴露。

启用非对称认证时，需同时配置 `JWT_KEYS`、`JWT_JWKS` 和上述四个不透明/非对称 API Key 变量，并启用对应的 Compose 覆盖文件；默认不启用时保留 HS256 模式：

```bash
docker compose -f docker-compose.yml -f docker-compose.asymmetric.yml up -d
```

若同时选择 Kong，在 `-f docker-compose.asymmetric.yml` 前加入 `-f docker-compose.kong.yml`。Edge Functions 通过 `SUPABASE_JWKS` 接收 `JWT_JWKS`，为空时回退到 HS256。请同步更新 [**完整的 Functions 目录**](https://github.com/supabase/supabase/tree/d65dacdb74d173f73839c98c09d74ddcc88a6502/docker/volumes/functions) 中的 worker、日志与事件模块和共享导入映射 `deno.jsonc`，保留本地业务函数。

修改 Supabase 凭据后，需要更新配置并重建容器。以下命令及后文未指定 Compose 覆盖文件的启动示例仅适用于默认 **Envoy + HS256**：

```bash
./app.yml -l supabase -t app_config,app_launch   # 使用剧本
cd /opt/supabase; make up            # 手工执行
```

使用 Kong 或非对称 JWT 时，先用 `./app.yml -l supabase -t app_config` 更新配置，再进入 `/opt/supabase`，按前文相同的 `-f` 文件组合执行 `up -d`，保留网关与 JWT 覆盖配置。


------

## 进阶主题：域名接入

默认网关仅绑定回环地址。请将域名解析到 Nginx 所在节点，在 `infra_portal`、`node_etc_hosts` 和应用 URL 中同步替换 `supa.pigsty`，并为客户端配置受信任的证书。

下例假设 Nginx 与网关同机，且由 Nginx 直接终止 TLS。如果前面还有其他代理终止 TLS，请先核对 [**转发头设置**](/docs/infra/admin/portal/)。

单节点使用公网证书时，修改清单后执行以下命令。

```bash
make cert       # 通过 lego 申请免费 HTTPS 证书
./app.yml -l supabase -t app_config,app_launch  # 重载 Supabase 配置
```

修改后的配置应当类似下面的片段：

```yaml
all:
  vars:
    acme_sign: true                # 部署期间使用 lego 签发公网证书
    infra_portal:
      home: { domain: i.pigsty.cc }   # 替换为你的域名！
      supa:
        domain: supa.pigsty.cc        # 替换为你的公网域名（默认自动启用 ACME）！
        endpoint: "127.0.0.1:8000"
        enforce_https: true
        overwrite_forwarded_headers: true
        proxy_read_timeout: 300
        websocket: true

  children:
    supabase:
      vars:
        apps:
          supabase:                                         # supabase 应用定义
            conf:                                           # 覆盖 /opt/supabase/.env
              API_GW_HTTP_PORT: "127.0.0.1:8000"
              KONG_HTTPS_PORT: "127.0.0.1:8844"
              SITE_URL: https://supa.pigsty.cc              # <------- 修改为您的外部域名
              API_EXTERNAL_URL: https://supa.pigsty.cc/auth/v1 # <--- Auth 服务外部 URL，保留 /auth/v1
              SUPABASE_PUBLIC_URL: https://supa.pigsty.cc   # <------- 别忘了在 infra_portal 中配置！
```

完整的域名/HTTPS 配置可以参考 [证书管理](/docs/infra/admin/cert) 教程，您也可以使用 Pigsty 自带的本地静态解析与自签发 HTTPS 证书作为下位替代。





------

## 进阶主题：外部对象存储

您可以使用 S3 或 S3 兼容的服务，来作为 PGSQL 备份与 Supabase 使用的对象存储。这里我们使用一个 阿里云 OSS 对象存储作为例子。

> Pigsty 提供了一个 [`terraform/spec/aliyun-s3.tf`](https://github.com/pgsty/pigsty/blob/main/terraform/spec/aliyun-s3.tf) 模板，
> 可以用于在阿里云上拉起一台服务器，以及一个 OSS 存储桶。

首先，修改 `all.children.supabase.vars.apps.supabase.conf` 中 S3 相关的配置，将其指向阿里云 OSS 存储桶：

```yaml
# if using s3/minio as file storage
GLOBAL_S3_BUCKET: pigsty-supa              # Supabase Storage 实际使用的 bucket
S3_ENDPOINT: https://oss-cn-beijing.aliyuncs.com
S3_ACCESS_KEY: <your_access_key>
S3_SECRET_KEY: <your_secret_key>
S3_FORCE_PATH_STYLE: false                 # 阿里云 OSS 使用 host-style URI
REGION: oss-cn-beijing                     # Supabase Storage 实际使用的 region
STORAGE_TENANT_ID: pigsty                  # Supabase Storage tenant id
S3_PROTOCOL_ACCESS_KEY_ID: <independent_access_key>
S3_PROTOCOL_ACCESS_KEY_SECRET: <independent_secret_key>
```

同样使用以下命令重载 Supabase 配置：

```bash
./app.yml -l supabase -t app_config,app_launch
```

您同样可以使用 S3 作为 PostgreSQL 的备份仓库，在 `all.vars.pgbackrest_repo` 新增一个 `aliyun` 备份仓库的定义：

```yaml
all:
  vars:
    pgbackrest_method: aliyun          # pgBackRest 备份方法：local、minio 或其他自定义仓库；本例使用阿里云 OSS
    pgbackrest_repo:                   # pgbackrest 备份仓库: https://pgbackrest.org/configuration.html#section-repository
      aliyun:                          # 定义一个新的备份仓库 aliyun
        type: s3                       # 阿里云 oss 是 s3-兼容的对象存储
        s3_endpoint: oss-cn-beijing-internal.aliyuncs.com
        s3_region: oss-cn-beijing
        s3_bucket: pigsty-oss
        s3_key: xxxxxxxxxxxxxx
        s3_key_secret: xxxxxxxx
        s3_uri_style: host
        path: /pgbackrest
        bundle: y                         # bundle small files into a single file
        bundle_limit: 20MiB               # Limit for file bundles, 20MiB for object storage
        bundle_size: 128MiB               # Target size for file bundles, 128MiB for object storage
        cipher_type: aes-256-cbc          # enable AES encryption for remote backup repo
        cipher_pass: pgBackRest.MyPass    # 设置一个加密密码，pgBackRest 备份仓库的加密密码
        retention_full_type: time         # retain full backups by time in this S3 repository
        retention_full: 14                # keep full backup for the last 14 days
```

然后在 `all.vars.pgbackrest_method` 中指定 `aliyun`。先核对现有备份，再在明确授权后对目标集群重新渲染 pgBackRest 配置、初始化 stanza，并立即建立新的全量恢复点：

```bash
pig pb info
./pgsql.yml -t pg_backup -l pg-meta
pg-backup full
```

旧仓库中的备份不会自动迁移；新仓库首次全量备份成功前存在恢复窗口缺口。完整步骤与注意事项见 [PostgreSQL 备份仓库](/docs/pgsql/backup/repository/#切换仓库)。



------

## 进阶主题：使用SMTP

公开注册默认关闭。要允许邮箱注册，先配置 SMTP 和允许的回调地址，再将 `DISABLE_SIGNUP` 设为 `false`。保持 `ENABLE_EMAIL_AUTOCONFIRM: false` 并验证确认邮件能正常投递。手机注册需另行配置短信服务。

```yaml
all:
  children:
    supabase:        # supa group
      vars:          # supa group vars
        apps:        # supa group app list
          supabase:  # the supabase app
            conf:    # the supabase app conf entries
              SMTP_HOST: smtpdm.aliyun.com
              SMTP_PORT: 80
              SMTP_USER: no_reply@mail.your.domain.com
              SMTP_PASS: your_email_user_password
              SMTP_SENDER_NAME: MySupabase
              SMTP_ADMIN_EMAIL: adminxxx@mail.your.domain.com
              ENABLE_ANONYMOUS_USERS: false
```

不要忘了使用 `./app.yml -l supabase -t app_config,app_launch` 重载配置。


------

## 进阶主题：真·高可用

经过这些配置，您拥有了一个带公网域名，HTTPS 证书，SMTP，PITR 备份，监控，IaC，以及 {{< param pgext_count >}} 个扩展的企业级 Supabase （基础单机版）。
高可用的配置请参考 Pigsty 其他部份的文档，如果您懒得阅读学习，我们提供手把手扶上马的 Supabase 自建专家咨询服务 —— ¥2000 元免去折腾与下载的烦恼。

单节点的 RTO / RPO 依赖外部对象存储服务提供兜底，如果您的这个节点挂了，外部 S3 存储中保留了备份，您可以在新的节点上重新部署 Supabase，然后从备份中恢复。
这种拓扑可以提供小时级恢复的 [兜底路径](/docs/pgsql/backup)，但 RPO 取决于备份与 WAL 归档的实际状态，必须通过恢复演练验证，不能用“MB 级”作为固定承诺。

若目标是 RTO < 30s 且已确认事务在切换时不丢失，需要使用多节点，并显式选择 `fast` RTO 预设与 `crit.yml` 严格同步策略后进行故障演练；默认 `norm` 预设的目标是 RTO < 45s，异步复制不承诺 RPO=0。这涉及到：

- [ETCD](/docs/etcd/)： DCS 需要使用三个节点或以上，才能容忍一个节点的故障。
- [PGSQL](/docs/pgsql/)： PGSQL 同步提交不丢数据模式，建议使用至少三个节点。
- [INFRA](/docs/infra/)：监控基础设施故障影响稍小，建议生产环境使用双副本
- Supabase 容器需单独部署多副本并验证可用性。Realtime 默认每次启动生成独立的 Erlang cookie，多实例组网时需设置共享的 `RELEASE_COOKIE`，并配置节点发现与网络。

在这种情况下，您还需要修改 PostgreSQL 与 Silo 的接入点，使用 DNS / L2 VIP / HAProxy 等 [高可用接入点](/docs/pgsql/service#接入服务)
关于这些部分，您只需参考 Pigsty 中各个模块的文档进行配置部署即可。
建议您参考 [`conf/ha/trio.yml`](https://github.com/pgsty/pigsty/blob/main/conf/ha/trio.yml) 与 [`conf/ha/safe.yml`](https://github.com/pgsty/pigsty/blob/main/conf/ha/safe.yml) 中的配置，将集群规模升级到三节点或以上。
