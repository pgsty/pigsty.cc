---
title: "pg_get_functiondef"
linkTitle: "pg_get_functiondef"
description: "获取函数定义"
weight: 9170
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/IvorySQL/IvorySQL/tree/2269591ea327cbf99e7db6f518ec6ecf67cdadee/contrib/pg_get_functiondef">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">contrib/pg_get_functiondef</div>
    <div class="ext-card__desc">https://github.com/IvorySQL/IvorySQL/tree/2269591ea327cbf99e7db6f518ec6ecf67cdadee/contrib/pg_get_functiondef</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/ivorysql-6.0.tar.gz ivorysql-5.6.tar.gz ivorysql-4.6.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">ivorysql-6.0.tar.gz ivorysql-5.6.tar.gz ivorysql-4.6.tar.gz</div>
    <div class="ext-card__desc">ivorysql-6.0.tar.gz ivorysql-5.6.tar.gz ivorysql-4.6.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`ivorysql`**](/ext/e/ivorysql_ora) | `1.0` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9140  | [**`ivorysql_ora`**](/ext/e/ivorysql_ora) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `sys` |
| 9150  | [**`ora_btree_gin`**](/ext/e/ora_btree_gin) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | `sys` |
| 9160  | [**`ora_btree_gist`**](/ext/e/ora_btree_gist) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | `sys` |
| 9170  | [**`pg_get_functiondef`**](/ext/e/pg_get_functiondef) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | - |
| 9180  | [**`plisql`**](/ext/e/plisql) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | `pg_catalog` |
| 9190  | [**`gb18030_2022`**](/ext/e/gb18030_2022) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | `pg_catalog` |
{.ext-table .wide .expand}

| **相关扩展** | [`ddlx`](/ext/e/ddlx) [`pg_readme`](/ext/e/pg_readme) [`pg_dbms_metadata`](/ext/e/pg_dbms_metadata) [`pgdd`](/ext/e/pgdd) [`meta`](/ext/e/meta) [`pg_render`](/ext/e/pg_render) [`pg_catcheck`](/ext/e/pg_catcheck) [`schedoc`](/ext/e/schedoc) [`pg_query_rewrite`](/ext/e/pg_query_rewrite) [`pgpdf`](/ext/e/pgpdf) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0` | {{< pgvers "19,18,17" >}} | `ivorysql` | - |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `6.0` | {{< pgvers "19,18,17" >}} | `ivorysql-$v` | - |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `6.0` | {{< pgvers "19,18,17" >}} | `ivorysql-$v` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 6.0 1 | AVAIL PIGSTY 5.6 1 | AVAIL PIGSTY 4.6 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el8.x86_64 19 ivorysql-19 ivorysql-19-6.0-1PGSTY.el8.x86_64.rpm pigsty 6.0 25.6MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/ivorysql-19-6.0-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 19 ivorysql-19 ivorysql-19-6.0-1PGSTY.el8.aarch64.rpm pigsty 6.0 25.0MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/ivorysql-19-6.0-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 19 ivorysql-19 ivorysql-19-6.0-2PGSTY.el9.x86_64.rpm pigsty 6.0 24.4MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/ivorysql-19-6.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 ivorysql-19 ivorysql-19-6.0-2PGSTY.el9.aarch64.rpm pigsty 6.0 24.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/ivorysql-19-6.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 ivorysql-19 ivorysql-19-6.0-2PGSTY.el10.x86_64.rpm pigsty 6.0 24.5MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/ivorysql-19-6.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 ivorysql-19 ivorysql-19-6.0-2PGSTY.el10.aarch64.rpm pigsty 6.0 24.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/ivorysql-19-6.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~bookworm_amd64.deb pigsty 6.0 24.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~bookworm_arm64.deb pigsty 6.0 23.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~trixie_amd64.deb pigsty 6.0 22.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~trixie_arm64.deb pigsty 6.0 21.4MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~jammy_amd64.deb pigsty 6.0 26.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~jammy_arm64.deb pigsty 6.0 26.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~noble_amd64.deb pigsty 6.0 24.4MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~noble_arm64.deb pigsty 6.0 24.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~resolute_amd64.deb pigsty 6.0 23.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 19 ivorysql-19 ivorysql-19_6.0-2PGSTY~resolute_arm64.deb pigsty 6.0 23.6MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/ivorysql-19/ivorysql-19_6.0-2PGSTY~resolute_arm64.deb
@ el8.x86_64 18 ivorysql-18 ivorysql-18-5.6-1PGSTY.el8.x86_64.rpm pigsty 5.6 24.1MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/ivorysql-18-5.6-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 ivorysql-18 ivorysql-18-5.6-1PGSTY.el8.aarch64.rpm pigsty 5.6 23.6MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/ivorysql-18-5.6-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 ivorysql-18 ivorysql-18-5.6-2PGSTY.el9.x86_64.rpm pigsty 5.6 23.0MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/ivorysql-18-5.6-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 ivorysql-18 ivorysql-18-5.6-2PGSTY.el9.aarch64.rpm pigsty 5.6 22.7MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/ivorysql-18-5.6-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 ivorysql-18 ivorysql-18-5.6-2PGSTY.el10.x86_64.rpm pigsty 5.6 23.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/ivorysql-18-5.6-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 ivorysql-18 ivorysql-18-5.6-2PGSTY.el10.aarch64.rpm pigsty 5.6 22.8MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/ivorysql-18-5.6-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~bookworm_amd64.deb pigsty 5.6 22.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~bookworm_arm64.deb pigsty 5.6 22.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~trixie_amd64.deb pigsty 5.6 20.7MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~trixie_amd64.deb
@ d13.aarch64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~trixie_arm64.deb pigsty 5.6 20.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~trixie_arm64.deb
@ u22.x86_64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~jammy_amd64.deb pigsty 5.6 24.8MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~jammy_amd64.deb
@ u22.aarch64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~jammy_arm64.deb pigsty 5.6 24.5MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~jammy_arm64.deb
@ u24.x86_64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~noble_amd64.deb pigsty 5.6 22.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~noble_amd64.deb
@ u24.aarch64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~noble_arm64.deb pigsty 5.6 22.7MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~noble_arm64.deb
@ u26.x86_64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~resolute_amd64.deb pigsty 5.6 22.5MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~resolute_amd64.deb
@ u26.aarch64 18 ivorysql-18 ivorysql-18_5.6-2PGSTY~resolute_arm64.deb pigsty 5.6 22.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/ivorysql-18/ivorysql-18_5.6-2PGSTY~resolute_arm64.deb
@ el9.x86_64 17 ivorysql-17 ivorysql-17-4.6-1PGSTY.el9.x86_64.rpm pigsty 4.6 21.7MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/ivorysql-17-4.6-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 ivorysql-17 ivorysql-17-4.6-1PGSTY.el9.aarch64.rpm pigsty 4.6 21.3MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/ivorysql-17-4.6-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 ivorysql-17 ivorysql-17-4.6-1PGSTY.el10.x86_64.rpm pigsty 4.6 21.7MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/ivorysql-17-4.6-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 ivorysql-17 ivorysql-17-4.6-1PGSTY.el10.aarch64.rpm pigsty 4.6 21.4MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/ivorysql-17-4.6-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~bookworm_amd64.deb pigsty 4.6 21.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~bookworm_arm64.deb pigsty 4.6 20.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~trixie_amd64.deb pigsty 4.6 19.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~trixie_arm64.deb pigsty 4.6 19.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~jammy_amd64.deb pigsty 4.6 23.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~jammy_arm64.deb pigsty 4.6 23.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~noble_amd64.deb pigsty 4.6 21.6MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~noble_arm64.deb pigsty 4.6 21.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~resolute_amd64.deb pigsty 4.6 21.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 ivorysql-17 ivorysql-17_4.6-1PGSTY~resolute_arm64.deb pigsty 4.6 20.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/i/ivorysql-17/ivorysql-17_4.6-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `ivorysql` 扩展的 RPM / DEB 包：

```bash
pig build pkg ivorysql         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `ivorysql` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install ivorysql
```

```bash {tab="pig" value="pig"}
pig ext install -y ivorysql -v 19  # PG 19
pig ext install -y ivorysql -v 18  # PG 18
pig ext install -y ivorysql -v 17  # PG 17
```

```bash {tab="dnf" value="dnf"}
dnf install -y ivorysql-19       # PG 19
dnf install -y ivorysql-18       # PG 18
dnf install -y ivorysql-17       # PG 17
```

```bash {tab="apt" value="apt"}
apt install -y ivorysql-19   # PG 19
apt install -y ivorysql-18   # PG 18
apt install -y ivorysql-17   # PG 17
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_get_functiondef";
```

## 用法

来源：

- [IvorySQL 6.0](https://github.com/IvorySQL/IvorySQL/releases/tag/IvorySQL_6.0)
- [pg_get_functiondef.control](https://github.com/IvorySQL/IvorySQL/blob/IvorySQL_6.0/contrib/pg_get_functiondef/pg_get_functiondef.control)
- [pg_get_functiondef--1.0.sql](https://github.com/IvorySQL/IvorySQL/blob/IvorySQL_6.0/contrib/pg_get_functiondef/pg_get_functiondef--1.0.sql)
- [pg_get_functiondef.sql](https://github.com/IvorySQL/IvorySQL/blob/IvorySQL_6.0/contrib/pg_get_functiondef/sql/pg_get_functiondef.sql)

该扩展为 `pg_get_functiondef` 增加重载，支持一次查询多个函数名或 OID。文本重载逐行返回函数名及定义。

IvorySQL 6.0 基于 PostgreSQL 19.0，随包的 `pg_get_functiondef` SQL 版本为 `1.0`。PG18 使用 IvorySQL 5.6。

下面的查询调用扩展安装的可变参数文本重载。

```sql
CREATE EXTENSION IF NOT EXISTS pg_get_functiondef;
SELECT * FROM pg_get_functiondef('char_length', 'substring');
```

按 OID 批量查询可调用 `pg_get_functiondef(oid, VARIADIC oid[])`。零参数重载会报错并提示提供名称或 OID。PostgreSQL 自身也提供接受单个 OID 的函数。
