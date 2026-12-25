---
title: openHalo
weight: 2110
description: 基于 PostgreSQL 19 的 MySQL 协议兼容内核
icon: fa-solid fa-sync
module: [PGSQL]
categories: [概念]
---

OpenHalo 19 基于 PostgreSQL 19.0，通过与内核配套的 `aux_mysql` 2.0 提供 MySQL 协议与 SQL 方言支持。Pigsty 在 EL 9/10、Debian 12/13、Ubuntu 22.04/24.04/26.04 的 x86_64 和 aarch64 上提供 `openhalo-19` 包别名。

EL10 和 Debian 13 仍可取得历史包 `openhalodb-14`（包版本 1.0），其 SQL 版本以 `openHalo 14.18` 开头。当前 `fork/halo` 模板使用 `openhalodb-19`。 [**完整版本字符串**](/docs/pgsql/kernel/#openhalo) · [**OpenHalo 19.0.0 中文手册**](https://doc.pg.center/openhalo/zh/v19.0/)

## 快速开始

在 v4.7.0 源码目录生成 [**`fork/halo` 清单**](/docs/conf/mysql/)，核对清单后部署：

```bash
./configure -g -c fork/halo
./deploy.yml
```

## 配置

模板安装 `openhalodb-19` 到 `/usr/halo-19`，预加载 `aux_mysql`，并在 `postgres` 数据库创建该扩展。

```yaml
pg_mode: mysql
pg_version: 19
pg_packages: [ openhalo-19, pgsql-common ]
pg_libs: 'aux_mysql, pg_stat_statements, auto_explain'
pg_databases:
  - { name: postgres, extensions: [aux_mysql] }
```

## 使用

PG 客户端使用 `5432`，MySQL 客户端使用 `3306`。MySQL 连接进入 PostgreSQL 的 `postgres` 数据库，MySQL 数据库名对应其中的 schema。可用清单中创建的业务用户分别测试两种协议：

### 客户端访问

```bash
psql -h 10.10.10.10 -U dbuser_meta -d meta
mysql -h 10.10.10.10 -P 3306 -u dbuser_meta -p
```

## 兼容参数 {#配置-1}

`mysql.listener_on` 默认开启。`mysql.port` 默认为 `3306`，`mysql.listen_addresses` 默认沿用 PostgreSQL 的 `listen_addresses`。变更这些监听参数后需要重启。`mysql.database` 默认是 `postgres`，模板在该库预先创建 `aux_mysql`，普通业务用户即可通过 MySQL 协议连接。

## 修改说明

在 PG 连接中执行 `SHOW openhalo.version`，或在 MySQL 连接中执行 `SELECT @@version_comment`，可确认运行的是 OpenHalo 19.0.0。`mysql.halo_mysql_version` 单独控制客户端握手所用的 MySQL 兼容版本。

## 可用扩展

PG19 版本将协议处理和 MySQL 语义移入 `aux_mysql`，内核与扩展必须配套。第三方 C 扩展需要针对匹配的 OpenHalo 头文件重新编译和验证。监听地址、端口和客户端兼容范围见 [**OpenHalo 19 手册**](https://github.com/pgsty/openhalo/blob/v19.0.0/contrib/aux_mysql/README.md)。
