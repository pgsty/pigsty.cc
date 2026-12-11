---
title: "pgroonga_database"
linkTitle: "pgroonga_database"
description: "清理损坏的 PGroonga 内部数据库文件的恢复辅助扩展"
weight: 2111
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

| **相关扩展** | [`pg_search`](/ext/e/pg_search) [`pg_textsearch`](/ext/e/pg_textsearch) [`pg_fts`](/ext/e/pg_fts) [`pg_bestmatch`](/ext/e/pg_bestmatch) [`vchord_bm25`](/ext/e/vchord_bm25) [`pg_rrf`](/ext/e/pg_rrf) [`psql_bm25s`](/ext/e/psql_bm25s) [`pgcontext`](/ext/e/pgcontext) [`vectorize`](/ext/e/vectorize) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Bundled with PGroonga. PG15-19 packages require Groonga >=16.1.8 (Debian 12: >=16.0.5).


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
@ el9.x86_64 19 pgroonga_19 pgroonga_19-4.1.1-1PGSTY.el9.x86_64.rpm pigsty 4.1.1 253.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgroonga_19-4.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgroonga_19 pgroonga_19-4.1.1-1PGSTY.el9.aarch64.rpm pigsty 4.1.1 244.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgroonga_19-4.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgroonga_19 pgroonga_19-4.1.1-1PGSTY.el10.x86_64.rpm pigsty 4.1.1 255.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgroonga_19-4.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgroonga_19 pgroonga_19-4.1.1-1PGSTY.el10.aarch64.rpm pigsty 4.1.1 245.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgroonga_19-4.1.1-1PGSTY.el10.aarch64.rpm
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
@ el9.x86_64 18 pgroonga_18 pgroonga_18-4.1.1-1PGSTY.el9.x86_64.rpm pigsty 4.1.1 252.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgroonga_18-4.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgroonga_18 pgroonga_18-4.1.1-1PGSTY.el9.aarch64.rpm pigsty 4.1.1 244.9KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgroonga_18-4.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgroonga_18 pgroonga_18-4.1.1-1PGSTY.el10.x86_64.rpm pigsty 4.1.1 256.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgroonga_18-4.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgroonga_18 pgroonga_18-4.1.1-1PGSTY.el10.aarch64.rpm pigsty 4.1.1 246.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgroonga_18-4.1.1-1PGSTY.el10.aarch64.rpm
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
@ el9.x86_64 17 pgroonga_17 pgroonga_17-4.1.1-1PGSTY.el9.x86_64.rpm pigsty 4.1.1 252.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgroonga_17-4.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgroonga_17 pgroonga_17-4.1.1-1PGSTY.el9.aarch64.rpm pigsty 4.1.1 244.3KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgroonga_17-4.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgroonga_17 pgroonga_17-4.1.1-1PGSTY.el10.x86_64.rpm pigsty 4.1.1 256.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgroonga_17-4.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgroonga_17 pgroonga_17-4.1.1-1PGSTY.el10.aarch64.rpm pigsty 4.1.1 245.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgroonga_17-4.1.1-1PGSTY.el10.aarch64.rpm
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
@ el9.x86_64 16 pgroonga_16 pgroonga_16-4.1.1-1PGSTY.el9.x86_64.rpm pigsty 4.1.1 250.3KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgroonga_16-4.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pgroonga_16 pgroonga_16-4.1.1-1PGSTY.el9.aarch64.rpm pigsty 4.1.1 242.9KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgroonga_16-4.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pgroonga_16 pgroonga_16-4.1.1-1PGSTY.el10.x86_64.rpm pigsty 4.1.1 253.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgroonga_16-4.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgroonga_16 pgroonga_16-4.1.1-1PGSTY.el10.aarch64.rpm pigsty 4.1.1 243.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgroonga_16-4.1.1-1PGSTY.el10.aarch64.rpm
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
@ el9.x86_64 15 pgroonga_15 pgroonga_15-4.1.1-1PGSTY.el9.x86_64.rpm pigsty 4.1.1 249.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgroonga_15-4.1.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pgroonga_15 pgroonga_15-4.1.1-1PGSTY.el9.aarch64.rpm pigsty 4.1.1 242.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgroonga_15-4.1.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pgroonga_15 pgroonga_15-4.1.1-1PGSTY.el10.x86_64.rpm pigsty 4.1.1 253.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgroonga_15-4.1.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgroonga_15 pgroonga_15-4.1.1-1PGSTY.el10.aarch64.rpm pigsty 4.1.1 243.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgroonga_15-4.1.1-1PGSTY.el10.aarch64.rpm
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
CREATE EXTENSION "pgroonga_database";
```

## 用法

来源：

- [4.1.1 控制文件](https://github.com/pgroonga/pgroonga/blob/4.1.1/pgroonga_database.control)
- [恢复函数 SQL](https://github.com/pgroonga/pgroonga/blob/4.1.1/data/pgroonga_database.sql)
- [文件清理与所有者检查](https://github.com/pgroonga/pgroonga/blob/4.1.1/src/pgroonga-database.c)
- [官方恢复步骤](https://pgroonga.github.io/reference/functions/pgroonga-database-remove.html)

`pgroonga_database` 4.1.1 是用于恢复损坏的 PGroonga 内部数据库的辅助扩展。它只提供一个 SQL 函数，用来删除数据库目录及适用表空间目录中的 PGroonga 文件，不提供搜索访问方法。

### 恢复流程

普通索引损坏可能只需 REINDEX 即可修复。只有内部 Groonga 数据库本身损坏、确定需要重建时，才使用此模块。安排恢复窗口，先断开所有使用 PGroonga 的会话；文件被删除时，残留会话可能崩溃。

在尚未打开任何 PGroonga 索引的新管理连接中执行：

```sql
CREATE EXTENSION pgroonga_database;
SELECT pgroonga_database_remove();
```

执行后立即断开该连接，再建立新连接，对 **每一个** PGroonga 索引执行 REINDEX，从 PostgreSQL 表数据重新创建内部数据库。完成所有受影响索引的重建和检查后，再恢复应用流量。

### 返回值与边界

`pgroonga_database_remove()` 结束清理循环时返回 true。表空间所有权检查未通过时，循环会提前停止，但函数仍可能返回 true，因此不能仅凭返回值认定所有位置都已清理。其他失败可能报错。它直接删除内部文件，既不导出文件，也不重建索引。不要在清理连接中使用其他 PGroonga 功能。此操作不是例行清理、卸载命令，也不能仅靠包裹在 SQL 事务中就保证安全。

控制文件未将扩展标记为受信任或可迁移模式。C 实现在遍历位置时检查表空间所有权，应使用拥有所需位置的管理员，并确认清理和全量索引重建完成。模块不需要预加载，仅应为恢复任务启用。
