---
title: "pg_later"
linkTitle: "pg_later"
description: "执行查询，并在稍后异步获取查询结果"
weight: 1090
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/ChuckHend/pg_later">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">ChuckHend/pg_later</div>
    <div class="ext-card__desc">https://github.com/ChuckHend/pg_later</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_later-0.5.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_later-0.5.0.tar.gz</div>
    <div class="ext-card__desc">pg_later-0.5.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_later`**](/ext/e/pg_later) | `0.5.0` | <a class="ext-badge ext-badge--cate time" href="/ext/cate/time">TIME</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1090  | [**`pg_later`**](/ext/e/pg_later) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pglater` |
{.ext-table .wide .expand}

| **相关扩展** | [`pgmq`](/ext/e/pgmq) [`pg_task`](/ext/e/pg_task) [`pg_cron`](/ext/e/pg_cron) [`pg_dispatch`](/ext/e/pg_dispatch) [`pgagent`](/ext/e/pgagent) [`pg_dbms_job`](/ext/e/pg_dbms_job) [`pg_background`](/ext/e/pg_background) [`pg_durable`](/ext/e/pg_durable) [`omni_worker`](/ext/e/omni_worker) [`pg_jobmon`](/ext/e/pg_jobmon) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.5.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_later` | `pgmq` |
| [**RPM**](/ext/rpm#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.5.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_later_$v` | `pgmq_$v` |
| [**DEB**](/ext/deb#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.5.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-later` | `postgresql-$v-pgmq` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 | AVAIL PIGSTY 0.4.0 1 |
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
@ el9.x86_64 19 pg_later_19 pg_later_19-0.5.0-1PGSTY.el9.x86_64.rpm pigsty 0.5.0 2.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_later_19-0.5.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pg_later_19 pg_later_19-0.5.0-1PGSTY.el9.aarch64.rpm pigsty 0.5.0 2.2MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_later_19-0.5.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pg_later_19 pg_later_19-0.5.0-1PGSTY.el10.x86_64.rpm pigsty 0.5.0 2.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_later_19-0.5.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pg_later_19 pg_later_19-0.5.0-1PGSTY.el10.aarch64.rpm pigsty 0.5.0 2.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_later_19-0.5.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-later postgresql-19-pg-later_0.5.0-1PGSTY~bookworm_amd64.deb pigsty 0.5.0 1.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-later/postgresql-19-pg-later_0.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-later postgresql-19-pg-later_0.5.0-1PGSTY~bookworm_arm64.deb pigsty 0.5.0 1.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-later/postgresql-19-pg-later_0.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-later postgresql-19-pg-later_0.5.0-1PGSTY~trixie_amd64.deb pigsty 0.5.0 1.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-later/postgresql-19-pg-later_0.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-later postgresql-19-pg-later_0.5.0-1PGSTY~trixie_arm64.deb pigsty 0.5.0 1.7MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-later/postgresql-19-pg-later_0.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-later postgresql-19-pg-later_0.5.0-1PGSTY~jammy_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-later/postgresql-19-pg-later_0.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-later postgresql-19-pg-later_0.5.0-1PGSTY~jammy_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-later/postgresql-19-pg-later_0.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-later postgresql-19-pg-later_0.5.0-1PGSTY~noble_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-later/postgresql-19-pg-later_0.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-later postgresql-19-pg-later_0.5.0-1PGSTY~noble_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-later/postgresql-19-pg-later_0.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-later postgresql-19-pg-later_0.5.0-1PGSTY~resolute_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-later/postgresql-19-pg-later_0.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-later postgresql-19-pg-later_0.5.0-1PGSTY~resolute_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-later/postgresql-19-pg-later_0.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pg_later_18 pg_later_18-0.4.0-4PIGSTY.el8.x86_64.rpm pigsty 0.4.0 3.2MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_later_18-0.4.0-4PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pg_later_18 pg_later_18-0.4.0-4PIGSTY.el8.aarch64.rpm pigsty 0.4.0 2.9MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_later_18-0.4.0-4PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pg_later_18 pg_later_18-0.5.0-1PGSTY.el9.x86_64.rpm pigsty 0.5.0 2.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_later_18-0.5.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pg_later_18 pg_later_18-0.5.0-1PGSTY.el9.aarch64.rpm pigsty 0.5.0 2.2MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_later_18-0.5.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pg_later_18 pg_later_18-0.5.0-1PGSTY.el10.x86_64.rpm pigsty 0.5.0 2.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_later_18-0.5.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pg_later_18 pg_later_18-0.5.0-1PGSTY.el10.aarch64.rpm pigsty 0.5.0 2.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_later_18-0.5.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-later postgresql-18-pg-later_0.5.0-1PGSTY~bookworm_amd64.deb pigsty 0.5.0 1.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-later/postgresql-18-pg-later_0.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-later postgresql-18-pg-later_0.5.0-1PGSTY~bookworm_arm64.deb pigsty 0.5.0 1.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-later/postgresql-18-pg-later_0.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-later postgresql-18-pg-later_0.5.0-1PGSTY~trixie_amd64.deb pigsty 0.5.0 1.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-later/postgresql-18-pg-later_0.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-later postgresql-18-pg-later_0.5.0-1PGSTY~trixie_arm64.deb pigsty 0.5.0 1.7MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-later/postgresql-18-pg-later_0.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-later postgresql-18-pg-later_0.5.0-1PGSTY~jammy_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-later/postgresql-18-pg-later_0.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-later postgresql-18-pg-later_0.5.0-1PGSTY~jammy_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-later/postgresql-18-pg-later_0.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-later postgresql-18-pg-later_0.5.0-1PGSTY~noble_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-later/postgresql-18-pg-later_0.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-later postgresql-18-pg-later_0.5.0-1PGSTY~noble_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-later/postgresql-18-pg-later_0.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-later postgresql-18-pg-later_0.5.0-1PGSTY~resolute_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-later/postgresql-18-pg-later_0.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-later postgresql-18-pg-later_0.5.0-1PGSTY~resolute_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-later/postgresql-18-pg-later_0.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pg_later_17 pg_later_17-0.4.0-4PIGSTY.el8.x86_64.rpm pigsty 0.4.0 3.2MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_later_17-0.4.0-4PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pg_later_17 pg_later_17-0.4.0-4PIGSTY.el8.aarch64.rpm pigsty 0.4.0 2.9MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_later_17-0.4.0-4PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pg_later_17 pg_later_17-0.5.0-1PGSTY.el9.x86_64.rpm pigsty 0.5.0 2.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_later_17-0.5.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pg_later_17 pg_later_17-0.5.0-1PGSTY.el9.aarch64.rpm pigsty 0.5.0 2.2MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_later_17-0.5.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pg_later_17 pg_later_17-0.5.0-1PGSTY.el10.x86_64.rpm pigsty 0.5.0 2.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_later_17-0.5.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pg_later_17 pg_later_17-0.5.0-1PGSTY.el10.aarch64.rpm pigsty 0.5.0 2.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_later_17-0.5.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-later postgresql-17-pg-later_0.5.0-1PGSTY~bookworm_amd64.deb pigsty 0.5.0 1.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-later/postgresql-17-pg-later_0.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-later postgresql-17-pg-later_0.5.0-1PGSTY~bookworm_arm64.deb pigsty 0.5.0 1.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-later/postgresql-17-pg-later_0.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-later postgresql-17-pg-later_0.5.0-1PGSTY~trixie_amd64.deb pigsty 0.5.0 1.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-later/postgresql-17-pg-later_0.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-later postgresql-17-pg-later_0.5.0-1PGSTY~trixie_arm64.deb pigsty 0.5.0 1.7MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-later/postgresql-17-pg-later_0.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-later postgresql-17-pg-later_0.5.0-1PGSTY~jammy_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-later/postgresql-17-pg-later_0.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-later postgresql-17-pg-later_0.5.0-1PGSTY~jammy_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-later/postgresql-17-pg-later_0.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-later postgresql-17-pg-later_0.5.0-1PGSTY~noble_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-later/postgresql-17-pg-later_0.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-later postgresql-17-pg-later_0.5.0-1PGSTY~noble_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-later/postgresql-17-pg-later_0.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-later postgresql-17-pg-later_0.5.0-1PGSTY~resolute_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-later/postgresql-17-pg-later_0.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-later postgresql-17-pg-later_0.5.0-1PGSTY~resolute_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-later/postgresql-17-pg-later_0.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pg_later_16 pg_later_16-0.4.0-4PIGSTY.el8.x86_64.rpm pigsty 0.4.0 3.2MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_later_16-0.4.0-4PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pg_later_16 pg_later_16-0.4.0-4PIGSTY.el8.aarch64.rpm pigsty 0.4.0 2.9MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_later_16-0.4.0-4PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pg_later_16 pg_later_16-0.5.0-1PGSTY.el9.x86_64.rpm pigsty 0.5.0 2.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_later_16-0.5.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pg_later_16 pg_later_16-0.5.0-1PGSTY.el9.aarch64.rpm pigsty 0.5.0 2.2MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_later_16-0.5.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pg_later_16 pg_later_16-0.5.0-1PGSTY.el10.x86_64.rpm pigsty 0.5.0 2.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_later_16-0.5.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pg_later_16 pg_later_16-0.5.0-1PGSTY.el10.aarch64.rpm pigsty 0.5.0 2.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_later_16-0.5.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-later postgresql-16-pg-later_0.5.0-1PGSTY~bookworm_amd64.deb pigsty 0.5.0 1.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-later/postgresql-16-pg-later_0.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-later postgresql-16-pg-later_0.5.0-1PGSTY~bookworm_arm64.deb pigsty 0.5.0 1.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-later/postgresql-16-pg-later_0.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-later postgresql-16-pg-later_0.5.0-1PGSTY~trixie_amd64.deb pigsty 0.5.0 1.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-later/postgresql-16-pg-later_0.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-later postgresql-16-pg-later_0.5.0-1PGSTY~trixie_arm64.deb pigsty 0.5.0 1.7MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-later/postgresql-16-pg-later_0.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-later postgresql-16-pg-later_0.5.0-1PGSTY~jammy_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-later/postgresql-16-pg-later_0.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-later postgresql-16-pg-later_0.5.0-1PGSTY~jammy_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-later/postgresql-16-pg-later_0.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-later postgresql-16-pg-later_0.5.0-1PGSTY~noble_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-later/postgresql-16-pg-later_0.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-later postgresql-16-pg-later_0.5.0-1PGSTY~noble_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-later/postgresql-16-pg-later_0.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-later postgresql-16-pg-later_0.5.0-1PGSTY~resolute_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-later/postgresql-16-pg-later_0.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-later postgresql-16-pg-later_0.5.0-1PGSTY~resolute_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-later/postgresql-16-pg-later_0.5.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pg_later_15 pg_later_15-0.4.0-4PIGSTY.el8.x86_64.rpm pigsty 0.4.0 3.2MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pg_later_15-0.4.0-4PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pg_later_15 pg_later_15-0.4.0-4PIGSTY.el8.aarch64.rpm pigsty 0.4.0 2.9MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pg_later_15-0.4.0-4PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pg_later_15 pg_later_15-0.5.0-1PGSTY.el9.x86_64.rpm pigsty 0.5.0 2.3MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pg_later_15-0.5.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pg_later_15 pg_later_15-0.5.0-1PGSTY.el9.aarch64.rpm pigsty 0.5.0 2.2MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pg_later_15-0.5.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pg_later_15 pg_later_15-0.5.0-1PGSTY.el10.x86_64.rpm pigsty 0.5.0 2.3MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pg_later_15-0.5.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pg_later_15 pg_later_15-0.5.0-1PGSTY.el10.aarch64.rpm pigsty 0.5.0 2.2MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pg_later_15-0.5.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-later postgresql-15-pg-later_0.5.0-1PGSTY~bookworm_amd64.deb pigsty 0.5.0 1.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-later/postgresql-15-pg-later_0.5.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-later postgresql-15-pg-later_0.5.0-1PGSTY~bookworm_arm64.deb pigsty 0.5.0 1.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pg-later/postgresql-15-pg-later_0.5.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-later postgresql-15-pg-later_0.5.0-1PGSTY~trixie_amd64.deb pigsty 0.5.0 1.9MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-later/postgresql-15-pg-later_0.5.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-later postgresql-15-pg-later_0.5.0-1PGSTY~trixie_arm64.deb pigsty 0.5.0 1.7MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pg-later/postgresql-15-pg-later_0.5.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-later postgresql-15-pg-later_0.5.0-1PGSTY~jammy_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-later/postgresql-15-pg-later_0.5.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-later postgresql-15-pg-later_0.5.0-1PGSTY~jammy_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pg-later/postgresql-15-pg-later_0.5.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-later postgresql-15-pg-later_0.5.0-1PGSTY~noble_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-later/postgresql-15-pg-later_0.5.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-later postgresql-15-pg-later_0.5.0-1PGSTY~noble_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pg-later/postgresql-15-pg-later_0.5.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-later postgresql-15-pg-later_0.5.0-1PGSTY~resolute_amd64.deb pigsty 0.5.0 2.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-later/postgresql-15-pg-later_0.5.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-later postgresql-15-pg-later_0.5.0-1PGSTY~resolute_arm64.deb pigsty 0.5.0 2.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pg-later/postgresql-15-pg-later_0.5.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_later` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_later         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_later` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_later
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_later -v 19  # PG 19
pig ext install -y pg_later -v 18  # PG 18
pig ext install -y pg_later -v 17  # PG 17
pig ext install -y pg_later -v 16  # PG 16
pig ext install -y pg_later -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_later_19       # PG 19
dnf install -y pg_later_18       # PG 18
dnf install -y pg_later_17       # PG 17
dnf install -y pg_later_16       # PG 16
dnf install -y pg_later_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-later   # PG 19
apt install -y postgresql-18-pg-later   # PG 18
apt install -y postgresql-17-pg-later   # PG 17
apt install -y postgresql-16-pg-later   # PG 16
apt install -y postgresql-15-pg-later   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_later'
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_later" CASCADE;  -- 依赖: pgmq
```

## 用法

来源：

- [官方源码 1](https://api.pgxn.org/src/pg_later/pg_later-0.5.0/README.md)
- [官方源码 2](https://api.pgxn.org/src/pg_later/pg_later-0.5.0/Cargo.toml)
- [官方源码 3](https://api.pgxn.org/src/pg_later/pg_later-0.5.0/pg_later.control)
- [官方源码 4](https://api.pgxn.org/src/pg_later/pg_later-0.5.0/src/api.rs)
- [官方源码 5](https://api.pgxn.org/src/pg_later/pg_later-0.5.0/src/bgw.rs)
- [官方源码 6](https://api.pgxn.org/src/pg_later/pg_later-0.5.0/src/guc.rs)
- [官方源码 7](https://api.pgxn.org/src/pg_later/pg_later-0.5.0/src/util.rs)

`pg_later` 0.5.0 通过 `pgmq` 队列异步执行 SQL，并返回任务 ID，供稍后获取结果。0.5.0 源码提供 PostgreSQL 15–19 的构建特性，较早版本还支持过更旧的主版本。

### 配置

该库要求加入 `shared_preload_libraries` 并重启 PostgreSQL。已有预加载列表时追加 `pg_later`。必须明确配置后台进程的数据库连接：依次选择 `pglater.host`、`PGLATER_SOCKET_URL`、`DATABASE_URL`。套接字配置使用 URL 查询参数指定主机、端口、用户与数据库。

```ini
shared_preload_libraries = 'pg_later'
pglater.host = 'postgresql:///?host=/tmp&port=5432&user=pglater_worker&dbname=app'
```

应单独创建后台角色并配置认证，仅授予队列及待执行语句所需的权限。任务使用该连接的身份执行，而非提交会话的角色。创建扩展需要超级用户，且必须能够安装 `pgmq`。请在后台连接指定的数据库中初始化队列。

### 快速开始

初始化扩展后端：

```sql
CREATE EXTENSION pg_later CASCADE;
SELECT pglater.init();
```

立即执行一条 SQL 查询：

```sql
SELECT pglater.exec(
  'SELECT * FROM pg_available_extensions ORDER BY name LIMIT 2'
) AS job_id;
```

```text
 job_id
--------
     1
```

稍后通过任务 ID 获取结果：

```sql
SELECT pglater.fetch_results(1);
```

```json
{
  "query": "select * from pg_available_extensions order by name limit 2",
  "job_id": 1,
  "result": [
    {
      "name": "adminpack",
      "comment": "administrative functions for PostgreSQL",
      "default_version": "2.1",
      "installed_version": null
    },
    {
      "name": "amcheck",
      "comment": "functions for verifying relation integrity",
      "default_version": "1.3",
      "installed_version": null
    }
  ],
  "status": "success"
}
```


### API 与运行边界

- `pglater.exec(query, delay, validate)` 返回队列消息 ID。延迟默认为零秒，验证默认开启；验证只检查语法解析，不检查授权或语句安全性。
- `pglater.fetch_results(job_id)` 在结果存在时返回 JSON，尚无结果时返回 NULL；应检查结果状态以区分成功与失败的任务。
- `pglater.init` 创建任务与结果队列。后台进程会归档已处理任务，包括报告查询失败的任务；这不等于自动重试 SQL。
- 任务 SQL 会写入日志，结果行会整体转换为 JSON。应限制队列访问，避免在提交语句中放入密钥。该后台 API 不保留调用者的事务或会话状态。
