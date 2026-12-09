---
title: "pgx_ulid"
linkTitle: "pgx_ulid"
description: "ULID数据类型与函数"
weight: 4510
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pksunkara/pgx_ulid">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pksunkara/pgx_ulid</div>
    <div class="ext-card__desc">https://github.com/pksunkara/pgx_ulid</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgx_ulid-0.3.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgx_ulid-0.3.1.tar.gz</div>
    <div class="ext-card__desc">pgx_ulid-0.3.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgx_ulid`**](/ext/e/pgx_ulid) | `0.3.1` | <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4510  | [**`pgx_ulid`**](/ext/e/pgx_ulid) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_uuidv7`](/ext/e/pg_uuidv7) [`sequential_uuids`](/ext/e/sequential_uuids) [`snowflake`](/ext/e/snowflake) [`pg_idkit`](/ext/e/pg_idkit) [`pg_uuid_v8`](/ext/e/pg_uuid_v8) [`uuid-ossp`](/ext/e/uuid-ossp) [`typeid`](/ext/e/typeid) [`permuteseq`](/ext/e/permuteseq) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Only monotonic generation requires preload.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.1` | {{< pgvers "19,18,17,16,15" >}} | `pgx_ulid` | - |
| [**RPM**](/ext/rpm#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.1` | {{< pgvers "19,18,17,16,15" >}} | `pgx_ulid_$v` | - |
| [**DEB**](/ext/deb#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.3.1` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgx-ulid` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| el9.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| el9.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| el10.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| el10.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| d12.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| d12.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| d13.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| d13.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| u22.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| u22.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| u24.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| u24.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| u26.x86_64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
| u26.aarch64 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 | AVAIL PIGSTY 0.3.1 1 |
@ el9.x86_64 19 pgx_ulid_19 pgx_ulid_19-0.3.1-1PGSTY.el9.x86_64.rpm pigsty 0.3.1 263.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgx_ulid_19-0.3.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgx_ulid_19 pgx_ulid_19-0.3.1-1PGSTY.el9.aarch64.rpm pigsty 0.3.1 253.9KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgx_ulid_19-0.3.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgx_ulid_19 pgx_ulid_19-0.3.1-1PGSTY.el10.x86_64.rpm pigsty 0.3.1 263.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgx_ulid_19-0.3.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgx_ulid_19 pgx_ulid_19-0.3.1-1PGSTY.el10.aarch64.rpm pigsty 0.3.1 254.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgx_ulid_19-0.3.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb pigsty 0.3.1 213.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb pigsty 0.3.1 189.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb pigsty 0.3.1 213.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb pigsty 0.3.1 189.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb pigsty 0.3.1 234.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb pigsty 0.3.1 220.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb pigsty 0.3.1 232.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb pigsty 0.3.1 220.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb pigsty 0.3.1 231.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb pigsty 0.3.1 219.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgx_ulid_18 pgx_ulid_18-0.3.1-1PGSTY.el8.x86_64.rpm pigsty 0.3.1 254.1KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgx_ulid_18-0.3.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pgx_ulid_18 pgx_ulid_18-0.3.1-1PGSTY.el8.aarch64.rpm pigsty 0.3.1 233.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgx_ulid_18-0.3.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pgx_ulid_18 pgx_ulid_18-0.3.1-1PGSTY.el9.x86_64.rpm pigsty 0.3.1 259.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgx_ulid_18-0.3.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgx_ulid_18 pgx_ulid_18-0.3.1-1PGSTY.el9.aarch64.rpm pigsty 0.3.1 250.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgx_ulid_18-0.3.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgx_ulid_18 pgx_ulid_18-0.3.1-1PGSTY.el10.x86_64.rpm pigsty 0.3.1 260.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgx_ulid_18-0.3.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgx_ulid_18 pgx_ulid_18-0.3.1-1PGSTY.el10.aarch64.rpm pigsty 0.3.1 251.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgx_ulid_18-0.3.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb pigsty 0.3.1 211.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb pigsty 0.3.1 187.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb pigsty 0.3.1 211.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb pigsty 0.3.1 187.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb pigsty 0.3.1 231.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb pigsty 0.3.1 218.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb pigsty 0.3.1 229.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb pigsty 0.3.1 217.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb pigsty 0.3.1 228.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb pigsty 0.3.1 217.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgx_ulid_17 pgx_ulid_17-0.3.1-1PGSTY.el8.x86_64.rpm pigsty 0.3.1 250.9KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgx_ulid_17-0.3.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgx_ulid_17 pgx_ulid_17-0.3.1-1PGSTY.el8.aarch64.rpm pigsty 0.3.1 230.3KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgx_ulid_17-0.3.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgx_ulid_17 pgx_ulid_17-0.3.1-1PGSTY.el9.x86_64.rpm pigsty 0.3.1 256.3KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgx_ulid_17-0.3.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgx_ulid_17 pgx_ulid_17-0.3.1-1PGSTY.el9.aarch64.rpm pigsty 0.3.1 247.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgx_ulid_17-0.3.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgx_ulid_17 pgx_ulid_17-0.3.1-1PGSTY.el10.x86_64.rpm pigsty 0.3.1 256.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgx_ulid_17-0.3.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgx_ulid_17 pgx_ulid_17-0.3.1-1PGSTY.el10.aarch64.rpm pigsty 0.3.1 247.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgx_ulid_17-0.3.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb pigsty 0.3.1 209.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb pigsty 0.3.1 185.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb pigsty 0.3.1 209.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb pigsty 0.3.1 185.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb pigsty 0.3.1 228.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb pigsty 0.3.1 215.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb pigsty 0.3.1 226.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb pigsty 0.3.1 214.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb pigsty 0.3.1 225.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb pigsty 0.3.1 214.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgx_ulid_16 pgx_ulid_16-0.3.1-1PGSTY.el8.x86_64.rpm pigsty 0.3.1 249.4KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgx_ulid_16-0.3.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pgx_ulid_16 pgx_ulid_16-0.3.1-1PGSTY.el8.aarch64.rpm pigsty 0.3.1 228.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgx_ulid_16-0.3.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pgx_ulid_16 pgx_ulid_16-0.3.1-1PGSTY.el9.x86_64.rpm pigsty 0.3.1 254.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgx_ulid_16-0.3.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pgx_ulid_16 pgx_ulid_16-0.3.1-1PGSTY.el9.aarch64.rpm pigsty 0.3.1 245.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgx_ulid_16-0.3.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pgx_ulid_16 pgx_ulid_16-0.3.1-1PGSTY.el10.x86_64.rpm pigsty 0.3.1 254.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgx_ulid_16-0.3.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgx_ulid_16 pgx_ulid_16-0.3.1-1PGSTY.el10.aarch64.rpm pigsty 0.3.1 245.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgx_ulid_16-0.3.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb pigsty 0.3.1 207.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb pigsty 0.3.1 184.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb pigsty 0.3.1 208.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb pigsty 0.3.1 185.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb pigsty 0.3.1 227.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb pigsty 0.3.1 214.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb pigsty 0.3.1 225.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb pigsty 0.3.1 213.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb pigsty 0.3.1 224.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb pigsty 0.3.1 213.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgx_ulid_15 pgx_ulid_15-0.3.1-1PGSTY.el8.x86_64.rpm pigsty 0.3.1 244.7KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgx_ulid_15-0.3.1-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pgx_ulid_15 pgx_ulid_15-0.3.1-1PGSTY.el8.aarch64.rpm pigsty 0.3.1 223.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgx_ulid_15-0.3.1-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pgx_ulid_15 pgx_ulid_15-0.3.1-1PGSTY.el9.x86_64.rpm pigsty 0.3.1 249.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgx_ulid_15-0.3.1-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pgx_ulid_15 pgx_ulid_15-0.3.1-1PGSTY.el9.aarch64.rpm pigsty 0.3.1 239.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgx_ulid_15-0.3.1-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pgx_ulid_15 pgx_ulid_15-0.3.1-1PGSTY.el10.x86_64.rpm pigsty 0.3.1 249.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgx_ulid_15-0.3.1-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgx_ulid_15 pgx_ulid_15-0.3.1-1PGSTY.el10.aarch64.rpm pigsty 0.3.1 240.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgx_ulid_15-0.3.1-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb pigsty 0.3.1 204.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb pigsty 0.3.1 181.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb pigsty 0.3.1 204.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb pigsty 0.3.1 182.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb pigsty 0.3.1 223.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb pigsty 0.3.1 211.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb pigsty 0.3.1 221.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb pigsty 0.3.1 209.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb pigsty 0.3.1 220.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb pigsty 0.3.1 209.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.3.1-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgx_ulid` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgx_ulid         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgx_ulid` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgx_ulid
```

```bash {tab="pig" value="pig"}
pig ext install -y pgx_ulid -v 19  # PG 19
pig ext install -y pgx_ulid -v 18  # PG 18
pig ext install -y pgx_ulid -v 17  # PG 17
pig ext install -y pgx_ulid -v 16  # PG 16
pig ext install -y pgx_ulid -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgx_ulid_19       # PG 19
dnf install -y pgx_ulid_18       # PG 18
dnf install -y pgx_ulid_17       # PG 17
dnf install -y pgx_ulid_16       # PG 16
dnf install -y pgx_ulid_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgx-ulid   # PG 19
apt install -y postgresql-18-pgx-ulid   # PG 18
apt install -y postgresql-17-pgx-ulid   # PG 17
apt install -y postgresql-16-pgx-ulid   # PG 16
apt install -y postgresql-15-pgx-ulid   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pgx_ulid";
```

## 用法

来源：

- [Upgrade SQL](https://github.com/pksunkara/pgx_ulid/blob/v0.3.1/sql/pgx_ulid--0.3.0--0.3.1.sql)

- [README.md](https://github.com/pksunkara/pgx_ulid/blob/v0.3.1/README.md)
- [pgx_ulid.control](https://github.com/pksunkara/pgx_ulid/blob/v0.3.1/pgx_ulid.control)
- [Cargo.toml](https://github.com/pksunkara/pgx_ulid/blob/v0.3.1/Cargo.toml)
- [LICENSE](https://github.com/pksunkara/pgx_ulid/blob/v0.3.1/LICENSE)

`pgx_ulid` 0.3.1 提供二进制 `ulid` 类型、生成器，以及与 `timestamp`、`uuid` 的双向类型转换。该标签使用 pgrx 0.20.1，提供 PostgreSQL 15–19 构建特性。control 文件确定了规范扩展名，尽管 README 中一个示例使用较短的名称 ulid。

### 生成与查询标识符

```sql
CREATE EXTENSION pgx_ulid;
SELECT gen_ulid();
CREATE TABLE users (
  id ulid NOT NULL DEFAULT gen_ulid() PRIMARY KEY,
  name text NOT NULL
);
ALTER TABLE users
ADD COLUMN created_at timestamp GENERATED ALWAYS AS (id::timestamp) STORED;
SELECT * FROM users
WHERE id BETWEEN '2023-09-15'::timestamp::ulid
            AND '2023-09-16'::timestamp::ulid;
```

安装需要超级用户。普通生成与类型转换无需预加载。时间戳转 ULID 会生成以时间戳为前缀、其余部分补零的值，应按应用查询选择合适的区间边界。

### 单调生成

仅单调生成器需要共享内存。保留其他预加载项，加入库并重启：

```ini
shared_preload_libraries = 'pgx_ulid'
```

```sql
SELECT gen_monotonic_ulid();
```

`gen_monotonic_ulid()` 通过共享内存与 LWLock 保存上次生成值，溢出时可能报错。它只在实例内生成，不保证跨集群顺序。安装其他版本二进制与迁移已有数据库是独立操作，修改 SQL 对象前应检查可用的扩展升级路径。

### 版本 0.3.1

本版新增从恰好 16 字节到 `ulid` 的隐式转换，长度不符时报错。生成器和 min/max 聚合现声明为并行安全，B-tree 操作符族启用索引去重。安装匹配文件并替换加载旧库的会话后，执行发行版提供的 SQL 升级；已预加载库的实例需要重启。

```sql
ALTER EXTENSION pgx_ulid UPDATE TO '0.3.1';
SELECT decode('0186cb6525d781da815c7e25a6bfe7db', 'hex')::ulid;
```

该标签包含 0.2.3 到 0.3.0、0.3.0 到 0.3.1 的升级脚本。更新旧数据库前，须确认已安装的软件包包含所需路径。
