---
title: 常见问题
weight: 4860
description: VIBE 模块常见问题解答。
icon: fas fa-question-circle
module: [VIBE]
categories: [FAQ]
---

--------

## 部署问题

### code-server 软件包找不到

确认已部署 [`NODE`](/docs/node) 与仓库配置：

```bash
yum repolist    # EL
apt update      # Debian/Ubuntu
./infra.yml -t repo
```

### JupyterLab 未部署或安装失败

1. `jupyter_enabled` 默认值为 `false`（仅 `conf/vibe.yml` 模板显式设为 `true`），单独执行 `-t jupyter` 时请确认已在清单开启或附带 `-e jupyter_enabled=true`
2. `jupyter_install` 会先通过软件源自动安装 `uv` 软件包，再调用 `uv venv` 创建 `jupyter_venv` 并安装 `jupyterlab` 与 `ipykernel`；如果安装失败，请检查目标节点的软件源（`pigsty-infra`）及外网/PyPI 连通性

```bash
which uv
./vibe.yml -l <host> -t jupyter -e jupyter_enabled=true
```

--------

## 访问问题

### 无法访问 `/code/` 或 `/jupyter/`

1. 检查服务状态
2. 检查端口监听
3. 检查 Nginx 配置

```bash
systemctl status code-server
systemctl status jupyter
ss -tlnp | grep 8443
ss -tlnp | grep 8888
nginx -t
```

### WebSocket 连接失败

确保 Nginx 配置启用 WebSocket（默认已配置）。
若使用自定义 `infra_portal`，需配置 `websocket: true`。

--------

## 密码与 Token

### 修改 Code-Server 密码

请先将新密码写入配置清单（避免留在 shell 历史中），再预检并应用：

```bash
./vibe.yml -l <host> -t code_config,code_launch --check
./vibe.yml -l <host> -t code_config,code_launch
```

### 修改 JupyterLab Token

请先在配置清单中为 [`jupyter_password`](/docs/vibe/param#jupyter_password) 设置高熵随机 Token（当前模板允许任意 Origin 并禁用 XSRF 校验，切勿使用示例 Token、通过命令行 `-e` 传入密码或直接暴露 TCP/8888）。`jupyter_launch` 在检测到配置文件变更时会自动重启 `jupyter` 服务（若清单中未开启 `jupyter_enabled: true`，附带 `-e jupyter_enabled=true`）：

```bash
./vibe.yml -l <host> -e jupyter_enabled=true -t jupyter_config,jupyter_launch --check
./vibe.yml -l <host> -e jupyter_enabled=true -t jupyter_config,jupyter_launch
```

--------

## Claude Code

### CLI 找不到命令

Claude Code 通过 `pigsty-infra` 原生系统包安装（默认包名 `claude-code`，安装前会自动移除旧 `claude` 包），请检查软件源与 `claude_install` 是否执行成功：

```bash
which claude
rpm -q claude-code || dpkg -l claude-code
./vibe.yml -l <host> -t claude_install
```

如果清单中关闭了 `claude_enabled`，可仅为这次安装启用它。角色会先移除旧包，再安装 `claude-code`。

```bash
./vibe.yml -l '<host>' -t claude_install -e claude_enabled=true
```

### Codex CLI 找不到命令

Codex CLI 同样通过 `pigsty-infra` 原生系统包 `codex` 安装：

```bash
which codex
rpm -q codex || dpkg -l codex
./vibe.yml -l <host> -t codex_install
```

确认 `codex_enabled: true` 且节点已挂载 `pigsty-infra` 软件源。VIBE 仅安装 Codex CLI，不负责生成 Codex 配置。

### API Key 未配置

```bash
export ANTHROPIC_API_KEY=sk-ant-xxx
# 或配置到 claude_env 后执行 ./vibe.yml -l <host> -t claude_config
```

### 监控数据不显示

1. **检查 `infra` 分组和 `claude_env`。** `claude_config` 会合并已有的 `env`、角色默认值和 `claude_env` 中的覆盖项。非空的 `infra` 分组会启用默认 OTEL 端点。覆盖项中的 `null` 会移除相应的键。
2. **检查控制平面地址与连通性**：OTEL 端点默认使用 `admin_ip`（未设置时回退到 `127.0.0.1`），检查该地址上的 VictoriaMetrics 与 VictoriaLogs 是否可达：

```bash
curl http://<admin_ip>:8428/api/v1/status/buildinfo
curl http://<admin_ip>:9428/select/logsql/stats_query
```

确保 `~/.claude/settings.json` 中的 OTEL 端点（`http://<admin_ip>:8428/opentelemetry/v1/metrics` 与 `http://<admin_ip>:9428/insert/opentelemetry/v1/logs`）可达且未被 `claude_env` 覆盖或置为 `null`。

--------

## 扩展与插件

### Code-Server 扩展安装失败

- 检查网络
- 尝试切换 `code_gallery`
- 或手动安装 VSIX

```bash
code-server --install-extension /path/to/extension.vsix
```

### JupyterLab 扩展安装失败

```bash
source /data/venv/bin/activate
pip install jupyterlab-git
systemctl restart jupyter
```
