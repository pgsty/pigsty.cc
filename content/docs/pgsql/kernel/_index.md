---
title: 内核分支
weight: 2150
description: 点击内核名查功能与手册，点击版号对照 EL10 和 Debian 13 的完整版本字符串。
icon: fa-solid fa-code-branch
module: [PGSQL]
categories: [参考, 概念]
page_width: wide
no_list: true
---

除原生 PostgreSQL 外，Pigsty v4.7 提供 **{{< param pg_kernel_count >}} 种内核与方案**，包括 10 个内核分支和 Supabase、Citus、DocumentDB 三种方案。下表还列出纳管、企业定制和试点项目。选择部署模板时，请核对 [**内核模式**](/docs/pgsql/config/kernel/) 与 [**可选大版本**](/docs/concept/iac/configure/#功能说明)。

| 内核 | 核心特性 | 版本导航 · [SQL 原文](#版本) |
| :--- | :--- | :--- |
| [**PostgreSQL**](#about-postgres) | 原生内核与扩展 | [19.0](#postgres-19)、[18.7](#postgres-18)、[17.12](#postgres-17)、[16.16](#postgres-16)、[15.20](#postgres-15) |
| [**Supabase**](#about-supabase) | 后端即服务 | 自建版 v0.8.6 · [默认宿主 PG18](#postgres-18) |
| [**Citus**](#about-citus) | 水平分片与多租户 | 扩展 15.0.0、14.4.1、13.6.0 · [宿主 PG](#postgres-19) |
| [**Mimus**](#about-mimus) | 多协议与透明加密 | [19.0.2](/docs/pgsql/kernel/mimus/) · [19.0.1 实测](#mimus) |
| [**Babelfish**](#about-babelfish) | SQL Server 兼容 | [7.0.0-alpha1](#babelfish-19)、[6.2.0](#babelfish)、[5.7.0](#babelfish-17) |
| [**IvorySQL**](#about-ivorysql) | Oracle 语法与 PL/SQL | [6.0](#ivorysql)、[5.6](#ivorysql-18)、[4.6](#ivorysql-17)、[3.4](#ivorysql-16)、[2.3](#ivorysql-15) |
| [**OpenHalo**](#about-openhalo) | MySQL 协议与方言 | [19.0.0](#openhalo)、[1.0（PG14）](#openhalo-14) |
| [**Percona**](#about-percona) | 表与 WAL 透明加密 | [19.0.1](#percona)、[18.7.1](#percona-18) |
| [**DocumentDB**](#about-documentdb) | MongoDB 协议与 BSON | 扩展 1.2 · [默认宿主 PG18](#postgres-18) |
| [**OrioleDB**](#about-orioledb) | UNDO 与索引组织表 | 1.10.3 · [PG18](#orioledb)、[PG17](#orioledb-17)、[PG16](#orioledb-16) |
| [**PolarDB**](#about-polardb) | 共享存储 | [17.12.1.0](#polardb) |
| [**Cloudberry**](#about-cloudberry) | MPP 并行数仓 | [2.2.0-incubating](#cloudberry) |
| [**AgensGraph**](#about-agensgraph) | 属性图与 Cypher | [2.18.6.1](#agensgraph)、[2.17.0](#agensgraph-17) |
| [**pgEdge**](#about-pgedge) | Spock 多主复制 | 5.0.15 · [PG19](#pgedge)、[PG18](#pgedge-18)、[PG17](#pgedge-17)、[PG16](#pgedge-16)、[PG15](#pgedge-15) |
| [**Greenplum**](#about-greenplum) | MPP 数仓纳管 | 6（EL7）、7（EL8） |
| [**PolarDB for Oracle**](#about-polardb-o) | Oracle 兼容模式 | PG14 · 企业定制 |
| [**Neon**](#about-neon) | 弹性计算与数据库分支 | Pigsty 试点方案 |
| [**PostgresML**](#about-pgml) | SQL 模型训练与推理 | pgml 2.10.0 · [宿主 PG17](#postgres-17) |
{#catalog .full-width .kernel-matrix}

![Pigsty 的 PGSQL Instances 面板并列显示多个 PostgreSQL 内核](/img/pigsty/pg-forks.webp)
{caption="同一套 Pigsty 监控中的不同内核。Kernel 列标识内核，Ver 列显示实例的 PostgreSQL 版本。"}

## 完整版本号 {#版本}

2026 年 12 月 11 日在 **Rocky Linux 10.3** 和 **Debian 13.8** 上执行了 `SELECT version();`，覆盖 10 个分支的 25 个内核包，以及原生 PostgreSQL 15–19。每个版本按 x86_64、ARM64 分两行。包版本下方是服务端返回的完整字符串。

| 内核 / 架构 | EL10 | Debian 13 |
| :--- | :--- | :--- |
| <a id="mimus" href="#about-mimus">mimus-19</a> <small>x86_64</small> | <small>`19.0.1-1PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (Mimus 19.0.1) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0.1-1PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (Mimus 19.0.1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-mimus">mimus-19</a> <small>ARM64</small> | <small>`19.0.1-1PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (Mimus 19.0.1) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0.1-1PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (Mimus 19.0.1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="babelfish-19" href="#about-babelfish">babelfish-19</a> <small>x86_64</small> | <small>`7.0.0~alpha1-1PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (Babelfish 7.0.0-alpha1) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`7.0.0~alpha1-1PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (Babelfish 7.0.0-alpha1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-babelfish">babelfish-19</a> <small>ARM64</small> | <small>`7.0.0~alpha1-1PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (Babelfish 7.0.0-alpha1) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`7.0.0~alpha1-1PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (Babelfish 7.0.0-alpha1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="babelfish" href="#about-babelfish">babelfish-18</a> <small>x86_64</small> | <small>`6.2.0-3PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (Babelfish 6.2.0) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`6.2.0-3PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (Babelfish 6.2.0) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-babelfish">babelfish-18</a> <small>ARM64</small> | <small>`6.2.0-3PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (Babelfish 6.2.0) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`6.2.0-3PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (Babelfish 6.2.0) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="babelfish-17" href="#about-babelfish">babelfish-17</a> <small>x86_64</small> | <small>`5.7.0-2PGSTY.el10`</small><pre><code>PostgreSQL 17.11 (Babelfish 5.7.0) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`5.7.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.11 (Babelfish 5.7.0) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-babelfish">babelfish-17</a> <small>ARM64</small> | <small>`5.7.0-2PGSTY.el10`</small><pre><code>PostgreSQL 17.11 (Babelfish 5.7.0) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`5.7.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.11 (Babelfish 5.7.0) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="ivorysql" href="#about-ivorysql">ivorysql-19</a> <small>x86_64</small> | <small>`6.0-2PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (IvorySQL 6.0) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`6.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (IvorySQL 6.0) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-ivorysql">ivorysql-19</a> <small>ARM64</small> | <small>`6.0-2PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (IvorySQL 6.0) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`6.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (IvorySQL 6.0) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="ivorysql-18" href="#about-ivorysql">ivorysql-18</a> <small>x86_64</small> | <small>`5.6-2PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (IvorySQL 5.6) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`5.6-2PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (IvorySQL 5.6) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-ivorysql">ivorysql-18</a> <small>ARM64</small> | <small>`5.6-2PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (IvorySQL 5.6) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`5.6-2PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (IvorySQL 5.6) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="ivorysql-17" href="#about-ivorysql">ivorysql-17</a> <small>x86_64</small> | <small>`4.6-1PGSTY.el10`</small><pre><code>PostgreSQL 17.6 (IvorySQL 4.6) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`4.6-1PGSTY~trixie`</small><pre><code>PostgreSQL 17.6 (IvorySQL 4.6) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-ivorysql">ivorysql-17</a> <small>ARM64</small> | <small>`4.6-1PGSTY.el10`</small><pre><code>PostgreSQL 17.6 (IvorySQL 4.6) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`4.6-1PGSTY~trixie`</small><pre><code>PostgreSQL 17.6 (IvorySQL 4.6) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="ivorysql-16" href="#about-ivorysql">ivorysql-16</a> <small>x86_64</small> | <small>`3.4-1PGSTY.el10`</small><pre><code>PostgreSQL 16.4 (IvorySQL 3.4) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`3.4-1PGSTY~trixie`</small><pre><code>PostgreSQL 16.4 (IvorySQL 3.4) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-ivorysql">ivorysql-16</a> <small>ARM64</small> | <small>`3.4-1PGSTY.el10`</small><pre><code>PostgreSQL 16.4 (IvorySQL 3.4) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`3.4-1PGSTY~trixie`</small><pre><code>PostgreSQL 16.4 (IvorySQL 3.4) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="ivorysql-15" href="#about-ivorysql">ivorysql-15</a> <small>x86_64</small> | <small>`2.3-1PGSTY.el10`</small><pre><code>PostgreSQL 15.3 (IvorySQL 2.3) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`2.3-1PGSTY~trixie`</small><pre><code>PostgreSQL 15.3 (IvorySQL 2.3) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-ivorysql">ivorysql-15</a> <small>ARM64</small> | <small>`2.3-1PGSTY.el10`</small><pre><code>PostgreSQL 15.3 (IvorySQL 2.3) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`2.3-1PGSTY~trixie`</small><pre><code>PostgreSQL 15.3 (IvorySQL 2.3) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="openhalo" href="#about-openhalo">openhalodb-19</a> <small>x86_64</small> | <small>`19.0.0-2PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (openHalo 19.0.0) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (openHalo 19.0.0) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-openhalo">openhalodb-19</a> <small>ARM64</small> | <small>`19.0.0-2PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (openHalo 19.0.0) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (openHalo 19.0.0) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="openhalo-14" href="#about-openhalo">openhalodb-14</a> <small>x86_64</small> | <small>`1.0-2PIGSTY.el10`</small><pre><code>openHalo 14.18 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`1.0-2PIGSTY~trixie`</small><pre><code>openHalo 14.18 on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-openhalo">openhalodb-14</a> <small>ARM64</small> | <small>`1.0-2PIGSTY.el10`</small><pre><code>openHalo 14.18 on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`1.0-2PIGSTY~trixie`</small><pre><code>openHalo 14.18 on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="percona" href="#about-percona">pgtde-19</a> <small>x86_64</small> | <small>`19.0-4PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (Percona Server for PostgreSQL 19.0.1) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0-4PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (Percona Server for PostgreSQL 19.0.1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-percona">pgtde-19</a> <small>ARM64</small> | <small>`19.0-4PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (Percona Server for PostgreSQL 19.0.1) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0-4PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (Percona Server for PostgreSQL 19.0.1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="percona-18" href="#about-percona">pgtde-18</a> <small>x86_64</small> | <small>`18.7-4PGSTY.el10`</small><pre><code>PostgreSQL 18.7 (Percona Server for PostgreSQL 18.7.1) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`18.7-4PGSTY~trixie`</small><pre><code>PostgreSQL 18.7 (Percona Server for PostgreSQL 18.7.1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-percona">pgtde-18</a> <small>ARM64</small> | <small>`18.7-4PGSTY.el10`</small><pre><code>PostgreSQL 18.7 (Percona Server for PostgreSQL 18.7.1) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`18.7-4PGSTY~trixie`</small><pre><code>PostgreSQL 18.7 (Percona Server for PostgreSQL 18.7.1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="orioledb" href="#about-orioledb">orioledb-18</a> <small>x86_64</small> | <small>`1.10.3-2PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (OrioleDB 1.10.3) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`1.10.3-2PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (OrioleDB 1.10.3) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-orioledb">orioledb-18</a> <small>ARM64</small> | <small>`1.10.3-2PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (OrioleDB 1.10.3) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`1.10.3-2PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (OrioleDB 1.10.3) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="orioledb-17" href="#about-orioledb">orioledb-17</a> <small>x86_64</small> | <small>`1.10.3-2PGSTY.el10`</small><pre><code>PostgreSQL 17.11 (OrioleDB 1.10.3) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`1.10.3-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.11 (OrioleDB 1.10.3) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-orioledb">orioledb-17</a> <small>ARM64</small> | <small>`1.10.3-2PGSTY.el10`</small><pre><code>PostgreSQL 17.11 (OrioleDB 1.10.3) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`1.10.3-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.11 (OrioleDB 1.10.3) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="orioledb-16" href="#about-orioledb">orioledb-16</a> <small>x86_64</small> | <small>`1.10.3-2PGSTY.el10`</small><pre><code>PostgreSQL 16.15 (OrioleDB 1.10.3) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`1.10.3-2PGSTY~trixie`</small><pre><code>PostgreSQL 16.15 (OrioleDB 1.10.3) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-orioledb">orioledb-16</a> <small>ARM64</small> | <small>`1.10.3-2PGSTY.el10`</small><pre><code>PostgreSQL 16.15 (OrioleDB 1.10.3) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`1.10.3-2PGSTY~trixie`</small><pre><code>PostgreSQL 16.15 (OrioleDB 1.10.3) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="polardb" href="#about-polardb">polardb-17</a> <small>x86_64</small> | <small>`17.12.1.0-2PGSTY.el10`</small><pre><code>PostgreSQL 17.12 (PolarDB 17.12.1.0) on x86_64-linux-gnu, build 479fdbb0</code></pre> | <small>`17.12.1.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.12 (PolarDB 17.12.1.0) on x86_64-linux-gnu, build 479fdbb0</code></pre> |
| <a href="#about-polardb">polardb-17</a> <small>ARM64</small> | <small>`17.12.1.0-2PGSTY.el10`</small><pre><code>PostgreSQL 17.12 (PolarDB 17.12.1.0) on aarch64-linux-gnu, build 479fdbb0</code></pre> | <small>`17.12.1.0-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.12 (PolarDB 17.12.1.0) on aarch64-linux-gnu, build 479fdbb0</code></pre> |
| <a id="cloudberry" href="#about-cloudberry">cloudberry</a> <small>x86_64</small> | <small>`2.2.0-1PGSTY.el10`</small><pre><code>PostgreSQL 14.10 (Apache Cloudberry 2.2.0-incubating build 13d3c58eaa0) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit compiled on Nov  3 2026 00:00:00</code></pre> | <small>`2.2.0-1PGSTY~trixie`</small><pre><code>PostgreSQL 14.10 (Apache Cloudberry 2.2.0-incubating build 13d3c58eaa0) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit compiled on Nov  3 2026 04:00:00</code></pre> |
| <a href="#about-cloudberry">cloudberry</a> <small>ARM64</small> | <small>`2.2.0-1PGSTY.el10`</small><pre><code>PostgreSQL 14.10 (Apache Cloudberry 2.2.0-incubating build 13d3c58eaa0) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit compiled on Nov  3 2026 00:00:00</code></pre> | <small>`2.2.0-1PGSTY~trixie`</small><pre><code>PostgreSQL 14.10 (Apache Cloudberry 2.2.0-incubating build 13d3c58eaa0) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit compiled on Nov  3 2026 04:00:00</code></pre> |
| <a id="agensgraph" href="#about-agensgraph">agensgraph-18</a> <small>x86_64</small> | <small>`2.18.6.1-1PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (AgensGraph 2.18.6.1) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`2.18.6.1-1PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (AgensGraph 2.18.6.1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-agensgraph">agensgraph-18</a> <small>ARM64</small> | <small>`2.18.6.1-1PGSTY.el10`</small><pre><code>PostgreSQL 18.6 (AgensGraph 2.18.6.1) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`2.18.6.1-1PGSTY~trixie`</small><pre><code>PostgreSQL 18.6 (AgensGraph 2.18.6.1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="agensgraph-17" href="#about-agensgraph">agensgraph-17</a> <small>x86_64</small> | <small>`2.17.0-1PIGSTY.el10`</small><pre><code>PostgreSQL 17.10 (AgensGraph 2.17.0) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`2.17.0-1PIGSTY~trixie`</small><pre><code>PostgreSQL 17.10 (AgensGraph 2.17.0) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-agensgraph">agensgraph-17</a> <small>ARM64</small> | <small>`2.17.0-1PIGSTY.el10`</small><pre><code>PostgreSQL 17.10 (AgensGraph 2.17.0) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`2.17.0-1PIGSTY~trixie`</small><pre><code>PostgreSQL 17.10 (AgensGraph 2.17.0) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="pgedge" href="#about-pgedge">pgedge-19</a> <small>x86_64</small> | <small>`19.0-1PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0-1PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-pgedge">pgedge-19</a> <small>ARM64</small> | <small>`19.0-1PGSTY.el10`</small><pre><code>PostgreSQL 19.0 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`19.0-1PGSTY~trixie`</small><pre><code>PostgreSQL 19.0 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="pgedge-18" href="#about-pgedge">pgedge-18</a> <small>x86_64</small> | <small>`18.7-2PGSTY.el10`</small><pre><code>PostgreSQL 18.7 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`18.7-2PGSTY~trixie`</small><pre><code>PostgreSQL 18.7 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-pgedge">pgedge-18</a> <small>ARM64</small> | <small>`18.7-2PGSTY.el10`</small><pre><code>PostgreSQL 18.7 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`18.7-2PGSTY~trixie`</small><pre><code>PostgreSQL 18.7 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="pgedge-17" href="#about-pgedge">pgedge-17</a> <small>x86_64</small> | <small>`17.12-3PGSTY.el10`</small><pre><code>PostgreSQL 17.12 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`17.12-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.12 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-pgedge">pgedge-17</a> <small>ARM64</small> | <small>`17.12-3PGSTY.el10`</small><pre><code>PostgreSQL 17.12 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`17.12-2PGSTY~trixie`</small><pre><code>PostgreSQL 17.12 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="pgedge-16" href="#about-pgedge">pgedge-16</a> <small>x86_64</small> | <small>`16.16-2PGSTY.el10`</small><pre><code>PostgreSQL 16.16 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`16.16-2PGSTY~trixie`</small><pre><code>PostgreSQL 16.16 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-pgedge">pgedge-16</a> <small>ARM64</small> | <small>`16.16-2PGSTY.el10`</small><pre><code>PostgreSQL 16.16 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`16.16-2PGSTY~trixie`</small><pre><code>PostgreSQL 16.16 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="pgedge-15" href="#about-pgedge">pgedge-15</a> <small>x86_64</small> | <small>`15.20-2PGSTY.el10`</small><pre><code>PostgreSQL 15.20 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`15.20-2PGSTY~trixie`</small><pre><code>PostgreSQL 15.20 (pgEdge 5.0.15) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-pgedge">pgedge-15</a> <small>ARM64</small> | <small>`15.20-2PGSTY.el10`</small><pre><code>PostgreSQL 15.20 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.3.1 20251022 (Red Hat 14.3.1-4), 64-bit</code></pre> | <small>`15.20-2PGSTY~trixie`</small><pre><code>PostgreSQL 15.20 (pgEdge 5.0.15) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="postgres-19" href="#about-postgres">PostgreSQL 19</a> <small>x86_64</small> | <small>`postgresql19-server 19.0-1PGDG.rhel10.3`</small><pre><code>PostgreSQL 19.0 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-19 19.0-2.pgdg13+1`</small><pre><code>PostgreSQL 19.0 (Debian 19.0-2.pgdg13+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-postgres">PostgreSQL 19</a> <small>ARM64</small> | <small>`postgresql19-server 19.0-1PGDG.rhel10.3`</small><pre><code>PostgreSQL 19.0 on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-19 19.0-2.pgdg13+1`</small><pre><code>PostgreSQL 19.0 (Debian 19.0-2.pgdg13+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="postgres-18" href="#about-postgres">PostgreSQL 18</a> <small>x86_64</small> | <small>`postgresql18-server 18.7-1PGDG.rhel10.3`</small><pre><code>PostgreSQL 18.7 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-18 18.7-1.pgdg13+5`</small><pre><code>PostgreSQL 18.7 (Debian 18.7-1.pgdg13+5) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-postgres">PostgreSQL 18</a> <small>ARM64</small> | <small>`postgresql18-server 18.7-2PGDG.rhel10.3`</small><pre><code>PostgreSQL 18.7 on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-18 18.7-1.pgdg13+5`</small><pre><code>PostgreSQL 18.7 (Debian 18.7-1.pgdg13+5) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="postgres-17" href="#about-postgres">PostgreSQL 17</a> <small>x86_64</small> | <small>`postgresql17-server 17.12-1PGDG.rhel10.3`</small><pre><code>PostgreSQL 17.12 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-17 17.12-1.pgdg13+1`</small><pre><code>PostgreSQL 17.12 (Debian 17.12-1.pgdg13+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-postgres">PostgreSQL 17</a> <small>ARM64</small> | <small>`postgresql17-server 17.12-2PGDG.rhel10.3`</small><pre><code>PostgreSQL 17.12 on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-17 17.12-1.pgdg13+1`</small><pre><code>PostgreSQL 17.12 (Debian 17.12-1.pgdg13+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="postgres-16" href="#about-postgres">PostgreSQL 16</a> <small>x86_64</small> | <small>`postgresql16-server 16.16-1PGDG.rhel10.3`</small><pre><code>PostgreSQL 16.16 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-16 16.16-1.pgdg13+1`</small><pre><code>PostgreSQL 16.16 (Debian 16.16-1.pgdg13+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-postgres">PostgreSQL 16</a> <small>ARM64</small> | <small>`postgresql16-server 16.16-2PGDG.rhel10.3`</small><pre><code>PostgreSQL 16.16 on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-16 16.16-1.pgdg13+1`</small><pre><code>PostgreSQL 16.16 (Debian 16.16-1.pgdg13+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a id="postgres-15" href="#about-postgres">PostgreSQL 15</a> <small>x86_64</small> | <small>`postgresql15-server 15.20-1PGDG.rhel10.3`</small><pre><code>PostgreSQL 15.20 on x86_64-pc-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-15 15.20-1.pgdg13+1`</small><pre><code>PostgreSQL 15.20 (Debian 15.20-1.pgdg13+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
| <a href="#about-postgres">PostgreSQL 15</a> <small>ARM64</small> | <small>`postgresql15-server 15.20-2PGDG.rhel10.3`</small><pre><code>PostgreSQL 15.20 on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.4.1 20260724 (Red Hat 14.4.1-5), 64-bit</code></pre> | <small>`postgresql-15 15.20-1.pgdg13+1`</small><pre><code>PostgreSQL 15.20 (Debian 15.20-1.pgdg13+1) on aarch64-unknown-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit</code></pre> |
{.full-width .matrix .kernel-versions}

## 内核与手册 {#kernels}

各项目的中文手册也可按版本在 [**PostgreSQL 文档中心**](https://doc.pg.center/zh/) 查阅。

### PostgreSQL {#about-postgres}

原生 PostgreSQL 是 Pigsty 的默认内核。v4.7.0 默认安装 PG18.7，在 EL10 和 Debian 13 上也可选择 PG15–19。扩展目录中有 {{< param pgext_count >}} 个已打包扩展，具体可安装的集合取决于系统、架构和 PG 大版本。 [**部署指南**](/docs/pgsql/kernel/postgres/) · [**PostgreSQL 中文手册**](https://pg.center/zh/docs/)

### Supabase {#about-supabase}

Supabase 在 PostgreSQL 之上提供认证、数据 API、实时订阅和对象存储。Pigsty 的自建模板使用 `self-hosted/v0.8.6` 服务栈，默认连接 PG18，也支持 PG15–17。数据库可以独立备份和切换主库，SQL 的 `version()` 返回宿主 PostgreSQL 的版本。 [**Pigsty 配置**](/docs/pgsql/kernel/supabase/) · [**Supabase 自建手册**](/docs/app/supabase/)

### Citus {#about-citus}

Citus 按分布键把表拆到多个 PostgreSQL 工作节点。以租户 ID 作为分布键时，同一租户的数据可以共置并在本地完成连接查询。PG17–19 对应 Citus 15.0.0，PG16 对应 14.4.1，PG15 对应 13.6.0。查询 `pg_extension` 可以取得当前数据库的 Citus 版本。 [**部署指南**](/docs/pgsql/kernel/citus/) · [**Citus 15.0.0 中文手册**](https://doc.pg.center/citus/zh/v15/)

### Mimus {#about-mimus}

Mimus 把多个协议入口接到同一个 PG19 实例。Pigsty 的示例组合使用 `pg_mysql` 和 `pg_tde`，让 MySQL 客户端建一张加密表，再用 PostgreSQL 客户端读取同一份数据。模板所需的扩展包和启用方式见配置指南。 [**Mimus 部署指南**](/docs/pgsql/kernel/mimus/) · [**配置示例**](/docs/conf/mimus/) · [**Mimus 中文手册**](https://mimus.pgsty.com/zh/docs/)

### Babelfish {#about-babelfish}

Babelfish 接受 SQL Server 客户端的 TDS 连接，数据库端解析 T-SQL。迁移应用时可沿用 SQL Server 驱动和 1433 端口，也可用 PostgreSQL 协议连接同一实例。`fork/mssql` 模板支持 PG17、PG18，仓库另有基于 PG19 的 7.0.0-alpha1 预发布包。 [**部署指南**](/docs/pgsql/kernel/babelfish/) · [**Babelfish 6.1.0 中文手册**](https://doc.pg.center/babelfish/zh/v6/)

### IvorySQL {#about-ivorysql}

IvorySQL 面向使用 Oracle SQL 和 PL/SQL 的应用，提供 Oracle 语法解析、兼容函数和 PL/iSQL 过程语言。Pigsty 模板在 5432 端口提供 PostgreSQL 语法、在 1521 端口提供 Oracle 语法，两者都使用 PostgreSQL 连接协议。`fork/ivory` 模板可选 PG18、PG19。 [**部署指南**](/docs/pgsql/kernel/ivorysql/) · [**IvorySQL 6.0 中文手册**](https://doc.pg.center/ivorysql/zh/v6.0/)

### OpenHalo {#about-openhalo}

OpenHalo 让 MySQL 客户端通过原有协议访问 PostgreSQL，并解析 MySQL 方言。当前模板使用基于 PG19 的内核，预加载 `aux_mysql` 2.0。历史包 `openhalodb-14` 的包版本是 1.0，服务端返回的产品名和版本为 `openHalo 14.18`。 [**部署指南**](/docs/pgsql/kernel/openhalo/) · [**OpenHalo 19.0.0 中文手册**](https://doc.pg.center/openhalo/zh/v19.0/)

### Percona Server for PostgreSQL {#about-percona}

Percona 的内核补丁为 `pg_tde` 提供存储层支持，可对表和 WAL 做透明加密。应用仍通过普通 SQL 读写数据，数据库按配置的密钥加解密。PG19 模板使用 Percona Server 19.0.1 和 `pg_tde` 2.3，两者有各自的版本号。 [**部署指南**](/docs/pgsql/kernel/percona/) · [**pg_tde 2.3.0 中文手册**](https://doc.pg.center/pg_tde/zh/v2.3/)

### DocumentDB {#about-documentdb}

DocumentDB 是 PostgreSQL 上的 BSON 文档数据库扩展。FerretDB 接受 MongoDB 驱动的请求并转交给 DocumentDB，事务和持久化由 PostgreSQL 负责。`fork/mongo` 模板支持 PG16–19，默认使用 PG18。`version()` 显示宿主内核的版本。 [**部署指南**](/docs/pgsql/kernel/documentdb/) · [**DocumentDB 1.3.0 中文手册**](https://doc.pg.center/documentdb/zh/v1.3/)

### OrioleDB {#about-orioledb}

OrioleDB 用索引组织表存储数据，将旧行版本保存在 UNDO 日志中，适用于频繁更新的 OLTP 负载，也支持 S3 存储。PG16、PG17、PG18 的内核包都包含 OrioleDB 1.10.3，各自的 PostgreSQL 基线不同。 [**部署指南**](/docs/pgsql/kernel/orioledb/) · [**OrioleDB 1.10.3 中文手册**](https://doc.pg.center/orioledb/zh/v1.10/)

### PolarDB for PostgreSQL {#about-polardb}

PolarDB 的共享存储架构允许多个计算节点访问同一份数据，应用沿用 PostgreSQL 驱动。Pigsty 的 `fork/polar` 模板固定使用 PG17，也提供本地存储下的 WAL 归档和备份配置。SQL 返回值末尾的 `479fdbb0` 是本次实测包的构建号。 [**部署指南**](/docs/pgsql/kernel/polardb/) · [**PolarDB 17.12.1.0 中文手册**](https://doc.pg.center/polardb/zh/v17/)

### Apache Cloudberry {#about-cloudberry}

Cloudberry 延续 Greenplum 的 MPP 架构，由协调节点安排查询，多个 segment 并行扫描和聚合数据。Pigsty 提供软件包与节点管理，集群初始化与扩容使用上游工具。实测版本取自协调节点的 utility 模式，包含构建号与编译时间。 [**纳管指南**](/docs/pgsql/kernel/cloudberry/) · [**Cloudberry 2.2.0-incubating 中文手册**](https://doc.pg.center/cloudberry/zh/v2.2/)

### AgensGraph {#about-agensgraph}

AgensGraph 在 PostgreSQL 中加入顶点、边和属性图模型，可以在一次查询中混用 SQL 与 openCypher。例如，先沿图中的边找出关联账户，再把结果与业务表连接。应用可继续使用 PostgreSQL 驱动与连接池。 [**部署指南**](/docs/pgsql/kernel/agensgraph/) · [**AgensGraph 2.18.6.1 中文手册**](https://doc.pg.center/agensgraph/zh/v2.18/)

### pgEdge {#about-pgedge}

pgEdge 将 Spock 随内核一起交付，可在多个可写节点间进行逻辑复制，适合需要在不同地点就近写入的应用。多主拓扑需要约定复制范围和冲突处理策略。`version()` 中的 5.0.15 是 Spock 版本。`fork/pgedge` 默认使用 PG18，支持 PG15–19，EL8 最高支持 PG18。 [**部署指南**](/docs/pgsql/kernel/pgedge/) · [**Spock 5.0.15 中文手册**](https://doc.pg.center/pgedge/zh/v5.0/)

### Greenplum {#about-greenplum}

Greenplum 将数据分布到多个 segment 上执行并行分析。历史安装包覆盖 EL7 上的 Greenplum 6 和 EL8 上的 Greenplum 7。已有集群可接入主机监控，数据库采集需按版本适配。 [**Greenplum 纳管指南**](/docs/pgsql/kernel/greenplum/)

### PolarDB for Oracle {#about-polardb-o}

PolarDB for Oracle 是阿里云的商业发行版，在 PolarDB 内核上提供 Oracle 兼容模式，面向需要迁移 Oracle 应用的企业。Pigsty 的定制部署资料记录了基于 PG14 的版本及其兼容扩展。 [**PolarDB for Oracle 部署指南**](/docs/pgsql/kernel/polardb-o/)

### Neon {#about-neon}

Neon 分离计算与存储，可以从同一份数据库创建分支，并在空闲时将计算节点缩容到零。Pigsty 将自建 Neon 列为试点，适合考察需要弹性计算或频繁创建测试分支的场景。 [**Neon 试点说明**](/docs/pgsql/kernel/neon/)

### PostgresML {#about-pgml}

PostgresML 通过 `pgml` 扩展在 SQL 中训练模型、运行推理和生成向量。Pigsty 的历史部署资料覆盖 PG15–17 以及 CPU 和 CUDA 两种环境，上游项目已停止维护。 [**PostgresML 部署指南**](/docs/pgsql/kernel/pgml/) · [**扩展版本与包清单**](/ext/e/pgml/)

## 查询自己的实例 {#extensions}

Citus、DocumentDB 和 PostgresML 都以扩展形式运行。第一条 SQL 查看服务端内核版本，第二条查看当前数据库实际安装的扩展版本。

```sql
SELECT version();
SELECT extname, extversion FROM pg_extension ORDER BY extname;
```

要统计服务器上可用的扩展，并对照软件包提供的默认版本，可查询系统视图。

```sql
SELECT count(*) FROM pg_available_extensions;
SELECT name, default_version, installed_version
FROM pg_available_extensions ORDER BY name;
```
