---
title: 模块：VIBE
weight: 4800
description: 使用 Pigsty 部署 AI 编程沙箱：Code-Server、JupyterLab、Node.js、Claude Code 与 Codex CLI。
icon: fas fa-laptop-code
module: [VIBE]
categories: [参考]
---

VIBE 模块提供一套 **浏览器化开发环境**，包含 Code-Server、JupyterLab、Node.js、Claude Code 与 Codex CLI，
并可与 [`JUICE`](/docs/juice) 共享存储和 [`PGSQL`](/docs/pgsql) 数据库能力配合使用。

VIBE 依赖 [`NODE`](/docs/node) 与 [`INFRA`](/docs/infra)：

- `NODE` 负责基础节点配置与软件仓库（`jupyter_install` 会自动安装 `uv`）
- `INFRA` 提供 Nginx 反向代理、Grafana 等可视化入口

--------

## 组件一览

| 组件          | 说明           | 本地端口 | 访问路径          |
|:------------|:-------------|:----:|:--------------|
| Code-Server | VS Code 浏览器版 | 8443 | `/code/`      |
| JupyterLab  | 交互式 Notebook | 8888 | `/jupyter/`   |
| Node.js     | 运行时与 npm     |  -   | CLI           |
| Claude Code | CLI + 可观测性配置 |  -   | CLI / Grafana |
| Codex CLI   | CLI 安装，不托管配置 |  -   | CLI           |
{.full-width}

说明：

- Code-Server 仅监听 `127.0.0.1:8443`，通过 Nginx 暴露
- JupyterLab 监听 `0.0.0.0:8888`，默认基路径为 `/jupyter/`；当前模板允许任意 Origin 并禁用 XSRF 校验，请仅在可信开发网络中使用
- 模块默认 `jupyter_enabled: false`，而 `conf/vibe.yml` 模板会显式开启 Jupyter

> [!WARNING] 开发沙箱，非生产安全基线
> VIBE 的 Jupyter 模板以访问 Token 作为默认认证屏障，`conf/vibe.yml` 模板默认未在 `infra_portal.home` 上启用额外的 Basic Auth。部署前请务必设置高熵随机 Token、限制 `8888` 端口与入口来源，并通过受信任的 TLS 反向代理访问，切勿将默认模板直接暴露到公网。

--------

## 快速开始

```bash
./configure -c vibe
./deploy.yml        # 部署清单中已定义的 NODE、INFRA、ETCD、VAULT、MINIO 与 PGSQL
./juice.yml         # 可选，部署共享存储
./vibe.yml          # 部署 VIBE
```

默认访问入口（通过 `infra_portal.home`）：

- Code-Server：`https://<domain>/code/`
- JupyterLab：`https://<domain>/jupyter/`
- Claude Dashboard：`https://<domain>/ui/d/claude-code`

--------

## 模块特点

- **统一工作区**：`vibe_data` 作为 Code-Server 与 Jupyter 的根目录
- **可选共享存储**：配合 `JUICE` 实现多节点共享
- **可观测性**：Claude Code 在清单含有 `infra` 主机时通过 OpenTelemetry 对接 VictoriaMetrics/VictoriaLogs
- **可组件化**：Code/Jupyter/Node.js/Claude/Codex 可按需启用

--------

## 文档目录

- [**配置说明**](/docs/vibe/config)：组件配置与工作目录设置
- [**参数详解**](/docs/vibe/param)：VIBE 参数列表与默认值
- [**剧本说明**](/docs/vibe/playbook)：`vibe.yml` 使用与标签
- [**管理手册**](/docs/vibe/admin)：运维、密码与扩展管理
- [**监控集成**](/docs/vibe/monitor)：Claude Code 监控与日志
- [**常见问题**](/docs/vibe/faq)：FAQ
