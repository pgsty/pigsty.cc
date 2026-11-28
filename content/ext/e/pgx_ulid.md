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
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgx_ulid-0.2.3.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgx_ulid-0.2.3.tar.gz</div>
    <div class="ext-card__desc">pgx_ulid-0.2.3.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgx_ulid`**](/ext/e/pgx_ulid) | `0.2.3` | <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang rust" href="/ext/language#rust">Rust</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4510  | [**`pgx_ulid`**](/ext/e/pgx_ulid) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_uuidv7`](/ext/e/pg_uuidv7) [`sequential_uuids`](/ext/e/sequential_uuids) [`snowflake`](/ext/e/snowflake) [`pg_idkit`](/ext/e/pg_idkit) [`pg_uuid_v8`](/ext/e/pg_uuid_v8) [`uuid-ossp`](/ext/e/uuid-ossp) [`typeid`](/ext/e/typeid) [`permuteseq`](/ext/e/permuteseq) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> shared_preload_libraries = pgx_ulid is only required for gen_monotonic_ulid(); other functions work without it.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pgx_ulid` | - |
| [**RPM**](/ext/rpm#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.3` | {{< pgvers "19,18,17,16,15" >}} | `pgx_ulid_$v` | - |
| [**DEB**](/ext/deb#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `0.2.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgx-ulid` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| el9.x86_64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| el9.aarch64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| el10.x86_64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| el10.aarch64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| d12.x86_64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| d12.aarch64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| d13.x86_64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| d13.aarch64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| u22.x86_64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| u22.aarch64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| u24.x86_64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| u24.aarch64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| u26.x86_64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
| u26.aarch64 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 | AVAIL PIGSTY 0.2.3 1 |
@ el9.x86_64 19 pgx_ulid_19 pgx_ulid_19-0.2.3-4PGSTY.el9.x86_64.rpm pigsty 0.2.3 941.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgx_ulid_19-0.2.3-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgx_ulid_19 pgx_ulid_19-0.2.3-4PGSTY.el9.aarch64.rpm pigsty 0.2.3 903.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgx_ulid_19-0.2.3-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgx_ulid_19 pgx_ulid_19-0.2.3-4PGSTY.el10.x86_64.rpm pigsty 0.2.3 942.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgx_ulid_19-0.2.3-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgx_ulid_19 pgx_ulid_19-0.2.3-4PGSTY.el10.aarch64.rpm pigsty 0.2.3 904.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgx_ulid_19-0.2.3-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.2.3-4PGSTY~bookworm_amd64.deb pigsty 0.2.3 640.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.2.3-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.2.3-4PGSTY~bookworm_arm64.deb pigsty 0.2.3 561.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.2.3-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.2.3-4PGSTY~trixie_amd64.deb pigsty 0.2.3 640.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.2.3-4PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.2.3-4PGSTY~trixie_arm64.deb pigsty 0.2.3 560.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.2.3-4PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.2.3-4PGSTY~jammy_amd64.deb pigsty 0.2.3 711.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.2.3-4PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.2.3-4PGSTY~jammy_arm64.deb pigsty 0.2.3 659.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.2.3-4PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.2.3-4PGSTY~noble_amd64.deb pigsty 0.2.3 709.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.2.3-4PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.2.3-4PGSTY~noble_arm64.deb pigsty 0.2.3 653.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.2.3-4PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.2.3-4PGSTY~resolute_amd64.deb pigsty 0.2.3 700.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.2.3-4PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pgx-ulid postgresql-19-pgx-ulid_0.2.3-4PGSTY~resolute_arm64.deb pigsty 0.2.3 651.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-19-pgx-ulid_0.2.3-4PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgx_ulid_18 pgx_ulid_18-0.2.3-3PIGSTY.el8.x86_64.rpm pigsty 0.2.3 912.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgx_ulid_18-0.2.3-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pgx_ulid_18 pgx_ulid_18-0.2.3-3PIGSTY.el8.aarch64.rpm pigsty 0.2.3 822.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgx_ulid_18-0.2.3-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pgx_ulid_18 pgx_ulid_18-0.2.3-4PGSTY.el9.x86_64.rpm pigsty 0.2.3 936.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgx_ulid_18-0.2.3-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgx_ulid_18 pgx_ulid_18-0.2.3-4PGSTY.el9.aarch64.rpm pigsty 0.2.3 896.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgx_ulid_18-0.2.3-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgx_ulid_18 pgx_ulid_18-0.2.3-4PGSTY.el10.x86_64.rpm pigsty 0.2.3 937.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgx_ulid_18-0.2.3-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgx_ulid_18 pgx_ulid_18-0.2.3-4PGSTY.el10.aarch64.rpm pigsty 0.2.3 896.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgx_ulid_18-0.2.3-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.2.3-4PGSTY~bookworm_amd64.deb pigsty 0.2.3 638.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.2.3-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.2.3-4PGSTY~bookworm_arm64.deb pigsty 0.2.3 557.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.2.3-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.2.3-4PGSTY~trixie_amd64.deb pigsty 0.2.3 638.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.2.3-4PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.2.3-4PGSTY~trixie_arm64.deb pigsty 0.2.3 558.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.2.3-4PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.2.3-4PGSTY~jammy_amd64.deb pigsty 0.2.3 709.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.2.3-4PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.2.3-4PGSTY~jammy_arm64.deb pigsty 0.2.3 656.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.2.3-4PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.2.3-4PGSTY~noble_amd64.deb pigsty 0.2.3 703.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.2.3-4PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.2.3-4PGSTY~noble_arm64.deb pigsty 0.2.3 650.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.2.3-4PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.2.3-4PGSTY~resolute_amd64.deb pigsty 0.2.3 696.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.2.3-4PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pgx-ulid postgresql-18-pgx-ulid_0.2.3-4PGSTY~resolute_arm64.deb pigsty 0.2.3 648.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-18-pgx-ulid_0.2.3-4PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgx_ulid_17 pgx_ulid_17-0.2.3-3PIGSTY.el8.x86_64.rpm pigsty 0.2.3 909.6KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgx_ulid_17-0.2.3-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgx_ulid_17 pgx_ulid_17-0.2.3-3PIGSTY.el8.aarch64.rpm pigsty 0.2.3 819.1KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgx_ulid_17-0.2.3-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgx_ulid_17 pgx_ulid_17-0.2.3-4PGSTY.el9.x86_64.rpm pigsty 0.2.3 931.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgx_ulid_17-0.2.3-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgx_ulid_17 pgx_ulid_17-0.2.3-4PGSTY.el9.aarch64.rpm pigsty 0.2.3 893.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgx_ulid_17-0.2.3-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgx_ulid_17 pgx_ulid_17-0.2.3-4PGSTY.el10.x86_64.rpm pigsty 0.2.3 932.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgx_ulid_17-0.2.3-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgx_ulid_17 pgx_ulid_17-0.2.3-4PGSTY.el10.aarch64.rpm pigsty 0.2.3 893.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgx_ulid_17-0.2.3-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.2.3-4PGSTY~bookworm_amd64.deb pigsty 0.2.3 635.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.2.3-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.2.3-4PGSTY~bookworm_arm64.deb pigsty 0.2.3 557.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.2.3-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.2.3-4PGSTY~trixie_amd64.deb pigsty 0.2.3 635.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.2.3-4PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.2.3-4PGSTY~trixie_arm64.deb pigsty 0.2.3 556.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.2.3-4PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.2.3-4PGSTY~jammy_amd64.deb pigsty 0.2.3 706.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.2.3-4PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.2.3-4PGSTY~jammy_arm64.deb pigsty 0.2.3 654.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.2.3-4PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.2.3-4PGSTY~noble_amd64.deb pigsty 0.2.3 702.8KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.2.3-4PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.2.3-4PGSTY~noble_arm64.deb pigsty 0.2.3 648.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.2.3-4PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.2.3-4PGSTY~resolute_amd64.deb pigsty 0.2.3 694.1KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.2.3-4PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pgx-ulid postgresql-17-pgx-ulid_0.2.3-4PGSTY~resolute_arm64.deb pigsty 0.2.3 645.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-17-pgx-ulid_0.2.3-4PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgx_ulid_16 pgx_ulid_16-0.2.3-3PIGSTY.el8.x86_64.rpm pigsty 0.2.3 908.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgx_ulid_16-0.2.3-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pgx_ulid_16 pgx_ulid_16-0.2.3-3PIGSTY.el8.aarch64.rpm pigsty 0.2.3 817.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgx_ulid_16-0.2.3-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pgx_ulid_16 pgx_ulid_16-0.2.3-4PGSTY.el9.x86_64.rpm pigsty 0.2.3 929.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgx_ulid_16-0.2.3-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pgx_ulid_16 pgx_ulid_16-0.2.3-4PGSTY.el9.aarch64.rpm pigsty 0.2.3 890.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgx_ulid_16-0.2.3-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pgx_ulid_16 pgx_ulid_16-0.2.3-4PGSTY.el10.x86_64.rpm pigsty 0.2.3 928.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgx_ulid_16-0.2.3-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgx_ulid_16 pgx_ulid_16-0.2.3-4PGSTY.el10.aarch64.rpm pigsty 0.2.3 891.7KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgx_ulid_16-0.2.3-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.2.3-4PGSTY~bookworm_amd64.deb pigsty 0.2.3 635.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.2.3-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.2.3-4PGSTY~bookworm_arm64.deb pigsty 0.2.3 554.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.2.3-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.2.3-4PGSTY~trixie_amd64.deb pigsty 0.2.3 634.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.2.3-4PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.2.3-4PGSTY~trixie_arm64.deb pigsty 0.2.3 557.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.2.3-4PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.2.3-4PGSTY~jammy_amd64.deb pigsty 0.2.3 707.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.2.3-4PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.2.3-4PGSTY~jammy_arm64.deb pigsty 0.2.3 653.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.2.3-4PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.2.3-4PGSTY~noble_amd64.deb pigsty 0.2.3 701.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.2.3-4PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.2.3-4PGSTY~noble_arm64.deb pigsty 0.2.3 647.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.2.3-4PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.2.3-4PGSTY~resolute_amd64.deb pigsty 0.2.3 692.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.2.3-4PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pgx-ulid postgresql-16-pgx-ulid_0.2.3-4PGSTY~resolute_arm64.deb pigsty 0.2.3 645.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-16-pgx-ulid_0.2.3-4PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgx_ulid_15 pgx_ulid_15-0.2.3-3PIGSTY.el8.x86_64.rpm pigsty 0.2.3 898.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgx_ulid_15-0.2.3-3PIGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pgx_ulid_15 pgx_ulid_15-0.2.3-3PIGSTY.el8.aarch64.rpm pigsty 0.2.3 808.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgx_ulid_15-0.2.3-3PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pgx_ulid_15 pgx_ulid_15-0.2.3-4PGSTY.el9.x86_64.rpm pigsty 0.2.3 922.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgx_ulid_15-0.2.3-4PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pgx_ulid_15 pgx_ulid_15-0.2.3-4PGSTY.el9.aarch64.rpm pigsty 0.2.3 883.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgx_ulid_15-0.2.3-4PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pgx_ulid_15 pgx_ulid_15-0.2.3-4PGSTY.el10.x86_64.rpm pigsty 0.2.3 922.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgx_ulid_15-0.2.3-4PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgx_ulid_15 pgx_ulid_15-0.2.3-4PGSTY.el10.aarch64.rpm pigsty 0.2.3 884.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgx_ulid_15-0.2.3-4PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.2.3-4PGSTY~bookworm_amd64.deb pigsty 0.2.3 632.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.2.3-4PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.2.3-4PGSTY~bookworm_arm64.deb pigsty 0.2.3 553.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.2.3-4PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.2.3-4PGSTY~trixie_amd64.deb pigsty 0.2.3 632.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.2.3-4PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.2.3-4PGSTY~trixie_arm64.deb pigsty 0.2.3 553.4KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.2.3-4PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.2.3-4PGSTY~jammy_amd64.deb pigsty 0.2.3 702.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.2.3-4PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.2.3-4PGSTY~jammy_arm64.deb pigsty 0.2.3 650.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.2.3-4PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.2.3-4PGSTY~noble_amd64.deb pigsty 0.2.3 692.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.2.3-4PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.2.3-4PGSTY~noble_arm64.deb pigsty 0.2.3 644.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.2.3-4PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.2.3-4PGSTY~resolute_amd64.deb pigsty 0.2.3 689.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.2.3-4PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pgx-ulid postgresql-15-pgx-ulid_0.2.3-4PGSTY~resolute_arm64.deb pigsty 0.2.3 642.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgx-ulid/postgresql-15-pgx-ulid_0.2.3-4PGSTY~resolute_arm64.deb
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


**预加载配置**：

```ini
shared_preload_libraries = 'pgx_ulid';
```


**创建扩展**：

```sql
CREATE EXTENSION pgx_ulid;
```




## 用法

来源：[README](https://github.com/pksunkara/pgx_ulid/blob/master/README.md), [releases](https://github.com/pksunkara/pgx_ulid/releases)

`pgx_ulid` 提供原生 `ulid` 类型、生成器，以及与 `timestamp` 和 `uuid` 的双向 casts。README 记录了二进制存储和 monotonic ULID 支持。pgext catalog 记录 package 和 extension 名均为 `pgx_ulid`，版本 `0.2.3`，覆盖 PostgreSQL 14-18。

### 启用扩展

```sql
CREATE EXTENSION pgx_ulid;
```

### 生成 ULID

```sql
SELECT gen_ulid();
SELECT gen_monotonic_ulid();
```

`gen_monotonic_ulid()` 需要：

```conf
shared_preload_libraries = 'pgx_ulid'
```

README 明确说明该 preload 要求只影响 `gen_monotonic_ulid()`；扩展其他功能无需 preload。

### 将 `ulid` 用作主键

```sql
CREATE TABLE users (
  id ulid NOT NULL DEFAULT gen_ulid() PRIMARY KEY,
  name text NOT NULL
);

SELECT * FROM users
WHERE id = '01ARZ3NDEKTSV4RRFFQ69G5FAV';
```

### Casts 与范围查询

```sql
ALTER TABLE users
ADD COLUMN created_at timestamp GENERATED ALWAYS AS (id::timestamp) STORED;

SELECT * FROM users
WHERE id BETWEEN '2023-09-15'::timestamp::ulid
            AND '2023-09-16'::timestamp::ulid;
```

README 还记录了 `ulid` 与 `uuid` 之间的 casts。

### 注意事项

- Monotonic ULIDs 使用 shared memory 和 LWLock 来保存上一次生成的值。
- README 提到 monotonic generation 理论上可能 overflow 并抛出错误，虽然它认为实践中可忽略。
- 上游 README 也展示 `CREATE EXTENSION ulid`；此 stub 遵循 `db/extension.csv`，其中 package 和 lead extension 都是 `pgx_ulid`。
- GitHub release page 将 `v0.2.3` 列为最新，且只标为 `Release 0.2.3`，没有单独用户侧 release notes。
