---
title: "pg_lock_tree"
linkTitle: "pg_lock_tree"
description: "展示根阻塞者、采样历史与告警的可读锁等待树"
weight: 5320
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/apjapj/pg_lock_tree">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">apjapj/pg_lock_tree</div>
    <div class="ext-card__desc">https://github.com/apjapj/pg_lock_tree</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_lock_tree-1.5.2.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_lock_tree-1.5.2.tar.gz</div>
    <div class="ext-card__desc">pg_lock_tree-1.5.2.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_lock_tree`**](/ext/e/pg_lock_tree) | `1.5.2` | <a class="ext-badge ext-badge--cate admin" href="/ext/cate/admin">ADMIN</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 5320  | [**`pg_lock_tree`**](/ext/e/pg_lock_tree) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pgrowlocks`](/ext/e/pgrowlocks) [`pg_savior`](/ext/e/pg_savior) [`pg_stat_statements`](/ext/e/pg_stat_statements) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Schedule sampling externally.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `pg_lock_tree` | - |
| [**RPM**](/ext/rpm#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `pg_lock_tree_$v` | - |
| [**DEB**](/ext/deb#admin) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.5.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-lock-tree` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el8.aarch64 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 | N/A PIGSTY - 0 |
| el9.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| el9.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| el10.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| el10.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| d12.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| d12.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| d13.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| d13.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| u22.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| u22.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| u24.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| u24.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| u26.x86_64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
| u26.aarch64 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 | AVAIL PIGSTY 1.5.2 1 |
@ el9.x86_64 19 pg_lock_tree_19 pg_lock_tree_19-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lock_tree_19-1.5.2-1PGSTY.el9.noarch.rpm
@ el9.aarch64 19 pg_lock_tree_19 pg_lock_tree_19-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lock_tree_19-1.5.2-1PGSTY.el9.noarch.rpm
@ el10.x86_64 19 pg_lock_tree_19 pg_lock_tree_19-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lock_tree_19-1.5.2-1PGSTY.el10.noarch.rpm
@ el10.aarch64 19 pg_lock_tree_19 pg_lock_tree_19-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lock_tree_19-1.5.2-1PGSTY.el10.noarch.rpm
@ d12.x86_64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ d13.aarch64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ u22.x86_64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u22.aarch64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u24.x86_64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u24.aarch64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u26.x86_64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ u26.aarch64 19 postgresql-19-pg-lock-tree postgresql-19-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-19-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ el9.x86_64 18 pg_lock_tree_18 pg_lock_tree_18-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lock_tree_18-1.5.2-1PGSTY.el9.noarch.rpm
@ el9.aarch64 18 pg_lock_tree_18 pg_lock_tree_18-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lock_tree_18-1.5.2-1PGSTY.el9.noarch.rpm
@ el10.x86_64 18 pg_lock_tree_18 pg_lock_tree_18-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lock_tree_18-1.5.2-1PGSTY.el10.noarch.rpm
@ el10.aarch64 18 pg_lock_tree_18 pg_lock_tree_18-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lock_tree_18-1.5.2-1PGSTY.el10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ d13.aarch64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ u22.x86_64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u22.aarch64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u24.x86_64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u24.aarch64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u26.x86_64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ u26.aarch64 18 postgresql-18-pg-lock-tree postgresql-18-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-18-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ el9.x86_64 17 pg_lock_tree_17 pg_lock_tree_17-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lock_tree_17-1.5.2-1PGSTY.el9.noarch.rpm
@ el9.aarch64 17 pg_lock_tree_17 pg_lock_tree_17-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lock_tree_17-1.5.2-1PGSTY.el9.noarch.rpm
@ el10.x86_64 17 pg_lock_tree_17 pg_lock_tree_17-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lock_tree_17-1.5.2-1PGSTY.el10.noarch.rpm
@ el10.aarch64 17 pg_lock_tree_17 pg_lock_tree_17-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lock_tree_17-1.5.2-1PGSTY.el10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ d13.aarch64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ u22.x86_64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u22.aarch64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u24.x86_64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u24.aarch64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u26.x86_64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ u26.aarch64 17 postgresql-17-pg-lock-tree postgresql-17-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-17-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ el9.x86_64 16 pg_lock_tree_16 pg_lock_tree_16-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lock_tree_16-1.5.2-1PGSTY.el9.noarch.rpm
@ el9.aarch64 16 pg_lock_tree_16 pg_lock_tree_16-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lock_tree_16-1.5.2-1PGSTY.el9.noarch.rpm
@ el10.x86_64 16 pg_lock_tree_16 pg_lock_tree_16-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lock_tree_16-1.5.2-1PGSTY.el10.noarch.rpm
@ el10.aarch64 16 pg_lock_tree_16 pg_lock_tree_16-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lock_tree_16-1.5.2-1PGSTY.el10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ d13.aarch64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ u22.x86_64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u22.aarch64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u24.x86_64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u24.aarch64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u26.x86_64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ u26.aarch64 16 postgresql-16-pg-lock-tree postgresql-16-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-16-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ el9.x86_64 15 pg_lock_tree_15 pg_lock_tree_15-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_lock_tree_15-1.5.2-1PGSTY.el9.noarch.rpm
@ el9.aarch64 15 pg_lock_tree_15 pg_lock_tree_15-1.5.2-1PGSTY.el9.noarch.rpm pigsty 1.5.2 113.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_lock_tree_15-1.5.2-1PGSTY.el9.noarch.rpm
@ el10.x86_64 15 pg_lock_tree_15 pg_lock_tree_15-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_lock_tree_15-1.5.2-1PGSTY.el10.noarch.rpm
@ el10.aarch64 15 pg_lock_tree_15 pg_lock_tree_15-1.5.2-1PGSTY.el10.noarch.rpm pigsty 1.5.2 113.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_lock_tree_15-1.5.2-1PGSTY.el10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d12.aarch64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~bookworm_all.deb
@ d13.x86_64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ d13.aarch64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb pigsty 1.5.2 197.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~trixie_all.deb
@ u22.x86_64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u22.aarch64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb pigsty 1.5.2 105.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~jammy_all.deb
@ u24.x86_64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u24.aarch64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb pigsty 1.5.2 104.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~noble_all.deb
@ u26.x86_64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
@ u26.aarch64 15 postgresql-15-pg-lock-tree postgresql-15-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb pigsty 1.5.2 105.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-lock-tree/postgresql-15-pg-lock-tree_1.5.2-1PGSTY~resolute_all.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_lock_tree` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_lock_tree         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_lock_tree` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_lock_tree
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_lock_tree -v 19  # PG 19
pig ext install -y pg_lock_tree -v 18  # PG 18
pig ext install -y pg_lock_tree -v 17  # PG 17
pig ext install -y pg_lock_tree -v 16  # PG 16
pig ext install -y pg_lock_tree -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_lock_tree_19       # PG 19
dnf install -y pg_lock_tree_18       # PG 18
dnf install -y pg_lock_tree_17       # PG 17
dnf install -y pg_lock_tree_16       # PG 16
dnf install -y pg_lock_tree_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-lock-tree   # PG 19
apt install -y postgresql-18-pg-lock-tree   # PG 18
apt install -y postgresql-17-pg-lock-tree   # PG 17
apt install -y postgresql-16-pg-lock-tree   # PG 16
apt install -y postgresql-15-pg-lock-tree   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_lock_tree";
```

## 用法

来源：

- [Changelog](https://api.pgxn.org/src/pg_lock_tree/pg_lock_tree-1.5.2/CHANGELOG.md)
- [pg_lock_tree--1.5.1--1.5.2.sql](https://api.pgxn.org/src/pg_lock_tree/pg_lock_tree-1.5.2/pg_lock_tree--1.5.1--1.5.2.sql)
- [README](https://api.pgxn.org/src/pg_lock_tree/pg_lock_tree-1.5.2/README.md)
- [Control](https://api.pgxn.org/src/pg_lock_tree/pg_lock_tree-1.5.2/pg_lock_tree.control)
- [Install and grants](https://api.pgxn.org/src/pg_lock_tree/pg_lock_tree-1.5.2/INSTALL.md)
- [Install SQL](https://api.pgxn.org/src/pg_lock_tree/pg_lock_tree-1.5.2/pg_lock_tree--1.5.2.sql)

`pg_lock_tree` 1.5.2 是展示锁等待树和根阻塞者的纯 SQL 扩展，上游测试 PostgreSQL 14–19。需要超级用户安装，不含动态库，不要求预加载或重启。

### 查看等待队列

```sql
CREATE EXTENSION pg_lock_tree;
SELECT * FROM lock_tree_text();
SELECT * FROM lock_tree_roots();
SELECT command FROM lock_tree_command();
```

命令辅助函数只返回待审阅 SQL，不执行它们，不应将完整输出交给自动执行命令。预备事务可能在没有活动后端的情况下阻塞会话，无法靠终止后端解决。wide 与 summary 读取器适用于宽队列，采样历史与 NOTIFY 告警为可选功能。

### 权限与维护

监控角色同时需要扩展的对象、函数授权和 pg_read_all_stats；单独 pg_monitor 不够。历史读取还需额外授权。采样、告警、保留和归档维护需要外部调度，扩展没有内置 worker。历史中的查询文本可能包含敏感字面量，更新已有安装前应审阅升级 SQL 和安装授权矩阵。

### 升级到 1.5.2

1.5.2 新增 PGXN 分发，SQL 对象保持一致。安装匹配的 SQL 文件后执行 `ALTER EXTENSION pg_lock_tree UPDATE TO '1.5.2'`。
