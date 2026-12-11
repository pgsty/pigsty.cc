---
title: 监控告警
weight: 4850
description: VIBE 模块监控说明，重点为 Claude Code 可观测性。
icon: fas fa-chart-line
module: [VIBE]
categories: [监控]
---

VIBE 的监控主要集中在 Claude Code 的 OpenTelemetry 数据。
Code-Server 与 JupyterLab 本身不暴露 Prometheus 指标，可通过 systemd 与日志进行健康检查。

--------

## Claude Code 可观测性

默认设置 `DISABLE_TELEMETRY=1` 和 `DISABLE_ERROR_REPORTING=1`，关闭厂商遥测与错误上报。仅当清单的 `infra` 组包含主机时，才添加下列用于本地 VictoriaMetrics 和 VictoriaLogs 的 OpenTelemetry 默认项。`claude_env` 的显式设置优先。

```json
{
  "env": {
    "DISABLE_TELEMETRY": "1",
    "DISABLE_ERROR_REPORTING": "1",
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_METRICS_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_LOGS_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_METRICS_ENDPOINT": "http://<admin_ip>:8428/opentelemetry/v1/metrics",
    "OTEL_EXPORTER_OTLP_LOGS_ENDPOINT": "http://<admin_ip>:9428/insert/opentelemetry/v1/logs",
    "OTEL_RESOURCE_ATTRIBUTES": "ip=<host>,job=claude"
  }
}
```

`claude_env` 会与上述默认配置及文件中已有的用户自定义配置合并，可用于配置 API Key 或替换模型端点。

--------

## Grafana Dashboard

Grafana 默认包含 `claude-code` Dashboard：

- Portal 入口：`https://<domain>/ui/d/claude-code`
- 直接访问：`http://<ip>:3000/ui/d/claude-code`

--------

## 运行状态检查

```bash
systemctl status code-server
systemctl status jupyter
journalctl -u code-server -f
journalctl -u jupyter -f
```

端口检查：

```bash
ss -tlnp | grep 8443
ss -tlnp | grep 8888
```

--------

## Claude 日志查询

在控制平面（`<admin_ip>`）通过 VictoriaLogs 查询：

```bash
curl -G 'http://<admin_ip>:9428/select/logsql/query' \
  --data-urlencode 'query=job:claude'
```
