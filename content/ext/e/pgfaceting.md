---
title: "pgfaceting"
linkTitle: "pgfaceting"
description: "使用倒排索引的高速切面查询"
weight: 3640
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/cybertec-postgresql/pgfaceting">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">cybertec-postgresql/pgfaceting</div>
    <div class="ext-card__desc">https://github.com/cybertec-postgresql/pgfaceting</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgfaceting-0.2.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgfaceting-0.2.0.tar.gz</div>
    <div class="ext-card__desc">pgfaceting-0.2.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgfaceting`**](/ext/e/pgfaceting) | `0.2.0` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license bsd3clause" href="/ext/license#bsd3clause">BSD-3-Clause</a> | <a class="ext-badge ext-badge--lang sql" href="/ext/language#sql">SQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3640  | [**`pgfaceting`**](/ext/e/pgfaceting) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `faceting` |
{.ext-table .wide .expand}

| **相关扩展** | [`roaringbitmap`](/ext/e/roaringbitmap) [`pg_search`](/ext/e/pg_search) [`pgroonga`](/ext/e/pgroonga) [`roaringbitmap`](/ext/e/roaringbitmap) [`rum`](/ext/e/rum) [`hll`](/ext/e/hll) [`bloom`](/ext/e/bloom) [`pg_tokenizer`](/ext/e/pg_tokenizer) [`pg_textsearch`](/ext/e/pg_textsearch) [`pg_fts`](/ext/e/pg_fts) [`vchord_bm25`](/ext/e/vchord_bm25) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.2.0` | {{< pgvers "19,18,17,16,15" >}} | `pgfaceting` | `roaringbitmap` |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.2.0` | {{< pgvers "19,18,17,16,15" >}} | `pgfaceting_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.2.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgfaceting` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 0.2.0 2 | AVAIL PGDG 0.2.0 2 | AVAIL PGDG 0.2.0 2 | AVAIL PGDG 0.2.0 2 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 0.2.0 2 | AVAIL PGDG 0.2.0 2 | AVAIL PGDG 0.2.0 2 | AVAIL PGDG 0.2.0 2 |
| el9.x86_64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 5 | AVAIL PGDG 0.2.0 5 | AVAIL PGDG 0.2.0 5 | AVAIL PGDG 0.2.0 5 |
| el9.aarch64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 5 | AVAIL PGDG 0.2.0 5 | AVAIL PGDG 0.2.0 5 | AVAIL PGDG 0.2.0 5 |
| el10.x86_64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 5 | AVAIL PGDG 0.2.0 5 | AVAIL PGDG 0.2.0 5 | AVAIL PGDG 0.2.0 5 |
| el10.aarch64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 5 | AVAIL PGDG 0.2.0 5 | AVAIL PGDG 0.2.0 5 | AVAIL PGDG 0.2.0 5 |
| d12.x86_64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 |
| d12.aarch64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 |
| d13.x86_64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 |
| d13.aarch64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 |
| u22.x86_64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 |
| u22.aarch64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 |
| u24.x86_64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 |
| u24.aarch64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 |
| u26.x86_64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 |
| u26.aarch64 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 | AVAIL PGDG 0.2.0 3 |
@ el9.x86_64 19 pgfaceting_19 pgfaceting_19-0.2.0-3PGDG.rhel9.9.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgfaceting_19-0.2.0-3PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 19 pgfaceting_19 pgfaceting_19-0.2.0-3PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgfaceting_19-0.2.0-3PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 19 pgfaceting_19 pgfaceting_19-0.2.0-3PGDG.rhel9.7.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgfaceting_19-0.2.0-3PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 19 pgfaceting_19 pgfaceting_19-0.2.0-3PGDG.rhel9.9.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgfaceting_19-0.2.0-3PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 19 pgfaceting_19 pgfaceting_19-0.2.0-3PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgfaceting_19-0.2.0-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 19 pgfaceting_19 pgfaceting_19-0.2.0-3PGDG.rhel9.7.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgfaceting_19-0.2.0-3PGDG.rhel9.7.noarch.rpm
@ el10.x86_64 19 pgfaceting_19 pgfaceting_19-0.2.0-3PGDG.rhel10.3.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgfaceting_19-0.2.0-3PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 19 pgfaceting_19 pgfaceting_19-0.2.0-3PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgfaceting_19-0.2.0-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 19 pgfaceting_19 pgfaceting_19-0.2.0-3PGDG.rhel10.1.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgfaceting_19-0.2.0-3PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 19 pgfaceting_19 pgfaceting_19-0.2.0-3PGDG.rhel10.3.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgfaceting_19-0.2.0-3PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 19 pgfaceting_19 pgfaceting_19-0.2.0-3PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgfaceting_19-0.2.0-3PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 19 pgfaceting_19 pgfaceting_19-0.2.0-3PGDG.rhel10.1.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgfaceting_19-0.2.0-3PGDG.rhel10.1.noarch.rpm
@ d12.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-7.pgdg12+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-7.pgdg12+1_all.deb
@ d12.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg12+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg12+2_all.deb
@ d12.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg12+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg12+1_all.deb
@ d12.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-7.pgdg12+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-7.pgdg12+1_all.deb
@ d12.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg12+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg12+2_all.deb
@ d12.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg12+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg12+1_all.deb
@ d13.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-7.pgdg13+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-7.pgdg13+1_all.deb
@ d13.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg13+2_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg13+2_all.deb
@ d13.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg13+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg13+1_all.deb
@ d13.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-7.pgdg13+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-7.pgdg13+1_all.deb
@ d13.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg13+2_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg13+2_all.deb
@ d13.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg13+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg13+1_all.deb
@ u22.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb
@ u22.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb
@ u22.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb
@ u22.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb
@ u22.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb
@ u22.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb
@ u24.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb
@ u24.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb
@ u24.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb
@ u24.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb
@ u24.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb
@ u24.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb
@ u26.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb
@ u26.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb
@ u26.x86_64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb
@ u26.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb
@ u26.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb
@ u26.aarch64 19 postgresql-19-pgfaceting postgresql-19-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-19-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb
@ el8.x86_64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel8.10.noarch.rpm pgdg 0.2.0 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgfaceting_18-0.2.0-3PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 18 pgfaceting_18 pgfaceting_18-0.2.0-1PGDG.rhel8.noarch.rpm pgdg 0.2.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgfaceting_18-0.2.0-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel8.10.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgfaceting_18-0.2.0-3PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 18 pgfaceting_18 pgfaceting_18-0.2.0-1PGDG.rhel8.noarch.rpm pgdg 0.2.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgfaceting_18-0.2.0-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel9.9.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgfaceting_18-0.2.0-3PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgfaceting_18-0.2.0-3PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel9.7.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgfaceting_18-0.2.0-3PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 18 pgfaceting_18 pgfaceting_18-0.2.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgfaceting_18-0.2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 18 pgfaceting_18 pgfaceting_18-0.2.0-1PGDG.rhel9.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgfaceting_18-0.2.0-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel9.9.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgfaceting_18-0.2.0-3PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgfaceting_18-0.2.0-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel9.7.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgfaceting_18-0.2.0-3PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 18 pgfaceting_18 pgfaceting_18-0.2.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgfaceting_18-0.2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 18 pgfaceting_18 pgfaceting_18-0.2.0-1PGDG.rhel9.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgfaceting_18-0.2.0-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel10.3.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgfaceting_18-0.2.0-3PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgfaceting_18-0.2.0-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel10.1.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgfaceting_18-0.2.0-3PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 18 pgfaceting_18 pgfaceting_18-0.2.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgfaceting_18-0.2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 18 pgfaceting_18 pgfaceting_18-0.2.0-1PGDG.rhel10.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgfaceting_18-0.2.0-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel10.3.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgfaceting_18-0.2.0-3PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgfaceting_18-0.2.0-3PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pgfaceting_18 pgfaceting_18-0.2.0-3PGDG.rhel10.1.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgfaceting_18-0.2.0-3PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 18 pgfaceting_18 pgfaceting_18-0.2.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgfaceting_18-0.2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 18 pgfaceting_18 pgfaceting_18-0.2.0-1PGDG.rhel10.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgfaceting_18-0.2.0-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-7.pgdg12+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-7.pgdg12+1_all.deb
@ d12.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg12+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg12+2_all.deb
@ d12.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg12+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-7.pgdg12+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-7.pgdg12+1_all.deb
@ d12.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg12+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg12+2_all.deb
@ d12.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg12+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg12+1_all.deb
@ d13.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-7.pgdg13+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-7.pgdg13+1_all.deb
@ d13.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg13+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg13+2_all.deb
@ d13.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg13+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-7.pgdg13+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-7.pgdg13+1_all.deb
@ d13.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg13+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg13+2_all.deb
@ d13.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg13+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg13+1_all.deb
@ u22.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb
@ u22.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb
@ u22.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb
@ u22.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb
@ u22.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb
@ u22.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb
@ u24.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb
@ u24.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb
@ u24.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb
@ u24.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb
@ u24.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb
@ u26.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb
@ u26.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb
@ u26.x86_64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb
@ u26.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb
@ u26.aarch64 18 postgresql-18-pgfaceting postgresql-18-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-18-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb
@ el8.x86_64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel8.10.noarch.rpm pgdg 0.2.0 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgfaceting_17-0.2.0-3PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 17 pgfaceting_17 pgfaceting_17-0.2.0-1PGDG.rhel8.noarch.rpm pgdg 0.2.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgfaceting_17-0.2.0-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel8.10.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgfaceting_17-0.2.0-3PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 17 pgfaceting_17 pgfaceting_17-0.2.0-1PGDG.rhel8.noarch.rpm pgdg 0.2.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgfaceting_17-0.2.0-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel9.9.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgfaceting_17-0.2.0-3PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgfaceting_17-0.2.0-3PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel9.7.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgfaceting_17-0.2.0-3PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 17 pgfaceting_17 pgfaceting_17-0.2.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgfaceting_17-0.2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 17 pgfaceting_17 pgfaceting_17-0.2.0-1PGDG.rhel9.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgfaceting_17-0.2.0-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel9.9.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgfaceting_17-0.2.0-3PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgfaceting_17-0.2.0-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel9.7.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgfaceting_17-0.2.0-3PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 17 pgfaceting_17 pgfaceting_17-0.2.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgfaceting_17-0.2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 17 pgfaceting_17 pgfaceting_17-0.2.0-1PGDG.rhel9.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgfaceting_17-0.2.0-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel10.3.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgfaceting_17-0.2.0-3PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgfaceting_17-0.2.0-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel10.1.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgfaceting_17-0.2.0-3PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 17 pgfaceting_17 pgfaceting_17-0.2.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgfaceting_17-0.2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 17 pgfaceting_17 pgfaceting_17-0.2.0-1PGDG.rhel10.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgfaceting_17-0.2.0-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel10.3.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgfaceting_17-0.2.0-3PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgfaceting_17-0.2.0-3PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pgfaceting_17 pgfaceting_17-0.2.0-3PGDG.rhel10.1.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgfaceting_17-0.2.0-3PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 17 pgfaceting_17 pgfaceting_17-0.2.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgfaceting_17-0.2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 17 pgfaceting_17 pgfaceting_17-0.2.0-1PGDG.rhel10.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgfaceting_17-0.2.0-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-7.pgdg12+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-7.pgdg12+1_all.deb
@ d12.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg12+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg12+2_all.deb
@ d12.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg12+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-7.pgdg12+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-7.pgdg12+1_all.deb
@ d12.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg12+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg12+2_all.deb
@ d12.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg12+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg12+1_all.deb
@ d13.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-7.pgdg13+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-7.pgdg13+1_all.deb
@ d13.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg13+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg13+2_all.deb
@ d13.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg13+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-7.pgdg13+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-7.pgdg13+1_all.deb
@ d13.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg13+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg13+2_all.deb
@ d13.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg13+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg13+1_all.deb
@ u22.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb
@ u22.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb
@ u22.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb
@ u22.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb
@ u22.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb
@ u22.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb
@ u24.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb
@ u24.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb
@ u24.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb
@ u24.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb
@ u24.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb
@ u26.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb
@ u26.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb
@ u26.x86_64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb
@ u26.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb
@ u26.aarch64 17 postgresql-17-pgfaceting postgresql-17-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-17-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb
@ el8.x86_64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel8.10.noarch.rpm pgdg 0.2.0 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgfaceting_16-0.2.0-3PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 16 pgfaceting_16 pgfaceting_16-0.2.0-1PGDG.rhel8.noarch.rpm pgdg 0.2.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgfaceting_16-0.2.0-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel8.10.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgfaceting_16-0.2.0-3PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 16 pgfaceting_16 pgfaceting_16-0.2.0-1PGDG.rhel8.noarch.rpm pgdg 0.2.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgfaceting_16-0.2.0-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel9.9.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgfaceting_16-0.2.0-3PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgfaceting_16-0.2.0-3PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel9.7.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgfaceting_16-0.2.0-3PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 16 pgfaceting_16 pgfaceting_16-0.2.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgfaceting_16-0.2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 16 pgfaceting_16 pgfaceting_16-0.2.0-1PGDG.rhel9.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgfaceting_16-0.2.0-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel9.9.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgfaceting_16-0.2.0-3PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgfaceting_16-0.2.0-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel9.7.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgfaceting_16-0.2.0-3PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 16 pgfaceting_16 pgfaceting_16-0.2.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgfaceting_16-0.2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 16 pgfaceting_16 pgfaceting_16-0.2.0-1PGDG.rhel9.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgfaceting_16-0.2.0-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel10.3.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgfaceting_16-0.2.0-3PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgfaceting_16-0.2.0-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel10.1.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgfaceting_16-0.2.0-3PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 16 pgfaceting_16 pgfaceting_16-0.2.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgfaceting_16-0.2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 16 pgfaceting_16 pgfaceting_16-0.2.0-1PGDG.rhel10.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgfaceting_16-0.2.0-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel10.3.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgfaceting_16-0.2.0-3PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgfaceting_16-0.2.0-3PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pgfaceting_16 pgfaceting_16-0.2.0-3PGDG.rhel10.1.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgfaceting_16-0.2.0-3PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 16 pgfaceting_16 pgfaceting_16-0.2.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgfaceting_16-0.2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 16 pgfaceting_16 pgfaceting_16-0.2.0-1PGDG.rhel10.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgfaceting_16-0.2.0-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-7.pgdg12+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-7.pgdg12+1_all.deb
@ d12.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg12+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg12+2_all.deb
@ d12.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg12+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-7.pgdg12+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-7.pgdg12+1_all.deb
@ d12.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg12+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg12+2_all.deb
@ d12.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg12+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg12+1_all.deb
@ d13.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-7.pgdg13+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-7.pgdg13+1_all.deb
@ d13.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg13+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg13+2_all.deb
@ d13.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg13+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-7.pgdg13+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-7.pgdg13+1_all.deb
@ d13.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg13+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg13+2_all.deb
@ d13.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg13+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg13+1_all.deb
@ u22.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb
@ u22.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb
@ u22.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb
@ u22.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb
@ u22.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb
@ u22.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb
@ u24.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb
@ u24.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb
@ u24.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb
@ u24.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb
@ u24.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb
@ u26.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb
@ u26.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb
@ u26.x86_64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb
@ u26.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb
@ u26.aarch64 16 postgresql-16-pgfaceting postgresql-16-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-16-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb
@ el8.x86_64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel8.10.noarch.rpm pgdg 0.2.0 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgfaceting_15-0.2.0-3PGDG.rhel8.10.noarch.rpm
@ el8.x86_64 15 pgfaceting_15 pgfaceting_15-0.2.0-1PGDG.rhel8.noarch.rpm pgdg 0.2.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgfaceting_15-0.2.0-1PGDG.rhel8.noarch.rpm
@ el8.aarch64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel8.10.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgfaceting_15-0.2.0-3PGDG.rhel8.10.noarch.rpm
@ el8.aarch64 15 pgfaceting_15 pgfaceting_15-0.2.0-1PGDG.rhel8.noarch.rpm pgdg 0.2.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgfaceting_15-0.2.0-1PGDG.rhel8.noarch.rpm
@ el9.x86_64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel9.9.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgfaceting_15-0.2.0-3PGDG.rhel9.9.noarch.rpm
@ el9.x86_64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgfaceting_15-0.2.0-3PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel9.7.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgfaceting_15-0.2.0-3PGDG.rhel9.7.noarch.rpm
@ el9.x86_64 15 pgfaceting_15 pgfaceting_15-0.2.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgfaceting_15-0.2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.x86_64 15 pgfaceting_15 pgfaceting_15-0.2.0-1PGDG.rhel9.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgfaceting_15-0.2.0-1PGDG.rhel9.noarch.rpm
@ el9.aarch64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel9.9.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgfaceting_15-0.2.0-3PGDG.rhel9.9.noarch.rpm
@ el9.aarch64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgfaceting_15-0.2.0-3PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel9.7.noarch.rpm pgdg 0.2.0 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgfaceting_15-0.2.0-3PGDG.rhel9.7.noarch.rpm
@ el9.aarch64 15 pgfaceting_15 pgfaceting_15-0.2.0-1PGDG.rhel9.8.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgfaceting_15-0.2.0-1PGDG.rhel9.8.noarch.rpm
@ el9.aarch64 15 pgfaceting_15 pgfaceting_15-0.2.0-1PGDG.rhel9.noarch.rpm pgdg 0.2.0 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgfaceting_15-0.2.0-1PGDG.rhel9.noarch.rpm
@ el10.x86_64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel10.3.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgfaceting_15-0.2.0-3PGDG.rhel10.3.noarch.rpm
@ el10.x86_64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgfaceting_15-0.2.0-3PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel10.1.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgfaceting_15-0.2.0-3PGDG.rhel10.1.noarch.rpm
@ el10.x86_64 15 pgfaceting_15 pgfaceting_15-0.2.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgfaceting_15-0.2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.x86_64 15 pgfaceting_15 pgfaceting_15-0.2.0-1PGDG.rhel10.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgfaceting_15-0.2.0-1PGDG.rhel10.noarch.rpm
@ el10.aarch64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel10.3.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgfaceting_15-0.2.0-3PGDG.rhel10.3.noarch.rpm
@ el10.aarch64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgfaceting_15-0.2.0-3PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pgfaceting_15 pgfaceting_15-0.2.0-3PGDG.rhel10.1.noarch.rpm pgdg 0.2.0 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgfaceting_15-0.2.0-3PGDG.rhel10.1.noarch.rpm
@ el10.aarch64 15 pgfaceting_15 pgfaceting_15-0.2.0-1PGDG.rhel10.2.noarch.rpm pgdg 0.2.0 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgfaceting_15-0.2.0-1PGDG.rhel10.2.noarch.rpm
@ el10.aarch64 15 pgfaceting_15 pgfaceting_15-0.2.0-1PGDG.rhel10.noarch.rpm pgdg 0.2.0 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgfaceting_15-0.2.0-1PGDG.rhel10.noarch.rpm
@ d12.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-7.pgdg12+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-7.pgdg12+1_all.deb
@ d12.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg12+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg12+2_all.deb
@ d12.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg12+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-7.pgdg12+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-7.pgdg12+1_all.deb
@ d12.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg12+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg12+2_all.deb
@ d12.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg12+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg12+1_all.deb
@ d13.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-7.pgdg13+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-7.pgdg13+1_all.deb
@ d13.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg13+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg13+2_all.deb
@ d13.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg13+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-7.pgdg13+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-7.pgdg13+1_all.deb
@ d13.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg13+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg13+2_all.deb
@ d13.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg13+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg13+1_all.deb
@ u22.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb
@ u22.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb
@ u22.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb
@ u22.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-7.pgdg22.04+1_all.deb
@ u22.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg22.04+2_all.deb
@ u22.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg22.04+1_all.deb
@ u24.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb
@ u24.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb
@ u24.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-7.pgdg24.04+1_all.deb
@ u24.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg24.04+2_all.deb
@ u24.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg24.04+1_all.deb
@ u26.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb
@ u26.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb
@ u26.x86_64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb pgdg 0.2.0 9.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-7.pgdg26.04+1_all.deb
@ u26.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg26.04+2_all.deb
@ u26.aarch64 15 postgresql-15-pgfaceting postgresql-15-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb pgdg 0.2.0 9.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgfaceting/postgresql-15-pgfaceting_0.2.0-6.pgdg26.04+1_all.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgfaceting` 扩展的 RPM 包：

```bash
pig build pkg pgfaceting         # 构建 RPM 包
```


## 安装

您可以直接安装 `pgfaceting` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgfaceting
```

```bash {tab="pig" value="pig"}
pig ext install -y pgfaceting -v 19  # PG 19
pig ext install -y pgfaceting -v 18  # PG 18
pig ext install -y pgfaceting -v 17  # PG 17
pig ext install -y pgfaceting -v 16  # PG 16
pig ext install -y pgfaceting -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgfaceting_19       # PG 19
dnf install -y pgfaceting_18       # PG 18
dnf install -y pgfaceting_17       # PG 17
dnf install -y pgfaceting_16       # PG 16
dnf install -y pgfaceting_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgfaceting   # PG 19
apt install -y postgresql-18-pgfaceting   # PG 18
apt install -y postgresql-17-pgfaceting   # PG 17
apt install -y postgresql-16-pgfaceting   # PG 16
apt install -y postgresql-15-pgfaceting   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pgfaceting" CASCADE;  -- 依赖: roaringbitmap
```




## 用法

> [pgfaceting: 使用 Roaring 位图倒排索引实现快速分面搜索](https://github.com/cybertec-postgresql/pgfaceting)

`pgfaceting` 扩展通过使用 Roaring 位图构建的倒排索引实现快速分面计数。依赖 `pg_roaringbitmap` 扩展。

```sql
CREATE EXTENSION pgfaceting;
```

### 分面类型

- **`plain_facet(column)`**：直接使用列值作为分面
- **`datetrunc_facet(column, precision)`**：按日期截断（例如按月/按年分组）
- **`bucket_facet(column, buckets)`**：将连续变量划分到预定义的区间

### 核心函数

```sql
-- 为表创建分面基础设施
SELECT pgfaceting.add_faceting_to_table(
    'products',
    'id',
    ARRAY[
        plain_facet('color'),
        plain_facet('size'),
        bucket_facet('price', ARRAY[0, 10, 50, 100, 500])
    ]
);

-- 运行维护以合并增量变更
SELECT pgfaceting.run_maintenance();

-- 合并指定表的增量数据
SELECT pgfaceting.merge_deltas('products');

-- 获取前 N 个分面值
SELECT pgfaceting.top_values('products', 10);

-- 按分面过滤条件统计结果数量
SELECT pgfaceting.count_results('products', filters);
```

### 架构

该扩展为每个被索引的表维护两张辅助表：一张存储 Roaring 位图的主分面表，将分面值映射到行 ID；另一张增量表用于在维护运行之间记录增量变更。

目前仅支持 32 位整数 ID 列。
