---
title: "babelfishpg_money"
linkTitle: "babelfishpg_money"
description: "SQL Server 货币数据类型兼容扩展"
weight: 9330
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://babelfishpg.org/">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">https://babelfishpg.org/</div>
    <div class="ext-card__desc">https://babelfishpg.org/</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/babelfish-19-19.0-7.0.0~alpha1.tar.gz babelfish-18-18.6-6.2.0.tar.gz babelfish-17-17.11-5.7.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">babelfish-19-19.0-7.0.0~alpha1.tar.gz babelfish-18-18.6-6.2.0.tar.gz babelfish-17-17.11-5.7.0.tar.gz</div>
    <div class="ext-card__desc">babelfish-19-19.0-7.0.0~alpha1.tar.gz babelfish-18-18.6-6.2.0.tar.gz babelfish-17-17.11-5.7.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`babelfish`**](/ext/e/babelfishpg_common) | `1.1.0` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9300  | [**`babelfishpg_common`**](/ext/e/babelfishpg_common) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
| 9310  | [**`babelfishpg_tsql`**](/ext/e/babelfishpg_tsql) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
| 9320  | [**`babelfishpg_tds`**](/ext/e/babelfishpg_tds) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
| 9330  | [**`babelfishpg_money`**](/ext/e/babelfishpg_money) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`currency`](/ext/e/currency) [`financial`](/ext/e/financial) [`pg_accumulator`](/ext/e/pg_accumulator) [`omni_ledger`](/ext/e/omni_ledger) [`tds_fdw`](/ext/e/tds_fdw) [`orafce`](/ext/e/orafce) [`db2fce`](/ext/e/db2fce) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PG19 development port (7.0.0-alpha1).


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.1.0` | {{< pgvers "19,18,17" >}} | `babelfish` | - |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `7.0.0` | {{< pgvers "19,18,17" >}} | `babelfish-$v` | `antlr4-runtime413` |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `7.0.0` | {{< pgvers "19,18,17" >}} | `babelfish-$v` | `libantlr4-runtime413` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 7.0.0 1 | AVAIL PIGSTY 6.2.0 1 | AVAIL PIGSTY 5.7.0 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 babelfish-19 babelfish-19-7.0.0~alpha1-1PGSTY.el9.x86_64.rpm pigsty 7.0.0 28.7MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/babelfish-19-7.0.0~alpha1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 babelfish-19 babelfish-19-7.0.0~alpha1-1PGSTY.el9.aarch64.rpm pigsty 7.0.0 28.3MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/babelfish-19-7.0.0~alpha1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 babelfish-19 babelfish-19-7.0.0~alpha1-1PGSTY.el10.x86_64.rpm pigsty 7.0.0 28.8MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/babelfish-19-7.0.0~alpha1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 babelfish-19 babelfish-19-7.0.0~alpha1-1PGSTY.el10.aarch64.rpm pigsty 7.0.0 28.4MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/babelfish-19-7.0.0~alpha1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~bookworm_amd64.deb pigsty 7.0.0 25.8MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~bookworm_arm64.deb pigsty 7.0.0 27.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~trixie_amd64.deb pigsty 7.0.0 25.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~trixie_arm64.deb pigsty 7.0.0 25.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~jammy_amd64.deb pigsty 7.0.0 31.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~jammy_arm64.deb pigsty 7.0.0 30.7MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~noble_amd64.deb pigsty 7.0.0 28.2MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~noble_arm64.deb pigsty 7.0.0 28.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~resolute_amd64.deb pigsty 7.0.0 28.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 babelfish-19 babelfish-19_7.0.0~alpha1-1PGSTY~resolute_arm64.deb pigsty 7.0.0 27.6MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/babelfish-19/babelfish-19_7.0.0~alpha1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 babelfish-18 babelfish-18-6.2.0-2PGSTY.el8.x86_64.rpm pigsty 6.2.0 28.5MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/babelfish-18-6.2.0-2PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 babelfish-18 babelfish-18-6.2.0-2PGSTY.el8.aarch64.rpm pigsty 6.2.0 27.8MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/babelfish-18-6.2.0-2PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 babelfish-18 babelfish-18-6.2.0-3PGSTY.el9.x86_64.rpm pigsty 6.2.0 27.5MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/babelfish-18-6.2.0-3PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 babelfish-18 babelfish-18-6.2.0-3PGSTY.el9.aarch64.rpm pigsty 6.2.0 27.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/babelfish-18-6.2.0-3PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 babelfish-18 babelfish-18-6.2.0-3PGSTY.el10.x86_64.rpm pigsty 6.2.0 27.5MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/babelfish-18-6.2.0-3PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 babelfish-18 babelfish-18-6.2.0-3PGSTY.el10.aarch64.rpm pigsty 6.2.0 27.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/babelfish-18-6.2.0-3PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~bookworm_amd64.deb pigsty 6.2.0 27.4MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~bookworm_arm64.deb pigsty 6.2.0 26.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~trixie_amd64.deb pigsty 6.2.0 24.8MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~trixie_amd64.deb
@ d13.aarch64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~trixie_arm64.deb pigsty 6.2.0 24.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~trixie_arm64.deb
@ u22.x86_64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~jammy_amd64.deb pigsty 6.2.0 29.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~jammy_amd64.deb
@ u22.aarch64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~jammy_arm64.deb pigsty 6.2.0 29.5MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~jammy_arm64.deb
@ u24.x86_64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~noble_amd64.deb pigsty 6.2.0 26.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~noble_amd64.deb
@ u24.aarch64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~noble_arm64.deb pigsty 6.2.0 27.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~noble_arm64.deb
@ u26.x86_64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~resolute_amd64.deb pigsty 6.2.0 26.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~resolute_amd64.deb
@ u26.aarch64 18 babelfish-18 babelfish-18_6.2.0-3PGSTY~resolute_arm64.deb pigsty 6.2.0 26.4MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/babelfish-18/babelfish-18_6.2.0-3PGSTY~resolute_arm64.deb
@ el8.x86_64 17 babelfish-17 babelfish-17-5.7.0-1PGSTY.el8.x86_64.rpm pigsty 5.7.0 27.7MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/babelfish-17-5.7.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 babelfish-17 babelfish-17-5.7.0-1PGSTY.el8.aarch64.rpm pigsty 5.7.0 27.1MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/babelfish-17-5.7.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 babelfish-17 babelfish-17-5.7.0-2PGSTY.el9.x86_64.rpm pigsty 5.7.0 26.8MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/babelfish-17-5.7.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 babelfish-17 babelfish-17-5.7.0-2PGSTY.el9.aarch64.rpm pigsty 5.7.0 26.4MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/babelfish-17-5.7.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 babelfish-17 babelfish-17-5.7.0-2PGSTY.el10.x86_64.rpm pigsty 5.7.0 26.8MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/babelfish-17-5.7.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 babelfish-17 babelfish-17-5.7.0-2PGSTY.el10.aarch64.rpm pigsty 5.7.0 26.5MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/babelfish-17-5.7.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~bookworm_amd64.deb pigsty 5.7.0 26.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~bookworm_arm64.deb pigsty 5.7.0 25.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~trixie_amd64.deb pigsty 5.7.0 24.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~trixie_arm64.deb pigsty 5.7.0 23.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~jammy_amd64.deb pigsty 5.7.0 29.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~jammy_arm64.deb pigsty 5.7.0 28.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~noble_amd64.deb pigsty 5.7.0 26.7MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~noble_arm64.deb pigsty 5.7.0 26.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~resolute_amd64.deb pigsty 5.7.0 26.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 17 babelfish-17 babelfish-17_5.7.0-2PGSTY~resolute_arm64.deb pigsty 5.7.0 25.7MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/b/babelfish-17/babelfish-17_5.7.0-2PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `babelfish` 扩展的 RPM / DEB 包：

```bash
pig build pkg babelfish         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `babelfish` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install babelfish
```

```bash {tab="pig" value="pig"}
pig ext install -y babelfish -v 19  # PG 19
pig ext install -y babelfish -v 18  # PG 18
pig ext install -y babelfish -v 17  # PG 17
```

```bash {tab="dnf" value="dnf"}
dnf install -y babelfish-19       # PG 19
dnf install -y babelfish-18       # PG 18
dnf install -y babelfish-17       # PG 17
```

```bash {tab="apt" value="apt"}
apt install -y babelfish-19   # PG 19
apt install -y babelfish-18   # PG 18
apt install -y babelfish-17   # PG 17
```


**创建扩展**：

```sql
CREATE EXTENSION "babelfishpg_money";
```




## 用法

> [babelfishpg_money: SQL Server Money 数据类型](https://babelfishpg.org/)

`babelfishpg_money` 扩展作为 Babelfish 项目的一部分，为 PostgreSQL 提供 SQL Server 兼容的 `MONEY` 和 `SMALLMONEY` 数据类型实现。

### 启用

```sql
CREATE EXTENSION babelfishpg_money;
```

### 数据类型

- **MONEY** - 8 字节货币值，范围从 -922,337,203,685,477.5808 到 922,337,203,685,477.5807，固定 4 位小数
- **SMALLMONEY** - 4 字节货币值，范围从 -214,748.3648 到 214,748.3647，固定 4 位小数

### 行为

该扩展实现了 SQL Server 的货币运算规则：

- 精确 4 位小数的定点表示
- SQL Server 兼容的货币计算舍入行为
- MONEY 与其他数值类型之间的正确转换
- 算术运算遵循 SQL Server 语义（例如 money / money = money，而非 float）

### 注意事项

- Babelfish for PostgreSQL 项目的一部分
- 与提供基础类型基础设施的 `babelfishpg_common` 配合使用
- PostgreSQL 内置的 `money` 类型精度和行为不同；该扩展提供 SQL Server 兼容的变体
