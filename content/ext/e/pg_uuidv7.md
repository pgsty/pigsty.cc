---
title: "pg_uuidv7"
linkTitle: "pg_uuidv7"
description: "UUIDv7 支持"
weight: 4520
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/fboulnois/pg_uuidv7">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">fboulnois/pg_uuidv7</div>
    <div class="ext-card__desc">https://github.com/fboulnois/pg_uuidv7</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_uuidv7-1.8.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_uuidv7-1.8.0.tar.gz</div>
    <div class="ext-card__desc">pg_uuidv7-1.8.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_uuidv7`**](/ext/e/pg_uuidv7) | `1.8.0` | <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | <a class="ext-badge ext-badge--license mpl20" href="/ext/license#mpl20">MPL-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4520  | [**`pg_uuidv7`**](/ext/e/pg_uuidv7) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`sequential_uuids`](/ext/e/sequential_uuids) [`snowflake`](/ext/e/snowflake) [`pg_idkit`](/ext/e/pg_idkit) [`pgx_ulid`](/ext/e/pgx_ulid) [`pg_uuid_v8`](/ext/e/pg_uuid_v8) [`uuid-ossp`](/ext/e/uuid-ossp) [`typeid`](/ext/e/typeid) [`permuteseq`](/ext/e/permuteseq) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.8.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_uuidv7` | - |
| [**RPM**](/ext/rpm#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.8.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_uuidv7_$v` | - |
| [**DEB**](/ext/deb#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.8.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-uuidv7` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.8.0 4 | AVAIL PGDG 1.8.0 5 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 12 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.8.0 4 | AVAIL PGDG 1.8.0 5 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 11 |
| el9.x86_64 | AVAIL PGDG 1.8.0 6 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 10 | AVAIL PGDG 1.8.0 14 | AVAIL PGDG 1.8.0 16 |
| el9.aarch64 | AVAIL PGDG 1.8.0 6 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 10 | AVAIL PGDG 1.8.0 14 | AVAIL PGDG 1.8.0 16 |
| el10.x86_64 | AVAIL PGDG 1.8.0 6 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 9 |
| el10.aarch64 | AVAIL PGDG 1.8.0 6 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 9 | AVAIL PGDG 1.8.0 9 |
| d12.x86_64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| d12.aarch64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| d13.x86_64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| d13.aarch64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| u22.x86_64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| u22.aarch64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| u24.x86_64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| u24.aarch64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| u26.x86_64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
| u26.aarch64 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 | AVAIL PGDG 1.8.0 3 |
@ el9.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_uuidv7_19-1.8.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_uuidv7_19-1.8.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_uuidv7_19-1.8.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel9.9.x86_64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_uuidv7_19-1.7.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_uuidv7_19-1.7.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_uuidv7_19-1.7.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_uuidv7_19-1.8.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_uuidv7_19-1.8.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_uuidv7_19-1.8.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel9.9.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_uuidv7_19-1.7.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_uuidv7_19-1.7.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_uuidv7_19-1.7.0-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_uuidv7_19-1.8.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_uuidv7_19-1.8.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_uuidv7_19-1.8.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel10.3.x86_64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_uuidv7_19-1.7.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_uuidv7_19-1.7.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_uuidv7_19-1.7.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_uuidv7_19-1.8.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_uuidv7_19-1.8.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.8.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_uuidv7_19-1.8.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel10.3.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_uuidv7_19-1.7.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_uuidv7_19-1.7.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_uuidv7_19 pg_uuidv7_19-1.7.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_uuidv7_19-1.7.0-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb pgdg 1.8.0 13.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb pgdg 1.7.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb pgdg 1.7.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb pgdg 1.8.0 13.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb pgdg 1.7.0 13.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb pgdg 1.7.0 13.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb pgdg 1.8.0 13.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb pgdg 1.7.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb pgdg 1.7.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb pgdg 1.8.0 13.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb pgdg 1.7.0 13.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb pgdg 1.7.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb pgdg 1.8.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb pgdg 1.7.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb pgdg 1.7.0 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb pgdg 1.8.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb pgdg 1.7.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb pgdg 1.7.0 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb pgdg 1.8.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb pgdg 1.7.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb pgdg 1.7.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb pgdg 1.7.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb pgdg 1.7.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb pgdg 1.8.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb pgdg 1.7.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb pgdg 1.7.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb pgdg 1.7.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-uuidv7 postgresql-19-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb pgdg 1.7.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-19-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.8.0 22.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.7.0 22.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel8.x86_64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_uuidv7_18-1.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.6.0-2PGDG.rhel8.x86_64.rpm pgdg 1.6.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_uuidv7_18-1.6.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.8.0 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.7.0 22.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel8.aarch64.rpm pgdg 1.7.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_uuidv7_18-1.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.6.0-2PGDG.rhel8.aarch64.rpm pgdg 1.6.0 21.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_uuidv7_18-1.6.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel9.9.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel9.x86_64.rpm pgdg 1.7.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.6.0-2PGDG.rhel9.x86_64.rpm pgdg 1.6.0 21.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_uuidv7_18-1.6.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel9.9.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel9.aarch64.rpm pgdg 1.7.0 21.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.6.0-2PGDG.rhel9.aarch64.rpm pgdg 1.6.0 21.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_uuidv7_18-1.6.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.8.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel10.3.x86_64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.7.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel10.x86_64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.7.0-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 18 pg_uuidv7_18 pg_uuidv7_18-1.6.0-2PGDG.rhel10.x86_64.rpm pgdg 1.6.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_uuidv7_18-1.6.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.8.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.8.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel10.3.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.7.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-4PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.7.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_uuidv7_18 pg_uuidv7_18-1.6.0-2PGDG.rhel10.aarch64.rpm pgdg 1.6.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_uuidv7_18-1.6.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb pgdg 1.8.0 13.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb pgdg 1.7.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb pgdg 1.7.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb pgdg 1.8.0 13.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb pgdg 1.7.0 13.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb pgdg 1.7.0 13.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb pgdg 1.8.0 13.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb pgdg 1.7.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb pgdg 1.7.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb pgdg 1.8.0 13.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb pgdg 1.7.0 13.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb pgdg 1.7.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb pgdg 1.8.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb pgdg 1.7.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb pgdg 1.7.0 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb pgdg 1.8.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb pgdg 1.7.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb pgdg 1.7.0 12.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb pgdg 1.8.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb pgdg 1.7.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb pgdg 1.7.0 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb pgdg 1.7.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb pgdg 1.7.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb pgdg 1.8.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb pgdg 1.7.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb pgdg 1.7.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb pgdg 1.7.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-uuidv7 postgresql-18-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb pgdg 1.7.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-18-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.8.0 22.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.7.0 22.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel8.x86_64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_uuidv7_17-1.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.6.0-1PGDG.rhel8.x86_64.rpm pgdg 1.6.0 21.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_uuidv7_17-1.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.5.0-3PGDG.rhel8.x86_64.rpm pgdg 1.5.0 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_uuidv7_17-1.5.0-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.8.0 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.7.0 22.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel8.aarch64.rpm pgdg 1.7.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_uuidv7_17-1.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.6.0-1PGDG.rhel8.aarch64.rpm pgdg 1.6.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_uuidv7_17-1.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.5.0-3PGDG.rhel8.aarch64.rpm pgdg 1.5.0 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_uuidv7_17-1.5.0-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel9.9.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel9.x86_64.rpm pgdg 1.7.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.6.0-1PGDG.rhel9.x86_64.rpm pgdg 1.6.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.5.0-3PGDG.rhel9.x86_64.rpm pgdg 1.5.0 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_uuidv7_17-1.5.0-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel9.9.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel9.aarch64.rpm pgdg 1.7.0 21.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.6.0-1PGDG.rhel9.aarch64.rpm pgdg 1.6.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.6.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.5.0-3PGDG.rhel9.aarch64.rpm pgdg 1.5.0 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_uuidv7_17-1.5.0-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.8.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel10.3.x86_64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.7.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel10.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.7.0-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pg_uuidv7_17 pg_uuidv7_17-1.6.0-2PGDG.rhel10.x86_64.rpm pgdg 1.6.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_uuidv7_17-1.6.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.8.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.8.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel10.3.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.7.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-4PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.7.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_uuidv7_17 pg_uuidv7_17-1.6.0-2PGDG.rhel10.aarch64.rpm pgdg 1.6.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_uuidv7_17-1.6.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb pgdg 1.8.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb pgdg 1.7.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb pgdg 1.7.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb pgdg 1.8.0 13.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb pgdg 1.7.0 13.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb pgdg 1.7.0 13.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb pgdg 1.8.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb pgdg 1.7.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb pgdg 1.7.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb pgdg 1.8.0 13.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb pgdg 1.7.0 13.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb pgdg 1.7.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb pgdg 1.8.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb pgdg 1.7.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb pgdg 1.7.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb pgdg 1.8.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb pgdg 1.7.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb pgdg 1.7.0 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb pgdg 1.8.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb pgdg 1.7.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb pgdg 1.7.0 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb pgdg 1.7.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb pgdg 1.7.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb pgdg 1.8.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb pgdg 1.7.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb pgdg 1.7.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb pgdg 1.7.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-uuidv7 postgresql-17-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb pgdg 1.7.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-17-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.8.0 22.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.7.0 22.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel8.x86_64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.6.0-1PGDG.rhel8.x86_64.rpm pgdg 1.6.0 21.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.5.0-1PGDG.rhel8.x86_64.rpm pgdg 1.5.0 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.1-1PGDG.rhel8.x86_64.rpm pgdg 1.4.1 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.4.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.0-1PGDG.rhel8.x86_64.rpm pgdg 1.4.0 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.4.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.3.0-1PGDG.rhel8.x86_64.rpm pgdg 1.3.0 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.3.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.2.0-1PGDG.rhel8.x86_64.rpm pgdg 1.2.0 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_uuidv7_16-1.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.8.0 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.7.0 22.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel8.aarch64.rpm pgdg 1.7.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.6.0-1PGDG.rhel8.aarch64.rpm pgdg 1.6.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.5.0-1PGDG.rhel8.aarch64.rpm pgdg 1.5.0 20.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.5.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.1-1PGDG.rhel8.aarch64.rpm pgdg 1.4.1 20.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.4.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.0-1PGDG.rhel8.aarch64.rpm pgdg 1.4.0 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.4.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.3.0-1PGDG.rhel8.aarch64.rpm pgdg 1.3.0 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.3.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.2.0-1PGDG.rhel8.aarch64.rpm pgdg 1.2.0 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_uuidv7_16-1.2.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel9.9.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel9.x86_64.rpm pgdg 1.7.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.6.0-1PGDG.rhel9.x86_64.rpm pgdg 1.6.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.5.0-1PGDG.rhel9.x86_64.rpm pgdg 1.5.0 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.5.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.1-1PGDG.rhel9.x86_64.rpm pgdg 1.4.1 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.4.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.0-1PGDG.rhel9.x86_64.rpm pgdg 1.4.0 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.4.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.3.0-1PGDG.rhel9.x86_64.rpm pgdg 1.3.0 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.3.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.2.0-1PGDG.rhel9.x86_64.rpm pgdg 1.2.0 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_uuidv7_16-1.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel9.9.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel9.aarch64.rpm pgdg 1.7.0 21.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.6.0-1PGDG.rhel9.aarch64.rpm pgdg 1.6.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.6.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.5.0-1PGDG.rhel9.aarch64.rpm pgdg 1.5.0 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.5.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.1-1PGDG.rhel9.aarch64.rpm pgdg 1.4.1 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.4.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.4.0-1PGDG.rhel9.aarch64.rpm pgdg 1.4.0 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.4.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.3.0-1PGDG.rhel9.aarch64.rpm pgdg 1.3.0 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.3.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.2.0-1PGDG.rhel9.aarch64.rpm pgdg 1.2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_uuidv7_16-1.2.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.8.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel10.3.x86_64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.7.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel10.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.7.0-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pg_uuidv7_16 pg_uuidv7_16-1.6.0-2PGDG.rhel10.x86_64.rpm pgdg 1.6.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_uuidv7_16-1.6.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.8.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.8.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel10.3.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.7.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-4PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.7.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_uuidv7_16 pg_uuidv7_16-1.6.0-2PGDG.rhel10.aarch64.rpm pgdg 1.6.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_uuidv7_16-1.6.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb pgdg 1.8.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb pgdg 1.7.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb pgdg 1.7.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb pgdg 1.8.0 13.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb pgdg 1.7.0 13.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb pgdg 1.7.0 13.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb pgdg 1.8.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb pgdg 1.7.0 13.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb pgdg 1.7.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb pgdg 1.8.0 13.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb pgdg 1.7.0 13.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb pgdg 1.7.0 13.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb pgdg 1.8.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb pgdg 1.7.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb pgdg 1.7.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb pgdg 1.8.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb pgdg 1.7.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb pgdg 1.7.0 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb pgdg 1.8.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb pgdg 1.7.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb pgdg 1.7.0 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb pgdg 1.7.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb pgdg 1.7.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb pgdg 1.8.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb pgdg 1.7.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb pgdg 1.7.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb pgdg 1.7.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-uuidv7 postgresql-16-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb pgdg 1.7.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-16-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel8.10.x86_64.rpm pgdg 1.8.0 22.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel8.10.x86_64.rpm pgdg 1.7.0 22.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel8.x86_64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.7.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.6.0-1PGDG.rhel8.x86_64.rpm pgdg 1.6.0 21.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.6.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.5.0-1PGDG.rhel8.x86_64.rpm pgdg 1.5.0 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.5.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.1-1PGDG.rhel8.x86_64.rpm pgdg 1.4.1 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.4.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.0-1PGDG.rhel8.x86_64.rpm pgdg 1.4.0 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.4.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.3.0-1PGDG.rhel8.x86_64.rpm pgdg 1.3.0 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.3.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.2.0-1PGDG.rhel8.x86_64.rpm pgdg 1.2.0 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.1-1PGDG.rhel8.x86_64.rpm pgdg 1.1.1 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.1.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.0-1PGDG.rhel8.x86_64.rpm pgdg 1.1.0 19.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.1.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.0.2-1PGDG.rhel8.x86_64.rpm pgdg 1.0.2 18.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_uuidv7_15-1.0.2-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel8.10.aarch64.rpm pgdg 1.8.0 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel8.10.aarch64.rpm pgdg 1.7.0 22.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel8.aarch64.rpm pgdg 1.7.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.7.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.6.0-1PGDG.rhel8.aarch64.rpm pgdg 1.6.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.6.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.5.0-1PGDG.rhel8.aarch64.rpm pgdg 1.5.0 20.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.5.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.1-1PGDG.rhel8.aarch64.rpm pgdg 1.4.1 20.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.4.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.0-1PGDG.rhel8.aarch64.rpm pgdg 1.4.0 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.4.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.3.0-1PGDG.rhel8.aarch64.rpm pgdg 1.3.0 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.3.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.2.0-1PGDG.rhel8.aarch64.rpm pgdg 1.2.0 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.2.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.1-1PGDG.rhel8.aarch64.rpm pgdg 1.1.1 19.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.1.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.0-1PGDG.rhel8.aarch64.rpm pgdg 1.1.0 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_uuidv7_15-1.1.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel9.9.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel9.7.x86_64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel9.9.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel9.7.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 21.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.7.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel9.x86_64.rpm pgdg 1.7.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.7.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.6.0-1PGDG.rhel9.x86_64.rpm pgdg 1.6.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.6.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.5.0-1PGDG.rhel9.x86_64.rpm pgdg 1.5.0 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.5.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.1-1PGDG.rhel9.x86_64.rpm pgdg 1.4.1 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.4.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.0-1PGDG.rhel9.x86_64.rpm pgdg 1.4.0 20.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.4.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.3.0-1PGDG.rhel9.x86_64.rpm pgdg 1.3.0 19.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.3.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.2.0-1PGDG.rhel9.x86_64.rpm pgdg 1.2.0 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.1-1PGDG.rhel9.x86_64.rpm pgdg 1.1.1 19.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.1.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.0-1PGDG.rhel9.x86_64.rpm pgdg 1.1.0 18.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_uuidv7_15-1.1.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel9.9.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel9.7.aarch64.rpm pgdg 1.8.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel9.9.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel9.7.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 21.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.7.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel9.aarch64.rpm pgdg 1.7.0 21.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.7.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.6.0-1PGDG.rhel9.aarch64.rpm pgdg 1.6.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.6.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.5.0-1PGDG.rhel9.aarch64.rpm pgdg 1.5.0 20.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.5.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.1-1PGDG.rhel9.aarch64.rpm pgdg 1.4.1 19.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.4.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.4.0-1PGDG.rhel9.aarch64.rpm pgdg 1.4.0 19.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.4.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.3.0-1PGDG.rhel9.aarch64.rpm pgdg 1.3.0 19.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.3.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.2.0-1PGDG.rhel9.aarch64.rpm pgdg 1.2.0 19.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.2.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.1-1PGDG.rhel9.aarch64.rpm pgdg 1.1.1 18.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.1.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.1.0-1PGDG.rhel9.aarch64.rpm pgdg 1.1.0 18.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_uuidv7_15-1.1.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel10.3.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel10.1.x86_64.rpm pgdg 1.8.0 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.8.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel10.3.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel10.1.x86_64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.7.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.7.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel10.x86_64.rpm pgdg 1.7.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.7.0-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pg_uuidv7_15 pg_uuidv7_15-1.6.0-2PGDG.rhel10.x86_64.rpm pgdg 1.6.0 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_uuidv7_15-1.6.0-2PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel10.3.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.8.0-1PGDG.rhel10.1.aarch64.rpm pgdg 1.8.0 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.8.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel10.3.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-5PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.7.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-4PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.7.0-4PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.7.0-1PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 21.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.7.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_uuidv7_15 pg_uuidv7_15-1.6.0-2PGDG.rhel10.aarch64.rpm pgdg 1.6.0 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_uuidv7_15-1.6.0-2PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb pgdg 1.8.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb pgdg 1.7.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb pgdg 1.7.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb pgdg 1.8.0 13.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb pgdg 1.7.0 13.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb pgdg 1.7.0 13.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb pgdg 1.8.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb pgdg 1.7.0 13.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb pgdg 1.7.0 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb pgdg 1.8.0 13.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb pgdg 1.7.0 13.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb pgdg 1.7.0 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb pgdg 1.8.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb pgdg 1.7.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb pgdg 1.7.0 12.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb pgdg 1.8.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb pgdg 1.7.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb pgdg 1.7.0 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb pgdg 1.8.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb pgdg 1.7.0 12.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb pgdg 1.7.0 12.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb pgdg 1.7.0 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb pgdg 1.7.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb pgdg 1.8.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb pgdg 1.7.0 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb pgdg 1.7.0 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb pgdg 1.8.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.8.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb pgdg 1.7.0 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-uuidv7 postgresql-15-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb pgdg 1.7.0 12.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-uuidv7/postgresql-15-pg-uuidv7_1.7.0-1.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_uuidv7` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_uuidv7         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_uuidv7` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_uuidv7
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_uuidv7 -v 19  # PG 19
pig ext install -y pg_uuidv7 -v 18  # PG 18
pig ext install -y pg_uuidv7 -v 17  # PG 17
pig ext install -y pg_uuidv7 -v 16  # PG 16
pig ext install -y pg_uuidv7 -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_uuidv7_19       # PG 19
dnf install -y pg_uuidv7_18       # PG 18
dnf install -y pg_uuidv7_17       # PG 17
dnf install -y pg_uuidv7_16       # PG 16
dnf install -y pg_uuidv7_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-uuidv7   # PG 19
apt install -y postgresql-18-pg-uuidv7   # PG 18
apt install -y postgresql-17-pg-uuidv7   # PG 17
apt install -y postgresql-16-pg-uuidv7   # PG 16
apt install -y postgresql-15-pg-uuidv7   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_uuidv7";
```

## 用法

来源：

- [README](https://api.pgxn.org/src/pg_uuidv7/pg_uuidv7-1.8.0/README.md)
- [Control](https://api.pgxn.org/src/pg_uuidv7/pg_uuidv7-1.8.0/pg_uuidv7.control)
- [Changelog](https://api.pgxn.org/src/pg_uuidv7/pg_uuidv7-1.8.0/CHANGELOG.md)

`pg_uuidv7` 生成按时间排列的 UUIDv7，并支持其时间戳部分与 `timestamptz` 之间的转换。发行版 1.8.0 支持 PostgreSQL 13–19，SQL 扩展版本为 1.8。PostgreSQL 18 已内置 `uuidv7()`，本扩展还提供下面的时间戳转换函数。

### 核心工作流

```sql
CREATE EXTENSION pg_uuidv7;
SELECT uuid_generate_v7();
SELECT uuid_v7_to_timestamptz('018570bb-4a7d-7c7e-8df4-6d47afd8c8fc');
SELECT uuid_timestamptz_to_v7('2023-01-02 04:26:40.637+00', true);
CREATE TABLE events (
    id uuid PRIMARY KEY DEFAULT uuid_generate_v7(),
    data jsonb
);
```

`uuid_timestamptz_to_v7` 的可选布尔参数为 true 时会将随机位清零，可用于构造时间范围边界；普通生成保留随机位。毫秒级时间排序不能保证同一毫秒内生成的每个 UUID 都严格有序。

### 安装与升级

安装匹配 PostgreSQL 主版本的库。控制文件声明扩展可重定位，没有扩展依赖；安装使用默认的超级用户权限要求。上游没有规定预加载或服务器重启。

发行版 1.8.0 增加 PostgreSQL 19 支持。安装匹配文件后，使用随发行版提供的更新路径执行 `ALTER EXTENSION pg_uuidv7 UPDATE`，SQL 扩展记录版本为 1.8。
