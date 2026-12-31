---
title: 发布日志
weight: 5442
description: pigsty-infra 仓库变更日志和可观测性包发布说明
icon: fa-solid fa-clipboard-list
categories: [参考]
---

## 2026-12-26 {.update date="2026-12-26"}

中国和全球镜像的 APT、YUM 仓库均已提供 PIG 1.15.0，覆盖 x86_64 和 ARM64。

| 名称 | 旧版本 | 新版本 | 备注 |
| :--- | :---: | :---: | :--- |
| [pig](https://github.com/pgsty/pig/releases/tag/v1.15.0) | 1.14.1 | 1.15.0 | [PIG 1.15.0](https://pig.pgsty.com/zh/release/pig-1.15.0/) 新主机默认选 PG 19，EL 8 和 Babelfish 自动选择最高为 PG 18。指定 `-v 18` 可安装 PG 18。 |
{.wide .expand}

## 2026-12-16 {.update date="2026-12-16"}

中外镜像的 APT 和 YUM [**公开索引**](/docs/repo/infra/list/) 在 x86_64 和 ARM64 上均已提供下表 34 个目标版本中的 31 个。12 月 16 日核对时，三个例外分别为 `pig` 1.14.0、`pgext` 1.11.1 和 `etcd` 3.7.4。

[**PIG 1.14.1**](https://pig.pgsty.com/zh/release/pig-1.14.1/) 已发布独立的 RPM、DEB 和二进制压缩包。此版本会拒绝带前导零的恢复目标 `--xid`，修复清单比较漏报类型变化的问题，并新增 `pg_pinecone`。手动下载时请核对 [SHA-256 校验清单](https://github.com/pgsty/pig/releases/download/v1.14.1/checksums.txt)。

| 名称 | 旧版本 | 新版本 | 备注 |
| :--- | :---: | :---: | :--- |
| [agentsview](https://github.com/kenn-io/agentsview/releases/tag/v0.52.0) | 0.51.0 | 0.52.0 |  |
| [barn](https://github.com/pgsty/barn/releases/tag/v1.7.0) | 1.6.0 | 1.7.0 | 恢复快照会覆盖虚拟机磁盘 |
| [claude-code](https://github.com/anthropics/claude-code/releases/tag/v2.1.348) | 2.1.345 | 2.1.348 |  |
| [cli-proxy-api](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.27) | 8.1.20 | 8.1.27 | 2027-01-01 前迁至 `/v8/management` |
| [code](https://code.visualstudio.com/updates/v1_151) | 1.150.0 | 1.151.0 |  |
| [codex](https://github.com/openai/codex/releases/tag/rust-v0.178.0) | 0.177.1 | 0.178.0 |  |
| [doggo](https://github.com/mr-karan/doggo/releases/tag/v1.5.0) | 1.4.2 | 1.5.0 |  |
| [etcd](https://github.com/etcd-io/etcd/releases/tag/v3.7.5) | 3.7.4 | 3.7.5 | 修复 RBAC 授权问题 |
| [grafana-gcx](https://github.com/grafana/gcx/releases/tag/v1.11.0) | 1.10.0 | 1.11.0 | OAuth 需直连 k6 API |
| [grafana-victorialogs-ds](https://github.com/VictoriaMetrics/victorialogs-datasource/releases/tag/v0.36.1) | 0.36.0 | 0.36.1 | 错误信息不再泄露服务地址 |
| [hugo](https://github.com/gohugoio/hugo/releases/tag/v0.172.3) | 0.172.0 | 0.172.3 |  |
| [kes](https://github.com/pgsty/kes/releases/tag/RELEASE.2026-12-16T00-00-00Z) | 20261207070000.0.0 | 20261216000000.0.0 | 全量升级且回滚期结束后再轮换 Transit 密钥 |
| [lego](https://github.com/go-acme/lego/releases/tag/v5.10.3) | 5.10.0 | 5.10.3 |  |
| [magpie-cli](https://github.com/yetone/magpie-releases/releases/tag/v0.1.6157) | 0.1.5560 | 0.1.6157 |  |
| [mcli](https://github.com/pgsty/mc/releases/tag/RELEASE.2026-12-16T00-00-00Z) | 20261207070000.0.0 | 20261216000000.0.0 | 镜像删除前先双向预演 |
| [mtail](https://github.com/jaqx0r/mtail/releases/tag/v3.5.1) | 3.5.0 | 3.5.1 |  |
| [opencode](https://github.com/anomalyco/opencode/releases/tag/v2.5.1) | 1.19.6 | 2.5.1 | 健康检查改用带认证的 `GET /api/info` |
| [orca-ide](https://github.com/stablyai/orca/releases/tag/v1.4.311) | 1.4.305 | 1.4.311 |  |
| [packslip](https://github.com/jdx/packslip/releases/tag/v1.12.1) | 1.12.0 | 1.12.1 |  |
| [pg-exporter](https://github.com/pgsty/pg_exporter/releases/tag/v1.8.0) | 1.7.2 | 1.8.0 | 合并新版采集器 YAML |
| [pgext](https://github.com/pgsty/pgext/releases/tag/v1.11.2) | 1.10.0 | 1.11.2 | 执行 [`pgext schema`](https://github.com/pgsty/pgext/releases/tag/v1.11.0#upgrade-the-standalone-catalog) 并重建矩阵，[`pg_pinecone` ID 改为 1995](https://github.com/pgsty/pgext/releases/tag/v1.11.2#refresh-a-standalone-catalog) |
| [pgstream](https://github.com/xataio/pgstream/releases/tag/v1.7.0) | 1.6.0 | 1.7.0 |  |
| [pi-coding-agent](https://github.com/earendil-works/pi/releases/tag/v1.10.0) | 1.9.1 | 1.10.0 | 延迟注册工具改用 `pi.registerPendingNamespace()` |
| [pig](https://github.com/pgsty/pig/releases/tag/v1.14.1) | 1.13.0 | 1.14.1 | [`pig do` 移除操作需确认](https://github.com/pgsty/pig/releases/tag/v1.14.0#upgrade-notes)，`--xid` 须为无前导零的十进制数 |
| [redis-exporter](https://github.com/oliver006/redis_exporter/releases/tag/v1.100.0) | 1.99.0 | 1.100.0 | 修复无效 URL 导致的集群发现崩溃 |
| [sabiql](https://github.com/riii111/sabiql/releases/tag/v3.4.0) | 3.3.0 | 3.4.0 |  |
| [seaweedfs](https://github.com/seaweedfs/seaweedfs/releases/tag/4.58) | 4.57 | 4.58 |  |
| [silo](https://github.com/pgsty/silo/releases/tag/RELEASE.2026-12-16T00-00-00Z) | 20261207070000.0.0 | 20261216000000.0.0 | 暂停写入，所有节点统一重启 |
| [silo-console](https://github.com/pgsty/silo-console/releases/tag/v2.8.5) | 2.8.2 | 2.8.5 |  |
| [sow](https://github.com/pgsty/sow/releases/tag/v0.10.0) | 0.9.1 | 0.10.0 | `--trim` 会原地删除可选包 |
| [sub2api](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.29) | 0.2.28 | 0.2.29 | 复核中转计费设置 |
| [t3code](https://github.com/pingdotgg/t3code/releases/tag/v0.1.16) | 0.1.15 | 0.1.16 |  |
| [uv](https://github.com/astral-sh/uv/releases/tag/0.13.15) | 0.13.14 | 0.13.15 |  |
| [vector](https://github.com/vectordotdev/vector/releases/tag/v0.64.0) | 0.63.0 | 0.64.0 | 核对 [配置与指标变更](https://vector.dev/releases/0.64.0/#upgrade-guide) |
{.wide .expand}

## 2026-12-12 {.update date="2026-12-12"}

12 月 12 日，本地 APT 和 YUM 仓库更新了 12 个软件包，覆盖 amd64 和 arm64，共 24 个 DEB 和 24 个 RPM。下表记录当天的构建版本，公开仓库的后续更新见 [**12 月 16 日**](#2026-12-16)。

| 名称 | 旧版本 | 新版本 | 备注 |
| :--- | :---: | :---: | :--- |
| [claude-code](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) | 2.1.345 | 2.1.346 |  |
| [cli-proxy-api](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.23) | 8.1.20 | 8.1.23 |  |
| [codex](https://github.com/openai/codex/releases/tag/rust-v0.177.3) | 0.177.1 | 0.177.3 |  |
| [grafana-victorialogs-ds](https://github.com/VictoriaMetrics/victorialogs-datasource/releases/tag/v0.36.1) | 0.36.0 | 0.36.1 | 修复连接测试和查询编辑器的错误提示泄露 VictoriaLogs 地址的问题 |
| [hugo](https://github.com/gohugoio/hugo/releases/tag/v0.172.1) | 0.172.0 | 0.172.1 |  |
| [lego](https://github.com/go-acme/lego/releases/tag/v5.10.2) | 5.10.0 | 5.10.2 |  |
| [opencode](https://github.com/anomalyco/opencode/releases/tag/v2.5.1) | 1.19.6 | 2.5.1 | `opencode serve` 改用 v2 API。健康检查请将 `/global/health` 改为带认证的 `GET /api/info`，并检查 `version` 字段 |
| [orca-ide](https://github.com/stablyai/orca/releases/tag/v1.4.307) | 1.4.305 | 1.4.307 |  |
| [pg-exporter](https://github.com/pgsty/pg_exporter/releases/tag/v1.8.0) | 1.7.2 | 1.8.0 | 升级时请合并新版采集器 YAML。备库无法确认流复制时 `pg_lag` 返回 `NaN`，`pg_seq_last_value` 改为 Gauge |
| [pgstream](https://github.com/xataio/pgstream/releases/tag/v1.7.0) | 1.6.0 | 1.7.0 |  |
| [pi-coding-agent](https://github.com/earendil-works/pi/releases/tag/v1.10.0) | 1.9.1 | 1.10.0 | `codemode.reachesTools` 现在返回空列表。扩展延迟注册工具时请使用 `pi.registerPendingNamespace()` |
| [sow](https://github.com/pgsty/sow/releases/tag/v0.10.0) | 0.9.1 | 0.10.0 | 工作区沿用 v13。`sow create --pigsty --trim` 会原地删除可选包 |
{.wide .expand}

## 2026-12-11 {.update date="2026-12-11"}

12 月 11 日晚核对了中国和全球镜像的 APT 与 YUM 索引。下表 41 个软件包均已在 x86_64 和 ARM64 上公开，其中 18 个为本批新增。版本栏列上游版本，DEB 和 RPM 的发行修订号可能不同。 [中国 APT](https://repo.pigsty.cc/apt/infra/dists/generic/main/binary-amd64/Packages.gz) · [中国 YUM](https://repo.pigsty.cc/yum/infra/x86_64/repodata/repomd.xml) · [全球 APT](https://repo.pigsty.io/apt/infra/dists/generic/main/binary-amd64/Packages.gz) · [全球 YUM](https://repo.pigsty.io/yum/infra/x86_64/repodata/repomd.xml)

PIG 1.13.0 同日提供独立的 DEB 和 RPM 发布包，新增 Mimus 19 包组和实例管理。 [**1.13.0 发行包**](https://github.com/pgsty/pig/releases/tag/v1.13.0)

| 软件包 | 先前版本 | 公开版本 |
|:---|:---|:---|
| [agentsview](https://github.com/kenn-io/agentsview/releases/tag/v0.51.0) | 0.50.0 | 0.51.0 |
| [claude-code](https://github.com/anthropics/claude-code/releases/tag/v2.1.345) | 2.1.340 | 2.1.345 |
| [code-server](https://github.com/coder/code-server/releases/tag/v4.150.0) | 4.149.1 | 4.150.0 |
| [codex](https://github.com/openai/codex/releases/tag/rust-v0.177.1) | 0.175.0 | 0.177.1 |
| [crush](https://github.com/charmbracelet/crush/releases/tag/v1.0.0) | 0.105.0 | 1.0.0 |
| [grafana-victorialogs-ds](https://github.com/VictoriaMetrics/victorialogs-datasource/releases/tag/v0.36.0) | 0.35.0 | 0.36.0 |
| [lego](https://github.com/go-acme/lego/releases/tag/v5.10.0) | 5.9.0 | 5.10.0 |
| [orca-ide](https://github.com/stablyai/orca/releases/tag/v1.4.305) | 1.4.301 | 1.4.305 |
| [pg-hardstorage](https://github.com/cybertec-postgresql/pg_hardstorage/releases/tag/v1.7.2) | 1.7.1 | 1.7.2 |
| [pgschema](https://github.com/pgplex/pgschema/releases/tag/v2.0.1) | 2.0.0 | 2.0.1 |
| [pi-coding-agent](https://github.com/earendil-works/pi/releases/tag/v1.9.1) | 1.8.0 | 1.9.1 |
| [postgrest](https://github.com/PostgREST/postgrest/releases/tag/v16.8) | 16.7 | 16.8.0 |
| [rclone](https://github.com/rclone/rclone/releases/tag/v1.76.1) | 1.76.0 | 1.76.1 |
| [tigerbeetle](https://github.com/tigerbeetle/tigerbeetle/releases/tag/0.18.1) | 0.18.0 | 0.18.1 |
| [uv](https://github.com/astral-sh/uv/releases/tag/0.13.14) | 0.13.13 | 0.13.14 |
| [vip-manager](https://github.com/cybertec-postgresql/vip-manager/releases/tag/v5.1.0) | 5.0.0 | 5.1.0 |
| [bifrost-http](https://github.com/maximhq/bifrost/releases/tag/transports/v2.9.1) | — | 2.9.1 |
| [cli-proxy-api](https://github.com/router-for-me/CLIProxyAPI/releases/tag/v8.1.20) | — | 8.1.20 |
| [doggo](https://github.com/mr-karan/doggo/releases/tag/v1.4.2) | — | 1.4.2 |
| [gh](https://github.com/cli/cli/releases/tag/v2.107.0) | — | 2.107.0 |
| [grafana-gcx](https://github.com/grafana/gcx/releases/tag/v1.10.0) | — | 1.10.0 |
| [herdr](https://github.com/herdrdev/herdr/releases/tag/v0.9.5) | — | 0.9.5 |
| [magpie-cli](https://github.com/yetone/magpie-releases/releases/tag/v0.1.5560) | — | 0.1.5560 |
| [mcp-grafana](https://github.com/grafana/mcp-grafana/releases/tag/v2.7.0) | — | 2.7.0 |
| [nexttrace](https://github.com/nxtrace/nexttrace-debs/releases/tag/v1.7.7) | — | 1.7.7 |
| [obi](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/releases/tag/v1.0.1) | — | 1.0.1 |
| [packslip](https://github.com/jdx/packslip/releases/tag/v1.12.0) | — | 1.12.0 |
| [pgfathom](https://github.com/lvcas-dotcom/pgfathom/releases/tag/v0.2.0) | — | 0.2.0 |
| [pgvector-filterbench](https://github.com/lame13/pgvector-filterbench/releases/tag/v0.1.2) | — | 0.1.2 |
| [sccache](https://github.com/mozilla/sccache/releases/tag/v0.21.0) | — | 0.21.0 |
| [squawk](https://github.com/sbdchd/squawk/releases/tag/v2.75.0) | — | 2.75.0 |
| [sub2api](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.28) | — | 0.2.28 |
| [syft](https://github.com/anchore/syft/releases/tag/v1.57.2) | — | 1.57.2 |
| [waggle](https://github.com/danielloader/waggle/releases/tag/v0.22.1) | — | 0.22.1 |
| [pig](https://github.com/pgsty/pig/releases/tag/v1.13.0) | 1.12.2 | 1.13.0 |
| [pgext](https://github.com/pgsty/pgext/releases/tag/v1.10.0) | 1.9.2 | 1.10.0 |
| [prometheus](https://github.com/prometheus/prometheus/releases/tag/v3.17.0) | 3.16.0 | 3.17.0 |
| [victoria-logs](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.56.0) | 1.55.0 | 1.56.0 |
| [vlagent](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.56.0) | 1.55.0 | 1.56.0 |
| [vlogscli](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.56.0) | 1.55.0 | 1.56.0 |
| [mcp-toolbox](https://github.com/googleapis/mcp-toolbox/releases/tag/v1.20.0) | 1.19.0 | 1.20.0 |
{.wide .expand}

## 2026-12-09

12 月 9 日的 17 项更新已发布至两站的 APT 和 YUM 仓库，覆盖 amd64 和 arm64。 [**APT 索引**](https://repo.pigsty.cc/apt/infra/dists/generic/main/binary-amd64/Packages) · [**YUM 索引**](https://repo.pigsty.cc/yum/infra/x86_64/repodata/repomd.xml)

| 名称                                                                                              |       旧版本       |       新版本        | 备注                                                                                                                                         |
| :------------------------------------------------------------------------------------------------ | :----------------: | :-----------------: | :------------------------------------------------------------------------------------------------------------------------------------------- |
| [agentsview](https://github.com/kenn-io/agentsview/releases/tag/v0.50.0)                          |       0.49.1       |       0.50.0        | 已入库                                                                                                                       |
| [barn](https://github.com/pgsty/barn/releases/tag/v1.6.0) | 1.4.0 | 1.6.0 | barn ps 可跨工作目录列出虚拟机。barn nuke 默认删除发现的 Linux 虚拟机及其磁盘。已发布 |
| [blackbox-exporter](https://github.com/prometheus/blackbox_exporter/releases/tag/v0.30.0)         |       0.29.1       |       0.30.0        | 新增 TLS 密钥交换指标。已入库                                                                                                |
| [claude-code](https://github.com/anthropics/claude-code/releases/tag/v2.1.340) | 2.1.333-1 | 2.1.340-1 | Anthropic 官方 APT/RPM 包。已发布 |
| [cloudflared](https://github.com/cloudflare/cloudflared/releases/tag/2026.12.0)                   |     2026.11.2      |      2026.12.0      | 已入库                                                                                                                       |
| [code](https://github.com/microsoft/vscode/releases/tag/1.150.0) | 1.148.0 | 1.150.0 | 微软官方包，保留各格式和架构的发行号。已发布 |
| [code-server](https://github.com/coder/code-server/releases/tag/v4.149.1) | 4.146.0 | 4.149.1 | 内置 VS Code 1.149.1，支持设置 Cookie 有效期和 --app-icon。已发布 |
| [codex](https://github.com/openai/codex/releases/tag/rust-v0.175.0) | 0.172.0 | 0.175.0 | 包括完整的 CLI、辅助程序和语音运行时。已发布 |
| [crush](https://github.com/charmbracelet/crush/releases/tag/v0.105.0)                             |      0.104.0       |       0.105.0       | 已入库                                                                                                                       |
| [dblab](https://github.com/danvergara/dblab/releases/tag/v0.55.3)                                 |       0.55.2       |       0.55.3        | 已入库                                                                                                                       |
| [golang](https://go.dev/doc/devel/release#go1.27.5) | 1.27.4 | 1.27.5 | 修复 JSON、MIME 和 HTTP 标准库安全问题。已发布 |
| [grafana](https://grafana.com/api/grafana/versions/13.4.0) | 13.3.2 | 13.4.0 | OSS 构建 47910217634，DEB 移除 systemd 依赖。已发布 |
| [grafana-infinity-ds](https://github.com/grafana/grafana-infinity-datasource/releases/tag/v4.1.9) | 4.1.8 | 4.1.9 | 重定向时逐跳检查允许的主机和基础 URL。已发布 |
| [grafana-plugins](https://grafana.com/api/plugins/marcusolsson-json-datasource)                   |       13.3.1       |       13.3.2        | noarch，JSON 数据源 1.4.6。已入库                                                                                            |
| [hugo](https://github.com/gohugoio/hugo/releases/tag/v0.172.0) | 0.171.0 | 0.172.0 | Extended 版新增内置客户端搜索，修复共享资源链接及构建失败后的页面重建。已发布 |
| [ivorysql](https://github.com/IvorySQL/IvorySQL/releases/tag/IvorySQL_6.0)                        |        5.6         |         6.0         | PG 19.0，新包名 ivorysql-6（DEB）、ivorysql6（RPM）。已入库                                                                  |
| [k3s](https://github.com/k3s-io/k3s/releases/tag/v1.37.3%2Bk3s1)                                  |    1.37.2+k3s1     |     1.37.3+k3s1     | 已入库                                                                                                                       |
| [k3s-images](https://github.com/k3s-io/k3s/releases/tag/v1.37.3%2Bk3s1)                           |    1.37.2+k3s1     |     1.37.3+k3s1     | 须配套本批 K3s。已入库                                                                                                       |
| [kafka-exporter](https://github.com/danielqsj/kafka_exporter/releases/tag/v1.12.0)                |       1.11.0       |       1.12.0        | 已入库                                                                                                                       |
| [kes](https://github.com/pgsty/kes/releases/tag/RELEASE.2026-12-07T07-00-00Z)                     | 20261026000000.0.0 | 20261207070000.0.0  | 更新云 KMS SDK。已入库                                                                                                       |
| [lego](https://github.com/go-acme/lego/releases/tag/v5.9.0)                                       |         —          |    5.9.0-1PGSTY     | ACME 客户端。 [从 v4 升级](https://go-acme.github.io/lego/migration/cli/) 先执行 `lego migrate`，续期改用 `lego run`。已入库 |
| [mcli](https://github.com/pgsty/mc/releases/tag/RELEASE.2026-12-07T07-00-00Z)                     | 20261112000000.0.0 | 20261207070000.0.0  | 适配 SILO 20261207。已入库                                                                                                   |
| [mcp-toolbox](https://github.com/googleapis/mcp-toolbox/releases/tag/v1.19.0)                     |       1.18.0       |       1.19.0        | 双架构源码构建，glibc ≥ 2.28。已入库                                                                                         |
| [mtail](https://github.com/jaqx0r/mtail/releases/tag/v3.5.0)                                      |       3.4.23       |        3.5.0        | 新增 ipmatch() 函数。已入库                                                                                                  |
| [nginx-exporter](https://github.com/nginx/nginx-prometheus-exporter/releases/tag/v1.5.4)          |       1.5.3        |        1.5.4        | 已入库                                                                                                                       |
| [nodejs](https://nodejs.org/dist/v26.15.0/) | 26.14.0 | 26.15.0 | Lithium LTS，RPM 保留 Epoch 2。已发布 |
| [npgsqlrest](https://github.com/NpgsqlRest/NpgsqlRest/releases/tag/v4.2.0)                        |       4.1.0        |        4.2.0        | 已入库                                                                                                                       |
| [orca-ide](https://github.com/stablyai/orca/releases/tag/v1.4.301) | 1.4.284 | 1.4.301 | 官方 Linux 桌面包。支持多仓库，修复工作树并更新安装脚本。已发布 |
| [pg-exporter](https://github.com/pgsty/pg_exporter/releases/tag/v1.7.2) | 1.6.1 | 1.7.2 | 优化统计查询，支持两段式 PgBouncer 版本号。 修复同一目标并发抓取时的 503，使用 Go 1.27.5 重编。已发布 |
| [pg-hardstorage](https://github.com/cybertec-postgresql/pg_hardstorage/releases/tag/v1.7.1) | 1.7.0 | 1.7.1 | 支持按数据库选择恢复，修复备份进程被强制终止后对后续备份的阻塞。已发布 |
| [pgext](https://github.com/pgsty/pgext/releases/tag/v1.9.2) | 1.8.0 | 1.9.2 | 新增 16 个目录条目，保留 1.9.1 的扩展 ID。从独立 1.9.0 目录升级须迁移四个 ID。已发布 |
| [pgschema](https://github.com/pgplex/pgschema/releases/tag/v2.0.0) | 1.15.0 | 2.0.0 | 忽略规则由 .pgschemaignore 迁至 pgschema.toml。已发布 |
| [pi-coding-agent](https://github.com/earendil-works/pi/releases/tag/v1.8.0)                       |       1.7.0        |        1.8.0        | 已入库                                                                                                                       |
| [pig](https://github.com/pgsty/pig/releases/tag/v1.12.2) | 1.11.0 | 1.12.2 | 支持 PG19，收录 632 个扩展。刷新 161 条记录，补齐 26 个 PG19 平台与架构组合。1.12.2 更新 19 个扩展的元数据，通用包组加入 `wg`，并用 `lego` 替换 `certbot`。已发布 |
| [postgrest](https://github.com/PostgREST/postgrest/releases/tag/v16.7)                            |        16.6        |        16.7         | 已入库                                                                                                                       |
| [seaweedfs](https://github.com/seaweedfs/seaweedfs/releases/tag/4.57)                             |        4.56        |        4.57         | 包版本为 `4.57.0-1PGSTY`。已入库                                                                                             |
| [silo](https://github.com/pgsty/silo/releases/tag/RELEASE.2026-12-07T07-00-00Z)                   | 20261112000000.0.0 | 20261207070000.0.0  | 内置 Console 2.8.2 和 mcli 20261207。已入库                                                                                  |
| [silo-console](https://github.com/pgsty/silo-console/releases/tag/v2.8.2)                         |       2.7.2        |        2.8.2        | 适配 SILO 20261207 的独立控制台。已入库                                                                                      |
| [sow](https://github.com/pgsty/sow/releases/tag/v0.9.1) | 0.9.0 | 0.9.1 | 继续使用工作区 schema v13，升级前等待写入任务结束。已发布 |
| [stalwart](https://github.com/stalwartlabs/stalwart/releases/tag/v1.2.3)                          |       1.2.1        |        1.2.1        | 1.2.3 暂缓入库，待确认 SELv2 分发授权                                                                                                        |
| [t3code](https://github.com/pingdotgg/t3code/releases/tag/v0.1.15)                                |       0.1.13       |       0.1.15        | 官方 DEB，RPM 使用相同内容。已入库                                                                                           |
| [uv](https://github.com/astral-sh/uv/releases/tag/0.13.13)                                        |      0.13.10       |       0.13.13       | 已入库                                                                                                                       |
| [victoria-metrics](https://github.com/VictoriaMetrics/VictoriaMetrics/releases/tag/v1.158.0)      |      1.157.0       |       1.158.0       | 含 `victoria-metrics-cluster` 和 `vmutils`。创建快照等写操作须用 POST。已入库                                                |
| [wg](https://git.zx2c4.com/wireguard-tools/tag/?h=v1.0.20260223)                                  |         —          | 1.0.20260223-1PGSTY | WireGuard 用户态工具，与 `wireguard-tools` 冲突。两种架构已入库                                                              |
{.wide .expand}

## 2026-12-01 {.update date="2026-12-01"}

| 名称                                                                                                            | 原版本        | 新版本        | 备注                                                                      |
|-----------------------------------------------------------------------------------------------------------------|---------------|---------------|---------------------------------------------------------------------------|
| [agentsview](https://github.com/kenn-io/agentsview/releases/tag/v0.49.1)                                        | 0.47.0        | 0.49.1        |                                                                           |
| [alertmanager](https://github.com/prometheus/alertmanager/releases/tag/v0.35.1)                                 | 0.35.0        | 0.35.1        |                                                                           |
| [barn](https://github.com/pgsty/barn/releases/tag/v1.4.0)                                                       | 1.2.0         | 1.4.0         | 先升级 Barn 再刷新镜像目录（Rocky 10、Ubuntu 26.04）                      |
| [cargo-pgrx-0194](https://github.com/pgcentralfoundation/pgrx/releases/tag/v0.19.4)                             | —             | 0.19.4        | PG13–19，修复 CVE-2026-6460 需重编扩展                                    |
| [cargo-pgrx-0195](https://github.com/pgcentralfoundation/pgrx/releases/tag/v0.19.5)                             | —             | 0.19.5        | PG13–19，Rust 1.96+                                                       |
| [cargo-pgrx-0200](https://github.com/pgcentralfoundation/pgrx/releases/tag/v0.20.0)                             | —             | 0.20.0        | PG15–19，修复 CVE-2026-6460 需重编扩展                                    |
| [cargo-pgrx-0201](https://github.com/pgcentralfoundation/pgrx/releases/tag/v0.20.1)                             | —             | 0.20.1        | PG15–19，Rust 1.99.1+                                                     |
| [claude-code](https://downloads.claude.ai/claude-code/apt/latest/dists/latest/main/binary-amd64/Packages.gz)    | 2.1.322       | 2.1.333-1     |                                                                           |
| [cloudflared](https://github.com/cloudflare/cloudflared/releases/tag/2026.11.2)                                 | 2026.10.7     | 2026.11.2     |                                                                           |
| [code](https://code.visualstudio.com/updates)                                                                   | 1.146.0       | 1.148.0       | arm64 套接字过滤需 `apply-seccomp`                                        |
| [code-server](https://github.com/coder/code-server/releases/tag/v4.146.0)                                       | 4.145.2       | 4.146.0       | arm64 套接字过滤需 `apply-seccomp`                                        |
| [codex](https://github.com/openai/codex/releases/tag/rust-v0.172.0)                                             | 0.167.2       | 0.172.0       |                                                                           |
| [crush](https://github.com/charmbracelet/crush/releases/tag/v0.104.0)                                           | 0.100.0       | 0.104.0       |                                                                           |
| [duckdb](https://github.com/duckdb/duckdb/releases/tag/v2.0.1)                                                  | 2.0.0         | 2.0.1         |                                                                           |
| [etcd](https://github.com/etcd-io/etcd/releases/tag/v3.7.4)                                                     | 3.7.3         | 3.7.4         |                                                                           |
| [garage](https://git.deuxfleurs.fr/Deuxfleurs/garage/releases/tag/v2.6.0)                                       | 2.5.0         | 2.6.0         |                                                                           |
| [grafana](https://grafana.com/grafana/download/13.3.2)                                                          | 13.3.1        | 13.3.2        |                                                                           |
| [grafana-infinity-ds](https://github.com/grafana/grafana-infinity-datasource/releases/tag/v4.1.8)               | 4.1.6         | 4.1.8         |                                                                           |
| [grafana-plugins](https://grafana.com/grafana/plugins/marcusolsson-json-datasource/)                            | 13.3.0        | 13.3.1        | JSON 数据源 1.4.5                                                         |
| [grafana-victorialogs-ds](https://github.com/VictoriaMetrics/victorialogs-datasource/releases/tag/v0.35.0)      | 0.34.0        | 0.35.0        | VictoriaLogs ≥ 1.54.0                                                     |
| [grafana-victoriametrics-ds](https://github.com/VictoriaMetrics/victoriametrics-datasource/releases/tag/v1.0.3) | 1.0.1         | 1.0.3         |                                                                           |
| [headscale](https://github.com/juanfont/headscale/releases/tag/v0.29.8)                                         | 0.29.7        | 0.29.8        | Tailscale 客户端 ≥ 1.80.0                                                 |
| [hugo](https://github.com/gohugoio/hugo/releases/tag/v0.171.0)                                                  | 0.169.0       | 0.171.0       |                                                                           |
| [logcli](https://github.com/grafana/loki/releases/tag/v3.7.11)                                                  | 3.7.9         | 3.7.11        |                                                                           |
| [loki](https://github.com/grafana/loki/releases/tag/v3.7.11)                                                    | 3.7.9         | 3.7.11        |                                                                           |
| [loki-canary](https://github.com/grafana/loki/releases/tag/v3.7.11)                                             | 3.7.9         | 3.7.11        |                                                                           |
| [maddy](https://github.com/foxcpp/maddy/releases/tag/v0.9.8)                                                    | 0.9.7         | 0.9.8         |                                                                           |
| [mcp-toolbox](https://github.com/googleapis/mcp-toolbox/releases/tag/v1.18.0)                                   | 1.16.0        | 1.18.0        | glibc 2.28+                                                               |
| [mongodb-exporter](https://github.com/percona/mongodb_exporter/releases/tag/v0.55.0)                            | 0.54.0        | 0.55.0        |                                                                           |
| [mtail](https://github.com/jaqx0r/mtail/releases/tag/v3.4.23)                                                   | 3.4.20        | 3.4.23        |                                                                           |
| [node-exporter](https://github.com/prometheus/node_exporter/releases/tag/v1.13.1)                               | 1.12.1        | 1.13.1        |                                                                           |
| [nodejs](https://nodejs.org/dist/v26.14.0/)                                                                     | 26.13.1       | 26.14.0       | RPM Epoch 2                                                               |
| [npgsqlrest](https://github.com/NpgsqlRest/NpgsqlRest/releases/tag/v4.1.0)                                      | 3.21.0        | 4.1.0         | 登录与授权变更，amd64 需 x86-64-v2                                        |
| [openbao](https://github.com/openbao/openbao/releases/tag/v2.7.3)                                               | 2.7.2         | 2.7.3         |                                                                           |
| [opencode](https://github.com/anomalyco/opencode/releases/tag/v1.19.6)                                          | 1.19.5-2PGSTY | 1.19.6-1PGSTY |                                                                           |
| [opentofu](https://github.com/opentofu/opentofu/releases/tag/v1.13.11)                                          | 1.13.9        | 1.13.11       | 包名 `tofu`，修复 GO-2026-6859                                            |
| [orca-ide](https://github.com/stablyai/orca/releases/tag/v1.4.284)                                              | —             | 1.4.284       | 官方 DEB/RPM                                                              |
| [pgbot](https://github.com/pgrundev/pgbot/releases/tag/v0.11.1)                                                 | 0.9.0         | 0.11.1        |                                                                           |
| [pgext](https://github.com/pgsty/pgext/releases/tag/v1.8.0)                                                     | 1.7.1         | 1.8.0         | 构建机改用 `pgext repo`                                                   |
| [pgschema](https://github.com/pgplex/pgschema/releases/tag/v1.15.0)                                             | 1.14.1        | 1.15.0        |                                                                           |
| [pi-coding-agent](https://github.com/earendil-works/pi/releases/tag/v1.7.0)                                     | 1.5.2         | 1.7.0         |                                                                           |
| [postgrest](https://github.com/PostgREST/postgrest/releases/tag/v16.6)                                          | 16.5          | 16.6          |                                                                           |
| [redis-exporter](https://github.com/oliver006/redis_exporter/releases/tag/v1.99.0)                              | 1.97.0        | 1.99.0        |                                                                           |
| [restic](https://github.com/restic/restic/releases/tag/v0.20.0)                                                 | 0.19.1        | 0.20.0        |                                                                           |
| [rust-toolchain](https://static.rust-lang.org/dist/2026-11-27/channel-rust-stable.toml)                         | 1.99.1        | 1.100.1       | glibc ≥ 2.17                                                              |
| [rustfs](https://github.com/rustfs/rustfs/releases/tag/1.0.7)                                                   | 1.0.5         | 1.0.7         |                                                                           |
| [sabiql](https://github.com/riii111/sabiql/releases/tag/v3.3.0)                                                 | 3.0.3         | 3.3.0         | glibc ≥ 2.39                                                              |
| [sealos](https://github.com/labring/sealos/releases/tag/v5.0.1)                                                 | 5.1.1         | 5.0.1-2PGSTY  | 锁定 Apache-2.0 版，须手动降级                                            |
| [seaweedfs](https://github.com/seaweedfs/seaweedfs/releases/tag/4.56)                                           | 4.53          | 4.56          | 包版本 4.56.0                                                             |
| [sow](https://github.com/pgsty/sow/releases/tag/v0.9.0)                                                         | 0.7.1         | 0.9.0         | 先用 0.7.1 完成中断的 GC。严格校验用 `--strict`                           |
| [sql-studio](https://github.com/frectonz/sql-studio/releases/tag/0.1.54)                                        | 0.1.53        | 0.1.54        |                                                                           |
| [sqlcmd](https://github.com/microsoft/go-sqlcmd/releases/tag/v1.11.0)                                           | 1.10.0        | 1.11.0        |                                                                           |
| [stalwart](https://github.com/stalwartlabs/stalwart/releases/tag/v1.2.1)                                        | 1.1.0         | 1.2.1         | 1.2.2 暂缓入库，待确认 SELv2 分发授权                                     |
| [t3code](https://github.com/pingdotgg/t3code/releases/tag/v0.1.13)                                              | —             | 0.1.13        | glibc 2.34+（可选组件 2.39+）                                             |
| [tailcat](https://github.com/tailscale/tailcat/releases/tag/v0.8.0)                                             | 0.7.0         | 0.8.0         |                                                                           |
| [tigerbeetle](https://github.com/tigerbeetle/tigerbeetle/releases/tag/0.18.0)                                   | 0.17.9        | 0.18.0        | 副本须从 0.17.6+ 升级，先于客户端（最低 0.16.4）                          |
| [timescaledb-tools](https://github.com/timescale/timescaledb-parallel-copy/releases/tag/v0.14.1)                | 0.19.1-1PGSTY | 0.19.1-3PGSTY | parallel-copy 0.13.2 → 0.14.1                                             |
| [uv](https://github.com/astral-sh/uv/releases/tag/0.13.10)                                                      | 0.13.7        | 0.13.10       |                                                                           |
| [vector](https://vector.dev/releases/0.63.0/)                                                                   | 0.61.0        | 0.63.0        | VRL 指标字段及 Kubernetes CA 变更，MongoDB 源需 4.4+                      |
| [victoria-logs](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.55.0)                           | 1.53.0        | 1.55.0        |                                                                           |
| [victoria-metrics](https://github.com/VictoriaMetrics/VictoriaMetrics/releases/tag/v1.157.0)                    | 1.156.0       | 1.157.0       | 含 cluster 和 vmutils，`vmctl vm-native` 需 `--vm-native-filter-time-end` |
| [vlagent](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.55.0)                                 | 1.53.0        | 1.55.0        |                                                                           |
| [vlogscli](https://github.com/VictoriaMetrics/VictoriaLogs/releases/tag/v1.55.0)                                | 1.53.0        | 1.55.0        |                                                                           |
{.wide .expand}

## 2026-11-12 {.update date="2026-11-12"}

| 名称                                                                                                      | 原版本             | 新版本             | 备注                                                      |
|-----------------------------------------------------------------------------------------------------------|--------------------|--------------------|-----------------------------------------------------------|
| [agentsview](https://github.com/kenn-io/agentsview/releases/tag/v0.47.0)                                  | 0.46.1             | 0.47.0             |                                                           |
| [alertmanager](https://github.com/prometheus/alertmanager/releases/tag/v0.35.0)                           | 0.34.1             | 0.35.0             |                                                           |
| [barn](https://github.com/pgsty/barn/releases/tag/v1.2.0)                                                 | 1.1.0              | 1.2.0              |                                                           |
| [claude-code](https://downloads.claude.ai/claude-code/apt/latest/dists/latest/main/binary-amd64/Packages) | 2.1.319            | 2.1.322            | 改用官方包，旧 `claude` 用户须手动迁移                    |
| [code](https://update.code.visualstudio.com/api/update/linux-deb-x64/stable/latest)                       | 1.145.2            | 1.146.0            |                                                           |
| [codex](https://github.com/openai/codex/releases/tag/rust-v0.167.2)                                       | 0.167.0            | 0.167.2            | 完整运行时，含 `bwrap`                                    |
| [dblab](https://github.com/danvergara/dblab/releases/tag/v0.55.2)                                         | 0.55.1             | 0.55.2             |                                                           |
| [golang](https://go.dev/dl/?mode=json)                                                                    | 1.27.3             | 1.27.4             |                                                           |
| [grafana](https://github.com/grafana/grafana/releases/tag/v13.3.1)                                        | 13.3.0             | 13.3.1             |                                                           |
| [ivorysql](https://github.com/IvorySQL/IvorySQL/releases/tag/IvorySQL_5.6)                                | 5.4                | 5.6                | 基于 PG 18.6。DEB 名为 `ivorysql-5`，RPM 名为 `ivorysql5` |
| [mcli](https://github.com/pgsty/mc/releases/tag/RELEASE.2026-11-12T00-00-00Z)                             | 20261109000000.0.0 | 20261112000000.0.0 |                                                           |
| [nodejs](https://nodejs.org/dist/index.json)                                                              | 24.22.1            | 26.13.1            | Node 26 LTS，RPM epoch 2，npm 全局前缀 `/usr/local`       |
| [opencode](https://github.com/anomalyco/opencode/releases/tag/v1.19.5)                                    | 1.19.5-1PGSTY      | 1.19.5-2PGSTY      | 仅更新打包修订号                                          |
| [orca-ide](https://github.com/stablyai/orca/releases/tag/v1.4.256)                                        | —                  | 1.4.256            | 官方 DEB/RPM 已校验，待入库                               |
| [pg-exporter](https://github.com/pgsty/pg_exporter/releases/tag/v1.6.1)                                   | 1.6.0              | 1.6.1              |                                                           |
| [pg-hardstorage](https://github.com/cybertec-postgresql/pg_hardstorage/releases/tag/v1.7.0)               | 1.6.0              | 1.7.0              |                                                           |
| [pgext](https://github.com/pgsty/pgext/releases/tag/v1.7.1)                                               | 1.6.0              | 1.7.1              |                                                           |
| [pi-coding-agent](https://github.com/earendil-works/pi/releases/tag/v1.5.2)                               | —                  | 1.5.2              | 首次入库，含完整运行时                                    |
| [pig](https://github.com/pgsty/pig/releases/tag/v1.11.0)                                                  | 1.10.4             | 1.11.0             | 支持 Pigsty 4.6.0，内置 625 项扩展                        |
| [rainfrog](https://github.com/achristmascarl/rainfrog/releases/tag/v0.4.7)                                | 0.4.6              | 0.4.7              |                                                           |
| [rustfs](https://github.com/rustfs/rustfs/releases/tag/1.0.5)                                             | 1.0.4              | 1.0.5              |                                                           |
| [sabiql](https://github.com/riii111/sabiql/releases/tag/v3.0.3)                                           | 3.0.2              | 3.0.3              |                                                           |
| [sealos](https://github.com/labring/sealos/releases/tag/v5.1.1)                                           | 5.0.1              | 5.1.1              | 源码为 Sustainable Use License，RPM 标为 Apache 2.0       |
| [silo](https://github.com/pgsty/silo/releases/tag/RELEASE.2026-11-12T00-00-00Z)                           | 20261026000000.0.0 | 20261112000000.0.0 | 内置 Console 2.7.2                                        |
| [silo-console](https://github.com/pgsty/silo-console/releases/tag/v2.7.2)                                 | 2.7.0              | 2.7.2              | 配套 SILO 20261112                                        |
| [sow](https://github.com/pgsty/sow/releases/tag/v0.7.1)                                                   | 0.7.0              | 0.7.1              |                                                           |
| [stalwart](https://github.com/stalwartlabs/stalwart/releases/tag/v1.1.0)                                  | 1.0.3              | 1.1.0              |                                                           |
| [t3code](https://github.com/pingdotgg/t3code/releases/tag/v0.1.9)                                         | —                  | 0.1.9              | 已构建，待入库。RPM 复用官方 DEB 载荷                     |
| [timescaledb-tools](https://github.com/timescale/timescaledb-tune/releases/tag/v0.19.1)                   | 0.19.0             | 0.19.1             | tune 0.19.1，parallel-copy 0.13.2                         |
| [victoria-metrics](https://github.com/VictoriaMetrics/VictoriaMetrics/releases/tag/v1.156.0)              | 1.155.0            | 1.156.0            | 同步更新 victoria-metrics-cluster、vmutils                |
| [xray](https://github.com/XTLS/Xray-core/releases/tag/v26.11.9)                                           | 26.10.31           | 26.11.9            |                                                           |
{.wide .expand}

## 2026-11-09 {.update date="2026-11-09"}

合并 11 月 8 日、9 日扫描结果，并重新核对 PGEXT 与 SILO Console。16 个配方已完成构建与验证，共 62 个包（31 个 DEB、31 个 RPM）；除 Grafana 插件合集为 noarch 外，均覆盖 `amd64` / `arm64`，包与索引的签名及校验和均已验证通过。

| 名称                           | 原版本             | 新版本             | 备注                       |
|--------------------------------|--------------------|--------------------|----------------------------|
| barn                           | 1.0.0              | 1.1.0              | 上游原生包                 |
| claude                         | 2.1.318            | 2.1.319            | 双架构重打包               |
| code                           | 1.145.1            | 1.145.2            | 上游原生包                 |
| code-server                    | 4.145.0            | 4.145.2            | 上游原生包                 |
| grafana-plugins                | 13.2.3             | 13.3.0             | noarch；更新下列六个插件   |
| grafana-victorialogs-ds        | 0.33.1             | 0.34.0             | 双架构重打包               |
| mcli                           | 20261026000000.0.0 | 20261109000000.0.0 | 上游原生包                 |
| mtail                          | 3.4.19             | 3.4.20             | 双架构重打包               |
| pg-exporter                    | 1.5.0              | 1.6.0              | 双架构重打包               |
| pgext                          | —                  | 1.6.0              | 新增配方；前次扫描为 1.5.0 |
| pgschema                       | 1.13.4             | 1.14.1             | 双架构重打包               |
| pgstream                       | 1.5.0              | 1.6.0              | 固定提交源码构建           |
| rclone                         | 1.75.2             | 1.76.0             | 双架构重打包               |
| seaweedfs                      | 4.52               | 4.53               | 包版本为 4.53.0            |
| silo-console                   | 2.6.0              | 2.7.0              | 上游 Draft；本地验证       |
| sow                            | 0.6.1              | 0.7.0              | 双架构重打包               |
| marcusolsson-dynamictext-panel | 6.3.0              | 6.3.1              | grafana-plugins            |
| marcusolsson-json-datasource   | 1.4.3              | 1.4.4              | grafana-plugins            |
| volkovlabs-echarts-panel       | 7.2.5              | 7.3.0              | grafana-plugins            |
| volkovlabs-form-panel          | 6.3.5              | 6.3.6              | grafana-plugins            |
| volkovlabs-image-panel         | 7.3.3              | 7.3.4              | grafana-plugins            |
| volkovlabs-table-panel         | 3.6.8              | 3.6.9              | grafana-plugins            |
| nFPM                           | 2.43.1             | 2.48.0             | 构建工具；三平台缓存       |
| Zig                            | 0.15.2             | 0.17.1             | 仅下载；Linux 双架构       |
{.wide .expand}

[**PGEXT 1.6.0**](https://github.com/pgsty/pgext/releases/tag/v1.6.0) 已正式发布，覆盖前次扫描到的 1.5.0，并新增 `pgext` 原生包配方。SILO Console 2.7.0 在本次核对时仍为上游 Draft，公开 latest 为 2.6.0；本地采用经过 SHA256 校验的四个草稿附件，保留原生包字节，未发布该草稿。

[**PGStream 1.6.0**](https://github.com/xataio/pgstream/releases/tag/v1.6.0) 没有上游二进制附件，使用固定提交 `97d7ab464f0accf6cf1373b3c3f7b328debae4b9`、Go 1.27.3 与上游 `go.mod`/`go.sum` 构建，附带 `BUILDINFO`。Grafana 插件合集升级六个插件，其余八个插件文件保持一致。nFPM 升级为本次实际使用的 2.48.0；Zig 0.17.1 仅更新 Linux 双架构下载缓存。

## 2026-11-06 {.update date="2026-11-06"}

| 名称                       | 旧版本  | 新版本  | 备注                   |
| :------------------------- | :------ | :------ | :--------------------- |
| barn                       | 0.9.3   | 1.0.0   | 首个稳定版             |
| caddy                      | 2.11.7  | 2.11.9  | FastCGI 安全修复       |
| claude                     | 2.1.316 | 2.1.318 |                        |
| code                       | 1.143.1 | 1.145.1 |                        |
| code-server                | 4.144.0 | 4.145.0 |                        |
| codex                      | 0.166.0 | 0.167.0 |                        |
| crush                      | 0.99.0  | 0.100.0 |                        |
| dblab                      | 0.54.0  | 0.55.1  |                        |
| grafana-infinity-ds        | 4.1.5   | 4.1.6   | 安全与 gRPC 修复       |
| grafana-victoriametrics-ds | 0.26.1  | 1.0.1   | POST/WITH 与安全修复   |
| k3s                        | 1.37.1  | 1.37.2  | k3s1；2PGSTY           |
| k3s-images                 | 1.37.1  | 1.37.2  | 离线镜像；2PGSTY       |
| maddy                      | 0.9.6   | 0.9.7   | DMARC/IMAP 修复        |
| mcp-toolbox                | 1.15.0  | 1.16.0  | CGO；glibc 2.28        |
| opentofu                   | 1.13.2  | 1.13.9  | 状态持久化修复         |
| pgbackrest-exporter        | 0.24.0  | 0.25.0  | 源码构建               |
| pig                        | 1.10.3  | 1.10.4  | 626 扩展；分类别名修复 |
| prometheus                 | 3.15.1  | 3.16.0  | TLS/Remote Write 变更  |
| redis-exporter             | 1.96.0  | 1.97.0  | Redis 8 KEYSIZES       |
| seaweedfs                  | 4.51    | 4.52    | 包版本 4.52.0          |
| silo-console               | 2.5.1   | 2.6.0   | 用量扫描               |
| stalwart                   | 1.0.1   | 1.0.3   | OAuth 权限             |
| uv                         | 0.13.6  | 0.13.7  |                        |
| victoria-traces            | 0.12.1  | 0.13.0  | gRPC TLS 改为可选      |

## 2026-11-01 {.update date="2026-11-01"}

| 名称                | 旧版本    | 新版本    | 备注          |
| :------------------ | :-------- | :-------- | :------------ |
| alertmanager        | 0.34.1    | 0.34.2    |               |
| barn                | 0.9.1     | 0.9.3     | 预发布        |
| claude              | 2.1.311   | 2.1.316   |               |
| cloudflared         | 2026.10.4 | 2026.10.7 |               |
| code-server         | 4.143.1   | 4.144.0   |               |
| codex               | 0.164.0   | 0.166.0   |               |
| crush               | 0.98.2    | 0.99.0    |               |
| grafana             | 13.2.4    | 13.3.0    |               |
| grafana-infinity-ds | 4.1.3     | 4.1.5     |               |
| headscale           | 0.29.6    | 0.29.7    |               |
| hugo                | 0.168.0   | 0.169.0   |               |
| mtail               | 3.4.18    | 3.4.19    |               |
| nodejs              | 24.22.1   | 26.13.0   | 26 LTS        |
| opencode            | 1.19.4    | 1.19.5    |               |
| pg-hardstorage      | 1.5.0     | 1.6.0     |               |
| pgschema            | 1.13.3    | 1.13.4    |               |
| pig                 | 1.10.2    | 1.10.3    |               |
| stalwart            | 1.0.0     | 1.0.1     | 0.16.x 需迁移 |
| uv                  | 0.13.5    | 0.13.6    |               |
| vector              | 0.60.0    | 0.61.0    |               |
| xray                | 26.10.21  | 26.10.31  |               |

## 2026-10-27 {.update date="2026-10-27"}

| 名称                     | 旧版本             | 新版本             | 备注                         |
|:-------------------------|:-------------------|:-------------------|:-----------------------------|
| silo                     | 20261018000000.0.0 | 20261026000000.0.0 | S3 对象存储                  |
| silo-console             | —                  | 2.5.1              | 新增独立控制台               |
| kes                      | 20261018000000.0.0 | 20261026000000.0.0 | 密钥管理服务                 |
| mcli                     | 20261018000000.0.0 | 20261026000000.0.0 | S3 客户端                    |
| pig                      | 1.10.0             | 1.10.2             |                              |
| barn                     | 0.9.0              | 0.9.1              | 0.x 预发布                   |
| sow                      | 0.6.0              | 0.6.1              |                              |
| agentsview               | 0.45.0             | 0.46.1             |                              |
| blackbox-exporter        | 0.29.0             | 0.29.1             |                              |
| claude                   | 2.1.303            | 2.1.311            | 官方原生二进制               |
| cloudflared              | 2026.10.1          | 2026.10.4          |                              |
| code                     | 1.142.0            | 1.143.1            |                              |
| code-server              | 4.141.0            | 4.143.1            |                              |
| codex                    | 0.163.0            | 0.164.0            |                              |
| crush                    | 0.98.1             | 0.98.2             |                              |
| dblab                    | 0.53.0             | 0.54.0             |                              |
| duckdb                   | 1.5.6              | 2.0.0              |                              |
| etcd                     | 3.7.2              | 3.7.3              |                              |
| garage                   | 2.4.1              | 2.5.0              |                              |
| golang                   | 1.27.2             | 1.27.3             |                              |
| grafana-infinity-ds      | 4.1.1              | 4.1.3              |                              |
| headscale                | 0.29.5             | 0.29.6             |                              |
| juicefs                  | 1.4.1              | 1.4.2              |                              |
| kafka-exporter           | 1.10.0             | 1.11.0             |                              |
| logcli                   | 3.7.8              | 3.7.9              |                              |
| loki                     | 3.7.8              | 3.7.9              |                              |
| loki-canary              | 3.7.8              | 3.7.9              |                              |
| mcp-toolbox              | 1.14.0             | 1.15.0             | CGO；glibc 2.28              |
| mongodb-exporter         | 0.53.0             | 0.54.0             |                              |
| mtail                    | 3.4.17             | 3.4.18             |                              |
| mysqld-exporter          | 0.20.0             | 0.21.0             | 指标类型变更                 |
| nodejs                   | 24.22.0            | 24.22.1            | 24.x LTS 安全更新            |
| openbao                  | 2.7.1              | 2.7.2              |                              |
| opencode                 | 1.19.3             | 1.19.4             | Bun 安全修复                 |
| opentofu                 | 1.13.1             | 1.13.2             | 包名 tofu                    |
| pev2                     | 1.24.0             | 1.25.0             | noarch RPM / all DEB         |
| pg-exporter              | 1.4.1              | 1.5.0              |                              |
| pgbot                    | —                  | 0.9.0              | 新增；beta                   |
| pggo                     | —                  | 0.1.1              | 新增                         |
| pgsync                   | —                  | 0.1.1              | 新增；beta                   |
| pgterm                   | —                  | 0.4.0              | 新增；beta                   |
| postgrest                | 16.4               | 16.5               |                              |
| prometheus               | 3.15.0             | 3.15.1             |                              |
| promtail                 | 3.6.7              | 3.6.11             | 补齐 EOL 制品                |
| redis-exporter           | 1.94.0             | 1.96.0             |                              |
| rustfs                   | 1.0.3              | 1.0.4              |                              |
| sabiql                   | 3.0.1              | 3.0.2              |                              |
| seaweedfs                | 4.48               | 4.51               |                              |
| stalwart                 | 0.16.27            | 1.0.0              | 大版本更新                   |
| uv                       | 0.13.1             | 0.13.5             |                              |
| vector                   | 0.59.0             | 0.60.0             |                              |
| victoria-metrics         | 1.154.0            | 1.155.0            | 与 cluster、vmutils 同步更新 |
| victoria-metrics-cluster | 1.154.0            | 1.155.0            |                              |
| vmutils                  | 1.154.0            | 1.155.0            |                              |
| victoria-traces          | 0.12.0             | 0.12.1             |                              |
| xray                     | 26.3.27            | 26.10.21           | 安全更新                     |
{.wide .expand}




## 2026-10-19 {.update date="2026-10-19"}

| 名称                    | 旧版本             | 新版本             | 备注                                                                        |
|:------------------------|:-------------------|:-------------------|:----------------------------------------------------------------------------|
| barn                    | —                  | 0.9.0              | 新增；上游预发布；原生双架构 DEB/RPM；本地已入库，仓库 RPM 副本已签名       |
| claude                  | 2.1.301            | 2.1.303            | 官方校验值与双架构实际版本已核验；本地已入库                                |
| grafana-victorialogs-ds | 0.33.0             | 0.33.1             | 双架构；本地已入库                                                          |
| kes                     | —                  | 20261018000000.0.0 | 新增 PGSTY KES；原生双架构 DEB/RPM，保留原始字节与上游 RPM 签名；本地已入库 |
| mcli                    | 20260916000000.0.0 | 20261018000000.0.0 | 双架构；本地已入库                                                          |
| mtail                   | 3.4.16             | 3.4.17             | 双架构；本地已入库                                                          |
| opencode                | 1.19.2             | 1.19.3             | 双架构；本地已入库                                                          |
| pig                     | 1.9.0              | 1.10.0             | 双架构；本地已入库                                                          |
| rustfs                  | 1.0.1              | 1.0.3              | 双架构；本地已入库                                                          |
| silo                    | 20260916000000.0.0 | 20261018000000.0.0 | 正式发布；原生双架构 DEB/RPM，保留原始字节与上游 RPM 签名；本地已入库       |
| sow                     | 0.5.0              | 0.6.0              | 双架构；本地已入库                                                          |
| stalwart                | 0.16.26            | 0.16.27            | 双架构；本地已入库                                                          |
{.wide .expand}




## 2026-10-16 {.update date="2026-10-16"}

| 名称                    | 旧版本        | 新版本        | 备注                                                                                        |
|:------------------------|:--------------|:--------------|:--------------------------------------------------------------------------------------------|
| claude                  | 2.1.296       | 2.1.301       | 官方校验值与双架构实际版本已核验；本地已入库                                                |
| cloudflared             | 2026.10.0     | 2026.10.1     | 双架构；本地已入库                                                                          |
| code                    | 1.141.0       | 1.142.0       | 上游原生双架构 DEB/RPM；本地已入库，仓库 RPM 副本已签名                                     |
| codex                   | 0.162.1       | 0.163.0       | 双架构；本地已入库                                                                          |
| dblab                   | 0.52.1        | 0.53.0        | 双架构；本地已入库                                                                          |
| grafana                 | 13.2.3        | 13.2.4        | 上游原生双架构 DEB/RPM；本地已入库，仓库 RPM 副本已签名                                     |
| grafana-victorialogs-ds | 0.32.0        | 0.33.0        | 双架构；本地已入库                                                                          |
| headscale               | 0.29.4        | 0.29.5        | 双架构；本地已入库                                                                          |
| hugo                    | 0.167.0       | 0.168.0       | 双架构；本地已入库                                                                          |
| kafka                   | 4.3.1         | 4.4.0         | noarch RPM 与 all DEB；上游 SHA512 校验通过；本地已入库                                     |
| mtail                   | 3.4.15        | 3.4.16        | 双架构；本地已入库                                                                          |
| nodejs                  | 24.21.0       | 24.22.0       | 双架构；本地已入库                                                                          |
| opencode                | 1.18.35       | 1.19.2        | 双架构；本地已入库                                                                          |
| pgschema                | 1.13.1        | 1.13.3        | 双架构；本地已入库                                                                          |
| redis-exporter          | 1.93.0        | 1.94.0        | 双架构；本地已入库                                                                          |
| rust-toolchain          | 1.99.0        | 1.99.1        | 上游签名验证通过；双架构 ELF ABI 检查通过；本地已入库                                       |
| stalwart                | 0.16.25       | 0.16.26       | 双架构；本地已入库                                                                          |
| timescaledb-tools       | 0.19.0-1PGSTY | 0.19.0-2PGSTY | parallel-copy 0.13.0 → 0.13.1，Go 1.27.2 源码构建；tune 仍为 0.19.0；发行号递增；本地已入库 |
| uv                      | 0.13.0        | 0.13.1        | 双架构；本地已入库                                                                          |
| victoria-metrics        | 1.153.0       | 1.154.0       | 同步更新 victoria-metrics、victoria-metrics-cluster、vmutils；本地已入库                    |
{.wide .expand}




## 2026-10-11 {.update date="2026-10-11"}

| 名称                | 旧版本   | 新版本    | 备注                                      |
|:--------------------|:---------|:----------|:------------------------------------------|
| agentsview          | 0.44.0   | 0.45.0    | 双架构；本地已入库                        |
| blackbox-exporter   | 0.28.0   | 0.29.0    | 双架构；本地已入库                        |
| claude              | 2.1.289  | 2.1.296   | 双架构；本地已入库                        |
| cloudflared         | 2026.9.3 | 2026.10.0 | 双架构；本地已入库                        |
| code                | 1.140.0  | 1.141.0   | 上游 DEB/RPM；本地已入库                  |
| code-server         | 4.140.0  | 4.141.0   | 上游 DEB/RPM；本地已入库                  |
| codex               | 0.160.0  | 0.162.1   | 双架构；本地已入库                        |
| crush               | 0.97.1   | 0.98.1    | 双架构；本地已入库                        |
| dblab               | 0.51.0   | 0.52.1    | 双架构；本地已入库                        |
| golang              | 1.27.1   | 1.27.2    | 双架构；本地已入库                        |
| grafana-infinity-ds | 4.0.0    | 4.1.1     | 双架构；本地已入库                        |
| grafana-plugins     | 13.2.2   | 13.2.3    | noarch；JSON datasource 1.4.3；本地已入库 |
| jmx-exporter        | 1.6.0    | 1.7.0     | noarch；本地已入库                        |
| mcp-toolbox         | 1.13.1   | 1.14.0    | CGO 源码构建；glibc 2.28；本地已入库      |
| opencode            | 1.18.34  | 1.18.35   | 双架构；本地已入库                        |
| pig                 | 1.8.1    | 1.9.0     | 双架构；本地已入库                        |
| pushgateway         | 1.11.3   | 1.11.4    | 双架构；本地已入库                        |
| rclone              | 1.75.1   | 1.75.2    | 双架构；本地已入库                        |
| stalwart            | 0.16.24  | 0.16.25   | 双架构；本地已入库                        |
| uv                  | 0.12.23  | 0.13.0    | 双架构；本地已入库                        |
| vector              | 0.58.0   | 0.59.0    | 上游 DEB/RPM；本地已入库                  |
{.wide .expand}




## 2026-10-05 {.update date="2026-10-05"}

| 名称            | 旧版本  | 新版本  | 备注                                                                                          |
|-----------------|---------|---------|-----------------------------------------------------------------------------------------------|
| caddy           | 2.11.4  | 2.11.7  | 已校验并构建双架构 RPM/DEB                                                                    |
| claude          | 2.1.284 | 2.1.289 | 官方 manifest SHA256 与双架构实际版本已核验                                                   |
| code            | 1.139.1 | 1.140.0 | 官方原生双架构 DEB/RPM，保持原始字节                                                          |
| code-server     | 4.139.1 | 4.140.0 | 官方原生双架构 DEB/RPM，保持原始字节                                                          |
| codex           | 0.159.0 | 0.160.0 | 已校验并构建双架构 RPM/DEB                                                                    |
| crush           | 0.96.1  | 0.97.1  | 已校验并构建双架构 RPM/DEB                                                                    |
| grafana         | 13.2.2  | 13.2.3  | 官方原生双架构 DEB/RPM，保持原始字节                                                          |
| k3s             | 1.37.0  | 1.37.1  | 上游 v1.37.1+k3s1；stable 通道为 1.36.5+k3s1                                                  |
| k3s-images      | 1.37.0  | 1.37.1  | 双架构 air-gap 镜像与 K3s 同步，精确依赖已更新                                                |
| maddy           | 0.9.5   | 0.9.6   | 已校验并构建双架构 RPM/DEB                                                                    |
| mcp-toolbox     | 1.12.0  | 1.13.1  | Go 1.27.1 + CGO + Zig 0.15.2 双架构源码构建，glibc 2.28 目标；发行号 2PGSTY，保留仓库已有构建 |
| mtail           | 3.4.14  | 3.4.15  | 已校验并构建双架构 RPM/DEB                                                                    |
| openbao         | 2.7.0   | 2.7.1   | 官方原生双架构 DEB/RPM，保持原始字节                                                          |
| opencode        | 1.18.33 | 1.18.34 | 已校验并构建双架构 RPM/DEB                                                                    |
| opentofu        | 1.12.6  | 1.13.1  | 官方原生双架构 DEB/RPM，保持原始字节                                                          |
| pg-hardstorage  | 1.4.2   | 1.5.0   | 已校验并构建双架构 RPM/DEB                                                                    |
| redis-exporter  | 1.92.1  | 1.93.0  | 已校验并构建双架构 RPM/DEB                                                                    |
| rust-toolchain  | 1.98.1  | 1.99.0  | 官方签名验证；双架构 ELF ABI 检查通过                                                         |
| rustfs          | 1.0.0   | 1.0.1   | 已校验并构建双架构 RPM/DEB                                                                    |
| uv              | 0.12.20 | 0.12.23 | 已校验并构建双架构 RPM/DEB                                                                    |
| victoria-logs   | 1.52.0  | 1.53.0  | 同步升级 victoria-logs、vlogscli、vlagent 三个包                                              |
| victoria-traces | 0.11.1  | 0.12.0  | 已校验并构建双架构 RPM/DEB                                                                    |
{.wide .expand}




## 2026-09-29 {.update date="2026-09-29"}

| 名称             | 旧版本   | 新版本   | 备注                                                       |
|------------------|----------|----------|------------------------------------------------------------|
| agentsview       | 0.43.0   | 0.44.0   | 已校验并构建双架构 RPM/DEB                                 |
| cargo-pgrx-0193  | -        | 0.19.3   | 新增精确 0.19.3 版本槽，保留 0191/0192；EL8 双架构源码构建 |
| claude           | 2.1.278  | 2.1.284  | 8888 代理下载；官方 manifest SHA256 与双架构实际版本已核验 |
| cloudflared      | 2026.9.1 | 2026.9.3 | 已校验并构建双架构 RPM/DEB                                 |
| code             | 1.138.0  | 1.139.1  | 官方原生双架构 DEB/RPM，保持原始字节                       |
| code-server      | 4.137.0  | 4.139.1  | 官方原生双架构 DEB/RPM，保持原始字节                       |
| codex            | 0.155.1  | 0.159.0  | 已校验并构建双架构 RPM/DEB                                 |
| crush            | 0.95.0   | 0.96.1   | 已校验并构建双架构 RPM/DEB                                 |
| dblab            | 0.50.0   | 0.51.0   | 已校验并构建双架构 RPM/DEB                                 |
| duckdb           | 1.5.5    | 1.5.6    | 已校验并构建双架构 RPM/DEB                                 |
| etcd             | 3.7.1    | 3.7.2    | 已校验并构建双架构 RPM/DEB                                 |
| headscale        | 0.29.3   | 0.29.4   | 已校验并构建双架构 RPM/DEB                                 |
| hugo             | 0.166.0  | 0.167.0  | 已校验并构建双架构 RPM/DEB                                 |
| mtail            | 3.4.12   | 3.4.14   | 已校验并构建双架构 RPM/DEB                                 |
| openbao          | 2.6.2    | 2.7.0    | 官方原生双架构 DEB/RPM，保持原始字节                       |
| opencode         | 1.18.31  | 1.18.33  | 已校验并构建双架构 RPM/DEB                                 |
| pgschema         | 1.13.0   | 1.13.1   | 已校验并构建双架构 RPM/DEB                                 |
| postgrest        | 16.3     | 16.4     | 已校验并构建双架构 RPM/DEB                                 |
| prometheus       | 3.14.0   | 3.15.0   | 已校验并构建双架构 RPM/DEB                                 |
| rainfrog         | 0.4.5    | 0.4.6    | 已校验并构建双架构 RPM/DEB                                 |
| redis-exporter   | 1.91.1   | 1.92.1   | 已校验并构建双架构 RPM/DEB                                 |
| seaweedfs        | 4.47     | 4.48     | 已校验并构建双架构 RPM/DEB                                 |
| sow              | 0.4.0    | 0.5.0    | 现有 0.3/0.4 Managed workspace 升级需显式迁移              |
| stalwart         | 0.16.22  | 0.16.24  | 已校验并构建双架构 RPM/DEB                                 |
| tailcat          | 0.6.0    | 0.7.0    | 已校验并构建双架构 RPM/DEB                                 |
| uv               | 0.12.17  | 0.12.20  | 已校验并构建双架构 RPM/DEB                                 |
| victoria-metrics | 1.152.0  | 1.153.0  | 同步升级单机、集群与 vmutils 三个包                        |
{.wide .expand}




## 2026-09-19 {.update date="2026-09-19"}

| 名称                       | 旧版本             | 新版本             | 备注                                                         |
|----------------------------|--------------------|--------------------|--------------------------------------------------------------|
| agentsview                 | 0.41.1             | 0.43.0             | 已校验并构建双架构 RPM/DEB                                   |
| alertmanager               | 0.34.0             | 0.34.1             | 已校验并构建双架构 RPM/DEB                                   |
| cargo-pgrx-0192            | -                  | 0.19.2             | 新增独立 0.19.2 版本槽，保留 0191；EL8 原生构建              |
| claude                     | 2.1.252            | 2.1.278            | 通过 8118 下载，官方 manifest 校验；两种 Linux 架构实测版本  |
| cloudflared                | 2026.8.3           | 2026.9.1           | 已校验并构建双架构 RPM/DEB                                   |
| code                       | 1.135.0            | 1.138.0            | 官方原生双架构 DEB/RPM，保持原始字节                         |
| code-server                | 4.135.0            | 4.137.0            | 官方原生双架构 DEB/RPM，保持原始字节                         |
| codex                      | 0.152.0            | 0.155.1            | 已校验并构建双架构 RPM/DEB                                   |
| crush                      | 0.92.0             | 0.95.0             | 已校验并构建双架构 RPM/DEB                                   |
| dblab                      | 0.49.0             | 0.50.0             | 已校验并构建双架构 RPM/DEB                                   |
| garage                     | 2.3.0              | 2.4.1              | 已校验并构建双架构 RPM/DEB                                   |
| golang                     | 1.27.0             | 1.27.1             | 已校验并构建双架构 RPM/DEB                                   |
| grafana                    | 13.2.0             | 13.2.2             | 官方原生双架构 DEB/RPM，保持原始字节                         |
| grafana-plugins            | 13.0.0             | 13.2.2             | 人工合集更新 10 个插件，保留另外 4 个；已核验官方 ZIP SHA256 |
| grafana-victorialogs-ds    | 0.31.0             | 0.32.0             | 已校验并构建双架构 RPM/DEB                                   |
| grafana-victoriametrics-ds | 0.25.2             | 0.26.1             | 已校验并构建双架构 RPM/DEB                                   |
| hugo                       | 0.165.0            | 0.166.0            | 已校验并构建双架构 RPM/DEB                                   |
| k3s                        | 1.36.4             | 1.37.0             | 上游 v1.37.0+k3s1；与镜像包同步更新；stable 通道仍为 1.36.4  |
| k3s-images                 | 1.36.4             | 1.37.0             | 精确匹配 v1.37.0+k3s1 的双架构 air-gap 镜像                  |
| kafka-exporter             | 1.9.0              | 1.10.0             | 已校验并构建双架构 RPM/DEB                                   |
| logcli                     | 3.7.7              | 3.7.8              | 已校验并构建双架构 RPM/DEB                                   |
| loki                       | 3.7.7              | 3.7.8              | 已校验并构建双架构 RPM/DEB                                   |
| loki-canary                | 3.7.7              | 3.7.8              | 已校验并构建双架构 RPM/DEB                                   |
| mcli                       | 20260901000000.0.0 | 20260916000000.0.0 | 对应 RELEASE.2026-09-16T00-00-00Z                            |
| mcp-toolbox                | 1.8.0              | 1.12.0             | 新增本仓库缓存打包配方；双架构 CGO 源码构建，glibc 2.28      |
| mtail                      | 3.4.10             | 3.4.12             | 已校验并构建双架构 RPM/DEB                                   |
| nodejs                     | 24.20.0            | 24.21.0            | Node.js 24 LTS                                               |
| opencode                   | 1.18.25            | 1.18.31            | 已校验并构建双架构 RPM/DEB                                   |
| pev2                       | 1.23.0             | 1.24.0             | 已校验并构建 noarch RPM/DEB                                  |
| pg-hardstorage             | 1.3.4              | 1.4.2              | 已校验并构建双架构 RPM/DEB                                   |
| pgschema                   | 1.12.5             | 1.13.0             | 已校验并构建双架构 RPM/DEB                                   |
| pgstream                   | 1.4.1              | 1.5.0              | 已校验并构建双架构 RPM/DEB                                   |
| pig                        | 1.8.0              | 1.8.1              | 已校验并构建双架构 RPM/DEB                                   |
| postgrest                  | 16.2               | 16.3               | 已校验并构建双架构 RPM/DEB                                   |
| rclone                     | 1.75.0             | 1.75.1             | 已校验并构建双架构 RPM/DEB                                   |
| redis-exporter             | 1.90.0             | 1.91.1             | 已校验并构建双架构 RPM/DEB                                   |
| rust-toolchain             | 1.97.1             | 1.98.1             | 官方签名校验、双架构 ELF ABI 检查                            |
| rustfs                     | 1.0.0-rc.4         | 1.0.0              | 从 rc.4 升至 1.0.0 正式版，移除 rc 打包标记                  |
| sabiql                     | 2.0.1              | 3.0.1              | 新增 MySQL 支持；连接 MySQL 需 Oracle MySQL CLI 8.4          |
| seaweedfs                  | 4.45               | 4.47               | 已校验并构建双架构 RPM/DEB                                   |
| silo                       | 20260806000000.0.0 | 20260916000000.0.0 | 官方原生双架构 RPM/DEB；安全与正确性修复版本                 |
| stalwart                   | 0.16.20            | 0.16.22            | 已校验并构建双架构 RPM/DEB                                   |
| tailcat                    | 0.4.0              | 0.6.0              | 已校验并构建双架构 RPM/DEB                                   |
| uv                         | 0.12.8             | 0.12.17            | 已校验并构建双架构 RPM/DEB                                   |
| victoria-metrics           | 1.151.0            | 1.152.0            | 同步构建单机、集群和 vmutils 三个软件包                      |
| victoria-traces            | 0.10.0             | 0.11.1             | 已校验并构建双架构 RPM/DEB                                   |
{.wide .expand}




## 2026-09-01 {.update date="2026-09-01"}

| 名称               | 旧值                              | 新值               | 备注                                               |
|:-------------------|:----------------------------------|:-------------------|:---------------------------------------------------|
| `claude`           | 2.1.241                           | 2.1.252            | 通过代理下载并按官方清单核验，已构建双架构 RPM/DEB |
| `cloudflared`      | 2026.8.2                          | 2026.8.3           | 已核验裸二进制并重打包双架构 RPM/DEB               |
| `code`             | 1.134.0                           | 1.135.0            | 官方原生 DEB/RPM 保持逐字节不变                    |
| `code-server`      | 4.133.0                           | 4.135.0            | 官方原生 DEB/RPM 已固定校验和                      |
| `codex`            | 0.149.0                           | 0.152.0            | 稳定标签 `rust-v0.152.0`，已构建双架构 RPM/DEB     |
| `crush`            | 0.91.0                            | 0.92.0             | 官方 tarball 重打包并保留许可证文件                |
| `dblab`            | 0.48.1                            | 0.49.0             | 已核验上游制品并构建双架构 RPM/DEB                 |
| `k3s`              | 1.36.3                            | 1.36.4             | 上游 `v1.36.4+k3s1`，已构建双架构 RPM/DEB          |
| `k3s-images`       | 1.36.3                            | 1.36.4             | 已构建精确匹配的双架构 air-gap 镜像包              |
| `logcli`           | 3.7.6                             | 3.7.7              | 已构建双架构 RPM/DEB                               |
| `loki`             | 3.7.6                             | 3.7.7              | 已构建双架构 RPM/DEB                               |
| `loki-canary`      | 3.7.6                             | 3.7.7              | 已构建双架构 RPM/DEB                               |
| `mcli`             | 20260806000000.0.0                | 20260901000000.0.0 | pgsty 分支发布制品重打包为 `1PGSTY` RPM/DEB        |
| `mtail`            | 3.4.9                             | 3.4.10             | 已构建双架构 RPM/DEB                               |
| `nodejs`           | 24.19.0                           | 24.20.0            | 已核验 Node.js 24 LTS 归档并重建                   |
| `opencode`         | 1.18.21                           | 1.18.25            | 已构建双架构 RPM/DEB                               |
| `pg-hardstorage`   | 1.2.4                             | 1.3.4              | 已核验静态二进制并重打包为 `1PGSTY` RPM/DEB        |
| `pg-timetable`     | 7.0.0                             | 7.1.0              | 已构建双架构 RPM/DEB                               |
| `pgschema`         | 1.12.4                            | 1.12.5             | 已核验裸二进制并重打包为 `1PGSTY` RPM/DEB          |
| `rainfrog`         | 0.4.4                             | 0.4.5              | 已构建双架构 RPM/DEB                               |
| `redis-exporter`   | 1.89.0                            | 1.90.0             | 已构建双架构 RPM/DEB                               |
| `rustfs`           | 1.0.0-rc.3                        | 1.0.0-rc.4         | 最新非 preview 预发布版，包版本为 `1.0.0~rc4`      |
| `seaweedfs`        | 4.44                              | 4.45               | 已构建双架构 RPM/DEB                               |
| `sow`              | 0.3.0                             | 0.4.0              | 已构建双架构 RPM/DEB                               |
| `sql-studio`       | 0.1.51                            | 0.1.53             | 已构建双架构 RPM/DEB                               |
| `stalwart`         | 0.16.18                           | 0.16.20            | 已构建双架构 RPM/DEB                               |
| `tailcat`          | 0.0.0-20260830010511-7c2a6ea60429 | 0.4.0              | 官方发布 tarball 替代固定源码快照                  |
| `uv`               | 0.12.5                            | 0.12.8             | 已构建双架构 RPM/DEB                               |
| `vector`           | 0.57.0                            | 0.58.0             | 官方原生 DEB/RPM 保持逐字节不变                    |
| `victoria-metrics` | 1.150.0                           | 1.151.0            | 已构建单机、集群与 vmutils 双架构软件包            |
{.wide .expand}




## 2026-08-30 {.update date="2026-08-30"}

| 名称      | 旧值 | 新值                              | 备注                                                              |
|:----------|:-----|:----------------------------------|:------------------------------------------------------------------|
| `tailcat` | -    | 0.0.0-20260830010511-7c2a6ea60429 | 上游尚无标签；固定源码提交与离线 vendor，已构建双架构静态 RPM/DEB |
{.wide .expand}




## 2026-08-24 {.update date="2026-08-24"}

| 名称                  | 旧值       | 新值       | 备注                                               |
|:----------------------|:-----------|:-----------|:---------------------------------------------------|
| `agentsview`          | 0.40.1     | 0.41.1     | 已核验上游制品并构建双架构 RPM/DEB                 |
| `alertmanager`        | 0.33.1     | 0.34.0     | 已核验上游制品并构建双架构 RPM/DEB                 |
| `claude`              | 2.1.227    | 2.1.241    | 通过代理下载并按官方清单核验，已构建双架构 RPM/DEB |
| `cloudflared`         | 2026.7.3   | 2026.8.2   | 已核验裸二进制并重打包双架构 RPM/DEB               |
| `code`                | 1.133.0    | 1.134.0    | 官方原生 DEB/RPM 保持逐字节不变                    |
| `code-server`         | 4.132.0    | 4.133.0    | 官方原生 DEB/RPM 已固定校验和                      |
| `codex`               | 0.147.0    | 0.149.0    | 稳定标签 `rust-v0.149.0`，已构建双架构 RPM/DEB     |
| `crush`               | 0.88.1     | 0.91.0     | 官方 tarball 重打包并保留许可证文件                |
| `dblab`               | 0.47.4     | 0.48.1     | 已核验上游制品并构建双架构 RPM/DEB                 |
| `golang`              | 1.26.5     | 1.27.0     | 已核验官方稳定工具链归档并重建                     |
| `grafana`             | 13.1.3     | 13.2.0     | 官方 OSS 原生 DEB/RPM 保持逐字节不变               |
| `grafana-infinity-ds` | 3.11.3     | 4.0.0      | 已构建双架构插件 RPM/DEB                           |
| `hugo`                | 0.164.0    | 0.165.0    | 已构建 extended 双架构 RPM/DEB                     |
| `mongodb-exporter`    | 0.52.0     | 0.53.0     | 已构建双架构 RPM/DEB                               |
| `mtail`               | 3.4.7      | 3.4.9      | 已构建双架构 RPM/DEB                               |
| `mysqld-exporter`     | 0.19.0     | 0.20.0     | 已构建双架构 RPM/DEB                               |
| `nginx-exporter`      | 1.5.1      | 1.5.3      | 已构建双架构 RPM/DEB                               |
| `opencode`            | 1.18.16    | 1.18.21    | 已构建双架构 RPM/DEB                               |
| `openbao`             | -          | 2.6.2      | 新增官方原生双架构 DEB/RPM 校验和固定配方          |
| `opentofu`            | -          | 1.12.6     | 新增官方原生双架构 DEB/RPM 校验和固定配方          |
| `pg-hardstorage`      | 1.2.1      | 1.2.4      | 已核验静态二进制并重打包为 `1PGSTY` RPM/DEB        |
| `pgschema`            | 1.12.2     | 1.12.4     | 已核验裸二进制并重打包为 `1PGSTY` RPM/DEB          |
| `pgstream`            | 1.3.1      | 1.4.1      | 已构建双架构 RPM/DEB                               |
| `pig`                 | 1.7.0      | 1.8.0      | 已构建双架构 RPM/DEB                               |
| `postgrest`           | 16.1       | 16.2       | 双架构静态 RPM/DEB；最低支持 PostgreSQL 14         |
| `prometheus`          | 3.13.2     | 3.14.0     | 已构建双架构 RPM/DEB                               |
| `rainfrog`            | 0.4.3      | 0.4.4      | 已构建双架构 RPM/DEB                               |
| `rustfs`              | 1.0.0-rc.1 | 1.0.0-rc.3 | 已核验预发布制品，包版本为 `1.0.0~rc3-1PGSTY`      |
| `sabiql`              | 1.15.1     | 2.0.1      | 已构建双架构 RPM/DEB                               |
| `seaweedfs`           | 4.41       | 4.44       | 已构建双架构 RPM/DEB                               |
| `stalwart`            | 0.16.17    | 0.16.18    | 已构建双架构 RPM/DEB                               |
| `uv`                  | 0.12.3     | 0.12.5     | 已构建双架构 RPM/DEB                               |
| `v2ray`               | 5.52.0     | 5.53.0     | 已构建双架构 RPM/DEB                               |
| `victoria-metrics`    | 1.149.0    | 1.150.0    | 已构建单机、集群与 vmutils 双架构软件包            |
{.wide .expand}




## 2026-08-12 {.update date="2026-08-12"}

| 名称                  | 旧值    | 新值    | 备注                                               |
|:----------------------|:--------|:--------|:---------------------------------------------------|
| `claude`              | 2.1.226 | 2.1.227 | 通过代理下载并按官方清单核验，已构建双架构 RPM/DEB |
| `code-server`         | 4.131.0 | 4.132.0 | 官方双架构 RPM/DEB 已下载并核验                    |
| `grafana-infinity-ds` | 3.11.2  | 3.11.3  | 已构建双架构 RPM/DEB                               |
| `mtail`               | 3.4.6   | 3.4.7   | 已构建双架构 RPM/DEB                               |
| `opencode`            | 1.18.15 | 1.18.16 | 已构建双架构 RPM/DEB                               |
| `pg-hardstorage`      | 1.1.1   | 1.2.1   | 官方双架构 RPM/DEB 已下载并核验                    |
| `pig`                 | 1.6.1   | 1.7.0   | 官方双架构 RPM/DEB 已下载并核验                    |
| `postgrest`           | 16.0    | 16.1    | 双架构静态制品；最低支持 PostgreSQL 14             |
| `redis-exporter`      | 1.88.0  | 1.89.0  | 已构建双架构 RPM/DEB                               |
| `sow`                 | 0.2.0   | 0.3.0   | 官方双架构 RPM/DEB 已下载并核验                    |
| `stalwart`            | 0.16.16 | 0.16.17 | 已构建双架构 RPM/DEB                               |
{.wide .expand}




## 2026-08-08 {.update date="2026-08-08"}

| 名称        | 旧值      | 新值      | 备注                                               |
|:------------|:----------|:----------|:---------------------------------------------------|
| `claude`    | 2.1.223   | 2.1.226   | 通过代理下载并按官方清单核验，已构建双架构 RPM/DEB |
| `codex`     | 0.146.1   | 0.147.0   | 稳定发布标签 `rust-v0.147.0`，已构建双架构 RPM/DEB |
| `crush`     | 0.88.0    | 0.88.1    | 由官方 tarball 合规重打包为 `1PGSTY`，内含许可证   |
| `grafana`   | 13.1.2    | 13.1.3    | 官方双架构 RPM/DEB 成品                            |
| `opencode`  | 1.18.14   | 1.18.15   | 已构建双架构 RPM/DEB                               |
| `postgrest` | 14.16     | 16.0      | 双架构静态制品；最低支持 PostgreSQL 14             |
| `rainfrog`  | 0.4.2     | 0.4.3     | 已构建双架构 RPM/DEB                               |
| `rustfs`    | 1.0.0-b12 | 1.0.0-rc1 | 上游 `rc.1-preview.1`；已构建双架构 RPM/DEB        |
| `uv`        | 0.12.2    | 0.12.3    | 已构建双架构 RPM/DEB                               |
{.wide .expand}




## 2026-08-07 {.update date="2026-08-07"}

| 名称                      | 旧值                 | 新值           | 备注                                            |
|:--------------------------|:---------------------|:---------------|:------------------------------------------------|
| `claude`                  | 2.1.222              | 2.1.223        | 通过代理下载并按官方清单核验，已构建            |
| `codex`                   | 0.146.0              | 0.146.1        | 稳定发布标签 `rust-v0.146.1`，已构建            |
| `code`                    | 1.131.0              | 1.132.0        | 官方双架构 RPM/DEB 已下载并核验                 |
| `dblab`                   | 0.47.2               | 0.47.4         | 已构建双架构 RPM/DEB                            |
| `grafana-infinity-ds`     | 3.11.1               | 3.11.2         | 已构建双架构 RPM/DEB                            |
| `grafana-victorialogs-ds` | 0.30.1               | 0.31.0         | 已构建双架构 RPM/DEB                            |
| `k3s`                     | 1.36.2               | 1.36.3         | 官方稳定通道 `v1.36.3+k3s1`，已构建             |
| `k3s-images`              | 1.36.2               | 1.36.3         | 与 k3s 精确匹配的双架构离线镜像包，已构建       |
| `mcli`                    | 20260804000000       | 20260806000000 | pgsty 分支官方双架构 RPM/DEB 已下载并核验       |
| `opencode`                | 1.18.13              | 1.18.14        | 已构建双架构 RPM/DEB                            |
| `pgschema`                | 1.12.1               | 1.12.2         | 官方双架构 RPM/DEB 已下载并核验                 |
| `seaweedfs`               | 4.40                 | 4.41           | 已构建双架构 RPM/DEB                            |
| `silo`                    | minio 20260804000000 | 20260806000000 | 正式替换 minio；官方双架构 RPM/DEB 已核验       |
| `uv`                      | 0.12.1               | 0.12.2         | 已构建双架构 RPM/DEB                            |
| `victoria-metrics`        | 1.148.0              | 1.149.0        | 主包、cluster 与 vmutils 均已构建双架构 RPM/DEB |
{.wide .expand}




本轮同时按当前版本 `2.7.0` 重新构建了 `ferretdb2` 双架构 RPM/DEB。`silo` 已正式替换 `minio`，并与 `mcli` 一并纳入 Infra 仓库。


## 2026-08-05 {.update date="2026-08-05"}

| 名称                  | 旧值           | 新值           | 备注                                     |
|:----------------------|:---------------|:---------------|:-----------------------------------------|
| `agentsview`          | 0.39.0         | 0.40.1         | 已构建双架构 RPM/DEB                     |
| `claude`              | 2.1.220        | 2.1.222        | 通过代理下载并按官方清单核验，已构建     |
| `code-server`         | 4.130.0        | 4.131.0        | 官方成品已下载并核验                     |
| `crush`               | 0.87.0         | 0.88.0         | 仅更新官方链接；再分发仍受许可证条款阻塞 |
| `grafana`             | 13.1.1         | 13.1.2         | 官方成品已下载并核验；含安全修复         |
| `juicefs`             | 1.4.0          | 1.4.1          | 已构建双架构 RPM/DEB                     |
| `mcli`                | 20260417000000 | 20260804000000 | pgsty 分支官方成品已下载并核验           |
| `minio`               | 20260618000000 | 20260804000000 | pgsty 分支官方成品已下载并核验           |
| `mongodb-exporter`    | 0.51.0         | 0.52.0         | 已构建双架构 RPM/DEB                     |
| `mtail`               | 3.0.8          | 3.4.6          | 已构建双架构 RPM/DEB                     |
| `nodejs`              | 24.18.1        | 24.19.0        | Node.js 24.x LTS；已构建                 |
| `opencode`            | 1.18.9         | 1.18.13        | 已构建双架构 RPM/DEB                     |
| `pg-hardstorage`      | 1.0.17         | 1.1.1          | 官方成品已下载并核验                     |
| `pgbackrest-exporter` | 0.23.0         | 0.24.0         | 已构建双架构 RPM/DEB                     |
| `pgstream`            | 1.2.5          | 1.3.1          | 已构建双架构 RPM/DEB                     |
| `rclone`              | 1.74.4         | 1.75.0         | 官方成品已下载并核验                     |
| `rustfs`              | 1.0.0-b11      | 1.0.0-b12      | Beta 版本线；已构建双架构 RPM/DEB        |
| `stalwart`            | 0.16.15        | 0.16.16        | 已构建双架构 RPM/DEB                     |
| `uv`                  | 0.12.0         | 0.12.1         | 已构建双架构 RPM/DEB                     |
| `vray`                | 5.51.2         | 5.52.0         | 最新稳定版；已构建双架构 RPM/DEB         |
| `xray`                | 26.3.27        | 26.7.28        | 最新日期版本；已构建双架构 RPM/DEB       |
| `prometheus`          | 3.13.1         | 3.13.2         | 安全与稳定性修复                         |
| `pig`                 | 1.6.0          | 1.6.1          | 扩展目录刷新                             |
{.wide .expand}




## 2026-07-30 {.update date="2026-07-30"}

| 名称              | 旧值          | 新值          | 备注                                    |
|:------------------|:--------------|:--------------|:----------------------------------------|
| `agentsview`      | 0.38.1        | 0.39.0        |                                         |
| `claude`          | 2.1.218       | 2.1.220       |                                         |
| `cloudflared`     | 2026.7.2      | 2026.7.3      |                                         |
| `code`            | 1.130.0       | 1.131.0       |                                         |
| `code-server`     | 4.129.0       | 4.130.0       |                                         |
| `codex`           | 0.145.0       | 0.146.0       | 发布标签 `rust-v0.146.0`                |
| `crush`           | 0.86.0        | 0.87.0        |                                         |
| `dblab`           | 0.46.0        | 0.47.2        |                                         |
| `etcd`            | 3.7.0         | 3.7.1         |                                         |
| `genai-toolbox`   | 1.7.0         | 1.8.0         | 源码构建；已验证 Rocky 8/9 与 Debian 12 |
| `headscale`       | 0.29.2        | 0.29.3        |                                         |
| `nodejs`          | 24.18.0       | 24.18.1       | 安全更新                                |
| `opencode`        | 1.18.4        | 1.18.9        |                                         |
| `pg-exporter`     | 1.4.0         | 1.4.1         | 官方发布成品                            |
| `pg-hardstorage`  | 1.0.13        | 1.0.17        |                                         |
| `pgschema`        | 1.12.0        | 1.12.1        |                                         |
| `pgstream`        | 1.2.2         | 1.2.5         |                                         |
| `pig`             | 1.5.1         | 1.6.0         |                                         |
| `postgrest`       | 14.15         | 14.16         |                                         |
| `rainfrog`        | 0.3.20        | 0.4.2         |                                         |
| `redis-exporter`  | 1.87.0        | 1.88.0        |                                         |
| `rustfs`          | 1.0.0-beta.10 | 1.0.0-beta.11 | 排除 preview 版本                       |
| `stalwart`        | 0.16.14       | 0.16.15       |                                         |
| `uv`              | 0.11.31       | 0.12.0        |                                         |
| `victoria-traces` | 0.9.4         | 0.10.0        |                                         |
{.wide .expand}




## 2026-07-23 {.update date="2026-07-23"}

| 名称                      | 旧值    | 新值    | 备注                               |
|:--------------------------|:--------|:--------|:-----------------------------------|
| `claude`                  | 2.1.215 | 2.1.218 | 通过 8118 代理下载并按官方清单核验 |
| `codex`                   | 0.144.6 | 0.145.0 | 发布标签 `rust-v0.145.0`           |
| `dblab`                   | 0.44.1  | 0.46.0  |                                    |
| `duckdb`                  | 1.5.4   | 1.5.5   |                                    |
| `grafana-infinity-ds`     | 3.8.0   | 3.11.1  |                                    |
| `grafana-victorialogs-ds` | 0.30.0  | 0.30.1  |                                    |
| `opencode`                | 1.18.3  | 1.18.4  |                                    |
| `pg-timetable`            | 6.3.0   | 7.0.0   | 主版本更新                         |
| `pgstream`                | 1.2.0   | 1.2.2   |                                    |
| `stalwart`                | 0.16.13 | 0.16.14 |                                    |
| `uv`                      | 0.11.29 | 0.11.31 |                                    |
| `grafana`                 | 13.1.0  | 13.1.1  | 直链构建产物更新                   |
| `pg-hardstorage`          | 1.0.12  | 1.0.13  | 直链构建产物更新                   |
| `crush`                   | 0.85.0  | 0.86.0  | 直链构建产物更新                   |
| `code`                    | 1.129.1 | 1.130.0 | 直链构建产物更新                   |
{.wide .expand}




## 2026-07-20 {.update date="2026-07-20"}

下划线式命名的 `xxx_exporter` rpm 包现在重命名为 `xxx-exporter`，从而与 DEB 包保持一致。

| 名称                       | 旧值     | 新值      | 备注                                             |
|:---------------------------|:---------|:----------|:-------------------------------------------------|
| `pg-exporter`              | 1.3.0    | 1.4.0     | 改为从上游 Linux tarball 重新打包                |
| `victoria-metrics`         | 1.147.0  | 1.148.0   | VictoriaMetrics 主包                             |
| `victoria-metrics-cluster` | 1.147.0  | 1.148.0   | VictoriaMetrics 配套组件                         |
| `vmutils`                  | 1.147.0  | 1.148.0   | VictoriaMetrics 配套组件                         |
| `victoria-logs`            | 1.51.0   | 1.52.0    | VictoriaLogs 主包                                |
| `vlogscli`                 | 1.51.0   | 1.52.0    | VictoriaLogs 配套组件                            |
| `vlagent`                  | 1.51.0   | 1.52.0    | VictoriaLogs 配套组件                            |
| `grafana-victorialogs-ds`  | 0.29.0   | 0.30.0    |                                                  |
| `seaweedfs`                | 4.39     | 4.40      |                                                  |
| `rustfs`                   | 1.0.0-b9 | 1.0.0-b10 | 预发布版本线；排除 preview 版本                  |
| `sabiql`                   | 1.14.0   | 1.15.1    |                                                  |
| `timescaledb-tools`        | 0.19.0-1 | 0.19.0-2  | 内含 timescaledb-parallel-copy 0.13.0            |
| `claude`                   | 2.1.211  | 2.1.215   | 通过 8118 代理下载并核验                         |
| `codex`                    | 0.144.4  | 0.144.6   | 发布标签 `rust-v0.144.6`                         |
| `genai-toolbox`            | 1.6.0    | 1.7.0     | 使用官方 GCS 二进制与 arm64 容器产物进行外部构建 |
| `opencode`                 | 1.18.2   | 1.18.3    |                                                  |
| `pg-hardstorage`           | 1.0.10   | 1.0.12    | 直链构建产物更新                                 |
| `code`                     | 1.129.0  | 1.129.1   | 直链构建产物更新                                 |
| `code-server`              | 4.128.0  | 4.129.0   | 直链构建产物更新                                 |
| `pev2`                     | 1.22.0   | 1.23.0    | noarch 软件包                                    |
| `k3s`                      | -        | 1.36.2    | 上游 `v1.36.2+k3s1`，支持 amd64 与 arm64         |
| `k3s-images`               | -        | 1.36.2    | 与二进制精确匹配的系统镜像包，支持双架构         |
{.wide .expand}




## 2026-07-16 {.update date="2026-07-16"}

| 名称             | 旧版本   | 新版本   | 备注                     |
|:-----------------|:---------|:---------|:-------------------------|
| `jmx-exporter`   | -        | 1.6.0    | 新增 noarch 软件包       |
| `node_exporter`  | 1.11.1   | 1.12.1   |                          |
| `redis_exporter` | 1.86.0   | 1.87.0   |                          |
| `etcd`           | 3.6.13   | 3.7.0    |                          |
| `dblab`          | 0.43.0   | 0.44.1   |                          |
| `pgstream`       | 1.1.1    | 1.2.0    |                          |
| `rainfrog`       | 0.3.19   | 0.3.20   |                          |
| `rustfs`         | 1.0.0-b8 | 1.0.0-b9 | 预发布版本线             |
| `agentsview`     | 0.37.5   | 0.38.1   |                          |
| `claude`         | 2.1.206  | 2.1.211  | 通过 8118 代理下载并核验 |
| `codex`          | 0.144.1  | 0.144.4  | 发布标签 `rust-v0.144.4` |
| `stalwart`       | 0.16.12  | 0.16.13  |                          |
| `npgsqlrest`     | 3.20.0   | 3.21.0   |                          |
| `postgrest`      | 14.14    | 14.15    |                          |
| `opencode`       | 1.17.18  | 1.18.2   |                          |
| `uv`             | 0.11.28  | 0.11.29  |                          |
| `vector`         | 0.56.0   | 0.57.0   | 直链构建产物更新         |
| `pg-hardstorage` | 1.0.8    | 1.0.10   | 直链构建产物更新         |
| `crush`          | 0.84.0   | 0.85.0   | 直链构建产物更新         |
| `code`           | 1.128.0  | 1.129.0  | 直链构建产物更新         |
| `code-server`    | 4.127.0  | 4.128.0  | 直链构建产物更新         |
| `cloudflared`    | 2026.7.1 | 2026.7.2 | 直链构建产物更新         |
{.wide .expand}




## 2026-07-10 {.update date="2026-07-10"}

| 名称          | 旧版本   | 新版本   | 备注                     |
|:--------------|:---------|:---------|:-------------------------|
| `prometheus`  | 3.13.0   | 3.13.1   |                          |
| `seaweedfs`   | 4.38     | 4.39     |                          |
| `agentsview`  | 0.36.1   | 0.37.5   |                          |
| `claude`      | 2.1.204  | 2.1.206  | 通过 8118 代理下载并核验 |
| `codex`       | 0.143.0  | 0.144.1  | 发布标签 `rust-v0.144.1` |
| `npgsqlrest`  | 3.19.0   | 3.20.0   |                          |
| `opencode`    | 1.17.15  | 1.17.18  |                          |
| `crush`       | 0.82.0   | 0.84.0   | 直链构建产物更新         |
| `rclone`      | 1.74.3   | 1.74.4   | 直链构建产物更新         |
| `cloudflared` | 2026.6.1 | 2026.7.1 | 直链构建产物更新         |
{.wide .expand}




## 2026-07-08 {.update date="2026-07-08"}

| 名称                         | 旧版本  | 新版本  | 备注 |
|:-----------------------------|:--------|:--------|:-----|
| `pg-hardstorage`             | -       | 1.0.8   |      |
| `alertmanager`               | 0.33.0  | 0.33.1  |      |
| `victoria-metrics`           | 1.146.0 | 1.147.0 |      |
| `victoria-metrics-cluster`   | 1.146.0 | 1.147.0 |      |
| `vmutils`                    | 1.146.0 | 1.147.0 |      |
| `restic`                     | 0.19.0  | 0.19.1  |      |
| `juicefs`                    | 1.3.1   | 1.4.0   |      |
| `dblab`                      | 0.42.1  | 0.43.0  |      |
| `pgstream`                   | 1.1.0   | 1.1.1   |      |
| `tigerbeetle`                | 0.17.8  | 0.17.9  |      |
| `grafana-victoriametrics-ds` | 0.25.1  | 0.25.2  |      |
| `hugo`                       | 0.163.3 | 0.164.0 |      |
| `seaweedfs`                  | 4.37    | 4.38    |      |
| `v2ray`                      | 5.49.0  | 5.51.2  |      |
| `sabiql`                     | 1.13.0  | 1.14.0  |      |
| `claude`                     | 2.1.201 | 2.1.204 |      |
| `codex`                      | 0.142.5 | 0.143.0 |      |
| `stalwart`                   | 0.16.11 | 0.16.12 |      |
| `opencode`                   | 1.17.13 | 1.17.15 |      |
| `uv`                         | 0.11.26 | 0.11.28 |      |
| `golang`                     | 1.26.4  | 1.26.5  |      |
| `pgschema`                   | 1.11.1  | 1.12.0  |      |
| `crush`                      | 0.81.0  | 0.82.0  |      |
| `code`                       | 1.127.0 | 1.128.0 |      |
| `pig`                        | 1.5.0   | 1.5.1   |      |
{.wide .expand}




## 2026-07-04 {.update date="2026-07-04"}

| 名称                         | 旧版本  | 新版本  | 备注 |
|:-----------------------------|:--------|:--------|:-----|
| `prometheus`                 | 3.12.0  | 3.13.0  |      |
| `victoria-traces`            | 0.9.3   | 0.9.4   |      |
| `etcd`                       | 3.6.12  | 3.6.13  |      |
| `dblab`                      | 0.42.0  | 0.42.1  |      |
| `grafana-victoriametrics-ds` | 0.25.0  | 0.25.1  |      |
| `headscale`                  | 0.29.1  | 0.29.2  |      |
| `seaweedfs`                  | 4.35    | 4.37    |      |
| `agentsview`                 | 0.34.5  | 0.36.1  |      |
| `claude`                     | 2.1.187 | 2.1.201 |      |
| `codex`                      | 0.142.0 | 0.142.5 |      |
| `stalwart`                   | 0.16.10 | 0.16.11 |      |
| `genai-toolbox`              | 1.5.0   | 1.6.0   |      |
| `npgsqlrest`                 | 3.18.1  | 3.19.0  |      |
| `postgrest`                  | 14.13   | 14.14   |      |
| `opencode`                   | 1.17.9  | 1.17.13 |      |
| `uv`                         | 0.11.24 | 0.11.26 |      |
| `grafana`                    | 13.0.2  | 13.1.0  |      |
| `crush`                      | 0.79.1  | 0.81.0  |      |
| `code`                       | 1.125.1 | 1.127.0 |      |
| `code-server`                | 4.125.0 | 4.127.0 |      |
| `pig`                        | 1.4.2   | 1.5.0   |      |
{.wide .expand}




## 2026-07-01 {.update date="2026-07-01"}

| 名称                       | 旧版本         | 新版本         | 备注 |
|:---------------------------|:---------------|:---------------|:-----|
| `agentsview`               | 0.32.1         | 0.34.5         |      |
| `alertmanager`             | 0.32.2         | 0.33.0         |      |
| `asciinema`                | 3.2.0          | 3.2.1          |      |
| `claude`                   | 2.1.172        | 2.1.187        |      |
| `codex`                    | 0.139.0        | 0.142.0        |      |
| `dblab`                    | 0.40.1         | 0.42.0         |      |
| `duckdb`                   | 1.5.3          | 1.5.4          |      |
| `grafana-victorialogs-ds`  | 0.28.0         | 0.29.0         |      |
| `headscale`                | 0.28.0         | 0.29.1         |      |
| `hugo`                     | 0.163.0        | 0.163.3        |      |
| `kafka`                    | 4.3.0          | 4.3.1          |      |
| `minio`                    | 20260417000000 | 20260618000000 |      |
| `nodejs`                   | 24.16.0        | 24.18.0        |      |
| `npgsqlrest`               | 3.16.3         | 3.18.1         |      |
| `opencode`                 | 1.17.3         | 1.17.9         |      |
| `pev2`                     | 1.21.0         | 1.22.0         |      |
| `pg_exporter`              | 1.2.2          | 1.3.0          |      |
| `pgschema`                 | 1.11.0         | 1.11.1         |      |
| `pgstream`                 | 1.0.3          | 1.1.0          |      |
| `pig`                      | 1.4.1          | 1.4.2          |      |
| `rainfrog`                 | 0.3.18         | 0.3.19         |      |
| `sabiql`                   | 1.12.3         | 1.13.0         |      |
| `seaweedfs`                | 4.32           | 4.35           |      |
| `stalwart`                 | 0.16.8         | 0.16.10        |      |
| `tigerbeetle`              | 0.17.6         | 0.17.8         |      |
| `uv`                       | 0.11.20        | 0.11.24        |      |
| `victoria-logs`            | 1.50.0         | 1.51.0         |      |
| `vlagent`                  | 1.50.0         | 1.51.0         |      |
| `vlogscli`                 | 1.50.0         | 1.51.0         |      |
| `victoria-metrics`         | 1.145.0        | 1.146.0        |      |
| `victoria-metrics-cluster` | 1.145.0        | 1.146.0        |      |
| `vmutils`                  | 1.145.0        | 1.146.0        |      |
| `victoria-traces`          | 0.9.2          | 0.9.3          |      |
| `code`                     | 1.124.0        | 1.125.1        |      |
| `code-server`              | 4.123.0        | 4.125.0        |      |
| `cloudflared`              | 2026.6.0       | 2026.6.1       |      |
| `crush`                    | 0.76.0         | 0.79.1         |      |
| `genai-toolbox`            | 1.1.0          | 1.5.0          |      |
{.wide .expand}




## 2026-06-12 {.update date="2026-06-12"}

| 名称                         | 旧版本   | 新版本   | 备注                              |
|:-----------------------------|:---------|:---------|:----------------------------------|
| `prometheus`                 | 3.11.3   | 3.12.0   |                                   |
| `pushgateway`                | 1.11.2   | 1.11.3   |                                   |
| `alertmanager`               | 0.32.1   | 0.32.2   |                                   |
| `node_exporter`              | 1.11.1   | 1.11.1   | 补齐 tarball 缓存；修正版本元信息 |
| `redis_exporter`             | 1.83.0   | 1.86.0   |                                   |
| `victoria-metrics`           | 1.143.0  | 1.145.0  | VictoriaMetrics 主包              |
| `victoria-metrics-cluster`   | 1.143.0  | 1.145.0  | VictoriaMetrics 配套组件          |
| `vmutils`                    | 1.143.0  | 1.145.0  | VictoriaMetrics 配套组件          |
| `victoria-traces`            | 0.8.2    | 0.9.2    |                                   |
| `duckdb`                     | 1.5.2    | 1.5.3    |                                   |
| `etcd`                       | 3.6.11   | 3.6.12   |                                   |
| `restic`                     | 0.18.1   | 0.19.0   |                                   |
| `tigerfs`                    | 0.6.0    | 0.7.0    |                                   |
| `dblab`                      | 0.38.0   | 0.40.1   |                                   |
| `pgstream`                   | 1.0.2    | 1.0.3    |                                   |
| `tigerbeetle`                | 0.17.4   | 0.17.6   |                                   |
| `grafana-victorialogs-ds`    | 0.26.3   | 0.28.0   |                                   |
| `grafana-victoriametrics-ds` | 0.24.0   | 0.25.0   |                                   |
| `kafka`                      | 4.2.0    | 4.3.0    |                                   |
| `caddy`                      | 2.11.2   | 2.11.4   |                                   |
| `hugo`                       | 0.161.1  | 0.163.0  |                                   |
| `seaweedfs`                  | 4.23     | 4.32     |                                   |
| `rustfs`                     | 1.0.0-b2 | 1.0.0-b8 | 预发布版本线                      |
| `v2ray`                      | 5.48.0   | 5.49.0   |                                   |
| `sabiql`                     | 1.12.2   | 1.12.3   |                                   |
| `agentsview`                 | 0.29.0   | 0.32.1   | 上游迁移到 kenn-io/agentsview     |
| `claude`                     | 2.1.138  | 2.1.172  | 通过 8118 代理下载并核验          |
| `codex`                      | 0.130.0  | 0.139.0  | 发布标签 `rust-v0.139.0`          |
| `stalwart`                   | 0.16.4   | 0.16.8   |                                   |
| `maddy`                      | 0.9.4    | 0.9.5    |                                   |
| `npgsqlrest`                 | 3.15.1   | 3.16.3   |                                   |
| `postgrest`                  | 14.11    | 14.13    |                                   |
| `opencode`                   | 1.14.48  | 1.17.3   |                                   |
| `uv`                         | 0.11.13  | 0.11.20  |                                   |
| `golang`                     | 1.26.3   | 1.26.4   |                                   |
| `nodejs`                     | 24.15.0  | 24.16.0  | 保持在 24.x 策略线                |
| `grafana`                    | 13.0.1   | 13.0.2   | 跳过 13.1 nightly                 |
| `vector`                     | 0.55.0   | 0.56.0   |                                   |
| `pgschema`                   | 1.9.0    | 1.11.0   |                                   |
| `pig`                        | 1.4.1    | 1.4.2    | 扩展目录刷新至 524；pgrx 0.18.1   |
| `crush`                      | 0.66.1   | 0.76.0   | 直链构建产物更新                  |
| `rclone`                     | 1.74.1   | 1.74.3   | 直链构建产物更新                  |
| `code`                       | 1.118.1  | 1.124.0  | 直链构建产物更新                  |
| `code-server`                | 4.118.0  | 4.123.0  | 直链构建产物更新                  |
| `cloudflared`                | 2026.3.0 | 2026.6.0 | 直链构建产物更新                  |
{.wide .expand}




## 2026-05-11 {.update date="2026-05-11"}

| 名称                       | 旧版本   | 新版本   | 备注                     |
|:---------------------------|:---------|:---------|:-------------------------|
| `victoria-metrics`         | 1.142.0  | 1.143.0  | VictoriaMetrics 主包     |
| `victoria-metrics-cluster` | 1.142.0  | 1.143.0  | VictoriaMetrics 配套组件 |
| `vmutils`                  | 1.142.0  | 1.143.0  | VictoriaMetrics 配套组件 |
| `mongodb_exporter`         | 0.50.0   | 0.51.0   |                          |
| `redis_exporter`           | 1.82.0   | 1.83.0   |                          |
| `etcd`                     | 3.6.10   | 3.6.11   |                          |
| `pgstream`                 | 1.0.1    | 1.0.2    |                          |
| `seaweedfs`                | 4.22     | 4.23     |                          |
| `rustfs`                   | 1.0.0-b1 | 1.0.0-b2 | 预发布版本线             |
| `tigerbeetle`              | 0.17.2   | 0.17.4   |                          |
| `sabiql`                   | 1.11.1   | 1.12.2   |                          |
| `agentsview`               | 0.26.0   | 0.29.0   |                          |
| `claude`                   | 2.1.123  | 2.1.138  | 通过 8118 代理下载并核验 |
| `codex`                    | 0.125.0  | 0.130.0  |                          |
| `stalwart`                 | 0.16.2   | 0.16.4   |                          |
| `maddy`                    | 0.9.3    | 0.9.4    |                          |
| `npgsqlrest`               | 3.12.0   | 3.15.1   |                          |
| `postgrest`                | 14.10    | 14.11    |                          |
| `opencode`                 | 1.14.30  | 1.14.48  |                          |
| `uv`                       | 0.11.8   | 0.11.13  |                          |
| `golang`                   | 1.26.2   | 1.26.3   |                          |
| `crush`                    | 0.64.0   | 0.66.1   | 直链构建产物更新         |
| `rclone`                   | 1.73.5   | 1.74.1   | 直链构建产物更新         |
| `code-server`              | 4.117.0  | 4.118.0  | 直链构建产物更新         |
| `cloudflared`              | 2026.2.0 | 2026.3.0 | 直链构建产物更新         |
{.wide .expand}




## 2026-05-01 {.update date="2026-05-01"}

| 名称                       | 旧版本         | 新版本   | 备注                                   |
|:---------------------------|:---------------|:---------|:---------------------------------------|
| `prometheus`               | 3.11.2         | 3.11.3   |                                        |
| `alertmanager`             | 0.32.0         | 0.32.1   |                                        |
| `victoria-metrics`         | 1.140.0        | 1.142.0  |                                        |
| `victoria-metrics-cluster` | 1.140.0        | 1.142.0  | VictoriaMetrics 配套组件               |
| `vmutils`                  | 1.140.0        | 1.142.0  | VictoriaMetrics 配套组件               |
| `victoria-traces`          | 0.8.1          | 0.8.2    |                                        |
| `tigerbeetle`              | 0.17.1         | 0.17.2   |                                        |
| `loki`                     | 3.6.7          | 3.6.7    | obsolete，保持冻结                     |
| `promtail`                 | 3.6.7          | 3.6.7    | obsolete，保持冻结                     |
| `logcli`                   | 3.6.7          | 3.6.7    | 随 Loki obsolete，保持冻结             |
| `hugo`                     | 0.160.1        | 0.161.1  |                                        |
| `seaweedfs`                | 4.21           | 4.22     |                                        |
| `rustfs`                   | 1.0.0-alpha.94 | 1.0.0-b1 | 预发布版本线                           |
| `sabiql`                   | 1.11.0         | 1.11.1   |                                        |
| `timescaledb-tools`        | 0.18.2         | 0.19.0   | 重新构建 timescaledb-tune Linux 二进制 |
| `agentsview`               | 0.25.0         | 0.26.0   |                                        |
| `claude`                   | 2.1.119        | 2.1.123  | 通过 8118 代理下载并核验               |
| `stalwart`                 | 0.16.0         | 0.16.2   |                                        |
| `opencode`                 | 1.14.24        | 1.14.30  |                                        |
| `uv`                       | 0.11.7         | 0.11.8   |                                        |
| `vip-manager`              | 4.0.0          | 4.2.0    | 直链元数据更新                         |
| `crush`                    | 0.62.1         | 0.64.0   | 直链元数据更新                         |
| `code`                     | 1.115.0        | 1.118.1  | 直链元数据更新                         |
| `pig`                      | 1.4.0          | 1.4.1    | 仅更新元信息                           |
{.wide .expand}




## 2026-04-25 {.update date="2026-04-25"}

| 名称                  | 旧版本  | 新版本  | 备注                     |
|:----------------------|:--------|:--------|:-------------------------|
| `grafana`             | 13.0.0  | 13.0.1  | 直链元数据更新           |
| `vector`              | 0.54.0  | 0.55.0  | 直链元数据更新           |
| `keepalived_exporter` | 1.7.0   | 1.7.1   |                          |
| `seaweedfs`           | 4.20    | 4.21    |                          |
| `tigerbeetle`         | 0.17.0  | 0.17.1  |                          |
| `agentsview`          | 0.22.2  | 0.25.0  |                          |
| `claude`              | 2.1.114 | 2.1.119 | 通过 8118 代理下载并核验 |
| `codex`               | 0.121.0 | 0.125.0 |                          |
| `stalwart`            | 0.15.5  | 0.16.0  |                          |
| `opencode`            | 1.4.11  | 1.14.24 |                          |
| `crush`               | 0.57.0  | 0.62.1  | 直链元数据更新           |
| `rclone`              | 1.73.4  | 1.73.5  | 直链元数据更新           |
| `code-server`         | 4.115.0 | 4.117.0 | 直链元数据更新           |
{.wide .expand}




## 2026-04-19 {.update date="2026-04-19"}

| 名称                         | 旧版本          | 新版本         | 备注                                |
|:-----------------------------|:----------------|:---------------|:------------------------------------|
| `victoria-logs`              | 1.49.0          | 1.50.0         | 主包                                |
| `vlagent`                    | 1.49.0          | 1.50.0         | VictoriaLogs 配套组件               |
| `vlogscli`                   | 1.49.0          | 1.50.0         | VictoriaLogs 配套组件               |
| `victoria-traces`            | 0.8.0           | 0.8.1          |                                     |
| `dblab`                      | 0.37.1          | 0.38.0         |                                     |
| `grafana-victoriametrics-ds` | 0.23.4          | 0.24.0         |                                     |
| `grafana-plugins`            | 12.3.0          | 13.0.0         | noarch 插件包，手工归集             |
| `garage`                     | 2.2.0           | 2.3.0          |                                     |
| `rustfs`                     | 1.0.0-alpha.93  | 1.0.0-alpha.94 |                                     |
| `claude`                     | 2.1.107         | 2.1.114        | 按版本化模板重构并收敛到最新 stable |
| `codex`                      | 0.121.0-alpha.7 | 0.121.0        | 切换到稳定版并重新构建              |
| `genai-toolbox`              | 1.0.0           | 1.1.0          | 同步收录 genai-toolbox 项目构建产物 |
| `postgrest`                  | 14.9            | 14.10          |                                     |
| `opencode`                   | 1.4.3           | 1.4.11         | 改为版本化缓存并重新构建            |
| `uv`                         | 0.11.6          | 0.11.7         |                                     |
| `nodejs`                     | 24.14.1         | 24.15.0        | 保持在 24.x 策略线                  |
| `minio`                      | 20260325000000  | 20260417000000 | 直链元数据更新；pgsty fork 构建刷新 |
| `mcli`                       | 20260321000000  | 20260417000000 | 直链元数据更新；pgsty fork 构建刷新 |
| `sabiql`                     | 1.10.0          | 1.11.0         |                                     |
| `etcd`                       | 3.6.8           | 3.6.10         | 统一软件包版本                      |
| `pig`                        | 1.3.4           | 1.4.0          |                                     |
{.wide .expand}




## 2026-04-14 {.update date="2026-04-14"}

| 名称                         | 旧版本         | 新版本          | 备注                                        |
|:-----------------------------|:---------------|:----------------|:--------------------------------------------|
| `prometheus`                 | 3.10.0         | 3.11.2          |                                             |
| `alertmanager`               | 0.31.1         | 0.32.0          |                                             |
| `node_exporter`              | 1.10.2         | 1.11.1          |                                             |
| `mongodb_exporter`           | 0.49.0         | 0.50.0          |                                             |
| `victoria-metrics`           | 1.138.0        | 1.140.0         |                                             |
| `victoria-metrics-cluster`   | 1.138.0        | 1.140.0         | VictoriaMetrics 配套组件                    |
| `vmutils`                    | 1.138.0        | 1.140.0         | VictoriaMetrics 配套组件                    |
| `victoria-logs`              | 1.48.0         | 1.49.0          |                                             |
| `vlagent`                    | 1.48.0         | 1.49.0          | VictoriaLogs 配套组件                       |
| `vlogscli`                   | 1.48.0         | 1.49.0          | VictoriaLogs 配套组件                       |
| `grafana`                    | 12.4.1         | 13.0.0          | 主版本升级                                  |
| `duckdb`                     | 1.5.0          | 1.5.2           |                                             |
| `dblab`                      | 0.34.3         | 0.37.1          |                                             |
| `grafana-victoriametrics-ds` | 0.23.1         | 0.23.4          |                                             |
| `grafana-infinity-ds`        | 3.7.4          | 3.8.0           |                                             |
| `seaweedfs`                  | 4.17           | 4.20            |                                             |
| `rustfs`                     | 1.0.0-alpha.89 | 1.0.0-alpha.93  | 改为使用带版本号的发布资产                  |
| `v2ray`                      | 5.47.0         | 5.48.0          |                                             |
| `xray`                       | 26.2.6         | 26.3.27         |                                             |
| `agentsview`                 | 0.15.0         | 0.22.2          |                                             |
| `claude`                     | 2.1.81         | 2.1.107         | 重新构建；Makefile 改为从版本化 bucket 拉取 |
| `codex`                      | 0.116.0        | 0.121.0-alpha.7 | 预发布链升级；重新构建                      |
| `maddy`                      | 0.8.2          | 0.9.3           |                                             |
| `genai-toolbox`              | 0.27.0         | 1.0.0           | 仅元数据更新；上游已更名为 mcp-toolbox      |
| `npgsqlrest`                 | 3.11.1         | 3.12.0          |                                             |
| `postgrest`                  | 14.7           | 14.9            |                                             |
| `rainfrog`                   | 0.3.17         | 0.3.18          |                                             |
| `sqlcmd`                     | 1.9.0          | 1.10.0          |                                             |
| `opencode`                   | 1.2.27         | 1.4.3           | 重新构建                                    |
| `uv`                         | 0.10.12        | 0.11.6          |                                             |
| `golang`                     | 1.26.1         | 1.26.2          |                                             |
| `nodejs`                     | 24.14.0        | 24.14.1         | 保持在 24.x 策略线                          |
| `pgschema`                   | 1.7.4          | 1.9.0           |                                             |
| `crush`                      | 0.51.2         | 0.57.0          |                                             |
| `rclone`                     | 1.73.2         | 1.73.4          |                                             |
| `code`                       | 1.112.0        | 1.115.0         |                                             |
| `code-server`                | 4.112.0        | 4.115.0         |                                             |
| `tigerbeetle`                | 0.16.77        | 0.17.0          |                                             |
| `tigerfs`                    | 0.5.0          | 0.6.0           |                                             |
| `sabiql`                     | 1.8.2          | 1.10.0          |                                             |
| `hugo`                       | 0.158.0        | 0.160.1         |                                             |
| `etcd`                       | 3.6.9          | 3.6.8           | 冻结在 3.6.8，并修正 README                 |
| `loki`                       | 3.6.7          | 3.6.7           | 保持启用，暂不更新                          |
| `promtail`                   | 3.6.7          | 3.6.7           | 保持启用，暂不更新                          |
| `pg_exporter`                | 1.2.1          | 1.2.2           | 直链元数据更新                              |
| `pig`                        | 1.3.2          | 1.3.4           | 直链元数据更新                              |
| `pgflo`                      | 0.0.15         | -               | 已移除                                      |
{.wide .expand}




## 2026-03-21 {.update date="2026-03-21"}

| 名称                       | 旧版本         | 新版本         | 备注 |
|:---------------------------|:---------------|:---------------|:-----|
| `grafana`                  | 12.4.0         | 12.4.1         |      |
| `pgbackrest_exporter`      | 0.22.0         | 0.23.0         |      |
| `redis_exporter`           | 1.81.0         | 1.82.0         |      |
| `victoria-logs`            | 1.47.0         | 1.48.0         |      |
| `vlagent`                  | 1.47.0         | 1.48.0         |      |
| `vlogscli`                 | 1.47.0         | 1.48.0         |      |
| `victoria-traces`          | 0.7.1          | 0.8.0          |      |
| `duckdb`                   | 1.4.4          | 1.5.0          |      |
| `pg_timetable`             | 6.2.0          | 6.3.0          |      |
| `pgschema`                 | 1.4.2          | 1.7.4          |      |
| `pgstream`                 | -              | 1.0.1          | 新增 |
| `tigerbeetle`              | 0.16.75        | 0.16.77        |      |
| `grafana-victorialogs-ds`  | 0.26.2         | 0.26.3         |      |
| `grafana-infinity-ds`      | 3.7.3          | 3.7.4          |      |
| `caddy`                    | 2.11.1         | 2.11.2         |      |
| `npgsqlrest`               | 3.10.0         | 3.11.1         |      |
| `postgrest`                | 14.5           | 14.7           |      |
| `opencode`                 | 1.2.17         | 1.2.27         |      |
| `pev2`                     | 1.20.2         | 1.21.0         |      |
| `golang`                   | 1.26.0         | 1.26.1         |      |
| `vector`                   | 0.53.0         | 0.54.0         |      |
| `rclone`                   | 1.73.1         | 1.73.2         |      |
| `code-server`              | 4.109.5        | 4.112.0        |      |
| `code`                     | 1.109.4        | 1.112.0        |      |
| `seaweedfs`                | 4.15           | 4.17           |      |
| `uv`                       | 0.10.8         | 0.10.12        |      |
| `codex`                    | 0.110.0        | 0.116.0        |      |
| `v2ray`                    | 5.44.1         | 5.47.0         |      |
| `sabiql`                   | 1.6.2          | 1.8.2          |      |
| `sql-studio`               | -              | 0.1.51         | 新增 |
| `rainfrog`                 | -              | 0.3.17         | 新增 |
| `agentsview`               | 0.10.0         | 0.15.0         |      |
| `crush`                    | -              | 0.51.2         | 新增 |
| `tigerfs`                  | -              | 0.5.0          | 新增 |
| `victoria-metrics`         | 1.137.0        | 1.138.0        |      |
| `victoria-metrics-cluster` | 1.137.0        | 1.138.0        |      |
| `vmutils`                  | 1.137.0        | 1.138.0        |      |
| `hugo`                     | 0.157.0        | 0.158.0        |      |
| `rustfs`                   | 1.0.0-alpha.85 | 1.0.0-alpha.89 |      |
| `mysqld_exporter`          | 0.18.0         | 0.19.0         |      |
| `pg_exporter`              | 1.2.0          | 1.2.1          |      |
| `pig`                      | 1.3.1          | 1.3.2          |      |
| `minio`                    | 20260214       | 20260325000000 |      |
| `mcli`                     | 20260213       | 20260321000000 |      |
| `claude`                   | 2.1.68         | 2.1.81         |      |
| `ivroysql`                 | 5.1            | 5.3            |      |
{.wide .expand}




## 2026-03-05 {.update date="2026-03-05"}

| 名称                       | 旧版本         | 新版本         | 备注 |
|:---------------------------|:---------------|:---------------|:-----|
| `asciinema`                | 3.1.0          | 3.2.0          |      |
| `grafana-infinity-ds`      | 3.7.2          | 3.7.3          |      |
| `victoria-metrics`         | 1.136.0        | 1.137.0        |      |
| `victoria-metrics-cluster` | 1.136.0        | 1.137.0        |      |
| `vmutils`                  | 1.136.0        | 1.137.0        |      |
| `hugo`                     | 0.155.3        | 0.157.0        |      |
| `opencode`                 | 1.2.15         | 1.2.17         |      |
| `rustfs`                   | 1.0.0-alpha.83 | 1.0.0-alpha.85 |      |
| `seaweedfs`                | 4.13           | 4.15           |      |
| `tigerbeetle`              | 0.16.74        | 0.16.75        |      |
| `uv`                       | 0.10.4         | 0.10.8         |      |
| `codex`                    | 0.105.0        | 0.110.0        |      |
| `claude`                   | 2.1.59         | 2.1.68         |      |
| `xray`                     | -              | 26.2.6         | 新增 |
| `gost`                     | -              | 2.12.0         | 新增 |
| `sabiql`                   | -              | 1.6.2          | 新增 |
| `agentsview`               | -              | 0.10.0         | 新增 |
{.wide .expand}




## 2026-02-26 {.update date="2026-02-26"}

| 名称                         | 旧版本  | 新版本  | 备注 |
|:-----------------------------|:--------|:--------|:-----|
| `grafana`                    | 12.3.3  | 12.4.0  |      |
| `prometheus`                 | 3.9.1   | 3.10.0  |      |
| `mongodb_exporter`           | 0.47.2  | 0.49.0  |      |
| `victoria-logs`              | 1.45.0  | 1.47.0  |      |
| `vlagent`                    | 1.45.0  | 1.47.0  |      |
| `vlogscli`                   | 1.45.0  | 1.47.0  |      |
| `tigerbeetle`                | 0.16.73 | 0.16.74 |      |
| `loki`                       | 3.6.6   | 3.6.7   |      |
| `promtail`                   | 3.6.6   | 3.6.7   |      |
| `logcli`                     | 3.6.6   | 3.6.7   |      |
| `grafana-victorialogs-ds`    | 0.25.0  | 0.26.2  |      |
| `grafana-victoriametrics-ds` | 0.22.0  | 0.23.1  |      |
| `grafana-infinity-ds`        | 3.7.1   | 3.7.2   |      |
| `caddy`                      | 2.10.2  | 2.11.1  |      |
| `npgsqlrest`                 | 3.8.0   | 3.10.0  |      |
| `opencode`                   | 1.2.10  | 1.2.15  |      |
| `nodejs`                     | 24.13.1 | 24.14.0 |      |
| `pev2`                       | 1.20.1  | 1.20.2  |      |
| `claude`                     | 2.1.45  | 2.1.59  |      |
| `codex`                      | 0.104.0 | 0.105.0 |      |
| `pig`                        | 1.2.0   | 1.3.0   |      |
{.wide .expand}




## 2026-02-22 {.update date="2026-02-22"}

| 名称                       | 旧版本  | 新版本  | 备注 |
|:---------------------------|:--------|:--------|:-----|
| `victoria-metrics`         | 1.135.0 | 1.136.0 |      |
| `victoria-metrics-cluster` | 1.135.0 | 1.136.0 |      |
| `vmutils`                  | 1.135.0 | 1.136.0 |      |
| `loki`                     | 3.6.5   | 3.6.6   |      |
| `promtail`                 | 3.6.5   | 3.6.6   |      |
| `logcli`                   | 3.6.5   | 3.6.6   |      |
| `opencode`                 | 1.2.6   | 1.2.10  |      |
| `pig`                      | 1.1.2   | 1.2.0   |      |
| `stalwart`                 | -       | 0.15.5  | 新增 |
| `maddy`                    | -       | 0.8.2   | 新增 |
{.wide .expand}




## 2026-02-18 {.update date="2026-02-18"}

| 名称                         | 旧版本         | 新版本         | 备注 |
|:-----------------------------|:---------------|:---------------|:-----|
| `grafana`                    | 12.3.2         | 12.3.3         |      |
| `grafana-victorialogs-ds`    | 0.24.1         | 0.25.0         |      |
| `grafana-victoriametrics-ds` | 0.21.0         | 0.22.0         |      |
| `grafana-infinity-ds`        | 3.7.0          | 3.7.1          |      |
| `redis_exporter`             | 1.80.2         | 1.81.0         |      |
| `etcd`                       | 3.6.7          | 3.6.8          |      |
| `dblab`                      | 0.34.2         | 0.34.3         |      |
| `tigerbeetle`                | 0.16.72        | 0.16.73        |      |
| `seaweedfs`                  | 4.09           | 4.13           |      |
| `rustfs`                     | 1.0.0-alpha.82 | 1.0.0-alpha.83 |      |
| `uv`                         | 0.10.0         | 0.10.4         |      |
| `kafka`                      | 4.1.1          | 4.2.0          |      |
| `npgsqlrest`                 | 3.7.0          | 3.8.0          |      |
| `postgrest`                  | 14.4           | 14.5           |      |
| `opencode`                   | 1.1.59         | 1.2.6          |      |
| `genai-toolbox`              | 0.25.0         | 0.27.0         |      |
| `claude`                     | 2.1.37         | 2.1.45         |      |
| `rclone`                     | 1.73.0         | 1.73.1         |      |
| `code-server`                | 4.108.2        | 4.109.2        |      |
| `code`                       | 1.109.2        | 1.109.4        |      |
{.wide .expand}




## 2026-02-12 {.update date="2026-02-12"}

| 名称                  | 旧版本         | 新版本         | 备注       |
|:----------------------|:---------------|:---------------|:-----------|
| `alertmanager`        | 0.31.0         | 0.31.1         |            |
| `tigerbeetle`         | 0.16.70        | 0.16.72        |            |
| `grafana-infinity-ds` | 3.7.0          | 3.7.1          |            |
| `nodejs`              | 24.13.0        | 24.13.1        |            |
| `opencode`            | 1.1.53         | 1.1.59         |            |
| `golang`              | 1.25.7         | 1.26.0         |            |
| `minio`               | 20251203120000 | 20260214120000 | pgsty fork |
| `pig`                 | 1.1.0          | 1.1.1          |            |
{.wide .expand}




## 2026-02-08 {.update date="2026-02-08"}

| 名称                         | 旧版本         | 新版本         | 备注 |
|:-----------------------------|:---------------|:---------------|:-----|
| `alertmanager`               | 0.30.1         | 0.31.0         |      |
| `victoria-metrics`           | 1.134.0        | 1.135.0        |      |
| `victoria-metrics-cluster`   | 1.134.0        | 1.135.0        |      |
| `vmutils`                    | 1.134.0        | 1.135.0        |      |
| `victoria-logs`              | 1.43.1         | 1.45.0         |      |
| `vlagent`                    | 1.43.1         | 1.45.0         |      |
| `vlogscli`                   | 1.43.1         | 1.45.0         |      |
| `grafana-victorialogs-ds`    | 0.23.5         | 0.24.1         |      |
| `grafana-victoriametrics-ds` | 0.20.1         | 0.21.0         |      |
| `tigerbeetle`                | 0.16.68        | 0.16.70        |      |
| `loki`                       | 3.1.1          | 3.6.5          |      |
| `promtail`                   | 3.0.0          | 3.6.5          |      |
| `logcli`                     | 3.1.1          | 3.6.5          |      |
| `redis_exporter`             | 1.80.1         | 1.80.2         |      |
| `timescaledb-tools`          | 0.18.1         | 0.18.2         |      |
| `seaweedfs`                  | 4.06           | 4.09           |      |
| `rustfs`                     | 1.0.0-alpha.80 | 1.0.0-alpha.82 |      |
| `uv`                         | 0.9.26         | 0.10.0         |      |
| `garage`                     | 2.1.0          | 2.2.0          |      |
| `headscale`                  | 0.27.1         | 0.28.0         |      |
| `hugo`                       | 0.154.5        | 0.155.2        |      |
| `pev2`                       | 1.20.0         | 1.20.1         |      |
| `postgrest`                  | 14.3           | 14.4           |      |
| `npgsqlrest`                 | 3.4.7          | 3.7.0          |      |
| `opencode`                   | 1.1.34         | 1.1.53         |      |
| `golang`                     | 1.25.6         | 1.25.7         |      |
| `nodejs`                     | 24.12.0        | 24.13.0        |      |
| `claude`                     | 2.1.19         | 2.1.37         |      |
| `vector`                     | 0.52.0         | 0.53.0         |      |
| `code`                       | 1.108.0        | 1.109.0        |      |
| `code-server`                | 4.108.0        | 4.108.2        |      |
| `rclone`                     | 1.72.1         | 1.73.0         |      |
| `pg_exporter`                | 1.1.2          | 1.2.0          |      |
| `grafana`                    | 12.3.1         | 12.3.2         |      |
| `pig`                        | 1.0.0          | 1.1.0          |      |
| `cloudflared`                | 2026.1.1       | 2026.2.0       |      |
{.wide .expand}




## 2026-01-25 {.update date="2026-01-25"}

| 名称                         | 旧版本  | 新版本   | 备注 |
|:-----------------------------|:--------|:---------|:-----|
| `alertmanager`               | 0.30.0  | 0.30.1   |      |
| `victoria-metrics`           | 1.133.0 | 1.134.0  |      |
| `victoria-traces`            | 0.5.1   | 0.7.1    |      |
| `grafana-victorialogs-ds`    | 0.23.3  | 0.23.5   |      |
| `grafana-victoriametrics-ds` | 0.20.0  | 0.20.1   |      |
| `npgsqlrest`                 | 3.4.3   | 3.4.7    |      |
| `claude`                     | 2.1.9   | 2.1.19   |      |
| `opencode`                   | 1.1.23  | 1.1.34   |      |
| `caddy`                      | -       | 2.10.2   | 新增 |
| `hugo`                       | -       | 0.154.5  | 新增 |
| `cloudflared`                | -       | 2026.1.1 | 新增 |
| `headscale`                  | -       | 0.27.1   | 新增 |
| `pig`                        | 0.9.0   | 1.0.0    |      |
| `duckdb`                     | 1.4.3   | 1.4.4    |      |
{.wide .expand}




## 2026-01-16 {.update date="2026-01-16"}

| 名称                         | 旧版本   | 新版本   | 备注 |
|:-----------------------------|:---------|:---------|:-----|
| `prometheus`                 | 3.8.1    | 3.9.1    |      |
| `victoria-metrics`           | 1.132.0  | 1.133.0  |      |
| `tigerbeetle`                | 0.16.65  | 0.16.68  |      |
| `kafka`                      | 4.0.0    | 4.1.1    |      |
| `grafana-victoriametrics-ds` | 0.19.7   | 0.20.0   |      |
| `grafana-victorialogs-ds`    | 0.23.2   | 0.23.3   |      |
| `grafana-infinity-ds`        | 3.6.0    | 3.7.0    |      |
| `uv`                         | 0.9.18   | 0.9.26   |      |
| `seaweedfs`                  | 4.01     | 4.06     |      |
| `rustfs`                     | alpha.71 | alpha.80 |      |
| `v2ray`                      | 5.28.0   | 5.44.1   |      |
| `sqlcmd`                     | 1.8.0    | 1.9.0    |      |
| `opencode`                   | 1.0.223  | 1.1.23   |      |
| `claude`                     | 2.1.1    | 2.1.9    |      |
| `golang`                     | 1.25.5   | 1.25.6   |      |
| `asciinema`                  | 3.0.1    | 3.1.0    |      |
| `code`                       | 1.107.0  | 1.108.0  |      |
| `code-server`                | 4.107.0  | 4.108.0  |      |
| `npgsqlrest`                 | 3.3.0    | 3.4.3    |      |
| `genai-toolbox`              | 0.24.0   | 0.25.0   |      |
| `pg_exporter`                | 1.1.1    | 1.1.2    |      |
| `pig`                        | 0.9.0    | 0.9.1    |      |
{.wide .expand}




## 2026-01-08 {.update date="2026-01-08"}

| 名称            | 旧版本   | 新版本    | 备注                    |
|-----------------|----------|-----------|-------------------------|
| `pg_exporter`   | `1.1.0`  | `1.1.1`   | 新增 pg_timeline 采集器 |
| `npgsqlrest`    |          | `3.3.3`   | 新增                    |
| `postgrest`     |          | `14.3`    | 新增                    |
| `opencode`      |          | `1.0.223` | 新增                    |
| `code-server`   |          | `4.107.0` | 新增                    |
| `claude`        | `2.0.76` | `2.1.1`   | 更新                    |
| `genai-toolbox` | `0.23.0` | `0.24.0`  | 移除损坏的 oracle 驱动  |
| `golang`        |          | `1.25.5`  | 新增                    |
| `nodejs`        |          | `24.12.0` | 新增                    |
{.wide .expand}




## 2025-12-25 {.update date="2025-12-25"}

| 名称                      | 旧版本   | 新版本   | 备注               |
|---------------------------|----------|----------|--------------------|
| `pig`                     | `0.8.0`  | `0.9.0`  | 例行更新           |
| `etcd`                    | `3.6.6`  | `3.6.7`  | 例行更新           |
| `uv`                      | -        | `0.9.18` | 新增 PY 包管理器   |
| `ccm`                     | -        | `2.0.76` | 新增 claude code   |
| `asciinema`               | -        | `3.0.1`  | 新增命令行录屏工具 |
| `ivorysql`                | `5.0`    | `5.1`    |                    |
| `grafana`                 | `12.3.0` | `12.3.1` |                    |
| `vector`                  | `0.51.1` | `0.52.0` |                    |
| `prometheus`              | `3.8.0`  | `3.8.1`  |                    |
| `alertmanager`            | `0.29.0` | `0.30.0` |                    |
| `victoria-logs`           | `1.41.0` | `1.43.1` |                    |
| `pgbackrest_exporter`     | `0.21.0` | `0.22.0` |                    |
| `grafana-victorialogs-ds` | `0.22.4` | `0.23.2` |                    |
{.wide .expand}




## 2025-12-16 {.update date="2025-12-16"}

| 名称                | 旧版本           | 新版本           | 备注     |
|---------------------|------------------|------------------|----------|
| `victoria-metrics`  | `1.131.0`        | `1.132.0`        |          |
| `victoria-logs`     | `1.40.0`         | `1.41.0`         |          |
| `blackbox_exporter` | `0.27.0`         | `0.28.0`         |          |
| `duckdb`            | `1.4.2`          | `1.4.3`          |          |
| `rclone`            | `1.72.0`         | `1.72.1`         |          |
| `pev2`              | `1.17.0`         | `1.19.0`         |          |
| `pg_exporter`       | `1.0.3`          | `1.1.0`          |          |
| `pig`               | `0.7.4`          | `0.8.0`          |          |
| `genai-toolbox`     | `0.22.0`         | `0.23.0`         |          |
| `minio`             | `20250907161309` | `20251203120000` | by pgsty |
{.wide .expand}




## 2025-12-04 {.update date="2025-12-04"}

| 名称                      | 旧版本    | 新版本      | 备注 |
|---------------------------|-----------|-------------|------|
| `rustfs`                  | -         | `1.0.0-a71` | 新增 |
| `seaweedfs`               | -         | `4.1.0`     | 新增 |
| `garage`                  | -         | `2.1.0`     | 新增 |
| `rclone`                  | `1.71.2`  | `1.72.0`    |      |
| `vector`                  | `0.51.0`  | `0.51.1`    |      |
| `prometheus`              | `3.7.3`   | `3.8.0`     |      |
| `victoria-metrics`        | `0.130.0` | `0.131.0`   |      |
| `victoria-logs`           | `0.38.0`  | `0.40.0`    |      |
| `victoria-traces`         | -         | `0.5.1`     | 新增 |
| `grafana-victorialogs-ds` | `0.22.1`  | `0.22.4`    |      |
| `redis_exporter`          | `1.80.0`  | `1.80.1`    |      |
| `mongodb_exporter`        | `0.47.1`  | `0.47.2`    |      |
| `genai-toolbox`           | `0.21.0`  | `0.22.0`    |      |
{.wide .expand}




## 2025-11-23 {.update date="2025-11-23"}

| 名称                         | 旧版本    | 新版本    | 备注                     |
|------------------------------|-----------|-----------|--------------------------|
| `pgschema`                   | -         | `1.4.2`   | 新增                     |
| `pgflo`                      | -         | `0.0.15`  | 新增                     |
| `vector`                     | `0.51.0`  | `0.51.1`  | 问题修复                 |
| `sealos`                     | `5.0.1`   | `5.1.1`   |                          |
| `etcd`                       | `3.6.5`   | `3.6.6`   |                          |
| `duckdb`                     | `1.4.1`   | `1.4.2`   |                          |
| `pg_exporter`                | `1.0.2`   | `1.0.3`   |                          |
| `pig`                        | `0.7.1`   | `0.7.2`   |                          |
| `grafana`                    | `12.1.0`  | `12.3.0`  |                          |
| `pg_timetable`               | `6.1.0`   | `6.2.0`   |                          |
| `genai-toolbox`              | `0.16.0`  | `0.21.0`  |                          |
| `timescaledb-tools`          | `0.18.0`  | `0.18.1`  | 从 PGSQL 移入 INFRA 仓库 |
| `timescaledb-event-streamer` | `0.12.0`  | `0.20.0`  |                          |
| `tigerbeetle`                | `0.16.60` | `0.16.65` |                          |
| `victoria-metrics`           | `1.129.1` | `1.130.0` |                          |
| `victoria-logs`              | `1.37.2`  | `1.38.0`  |                          |
| `grafana-victorialogs-ds`    | `0.21.4`  | `0.22.1`  |                          |
| `grafana-victoriametrics-ds` | `0.19.6`  | `0.19.7`  |                          |
| `grafana-plugins`            | `12.0.0`  | `12.3.0`  |                          |
{.wide .expand}




## 2025-11-11 {.update date="2025-11-11"}

| 名称                         | 旧版本    | 新版本    | 备注             |
|------------------------------|-----------|-----------|------------------|
| `grafana`                    | `12.1.0`  | `12.2.1`  | 下载地址发生变化 |
| `prometheus`                 | `3.6.0`   | `3.7.3`   |                  |
| `pushgateway`                | `1.11.1`  | `1.11.2`  |                  |
| `alertmanager`               | `0.28.1`  | `0.29.0`  |                  |
| `nginx_exporter`             | `1.5.0`   | `1.5.1`   |                  |
| `node_exporter`              | `1.9.1`   | `1.10.2`  |                  |
| `pgbackrest_exporter`        | `0.20.0`  | `0.21.0`  |                  |
| `redis_exporter`             | `1.77.0`  | `1.80.0`  |                  |
| `duckdb`                     | `1.4.0`   | `1.4.1`   |                  |
| `dblab`                      | `0.33.0`  | `0.34.2`  |                  |
| `pg_timetable`               | `5.13.0`  | `6.1.0`   |                  |
| `vector`                     | `0.50.0`  | `0.51.0`  |                  |
| `rclone`                     | `1.71.1`  | `1.71.2`  |                  |
| `victoria-metrics`           | `1.126.0` | `1.129.1` |                  |
| `victoria-logs`              | `1.35.0`  | `1.37.2`  |                  |
| `grafana-victorialogs-ds`    | `0.21.0`  | `0.21.4`  |                  |
| `grafana-victoriametrics-ds` | `0.19.4`  | `0.19.6`  |                  |
| `grafana-infinity-ds`        | `3.5.0`   | `3.6.0`   |                  |
| `genai-toolbox`              | `0.16.0`  | `0.18.0`  |                  |
| `pev2`                       | `1.16.0`  | `1.17.0`  |                  |
| `pig`                        | `0.6.2`   | `0.7.1`   |                  |
{.wide .expand}




## 2025-10-18 {.update date="2025-10-18"}

| 名称                         | 旧版本           | 新版本           | 备注 |
|------------------------------|------------------|------------------|------|
| `prometheus`                 | `3.5.0`          | `3.6.0`          |      |
| `nginx_exporter`             | `1.4.2`          | `1.5.0`          |      |
| `mysqld_exporter`            | `0.17.2`         | `0.18.0`         |      |
| `redis_exporter`             | `1.75.0`         | `1.77.0`         |      |
| `mongodb_exporter`           | `0.47.0`         | `0.47.1`         |      |
| `victoria-metrics`           | `1.121.0`        | `1.126.0`        |      |
| `victoria-logs`              | `1.25.1`         | `1.35.0`         |      |
| `duckdb`                     | `1.3.2`          | `1.4.0`          |      |
| `etcd`                       | `3.6.4`          | `3.6.5`          |      |
| `restic`                     | `0.18.0`         | `0.18.1`         |      |
| `tigerbeetle`                | `0.16.54`        | `0.16.60`        |      |
| `grafana-victorialogs-ds`    | `0.19.3`         | `0.21.0`         |      |
| `grafana-victoriametrics-ds` | `0.18.3`         | `0.19.4`         |      |
| `grafana-infinity-ds`        | `3.3.0`          | `3.5.0`          |      |
| `genai-toolbox`              | `0.9.0`          | `0.16.0`         |      |
| `grafana`                    | `12.1.0`         | `12.2.0`         |      |
| `vector`                     | `0.49.0`         | `0.50.0`         |      |
| `rclone`                     | `1.70.3`         | `1.71.1`         |      |
| `minio`                      | `20250723155402` | `20250907161309` |      |
| `mcli`                       | `20250721052808` | `20250813083541` |      |
{.wide .expand}




## 2025-08-15 {.update date="2025-08-15"}

| 名称                         | 旧版本    | 新版本    | 备注 |
|------------------------------|-----------|-----------|------|
| `grafana`                    | `12.0.0`  | `12.1.0`  |      |
| `pg_exporter`                | `1.0.1`   | `1.0.2`   |      |
| `pig`                        | `0.6.0`   | `0.6.1`   |      |
| `vector`                     | `0.48.0`  | `0.49.0`  |      |
| `redis_exporter`             | `1.74.0`  | `1.75.0`  |      |
| `mongodb_exporter`           | `0.46.0`  | `0.47.0`  |      |
| `victoria-metrics`           | `1.121.0` | `1.123.0` |      |
| `victoria-logs`              | `1.25.0`  | `1.28.0`  |      |
| `grafana-victoriametrics-ds` | `0.17.0`  | `0.18.3`  |      |
| `grafana-victorialogs-ds`    | `0.18.3`  | `0.19.3`  |      |
| `grafana-infinity-ds`        | `3.3.0`   | `3.4.1`   |      |
| `etcd`                       | `3.6.1`   | `3.6.4`   |      |
| `ferretdb`                   | `2.3.1`   | `2.5.0`   |      |
| `tigerbeetle`                | `0.16.50` | `0.16.54` |      |
| `genai-toolbox`              | `0.9.0`   | `0.12.0`  |      |
{.wide .expand}




## 2025-07-24 {.update date="2025-07-24"}

| 名称       | 旧版本 | 新版本                 | 备注                     |
|------------|--------|------------------------|--------------------------|
| `ferretdb` | -      | `2.4.0`                | 与 documentdb 1.105 配合 |
| `etcd`     | -      | `3.6.3`                |                          |
| `minio`    | -      | `20250723155402`       |                          |
| `mcli`     | -      | `20250721052808`       |                          |
| `ivorysql` | -      | `4.5-0ffca11-20250709` | 修复 libxcrypt 依赖问题  |
{.wide .expand}




## 2025-07-16 {.update date="2025-07-16"}

| 名称                         | 旧版本    | 新版本    | 备注                    |
|------------------------------|-----------|-----------|-------------------------|
| `genai-toolbox`              | `0.8.0`   | `0.9.0`   | 各种 DBMS 的 MCP 工具箱 |
| `victoria-metrics`           | `1.120.0` | `1.121.0` | 拆分为各种包            |
| `victoria-logs`              | `1.24.0`  | `1.25.0`  | 拆分为各种包            |
| `prometheus`                 | `3.4.2`   | `3.5.0`   |                         |
| `duckdb`                     | `1.3.1`   | `1.3.2`   |                         |
| `etcd`                       | `3.6.1`   | `3.6.2`   |                         |
| `tigerbeetle`                | `0.16.48` | `0.16.50` |                         |
| `grafana-victoriametrics-ds` | `0.16.0`  | `0.17.0`  |                         |
| `rclone`                     | `1.69.3`  | `1.70.3`  |                         |
| `pig`                        | `0.5.0`   | `0.6.0`   |                         |
| `pev2`                       | `1.15.0`  | `1.16.0`  |                         |
| `pg_exporter`                | `1.0.0`   | `1.0.1`   |                         |
{.wide .expand}




## 2025-07-04 {.update date="2025-07-04"}

| 名称                         | 旧版本    | 新版本    | 备注 |
|------------------------------|-----------|-----------|------|
| `prometheus`                 | `3.4.1`   | `3.4.2`   | -    |
| `grafana`                    | `12.0.1`  | `12.0.2`  | -    |
| `vector`                     | `0.47.0`  | `0.48.0`  | -    |
| `rclone`                     | `1.69.0`  | `1.70.2`  | -    |
| `vip-manager`                | `3.0.0`   | `4.0.0`   | -    |
| `blackbox_exporter`          | `0.26.0`  | `0.27.0`  | -    |
| `redis_exporter`             | `1.72.1`  | `1.74.0`  | -    |
| `duckdb`                     | `1.3.0`   | `1.3.1`   | -    |
| `etcd`                       | `3.6.0`   | `3.6.1`   | -    |
| `ferretdb`                   | `2.2.0`   | `2.3.1`   | -    |
| `dblab`                      | `0.32.0`  | `0.33.0`  | -    |
| `tigerbeetle`                | `0.16.41` | `0.16.48` | -    |
| `grafana-victorialogs-ds`    | `0.16.3`  | `0.18.1`  | -    |
| `grafana-victoriametrics-ds` | `0.15.1`  | `0.16.0`  | -    |
| `grafana-infinity-ds`        | `3.2.1`   | `3.3.0`   | -    |
| `victoria-logs`              | `1.22.2`  | `1.24.0`  | -    |
| `victoria-metrics`           | `1.117.1` | `1.120.0` | -    |
{.wide .expand}




## 2025-06-01 {.update date="2025-06-01"}

| 名称                      | 旧版本 | 新版本    | 备注 |
|---------------------------|--------|-----------|------|
| `grafana`                 | -      | `12.0.1`  | -    |
| `prometheus`              | -      | `3.4.1`   | -    |
| `keepalived_exporter`     | -      | `1.7.0`   | -    |
| `redis_exporter`          | -      | `1.73.0`  | -    |
| `victoria-metrics`        | -      | `1.118.0` | -    |
| `victoria-logs`           | -      | `1.23.1`  | -    |
| `tigerbeetle`             | -      | `0.16.42` | -    |
| `grafana-victorialogs-ds` | -      | `0.17.0`  | -    |
| `grafana-infinity-ds`     | -      | `3.2.2`   | -    |
{.wide .expand}




## 2025-05-22 {.update date="2025-05-22"}

| 名称                         | 旧版本 | 新版本           | 备注                      |
|------------------------------|--------|------------------|---------------------------|
| `dblab`                      | -      | `0.32.0`         | -                         |
| `prometheus`                 | -      | `3.4.0`          | -                         |
| `duckdb`                     | -      | `1.3.0`          | -                         |
| `etcd`                       | -      | `3.6.0`          | -                         |
| `pg_exporter`                | -      | `1.0.0`          | -                         |
| `ferretdb`                   | -      | `2.2.0`          | -                         |
| `rclone`                     | -      | `1.69.3`         | -                         |
| `minio`                      | -      | `20250422221226` | 最后一个带管理 GUI 的版本 |
| `mcli`                       | -      | `20250416181326` | -                         |
| `nginx_exporter`             | -      | `1.4.2`          | -                         |
| `keepalived_exporter`        | -      | `1.6.2`          | -                         |
| `pgbackrest_exporter`        | -      | `0.20.0`         | -                         |
| `redis_exporter`             | -      | `1.27.1`         | -                         |
| `victoria-metrics`           | -      | `1.117.1`        | -                         |
| `victoria-logs`              | -      | `1.22.2`         | -                         |
| `pg_timetable`               | -      | `5.13.0`         | -                         |
| `tigerbeetle`                | -      | `0.16.41`        | -                         |
| `pev2`                       | -      | `1.15.0`         | -                         |
| `grafana`                    | -      | `12.0.0`         | -                         |
| `grafana-victorialogs-ds`    | -      | `0.16.3`         | -                         |
| `grafana-victoriametrics-ds` | -      | `0.15.1`         | -                         |
| `grafana-infinity-ds`        | -      | `3.2.1`          | -                         |
| `grafana-plugins`            | -      | `12.0.0`         | -                         |
{.wide .expand}




## 2025-04-23 {.update date="2025-04-23"}

| 名称                  | 旧版本 | 新版本           | 备注 |
|-----------------------|--------|------------------|------|
| `mtail`               | -      | `3.0.8`          | 新   |
| `pig`                 | -      | `0.4.0`          | -    |
| `pg_exporter`         | -      | `0.9.0`          | -    |
| `prometheus`          | -      | `3.3.0`          | -    |
| `pushgateway`         | -      | `1.11.1`         | -    |
| `keepalived_exporter` | -      | `1.6.0`          | -    |
| `redis_exporter`      | -      | `1.70.0`         | -    |
| `victoria-metrics`    | -      | `1.115.0`        | -    |
| `victoria-logs`       | -      | `1.20.0`         | -    |
| `duckdb`              | -      | `1.2.2`          | -    |
| `pg_timetable`        | -      | `5.12.0`         | -    |
| `vector`              | -      | `0.46.1`         | -    |
| `minio`               | -      | `20250422221226` | -    |
| `mcli`                | -      | `20250416181326` | -    |
{.wide .expand}




## 2025-04-05 {.update date="2025-04-05"}

| 名称               | 旧版本 | 新版本           | 备注 |
|--------------------|--------|------------------|------|
| `pig`              | -      | `0.3.4`          | -    |
| `etcd`             | -      | `3.5.21`         | -    |
| `restic`           | -      | `0.18.0`         | -    |
| `ferretdb`         | -      | `2.1.0`          | -    |
| `tigerbeetle`      | -      | `0.16.34`        | -    |
| `pg_exporter`      | -      | `0.8.1`          | -    |
| `node_exporter`    | -      | `1.9.1`          | -    |
| `grafana`          | -      | `11.6.0`         | -    |
| `zfs_exporter`     | -      | `3.8.1`          | -    |
| `mongodb_exporter` | -      | `0.44.0`         | -    |
| `victoria-metrics` | -      | `1.114.0`        | -    |
| `minio`            | -      | `20250403145628` | -    |
| `mcli`             | -      | `20250403170756` | -    |
{.wide .expand}




## 2025-03-23 {.update date="2025-03-23"}

| 名称                  | 旧版本 | 新版本   | 备注     |
|-----------------------|--------|----------|----------|
| `etcd`                | -      | `3.5.20` | -        |
| `pgbackrest_exporter` | -      | `0.19.0` | 重新构建 |
| `victoria-logs`       | -      | `1.17.0` | -        |
| `victoria-logs-cli`   | -      | `1.17.0` | -        |
{.wide .expand}




## 2025-03-17 {.update date="2025-03-17"}

| 名称                         | 旧版本 | 新版本    | 备注 |
|------------------------------|--------|-----------|------|
| `kafka`                      | -      | `4.0.0`   | -    |
| `prometheus`                 | -      | `3.2.1`   | -    |
| `alertmanager`               | -      | `0.28.1`  | -    |
| `blackbox_exporter`          | -      | `0.26.0`  | -    |
| `node_exporter`              | -      | `1.9.0`   | -    |
| `mysqld_exporter`            | -      | `0.17.2`  | -    |
| `kafka_exporter`             | -      | `1.9.0`   | -    |
| `redis_exporter`             | -      | `1.69.0`  | -    |
| `duckdb`                     | -      | `1.2.1`   | -    |
| `etcd`                       | -      | `3.5.19`  | -    |
| `ferretdb`                   | -      | `2.0.0`   | -    |
| `tigerbeetle`                | -      | `0.16.31` | -    |
| `vector`                     | -      | `0.45.0`  | -    |
| `victoria-metrics`           | -      | `1.114.0` | -    |
| `victoria-logs`              | -      | `1.16.0`  | -    |
| `rclone`                     | -      | `1.69.1`  | -    |
| `pev2`                       | -      | `1.14.0`  | -    |
| `grafana-victorialogs-ds`    | -      | `0.16.0`  | -    |
| `grafana-victoriametrics-ds` | -      | `0.14.0`  | -    |
| `grafana-infinity-ds`        | -      | `3.0.0`   | -    |
| `timescaledb-event-streamer` | -      | `0.12.0`  | 新   |
| `restic`                     | -      | `0.17.3`  | 新   |
| `juicefs`                    | -      | `1.2.3`   | 新   |
{.wide .expand}




## 2025-02-12 {.update date="2025-02-12"}

| 名称                  | 旧版本           | 新版本           | 备注 |
|-----------------------|------------------|------------------|------|
| `pushgateway`         | `1.10.0`         | `1.11.0`         | -    |
| `alertmanager`        | `0.27.0`         | `0.28.0`         | -    |
| `nginx_exporter`      | `1.4.0`          | `1.4.1`          | -    |
| `pgbackrest_exporter` | `0.18.0`         | `0.19.0`         | -    |
| `redis_exporter`      | `1.66.0`         | `1.67.0`         | -    |
| `mongodb_exporter`    | `0.43.0`         | `0.43.1`         | -    |
| `victoria-metrics`    | `1.107.0`        | `1.111.0`        | -    |
| `victoria-logs`       | `1.3.2`          | `1.9.1`          | -    |
| `duckdb`              | `1.1.3`          | `1.2.0`          | -    |
| `etcd`                | `3.5.17`         | `3.5.18`         | -    |
| `pg_timetable`        | `5.10.0`         | `5.11.0`         | -    |
| `ferretdb`            | `1.24.0`         | `2.0.0`          | -    |
| `tigerbeetle`         | `0.16.13`        | `0.16.27`        | -    |
| `grafana`             | `11.4.0`         | `11.5.1`         | -    |
| `vector`              | `0.43.1`         | `0.44.0`         | -    |
| `minio`               | `20241218131544` | `20250207232109` | -    |
| `mcli`                | `20241121172154` | `20250208191421` | -    |
| `rclone`              | `1.68.2`         | `1.69.0`         | -    |
{.wide .expand}




## 2024-11-19 {.update date="2024-11-19"}

| 名称                  | 旧版本    | 新版本    | 备注 |
|-----------------------|-----------|-----------|------|
| `prometheus`          | `2.54.0`  | `3.0.0`   | -    |
| `victoria-metrics`    | `1.102.1` | `1.106.1` | -    |
| `victoria-logs`       | `0.28.0`  | `1.0.0`   | -    |
| `mysqld_exporter`     | `0.15.1`  | `0.16.0`  | -    |
| `redis_exporter`      | `1.62.0`  | `1.66.0`  | -    |
| `mongodb_exporter`    | `0.41.2`  | `0.42.0`  | -    |
| `keepalived_exporter` | `1.3.3`   | `1.4.0`   | -    |
| `duckdb`              | `1.1.2`   | `1.1.3`   | -    |
| `etcd`                | `3.5.16`  | `3.5.17`  | -    |
| `tigerbeetle`         | `16.8`    | `0.16.13` | -    |
| `grafana`             | -         | `11.3.0`  | -    |
| `vector`              | -         | `0.42.0`  | -    |
{.wide .expand}
