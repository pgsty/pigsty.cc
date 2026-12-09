---
title: "pg_kazsearch"
linkTitle: "pg_kazsearch"
description: "PostgreSQL 哈萨克语全文检索扩展"
weight: 2210
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/darkhanakh/pg-kazsearch">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">darkhanakh/pg-kazsearch</div>
    <div class="ext-card__desc">https://github.com/darkhanakh/pg-kazsearch</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_kazsearch-2.3.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_kazsearch-2.3.0.tar.gz</div>
    <div class="ext-card__desc">pg_kazsearch-2.3.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_kazsearch`**](/ext/e/pg_kazsearch) | `2.3.0` | <a class="ext-badge ext-badge--cate fts" href="/ext/cate/fts">FTS</a> | <a class="ext-badge ext-badge--license lgpl30" href="/ext/license#lgpl30">LGPL-3.0</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2210  | [**`pg_kazsearch`**](/ext/e/pg_kazsearch) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pgroonga`](/ext/e/pgroonga) [`pg_tokenizer`](/ext/e/pg_tokenizer) [`unaccent`](/ext/e/unaccent) [`dict_xsyn`](/ext/e/dict_xsyn) [`hunspell_cs_cz`](/ext/e/hunspell_cs_cz) [`dict_int`](/ext/e/dict_int) [`pg_jieba`](/ext/e/pg_jieba) [`pg_cjk_parser`](/ext/e/pg_cjk_parser) [`zhparser`](/ext/e/zhparser) [`pg_bigm`](/ext/e/pg_bigm) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.3.0` | {{< pgvers "19,18,17,16" >}} | `pg_kazsearch` | - |
| [**RPM**](/ext/rpm#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.3.0` | {{< pgvers "19,18,17,16" >}} | `pg_kazsearch_$v` | - |
| [**DEB**](/ext/deb#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.3.0` | {{< pgvers "19,18,17,16" >}} | `postgresql-$v-pg-kazsearch` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| el9.aarch64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| el10.x86_64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| el10.aarch64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| d12.x86_64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| d12.aarch64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| d13.x86_64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| d13.aarch64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| u22.x86_64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| u22.aarch64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| u24.x86_64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| u24.aarch64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| u26.x86_64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
| u26.aarch64 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | AVAIL PIGSTY 2.3.0 1 | N/A PIGSTY - 0 |
@ el9.x86_64 19 pg_kazsearch_19 pg_kazsearch_19-2.3.0-2PGSTY.el9.x86_64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_kazsearch_19-2.3.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_kazsearch_19 pg_kazsearch_19-2.3.0-2PGSTY.el9.aarch64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_kazsearch_19-2.3.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_kazsearch_19 pg_kazsearch_19-2.3.0-2PGSTY.el10.x86_64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_kazsearch_19-2.3.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_kazsearch_19 pg_kazsearch_19-2.3.0-2PGSTY.el10.aarch64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_kazsearch_19-2.3.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-kazsearch postgresql-19-pg-kazsearch_2.3.0-2PGSTY~bookworm_amd64.deb pigsty 2.3.0 764.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kazsearch/postgresql-19-pg-kazsearch_2.3.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-kazsearch postgresql-19-pg-kazsearch_2.3.0-2PGSTY~bookworm_arm64.deb pigsty 2.3.0 686.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kazsearch/postgresql-19-pg-kazsearch_2.3.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-kazsearch postgresql-19-pg-kazsearch_2.3.0-2PGSTY~trixie_amd64.deb pigsty 2.3.0 764.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kazsearch/postgresql-19-pg-kazsearch_2.3.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-kazsearch postgresql-19-pg-kazsearch_2.3.0-2PGSTY~trixie_arm64.deb pigsty 2.3.0 687.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kazsearch/postgresql-19-pg-kazsearch_2.3.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-kazsearch postgresql-19-pg-kazsearch_2.3.0-2PGSTY~jammy_amd64.deb pigsty 2.3.0 854.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kazsearch/postgresql-19-pg-kazsearch_2.3.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-kazsearch postgresql-19-pg-kazsearch_2.3.0-2PGSTY~jammy_arm64.deb pigsty 2.3.0 808.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kazsearch/postgresql-19-pg-kazsearch_2.3.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-kazsearch postgresql-19-pg-kazsearch_2.3.0-2PGSTY~noble_amd64.deb pigsty 2.3.0 847.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kazsearch/postgresql-19-pg-kazsearch_2.3.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-kazsearch postgresql-19-pg-kazsearch_2.3.0-2PGSTY~noble_arm64.deb pigsty 2.3.0 796.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kazsearch/postgresql-19-pg-kazsearch_2.3.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-kazsearch postgresql-19-pg-kazsearch_2.3.0-2PGSTY~resolute_amd64.deb pigsty 2.3.0 839.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kazsearch/postgresql-19-pg-kazsearch_2.3.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-kazsearch postgresql-19-pg-kazsearch_2.3.0-2PGSTY~resolute_arm64.deb pigsty 2.3.0 794.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kazsearch/postgresql-19-pg-kazsearch_2.3.0-2PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_kazsearch_18 pg_kazsearch_18-2.3.0-1PIGSTY.el8.x86_64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_kazsearch_18-2.3.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_kazsearch_18 pg_kazsearch_18-2.3.0-1PIGSTY.el8.aarch64.rpm pigsty 2.3.0 1016.2KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_kazsearch_18-2.3.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_kazsearch_18 pg_kazsearch_18-2.3.0-2PGSTY.el9.x86_64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_kazsearch_18-2.3.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_kazsearch_18 pg_kazsearch_18-2.3.0-2PGSTY.el9.aarch64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_kazsearch_18-2.3.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_kazsearch_18 pg_kazsearch_18-2.3.0-2PGSTY.el10.x86_64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_kazsearch_18-2.3.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_kazsearch_18 pg_kazsearch_18-2.3.0-2PGSTY.el10.aarch64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_kazsearch_18-2.3.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-kazsearch postgresql-18-pg-kazsearch_2.3.0-2PGSTY~bookworm_amd64.deb pigsty 2.3.0 762.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kazsearch/postgresql-18-pg-kazsearch_2.3.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-kazsearch postgresql-18-pg-kazsearch_2.3.0-2PGSTY~bookworm_arm64.deb pigsty 2.3.0 683.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kazsearch/postgresql-18-pg-kazsearch_2.3.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-kazsearch postgresql-18-pg-kazsearch_2.3.0-2PGSTY~trixie_amd64.deb pigsty 2.3.0 763.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kazsearch/postgresql-18-pg-kazsearch_2.3.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-kazsearch postgresql-18-pg-kazsearch_2.3.0-2PGSTY~trixie_arm64.deb pigsty 2.3.0 685.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kazsearch/postgresql-18-pg-kazsearch_2.3.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-kazsearch postgresql-18-pg-kazsearch_2.3.0-2PGSTY~jammy_amd64.deb pigsty 2.3.0 851.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kazsearch/postgresql-18-pg-kazsearch_2.3.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-kazsearch postgresql-18-pg-kazsearch_2.3.0-2PGSTY~jammy_arm64.deb pigsty 2.3.0 804.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kazsearch/postgresql-18-pg-kazsearch_2.3.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-kazsearch postgresql-18-pg-kazsearch_2.3.0-2PGSTY~noble_amd64.deb pigsty 2.3.0 845.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kazsearch/postgresql-18-pg-kazsearch_2.3.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-kazsearch postgresql-18-pg-kazsearch_2.3.0-2PGSTY~noble_arm64.deb pigsty 2.3.0 793.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kazsearch/postgresql-18-pg-kazsearch_2.3.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-kazsearch postgresql-18-pg-kazsearch_2.3.0-2PGSTY~resolute_amd64.deb pigsty 2.3.0 837.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kazsearch/postgresql-18-pg-kazsearch_2.3.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-kazsearch postgresql-18-pg-kazsearch_2.3.0-2PGSTY~resolute_arm64.deb pigsty 2.3.0 790.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kazsearch/postgresql-18-pg-kazsearch_2.3.0-2PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_kazsearch_17 pg_kazsearch_17-2.3.0-1PIGSTY.el8.x86_64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_kazsearch_17-2.3.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_kazsearch_17 pg_kazsearch_17-2.3.0-1PIGSTY.el8.aarch64.rpm pigsty 2.3.0 1013.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_kazsearch_17-2.3.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_kazsearch_17 pg_kazsearch_17-2.3.0-2PGSTY.el9.x86_64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_kazsearch_17-2.3.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_kazsearch_17 pg_kazsearch_17-2.3.0-2PGSTY.el9.aarch64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_kazsearch_17-2.3.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_kazsearch_17 pg_kazsearch_17-2.3.0-2PGSTY.el10.x86_64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_kazsearch_17-2.3.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_kazsearch_17 pg_kazsearch_17-2.3.0-2PGSTY.el10.aarch64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_kazsearch_17-2.3.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-kazsearch postgresql-17-pg-kazsearch_2.3.0-2PGSTY~bookworm_amd64.deb pigsty 2.3.0 759.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kazsearch/postgresql-17-pg-kazsearch_2.3.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-kazsearch postgresql-17-pg-kazsearch_2.3.0-2PGSTY~bookworm_arm64.deb pigsty 2.3.0 682.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kazsearch/postgresql-17-pg-kazsearch_2.3.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-kazsearch postgresql-17-pg-kazsearch_2.3.0-2PGSTY~trixie_amd64.deb pigsty 2.3.0 759.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kazsearch/postgresql-17-pg-kazsearch_2.3.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-kazsearch postgresql-17-pg-kazsearch_2.3.0-2PGSTY~trixie_arm64.deb pigsty 2.3.0 683.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kazsearch/postgresql-17-pg-kazsearch_2.3.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-kazsearch postgresql-17-pg-kazsearch_2.3.0-2PGSTY~jammy_amd64.deb pigsty 2.3.0 847.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kazsearch/postgresql-17-pg-kazsearch_2.3.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-kazsearch postgresql-17-pg-kazsearch_2.3.0-2PGSTY~jammy_arm64.deb pigsty 2.3.0 803.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kazsearch/postgresql-17-pg-kazsearch_2.3.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-kazsearch postgresql-17-pg-kazsearch_2.3.0-2PGSTY~noble_amd64.deb pigsty 2.3.0 844.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kazsearch/postgresql-17-pg-kazsearch_2.3.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-kazsearch postgresql-17-pg-kazsearch_2.3.0-2PGSTY~noble_arm64.deb pigsty 2.3.0 791.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kazsearch/postgresql-17-pg-kazsearch_2.3.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-kazsearch postgresql-17-pg-kazsearch_2.3.0-2PGSTY~resolute_amd64.deb pigsty 2.3.0 832.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kazsearch/postgresql-17-pg-kazsearch_2.3.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-kazsearch postgresql-17-pg-kazsearch_2.3.0-2PGSTY~resolute_arm64.deb pigsty 2.3.0 787.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kazsearch/postgresql-17-pg-kazsearch_2.3.0-2PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_kazsearch_16 pg_kazsearch_16-2.3.0-1PIGSTY.el8.x86_64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_kazsearch_16-2.3.0-1PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_kazsearch_16 pg_kazsearch_16-2.3.0-1PIGSTY.el8.aarch64.rpm pigsty 2.3.0 1012.5KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_kazsearch_16-2.3.0-1PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_kazsearch_16 pg_kazsearch_16-2.3.0-2PGSTY.el9.x86_64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_kazsearch_16-2.3.0-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_kazsearch_16 pg_kazsearch_16-2.3.0-2PGSTY.el9.aarch64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_kazsearch_16-2.3.0-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_kazsearch_16 pg_kazsearch_16-2.3.0-2PGSTY.el10.x86_64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_kazsearch_16-2.3.0-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_kazsearch_16 pg_kazsearch_16-2.3.0-2PGSTY.el10.aarch64.rpm pigsty 2.3.0 1.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_kazsearch_16-2.3.0-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-kazsearch postgresql-16-pg-kazsearch_2.3.0-2PGSTY~bookworm_amd64.deb pigsty 2.3.0 758.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kazsearch/postgresql-16-pg-kazsearch_2.3.0-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-kazsearch postgresql-16-pg-kazsearch_2.3.0-2PGSTY~bookworm_arm64.deb pigsty 2.3.0 682.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-kazsearch/postgresql-16-pg-kazsearch_2.3.0-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-kazsearch postgresql-16-pg-kazsearch_2.3.0-2PGSTY~trixie_amd64.deb pigsty 2.3.0 758.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kazsearch/postgresql-16-pg-kazsearch_2.3.0-2PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-kazsearch postgresql-16-pg-kazsearch_2.3.0-2PGSTY~trixie_arm64.deb pigsty 2.3.0 682.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-kazsearch/postgresql-16-pg-kazsearch_2.3.0-2PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-kazsearch postgresql-16-pg-kazsearch_2.3.0-2PGSTY~jammy_amd64.deb pigsty 2.3.0 847.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kazsearch/postgresql-16-pg-kazsearch_2.3.0-2PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-kazsearch postgresql-16-pg-kazsearch_2.3.0-2PGSTY~jammy_arm64.deb pigsty 2.3.0 802.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-kazsearch/postgresql-16-pg-kazsearch_2.3.0-2PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-kazsearch postgresql-16-pg-kazsearch_2.3.0-2PGSTY~noble_amd64.deb pigsty 2.3.0 844.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kazsearch/postgresql-16-pg-kazsearch_2.3.0-2PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-kazsearch postgresql-16-pg-kazsearch_2.3.0-2PGSTY~noble_arm64.deb pigsty 2.3.0 790.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-kazsearch/postgresql-16-pg-kazsearch_2.3.0-2PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-kazsearch postgresql-16-pg-kazsearch_2.3.0-2PGSTY~resolute_amd64.deb pigsty 2.3.0 830.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kazsearch/postgresql-16-pg-kazsearch_2.3.0-2PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-kazsearch postgresql-16-pg-kazsearch_2.3.0-2PGSTY~resolute_arm64.deb pigsty 2.3.0 787.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-kazsearch/postgresql-16-pg-kazsearch_2.3.0-2PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_kazsearch` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_kazsearch         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_kazsearch` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_kazsearch
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_kazsearch -v 19  # PG 19
pig ext install -y pg_kazsearch -v 18  # PG 18
pig ext install -y pg_kazsearch -v 17  # PG 17
pig ext install -y pg_kazsearch -v 16  # PG 16
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_kazsearch_19       # PG 19
dnf install -y pg_kazsearch_18       # PG 18
dnf install -y pg_kazsearch_17       # PG 17
dnf install -y pg_kazsearch_16       # PG 16
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-kazsearch   # PG 19
apt install -y postgresql-18-pg-kazsearch   # PG 18
apt install -y postgresql-17-pg-kazsearch   # PG 17
apt install -y postgresql-16-pg-kazsearch   # PG 16
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_kazsearch";
```

## 用法

来源：

- [官方 v2.3.0 README](https://github.com/darkhanakh/pg-kazsearch/blob/v2.3.0/README.md)
- [v2.3.0 发行版](https://github.com/darkhanakh/pg-kazsearch/releases/tag/v2.3.0)
- [PostgreSQL 扩展控制文件](https://github.com/darkhanakh/pg-kazsearch/blob/v2.3.0/pg_ext/pg_kazsearch.control)
- [从 v2.2.0 到 v2.3.0 的升级 SQL](https://github.com/darkhanakh/pg-kazsearch/blob/v2.3.0/pg_ext/sql/pg_kazsearch--2.2.0--2.3.0.sql)

`pg_kazsearch` 为 PostgreSQL 16 至 18 提供了哈萨克语全文词干提取。它安装了一个现成的 `kazakh_cfg` 配置和 `pg_kazsearch_dict` 字典。使用支持的现代拉丁字母书写法的西里尔文和哈萨克语会转换为标准的西里尔文词干，从而使文档和查询能够在不同书写系统之间匹配。

### 核心工作流程

```sql
CREATE EXTENSION pg_kazsearch;

SELECT ts_lexize('pg_kazsearch_dict', 'алмаларымыздағы');
-- {алма}

SELECT to_tsvector('kazakh_cfg', 'мектептеріміздегі оқушылардың');
-- 'мектеп':1 'оқушы':2
```

添加加权存储向量和 GIN 索引：

```sql
ALTER TABLE articles ADD COLUMN fts tsvector
GENERATED ALWAYS AS (
    setweight(to_tsvector('kazakh_cfg', title), 'A') ||
    setweight(to_tsvector('kazakh_cfg', body), 'B')
) STORED;

CREATE INDEX articles_fts_idx ON articles USING GIN (fts);

SELECT title
FROM articles
WHERE fts @@ websearch_to_tsquery('kazakh_cfg', 'президенттің жарлығы')
ORDER BY ts_rank_cd(
    fts,
    websearch_to_tsquery('kazakh_cfg', 'президенттің жарлығы')
) DESC;
```

### 字典调优

可以在运行时更改惩罚权重：

```sql
ALTER TEXT SEARCH DICTIONARY pg_kazsearch_dict
    (w_deriv = 3.5, w_short_char = 100.0);
```

默认的 `script_mode = auto` 会检测支持的现代哈萨克语拉丁字母书写法并返回西里尔文词干。当需要严格的西里尔文行为时，可以禁用拉丁字母处理：

```sql
ALTER TEXT SEARCH DICTIONARY pg_kazsearch_dict
    (script_mode = cyrillic_only);
```

### 升级和搜索注意事项

- 在升级到 `2.3.0` 后，重新计算存储的 `tsvector` 列或重新填充触发器维护的向量，然后对表执行 `VACUUM (ANALYZE)`。

```sql
ALTER EXTENSION pg_kazsearch UPDATE;
UPDATE articles SET title = title;
VACUUM (ANALYZE) articles;
```

- 升级前长时间运行的会话应重新连接以加载新的字典。
- 拉丁字母支持针对现代书写法。混合书写系统的输入、过时的撇号/重音符/双字符拼写以及低置信度的 ASCII 词素可能保持不变。
- `websearch_to_tsquery` 使用严格的 AND 语义处理普通词项。需要更广泛召回的应用程序应故意实现并衡量一个备选查询，而不是默默地将所有搜索都改为 OR 操作。
