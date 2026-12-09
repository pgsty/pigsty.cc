---
title: "pg_grammar_guard"
linkTitle: "pg_grammar_guard"
description: "根据实时目录生成语法并检测已批准语法的漂移"
weight: 1890
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Manuelreyesbravo/pg_grammar_guard">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">Manuelreyesbravo/pg_grammar_guard</div>
    <div class="ext-card__desc">https://github.com/Manuelreyesbravo/pg_grammar_guard</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_grammar_guard-0.5.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_grammar_guard-0.5.0.tar.gz</div>
    <div class="ext-card__desc">pg_grammar_guard-0.5.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_grammar_guard`**](/ext/e/pg_grammar_guard) | `0.5.0` | <a class="ext-badge ext-badge--cate rag" href="/ext/cate/rag">RAG</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1890  | [**`pg_grammar_guard`**](/ext/e/pg_grammar_guard) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `grammar_guard` |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_living_assertions`](/ext/e/pg_living_assertions) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires pg_living_assertions >= 0.5.9.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.5.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_grammar_guard` | `pg_living_assertions` |
| [**RPM**](/ext/rpm#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.5.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_grammar_guard_$v` | `pg_living_assertions_$v` |
| [**DEB**](/ext/deb#rag) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.5.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-grammar-guard` | `postgresql-$v-pg-living-assertions` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| el9.x86_64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| el9.aarch64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| el10.x86_64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| el10.aarch64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| d12.x86_64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| d12.aarch64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| d13.x86_64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| d13.aarch64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| u22.x86_64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| u22.aarch64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| u24.x86_64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| u24.aarch64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| u26.x86_64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
| u26.aarch64 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 | AVAIL PIGSTY 0.5.0 1 |
@ el9.x86_64 19 pg_grammar_guard_19 pg_grammar_guard_19-0.5.0-1PGSTY.el9.noarch.rpm pigsty 0.5.0 42.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_grammar_guard_19-0.5.0-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 pg_grammar_guard_19 pg_grammar_guard_19-0.5.0-1PGSTY.el9.noarch.rpm pigsty 0.5.0 42.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_grammar_guard_19-0.5.0-1PGSTY.el9.noarch.rpm
@ el10.x86_64 19 pg_grammar_guard_19 pg_grammar_guard_19-0.5.0-1PGSTY.el10.noarch.rpm pigsty 0.5.0 42.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_grammar_guard_19-0.5.0-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 pg_grammar_guard_19 pg_grammar_guard_19-0.5.0-1PGSTY.el10.noarch.rpm pigsty 0.5.0 42.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_grammar_guard_19-0.5.0-1PGSTY.el10.noarch.rpm
@ d12.x86_64 19 postgresql-19-pg-grammar-guard postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-grammar-guard/postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pg-grammar-guard postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-grammar-guard/postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pg-grammar-guard postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-grammar-guard/postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pg-grammar-guard postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-grammar-guard/postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pg-grammar-guard postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb pigsty 0.5.0 32.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-grammar-guard/postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pg-grammar-guard postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb pigsty 0.5.0 32.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-grammar-guard/postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pg-grammar-guard postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-grammar-guard/postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pg-grammar-guard postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-grammar-guard/postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pg-grammar-guard postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-grammar-guard/postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pg-grammar-guard postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-grammar-guard/postgresql-19-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb
@ el8.x86_64 18 pg_grammar_guard_18 pg_grammar_guard_18-0.5.0-1PGSTY.el8.noarch.rpm pigsty 0.5.0 44.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_grammar_guard_18-0.5.0-1PGSTY.el8.noarch.rpm
@ el8.aarch64 18 pg_grammar_guard_18 pg_grammar_guard_18-0.5.0-1PGSTY.el8.noarch.rpm pigsty 0.5.0 44.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_grammar_guard_18-0.5.0-1PGSTY.el8.noarch.rpm
@ el9.x86_64 18 pg_grammar_guard_18 pg_grammar_guard_18-0.5.0-1PGSTY.el9.noarch.rpm pigsty 0.5.0 42.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_grammar_guard_18-0.5.0-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 pg_grammar_guard_18 pg_grammar_guard_18-0.5.0-1PGSTY.el9.noarch.rpm pigsty 0.5.0 42.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_grammar_guard_18-0.5.0-1PGSTY.el9.noarch.rpm
@ el10.x86_64 18 pg_grammar_guard_18 pg_grammar_guard_18-0.5.0-1PGSTY.el10.noarch.rpm pigsty 0.5.0 42.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_grammar_guard_18-0.5.0-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 pg_grammar_guard_18 pg_grammar_guard_18-0.5.0-1PGSTY.el10.noarch.rpm pigsty 0.5.0 42.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_grammar_guard_18-0.5.0-1PGSTY.el10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pg-grammar-guard postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-grammar-guard/postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-pg-grammar-guard postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-grammar-guard/postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-pg-grammar-guard postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-grammar-guard/postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-pg-grammar-guard postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-grammar-guard/postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-pg-grammar-guard postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb pigsty 0.5.0 32.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-grammar-guard/postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-pg-grammar-guard postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb pigsty 0.5.0 32.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-grammar-guard/postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-pg-grammar-guard postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-grammar-guard/postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-pg-grammar-guard postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-grammar-guard/postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-pg-grammar-guard postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-grammar-guard/postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-pg-grammar-guard postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-grammar-guard/postgresql-18-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb
@ el8.x86_64 17 pg_grammar_guard_17 pg_grammar_guard_17-0.5.0-1PGSTY.el8.noarch.rpm pigsty 0.5.0 44.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_grammar_guard_17-0.5.0-1PGSTY.el8.noarch.rpm
@ el8.aarch64 17 pg_grammar_guard_17 pg_grammar_guard_17-0.5.0-1PGSTY.el8.noarch.rpm pigsty 0.5.0 44.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_grammar_guard_17-0.5.0-1PGSTY.el8.noarch.rpm
@ el9.x86_64 17 pg_grammar_guard_17 pg_grammar_guard_17-0.5.0-1PGSTY.el9.noarch.rpm pigsty 0.5.0 42.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_grammar_guard_17-0.5.0-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 pg_grammar_guard_17 pg_grammar_guard_17-0.5.0-1PGSTY.el9.noarch.rpm pigsty 0.5.0 42.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_grammar_guard_17-0.5.0-1PGSTY.el9.noarch.rpm
@ el10.x86_64 17 pg_grammar_guard_17 pg_grammar_guard_17-0.5.0-1PGSTY.el10.noarch.rpm pigsty 0.5.0 42.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_grammar_guard_17-0.5.0-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 pg_grammar_guard_17 pg_grammar_guard_17-0.5.0-1PGSTY.el10.noarch.rpm pigsty 0.5.0 42.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_grammar_guard_17-0.5.0-1PGSTY.el10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pg-grammar-guard postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-grammar-guard/postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-pg-grammar-guard postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-grammar-guard/postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-pg-grammar-guard postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-grammar-guard/postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-pg-grammar-guard postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-grammar-guard/postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-pg-grammar-guard postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb pigsty 0.5.0 32.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-grammar-guard/postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-pg-grammar-guard postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb pigsty 0.5.0 32.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-grammar-guard/postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-pg-grammar-guard postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-grammar-guard/postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-pg-grammar-guard postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-grammar-guard/postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-pg-grammar-guard postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-grammar-guard/postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-pg-grammar-guard postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-grammar-guard/postgresql-17-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb
@ el8.x86_64 16 pg_grammar_guard_16 pg_grammar_guard_16-0.5.0-1PGSTY.el8.noarch.rpm pigsty 0.5.0 44.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_grammar_guard_16-0.5.0-1PGSTY.el8.noarch.rpm
@ el8.aarch64 16 pg_grammar_guard_16 pg_grammar_guard_16-0.5.0-1PGSTY.el8.noarch.rpm pigsty 0.5.0 44.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_grammar_guard_16-0.5.0-1PGSTY.el8.noarch.rpm
@ el9.x86_64 16 pg_grammar_guard_16 pg_grammar_guard_16-0.5.0-1PGSTY.el9.noarch.rpm pigsty 0.5.0 42.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_grammar_guard_16-0.5.0-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 pg_grammar_guard_16 pg_grammar_guard_16-0.5.0-1PGSTY.el9.noarch.rpm pigsty 0.5.0 42.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_grammar_guard_16-0.5.0-1PGSTY.el9.noarch.rpm
@ el10.x86_64 16 pg_grammar_guard_16 pg_grammar_guard_16-0.5.0-1PGSTY.el10.noarch.rpm pigsty 0.5.0 42.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_grammar_guard_16-0.5.0-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 pg_grammar_guard_16 pg_grammar_guard_16-0.5.0-1PGSTY.el10.noarch.rpm pigsty 0.5.0 42.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_grammar_guard_16-0.5.0-1PGSTY.el10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pg-grammar-guard postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-grammar-guard/postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-pg-grammar-guard postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-grammar-guard/postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-pg-grammar-guard postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-grammar-guard/postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-pg-grammar-guard postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-grammar-guard/postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-pg-grammar-guard postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb pigsty 0.5.0 32.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-grammar-guard/postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-pg-grammar-guard postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb pigsty 0.5.0 32.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-grammar-guard/postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-pg-grammar-guard postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-grammar-guard/postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-pg-grammar-guard postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-grammar-guard/postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-pg-grammar-guard postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-grammar-guard/postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-pg-grammar-guard postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-grammar-guard/postgresql-16-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb
@ el8.x86_64 15 pg_grammar_guard_15 pg_grammar_guard_15-0.5.0-1PGSTY.el8.noarch.rpm pigsty 0.5.0 44.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_grammar_guard_15-0.5.0-1PGSTY.el8.noarch.rpm
@ el8.aarch64 15 pg_grammar_guard_15 pg_grammar_guard_15-0.5.0-1PGSTY.el8.noarch.rpm pigsty 0.5.0 44.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_grammar_guard_15-0.5.0-1PGSTY.el8.noarch.rpm
@ el9.x86_64 15 pg_grammar_guard_15 pg_grammar_guard_15-0.5.0-1PGSTY.el9.noarch.rpm pigsty 0.5.0 42.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_grammar_guard_15-0.5.0-1PGSTY.el9.noarch.rpm
@ el9.aarch64 15 pg_grammar_guard_15 pg_grammar_guard_15-0.5.0-1PGSTY.el9.noarch.rpm pigsty 0.5.0 42.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_grammar_guard_15-0.5.0-1PGSTY.el9.noarch.rpm
@ el10.x86_64 15 pg_grammar_guard_15 pg_grammar_guard_15-0.5.0-1PGSTY.el10.noarch.rpm pigsty 0.5.0 42.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_grammar_guard_15-0.5.0-1PGSTY.el10.noarch.rpm
@ el10.aarch64 15 pg_grammar_guard_15 pg_grammar_guard_15-0.5.0-1PGSTY.el10.noarch.rpm pigsty 0.5.0 42.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_grammar_guard_15-0.5.0-1PGSTY.el10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pg-grammar-guard postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-grammar-guard/postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb
@ d12.aarch64 15 postgresql-15-pg-grammar-guard postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-grammar-guard/postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~bookworm_all.deb
@ d13.x86_64 15 postgresql-15-pg-grammar-guard postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-grammar-guard/postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb
@ d13.aarch64 15 postgresql-15-pg-grammar-guard postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb pigsty 0.5.0 35.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-grammar-guard/postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~trixie_all.deb
@ u22.x86_64 15 postgresql-15-pg-grammar-guard postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb pigsty 0.5.0 32.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-grammar-guard/postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-pg-grammar-guard postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb pigsty 0.5.0 32.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-grammar-guard/postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-pg-grammar-guard postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-grammar-guard/postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb
@ u24.aarch64 15 postgresql-15-pg-grammar-guard postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-grammar-guard/postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~noble_all.deb
@ u26.x86_64 15 postgresql-15-pg-grammar-guard postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-grammar-guard/postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb
@ u26.aarch64 15 postgresql-15-pg-grammar-guard postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb pigsty 0.5.0 32.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-grammar-guard/postgresql-15-pg-grammar-guard_0.5.0-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_grammar_guard` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_grammar_guard         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_grammar_guard` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_grammar_guard
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_grammar_guard -v 19  # PG 19
pig ext install -y pg_grammar_guard -v 18  # PG 18
pig ext install -y pg_grammar_guard -v 17  # PG 17
pig ext install -y pg_grammar_guard -v 16  # PG 16
pig ext install -y pg_grammar_guard -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_grammar_guard_19       # PG 19
dnf install -y pg_grammar_guard_18       # PG 18
dnf install -y pg_grammar_guard_17       # PG 17
dnf install -y pg_grammar_guard_16       # PG 16
dnf install -y pg_grammar_guard_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-grammar-guard   # PG 19
apt install -y postgresql-18-pg-grammar-guard   # PG 18
apt install -y postgresql-17-pg-grammar-guard   # PG 17
apt install -y postgresql-16-pg-grammar-guard   # PG 16
apt install -y postgresql-15-pg-grammar-guard   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_grammar_guard" CASCADE;  -- 依赖: pg_living_assertions
```

## 用法

来源：

- [CHANGELOG 0.5.0](https://github.com/Manuelreyesbravo/pg_grammar_guard/blob/v0.5.0/CHANGELOG.md)
- [pg_grammar_guard--0.4.10--0.5.0.sql](https://github.com/Manuelreyesbravo/pg_grammar_guard/blob/v0.5.0/pg_grammar_guard--0.4.10--0.5.0.sql)
- [README.md](https://api.pgxn.org/src/pg_grammar_guard/pg_grammar_guard-0.4.10/README.md)
- [pg_grammar_guard.control](https://api.pgxn.org/src/pg_grammar_guard/pg_grammar_guard-0.4.10/pg_grammar_guard.control)
- [CHANGELOG.md](https://api.pgxn.org/src/pg_grammar_guard/pg_grammar_guard-0.4.10/CHANGELOG.md)
- [pg_grammar_guard--0.4.9--0.4.10.sql](https://api.pgxn.org/src/pg_grammar_guard/pg_grammar_guard-0.4.10/pg_grammar_guard--0.4.9--0.4.10.sql)

`pg_grammar_guard` 0.4.10 根据目录标识符生成 GBNF 或 JSON Schema，并监测已批准语法的漂移。它以纯 SQL 实现，要求 `pg_living_assertions` 0.5.6 或更新版本（建议至少 0.5.10）。

### 核心用法

```sql
CREATE EXTENSION pg_grammar_guard CASCADE;
CREATE TABLE public.grammar_demo (id integer, label text);
SELECT grammar_guard.grammar_for_json(ARRAY[
  ROW('column', 'enum',
      grammar_guard.catalog_columns('public.grammar_demo'), true)
]::grammar_guard.grammar_field[]);
```

### 运行边界

`grammar_guard.catalog_tables()` 与 `grammar_guard.catalog_columns()` 提供目录名称，`grammar_guard.grammar_for_json()` 组合带类型的字段、嵌套结构与有界数组。`grammar_guard.watch()` 保存重建语法的 SQL，`grammar_guard.check_grammar()` 与认可状态比较，结果见 `living_assertions.status`。生成查询使用作者的搜索路径并以作者身份执行。NULL 输入、空或重复字段名、空 pivot 及无效边界会被拒绝，`max_items` 上限为 1000。0.4.8 改变了规范化指纹，有序目录列表也可能使已有监测首次检查失效，应核实后重新批准。语法只约束合法词元，不保证语义正确或访问授权；仅登记可信 SQL。无需预加载。Apache-2.0 从 0.4.4 开始适用，更早版本保留原许可证。

### 当前兼容性

0.4.10 更新文档及已测试的兼容性，不改变 SQL 对象。上游记录的范围为 PostgreSQL 11–19。提供的 0.4.9 至 0.4.10 SQL 升级只推进扩展版本，上述角色权限与依赖要求继续适用。

### 升级到 0.5.0

上游 0.5.0 限制了生成文法中词元之间的空白，并向所有角色授予 `grammar_guard` 模式的使用权限。已有监视项的指纹继续有效。

```sql
ALTER EXTENSION pg_grammar_guard UPDATE TO '0.5.0';
```
