---
title: Dify：AI 工作流平台
weight: 565
date: 2024-06-23
description: 如何使用 Pigsty 自建 AI Workflow LLMOps 平台 —— Dify，并使用外部 PostgreSQL，PGVector，Redis 作为存储？
module: [SOFTWARE]
categories: [参考]
---

[**Dify**](https://dify.ai/zh) 是一个生成式 AI 应用创新引擎和开源 LLM 应用开发平台。它提供从 Agent 构建到 AI 工作流编排、RAG 检索和模型管理的能力，帮助用户轻松构建和运营生成式 AI 原生应用程序。

Pigsty 提供对自托管 Dify 的支持，允许您使用单个命令部署 Dify，同时将关键状态存储在外部管理的 PostgreSQL 中。您可以在同一个 PostgreSQL 实例中使用 pgvector 作为向量数据库，进一步简化部署。

- [快速开始](#快速开始)
- [为什么要自托管](#为什么要自托管)
- [安装](#安装)
- [配置](#配置)
- [检查清单](#检查清单)
- [域名和 SSL](#域名和-ssl)
- [升级](#升级)
- [文件备份](#文件备份)

> Pigsty v4.7.0 模板使用 Dify `1.20.0`、plugin daemon `0.6.15-local` 和代码执行沙箱 `0.2.15`。2026-11-30 在 amd64 与 PostgreSQL 18.7 上验证了 API 与 Socket.IO 握手。

------

## 快速开始

在使用 [**兼容的 Linux 系统**](/docs/deploy/prepare/) 的全新 x86_64 或 ARM64 主机上 [**安装 Pigsty**](/docs/deploy/install/)，然后运行以下命令。

```bash
cd ~/pigsty
./bootstrap                # 安装 Pigsty 依赖
./configure -c app/dify    # 使用 Dify 配置模板
vi pigsty.yml              # 编辑密码、域名、密钥等

./deploy.yml               # 安装 Pigsty
./docker.yml               # 安装 Docker 和 Compose
./app.yml                  # 安装 Dify
```

Dify 默认监听端口 `5001`。您可以通过浏览器访问 `http://<ip>:5001` 并设置您的初始用户凭据来登录。

Dify 启动后，您可以安装各种扩展、配置系统模型并开始使用它！

------

## 为什么要自托管

自托管 Dify 有很多原因，但主要动机是数据安全。Dify 提供的 DockerCompose 模板使用基本的默认数据库镜像，缺乏企业级功能，如高可用性、灾难恢复、监控、IaC 和 PITR 能力。

Pigsty 为 Dify 提供声明式部署，并可使用镜像解决中国地区的镜像访问问题。模板将 PostgreSQL 与 pgvector 交给 Pigsty 管理，
部署 Compose Redis、VictoriaMetrics/Grafana 监控与 Nginx 反向代理；满足公网 DNS、端口和 ACME 配置后，还可申请 Let's Encrypt 证书。
文件默认保存到 `DIFY_DATA`（`/data/dify`），也可按需接入 Silo/S3 对象存储。

当前模板把 PostgreSQL/pgvector 放在 Pigsty 管理的外部数据库中，并把 API 文件、插件数据与 Compose 内置 Redis 的数据定向到 `DIFY_DATA`（默认 `/data/dify`）。但 Sandbox 依赖与 Certbot 数据仍位于 `/opt/dify/volumes/`，Agent 本地沙箱的 `/home/dify` 与 `/workspace` 还使用独立命名卷，因此备份时不能只保留数据库和宿主机目录。

------

## 安装

让我们从单节点 Dify 部署开始。我们稍后将介绍生产高可用部署方法。

首先，使用 Pigsty 的 [标准安装过程](/docs/setup/install) 安装 Dify 所需的 PostgreSQL 实例：

```bash
cd ~/pigsty
./bootstrap               # 准备 Pigsty 依赖
./configure -c app/dify   # 使用 Dify 应用程序模板
vi pigsty.yml             # 编辑配置文件，修改域名和密码
./deploy.yml              # 安装 Pigsty 和各种数据库
```

当您使用 `./configure -c app/dify` 命令时，Pigsty 会根据 [`conf/app/dify.yml`](https://github.com/pgsty/pigsty/blob/main/conf/app/dify.yml) 模板和您当前的环境自动生成配置文件。
您应该根据实际需要在生成的 `pigsty.yml` 配置文件中修改密码、域名和其他相关参数，然后使用 `./deploy.yml` 执行标准安装过程。

接下来，运行 [`docker.yml`](https://github.com/pgsty/pigsty/blob/main/docker.yml) 安装 Docker 和 Docker Compose，然后使用 [`app.yml`](https://github.com/pgsty/pigsty/blob/main/app.yml) 完成 Dify 部署：

```bash
./docker.yml -l dify      # 在 Dify 节点安装 Docker 和 Docker Compose
./app.yml -l dify         # 使用 Docker 部署 Dify 应用组件
```

您可以在本地网络上通过 `http://<your_ip_address>:5001` 访问 Dify Web 管理界面。

首次登录时会提示设置默认用户名、邮箱和密码。

您也可以使用本地解析的占位符域名 `dify.pigsty`，或按照下面的配置使用带有 HTTPS 证书的真实域名。

------

## 配置

当您使用 `./configure -c app/dify` 命令进行配置时，Pigsty 会根据 [`conf/app/dify.yml`](https://github.com/pgsty/pigsty/blob/main/conf/app/dify.yml) 模板和当前环境生成配置文件。完整模板内容如下：

{{< include file="/docs/conf/yaml/app/dify.yml" code=true lang="yaml" >}}

插件调试端口默认只发布到 `127.0.0.1:5003`。需要远程调试时，在 `apps.dify.conf` 中将 `PLUGIN_DEBUGGING_BIND_IP` 设为可信接口的地址。`EXPOSE_PLUGIN_DEBUGGING_PORT` 只填端口号，客户端使用的主机名由 `EXPOSE_PLUGIN_DEBUGGING_HOST` 指定。

------

## 检查清单

以下是您需要关注的配置项检查清单：

- 硬件/软件：[准备所需的机器资源](/docs/deploy/prepare)：Linux `x86_64/arm64` 服务器，[主流 Linux 操作系统](/docs/deploy/prepare) 的全新安装
- 网络/权限：[SSH](/docs/deploy/admin#ssh) 免密登录访问权限，用户具有 [免密 sudo 权限](/docs/deploy/admin#sudo)
- 确保机器在内网中有静态 IPv4 网络地址且可访问互联网
- 如果通过公网访问，确保您有可用的域名指向当前节点的 **公网 IP 地址**
- 确保使用 `app/dify` 配置模板并根据需要修改参数
  - `configure -c app/dify`，并输入节点的内网主 IP 地址，或通过 `-i <primary_ip>` 命令行参数指定
- 在生产环境中，您是否已经修改全部示例密码、应用密钥与数据库凭据？【必需】
  - [`grafana_admin_password`](/docs/infra/param/#grafana_admin_password)：`pigsty`，Grafana 管理员密码
  - [`pg_admin_password`](/docs/pgsql/param/#pg_admin_password)：`DBUser.DBA`，PG 超级用户密码
  - [`pg_monitor_password`](/docs/pgsql/param/#pg_monitor_password)：`DBUser.Monitor`，PG 监控用户密码
  - [`pg_replication_password`](/docs/pgsql/param/#pg_replication_password)：`DBUser.Replicator`，PG 复制用户密码
  - [`patroni_password`](/docs/pgsql/param/#patroni_password)：`Patroni.API`，Patroni HA 组件密码
  - [`haproxy_admin_password`](/docs/node/param/#haproxy_admin_password)：`pigsty`，负载均衡器管理密码
- 您是否修改了 PostgreSQL 集群业务用户密码和使用这些密码的应用程序配置？
  - 默认用户名 `dify` 和密码 `difyai123456` 是 Pigsty 为 Dify 生成的，请根据实际情况修改
  - 在 Dify 的配置块中，请相应修改 `DB_USERNAME`、`DB_PASSWORD`、`PGVECTOR_USER`、`PGVECTOR_PASSWORD` 等参数
- 您是否修改了 Dify 的默认加密密钥？
  - 您可以使用 `openssl rand -base64 42` 随机生成密码字符串并填入 `SECRET_KEY` 参数
  - 同时替换 `DIFY_AGENT_API_TOKEN`、`DIFY_AGENT_SERVER_SECRET_KEY`、`DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` 三个 Agent 示例密钥；分别生成独立随机值，服务器密钥使用 `secrets.token_urlsafe(32)` 生成的格式
  - 自 Dify 1.18 起，`DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` 为空时本地 Agent 沙箱会拒绝启动；请使用 `openssl rand -hex 32` 生成，并在升级时保持不变
- 您是否修改了 Dify 使用的域名？
  - 将占位符域名 `dify.pigsty` 替换为您的实际域名，例如 `dify.pigsty.cc`
  - 您可以使用 `sed -ie 's/dify.pigsty/dify.pigsty.cc/g' pigsty.yml` 修改 Dify 的域名

------

## 域名和 SSL

如果您想使用带有 HTTPS 证书的真实域名，需要在 `pigsty.yml` 配置文件中修改：

- [`infra_portal`](/docs/infra/param/#infra_portal) 参数的 `dify` 域名
- 配置 Dify 的 `NGINX_SERVER_NAME` 参数来指定您的实际域名

```yaml
all:
  children:                            # 集群定义
    dify:                              # Dify 组
      vars:                            # Dify 组变量
        apps:                          # 应用程序配置
          dify:                        # Dify 应用程序定义
            conf:                      # Dify 应用程序配置
              NGINX_SERVER_NAME: dify.pigsty

  vars:                                # 全局参数
    #acme_sign: true                # 使用 lego 申请免费 HTTPS 证书
    infra_portal:                      # 配置 Nginx 服务器
      dify:                            # Dify 服务器定义
        domain: dify.pigsty            # 请在此处替换为您自己的公网域名！
        endpoint: "10.10.10.10:5001"   # 请在此处指定 Dify 的 IP 和端口（默认自动配置）
        websocket: true                # Dify 需要启用 websocket
```

公网域名默认启用 ACME，使用以下命令申请 Nginx 证书：

```bash
# 单节点可用 make cert；多节点请指定承接 HTTP-01 验证的清单地址。
./infra.yml -i pigsty.yml -l 10.10.10.10 \
  -t nginx_config,nginx_reload,nginx_acme -e acme_sign=true
```

执行 `app.yml` 剧本重新部署 Dify 服务以使 `NGINX_SERVER_NAME` 配置生效。

```bash
./app.yml -l dify -t app_config,app_launch
```

------

## 升级

当前保留 `1.20.0`。在 PostgreSQL 18.7 上测试 `1.21.0` 时，数据库迁移和 API 启动均成功，但人工输入超时任务每分钟都会因 `form_id`（`varchar`）与 `id`（`uuid`）类型不匹配而失败。升级前请在测试环境验证该定时任务。已完成迁移的实例回退时需恢复匹配的备份。

升级前确认 PostgreSQL 备份有效，并备份下文列出的文件与命名卷。`MIGRATION_ENABLED=true` 时，API 容器启动会自动执行数据库迁移。更新配置、拉取新镜像并重建 API 容器，确认其运行新版本后，也可显式运行：

```bash
docker compose exec api flask db upgrade
```

**从 1.19.0 升级到 1.20.0**

使用配套 Compose 同步更新 API、worker、Beat、web、Agent backend 和 Agent 本地沙箱（均至 `1.20.0`）、代码执行沙箱（`0.2.15`）与 plugin daemon（`0.6.15-local`）。模板补充了 web 的 URL 设置、移除已退役的 `EXPERIMENTAL_ENABLE_VINEXT`，并默认关闭 DeepEval 遥测。升级前核对近期 PostgreSQL 备份，并备份 `/data/dify`、`/opt/dify/.env`、`/opt/dify/volumes` 及两个 Agent 沙箱命名卷；可通过 `./app.yml -l dify -t app_install,app_config` 暂存新文件（按需在 `/opt/dify` 预拉取镜像），执行 `docker compose stop -t -1` 停栈后再运行 `./app.yml -l dify` 完成部署。跨越 1.18/1.19 的安装还需完成下节的迁移。请查阅 [**Dify 1.20.0 发布说明**](https://github.com/langgenius/dify/releases/tag/1.20.0)。

**从 1.17.x 升级到 1.19.0（及 1.20.0）。** Dify 1.19.0（及当前 1.20.0 模板）包含 1.18.0 的全部变更，请完整阅读 [**1.18.0**](https://github.com/langgenius/dify/releases/tag/1.18.0)、[**1.19.0**](https://github.com/langgenius/dify/releases/tag/1.19.0) 与 [**1.20.0**](https://github.com/langgenius/dify/releases/tag/1.20.0) 发布说明中的升级指南。对本模板而言：

- API、worker、Beat、web、Agent backend 与本地沙箱必须同步运行一致的版本（当前模板为 `1.20.0` 与 plugin daemon `0.6.15-local`；`1.19.0` 对应 `0.6.14-local`）。Agent backend 使用新的运行协议，旧版 Agent 运行时无法读取 1.18 及以后保存的会话快照。请在维护窗口内操作：先在 `/opt/dify` 中执行 `docker compose stop -t -1` 停止旧服务，再重新运行 `./app.yml -l dify`。`app.yml` 会用模板重写 `/opt/dify/.env`，因此覆盖项应保存在 `apps.dify.conf` 中。
- plugin daemon 0.6.12 起以非 root 的 `dify` 用户（uid 1001）运行。模板中的 `init_permissions` 服务现在会在 `plugin_daemon` 启动前，把 `/data/dify/plugin_daemon` 一次性改为 `1001:1001`（并在该目录写入 `.init_permissions` 标记文件），否则安装插件会报 `permission denied`。插件目录较大时，升级后的首次启动可能较慢。
- 本地沙箱现以 `--require-auth-token` 启动。Compose 会把 `.env` 中同一个 `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` 传给 `agent_backend` 与 `local_sandbox`，该值不能为空；已有部署请保持原值不变。
- 模板不设置 `PASSWORD_PEPPER`。已有部署请保持不设置：设置、修改或移除它都会使已存储的全部密码哈希失效。
- 内置 Nginx 现在用 `$remote_addr` 覆盖 `X-Forwarded-For`，`api` 与 `api_websocket` 默认启用 `RESPECT_XFORWARD_HEADERS_ENABLED=true`。位于 Pigsty 门户 Nginx 之后时，所有访客在限流中共享代理地址；如需区分真实客户端，请添加只信任该代理的 `nginx/conf.d/real-ip.conf`（`set_real_ip_from`）。切勿信任 `0.0.0.0/0`；如需关闭，可设置 `RESPECT_XFORWARD_HEADERS_ENABLED: false`。
- 新的追踪任务使用 `ops_trace_v2` 队列（`OPS_TRACE_QUEUE` 的应用默认值）。API、worker 与 Beat 读取同一个 `.env`，因此取值一致。自定义的 `CELERY_QUEUES` 或 `CELERY_WORKER_QUEUES` 必须包含 `ops_trace_v2`、`human_input_delivery` 与 `human_input_contact_sync`。
- 数据库迁移会从 1.17.1 升级到 `b9d3f7a5c102`（1.18.0），再到 `53c10126d551`（1.19.0）。其中若干 PostgreSQL 索引以 `CONCURRENTLY` 方式创建，会扫描 `workflow_runs`、`message_files` 等大表。若索引构建中断，请先确认没有仍在进行的构建，再用 `DROP INDEX CONCURRENTLY` 只删除那个无效索引，然后重新执行 `flask db upgrade`；切勿删除健康索引。`53c10126d551` 会删除重复的追踪配置，回滚迁移不会恢复这些行。
- 应用导出现在使用 `.ifpkg` 包格式 v2，旧版 Dify 可能无法导入；v1 包导入与显式 YAML 导出仍然可用。
- 模板未包含 Beta 版 KnowledgeFS（Agent 知识库）集成。它需要独立服务与独立数据库，且镜像仅支持 amd64；如需试用，请参考上游 [KnowledgeFS 指南](https://github.com/langgenius/dify/blob/1.19.0/docker/README.md#enable-the-knowledgefs-integration)，通过 Compose override 添加。
- 上游 Compose 已将配置拆分为 `envs/**/*.defaults`，并要求 Compose 2.35.0 及以上版本。Pigsty 保持由 `apps.dify.conf` 生成的单一 `.env`，不使用 `envs/` 目录。

Dify 1.17.1 已将 1.15 之前的旧模型类型迁移纳入上述流程，不再单独运行 `flask data-migrate legacy-model-types`。从 1.15 之前升级且尚未完成插件自动升级回填的部署，仍需执行一次：

```bash
docker compose exec api flask backfill-plugin-auto-upgrade
```

从 1.16 升级时，将部署覆盖项中的 `EDITION` 改为 `DEPLOYMENT_EDITION`，`DIFY_AGENT_SHELLCTL_AUTH_TOKEN` 改为 `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN`，`DIFY_AGENT_SHELLCTL_ENTRYPOINT` 改为 `DIFY_AGENT_LOCAL_SANDBOX_ENDPOINT`，`AGENT_BACKEND_RUN_TIMEOUT_SECONDS` 改为 `DIFY_AGENT_RUN_TIMEOUT_SECONDS`。内置自托管沙箱使用 `DIFY_AGENT_RUNTIME_BACKEND=local`。

1.17.1 修复了文档提取、Human Input、协作和 Agent 问题；此前错误提取的 CSV、Notion、XLS 文档需要重新导入，升级镜像不会修复已索引的文本。参见 [1.17.1 发布说明](https://github.com/langgenius/dify/releases/tag/1.17.1)。

Agent 功能仍为 Beta，只应向可信用户开放。`SSRF_PROXY_ALLOW_PRIVATE_IPS` 与 `SSRF_PROXY_ALLOW_PRIVATE_DOMAINS` 同时用于工作流和 Agent 代理，默认留空以拒绝私网访问。显式放行 `api`、`agent_backend` 或覆盖其地址的网段，会放行这些服务的其他普通路径；应使用精确目标。Agent 的 shellctl 控制网络仍允许本地沙箱直接访问 `agent_backend`。

------

## 文件备份

您可以使用 `restic` 备份 Dify 的文件状态。当前模板至少需要保留 `/data/dify`、`/opt/dify/.env` 与 `/opt/dify/volumes/`；其中后者包含 Sandbox 依赖和可能存在的 Certbot 数据，Compose Redis 数据位于 `/data/dify/redis/data`。PostgreSQL 中的 Dify 数据仍应使用 Pigsty/pgBackRest 单独备份。还需单独备份 `dify_agent_local_sandbox_home` 与 `dify_agent_local_sandbox_workspace` 命名卷（实际名称带 Compose 项目前缀）；下面的 Restic 命令不包含这两个卷。

```bash
export RESTIC_REPOSITORY=/data/backups/dify   # 指定 dify 备份目录
export RESTIC_PASSWORD=some-strong-password   # 指定备份加密密码
mkdir -p ${RESTIC_REPOSITORY}                 # 创建 dify 备份目录
restic init
```

创建 Restic 备份仓库后，您可以使用以下命令备份 Dify：

```bash
export RESTIC_REPOSITORY=/data/backups/dify   # 指定 dify 备份目录
export RESTIC_PASSWORD=some-strong-password   # 指定备份加密密码

restic backup /data/dify /opt/dify/.env /opt/dify/volumes
restic snapshots                              # 查看备份快照列表
restic restore 0b11f778 --target /tmp/dify-restore  # 先恢复到临时目录，核对后再回填
restic check                                  # 定期检查仓库完整性
```

另一种方案是把 `/data/dify` 放在由 [`JUICE`](/docs/juice/) 模块管理的共享文件系统上。文件数据可以位于 Silo/S3，也可以位于 PostgreSQL 的 `jfs_blob` 表；后者并不是“大对象”存储。

若使用 PostgreSQL 同时保存 JuiceFS 元数据和文件数据，请先在 `pg_databases` 中声明并创建专用数据库和最小权限用户，再在 Dify 节点上声明实例。以下示例中的密码只是占位符，不能直接用于生产环境：

```yaml
pg_databases:
  - { name: dify_fs, owner: dify, comment: JuiceFS metadata and data for Dify }

juice_instances:
  dify:
    path: /data/dify
    meta: postgres://dify:<password>@10.10.10.10:5432/dify_fs
    data: --storage postgres --bucket 10.10.10.10:5432/dify_fs --access-key dify --secret-key <password>
    owner: 1001
    group: 1001
    port: 9567
```

先分别对数据库创建与 JUICE 部署做检查，确认精确目标后再执行实际 playbook：

```bash
./pgsql-db.yml -l pg-meta -e dbname=dify_fs
./juice.yml -l dify -e fsname=dify
```

数据库创建、文件系统首次格式化和挂载都会改变目标环境，实际执行前必须确认备份、数据库名和主机组。部署后再启动 Dify，参见 [JUICE 配置](/docs/juice/config/) 与 [PITR 一致性边界](/docs/juice/admin/#pitr-恢复)。直接挂载到已有非空的 `/data/dify` 之前，还必须先停止 Dify 并规划现有文件迁移。

------

## 参考

[Dify 自托管常见问题](https://docs.dify.ai/learn-more/faq/install-faq)
