---
title: "pgroonga"
linkTitle: "pgroonga"
description: "使用Groonga，面向所有语言的高速全文检索平台"
weight: 2110
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgroonga/pgroonga">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pgroonga/pgroonga</div>
    <div class="ext-card__desc">https://github.com/pgroonga/pgroonga</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgroonga-4.1.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgroonga-4.1.1.tar.gz</div>
    <div class="ext-card__desc">pgroonga-4.1.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgroonga`**](/ext/e/pgroonga) | `4.1.1` | <a class="ext-badge ext-badge--cate fts" href="/ext/cate/fts">FTS</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2110  | [**`pgroonga`**](/ext/e/pgroonga) | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
| 2111  | [**`pgroonga_database`**](/ext/e/pgroonga_database) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_search`](/ext/e/pg_search) [`pg_textsearch`](/ext/e/pg_textsearch) [`pg_fts`](/ext/e/pg_fts) [`pg_bigm`](/ext/e/pg_bigm) [`zhparser`](/ext/e/zhparser) [`pg_tokenizer`](/ext/e/pg_tokenizer) [`pg_cjk_parser`](/ext/e/pg_cjk_parser) [`vchord_bm25`](/ext/e/vchord_bm25) [`pg_bestmatch`](/ext/e/pg_bestmatch) [`pg_jieba`](/ext/e/pg_jieba) [`dict_xsyn`](/ext/e/dict_xsyn) [`unaccent`](/ext/e/unaccent) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Groonga ≥16.1.9 on EL9/10, ≥16.1.8 on DEB (Debian 12 ≥16.0.5).


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.1.1` | {{< pgvers "19,18,17,16,15" >}} | `pgroonga` | - |
| [**RPM**](/ext/rpm#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.1.1` | {{< pgvers "19,18,17,16,15" >}} | `pgroonga_$v` | `groonga-libs`, `msgpack`, `xxhash-libs` |
| [**DEB**](/ext/deb#fts) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `4.1.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgroonga` | `libgroonga0`, `libmsgpackc2 | libmsgpack-c2`, `libxxhash0` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| el9.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| el9.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| el10.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| el10.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| d12.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| d12.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| d13.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| d13.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| u22.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| u22.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| u24.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| u24.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| u26.x86_64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
| u26.aarch64 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 | AVAIL PIGSTY 4.1.1 1 |
@ el9.x86_64 19 pgroonga_19 pgroonga_19-4.1.1-2PGSTY.el9.x86_64.rpm pigsty 4.1.1 253.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgroonga_19-4.1.1-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgroonga_19 pgroonga_19-4.1.1-2PGSTY.el9.aarch64.rpm pigsty 4.1.1 244.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgroonga_19-4.1.1-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgroonga_19 pgroonga_19-4.1.1-2PGSTY.el10.x86_64.rpm pigsty 4.1.1 256.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgroonga_19-4.1.1-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgroonga_19 pgroonga_19-4.1.1-2PGSTY.el10.aarch64.rpm pigsty 4.1.1 245.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgroonga_19-4.1.1-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb pigsty 4.1.1 185.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb pigsty 4.1.1 166.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb pigsty 4.1.1 187.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb pigsty 4.1.1 167.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb pigsty 4.1.1 202.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb pigsty 4.1.1 194.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~noble_amd64.deb pigsty 4.1.1 197.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~noble_arm64.deb pigsty 4.1.1 189.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb pigsty 4.1.1 198.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgroonga postgresql-19-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb pigsty 4.1.1 188.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-19-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgroonga_18 pgroonga_18-4.1.1-1PGSTY.el8.x86_64.rpm pigsty 4.1.1 253.2KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgroonga_18-4.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pgroonga_18 pgroonga_18-4.1.1-1PGSTY.el8.aarch64.rpm pigsty 4.1.1 230.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgroonga_18-4.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pgroonga_18 pgroonga_18-4.1.1-2PGSTY.el9.x86_64.rpm pigsty 4.1.1 253.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgroonga_18-4.1.1-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgroonga_18 pgroonga_18-4.1.1-2PGSTY.el9.aarch64.rpm pigsty 4.1.1 245.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgroonga_18-4.1.1-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgroonga_18 pgroonga_18-4.1.1-2PGSTY.el10.x86_64.rpm pigsty 4.1.1 256.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgroonga_18-4.1.1-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgroonga_18 pgroonga_18-4.1.1-2PGSTY.el10.aarch64.rpm pigsty 4.1.1 246.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgroonga_18-4.1.1-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb pigsty 4.1.1 186.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb pigsty 4.1.1 166.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb pigsty 4.1.1 187.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb pigsty 4.1.1 167.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb pigsty 4.1.1 202.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb pigsty 4.1.1 194.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~noble_amd64.deb pigsty 4.1.1 197.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~noble_arm64.deb pigsty 4.1.1 190.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb pigsty 4.1.1 198.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgroonga postgresql-18-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb pigsty 4.1.1 188.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-18-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgroonga_17 pgroonga_17-4.1.1-1PGSTY.el8.x86_64.rpm pigsty 4.1.1 253.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgroonga_17-4.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgroonga_17 pgroonga_17-4.1.1-1PGSTY.el8.aarch64.rpm pigsty 4.1.1 230.7KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgroonga_17-4.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgroonga_17 pgroonga_17-4.1.1-2PGSTY.el9.x86_64.rpm pigsty 4.1.1 252.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgroonga_17-4.1.1-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgroonga_17 pgroonga_17-4.1.1-2PGSTY.el9.aarch64.rpm pigsty 4.1.1 244.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgroonga_17-4.1.1-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgroonga_17 pgroonga_17-4.1.1-2PGSTY.el10.x86_64.rpm pigsty 4.1.1 256.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgroonga_17-4.1.1-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgroonga_17 pgroonga_17-4.1.1-2PGSTY.el10.aarch64.rpm pigsty 4.1.1 246.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgroonga_17-4.1.1-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb pigsty 4.1.1 186.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb pigsty 4.1.1 166.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb pigsty 4.1.1 187.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb pigsty 4.1.1 167.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb pigsty 4.1.1 202.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb pigsty 4.1.1 194.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~noble_amd64.deb pigsty 4.1.1 196.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~noble_arm64.deb pigsty 4.1.1 189.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb pigsty 4.1.1 198.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgroonga postgresql-17-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb pigsty 4.1.1 188.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-17-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgroonga_16 pgroonga_16-4.1.1-1PGSTY.el8.x86_64.rpm pigsty 4.1.1 251.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgroonga_16-4.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pgroonga_16 pgroonga_16-4.1.1-1PGSTY.el8.aarch64.rpm pigsty 4.1.1 228.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgroonga_16-4.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pgroonga_16 pgroonga_16-4.1.1-2PGSTY.el9.x86_64.rpm pigsty 4.1.1 250.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgroonga_16-4.1.1-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pgroonga_16 pgroonga_16-4.1.1-2PGSTY.el9.aarch64.rpm pigsty 4.1.1 243.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgroonga_16-4.1.1-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pgroonga_16 pgroonga_16-4.1.1-2PGSTY.el10.x86_64.rpm pigsty 4.1.1 254.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgroonga_16-4.1.1-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgroonga_16 pgroonga_16-4.1.1-2PGSTY.el10.aarch64.rpm pigsty 4.1.1 243.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgroonga_16-4.1.1-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb pigsty 4.1.1 184.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb pigsty 4.1.1 165.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb pigsty 4.1.1 184.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb pigsty 4.1.1 166.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb pigsty 4.1.1 199.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb pigsty 4.1.1 192.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~noble_amd64.deb pigsty 4.1.1 194.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~noble_arm64.deb pigsty 4.1.1 187.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb pigsty 4.1.1 196.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgroonga postgresql-16-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb pigsty 4.1.1 186.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-16-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgroonga_15 pgroonga_15-4.1.1-1PGSTY.el8.x86_64.rpm pigsty 4.1.1 250.9KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgroonga_15-4.1.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pgroonga_15 pgroonga_15-4.1.1-1PGSTY.el8.aarch64.rpm pigsty 4.1.1 228.7KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgroonga_15-4.1.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pgroonga_15 pgroonga_15-4.1.1-2PGSTY.el9.x86_64.rpm pigsty 4.1.1 249.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgroonga_15-4.1.1-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pgroonga_15 pgroonga_15-4.1.1-2PGSTY.el9.aarch64.rpm pigsty 4.1.1 242.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgroonga_15-4.1.1-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pgroonga_15 pgroonga_15-4.1.1-2PGSTY.el10.x86_64.rpm pigsty 4.1.1 253.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgroonga_15-4.1.1-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgroonga_15 pgroonga_15-4.1.1-2PGSTY.el10.aarch64.rpm pigsty 4.1.1 243.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgroonga_15-4.1.1-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb pigsty 4.1.1 183.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb pigsty 4.1.1 164.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb pigsty 4.1.1 184.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb pigsty 4.1.1 165.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb pigsty 4.1.1 199.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb pigsty 4.1.1 191.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~noble_amd64.deb pigsty 4.1.1 194.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~noble_arm64.deb pigsty 4.1.1 186.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb pigsty 4.1.1 196.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgroonga postgresql-15-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb pigsty 4.1.1 186.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgroonga/postgresql-15-pgroonga_4.1.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgroonga` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgroonga         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgroonga` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgroonga
```

```bash {tab="pig" value="pig"}
pig ext install -y pgroonga -v 19  # PG 19
pig ext install -y pgroonga -v 18  # PG 18
pig ext install -y pgroonga -v 17  # PG 17
pig ext install -y pgroonga -v 16  # PG 16
pig ext install -y pgroonga -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgroonga_19       # PG 19
dnf install -y pgroonga_18       # PG 18
dnf install -y pgroonga_17       # PG 17
dnf install -y pgroonga_16       # PG 16
dnf install -y pgroonga_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgroonga   # PG 19
apt install -y postgresql-18-pgroonga   # PG 18
apt install -y postgresql-17-pgroonga   # PG 17
apt install -y postgresql-16-pgroonga   # PG 16
apt install -y postgresql-15-pgroonga   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pgroonga";
```

## 用法

来源：

- [PGroonga 4.1.1 发布说明](https://github.com/pgroonga/pgroonga/releases/tag/4.1.1)
- [扩展控制文件](https://github.com/pgroonga/pgroonga/blob/4.1.1/pgroonga.control)
- [SQL 运算符与函数](https://github.com/pgroonga/pgroonga/blob/4.1.1/data/pgroonga.sql)
- [检索教程](https://pgroonga.github.io/tutorial/)
- [升级指南](https://pgroonga.github.io/upgrade/)
- [4.1.0 维护修复](https://github.com/pgroonga/pgroonga/releases/tag/4.1.0)
- [Groonga 16.1.9](https://github.com/groonga/groonga/commit/de887589c276211128648c84a67d54fa43f92c6e)
- [Bookworm 运行库](https://repo.pigsty.io/apt/pgsql/bookworm/pool/main/g/groonga/libgroonga0_16.0.5-1_amd64.deb)
- [Noble 运行库](https://repo.pigsty.io/apt/pgsql/noble/pool/main/g/groonga/libgroonga0_16.1.8-1_amd64.deb)

`pgroonga` 4.1.1 使用 Groonga 索引实现多语言全文检索，安装 `pgroonga` 访问方法及 SQL 操作符，普通使用不需要共享预加载。

### 核心流程

安装兼容的 PGroonga 与 Groonga 库后，由管理员创建扩展：

```sql
CREATE EXTENSION pgroonga;
CREATE TABLE search_notes (id bigint PRIMARY KEY, body text);
CREATE INDEX search_notes_body_idx ON search_notes USING pgroonga (body);
INSERT INTO search_notes VALUES (1, 'PostgreSQL supports full text search');
SELECT id, body FROM search_notes WHERE body &@ 'PostgreSQL';
SELECT id, body, pgroonga_score(tableoid, ctid) AS score
FROM search_notes WHERE body &@~ 'PostgreSQL OR Groonga'
ORDER BY score DESC;
```

### 主要对象

- `&@` 匹配关键词；`&@~` 接受 Groonga 查询语法。受支持的 LIKE/ILIKE 查询也可使用索引，并在需要时复查结果。
- `pgroonga_score(tableoid, ctid)` 取得搜索得分；按得分排序时，应确认实际执行了预期索引计划。
- `pgroonga_highlight_html()` 与 `pgroonga_query_extract_keywords()` 生成高亮结果；`pgroonga_snippet_html()` 提供关键词附近的文本。
- 4.0.9 新增 `pgroonga_physical_table_names(partitioned_index, prefix)`，以文本数组返回 Groonga 命令参数，标识各分区索引背后的物理表。该版本也开始为 PGroonga 扫描累加 `pg_stat_user_indexes.idx_scan`。

### 维护与权限

4.1.1 控制文件未声明受信任安装或可迁移模式，不应假定普通用户能安装扩展或将其移到其他模式。索引创建和查询仍需相应的表权限。应使扩展及 Groonga 库与目标 PostgreSQL 构建匹配，并在替换二进制前遵循上游升级说明。

PGroonga 除表数据外还管理派生索引文件，应据此规划磁盘容量和备份恢复流程。适用时使用 REINDEX 修复索引。独立的 `pgroonga_database` 模块用于恢复损坏的内部 Groonga 数据库，正常搜索并不需要它。在生产环境中，不要为了强制使用索引而全局关闭顺序扫描。

### Groonga 与 PostGIS Raster

在 EL9 和 EL10 上，PGSTY 的 4.1.1-2 RPM 要求 Groonga 16.1.9 或更高版本。本地候选包使用 Arrow 和 Arrow Compute 26.0.1。Ubuntu Noble 的运行库也使用 Arrow 26，Debian 12 则使用 Groonga 16.0.5 和 Arrow 24。在同一后端使用 PGroonga 与 PostGIS Raster 时，应核对 Groonga 和 GDAL 实际加载的依赖。较早的 EL 8/9 组合曾因 Arrow 库不匹配在后端退出时崩溃。验证本机组合时，除了测试查询，还应检查会话能否正常退出。

MeCab 分词还需要匹配的 Groonga 分词插件和词典。仅安装 PostgreSQL 扩展并不会提供全部可选分词器；在建立指定分词器的索引前，应确认它可用。

### 4.1.0 版本

4.1.0 修复其他会话在 CREATE INDEX 提交前执行 VACUUM/ANALYZE 导致索引数据被移除的问题，已经受影响的索引可能需要 REINDEX。直接调用 Groonga 时，搭配 Groonga 16.1.5 或更新版本可在 `post_filter` 中使用 `pgroonga_tuple_is_alive`。

### 4.1.1 管理事项

此版本支持 PostgreSQL 19。仅超级用户可修改的 `pgroonga.enable_plugins` 默认开启，关闭后会拒绝在新建或修改索引时指定 Groonga 插件。已有插件索引及 REINDEX 仍可使用。该设置不限制 `pgroonga_command`，其执行权限须单独控制。此版本还支持配合 WAL 资源管理器使用 `pg_rewind`，并允许备库同时使用崩溃保护器与该资源管理器。
