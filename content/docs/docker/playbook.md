---
title: 预置剧本
weight: 4230
description: 如何使用预置的 ansible 剧本来管理 Docker，常用管理命令速查。
icon: fa-solid fa-scroll
module: [DOCKER]
categories: [任务]
---

Docker 模块提供了一个默认的剧本 [`docker.yml`](#dockeryml)，用于安装 Docker Daemon 与 Docker Compose。

------

## `docker.yml`

剧本原始文件：[`docker.yml`](https://github.com/pgsty/pigsty/blob/main/docker.yml) 中

执行本剧本，将会在带有 `docker_enabled: true` 标记的目标节点上安装 `docker-ce` 与 `docker-compose-plugin`，启用 `dockerd` 服务

以下是 `docker.yml` 剧本中可用的任务子集（Play 级角色标签：`id` 执行 `node_id` 获取节点身份，`docker` 执行整个 Docker 角色）：

- `id`：通过 `node_id` 角色推导节点身份（总是执行）
- `docker`：执行完整 Docker 角色（要求 `docker_enabled: true`）
  - `docker_install`：在节点上安装 `docker-ce` 与 `docker-compose-plugin` 软件包
  - `docker_admin`：将指定的管理员用户加入 `docker` 用户组
  - `docker_dir`：创建 Docker 数据目录（`docker_data`）
  - `docker_config`：校验 [`docker_firewall_backend`](/docs/docker/param#docker_firewall_backend)，在使用 `nftables` 时将 `net.ipv4.ip_forward=1` 持久化写入 `/etc/sysctl.d/99-z-pigsty-docker.conf`，并渲染 `/etc/docker/daemon.json`
  - `docker_launch`：启动并启用 Docker 守护进程服务；使用 `nftables` 时若发现旧版 Docker 遗留的未修改 `iptables`/`ip6tables` `FORWARD DROP` 策略，将其重置为 `ACCEPT`
  - `docker_register`：将 Docker 守护进程注册为 VictoriaMetrics 监控目标（别名标签：`register` / `add_metrics`）
  - `docker_image`：按 [`docker_image`](/docs/docker/param#docker_image) 执行 `docker pull` 拉取镜像，并从 [`docker_image_cache`](/docs/docker/param#docker_image_cache)（默认 `/tmp/docker/*.tgz`）加载离线镜像压缩包（如果存在）

Docker 模块没有提供专门的卸载剧本，如果您需要卸载 Docker，可以手工停止 docker 后卸载：

```bash
systemctl stop docker                        # 停止 Docker 守护进程服务
yum remove docker-ce docker-compose-plugin   # 在 EL 系统上卸载 Docker 
apt remove docker-ce docker-compose-plugin   # 在 Debian 系统上卸载 Docker
```

将 `docker_enabled` 改为 `false` 只会让 `docker.yml` 跳过整个 Docker 角色，不会停止或卸载已部署的 Docker，也不会删除 `/data/docker`。
上面的手工命令同样不会删除数据目录；Docker 的 VictoriaMetrics 文件发现目标可由 `node-rm.yml` 的 `node_deregister` 任务一并注销。
