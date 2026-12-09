---
title: "pg_promise_guard"
linkTitle: "pg_promise_guard"
description: "从系统目录检查未生效的约束、无效索引和已禁用的触发器"
weight: 5310
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/Manuelreyesbravo/pg_promise_guard">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">Manuelreyesbravo/pg_promise_guard</div>
    <div class="ext-card__desc">https://github.com/Manuelreyesbravo/pg_promise_guard</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_promise_guard-0.2.12.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_promise_guard-0.2.12.tar.gz</div>
    <div class="ext-card__desc">pg_promise_guard-0.2.12.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_promise_guard`**](/ext/e/pg_promise_guard) | `0.2.12` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5310  | [**`pg_promise_guard`**](/ext/e/pg_promise_guard) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `promise_guard` |
{.ext-table .wide .expand}

| **相关扩展** | [`amcheck`](/ext/e/amcheck) [`pgtap`](/ext/e/pgtap) [`pg_permissions`](/ext/e/pg_permissions) [`pg_qualstats`](/ext/e/pg_qualstats) [`pg_checksums`](/ext/e/pg_checksums) [`pg_living_assertions`](/ext/e/pg_living_assertions) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> watch() optionally uses pg_living_assertions >= 0.5.6.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.12` | {{< pgvers "19,18,17,16,15" >}} | `pg_promise_guard` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.12` | {{< pgvers "19,18,17,16,15" >}} | `pg_promise_guard_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.12` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-promise-guard` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| el9.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| el9.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| el10.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| el10.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| d12.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| d12.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| d13.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| d13.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| u22.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| u22.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| u24.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| u24.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| u26.x86_64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
| u26.aarch64 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 | AVAIL PIGSTY 0.2.12 1 |
@ el9.x86_64 19 pg_promise_guard_19 pg_promise_guard_19-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_promise_guard_19-0.2.12-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 pg_promise_guard_19 pg_promise_guard_19-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_promise_guard_19-0.2.12-1PGSTY.el9.noarch.rpm
@ el10.x86_64 19 pg_promise_guard_19 pg_promise_guard_19-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_promise_guard_19-0.2.12-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 pg_promise_guard_19 pg_promise_guard_19-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_promise_guard_19-0.2.12-1PGSTY.el10.noarch.rpm
@ d12.x86_64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pg-promise-guard postgresql-19-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-19-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ el8.x86_64 18 pg_promise_guard_18 pg_promise_guard_18-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_promise_guard_18-0.2.12-1PGSTY.el8.noarch.rpm
@ el8.aarch64 18 pg_promise_guard_18 pg_promise_guard_18-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_promise_guard_18-0.2.12-1PGSTY.el8.noarch.rpm
@ el9.x86_64 18 pg_promise_guard_18 pg_promise_guard_18-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_promise_guard_18-0.2.12-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 pg_promise_guard_18 pg_promise_guard_18-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_promise_guard_18-0.2.12-1PGSTY.el9.noarch.rpm
@ el10.x86_64 18 pg_promise_guard_18 pg_promise_guard_18-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_promise_guard_18-0.2.12-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 pg_promise_guard_18 pg_promise_guard_18-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_promise_guard_18-0.2.12-1PGSTY.el10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-pg-promise-guard postgresql-18-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-18-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ el8.x86_64 17 pg_promise_guard_17 pg_promise_guard_17-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_promise_guard_17-0.2.12-1PGSTY.el8.noarch.rpm
@ el8.aarch64 17 pg_promise_guard_17 pg_promise_guard_17-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_promise_guard_17-0.2.12-1PGSTY.el8.noarch.rpm
@ el9.x86_64 17 pg_promise_guard_17 pg_promise_guard_17-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_promise_guard_17-0.2.12-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 pg_promise_guard_17 pg_promise_guard_17-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_promise_guard_17-0.2.12-1PGSTY.el9.noarch.rpm
@ el10.x86_64 17 pg_promise_guard_17 pg_promise_guard_17-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_promise_guard_17-0.2.12-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 pg_promise_guard_17 pg_promise_guard_17-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_promise_guard_17-0.2.12-1PGSTY.el10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-pg-promise-guard postgresql-17-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-17-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ el8.x86_64 16 pg_promise_guard_16 pg_promise_guard_16-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_promise_guard_16-0.2.12-1PGSTY.el8.noarch.rpm
@ el8.aarch64 16 pg_promise_guard_16 pg_promise_guard_16-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_promise_guard_16-0.2.12-1PGSTY.el8.noarch.rpm
@ el9.x86_64 16 pg_promise_guard_16 pg_promise_guard_16-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_promise_guard_16-0.2.12-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 pg_promise_guard_16 pg_promise_guard_16-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_promise_guard_16-0.2.12-1PGSTY.el9.noarch.rpm
@ el10.x86_64 16 pg_promise_guard_16 pg_promise_guard_16-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_promise_guard_16-0.2.12-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 pg_promise_guard_16 pg_promise_guard_16-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_promise_guard_16-0.2.12-1PGSTY.el10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-pg-promise-guard postgresql-16-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-16-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ el8.x86_64 15 pg_promise_guard_15 pg_promise_guard_15-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_promise_guard_15-0.2.12-1PGSTY.el8.noarch.rpm
@ el8.aarch64 15 pg_promise_guard_15 pg_promise_guard_15-0.2.12-1PGSTY.el8.noarch.rpm pigsty 0.2.12 28.2KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_promise_guard_15-0.2.12-1PGSTY.el8.noarch.rpm
@ el9.x86_64 15 pg_promise_guard_15 pg_promise_guard_15-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_promise_guard_15-0.2.12-1PGSTY.el9.noarch.rpm
@ el9.aarch64 15 pg_promise_guard_15 pg_promise_guard_15-0.2.12-1PGSTY.el9.noarch.rpm pigsty 0.2.12 27.8KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_promise_guard_15-0.2.12-1PGSTY.el9.noarch.rpm
@ el10.x86_64 15 pg_promise_guard_15 pg_promise_guard_15-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_promise_guard_15-0.2.12-1PGSTY.el10.noarch.rpm
@ el10.aarch64 15 pg_promise_guard_15 pg_promise_guard_15-0.2.12-1PGSTY.el10.noarch.rpm pigsty 0.2.12 27.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_promise_guard_15-0.2.12-1PGSTY.el10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d12.aarch64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~bookworm_all.deb
@ d13.x86_64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ d13.aarch64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb pigsty 0.2.12 21.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~trixie_all.deb
@ u22.x86_64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb pigsty 0.2.12 18.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u24.aarch64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~noble_all.deb
@ u26.x86_64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
@ u26.aarch64 15 postgresql-15-pg-promise-guard postgresql-15-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb pigsty 0.2.12 17.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-promise-guard/postgresql-15-pg-promise-guard_0.2.12-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_promise_guard` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_promise_guard         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_promise_guard` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_promise_guard
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_promise_guard -v 19  # PG 19
pig ext install -y pg_promise_guard -v 18  # PG 18
pig ext install -y pg_promise_guard -v 17  # PG 17
pig ext install -y pg_promise_guard -v 16  # PG 16
pig ext install -y pg_promise_guard -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_promise_guard_19       # PG 19
dnf install -y pg_promise_guard_18       # PG 18
dnf install -y pg_promise_guard_17       # PG 17
dnf install -y pg_promise_guard_16       # PG 16
dnf install -y pg_promise_guard_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-promise-guard   # PG 19
apt install -y postgresql-18-pg-promise-guard   # PG 18
apt install -y postgresql-17-pg-promise-guard   # PG 17
apt install -y postgresql-16-pg-promise-guard   # PG 16
apt install -y postgresql-15-pg-promise-guard   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_promise_guard";
```

## 用法

来源：

- [CHANGELOG 0.2.12](https://github.com/Manuelreyesbravo/pg_promise_guard/blob/v0.2.12/CHANGELOG.md)
- [pg_promise_guard--0.2.11--0.2.12.sql](https://github.com/Manuelreyesbravo/pg_promise_guard/blob/v0.2.12/pg_promise_guard--0.2.11--0.2.12.sql)
- [README.md](https://api.pgxn.org/src/pg_promise_guard/pg_promise_guard-0.2.11/README.md)
- [pg_promise_guard.control](https://api.pgxn.org/src/pg_promise_guard/pg_promise_guard-0.2.11/pg_promise_guard.control)
- [CHANGELOG.md](https://api.pgxn.org/src/pg_promise_guard/pg_promise_guard-0.2.11/CHANGELOG.md)
- [pg_promise_guard--0.2.10--0.2.11.sql](https://api.pgxn.org/src/pg_promise_guard/pg_promise_guard-0.2.11/pg_promise_guard--0.2.10--0.2.11.sql)

`pg_promise_guard` 0.2.11 扫描系统目录，寻找已声明却不再完整执行的保证。它可为 `watch()` 使用 `pg_living_assertions` 0.5.6 或更高版本，以纯 SQL 实现，无需预加载。

### 核心用法

```sql
CREATE EXTENSION pg_promise_guard;

SELECT * FROM promise_guard.promise_breaks;
SELECT promise_guard.promises_kept();
SELECT promise_guard.promises_kept('app');
SELECT * FROM promise_guard.check_promises('app');
```

```sql
CREATE EXTENSION pg_living_assertions;
SELECT promise_guard.watch('public');
SELECT * FROM living_assertions.status;
```

### 0.2.10 依赖边界

0.2.10 将 `pg_living_assertions` 改为安装时可选依赖。普通系统目录检查无需它；在未安装时调用 `promise_guard.watch()` 会报告明确的依赖错误。监控角色仍可在文档授权下执行检查。已有安装会保留创建时记录的依赖。

### 运行边界

`promise_guard.check_promises()` 返回保证破坏与缺口，`promise_guard.promises_kept()` 仅在存在破坏时返回假，`promise_guard.watch()` 将结论写入持续断言。只接受 READ COMMITTED，不存在的模式会报错。被禁用的触发器、未执行的约束及失效的策略或规则可判为破坏；仅在复制模式触发的触发器、未验证的历史数据、已就绪但无效的唯一索引可判为缺口，仍允许重复值的失败索引则属于破坏。仅排除超级用户所属扩展的对象。0.2.7 之前的监测应退役后重建，以采用系统目录优先的名称解析。扫描不能证明物理完整性，也不审计全部权限。0.2.11 源码记录了 PostgreSQL 11–19 的测试。Apache-2.0 从 0.2.3 开始适用。

### 当前兼容性

0.2.11 更新文档及已测试的兼容性，不改变 SQL 对象。上游记录的范围为 PostgreSQL 11–19。提供的 0.2.10 至 0.2.11 SQL 升级只推进扩展版本，上述角色权限与依赖要求继续适用。

### 升级到 0.2.12

上游 0.2.12 修正了两类无效唯一索引的 `promises_kept()` 判定：分区表上尚未完整建立的索引，以及键已受其他有效唯一索引保护的索引。按结果类型筛选的程序还需识别 `disabled_constraint_trigger`。

```sql
ALTER EXTENSION pg_promise_guard UPDATE TO '0.2.12';
```
