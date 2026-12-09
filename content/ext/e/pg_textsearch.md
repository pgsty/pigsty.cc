---
title: "pg_textsearch"
linkTitle: "pg_textsearch"
description: "带有BM25排序的全文搜索扩展"
weight: 2190
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/timescale/pg_textsearch">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">timescale/pg_textsearch</div>
    <div class="ext-card__desc">https://github.com/timescale/pg_textsearch</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_textsearch-1.6.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_textsearch-1.6.1.tar.gz</div>
    <div class="ext-card__desc">pg_textsearch-1.6.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_textsearch`**](/ext/e/pg_textsearch) | `1.6.1` | <a class="ext-badge ext-badge--cate fts" href="/ext/cate/fts">FTS</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2190  | [**`pg_textsearch`**](/ext/e/pg_textsearch) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_search`](/ext/e/pg_search) [`pg_bestmatch`](/ext/e/pg_bestmatch) [`vchord_bm25`](/ext/e/vchord_bm25) [`pg_fts`](/ext/e/pg_fts) [`pgroonga`](/ext/e/pgroonga) [`pg_rrf`](/ext/e/pg_rrf) [`psql_bm25s`](/ext/e/psql_bm25s) [`pgcontext`](/ext/e/pgcontext) [`vectorize`](/ext/e/vectorize) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> bm25 conflicts with pg_search/vchord_bm25; optional compaction needs pg_durable>=0.2.8.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fts) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `1.6.1` | {{< pgvers "19,18,17" >}} | `pg_textsearch` | - |
| [**RPM**](/ext/rpm#fts) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.6.1` | {{< pgvers "19,18,17" >}} | `pg_textsearch_$v` | - |
| [**DEB**](/ext/deb#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.6.1` | {{< pgvers "19,18,17" >}} | `postgresql-$v-textsearch` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.6.1 5 | AVAIL PGDG 1.6.1 5 | N/A PGDG - 0 | N/A PGDG - 0 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.6.1 5 | AVAIL PGDG 1.6.1 5 | N/A PGDG - 0 | N/A PGDG - 0 |
| el9.x86_64 | AVAIL PGDG 1.6.1 5 | AVAIL PGDG 1.6.1 11 | AVAIL PGDG 1.6.1 11 | N/A PGDG - 0 | N/A PGDG - 0 |
| el9.aarch64 | AVAIL PGDG 1.6.1 5 | AVAIL PGDG 1.6.1 11 | AVAIL PGDG 1.6.1 11 | N/A PGDG - 0 | N/A PGDG - 0 |
| el10.x86_64 | AVAIL PGDG 1.6.1 5 | AVAIL PGDG 1.6.1 11 | AVAIL PGDG 1.6.1 11 | N/A PGDG - 0 | N/A PGDG - 0 |
| el10.aarch64 | AVAIL PGDG 1.6.1 5 | AVAIL PGDG 1.6.1 11 | AVAIL PGDG 1.6.1 11 | N/A PGDG - 0 | N/A PGDG - 0 |
| d12.x86_64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | AVAIL PIGSTY 1.6.1 1 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.1-1PGDG.rhel9.9.x86_64.rpm pgdg 1.6.1 218.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_textsearch_19-1.6.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.6.0 217.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_textsearch_19-1.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 217.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_textsearch_19-1.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 217.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_textsearch_19-1.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.5.1-1PGSTY.el9.x86_64.rpm pigsty 1.5.1 2.0MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_textsearch_19-1.5.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.1-1PGDG.rhel9.9.aarch64.rpm pgdg 1.6.1 207.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_textsearch_19-1.6.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.6.0 206.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_textsearch_19-1.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 206.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_textsearch_19-1.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 206.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_textsearch_19-1.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.5.1-1PGSTY.el9.aarch64.rpm pigsty 1.5.1 2.0MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_textsearch_19-1.5.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.1-1PGDG.rhel10.3.x86_64.rpm pgdg 1.6.1 224.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_textsearch_19-1.6.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.6.0 224.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_textsearch_19-1.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 224.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_textsearch_19-1.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 224.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_textsearch_19-1.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 pg_textsearch_19 pg_textsearch_19-1.5.1-1PGSTY.el10.x86_64.rpm pigsty 1.5.1 2.0MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_textsearch_19-1.5.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.1-1PGDG.rhel10.3.aarch64.rpm pgdg 1.6.1 211.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_textsearch_19-1.6.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.6.0 210.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_textsearch_19-1.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 210.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_textsearch_19-1.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 210.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_textsearch_19-1.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 pg_textsearch_19 pg_textsearch_19-1.5.1-1PGSTY.el10.aarch64.rpm pigsty 1.5.1 1.9MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_textsearch_19-1.5.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~bookworm_amd64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~bookworm_arm64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~trixie_amd64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~trixie_arm64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~jammy_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~jammy_arm64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~noble_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~noble_arm64.deb pigsty 1.6.1 2.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~resolute_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-textsearch postgresql-19-textsearch_1.6.1-1PGSTY~resolute_arm64.deb pigsty 1.6.1 2.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-textsearch/postgresql-19-textsearch_1.6.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.6.1 221.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_textsearch_18-1.6.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.6.0 220.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 210.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 210.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_textsearch_18-1.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 129.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_textsearch_18-1.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.6.1 205.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_textsearch_18-1.6.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.6.0 204.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 194.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 194.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_textsearch_18-1.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_textsearch_18-1.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.1-1PGDG.rhel9.9.x86_64.rpm pgdg 1.6.1 217.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.6.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.6.0 216.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 216.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 216.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.1 206.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 206.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 206.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 206.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 206.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_textsearch_18-1.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.1-1PGDG.rhel9.9.aarch64.rpm pgdg 1.6.1 207.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.6.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.6.0 206.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 206.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 206.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.1 196.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 196.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 196.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 196.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 196.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 123.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 123.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_textsearch_18-1.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.1-1PGDG.rhel10.3.x86_64.rpm pgdg 1.6.1 224.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.6.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.6.0 224.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 224.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 224.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.1 213.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 213.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 213.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.5.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 212.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 212.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 129.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 129.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_textsearch_18-1.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.1-1PGDG.rhel10.3.aarch64.rpm pgdg 1.6.1 211.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.6.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.6.0 210.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 210.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 210.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.1 200.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 200.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 200.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.5.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 200.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 199.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_textsearch_18 pg_textsearch_18-1.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_textsearch_18-1.4.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~bookworm_amd64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~bookworm_arm64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~trixie_amd64.deb pigsty 1.6.1 2.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~trixie_arm64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~jammy_amd64.deb pigsty 1.6.1 2.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~jammy_arm64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~noble_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~noble_arm64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~resolute_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-textsearch postgresql-18-textsearch_1.6.1-1PGSTY~resolute_arm64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-textsearch/postgresql-18-textsearch_1.6.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.6.1 221.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_textsearch_17-1.6.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.6.0 221.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 210.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel8.10.x86_64.rpm pgdg 1.5.1 210.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_textsearch_17-1.5.1-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.4.0 129.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_textsearch_17-1.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.6.1 205.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_textsearch_17-1.6.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.6.0 204.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 194.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel8.10.aarch64.rpm pgdg 1.5.1 194.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_textsearch_17-1.5.1-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.4.0 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_textsearch_17-1.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.1-1PGDG.rhel9.9.x86_64.rpm pgdg 1.6.1 217.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.6.1-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.6.0 216.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.6.0 216.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 216.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel9.9.x86_64.rpm pgdg 1.5.1 206.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 206.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 206.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel9.8.x86_64.rpm pgdg 1.5.1 206.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.5.1-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel9.7.x86_64.rpm pgdg 1.5.1 206.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.5.1-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.4.0 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.4.0 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_textsearch_17-1.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.1-1PGDG.rhel9.9.aarch64.rpm pgdg 1.6.1 207.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.6.1-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.6.0 206.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.6.0 206.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 206.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel9.9.aarch64.rpm pgdg 1.5.1 196.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 196.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 196.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel9.8.aarch64.rpm pgdg 1.5.1 196.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.5.1-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel9.7.aarch64.rpm pgdg 1.5.1 196.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.5.1-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.4.0 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.4.0 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_textsearch_17-1.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.1-1PGDG.rhel10.3.x86_64.rpm pgdg 1.6.1 224.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.6.1-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.6.0 223.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.6.0 224.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 224.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.6.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel10.3.x86_64.rpm pgdg 1.5.1 213.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 213.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 213.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.5.1-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel10.2.x86_64.rpm pgdg 1.5.1 212.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.5.1-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel10.1.x86_64.rpm pgdg 1.5.1 212.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.5.1-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.4.0 129.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.4.0 129.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_textsearch_17-1.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.1-1PGDG.rhel10.3.aarch64.rpm pgdg 1.6.1 211.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.6.1-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.6.0 210.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.6.0 210.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.6.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 210.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.6.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel10.3.aarch64.rpm pgdg 1.5.1 200.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 200.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-2PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 200.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.5.1-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel10.2.aarch64.rpm pgdg 1.5.1 199.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.5.1-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.5.1-1PGDG.rhel10.1.aarch64.rpm pgdg 1.5.1 200.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.5.1-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.4.0 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_textsearch_17 pg_textsearch_17-1.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.4.0 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_textsearch_17-1.4.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~bookworm_amd64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~bookworm_arm64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~trixie_amd64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~trixie_arm64.deb pigsty 1.6.1 1.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~jammy_amd64.deb pigsty 1.6.1 2.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~jammy_arm64.deb pigsty 1.6.1 2.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~noble_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~noble_arm64.deb pigsty 1.6.1 2.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~resolute_amd64.deb pigsty 1.6.1 2.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-textsearch postgresql-17-textsearch_1.6.1-1PGSTY~resolute_arm64.deb pigsty 1.6.1 2.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-textsearch/postgresql-17-textsearch_1.6.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_textsearch` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_textsearch         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_textsearch` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_textsearch
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_textsearch -v 19  # PG 19
pig ext install -y pg_textsearch -v 18  # PG 18
pig ext install -y pg_textsearch -v 17  # PG 17
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_textsearch_19       # PG 19
dnf install -y pg_textsearch_18       # PG 18
dnf install -y pg_textsearch_17       # PG 17
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-textsearch   # PG 19
apt install -y postgresql-18-textsearch   # PG 18
apt install -y postgresql-17-textsearch   # PG 17
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_textsearch'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_textsearch";
```

## 用法

来源：

- [1.6.1 README](https://github.com/timescale/pg_textsearch/blob/v1.6.1/README.md)
- [1.6.1 control](https://github.com/timescale/pg_textsearch/blob/v1.6.1/pg_textsearch.control)
- [1.6.1 SQL](https://github.com/timescale/pg_textsearch/blob/v1.6.1/sql/pg_textsearch--1.6.1.sql)
- [1.6.1 upgrade guide](https://github.com/timescale/pg_textsearch/blob/v1.6.1/UPGRADING.md)
- [1.6.1 release](https://github.com/timescale/pg_textsearch/releases/tag/v1.6.1)

`pg_textsearch` 1.6.1 通过 `bm25` 访问方法与 `<@>` 运算符，在 PostgreSQL 17–19 中提供 BM25 排序的文本检索。

### 启用与查询

管理员须将库加入已有预加载列表并重启 PostgreSQL。安装扩展需要提升权限。

```ini
shared_preload_libraries = 'pg_textsearch'
```

```sql
CREATE EXTENSION pg_textsearch;
CREATE TABLE documents (id bigserial PRIMARY KEY, content text);
INSERT INTO documents(content) VALUES
    ('PostgreSQL is a database system'),
    ('BM25 ranks full text search results');
CREATE INDEX docs_idx ON documents USING bm25(content)
WITH (text_config = 'english');

SELECT id, content <@> 'database system' AS score
FROM documents
ORDER BY content <@> 'database system'
LIMIT 5;
```

分数是 BM25 值的相反数，越小越靠前。部分索引、歧义表达式、预备或动态查询文本及 PL/pgSQL 应明确指定索引。独立评分要求对索引表或列具有 SELECT 权限。

```sql
SELECT id FROM documents
ORDER BY content <@> to_bm25query('database system', 'docs_idx')
LIMIT 5;
```

### 过滤与索引选项

`text_config` 必填；`k1` 默认为 1.2，`b` 默认为 0.75。支持不可变文本表达式、文本类数组、部分索引及分区表。查询须重复索引表达式，部分索引还须有匹配的过滤条件。中文文本可选用 `zhparser` 等解析器。

```sql
SET default_text_search_config = 'english';
SELECT id FROM documents
WHERE content @@ to_tsquery('english', 'database & !mysql')
ORDER BY content <@> 'database'
LIMIT 5;
```

布尔查询支持 AND/OR/NOT、短语、前缀与权重。短语和权重条件可能需要表行复查。文本搜索配置须与索引一致；使用缓存的布尔查询计划期间若配置发生变化，应释放并重新准备语句。

1.6.0 可在排序扫描内部执行符合条件的常量布尔谓词，前提是每个匹配结果必然包含某个排序词项。其他形式，包括查询词未知的通用计划，继续由 PostgreSQL 过滤和排序。后置过滤的排序扫描会扩大评分批次，直到获得足够的合格行或遍历完匹配项。应检查 EXPLAIN；较小的 LIMIT 不保证工作量小。

### 维护与使用边界

持久化内存表位于受 WAL 保护的索引页中。共享内存缓存可选；`pg_textsearch.memory_limit` 默认 2GB，是准入预算的近似值，并非严格上限。`pg_textsearch.default_limit` 默认 1000，在 SQL 没有限制条数时决定初始批次大小。刷写和串行 VACUUM 可能执行同步压实。

```sql
SELECT bm25_spill_index('docs_idx');
SELECT bm25_force_merge('docs_idx');
```

修改索引的维护函数要求索引所有权，不处理分区父索引，也不能在恢复期间执行。已经发布的物理合并不会被 ROLLBACK 撤销。可选的受管理后台压实需要上游规定的额外配置，内联／手动模式不依赖该配置。执行查询的热备库需要 `hot_standby_feedback = on`，以便在活动快照期间延迟物理页复用。

`bm25` 访问方法名与 `pg_search`、`vchord_bm25` 等其他提供者冲突。RLS 隐藏行，但 BM25 语料统计仍反映全部索引行。超级用户可将 `pg_textsearch.allow_rls` 设为 off，拒绝新建或重建与 RLS 组合的索引；该设置不会禁用已有索引。

### 升级到 1.6.1

安装匹配的库与 SQL 文件，重启 PostgreSQL，然后更新每个数据库：

```sql
ALTER EXTENSION pg_textsearch UPDATE TO '1.6.1';
```

1.6.1 修复有序扫描、关联过滤及 RLS 下的评分复用，并修复并发 VACUUM 期间的独立评分和部分表达式索引的并行构建。从 1.6.0 升级无需 REINDEX。下述修复要求针对更早版本已受影响的索引。旧版涉及 HOT 链的并行构建可能遗漏行，中断的 VACUUM 也可能留下错误计数或位图。受影响的索引必须重建；升级二进制与 SQL 无法修复其内容。

```sql
REINDEX INDEX docs_idx;
```

普通 REINDEX 会阻塞写入。旧索引还须检查所有跨越版本的升级说明：1.3 之前未刷写的数据需在旧二进制下处理；1.5 之前的索引可能在否定布尔查询中漏掉空文档或仅含停用词的文档；1.5 之前的服务器无法读取版本 9 的索引头。在新二进制修改索引头之前须升级备库，降级二进制不会撤销格式变化。
