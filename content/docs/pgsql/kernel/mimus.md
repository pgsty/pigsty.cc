---
title: Mimus
weight: 2118
description: 在 Pigsty 中使用基于 PostgreSQL 19 的 Mimus 内核，查询内核版本并启用配套的协议与加密扩展。
icon: fa-solid fa-microchip
module: [PGSQL]
categories: [概念]
---

Mimus 19.0.1 基于 PostgreSQL 19.0。Pigsty 的内核包名是 `mimus-19`，安装在 `/usr/mimus-19`。通过 PostgreSQL 连接执行 `SELECT version();`，返回值以 `PostgreSQL 19.0 (Mimus 19.0.1)` 开头，后面是目标架构和编译器信息。 [**EL10 和 Debian 13 的完整版本字符串**](/docs/pgsql/kernel/#mimus)

## 快速开始

Mimus 19 软件包覆盖 EL 9/10、Debian 12/13 和 Ubuntu 22.04/24.04/26.04 的 `x86_64` 与 `aarch64` 架构。在包含 `conf/fork/mimus.yml` 的 Pigsty 开发版源码目录中，可使用 [**单节点模板**](/docs/conf/mimus/) 部署。

```bash
./bootstrap
./configure -c fork/mimus -g
./deploy.yml -i pigsty.yml -l 'localhost,pg-meta'
```

此时 PostgreSQL 已预加载 `pg_tde`，新建普通表仍使用 `heap`。要启用加密，请按 [单节点透明加密指南](/docs/pgsql/admin/tde/) 运行 `vault.yml` 和 `pgsql-tde.yml`，再单独启用 WAL 加密。

## 配置与运维说明

`fork/mimus` 模板使用 `pg_mode: mimus`，安装内核与常用工具（`pg_packages: [ mimus, pgsql-common ]`）以及全部 17 个 Mimus 扩展包（`pg_extensions: [ mimus-extra ]`）。单节点示例在 `mimus` 数据库启用 `pg_tde` 和 `pg_mysql`（MySQL 协议默认监听 `127.0.0.1:3306`），可通过 MySQL 创建加密表，再从 PostgreSQL 查询。 [**Mimus 配置模板**](/docs/conf/mimus/)

开发版模板针对 `pg_mode: mimus` 做了以下配置。

- **备份校验（`checksum-page=n`）**：由于 `pg_tde` 会对 8 KiB 表数据页执行存储层加密，pgBackRest 配置会自动设置 `checksum-page=n`。差异与增量备份会继承前一次备份的该设置，对已有备份链切换此参数后，请先在主库执行一次全量备份（`/pg/bin/pg-backup full`）。
- Patroni 通过 `/pg/bin/pg-tde-basebackup` 建立副本。源库的 `mimus_wal_requires_tde` 为 `on` 时使用 `fetch`，为 `off` 时使用 `stream`。使用 `fetch` 时，副本需要能够读取密钥，源库的 `wal_keep_size` 要足以保留整个基础备份期间的 WAL。 启用 WAL 加密时，请先保护备份仓库并配置 [**`pgbackrest_tde_wal`**](/docs/pgsql/param/#pgbackrest_tde_wal)。
- **原生 `REPACK`**：Mimus 19 提供 PostgreSQL 19 原生 `REPACK` 命令，Pigsty 默认初始化清单（`pg_default_extensions`）会自动跳过外部扩展 `pg_repack`。

协议兼容范围、扩展用法和内核配置见 [**Mimus 中文手册**](https://mimus.pgsty.com/zh/docs/)。
