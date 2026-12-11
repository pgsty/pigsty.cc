---
title: "edtf_postgres"
linkTitle: "edtf_postgres"
description: "EDTF 日期校验、规范化、边界计算与时态关系"
weight: 1130
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/monumental-archive/edtf/tree/v2.0.4/crates/edtf-postgres">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">crates/edtf-postgres</div>
    <div class="ext-card__desc">https://github.com/monumental-archive/edtf/tree/v2.0.4/crates/edtf-postgres</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/edtf_postgres-2.0.4.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">edtf_postgres-2.0.4.tar.gz</div>
    <div class="ext-card__desc">edtf_postgres-2.0.4.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`edtf_postgres`**](/ext/e/edtf_postgres) | `2.0.4` | <a class="ext-badge ext-badge--cate time" href="/ext/cate/time">TIME</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 1130  | [**`edtf_postgres`**](/ext/e/edtf_postgres) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_when`](/ext/e/pg_when) [`pgcalendar`](/ext/e/pgcalendar) [`pg_rrule`](/ext/e/pg_rrule) [`pg_duration`](/ext/e/pg_duration) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> No SQL upgrade path from 2.0.1 to 2.0.4.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0.4` | {{< pgvers "19,18,17,16,15" >}} | `edtf_postgres` | - |
| [**RPM**](/ext/rpm#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0.4` | {{< pgvers "19,18,17,16,15" >}} | `edtf_postgres_$v` | - |
| [**DEB**](/ext/deb#time) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0.4` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-edtf-postgres` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| el9.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| el9.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| el10.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| el10.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| d12.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| d12.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| d13.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| d13.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| u22.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| u22.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| u24.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| u24.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| u26.x86_64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
| u26.aarch64 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 | AVAIL PIGSTY 2.0.4 1 |
@ el9.x86_64 19 edtf_postgres_19 edtf_postgres_19-2.0.4-1PGSTY.el9.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/edtf_postgres_19-2.0.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 edtf_postgres_19 edtf_postgres_19-2.0.4-1PGSTY.el9.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/edtf_postgres_19-2.0.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 edtf_postgres_19 edtf_postgres_19-2.0.4-1PGSTY.el10.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/edtf_postgres_19-2.0.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 edtf_postgres_19 edtf_postgres_19-2.0.4-1PGSTY.el10.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/edtf_postgres_19-2.0.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-edtf-postgres postgresql-19-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-19-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 edtf_postgres_18 edtf_postgres_18-2.0.4-1PGSTY.el8.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/edtf_postgres_18-2.0.4-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 edtf_postgres_18 edtf_postgres_18-2.0.4-1PGSTY.el8.aarch64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/edtf_postgres_18-2.0.4-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 edtf_postgres_18 edtf_postgres_18-2.0.4-1PGSTY.el9.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/edtf_postgres_18-2.0.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 edtf_postgres_18 edtf_postgres_18-2.0.4-1PGSTY.el9.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/edtf_postgres_18-2.0.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 edtf_postgres_18 edtf_postgres_18-2.0.4-1PGSTY.el10.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/edtf_postgres_18-2.0.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 edtf_postgres_18 edtf_postgres_18-2.0.4-1PGSTY.el10.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/edtf_postgres_18-2.0.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-edtf-postgres postgresql-18-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-18-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 edtf_postgres_17 edtf_postgres_17-2.0.4-1PGSTY.el8.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/edtf_postgres_17-2.0.4-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 edtf_postgres_17 edtf_postgres_17-2.0.4-1PGSTY.el8.aarch64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/edtf_postgres_17-2.0.4-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 edtf_postgres_17 edtf_postgres_17-2.0.4-1PGSTY.el9.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/edtf_postgres_17-2.0.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 edtf_postgres_17 edtf_postgres_17-2.0.4-1PGSTY.el9.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/edtf_postgres_17-2.0.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 edtf_postgres_17 edtf_postgres_17-2.0.4-1PGSTY.el10.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/edtf_postgres_17-2.0.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 edtf_postgres_17 edtf_postgres_17-2.0.4-1PGSTY.el10.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/edtf_postgres_17-2.0.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-edtf-postgres postgresql-17-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-17-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 edtf_postgres_16 edtf_postgres_16-2.0.4-1PGSTY.el8.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/edtf_postgres_16-2.0.4-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 edtf_postgres_16 edtf_postgres_16-2.0.4-1PGSTY.el8.aarch64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/edtf_postgres_16-2.0.4-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 edtf_postgres_16 edtf_postgres_16-2.0.4-1PGSTY.el9.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/edtf_postgres_16-2.0.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 edtf_postgres_16 edtf_postgres_16-2.0.4-1PGSTY.el9.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/edtf_postgres_16-2.0.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 edtf_postgres_16 edtf_postgres_16-2.0.4-1PGSTY.el10.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/edtf_postgres_16-2.0.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 edtf_postgres_16 edtf_postgres_16-2.0.4-1PGSTY.el10.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/edtf_postgres_16-2.0.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-edtf-postgres postgresql-16-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-16-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 edtf_postgres_15 edtf_postgres_15-2.0.4-1PGSTY.el8.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/edtf_postgres_15-2.0.4-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 edtf_postgres_15 edtf_postgres_15-2.0.4-1PGSTY.el8.aarch64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/edtf_postgres_15-2.0.4-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 edtf_postgres_15 edtf_postgres_15-2.0.4-1PGSTY.el9.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/edtf_postgres_15-2.0.4-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 edtf_postgres_15 edtf_postgres_15-2.0.4-1PGSTY.el9.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/edtf_postgres_15-2.0.4-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 edtf_postgres_15 edtf_postgres_15-2.0.4-1PGSTY.el10.x86_64.rpm pigsty 2.0.4 1.5MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/edtf_postgres_15-2.0.4-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 edtf_postgres_15 edtf_postgres_15-2.0.4-1PGSTY.el10.aarch64.rpm pigsty 2.0.4 1.6MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/edtf_postgres_15-2.0.4-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb pigsty 2.0.4 1.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb pigsty 2.0.4 1.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-edtf-postgres postgresql-15-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb pigsty 2.0.4 1.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/e/edtf-postgres/postgresql-15-edtf-postgres_2.0.4-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `edtf_postgres` 扩展的 RPM / DEB 包：

```bash
pig build pkg edtf_postgres         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `edtf_postgres` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install edtf_postgres
```

```bash {tab="pig" value="pig"}
pig ext install -y edtf_postgres -v 19  # PG 19
pig ext install -y edtf_postgres -v 18  # PG 18
pig ext install -y edtf_postgres -v 17  # PG 17
pig ext install -y edtf_postgres -v 16  # PG 16
pig ext install -y edtf_postgres -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y edtf_postgres_19       # PG 19
dnf install -y edtf_postgres_18       # PG 18
dnf install -y edtf_postgres_17       # PG 17
dnf install -y edtf_postgres_16       # PG 16
dnf install -y edtf_postgres_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-edtf-postgres   # PG 19
apt install -y postgresql-18-edtf-postgres   # PG 18
apt install -y postgresql-17-edtf-postgres   # PG 17
apt install -y postgresql-16-edtf-postgres   # PG 16
apt install -y postgresql-15-edtf-postgres   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "edtf_postgres";
```

## 用法

来源：

- [2.0.4 扩展用法](https://github.com/monumental-archive/edtf/blob/v2.0.4/crates/edtf-postgres/README.md)
- [2.0.4 控制文件](https://github.com/monumental-archive/edtf/blob/v2.0.4/crates/edtf-postgres/edtf_postgres.control)
- [上游 SQL 升级脚本](https://github.com/monumental-archive/edtf/tree/v2.0.4/crates/edtf-postgres/sql)
- [2.0.4 变更日志](https://github.com/monumental-archive/edtf/blob/v2.0.4/CHANGELOG.md)

`edtf_postgres` 2.0.4 按 ISO 8601-2:2019 Annex A 验证和规范化扩展日期时间表达式，计算日期边界并比较时间关系。

### 启用与查询

2.0.4 支持 PostgreSQL 15–19。扩展可信且可重定位，拥有数据库 `CREATE` 权限的角色即可安装，无需预加载。

```sql
CREATE EXTENSION edtf_postgres;
SELECT edtf_valid('1985-04-12');
SELECT edtf_level('1985-04-12/..');
SELECT edtf_canonical('1985-04-12');
SELECT edtf_min('1985-04'), edtf_max('1985-04');
SELECT edtf_relation('1985', '1986');
```

SQL 接口处理文本及派生日期，不引入存储型 EDTF 基础类型。限定符或不确定性重要时应保留原始输入，仅将派生边界用于相应查询语义。

### 2.0 版本边界

1.3.5 是最后支持 PostgreSQL 14 的版本。2.0.0 中，`edtf_min` 与 `edtf_max` 对超出 PostgreSQL 有限日期范围的边界返回负或正无穷，替代原先的 NULL；同时修正零年及更早年份的边界。采用新版本时应复核应用谓词与已经存储的派生值。

带 Y 前缀且达到 19 位或更多位数的年份会被拒绝。这个大版本也改变部分歧义范围的规范化与解释；替换已有规范化结果前，应使用代表性的历史输入重新验证。

### 升级到 2.0.4

2.0.1 和 2.0.2 标签的变更首次随 2.0.3 发布到注册表，其中包含对无空格日期范围的修正。2.0.4 更新了依赖。该标签附带的 SQL 脚本允许从 2.0.0 经 2.0.3 升到 2.0.4，也允许从 2.0.3 直接升级。已安装 2.0.1 或 2.0.2 的数据库没有可通往 2.0.4 的后续脚本。

安装新文件后，先查询服务器上实际可用的升级路径：

```sql
SELECT source, target, path
FROM pg_extension_update_paths('edtf_postgres')
WHERE target = '2.0.4' AND source IN ('2.0.0', '2.0.1', '2.0.2', '2.0.3')
ORDER BY source;
```

仅当当前版本存在有效路径时才执行 `ALTER EXTENSION edtf_postgres UPDATE TO '2.0.4'`。如果没有路径，先保留依赖对象并规划有支持的迁移方案。
