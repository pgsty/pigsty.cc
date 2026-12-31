---
title: "bm25_native"
linkTitle: "bm25_native"
description: "原生 PostgreSQL BM25/BM25F 排序全文检索索引访问方法。"
weight: 2195
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgexperts/pgx-bm25">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pgexperts/pgx-bm25</div>
    <div class="ext-card__desc">https://github.com/pgexperts/pgx-bm25</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgx-bm25-1.0.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgx-bm25-1.0.1.tar.gz</div>
    <div class="ext-card__desc">pgx-bm25-1.0.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgx-bm25`**](/ext/e/bm25_native) | `1.0` | <a class="ext-badge ext-badge--cate fts" href="/ext/cate/fts">FTS</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2195  | [**`bm25_native`**](/ext/e/bm25_native) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_textsearch`](/ext/e/pg_textsearch) [`pg_search`](/ext/e/pg_search) [`vchord_bm25`](/ext/e/vchord_bm25) [`pg_bestmatch`](/ext/e/pg_bestmatch) [`pg_fts`](/ext/e/pg_fts) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL 1.0.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fts) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `1.0` | {{< pgvers "19,18,17" >}} | `pgx-bm25` | - |
| [**RPM**](/ext/rpm#fts) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.1` | {{< pgvers "19,18,17" >}} | `pgx-bm25_$v` | - |
| [**DEB**](/ext/deb#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.1` | {{< pgvers "19,18,17" >}} | `postgresql-$v-pgx-bm25` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 | N/A PGDG - 0 | N/A PGDG - 0 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 3 | N/A PGDG - 0 | N/A PGDG - 0 |
| el9.x86_64 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 8 | AVAIL PGDG 1.0.1 8 | N/A PGDG - 0 | N/A PGDG - 0 |
| el9.aarch64 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 8 | AVAIL PGDG 1.0.1 8 | N/A PGDG - 0 | N/A PGDG - 0 |
| el10.x86_64 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 8 | AVAIL PGDG 1.0.1 8 | N/A PGDG - 0 | N/A PGDG - 0 |
| el10.aarch64 | AVAIL PGDG 1.0.1 3 | AVAIL PGDG 1.0.1 8 | AVAIL PGDG 1.0.1 8 | N/A PGDG - 0 | N/A PGDG - 0 |
| d12.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | AVAIL PIGSTY 1.0.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 343.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgx-bm25_19-1.0.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 343.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgx-bm25_19-1.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 343.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgx-bm25_19-1.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 336.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgx-bm25_19-1.0.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 336.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgx-bm25_19-1.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 336.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgx-bm25_19-1.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 349.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgx-bm25_19-1.0.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 349.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgx-bm25_19-1.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 349.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgx-bm25_19-1.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 342.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgx-bm25_19-1.0.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 342.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgx-bm25_19-1.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgx-bm25_19 pgx-bm25_19-1.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 342.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgx-bm25_19-1.0.1-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 591.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 574.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 593.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 575.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 635.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 625.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 621.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 613.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 619.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgx-bm25 postgresql-19-pgx-bm25_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 610.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-bm25/postgresql-19-pgx-bm25_1.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.1 360.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel8.10.x86_64.rpm pgdg 1.0.0 359.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.0 359.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgx-bm25_18-1.0.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.1 349.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel8.10.aarch64.rpm pgdg 1.0.0 348.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.0 348.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgx-bm25_18-1.0.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 343.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 343.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 343.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel9.9.x86_64.rpm pgdg 1.0.0 342.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 342.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel9.7.x86_64.rpm pgdg 1.0.0 342.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 342.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.0 342.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgx-bm25_18-1.0.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 336.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 336.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 336.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel9.9.aarch64.rpm pgdg 1.0.0 336.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 336.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel9.7.aarch64.rpm pgdg 1.0.0 336.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 335.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.0 335.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgx-bm25_18-1.0.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 349.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 350.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 349.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel10.3.x86_64.rpm pgdg 1.0.0 349.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 349.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel10.1.x86_64.rpm pgdg 1.0.0 349.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 348.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.0 348.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgx-bm25_18-1.0.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 341.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 341.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 341.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel10.3.aarch64.rpm pgdg 1.0.0 341.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 341.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-2PGDG.rhel10.1.aarch64.rpm pgdg 1.0.0 341.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 340.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgx-bm25_18 pgx-bm25_18-1.0.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.0 340.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgx-bm25_18-1.0.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 591.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 574.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 592.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 575.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 635.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 625.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 621.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 612.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 619.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgx-bm25 postgresql-18-pgx-bm25_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 609.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-bm25/postgresql-18-pgx-bm25_1.0.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.1 360.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel8.10.x86_64.rpm pgdg 1.0.0 359.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.0 359.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgx-bm25_17-1.0.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.1 349.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel8.10.aarch64.rpm pgdg 1.0.0 348.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.0 348.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgx-bm25_17-1.0.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.1 343.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 343.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.1 343.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel9.9.x86_64.rpm pgdg 1.0.0 342.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 342.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel9.7.x86_64.rpm pgdg 1.0.0 342.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.0 342.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.0 342.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgx-bm25_17-1.0.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.1 336.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 336.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.1 336.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel9.9.aarch64.rpm pgdg 1.0.0 336.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 336.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel9.7.aarch64.rpm pgdg 1.0.0 336.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.0 335.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.0 335.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgx-bm25_17-1.0.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.1 350.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 350.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.1 349.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel10.3.x86_64.rpm pgdg 1.0.0 349.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 349.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel10.1.x86_64.rpm pgdg 1.0.0 349.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.0 349.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.0 349.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgx-bm25_17-1.0.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.1 341.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 341.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.1 341.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel10.3.aarch64.rpm pgdg 1.0.0 340.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 340.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-2PGDG.rhel10.1.aarch64.rpm pgdg 1.0.0 340.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.0 340.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgx-bm25_17 pgx-bm25_17-1.0.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.0 340.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgx-bm25_17-1.0.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~bookworm_amd64.deb pigsty 1.0.1 591.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~bookworm_arm64.deb pigsty 1.0.1 573.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~trixie_amd64.deb pigsty 1.0.1 592.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~trixie_arm64.deb pigsty 1.0.1 575.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~jammy_amd64.deb pigsty 1.0.1 715.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~jammy_arm64.deb pigsty 1.0.1 705.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~noble_amd64.deb pigsty 1.0.1 621.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~noble_arm64.deb pigsty 1.0.1 612.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~resolute_amd64.deb pigsty 1.0.1 618.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgx-bm25 postgresql-17-pgx-bm25_1.0.1-1PGSTY~resolute_arm64.deb pigsty 1.0.1 609.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-bm25/postgresql-17-pgx-bm25_1.0.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgx-bm25` 扩展的 DEB 包：

```bash
pig build pkg pgx-bm25         # 构建 DEB 包
```


## 安装

您可以直接安装 `pgx-bm25` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgx-bm25
```

```bash {tab="pig" value="pig"}
pig ext install -y pgx-bm25 -v 19  # PG 19
pig ext install -y pgx-bm25 -v 18  # PG 18
pig ext install -y pgx-bm25 -v 17  # PG 17
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgx-bm25_19       # PG 19
dnf install -y pgx-bm25_18       # PG 18
dnf install -y pgx-bm25_17       # PG 17
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgx-bm25   # PG 19
apt install -y postgresql-18-pgx-bm25   # PG 18
apt install -y postgresql-17-pgx-bm25   # PG 17
```


**创建扩展**：

```sql
CREATE EXTENSION "bm25_native";
```

## 用法

来源：

- [1.1.0 升级说明](https://github.com/pgexperts/pgx-bm25/releases/tag/v1.1.0)
- [README.md](https://github.com/pgexperts/pgx-bm25/blob/v1.0.1/README.md)
- [bm25_native--1.0.sql](https://github.com/pgexperts/pgx-bm25/blob/v1.0.1/bm25_native--1.0.sql)
- [Makefile](https://github.com/pgexperts/pgx-bm25/blob/v1.0.1/Makefile)
- [bm25_native.control](https://github.com/pgexperts/pgx-bm25/blob/v1.0.1/bm25_native.control)

`bm25_native` 提供原生全文检索索引和 BM25 排序，索引存储在 PostgreSQL 索引页中，通过常规 WAL 与清理机制维护。v1.0.1 支持 PostgreSQL 17–19，安装的 SQL 扩展版本为 1.0。

1.1.0 新增 `tokenizer = 'cjk'`，支持中日韩双字分词，并更改了磁盘格式和标准分词器。先在所有节点更新库文件，再对 **全部已有的** `bm25_native` 索引执行 `REINDEX`，完成后恢复正常读写。SQL 版本仍为 1.0。

### 核心用法

```sql
CREATE EXTENSION bm25_native;
CREATE TABLE bm25_demo (id integer PRIMARY KEY, body text);
INSERT INTO bm25_demo VALUES (1, 'quick fox'), (2, 'quiet database');
CREATE INDEX ON bm25_demo USING bm25_native (body);
SELECT id, bm25_score(ctid) AS score
FROM bm25_demo
WHERE body @@@ 'quick fox'
ORDER BY body &@@ 'quick fox'
LIMIT 10;
```

### 运行边界

应将 `@@@` 匹配条件与 `&@@` 排序一起使用，才能进行索引 top-k 检索；仅排序不会得到有用的排序索引扫描。`bm25_score` 读取当前排序扫描的分数；涉及多个扫描或分区子表时，应使用限定查询的重载，必要时再限定表身份。JSONB 查询构造函数包括 `bm25_term`、`bm25_boolean`、`bm25_phrase`、`bm25_wildcard` 和 `bm25_boost`。多列索引匹配与标量过滤的语义可能不同，行安全策略也可能触发这种差异；不支持的字段限定或短语过滤会报错。安装需要超级用户权限，安装后不能迁移模式。升级索引前应遵循对应版本的磁盘格式兼容与维护说明。
