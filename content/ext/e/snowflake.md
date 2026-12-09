---
title: "snowflake"
linkTitle: "snowflake"
description: "Snowflake 风格 64 位 ID 生成与序列工具"
weight: 4590
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pgEdge/snowflake">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pgEdge/snowflake</div>
    <div class="ext-card__desc">https://github.com/pgEdge/snowflake</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/snowflake-2.6.1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">snowflake-2.6.1.tar.gz</div>
    <div class="ext-card__desc">snowflake-2.6.1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`snowflake`**](/ext/e/snowflake) | `2.6.1` | <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4590  | [**`snowflake`**](/ext/e/snowflake) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `snowflake` |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_uuidv7`](/ext/e/pg_uuidv7) [`sequential_uuids`](/ext/e/sequential_uuids) [`pg_idkit`](/ext/e/pg_idkit) [`pgx_ulid`](/ext/e/pgx_ulid) [`pg_uuid_v8`](/ext/e/pg_uuid_v8) [`uuid-ossp`](/ext/e/uuid-ossp) [`typeid`](/ext/e/typeid) [`permuteseq`](/ext/e/permuteseq) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> pgEdge kernel required; set snowflake.node=1..1023 before snowflake.nextval().


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.6.1` | {{< pgvers "19,18,17,16,15" >}} | `snowflake` | - |
| [**RPM**](/ext/rpm#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `19.0` | {{< pgvers "19,18,17,16,15" >}} | `pgedge-$v` | - |
| [**DEB**](/ext/deb#func) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `19.0` | {{< pgvers "19,18,17,16,15" >}} | `pgedge-$v` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 18.6 1 | AVAIL PIGSTY 17.11 1 | AVAIL PIGSTY 16.15 1 | AVAIL PIGSTY 15.19 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 18.6 1 | AVAIL PIGSTY 17.11 1 | AVAIL PIGSTY 16.15 1 | AVAIL PIGSTY 15.19 1 |
| el9.x86_64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
| el9.aarch64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
| el10.x86_64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
| el10.aarch64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
| d12.x86_64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
| d12.aarch64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
| d13.x86_64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
| d13.aarch64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
| u22.x86_64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
| u22.aarch64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
| u24.x86_64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
| u24.aarch64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
| u26.x86_64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
| u26.aarch64 | AVAIL PIGSTY 19.0 1 | AVAIL PIGSTY 18.7 1 | AVAIL PIGSTY 17.12 1 | AVAIL PIGSTY 16.16 1 | AVAIL PIGSTY 15.20 1 |
@ el9.x86_64 19 pgedge-19 pgedge-19-19.0-1PGSTY.el9.x86_64.rpm pigsty 19.0 23.4MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgedge-19-19.0-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pgedge-19 pgedge-19-19.0-1PGSTY.el9.aarch64.rpm pigsty 19.0 23.0MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgedge-19-19.0-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pgedge-19 pgedge-19-19.0-1PGSTY.el10.x86_64.rpm pigsty 19.0 23.4MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgedge-19-19.0-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pgedge-19 pgedge-19-19.0-1PGSTY.el10.aarch64.rpm pigsty 19.0 23.1MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgedge-19-19.0-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 pgedge-19 pgedge-19_19.0-1PGSTY~bookworm_amd64.deb pigsty 19.0 23.2MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgedge-19/pgedge-19_19.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 pgedge-19 pgedge-19_19.0-1PGSTY~bookworm_arm64.deb pigsty 19.0 22.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgedge-19/pgedge-19_19.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 pgedge-19 pgedge-19_19.0-1PGSTY~trixie_amd64.deb pigsty 19.0 21.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgedge-19/pgedge-19_19.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 pgedge-19 pgedge-19_19.0-1PGSTY~trixie_arm64.deb pigsty 19.0 20.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgedge-19/pgedge-19_19.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 pgedge-19 pgedge-19_19.0-1PGSTY~jammy_amd64.deb pigsty 19.0 25.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgedge-19/pgedge-19_19.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 pgedge-19 pgedge-19_19.0-1PGSTY~jammy_arm64.deb pigsty 19.0 24.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgedge-19/pgedge-19_19.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 pgedge-19 pgedge-19_19.0-1PGSTY~noble_amd64.deb pigsty 19.0 23.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgedge-19/pgedge-19_19.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 pgedge-19 pgedge-19_19.0-1PGSTY~noble_arm64.deb pigsty 19.0 23.0MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgedge-19/pgedge-19_19.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 pgedge-19 pgedge-19_19.0-1PGSTY~resolute_amd64.deb pigsty 19.0 22.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgedge-19/pgedge-19_19.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 pgedge-19 pgedge-19_19.0-1PGSTY~resolute_arm64.deb pigsty 19.0 22.5MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgedge-19/pgedge-19_19.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pgedge-18 pgedge-18-18.6-3PGSTY.el8.x86_64.rpm pigsty 18.6 12.6MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgedge-18-18.6-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pgedge-18 pgedge-18-18.6-3PGSTY.el8.aarch64.rpm pigsty 18.6 12.2MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgedge-18-18.6-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pgedge-18 pgedge-18-18.7-2PGSTY.el9.x86_64.rpm pigsty 18.7 22.4MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgedge-18-18.7-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pgedge-18 pgedge-18-18.7-2PGSTY.el9.aarch64.rpm pigsty 18.7 22.1MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgedge-18-18.7-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pgedge-18 pgedge-18-18.7-2PGSTY.el10.x86_64.rpm pigsty 18.7 22.6MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgedge-18-18.7-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pgedge-18 pgedge-18-18.7-2PGSTY.el10.aarch64.rpm pigsty 18.7 22.3MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgedge-18-18.7-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 pgedge-18 pgedge-18_18.7-2PGSTY~bookworm_amd64.deb pigsty 18.7 22.4MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgedge-18/pgedge-18_18.7-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 pgedge-18 pgedge-18_18.7-2PGSTY~bookworm_arm64.deb pigsty 18.7 21.8MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgedge-18/pgedge-18_18.7-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 pgedge-18 pgedge-18_18.7-2PGSTY~trixie_amd64.deb pigsty 18.7 20.2MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgedge-18/pgedge-18_18.7-2PGSTY~trixie_amd64.deb
@ d13.aarch64 18 pgedge-18 pgedge-18_18.7-2PGSTY~trixie_arm64.deb pigsty 18.7 19.7MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgedge-18/pgedge-18_18.7-2PGSTY~trixie_arm64.deb
@ u22.x86_64 18 pgedge-18 pgedge-18_18.7-2PGSTY~jammy_amd64.deb pigsty 18.7 22.6MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgedge-18/pgedge-18_18.7-2PGSTY~jammy_amd64.deb
@ u22.aarch64 18 pgedge-18 pgedge-18_18.7-2PGSTY~jammy_arm64.deb pigsty 18.7 24.0MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgedge-18/pgedge-18_18.7-2PGSTY~jammy_arm64.deb
@ u24.x86_64 18 pgedge-18 pgedge-18_18.7-2PGSTY~noble_amd64.deb pigsty 18.7 22.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgedge-18/pgedge-18_18.7-2PGSTY~noble_amd64.deb
@ u24.aarch64 18 pgedge-18 pgedge-18_18.7-2PGSTY~noble_arm64.deb pigsty 18.7 22.1MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgedge-18/pgedge-18_18.7-2PGSTY~noble_arm64.deb
@ u26.x86_64 18 pgedge-18 pgedge-18_18.7-2PGSTY~resolute_amd64.deb pigsty 18.7 21.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgedge-18/pgedge-18_18.7-2PGSTY~resolute_amd64.deb
@ u26.aarch64 18 pgedge-18 pgedge-18_18.7-2PGSTY~resolute_arm64.deb pigsty 18.7 21.6MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgedge-18/pgedge-18_18.7-2PGSTY~resolute_arm64.deb
@ el8.x86_64 17 pgedge-17 pgedge-17-17.11-3PGSTY.el8.x86_64.rpm pigsty 17.11 12.2MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgedge-17-17.11-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pgedge-17 pgedge-17-17.11-3PGSTY.el8.aarch64.rpm pigsty 17.11 11.7MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgedge-17-17.11-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pgedge-17 pgedge-17-17.12-3PGSTY.el9.x86_64.rpm pigsty 17.12 21.7MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgedge-17-17.12-3PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pgedge-17 pgedge-17-17.12-3PGSTY.el9.aarch64.rpm pigsty 17.12 21.4MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgedge-17-17.12-3PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pgedge-17 pgedge-17-17.12-3PGSTY.el10.x86_64.rpm pigsty 17.12 21.7MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgedge-17-17.12-3PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pgedge-17 pgedge-17-17.12-3PGSTY.el10.aarch64.rpm pigsty 17.12 21.4MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgedge-17-17.12-3PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 pgedge-17 pgedge-17_17.12-2PGSTY~bookworm_amd64.deb pigsty 17.12 21.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgedge-17/pgedge-17_17.12-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 pgedge-17 pgedge-17_17.12-2PGSTY~bookworm_arm64.deb pigsty 17.12 21.0MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgedge-17/pgedge-17_17.12-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 pgedge-17 pgedge-17_17.12-2PGSTY~trixie_amd64.deb pigsty 17.12 19.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgedge-17/pgedge-17_17.12-2PGSTY~trixie_amd64.deb
@ d13.aarch64 17 pgedge-17 pgedge-17_17.12-2PGSTY~trixie_arm64.deb pigsty 17.12 19.0MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgedge-17/pgedge-17_17.12-2PGSTY~trixie_arm64.deb
@ u22.x86_64 17 pgedge-17 pgedge-17_17.12-2PGSTY~jammy_amd64.deb pigsty 17.12 23.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgedge-17/pgedge-17_17.12-2PGSTY~jammy_amd64.deb
@ u22.aarch64 17 pgedge-17 pgedge-17_17.12-2PGSTY~jammy_arm64.deb pigsty 17.12 23.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgedge-17/pgedge-17_17.12-2PGSTY~jammy_arm64.deb
@ u24.x86_64 17 pgedge-17 pgedge-17_17.12-2PGSTY~noble_amd64.deb pigsty 17.12 21.6MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgedge-17/pgedge-17_17.12-2PGSTY~noble_amd64.deb
@ u24.aarch64 17 pgedge-17 pgedge-17_17.12-2PGSTY~noble_arm64.deb pigsty 17.12 21.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgedge-17/pgedge-17_17.12-2PGSTY~noble_arm64.deb
@ u26.x86_64 17 pgedge-17 pgedge-17_17.12-2PGSTY~resolute_amd64.deb pigsty 17.12 21.2MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgedge-17/pgedge-17_17.12-2PGSTY~resolute_amd64.deb
@ u26.aarch64 17 pgedge-17 pgedge-17_17.12-2PGSTY~resolute_arm64.deb pigsty 17.12 20.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgedge-17/pgedge-17_17.12-2PGSTY~resolute_arm64.deb
@ el8.x86_64 16 pgedge-16 pgedge-16-16.15-3PGSTY.el8.x86_64.rpm pigsty 16.15 11.5MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgedge-16-16.15-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 pgedge-16 pgedge-16-16.15-3PGSTY.el8.aarch64.rpm pigsty 16.15 11.1MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgedge-16-16.15-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 pgedge-16 pgedge-16-16.16-2PGSTY.el9.x86_64.rpm pigsty 16.16 20.9MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgedge-16-16.16-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 pgedge-16 pgedge-16-16.16-2PGSTY.el9.aarch64.rpm pigsty 16.16 20.5MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgedge-16-16.16-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 pgedge-16 pgedge-16-16.16-2PGSTY.el10.x86_64.rpm pigsty 16.16 20.9MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgedge-16-16.16-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pgedge-16 pgedge-16-16.16-2PGSTY.el10.aarch64.rpm pigsty 16.16 20.6MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgedge-16-16.16-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 pgedge-16 pgedge-16_16.16-2PGSTY~bookworm_amd64.deb pigsty 16.16 20.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgedge-16/pgedge-16_16.16-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 pgedge-16 pgedge-16_16.16-2PGSTY~bookworm_arm64.deb pigsty 16.16 20.1MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgedge-16/pgedge-16_16.16-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 pgedge-16 pgedge-16_16.16-2PGSTY~trixie_amd64.deb pigsty 16.16 18.8MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgedge-16/pgedge-16_16.16-2PGSTY~trixie_amd64.deb
@ d13.aarch64 16 pgedge-16 pgedge-16_16.16-2PGSTY~trixie_arm64.deb pigsty 16.16 18.3MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgedge-16/pgedge-16_16.16-2PGSTY~trixie_arm64.deb
@ u22.x86_64 16 pgedge-16 pgedge-16_16.16-2PGSTY~jammy_amd64.deb pigsty 16.16 22.5MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgedge-16/pgedge-16_16.16-2PGSTY~jammy_amd64.deb
@ u22.aarch64 16 pgedge-16 pgedge-16_16.16-2PGSTY~jammy_arm64.deb pigsty 16.16 22.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgedge-16/pgedge-16_16.16-2PGSTY~jammy_arm64.deb
@ u24.x86_64 16 pgedge-16 pgedge-16_16.16-2PGSTY~noble_amd64.deb pigsty 16.16 20.7MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgedge-16/pgedge-16_16.16-2PGSTY~noble_amd64.deb
@ u24.aarch64 16 pgedge-16 pgedge-16_16.16-2PGSTY~noble_arm64.deb pigsty 16.16 20.5MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgedge-16/pgedge-16_16.16-2PGSTY~noble_arm64.deb
@ u26.x86_64 16 pgedge-16 pgedge-16_16.16-2PGSTY~resolute_amd64.deb pigsty 16.16 20.3MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgedge-16/pgedge-16_16.16-2PGSTY~resolute_amd64.deb
@ u26.aarch64 16 pgedge-16 pgedge-16_16.16-2PGSTY~resolute_arm64.deb pigsty 16.16 20.0MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgedge-16/pgedge-16_16.16-2PGSTY~resolute_arm64.deb
@ el8.x86_64 15 pgedge-15 pgedge-15-15.19-3PGSTY.el8.x86_64.rpm pigsty 15.19 10.3MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pgedge-15-15.19-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 pgedge-15 pgedge-15-15.19-3PGSTY.el8.aarch64.rpm pigsty 15.19 9.9MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgedge-15-15.19-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pgedge-15 pgedge-15-15.20-2PGSTY.el9.x86_64.rpm pigsty 15.20 19.6MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pgedge-15-15.20-2PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 pgedge-15 pgedge-15-15.20-2PGSTY.el9.aarch64.rpm pigsty 15.20 19.3MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pgedge-15-15.20-2PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pgedge-15 pgedge-15-15.20-2PGSTY.el10.x86_64.rpm pigsty 15.20 19.7MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pgedge-15-15.20-2PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pgedge-15 pgedge-15-15.20-2PGSTY.el10.aarch64.rpm pigsty 15.20 19.4MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pgedge-15-15.20-2PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 pgedge-15 pgedge-15_15.20-2PGSTY~bookworm_amd64.deb pigsty 15.20 19.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgedge-15/pgedge-15_15.20-2PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 pgedge-15 pgedge-15_15.20-2PGSTY~bookworm_arm64.deb pigsty 15.20 18.9MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pgedge-15/pgedge-15_15.20-2PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 pgedge-15 pgedge-15_15.20-2PGSTY~trixie_amd64.deb pigsty 15.20 17.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgedge-15/pgedge-15_15.20-2PGSTY~trixie_amd64.deb
@ d13.aarch64 15 pgedge-15 pgedge-15_15.20-2PGSTY~trixie_arm64.deb pigsty 15.20 17.1MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pgedge-15/pgedge-15_15.20-2PGSTY~trixie_arm64.deb
@ u22.x86_64 15 pgedge-15 pgedge-15_15.20-2PGSTY~jammy_amd64.deb pigsty 15.20 21.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgedge-15/pgedge-15_15.20-2PGSTY~jammy_amd64.deb
@ u22.aarch64 15 pgedge-15 pgedge-15_15.20-2PGSTY~jammy_arm64.deb pigsty 15.20 20.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pgedge-15/pgedge-15_15.20-2PGSTY~jammy_arm64.deb
@ u24.x86_64 15 pgedge-15 pgedge-15_15.20-2PGSTY~noble_amd64.deb pigsty 15.20 19.5MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgedge-15/pgedge-15_15.20-2PGSTY~noble_amd64.deb
@ u24.aarch64 15 pgedge-15 pgedge-15_15.20-2PGSTY~noble_arm64.deb pigsty 15.20 19.3MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pgedge-15/pgedge-15_15.20-2PGSTY~noble_arm64.deb
@ u26.x86_64 15 pgedge-15 pgedge-15_15.20-2PGSTY~resolute_amd64.deb pigsty 15.20 19.1MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgedge-15/pgedge-15_15.20-2PGSTY~resolute_amd64.deb
@ u26.aarch64 15 pgedge-15 pgedge-15_15.20-2PGSTY~resolute_arm64.deb pigsty 15.20 18.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pgedge-15/pgedge-15_15.20-2PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `snowflake` 扩展的 RPM / DEB 包：

```bash
pig build pkg snowflake         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `snowflake` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install snowflake
```

```bash {tab="pig" value="pig"}
pig ext install -y snowflake -v 19  # PG 19
pig ext install -y snowflake -v 18  # PG 18
pig ext install -y snowflake -v 17  # PG 17
pig ext install -y snowflake -v 16  # PG 16
pig ext install -y snowflake -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgedge-19       # PG 19
dnf install -y pgedge-18       # PG 18
dnf install -y pgedge-17       # PG 17
dnf install -y pgedge-16       # PG 16
dnf install -y pgedge-15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y pgedge-19   # PG 19
apt install -y pgedge-18   # PG 18
apt install -y pgedge-17   # PG 17
apt install -y pgedge-16   # PG 16
apt install -y pgedge-15   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "snowflake";
```

## 用法

来源：

- [snowflake v2.6.0 README](https://github.com/pgEdge/snowflake/blob/v2.6.0/README.md)
- [创建 Snowflake 序列](https://github.com/pgEdge/snowflake/blob/v2.6.0/docs/creating.md)
- [转换 PostgreSQL 序列](https://github.com/pgEdge/snowflake/blob/v2.6.0/docs/converting.md)
- [函数参考](https://github.com/pgEdge/snowflake/blob/v2.6.0/docs/snowflake_functions.md)
- [v2.6.0 更新日志](https://github.com/pgEdge/snowflake/blob/v2.6.0/docs/changelog.md)
- [v2.6.0 C 实现](https://github.com/pgEdge/snowflake/blob/v2.6.0/snowflake.c)
- [对应标签的 SQL API 定义](https://github.com/pgEdge/snowflake/blob/v2.6.0/snowflake--2.3.sql)
- [v2.6.0 控制文件](https://github.com/pgEdge/snowflake/blob/v2.6.0/snowflake.control)

`snowflake` 生成分布式 `bigint` 标识符，从时间戳、节点标识符和毫秒计数器中产生。现有的 PostgreSQL 序列可以被转换，使得表的默认值继续使用 `nextval(...)` 同时生产 Snowflake ID。

```sql
CREATE EXTENSION snowflake;
```

### 配置

在 `postgresql.conf` 中为每个可写的节点分配一个唯一的标识符，然后重新加载 PostgreSQL：

```ini
snowflake.node = 1
```

在同一时间可以写入的服务器上重复使用节点标识符可能会生成重复的 ID。

### 转换一个序列

创建一个普通的 PostgreSQL 序列，然后转换其定义。引用列中的现有值不会被重写。

```sql
CREATE TABLE orders (
  id bigint GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  payload jsonb NOT NULL
);

SELECT snowflake.convert_sequence_to_snowflake(
  pg_get_serial_sequence('orders', 'id')::regclass
);

INSERT INTO orders (payload) VALUES ('{"status":"new"}');
SELECT id, snowflake.format(id) FROM orders;
```

### 函数

| 函数 | 描述 |
|---|---|
| `snowflake.nextval([sequence regclass])` | 生成下一个 Snowflake ID（如果没有指定序列，则使用内部序列） |
| `snowflake.currval([sequence regclass])` | 返回序列的当前值 |
| `snowflake.get_epoch(snowflake int8)` | 返回自 1970-01-01 起的 Unix 纪元秒数，精度为毫秒 |
| `snowflake.get_count(snowflake int8)` | 提取计数值部分（每毫秒重置） |
| `snowflake.get_node(snowflake int8)` | 提取节点标识符 |
| `snowflake.format(snowflake int8)` | 返回 JSONB 字段 `id`（节点标识符）、`ts` 和 `count` |

### 示例

```sql
-- Generate a snowflake ID
SELECT snowflake.nextval();

-- Use an already converted named sequence
SELECT snowflake.nextval('orders_id_seq'::regclass);

-- Decode a fixed example: node 1, count 0
SET TIME ZONE 'UTC';
SELECT snowflake.get_epoch(136169504773246976);
-- 1704996539.845

SELECT to_timestamp(snowflake.get_epoch(136169504773246976));
-- 2024-01-11 18:08:59.845+00

SELECT snowflake.get_node(136169504773246976);
-- 1

SELECT snowflake.get_count(136169504773246976);
-- 0

SELECT snowflake.format(136169504773246976);
-- {"id": 1, "ts": "2024-01-11 18:08:59.845+00", "count": 0}

-- Use as default column
CREATE TABLE direct_ids (
  id int8 DEFAULT snowflake.nextval() PRIMARY KEY,
  data text
);
```

### 审查与升级

使用 `psql \d+` 或 PostgreSQL 系统目录审查转换后的表默认值。它们应该调用 `snowflake.nextval(...)` 而不是原来的 `nextval(...)`

```sql
SELECT table_schema, table_name, column_name, column_default
FROM information_schema.columns
WHERE column_default LIKE 'snowflake.nextval(%';
```

版本 `2.5.0` 修复了导出/恢复被转换序列的 `MAXVALUE` 设置为正常 `bigint` 最大值的问题。它还修复了受影响序列的转换 SQL 并增加了对 PostgreSQL 18 的支持。

### 注意事项

- 转换会改变序列定义，而不是已经存储在表行中的 ID。
- Snowflake 生成器每毫秒最多可以发出 4096 个计数值。不要将序列增量配置为超过 4096。
- 保持节点标识符在整个并发写入的生命周期内稳定且唯一；将其作为集群规划和故障转移流程的一部分进行记录。
- 在逻辑复制或涉及转换后序列定义的滚动更改之前，在每个节点上安装相同的扩展版本。

2.6.0 新增 PostgreSQL 19 支持；当前 Pigsty pgEdge 组合包覆盖 PostgreSQL 15–18。`snowflake.node` 必须位于 1–1023，默认值有意设为无效。控制文件固定使用 `snowflake` 模式，无需共享预加载。从更早版本升级已经转换过的序列时，仍须关注 2.5.0 的导出与恢复修复。

应由管理员安装 C 扩展并转换 identity 定义。生成 ID 需要目标序列的 USAGE 或 UPDATE 权限；只有同一会话中该序列已经生成过 ID 后，当前值才有定义。
