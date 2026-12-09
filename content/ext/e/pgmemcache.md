---
title: "pgmemcache"
linkTitle: "pgmemcache"
description: "为PG提供memcached兼容接口"
weight: 9410
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/ohmu/pgmemcache">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">ohmu/pgmemcache</div>
    <div class="ext-card__desc">https://github.com/ohmu/pgmemcache</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgmemcache`**](/ext/e/pgmemcache) | `2.3.0` | <a class="ext-badge ext-badge--cate sim" href="/ext/cate/sim">SIM</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 9410  | [**`pgmemcache`**](/ext/e/pgmemcache) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pgmq`](/ext/e/pgmq) [`redis`](/ext/e/redis) [`redis_fdw`](/ext/e/redis_fdw) [`pgmb`](/ext/e/pgmb) [`ulak`](/ext/e/ulak) [`pgq`](/ext/e/pgq) [`tcn`](/ext/e/tcn) [`pgmqtt`](/ext/e/pgmqtt) [`pg_durable`](/ext/e/pg_durable) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PGDG gap: PG14/EL8/aarch64.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.3.0` | {{< pgvers "19,18,17,16,15" >}} | `pgmemcache` | - |
| [**RPM**](/ext/rpm#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.3.0` | {{< pgvers "19,18,17,16,15" >}} | `pgmemcache_$v` | - |
| [**DEB**](/ext/deb#sim) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.3.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgmemcache` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.3.0 2 | AVAIL PGDG 2.3.0 2 | AVAIL PGDG 2.3.0 2 | AVAIL PGDG 2.3.0 2 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.3.0 2 | AVAIL PGDG 2.3.0 2 | AVAIL PGDG 2.3.0 2 | AVAIL PGDG 2.3.0 2 |
| el9.x86_64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 5 | AVAIL PGDG 2.3.0 5 | AVAIL PGDG 2.3.0 5 | AVAIL PGDG 2.3.0 5 |
| el9.aarch64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 5 | AVAIL PGDG 2.3.0 5 | AVAIL PGDG 2.3.0 5 | AVAIL PGDG 2.3.0 4 |
| el10.x86_64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 7 | AVAIL PGDG 2.3.0 7 | AVAIL PGDG 2.3.0 7 | AVAIL PGDG 2.3.0 7 |
| el10.aarch64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 7 | AVAIL PGDG 2.3.0 7 | AVAIL PGDG 2.3.0 7 | AVAIL PGDG 2.3.0 7 |
| d12.x86_64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 |
| d12.aarch64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 |
| d13.x86_64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 |
| d13.aarch64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 |
| u22.x86_64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 |
| u22.aarch64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 |
| u24.x86_64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 |
| u24.aarch64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 |
| u26.x86_64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 |
| u26.aarch64 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 | AVAIL PGDG 2.3.0 3 |
@ el9.x86_64 19 pgmemcache_19 pgmemcache_19-2.3.0-16PGDG.rhel9.9.x86_64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgmemcache_19-2.3.0-16PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgmemcache_19 pgmemcache_19-2.3.0-16PGDG.rhel9.8.x86_64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgmemcache_19-2.3.0-16PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgmemcache_19 pgmemcache_19-2.3.0-16PGDG.rhel9.7.x86_64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgmemcache_19-2.3.0-16PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgmemcache_19 pgmemcache_19-2.3.0-16PGDG.rhel9.9.aarch64.rpm pgdg 2.3.0 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgmemcache_19-2.3.0-16PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgmemcache_19 pgmemcache_19-2.3.0-16PGDG.rhel9.8.aarch64.rpm pgdg 2.3.0 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgmemcache_19-2.3.0-16PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgmemcache_19 pgmemcache_19-2.3.0-16PGDG.rhel9.7.aarch64.rpm pgdg 2.3.0 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgmemcache_19-2.3.0-16PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgmemcache_19 pgmemcache_19-2.3.0-16PGDG.rhel10.3.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgmemcache_19-2.3.0-16PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgmemcache_19 pgmemcache_19-2.3.0-16PGDG.rhel10.2.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgmemcache_19-2.3.0-16PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgmemcache_19 pgmemcache_19-2.3.0-16PGDG.rhel10.1.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgmemcache_19-2.3.0-16PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgmemcache_19 pgmemcache_19-2.3.0-16PGDG.rhel10.3.aarch64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgmemcache_19-2.3.0-16PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgmemcache_19 pgmemcache_19-2.3.0-16PGDG.rhel10.2.aarch64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgmemcache_19-2.3.0-16PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgmemcache_19 pgmemcache_19-2.3.0-16PGDG.rhel10.1.aarch64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgmemcache_19-2.3.0-16PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-17.pgdg12+1_amd64.deb pgdg 2.3.0 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-17.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg12+2_amd64.deb pgdg 2.3.0 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg12+1_amd64.deb pgdg 2.3.0 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-17.pgdg12+1_arm64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-17.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg12+2_arm64.deb pgdg 2.3.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg12+1_arm64.deb pgdg 2.3.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-17.pgdg13+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-17.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg13+2_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg13+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-17.pgdg13+1_arm64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-17.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg13+2_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg13+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-17.pgdg22.04+1_amd64.deb pgdg 2.3.0 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-17.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg22.04+2_amd64.deb pgdg 2.3.0 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg22.04+1_amd64.deb pgdg 2.3.0 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-17.pgdg22.04+1_arm64.deb pgdg 2.3.0 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-17.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg22.04+2_arm64.deb pgdg 2.3.0 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg22.04+1_arm64.deb pgdg 2.3.0 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-17.pgdg24.04+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-17.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg24.04+2_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg24.04+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-17.pgdg24.04+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-17.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg24.04+2_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg24.04+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-17.pgdg26.04+1_amd64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-17.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg26.04+2_amd64.deb pgdg 2.3.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg26.04+1_amd64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-17.pgdg26.04+1_arm64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-17.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg26.04+2_arm64.deb pgdg 2.3.0 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-pgmemcache postgresql-19-pgmemcache_2.3.0-16.pgdg26.04+1_arm64.deb pgdg 2.3.0 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-19-pgmemcache_2.3.0-16.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel8.10.x86_64.rpm pgdg 2.3.0 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgmemcache_18-2.3.0-16PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-9PGDG.rhel8.x86_64.rpm pgdg 2.3.0 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgmemcache_18-2.3.0-9PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel8.10.aarch64.rpm pgdg 2.3.0 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgmemcache_18-2.3.0-16PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-9PGDG.rhel8.aarch64.rpm pgdg 2.3.0 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgmemcache_18-2.3.0-9PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel9.9.x86_64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmemcache_18-2.3.0-16PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel9.8.x86_64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmemcache_18-2.3.0-16PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel9.7.x86_64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmemcache_18-2.3.0-16PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-11PGDG.rhel9.8.x86_64.rpm pgdg 2.3.0 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmemcache_18-2.3.0-11PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-9PGDG.rhel9.x86_64.rpm pgdg 2.3.0 25.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgmemcache_18-2.3.0-9PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel9.9.aarch64.rpm pgdg 2.3.0 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmemcache_18-2.3.0-16PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel9.8.aarch64.rpm pgdg 2.3.0 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmemcache_18-2.3.0-16PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel9.7.aarch64.rpm pgdg 2.3.0 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmemcache_18-2.3.0-16PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-11PGDG.rhel9.8.aarch64.rpm pgdg 2.3.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmemcache_18-2.3.0-11PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-9PGDG.rhel9.aarch64.rpm pgdg 2.3.0 25.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgmemcache_18-2.3.0-9PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel10.3.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmemcache_18-2.3.0-16PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel10.2.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmemcache_18-2.3.0-16PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel10.1.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmemcache_18-2.3.0-16PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-15PGDG.rhel10.2.x86_64.rpm pgdg 2.3.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmemcache_18-2.3.0-15PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-15PGDG.rhel10.1.x86_64.rpm pgdg 2.3.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmemcache_18-2.3.0-15PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-11PGDG.rhel10.2.x86_64.rpm pgdg 2.3.0 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmemcache_18-2.3.0-11PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgmemcache_18 pgmemcache_18-2.3.0-9PGDG.rhel10.x86_64.rpm pgdg 2.3.0 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgmemcache_18-2.3.0-9PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel10.3.aarch64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmemcache_18-2.3.0-16PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel10.2.aarch64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmemcache_18-2.3.0-16PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-16PGDG.rhel10.1.aarch64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmemcache_18-2.3.0-16PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-15PGDG.rhel10.2.aarch64.rpm pgdg 2.3.0 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmemcache_18-2.3.0-15PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-15PGDG.rhel10.1.aarch64.rpm pgdg 2.3.0 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmemcache_18-2.3.0-15PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-11PGDG.rhel10.2.aarch64.rpm pgdg 2.3.0 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmemcache_18-2.3.0-11PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgmemcache_18 pgmemcache_18-2.3.0-9PGDG.rhel10.aarch64.rpm pgdg 2.3.0 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgmemcache_18-2.3.0-9PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-17.pgdg12+1_amd64.deb pgdg 2.3.0 45.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-17.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg12+2_amd64.deb pgdg 2.3.0 45.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg12+1_amd64.deb pgdg 2.3.0 45.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-17.pgdg12+1_arm64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-17.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg12+2_arm64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg12+1_arm64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-17.pgdg13+1_amd64.deb pgdg 2.3.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-17.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg13+2_amd64.deb pgdg 2.3.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg13+1_amd64.deb pgdg 2.3.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-17.pgdg13+1_arm64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-17.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg13+2_arm64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg13+1_arm64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-17.pgdg22.04+1_amd64.deb pgdg 2.3.0 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-17.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg22.04+2_amd64.deb pgdg 2.3.0 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg22.04+1_amd64.deb pgdg 2.3.0 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-17.pgdg22.04+1_arm64.deb pgdg 2.3.0 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-17.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg22.04+2_arm64.deb pgdg 2.3.0 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg22.04+1_arm64.deb pgdg 2.3.0 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-17.pgdg24.04+1_amd64.deb pgdg 2.3.0 45.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-17.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg24.04+2_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg24.04+1_amd64.deb pgdg 2.3.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-17.pgdg24.04+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-17.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg24.04+2_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg24.04+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-17.pgdg26.04+1_amd64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-17.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg26.04+2_amd64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg26.04+1_amd64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-17.pgdg26.04+1_arm64.deb pgdg 2.3.0 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-17.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg26.04+2_arm64.deb pgdg 2.3.0 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pgmemcache postgresql-18-pgmemcache_2.3.0-16.pgdg26.04+1_arm64.deb pgdg 2.3.0 44.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-18-pgmemcache_2.3.0-16.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel8.10.x86_64.rpm pgdg 2.3.0 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgmemcache_17-2.3.0-16PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-8PGDG.rhel8.x86_64.rpm pgdg 2.3.0 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgmemcache_17-2.3.0-8PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel8.10.aarch64.rpm pgdg 2.3.0 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgmemcache_17-2.3.0-16PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-8PGDG.rhel8.aarch64.rpm pgdg 2.3.0 25.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgmemcache_17-2.3.0-8PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel9.9.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmemcache_17-2.3.0-16PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel9.8.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmemcache_17-2.3.0-16PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel9.7.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmemcache_17-2.3.0-16PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-11PGDG.rhel9.8.x86_64.rpm pgdg 2.3.0 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmemcache_17-2.3.0-11PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-8PGDG.rhel9.x86_64.rpm pgdg 2.3.0 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgmemcache_17-2.3.0-8PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel9.9.aarch64.rpm pgdg 2.3.0 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmemcache_17-2.3.0-16PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel9.8.aarch64.rpm pgdg 2.3.0 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmemcache_17-2.3.0-16PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel9.7.aarch64.rpm pgdg 2.3.0 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmemcache_17-2.3.0-16PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-11PGDG.rhel9.8.aarch64.rpm pgdg 2.3.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmemcache_17-2.3.0-11PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-8PGDG.rhel9.aarch64.rpm pgdg 2.3.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgmemcache_17-2.3.0-8PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel10.3.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmemcache_17-2.3.0-16PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel10.2.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmemcache_17-2.3.0-16PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel10.1.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmemcache_17-2.3.0-16PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-15PGDG.rhel10.2.x86_64.rpm pgdg 2.3.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmemcache_17-2.3.0-15PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-15PGDG.rhel10.1.x86_64.rpm pgdg 2.3.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmemcache_17-2.3.0-15PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-11PGDG.rhel10.2.x86_64.rpm pgdg 2.3.0 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmemcache_17-2.3.0-11PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgmemcache_17 pgmemcache_17-2.3.0-9PGDG.rhel10.x86_64.rpm pgdg 2.3.0 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgmemcache_17-2.3.0-9PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel10.3.aarch64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmemcache_17-2.3.0-16PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel10.2.aarch64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmemcache_17-2.3.0-16PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-16PGDG.rhel10.1.aarch64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmemcache_17-2.3.0-16PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-15PGDG.rhel10.2.aarch64.rpm pgdg 2.3.0 26.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmemcache_17-2.3.0-15PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-15PGDG.rhel10.1.aarch64.rpm pgdg 2.3.0 26.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmemcache_17-2.3.0-15PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-11PGDG.rhel10.2.aarch64.rpm pgdg 2.3.0 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmemcache_17-2.3.0-11PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgmemcache_17 pgmemcache_17-2.3.0-9PGDG.rhel10.aarch64.rpm pgdg 2.3.0 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgmemcache_17-2.3.0-9PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-17.pgdg12+1_amd64.deb pgdg 2.3.0 45.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-17.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg12+2_amd64.deb pgdg 2.3.0 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg12+1_amd64.deb pgdg 2.3.0 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-17.pgdg12+1_arm64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-17.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg12+2_arm64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg12+1_arm64.deb pgdg 2.3.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-17.pgdg13+1_amd64.deb pgdg 2.3.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-17.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg13+2_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg13+1_amd64.deb pgdg 2.3.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-17.pgdg13+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-17.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg13+2_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg13+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-17.pgdg22.04+1_amd64.deb pgdg 2.3.0 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-17.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg22.04+2_amd64.deb pgdg 2.3.0 52.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg22.04+1_amd64.deb pgdg 2.3.0 52.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-17.pgdg22.04+1_arm64.deb pgdg 2.3.0 52.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-17.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg22.04+2_arm64.deb pgdg 2.3.0 52.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg22.04+1_arm64.deb pgdg 2.3.0 52.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-17.pgdg24.04+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-17.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg24.04+2_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg24.04+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-17.pgdg24.04+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-17.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg24.04+2_arm64.deb pgdg 2.3.0 45.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg24.04+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-17.pgdg26.04+1_amd64.deb pgdg 2.3.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-17.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg26.04+2_amd64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg26.04+1_amd64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-17.pgdg26.04+1_arm64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-17.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg26.04+2_arm64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pgmemcache postgresql-17-pgmemcache_2.3.0-16.pgdg26.04+1_arm64.deb pgdg 2.3.0 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-17-pgmemcache_2.3.0-16.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel8.10.x86_64.rpm pgdg 2.3.0 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgmemcache_16-2.3.0-16PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-6.rhel8.1.x86_64.rpm pgdg 2.3.0 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgmemcache_16-2.3.0-6.rhel8.1.x86_64.rpm
@ el8.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel8.10.aarch64.rpm pgdg 2.3.0 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgmemcache_16-2.3.0-16PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-6.rhel8.1.aarch64.rpm pgdg 2.3.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgmemcache_16-2.3.0-6.rhel8.1.aarch64.rpm
@ el9.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel9.9.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmemcache_16-2.3.0-16PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel9.8.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmemcache_16-2.3.0-16PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel9.7.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmemcache_16-2.3.0-16PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-11PGDG.rhel9.8.x86_64.rpm pgdg 2.3.0 26.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmemcache_16-2.3.0-11PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-6.rhel9.1.x86_64.rpm pgdg 2.3.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgmemcache_16-2.3.0-6.rhel9.1.x86_64.rpm
@ el9.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel9.9.aarch64.rpm pgdg 2.3.0 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmemcache_16-2.3.0-16PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel9.8.aarch64.rpm pgdg 2.3.0 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmemcache_16-2.3.0-16PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel9.7.aarch64.rpm pgdg 2.3.0 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmemcache_16-2.3.0-16PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-11PGDG.rhel9.8.aarch64.rpm pgdg 2.3.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmemcache_16-2.3.0-11PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-6.rhel9.1.aarch64.rpm pgdg 2.3.0 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgmemcache_16-2.3.0-6.rhel9.1.aarch64.rpm
@ el10.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel10.3.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmemcache_16-2.3.0-16PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel10.2.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmemcache_16-2.3.0-16PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel10.1.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmemcache_16-2.3.0-16PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-15PGDG.rhel10.2.x86_64.rpm pgdg 2.3.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmemcache_16-2.3.0-15PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-15PGDG.rhel10.1.x86_64.rpm pgdg 2.3.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmemcache_16-2.3.0-15PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-11PGDG.rhel10.2.x86_64.rpm pgdg 2.3.0 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmemcache_16-2.3.0-11PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgmemcache_16 pgmemcache_16-2.3.0-9PGDG.rhel10.x86_64.rpm pgdg 2.3.0 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgmemcache_16-2.3.0-9PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel10.3.aarch64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmemcache_16-2.3.0-16PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel10.2.aarch64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmemcache_16-2.3.0-16PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-16PGDG.rhel10.1.aarch64.rpm pgdg 2.3.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmemcache_16-2.3.0-16PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-15PGDG.rhel10.2.aarch64.rpm pgdg 2.3.0 26.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmemcache_16-2.3.0-15PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-15PGDG.rhel10.1.aarch64.rpm pgdg 2.3.0 26.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmemcache_16-2.3.0-15PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-11PGDG.rhel10.2.aarch64.rpm pgdg 2.3.0 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmemcache_16-2.3.0-11PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgmemcache_16 pgmemcache_16-2.3.0-9PGDG.rhel10.aarch64.rpm pgdg 2.3.0 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgmemcache_16-2.3.0-9PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-17.pgdg12+1_amd64.deb pgdg 2.3.0 45.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-17.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg12+2_amd64.deb pgdg 2.3.0 45.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg12+1_amd64.deb pgdg 2.3.0 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-17.pgdg12+1_arm64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-17.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg12+2_arm64.deb pgdg 2.3.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg12+1_arm64.deb pgdg 2.3.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-17.pgdg13+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-17.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg13+2_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg13+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-17.pgdg13+1_arm64.deb pgdg 2.3.0 45.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-17.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg13+2_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg13+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-17.pgdg22.04+1_amd64.deb pgdg 2.3.0 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-17.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg22.04+2_amd64.deb pgdg 2.3.0 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg22.04+1_amd64.deb pgdg 2.3.0 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-17.pgdg22.04+1_arm64.deb pgdg 2.3.0 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-17.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg22.04+2_arm64.deb pgdg 2.3.0 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg22.04+1_arm64.deb pgdg 2.3.0 51.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-17.pgdg24.04+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-17.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg24.04+2_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg24.04+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-17.pgdg24.04+1_arm64.deb pgdg 2.3.0 45.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-17.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg24.04+2_arm64.deb pgdg 2.3.0 45.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg24.04+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-17.pgdg26.04+1_amd64.deb pgdg 2.3.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-17.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg26.04+2_amd64.deb pgdg 2.3.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg26.04+1_amd64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-17.pgdg26.04+1_arm64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-17.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg26.04+2_arm64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pgmemcache postgresql-16-pgmemcache_2.3.0-16.pgdg26.04+1_arm64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-16-pgmemcache_2.3.0-16.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel8.10.x86_64.rpm pgdg 2.3.0 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgmemcache_15-2.3.0-16PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-5.rhel8.x86_64.rpm pgdg 2.3.0 56.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgmemcache_15-2.3.0-5.rhel8.x86_64.rpm
@ el8.aarch64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel8.10.aarch64.rpm pgdg 2.3.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgmemcache_15-2.3.0-16PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgmemcache_15 pgmemcache_15-2.3.0-5PIGSTY.el8.aarch64.rpm pigsty 2.3.0 50.5KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pgmemcache_15-2.3.0-5PIGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel9.9.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmemcache_15-2.3.0-16PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel9.8.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmemcache_15-2.3.0-16PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel9.7.x86_64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmemcache_15-2.3.0-16PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-11PGDG.rhel9.8.x86_64.rpm pgdg 2.3.0 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmemcache_15-2.3.0-11PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-5.rhel9.x86_64.rpm pgdg 2.3.0 57.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgmemcache_15-2.3.0-5.rhel9.x86_64.rpm
@ el9.aarch64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel9.9.aarch64.rpm pgdg 2.3.0 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmemcache_15-2.3.0-16PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel9.8.aarch64.rpm pgdg 2.3.0 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmemcache_15-2.3.0-16PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel9.7.aarch64.rpm pgdg 2.3.0 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmemcache_15-2.3.0-16PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgmemcache_15 pgmemcache_15-2.3.0-11PGDG.rhel9.8.aarch64.rpm pgdg 2.3.0 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgmemcache_15-2.3.0-11PGDG.rhel9.8.aarch64.rpm
@ el10.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel10.3.x86_64.rpm pgdg 2.3.0 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmemcache_15-2.3.0-16PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel10.2.x86_64.rpm pgdg 2.3.0 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmemcache_15-2.3.0-16PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel10.1.x86_64.rpm pgdg 2.3.0 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmemcache_15-2.3.0-16PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-15PGDG.rhel10.2.x86_64.rpm pgdg 2.3.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmemcache_15-2.3.0-15PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-15PGDG.rhel10.1.x86_64.rpm pgdg 2.3.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmemcache_15-2.3.0-15PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-11PGDG.rhel10.2.x86_64.rpm pgdg 2.3.0 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmemcache_15-2.3.0-11PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgmemcache_15 pgmemcache_15-2.3.0-9PGDG.rhel10.x86_64.rpm pgdg 2.3.0 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgmemcache_15-2.3.0-9PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel10.3.aarch64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmemcache_15-2.3.0-16PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel10.2.aarch64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmemcache_15-2.3.0-16PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgmemcache_15 pgmemcache_15-2.3.0-16PGDG.rhel10.1.aarch64.rpm pgdg 2.3.0 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmemcache_15-2.3.0-16PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgmemcache_15 pgmemcache_15-2.3.0-15PGDG.rhel10.2.aarch64.rpm pgdg 2.3.0 26.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmemcache_15-2.3.0-15PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgmemcache_15 pgmemcache_15-2.3.0-15PGDG.rhel10.1.aarch64.rpm pgdg 2.3.0 26.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmemcache_15-2.3.0-15PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgmemcache_15 pgmemcache_15-2.3.0-11PGDG.rhel10.2.aarch64.rpm pgdg 2.3.0 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmemcache_15-2.3.0-11PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgmemcache_15 pgmemcache_15-2.3.0-9PGDG.rhel10.aarch64.rpm pgdg 2.3.0 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgmemcache_15-2.3.0-9PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-17.pgdg12+1_amd64.deb pgdg 2.3.0 45.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-17.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg12+2_amd64.deb pgdg 2.3.0 45.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg12+1_amd64.deb pgdg 2.3.0 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-17.pgdg12+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-17.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg12+2_arm64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg12+1_arm64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-17.pgdg13+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-17.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg13+2_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg13+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-17.pgdg13+1_arm64.deb pgdg 2.3.0 45.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-17.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg13+2_arm64.deb pgdg 2.3.0 45.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg13+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-17.pgdg22.04+1_amd64.deb pgdg 2.3.0 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-17.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg22.04+2_amd64.deb pgdg 2.3.0 52.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg22.04+1_amd64.deb pgdg 2.3.0 51.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-17.pgdg22.04+1_arm64.deb pgdg 2.3.0 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-17.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg22.04+2_arm64.deb pgdg 2.3.0 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg22.04+1_arm64.deb pgdg 2.3.0 51.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-17.pgdg24.04+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-17.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg24.04+2_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg24.04+1_amd64.deb pgdg 2.3.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-17.pgdg24.04+1_arm64.deb pgdg 2.3.0 45.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-17.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg24.04+2_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg24.04+1_arm64.deb pgdg 2.3.0 45.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-17.pgdg26.04+1_amd64.deb pgdg 2.3.0 45.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-17.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg26.04+2_amd64.deb pgdg 2.3.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg26.04+1_amd64.deb pgdg 2.3.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-17.pgdg26.04+1_arm64.deb pgdg 2.3.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-17.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg26.04+2_arm64.deb pgdg 2.3.0 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pgmemcache postgresql-15-pgmemcache_2.3.0-16.pgdg26.04+1_arm64.deb pgdg 2.3.0 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgmemcache/postgresql-15-pgmemcache_2.3.0-16.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgmemcache` 扩展的 RPM 包：

```bash
pig build pkg pgmemcache         # 构建 RPM 包
```


## 安装

您可以直接安装 `pgmemcache` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgmemcache
```

```bash {tab="pig" value="pig"}
pig ext install -y pgmemcache -v 19  # PG 19
pig ext install -y pgmemcache -v 18  # PG 18
pig ext install -y pgmemcache -v 17  # PG 17
pig ext install -y pgmemcache -v 16  # PG 16
pig ext install -y pgmemcache -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgmemcache_19       # PG 19
dnf install -y pgmemcache_18       # PG 18
dnf install -y pgmemcache_17       # PG 17
dnf install -y pgmemcache_16       # PG 16
dnf install -y pgmemcache_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgmemcache   # PG 19
apt install -y postgresql-18-pgmemcache   # PG 18
apt install -y postgresql-17-pgmemcache   # PG 17
apt install -y postgresql-16-pgmemcache   # PG 16
apt install -y postgresql-15-pgmemcache   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pgmemcache";
```

## 用法

来源：

- [2.3.0 README](https://github.com/ohmu/pgmemcache/blob/2.3.0/README.rst)
- [2.3.0 release notes](https://github.com/ohmu/pgmemcache/blob/2.3.0/NEWS)
- [SQL API](https://github.com/ohmu/pgmemcache/blob/2.3.0/ext/pgmemcache.sql)

`pgmemcache` 提供与 memcached 服务器交互的 PostgreSQL 用户自定义函数。

### 启用

```sql
CREATE EXTENSION pgmemcache;
```

在 `postgresql.conf` 中配置默认服务器：

```ini
shared_preload_libraries = 'pgmemcache'
pgmemcache.default_servers = 'localhost:11211'
pgmemcache.default_behavior = 'DEAD_TIMEOUT:2'
```

### 服务器管理

```sql
SELECT memcache_server_add('localhost:11211');
SELECT memcache_server_add('cache-host');  -- uses default port 11211
```

### 设置和获取值

```sql
-- Set a key (overwrites if exists)
SELECT memcache_set('user:1:name', 'John Doe');
SELECT memcache_set('session:abc', 'data', now() + interval '1 hour');

-- Add a key (fails if exists)
SELECT memcache_add('user:2:name', 'Jane Doe');
SELECT memcache_add('temp_key', 'value', interval '5 minutes');

-- Replace (fails if key doesn't exist)
SELECT memcache_replace('user:1:name', 'John Smith');

-- Get a value
SELECT memcache_get('user:1:name');  -- returns text or NULL

-- Get multiple values
SELECT key, value FROM memcache_get_multi('{key1,key2,key3}'::text[]);
```

### 原子计数器

```sql
SELECT memcache_incr('counter');        -- increment by 1
SELECT memcache_incr('counter', 5);     -- increment by 5
SELECT memcache_decr('counter');        -- decrement by 1
SELECT memcache_decr('counter', 3);     -- decrement by 3
```

### 删除和刷新

```sql
SELECT memcache_delete('user:1:name');
SELECT memcache_flush_all();  -- flush all servers
```

### 统计信息

```sql
SELECT memcache_stats();  -- returns stats from all servers
```

### 触发器示例

表更新时失效缓存：

```sql
CREATE OR REPLACE FUNCTION auth_passwd_upd()
RETURNS TRIGGER LANGUAGE plpgsql AS $$
BEGIN
    IF OLD.passwd IS DISTINCT FROM NEW.passwd THEN
        PERFORM memcache_delete('user_id_' || NEW.user_id || '_password');
    END IF;
    RETURN NEW;
END;
$$;

CREATE TRIGGER auth_passwd_upd_trg AFTER UPDATE ON passwd
    FOR EACH ROW EXECUTE PROCEDURE auth_passwd_upd();
```

### 配置与失败边界

库需要可访问的 memcached 服务，以及 libmemcached 或 OMcache。上述预加载配置需要重启 PostgreSQL。通过 `memcache_server_add` 添加的服务器列表属于当前后端；不使用默认配置时，应为每个新连接安排初始化。

`pgmemcache.flush_on_commit` 可以在提交时发送缓冲请求。启用请求缓冲后，设置类调用可能返回 NULL，因为最终结果尚未确定；这不同于 `memcache_get` 在键不存在时返回 NULL。缓存操作是外部副作用，数据库回滚不会撤销已经发送的修改。不要把 memcached 当作持久数据的权威副本。

`memcache_flush_all()` 删除所有已配置缓存服务器上的数据。应限制函数授权和网络访问，尤其是在缓存键或值包含凭证时。
