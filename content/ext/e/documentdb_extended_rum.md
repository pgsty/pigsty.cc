---
title: "documentdb_extended_rum"
linkTitle: "documentdb_extended_rum"
description: "DocumentDB扩展RUM索引访问方法"
weight: 9030
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/documentdb/documentdb">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">documentdb/documentdb</div>
    <div class="ext-card__desc">https://github.com/documentdb/documentdb</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/documentdb-1.2-0.tar.gz intelrdfpmath-applied-2.0u3-1.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">documentdb-1.2-0.tar.gz intelrdfpmath-applied-2.0u3-1.tar.gz</div>
    <div class="ext-card__desc">documentdb-1.2-0.tar.gz intelrdfpmath-applied-2.0u3-1.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`documentdb`**](/ext/e/documentdb) | `1.2` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9000  | [**`documentdb`**](/ext/e/documentdb) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `documentdb_api` |
| 9010  | [**`documentdb_core`**](/ext/e/documentdb_core) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `documentdb_core` |
| 9030  | [**`documentdb_extended_rum`**](/ext/e/documentdb_extended_rum) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | `documentdb_extended_rum_catalog` |
{.ext-table .wide .expand}

| **相关扩展** | [`documentdb`](/ext/e/documentdb) [`rum`](/ext/e/rum) [`pg_projection`](/ext/e/pg_projection) [`jsquery`](/ext/e/jsquery) [`pgbson`](/ext/e/pgbson) [`mongo_fdw`](/ext/e/mongo_fdw) [`pg_jsonschema`](/ext/e/pg_jsonschema) [`jsonschema`](/ext/e/jsonschema) [`pgjq`](/ext/e/pgjq) [`hll`](/ext/e/hll) [`roaringbitmap`](/ext/e/roaringbitmap) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> SQL 1.2-0. RPM requires external RUM on PG15–17.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `documentdb` | `documentdb` |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `documentdb_$v` | `postgresql$v-contrib`, `pg_cron_$v`, `pgvector_$v`, `rum_$v`, `postgis37_$v` |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-documentdb` | `postgresql-$v-cron`, `postgresql-$v-pgvector`, `postgresql-$v-rum`, `postgresql-$v-postgis-3` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 |
| el9.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 |
| el9.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 |
| el10.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 |
| el10.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 |
| d12.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 0.117 1 |
| d12.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 0.117 1 |
| d13.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 |
| d13.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 |
| u22.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 0.117 1 |
| u22.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 0.117 1 |
| u24.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 0.117 1 |
| u24.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 1.2 1 | AVAIL PIGSTY 0.117 1 |
| u26.x86_64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 |
| u26.aarch64 | AVAIL PIGSTY 1.2 1 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 | AVAIL PGDG 1.2 4 |
@ el9.x86_64 19 documentdb_19 documentdb_19-1.2-1PGSTY.el9.x86_64.rpm pigsty 1.2 6.0MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/documentdb_19-1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 documentdb_19 documentdb_19-1.2-1PGSTY.el9.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/documentdb_19-1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 documentdb_19 documentdb_19-1.2-1PGSTY.el10.x86_64.rpm pigsty 1.2 6.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/documentdb_19-1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 documentdb_19 documentdb_19-1.2-1PGSTY.el10.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/documentdb_19-1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~bookworm_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~bookworm_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~trixie_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~trixie_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~jammy_amd64.deb pigsty 1.2 6.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~jammy_arm64.deb pigsty 1.2 5.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~noble_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~noble_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~resolute_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-documentdb postgresql-19-documentdb_1.2-1PGSTY~resolute_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-19-documentdb_1.2-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 documentdb_18 documentdb_18-1.2-1PGSTY.el8.x86_64.rpm pigsty 1.2 6.2MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/documentdb_18-1.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 documentdb_18 documentdb_18-1.2-1PGSTY.el8.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/documentdb_18-1.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 documentdb_18 documentdb_18-1.2-1PGSTY.el9.x86_64.rpm pigsty 1.2 6.0MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/documentdb_18-1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 documentdb_18 documentdb_18-1.2-1PGSTY.el9.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/documentdb_18-1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 documentdb_18 documentdb_18-1.2-1PGSTY.el10.x86_64.rpm pigsty 1.2 6.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/documentdb_18-1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 documentdb_18 documentdb_18-1.2-1PGSTY.el10.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/documentdb_18-1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~bookworm_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~bookworm_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-0-1.pgdg13+1_amd64.deb pgdg 1.2 5.7MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.2-0-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~trixie_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~trixie_amd64.deb
@ d13.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-1-1.pgdg13+2_amd64.deb pgdg 1.0 5.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-1-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-0-1.pgdg13+1_amd64.deb pgdg 1.0 5.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-0-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-0-1.pgdg13+1_arm64.deb pgdg 1.2 5.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.2-0-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~trixie_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~trixie_arm64.deb
@ d13.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-1-1.pgdg13+2_arm64.deb pgdg 1.0 5.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-1-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-0-1.pgdg13+1_arm64.deb pgdg 1.0 5.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-0-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~jammy_amd64.deb pigsty 1.2 6.1MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~jammy_arm64.deb pigsty 1.2 5.9MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~noble_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~noble_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb pgdg 1.2 5.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~resolute_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~resolute_amd64.deb
@ u26.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb pgdg 1.0 5.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb pgdg 1.0 5.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb pgdg 1.2 5.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.2-1PGSTY~resolute_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-18-documentdb_1.2-1PGSTY~resolute_arm64.deb
@ u26.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb pgdg 1.0 5.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-documentdb postgresql-18-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb pgdg 1.0 5.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-18-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 documentdb_17 documentdb_17-1.2-1PGSTY.el8.x86_64.rpm pigsty 1.2 6.2MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/documentdb_17-1.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 documentdb_17 documentdb_17-1.2-1PGSTY.el8.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/documentdb_17-1.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 documentdb_17 documentdb_17-1.2-1PGSTY.el9.x86_64.rpm pigsty 1.2 6.0MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/documentdb_17-1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 documentdb_17 documentdb_17-1.2-1PGSTY.el9.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/documentdb_17-1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 documentdb_17 documentdb_17-1.2-1PGSTY.el10.x86_64.rpm pigsty 1.2 6.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/documentdb_17-1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 documentdb_17 documentdb_17-1.2-1PGSTY.el10.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/documentdb_17-1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~bookworm_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~bookworm_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-0-1.pgdg13+1_amd64.deb pgdg 1.2 5.7MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.2-0-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~trixie_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~trixie_amd64.deb
@ d13.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-1-1.pgdg13+2_amd64.deb pgdg 1.0 5.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-1-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-0-1.pgdg13+1_amd64.deb pgdg 1.0 5.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-0-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-0-1.pgdg13+1_arm64.deb pgdg 1.2 5.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.2-0-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~trixie_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~trixie_arm64.deb
@ d13.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-1-1.pgdg13+2_arm64.deb pgdg 1.0 5.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-1-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-0-1.pgdg13+1_arm64.deb pgdg 1.0 5.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-0-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~jammy_amd64.deb pigsty 1.2 6.5MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~jammy_arm64.deb pigsty 1.2 6.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~noble_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~noble_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb pgdg 1.2 5.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~resolute_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~resolute_amd64.deb
@ u26.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb pgdg 1.0 5.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb pgdg 1.0 5.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb pgdg 1.2 5.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.2-1PGSTY~resolute_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-17-documentdb_1.2-1PGSTY~resolute_arm64.deb
@ u26.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb pgdg 1.0 5.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-documentdb postgresql-17-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb pgdg 1.0 5.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-17-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 documentdb_16 documentdb_16-1.2-1PGSTY.el8.x86_64.rpm pigsty 1.2 6.2MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/documentdb_16-1.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 documentdb_16 documentdb_16-1.2-1PGSTY.el8.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/documentdb_16-1.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 documentdb_16 documentdb_16-1.2-1PGSTY.el9.x86_64.rpm pigsty 1.2 6.0MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/documentdb_16-1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 documentdb_16 documentdb_16-1.2-1PGSTY.el9.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/documentdb_16-1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 documentdb_16 documentdb_16-1.2-1PGSTY.el10.x86_64.rpm pigsty 1.2 6.1MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/documentdb_16-1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 documentdb_16 documentdb_16-1.2-1PGSTY.el10.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/documentdb_16-1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~bookworm_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~bookworm_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-0-1.pgdg13+1_amd64.deb pgdg 1.2 5.7MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.2-0-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~trixie_amd64.deb pigsty 1.2 5.7MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~trixie_amd64.deb
@ d13.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-1-1.pgdg13+2_amd64.deb pgdg 1.0 5.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-1-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-0-1.pgdg13+1_amd64.deb pgdg 1.0 5.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-0-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-0-1.pgdg13+1_arm64.deb pgdg 1.2 5.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.2-0-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~trixie_arm64.deb pigsty 1.2 5.5MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~trixie_arm64.deb
@ d13.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-1-1.pgdg13+2_arm64.deb pgdg 1.0 5.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-1-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-0-1.pgdg13+1_arm64.deb pgdg 1.0 5.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-0-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~jammy_amd64.deb pigsty 1.2 6.5MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~jammy_arm64.deb pigsty 1.2 6.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~noble_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~noble_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb pgdg 1.2 5.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~resolute_amd64.deb pigsty 1.2 5.9MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~resolute_amd64.deb
@ u26.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb pgdg 1.0 5.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb pgdg 1.0 5.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb pgdg 1.2 5.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.2-1PGSTY~resolute_arm64.deb pigsty 1.2 5.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-16-documentdb_1.2-1PGSTY~resolute_arm64.deb
@ u26.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb pgdg 1.0 5.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-documentdb postgresql-16-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb pgdg 1.0 5.2MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-16-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 documentdb_15 documentdb_15-1.2-1PGSTY.el8.x86_64.rpm pigsty 1.2 6.2MiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/documentdb_15-1.2-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 documentdb_15 documentdb_15-1.2-1PGSTY.el8.aarch64.rpm pigsty 1.2 6.0MiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/documentdb_15-1.2-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 documentdb_15 documentdb_15-1.2-1PGSTY.el9.x86_64.rpm pigsty 1.2 6.1MiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/documentdb_15-1.2-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 documentdb_15 documentdb_15-1.2-1PGSTY.el9.aarch64.rpm pigsty 1.2 5.9MiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/documentdb_15-1.2-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 documentdb_15 documentdb_15-1.2-1PGSTY.el10.x86_64.rpm pigsty 1.2 6.2MiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/documentdb_15-1.2-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 documentdb_15 documentdb_15-1.2-1PGSTY.el10.aarch64.rpm pigsty 1.2 6.0MiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/documentdb_15-1.2-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~bookworm_amd64.deb pigsty 0.117 5.6MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~bookworm_arm64.deb pigsty 0.117 5.3MiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_1.2-0-1.pgdg13+1_amd64.deb pgdg 1.2 5.7MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.2-0-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-1-1.pgdg13+2_amd64.deb pgdg 1.0 5.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-1-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-0-1.pgdg13+1_amd64.deb pgdg 1.0 5.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-0-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~trixie_amd64.deb pigsty 0.117 5.6MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_1.2-0-1.pgdg13+1_arm64.deb pgdg 1.2 5.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.2-0-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-1-1.pgdg13+2_arm64.deb pgdg 1.0 5.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-1-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-0-1.pgdg13+1_arm64.deb pgdg 1.0 5.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-0-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~trixie_arm64.deb pigsty 0.117 5.4MiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~jammy_amd64.deb pigsty 0.117 6.4MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~jammy_arm64.deb pigsty 0.117 6.2MiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~noble_amd64.deb pigsty 0.117 5.8MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~noble_arm64.deb pigsty 0.117 5.7MiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb pgdg 1.2 5.6MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.2-0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb pgdg 1.0 5.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-1-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb pgdg 1.0 5.5MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~resolute_amd64.deb pigsty 0.117 5.8MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb pgdg 1.2 5.4MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.2-0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb pgdg 1.0 5.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-1-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb pgdg 1.0 5.3MiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/d/documentdb/postgresql-15-documentdb_1.0-0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-documentdb postgresql-15-documentdb_0.117-1PGSTY~resolute_arm64.deb pigsty 0.117 5.7MiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/d/documentdb/postgresql-15-documentdb_0.117-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `documentdb` 扩展的 RPM / DEB 包：

```bash
pig build pkg documentdb         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `documentdb` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install documentdb
```

```bash {tab="pig" value="pig"}
pig ext install -y documentdb -v 19  # PG 19
pig ext install -y documentdb -v 18  # PG 18
pig ext install -y documentdb -v 17  # PG 17
pig ext install -y documentdb -v 16  # PG 16
pig ext install -y documentdb -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y documentdb_19       # PG 19
dnf install -y documentdb_18       # PG 18
dnf install -y documentdb_17       # PG 17
dnf install -y documentdb_16       # PG 16
dnf install -y documentdb_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-documentdb   # PG 19
apt install -y postgresql-18-documentdb   # PG 18
apt install -y postgresql-17-documentdb   # PG 17
apt install -y postgresql-16-documentdb   # PG 16
apt install -y postgresql-15-documentdb   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_cron, pg_documentdb_core, pg_documentdb, pg_documentdb_extended_rum'
```


**创建扩展**：

```sql
CREATE EXTENSION "documentdb_extended_rum" CASCADE;  -- 依赖: documentdb
```

## 用法

来源：

- [DocumentDB Extended RUM README](https://github.com/documentdb/documentdb/blob/v1.0-0/pg_documentdb_extended_rum/README.md)
- [`documentdb_extended_rum` 控制文件](https://github.com/documentdb/documentdb/blob/v1.0-0/pg_documentdb_extended_rum/documentdb_extended_rum.control)
- [访问方法SQL定义](https://github.com/documentdb/documentdb/blob/v1.0-0/pg_documentdb_extended_rum/sql/documentdb_extended_rum--0.106-0.sql)
- [DocumentDB v1.0-0变更日志](https://github.com/documentdb/documentdb/blob/v1.0-0/CHANGELOG.md)
- [DocumentDB 1.2 release](https://github.com/documentdb/documentdb/releases/tag/v1.2-0)
- [1.2 control](https://github.com/documentdb/documentdb/blob/v1.2-0/pg_documentdb_extended_rum/documentdb_extended_rum.control)
- [1.1 to 1.2 SQL](https://github.com/documentdb/documentdb/blob/v1.2-0/pg_documentdb_extended_rum/sql/documentdb_extended_rum--1.1-0--1.2-0.sql)
- [Official upgrade procedure](https://github.com/documentdb/documentdb/blob/v1.2-0/packaging/README.md)

`documentdb_extended_rum` 是DocumentDB的扩展RUM索引访问方法。它是由DocumentDB索引层选择的实现组件，而不是通用的应用程序索引或替代安装 `documentdb`。

### 配置与安装

该库只能从 `shared_preload_libraries` 初始化。在基础DocumentDB库之后预加载它并重启PostgreSQL：

```ini
shared_preload_libraries = 'pg_cron, pg_documentdb_core, pg_documentdb, pg_documentdb_extended_rum'
documentdb.rum_library_load_option = 'require_documentdb_extended_rum'
```

然后使用相同的版本安装扩展，就像安装基础堆栈一样：

```sql
CREATE EXTENSION documentdb CASCADE;
CREATE EXTENSION documentdb_extended_rum;
```

DocumentDB部署工具通常会管理此配置。现有数据库应遵循特定于版本的升级程序而不是随意切换索引处理器。

### 重要对象

- `documentdb_extended_rum` 是该扩展注册的索引访问方法。
- `documentdb_extended_rum_catalog` 包含用于DocumentDB的BSON操作符家族和类。
- `documentdb.rum_library_load_option = 'require_documentdb_extended_rum'` 指示DocumentDB索引层使用适配器。
- 实现是一个RUM分支，其磁盘布局和内容设计保持与上游RUM向后兼容的同时，改变查询和易变路径以适应文档工作负载。

### 运行边界

安装和升级此组件时，请确保与 `documentdb` 和 `documentdb_core` 二进制文件版本匹配。除非遵循上游开发指导，否则不要直接使用其内部操作符类构建索引；通过DocumentDB API创建和管理索引以保持元数据的一致性。

在 1.0-0 中，`documentdb.rum_library_load_option` 继续默认使用 `require_documentdb_extended_rum`。本版本修复了清理时并发根页分裂的处理，恢复清理延迟与中断检查，并默认启用定向倒排树剪枝与空条目叶页回收。应应用匹配的升级 SQL，并通过受支持的 DocumentDB 操作验证现有索引。

### DocumentDB 1.2 变化

1.2 源码为此组件提供 SQL 版本 `1.2-0`。备份后，应与匹配的 DocumentDB API/core 一起升级；不能安全地将升级后的数据降回 1.0。此版本修复了大型索引项导致最右叶页分裂时溢出的问题。真空清理期间回收孤立的空 posting-tree 叶页，另由 `documentdb_rum.enable_vacuum_cleanup_posting_tree_pruning` 控制，默认关闭；不能因为升级了扩展就认为这项可选清理已经启用。
