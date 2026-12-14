---
title: 应用
weight: 550
description: 基于 Pigsty 的应用模板与数据应用说明：使用 Docker Compose 拉起无状态应用，并将状态托管到外部 PostgreSQL / S3 兼容存储。
icon: fa-solid fa-chart-line
module: [APP]
categories: [参考]
---

Pigsty 的“应用”分为两类：

- **软件模板（Software Templates）**：`~/pigsty/app/<name>` 下的应用部署资源，主要使用 Docker Compose；[Hermes](/docs/app/hermes/) 提供独立的源码安装指南。
- **数据应用（Applets）**：基于 PostgreSQL + Grafana 的分析样例，偏教学/演示属性。

请使用同一版本配套的 `app.yml`、`app/<name>/` 与 `conf/`，避免混用不同发布版本的模板与初始化脚本。

## 应用模型

以全新安装 [Keycloak](/docs/app/keycloak/) 为例。在管理节点准备 Pigsty 目录，先编辑并校验清单，再按依赖顺序执行。

```bash
cd ~/pigsty
./bootstrap
./configure -c app/keycloak -g
vi pigsty.yml
bin/validate pigsty.yml
./deploy.yml -i pigsty.yml -l 'localhost,all'
./docker.yml -i pigsty.yml -l keycloak
./app.yml -i pigsty.yml -l keycloak
```

更换应用时，同时修改模板名称和目标组。`app.yml` 对每台目标主机检查 `app` 和 `docker_enabled`，请在清单中设置 `docker_enabled: true`。例如 `app/electric` 使用 `infra` 分组，`fork/mongo` 在 `pg-meta` 组部署 FerretDB。已有数据库只需按实际缺少的组件补装。

`app.yml` 将 `app/<name>` 复制到 `/opt/<name>`（可用 `apps.<name>.dest` 修改），按 `apps.<name>.file` 准备目录，最后运行 `make`。`apps.<name>.args` 可指定其他 Make 目标。启动时透传 `proxy_env`，`--check` 跳过启动。

### 更新应用配置

- **安装或升级文件**。如果内置模板带有 `.env` 且 `apps.<name>.conf` 非空，`app_install` 会将模板默认值与清单覆盖项合并，一次写入权限为 `0600` 的 `.env`。即使只运行 `-t app_install`，也会覆盖本地手工修改。自定义 `src` 或没有 `.env` 的模板仍递归复制，由 `app_config` 单独写入覆盖项。
- **仅修改配置**。在已安装的应用上运行 `-t app_config`，只更新清单列出的键，保留其他行。若使用默认启动方式，执行 `./app.yml -l supabase -t app_config,app_launch` 可同时重建受影响的容器。

`apps.<name>.conf` 中的值会被确定性地按 **字面量** 写入 `.env`：`null` 输出为空值，布尔值输出为小写 `true` / `false`，`$` 会自动转义为 `$$`，任何包含 `$`、空白符、引号、`#`、`\` 或非 ASCII 字符的字符串都会用 JSON 双引号包裹。因此，写在 `apps.<name>.conf` 中的密码、哈希串或 `${OTHER_VARIABLE}` **不会** 发生 Docker Compose 二次变量展开；需要动态拼装的连接串可先通过 Ansible/Jinja 求值（密码中的特殊字符仍需按 URL 规则编码），只有手工直接编辑 `.env` 未转义行时才会保留 Compose 插值。

### 启动、检查与停止

Pigsty 随附 27 份 Compose 模板。进入安装目录（例如 `/opt/keycloak`）后，先用 `docker compose config -q` 校验本地设置，再用 `docker compose config --images` 核对镜像。需要固定镜像时，使用模板支持的完整引用，例如在 `apps.pgweb.conf.PGWEB_IMAGE` 中指定仓库与标签或摘要。

| 命令 | 行为 |
|:---|:---|
| `make up` | 应用配置并等待服务就绪。支持 `WAIT_TIMEOUT` 的模板可用 `make up WAIT_TIMEOUT=900` 延长等待时间。 |
| `make health` | 检查主要服务。再用 `docker compose ps -a` 核对后台进程和一次性任务，并通过门户测试业务请求。 |
| `make stop` / `make start` | 停止时保留容器。配置改变后用 `make up` 重新应用。 |
| `make down` | 停止并移除容器。请单独确认宿主机目录和数据卷的备份。 |

大多数模板使用 `docker compose up --wait`。Discourse 由自己的管理脚本负责构建和等待，PG Exporter 从宿主机探测 HTTP 端点。没有健康检查的服务只能确认进程在运行。Kong 的空库初始化和 Odoo 的首次建库需要按各自的指南执行。

### 多个应用共用宿主机

容器端口和宿主机发布端口可能不同。下表列出容易冲突的宿主机默认值。升级时显式设置的旧值仍会生效，请同时核对防火墙、客户端与 Nginx 上游地址。

| 服务 | 宿主机端口 | 配置项 |
|:---|:---|:---|
| [JumpServer](/docs/app/jumpserver/) KoKo | `5005` | `KOKO_WEB_PROXY_PORT` |
| [Hindsight](/docs/app/hindsight/) API | `8892` | `HINDSIGHT_API_PUBLISH_PORT` |
| 独立 [Kong](/docs/app/kong/) HTTP / HTTPS | `8800` / `8843` | `KONG_PORT` / `KONG_PORT_SSL` |
| [Supabase](/docs/app/supabase/) 可选 Kong HTTPS | `127.0.0.1:8844` | `KONG_HTTPS_PORT` |

## 维护中的配置模板

Pigsty 提供以下应用配置模板（`conf/app/*.yml`、`conf/supabase.yml` 与 `conf/app/supa.yml` 软链接）：

- `app/dify`
- `app/odoo`
- `app/teable`
- `app/mattermost`
- `app/electric`
- `app/maybe`
- `app/immich`
- [`app/keycloak`](/docs/app/keycloak/)
- `app/jumpserver`
- `app/registry`
- `app/insforge`
- `app/hindsight`
- `app/discourse`
- `supabase`

这些模板使用 `./configure -c ...`、`./app.yml` 工作流；部署前按应用说明检查数据库、目录与镜像版本。

## 轻量 Compose 应用

对于 `bytebase`、`gitea`、`jupyter`、`kong`、`metabase`、`nocodb`、`pgadmin`、`pgweb`、`postgrest`、[`pg_exporter`](/docs/app/pg-exporter/)、`wiki` 等应用，也可直接使用对应目录下的 Compose 模板。多节点高可用对象存储部署见 [**MINIO 模块**](/docs/minio/)；单节点容器化对象存储可使用 [`app/silo`](/docs/app/silo/) 模板。
[FerretDB](/docs/app/ferretdb/) 是 [PostgreSQL Mongo 模式](/docs/conf/mongo/) 的 Docker APP 协议层，通过 `mongo`（`fork/mongo`）配置模板配合 `docker.yml` 与 `app.yml` 部署。

```bash
cd ~/pigsty/app/<name>
make up
```

如果你希望统一纳入 Pigsty IaC，可用 `app.yml` 指定应用目录：

```bash
cd ~/pigsty
./app.yml -i pigsty.yml -l <host> -e app=<name>
```

具体应用的数据库、目录与初始化要求见对应文档。Hermes 使用 Python 虚拟环境安装，没有 Compose / `app.yml` 部署入口。

## 关于历史 Applet

`pglog`、`covid`、`db-engine`、`sf-survey`、`cloud`、`isd` 等数据应用保留为参考示例，适合学习数据建模与可视化思路。

它们不再是主线“应用交付”方式；请优先使用上面的软件模板工作流。
