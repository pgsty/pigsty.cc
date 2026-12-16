---
title: "age"
linkTitle: "age"
description: "Apache AGE 图数据库扩展"
weight: 2600
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/apache/age">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">apache/age</div>
    <div class="ext-card__desc">https://github.com/apache/age</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/age-PG18-v1.8.0-rc0.tar.gz age-1.7.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">age-PG18-v1.8.0-rc0.tar.gz age-1.7.0.tar.gz</div>
    <div class="ext-card__desc">age-PG18-v1.8.0-rc0.tar.gz age-1.7.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`age`**](/ext/e/age) | `1.8.0` | <a class="ext-badge ext-badge--cate feat" href="/ext/cate/feat">FEAT</a> | <a class="ext-badge ext-badge--license apache20" href="/ext/license#apache20">Apache-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2600  | [**`age`**](/ext/e/age) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `ag_catalog` |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_liquid`](/ext/e/pg_liquid) [`onesparse`](/ext/e/onesparse) [`graph`](/ext/e/graph) [`pgrdf`](/ext/e/pgrdf) [`ltree`](/ext/e/ltree) [`sparql`](/ext/e/sparql) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PG18 RC; LOAD 'age'.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.8.0` | {{< pgvers "18,17" >}} | `age` | - |
| [**RPM**](/ext/rpm#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.8.0` | {{< pgvers "18,17,16,15" >}} | `age_$v` | - |
| [**DEB**](/ext/deb#feat) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.8.0` | {{< pgvers "18,17,16,15" >}} | `postgresql-$v-age` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 3 | AVAIL PIGSTY 1.7.0 4 | AVAIL PIGSTY 1.6.0 2 | AVAIL PIGSTY 1.6.0 2 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 3 | AVAIL PIGSTY 1.7.0 4 | AVAIL PIGSTY 1.6.0 2 | AVAIL PIGSTY 1.6.0 2 |
| el9.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 7 | AVAIL PIGSTY 1.7.0 9 | AVAIL PIGSTY 1.6.0 3 | AVAIL PIGSTY 1.6.0 3 |
| el9.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 7 | AVAIL PIGSTY 1.7.0 9 | AVAIL PIGSTY 1.6.0 3 | AVAIL PIGSTY 1.6.0 3 |
| el10.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 7 | AVAIL PIGSTY 1.7.0 9 | AVAIL PIGSTY 1.6.0 3 | AVAIL PIGSTY 1.6.0 3 |
| el10.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 7 | AVAIL PIGSTY 1.7.0 9 | AVAIL PIGSTY 1.6.0 3 | AVAIL PIGSTY 1.6.0 3 |
| d12.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 4 | AVAIL PIGSTY 1.7.0 3 | AVAIL PGDG 1.6.0 2 | AVAIL PGDG 1.8.0 3 |
| d12.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 4 | AVAIL PIGSTY 1.7.0 3 | AVAIL PGDG 1.6.0 2 | AVAIL PGDG 1.8.0 3 |
| d13.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 4 | AVAIL PIGSTY 1.7.0 3 | AVAIL PGDG 1.6.0 2 | AVAIL PGDG 1.8.0 3 |
| d13.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 4 | AVAIL PIGSTY 1.7.0 3 | AVAIL PGDG 1.6.0 2 | AVAIL PGDG 1.8.0 3 |
| u22.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 4 | AVAIL PIGSTY 1.7.0 3 | AVAIL PGDG 1.6.0 2 | AVAIL PGDG 1.8.0 3 |
| u22.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 4 | AVAIL PIGSTY 1.7.0 3 | AVAIL PGDG 1.6.0 2 | AVAIL PGDG 1.8.0 3 |
| u24.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 4 | AVAIL PIGSTY 1.7.0 3 | AVAIL PGDG 1.6.0 2 | AVAIL PGDG 1.8.0 3 |
| u24.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 4 | AVAIL PIGSTY 1.7.0 3 | AVAIL PGDG 1.6.0 2 | AVAIL PGDG 1.8.0 3 |
| u26.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 4 | AVAIL PIGSTY 1.7.0 3 | AVAIL PGDG 1.6.0 2 | AVAIL PGDG 1.8.0 3 |
| u26.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.8.0 4 | AVAIL PIGSTY 1.7.0 3 | AVAIL PGDG 1.6.0 2 | AVAIL PGDG 1.8.0 3 |
@ el8.x86_64 18 age_18 age_18-1.8.0-2PGSTY.el8.x86_64.rpm pigsty 1.8.0 859.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/age_18-1.8.0-2PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel8.10.x86_64.rpm pgdg 1.8.0 278.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/age_18-1.8.0-rc0_3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel8.10.x86_64.rpm pgdg 1.7.0 227.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/age_18-1.7.0-rc0_1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 age_18 age_18-1.8.0-2PGSTY.el8.aarch64.rpm pigsty 1.8.0 831.7KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/age_18-1.8.0-2PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel8.10.aarch64.rpm pgdg 1.8.0 257.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/age_18-1.8.0-rc0_3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel8.10.aarch64.rpm pgdg 1.7.0 209.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/age_18-1.7.0-rc0_1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 age_18 age_18-1.8.0-2PGSTY.el9.x86_64.rpm pigsty 1.8.0 860.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/age_18-1.8.0-2PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel9.9.x86_64.rpm pgdg 1.8.0 276.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/age_18-1.8.0-rc0_3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel9.8.x86_64.rpm pgdg 1.8.0 276.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/age_18-1.8.0-rc0_3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel9.7.x86_64.rpm pgdg 1.8.0 276.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/age_18-1.8.0-rc0_3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 225.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/age_18-1.7.0-rc0_1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel9.7.x86_64.rpm pgdg 1.7.0 225.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/age_18-1.7.0-rc0_1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel9.6.x86_64.rpm pgdg 1.7.0 225.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/age_18-1.7.0-rc0_1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 18 age_18 age_18-1.8.0-2PGSTY.el9.aarch64.rpm pigsty 1.8.0 845.3KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/age_18-1.8.0-2PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel9.9.aarch64.rpm pgdg 1.8.0 267.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/age_18-1.8.0-rc0_3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel9.8.aarch64.rpm pgdg 1.8.0 267.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/age_18-1.8.0-rc0_3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel9.7.aarch64.rpm pgdg 1.8.0 267.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/age_18-1.8.0-rc0_3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 216.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/age_18-1.7.0-rc0_1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel9.7.aarch64.rpm pgdg 1.7.0 216.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/age_18-1.7.0-rc0_1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel9.6.aarch64.rpm pgdg 1.7.0 216.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/age_18-1.7.0-rc0_1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 18 age_18 age_18-1.8.0-2PGSTY.el10.x86_64.rpm pigsty 1.8.0 862.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/age_18-1.8.0-2PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel10.3.x86_64.rpm pgdg 1.8.0 278.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/age_18-1.8.0-rc0_3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel10.2.x86_64.rpm pgdg 1.8.0 278.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/age_18-1.8.0-rc0_3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel10.1.x86_64.rpm pgdg 1.8.0 278.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/age_18-1.8.0-rc0_3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 227.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/age_18-1.7.0-rc0_1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel10.1.x86_64.rpm pgdg 1.7.0 227.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/age_18-1.7.0-rc0_1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel10.0.x86_64.rpm pgdg 1.7.0 228.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/age_18-1.7.0-rc0_1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 18 age_18 age_18-1.8.0-2PGSTY.el10.aarch64.rpm pigsty 1.8.0 848.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/age_18-1.8.0-2PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel10.3.aarch64.rpm pgdg 1.8.0 267.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/age_18-1.8.0-rc0_3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel10.2.aarch64.rpm pgdg 1.8.0 267.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/age_18-1.8.0-rc0_3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 age_18 age_18-1.8.0-rc0_3PGDG.rhel10.1.aarch64.rpm pgdg 1.8.0 267.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/age_18-1.8.0-rc0_3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 218.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/age_18-1.7.0-rc0_1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 218.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/age_18-1.7.0-rc0_1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 age_18 age_18-1.7.0-rc0_1PGDG.rhel10.0.aarch64.rpm pgdg 1.7.0 218.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/age_18-1.7.0-rc0_1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0-1PGSTY~bookworm_amd64.deb pigsty 1.8.0 800.0KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/a/age/postgresql-18-age_1.8.0-1PGSTY~bookworm_amd64.deb
@ d12.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg12+2_amd64.deb pgdg 1.8.0 798.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg12+1_amd64.deb pgdg 1.8.0 798.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-age postgresql-18-age_1.7.0~rc0-1.pgdg12+1_amd64.deb pgdg 1.7.0 680.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.7.0~rc0-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0-1PGSTY~bookworm_arm64.deb pigsty 1.8.0 776.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/a/age/postgresql-18-age_1.8.0-1PGSTY~bookworm_arm64.deb
@ d12.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg12+2_arm64.deb pgdg 1.8.0 774.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg12+1_arm64.deb pgdg 1.8.0 773.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-age postgresql-18-age_1.7.0~rc0-1.pgdg12+1_arm64.deb pgdg 1.7.0 661.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.7.0~rc0-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0-1PGSTY~trixie_amd64.deb pigsty 1.8.0 799.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/a/age/postgresql-18-age_1.8.0-1PGSTY~trixie_amd64.deb
@ d13.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg13+2_amd64.deb pgdg 1.8.0 798.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg13+1_amd64.deb pgdg 1.8.0 796.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-age postgresql-18-age_1.7.0~rc0-1.pgdg13+1_amd64.deb pgdg 1.7.0 682.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.7.0~rc0-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0-1PGSTY~trixie_arm64.deb pigsty 1.8.0 776.2KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/a/age/postgresql-18-age_1.8.0-1PGSTY~trixie_arm64.deb
@ d13.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg13+2_arm64.deb pgdg 1.8.0 774.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg13+1_arm64.deb pgdg 1.8.0 773.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-age postgresql-18-age_1.7.0~rc0-1.pgdg13+1_arm64.deb pgdg 1.7.0 662.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.7.0~rc0-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0-1PGSTY~jammy_amd64.deb pigsty 1.8.0 893.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/a/age/postgresql-18-age_1.8.0-1PGSTY~jammy_amd64.deb
@ u22.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg22.04+2_amd64.deb pgdg 1.8.0 826.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg22.04+1_amd64.deb pgdg 1.8.0 828.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-age postgresql-18-age_1.7.0~rc0-1.pgdg22.04+1_amd64.deb pgdg 1.7.0 702.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.7.0~rc0-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0-1PGSTY~jammy_arm64.deb pigsty 1.8.0 883.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/a/age/postgresql-18-age_1.8.0-1PGSTY~jammy_arm64.deb
@ u22.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg22.04+2_arm64.deb pgdg 1.8.0 801.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg22.04+1_arm64.deb pgdg 1.8.0 803.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-age postgresql-18-age_1.7.0~rc0-1.pgdg22.04+1_arm64.deb pgdg 1.7.0 682.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.7.0~rc0-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0-1PGSTY~noble_amd64.deb pigsty 1.8.0 850.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/a/age/postgresql-18-age_1.8.0-1PGSTY~noble_amd64.deb
@ u24.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg24.04+2_amd64.deb pgdg 1.8.0 795.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg24.04+1_amd64.deb pgdg 1.8.0 795.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-age postgresql-18-age_1.7.0~rc0-1.pgdg24.04+1_amd64.deb pgdg 1.7.0 681.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.7.0~rc0-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0-1PGSTY~noble_arm64.deb pigsty 1.8.0 839.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/a/age/postgresql-18-age_1.8.0-1PGSTY~noble_arm64.deb
@ u24.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg24.04+2_arm64.deb pgdg 1.8.0 773.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg24.04+1_arm64.deb pgdg 1.8.0 772.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-age postgresql-18-age_1.7.0~rc0-1.pgdg24.04+1_arm64.deb pgdg 1.7.0 660.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.7.0~rc0-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0-1PGSTY~resolute_amd64.deb pigsty 1.8.0 844.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/a/age/postgresql-18-age_1.8.0-1PGSTY~resolute_amd64.deb
@ u26.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg26.04+2_amd64.deb pgdg 1.8.0 795.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg26.04+1_amd64.deb pgdg 1.8.0 795.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-age postgresql-18-age_1.7.0~rc0-1.pgdg26.04+1_amd64.deb pgdg 1.7.0 680.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.7.0~rc0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0-1PGSTY~resolute_arm64.deb pigsty 1.8.0 832.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/a/age/postgresql-18-age_1.8.0-1PGSTY~resolute_arm64.deb
@ u26.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg26.04+2_arm64.deb pgdg 1.8.0 771.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-age postgresql-18-age_1.8.0~rc0-2.pgdg26.04+1_arm64.deb pgdg 1.8.0 771.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.8.0~rc0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-age postgresql-18-age_1.7.0~rc0-1.pgdg26.04+1_arm64.deb pgdg 1.7.0 656.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-18-age/postgresql-18-age_1.7.0~rc0-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 age_17 age_17-1.7.0-2PIGSTY.el8.x86_64.rpm pigsty 1.7.0 247.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/age_17-1.7.0-2PIGSTY.el8.x86_64.rpm
@ el8.x86_64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel8.10.x86_64.rpm pgdg 1.7.0 229.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/age_17-1.7.0-rc0_6PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel8.10.x86_64.rpm pgdg 1.7.0 227.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/age_17-1.7.0-rc0_1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 age_17 age_17-1.6.0-rc0_1PGDG.rhel8.10.x86_64.rpm pgdg 1.6.0 224.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/age_17-1.6.0-rc0_1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 17 age_17 age_17-1.7.0-2PIGSTY.el8.aarch64.rpm pigsty 1.7.0 229.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/age_17-1.7.0-2PIGSTY.el8.aarch64.rpm
@ el8.aarch64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel8.10.aarch64.rpm pgdg 1.7.0 211.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/age_17-1.7.0-rc0_6PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel8.10.aarch64.rpm pgdg 1.7.0 209.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/age_17-1.7.0-rc0_1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 age_17 age_17-1.6.0-rc0_1PGDG.rhel8.10.aarch64.rpm pgdg 1.6.0 207.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/age_17-1.6.0-rc0_1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 17 age_17 age_17-1.7.0-2PIGSTY.el9.x86_64.rpm pigsty 1.7.0 229.3KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/age_17-1.7.0-2PIGSTY.el9.x86_64.rpm
@ el9.x86_64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel9.9.x86_64.rpm pgdg 1.7.0 226.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/age_17-1.7.0-rc0_6PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 226.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/age_17-1.7.0-rc0_6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel9.7.x86_64.rpm pgdg 1.7.0 226.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/age_17-1.7.0-rc0_6PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel9.8.x86_64.rpm pgdg 1.7.0 225.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/age_17-1.7.0-rc0_1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel9.7.x86_64.rpm pgdg 1.7.0 225.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/age_17-1.7.0-rc0_1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel9.6.x86_64.rpm pgdg 1.7.0 225.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/age_17-1.7.0-rc0_1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 age_17 age_17-1.6.0-rc0_1PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 221.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/age_17-1.6.0-rc0_1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 age_17 age_17-1.6.0-rc0_1PGDG.rhel9.6.x86_64.rpm pgdg 1.6.0 221.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/age_17-1.6.0-rc0_1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 17 age_17 age_17-1.7.0-2PIGSTY.el9.aarch64.rpm pigsty 1.7.0 220.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/age_17-1.7.0-2PIGSTY.el9.aarch64.rpm
@ el9.aarch64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel9.9.aarch64.rpm pgdg 1.7.0 217.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/age_17-1.7.0-rc0_6PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 217.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/age_17-1.7.0-rc0_6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel9.7.aarch64.rpm pgdg 1.7.0 217.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/age_17-1.7.0-rc0_6PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel9.8.aarch64.rpm pgdg 1.7.0 216.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/age_17-1.7.0-rc0_1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel9.7.aarch64.rpm pgdg 1.7.0 216.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/age_17-1.7.0-rc0_1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel9.6.aarch64.rpm pgdg 1.7.0 216.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/age_17-1.7.0-rc0_1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 age_17 age_17-1.6.0-rc0_1PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 212.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/age_17-1.6.0-rc0_1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 age_17 age_17-1.6.0-rc0_1PGDG.rhel9.6.aarch64.rpm pgdg 1.6.0 212.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/age_17-1.6.0-rc0_1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 17 age_17 age_17-1.7.0-2PIGSTY.el10.x86_64.rpm pigsty 1.7.0 231.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/age_17-1.7.0-2PIGSTY.el10.x86_64.rpm
@ el10.x86_64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel10.3.x86_64.rpm pgdg 1.7.0 230.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/age_17-1.7.0-rc0_6PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 230.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/age_17-1.7.0-rc0_6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel10.1.x86_64.rpm pgdg 1.7.0 230.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/age_17-1.7.0-rc0_6PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel10.2.x86_64.rpm pgdg 1.7.0 227.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/age_17-1.7.0-rc0_1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel10.1.x86_64.rpm pgdg 1.7.0 227.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/age_17-1.7.0-rc0_1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel10.0.x86_64.rpm pgdg 1.7.0 228.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/age_17-1.7.0-rc0_1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 age_17 age_17-1.6.0-rc0_1PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 224.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/age_17-1.6.0-rc0_1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 age_17 age_17-1.6.0-rc0_1PGDG.rhel10.0.x86_64.rpm pgdg 1.6.0 224.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/age_17-1.6.0-rc0_1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 17 age_17 age_17-1.7.0-2PIGSTY.el10.aarch64.rpm pigsty 1.7.0 222.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/age_17-1.7.0-2PIGSTY.el10.aarch64.rpm
@ el10.aarch64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel10.3.aarch64.rpm pgdg 1.7.0 220.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/age_17-1.7.0-rc0_6PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 220.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/age_17-1.7.0-rc0_6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 age_17 age_17-1.7.0-rc0_6PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 220.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/age_17-1.7.0-rc0_6PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel10.2.aarch64.rpm pgdg 1.7.0 218.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/age_17-1.7.0-rc0_1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel10.1.aarch64.rpm pgdg 1.7.0 218.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/age_17-1.7.0-rc0_1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 age_17 age_17-1.7.0-rc0_1PGDG.rhel10.0.aarch64.rpm pgdg 1.7.0 218.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/age_17-1.7.0-rc0_1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 age_17 age_17-1.6.0-rc0_1PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 214.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/age_17-1.6.0-rc0_1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 age_17 age_17-1.6.0-rc0_1PGDG.rhel10.0.aarch64.rpm pgdg 1.6.0 214.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/age_17-1.6.0-rc0_1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0-1PGSTY~bookworm_amd64.deb pigsty 1.7.0 684.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/a/age/postgresql-17-age_1.7.0-1PGSTY~bookworm_amd64.deb
@ d12.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg12+2_amd64.deb pgdg 1.7.0 680.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg12+1_amd64.deb pgdg 1.7.0 680.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0-1PGSTY~bookworm_arm64.deb pigsty 1.7.0 663.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/a/age/postgresql-17-age_1.7.0-1PGSTY~bookworm_arm64.deb
@ d12.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg12+2_arm64.deb pgdg 1.7.0 659.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg12+1_arm64.deb pgdg 1.7.0 660.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0-1PGSTY~trixie_amd64.deb pigsty 1.7.0 684.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/a/age/postgresql-17-age_1.7.0-1PGSTY~trixie_amd64.deb
@ d13.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg13+2_amd64.deb pgdg 1.7.0 681.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg13+1_amd64.deb pgdg 1.7.0 681.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0-1PGSTY~trixie_arm64.deb pigsty 1.7.0 664.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/a/age/postgresql-17-age_1.7.0-1PGSTY~trixie_arm64.deb
@ d13.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg13+2_arm64.deb pgdg 1.7.0 662.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg13+1_arm64.deb pgdg 1.7.0 661.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0-1PGSTY~jammy_amd64.deb pigsty 1.7.0 862.4KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/a/age/postgresql-17-age_1.7.0-1PGSTY~jammy_amd64.deb
@ u22.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg22.04+2_amd64.deb pgdg 1.7.0 798.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg22.04+1_amd64.deb pgdg 1.7.0 800.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0-1PGSTY~jammy_arm64.deb pigsty 1.7.0 850.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/a/age/postgresql-17-age_1.7.0-1PGSTY~jammy_arm64.deb
@ u22.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg22.04+2_arm64.deb pgdg 1.7.0 778.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg22.04+1_arm64.deb pgdg 1.7.0 778.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0-1PGSTY~noble_amd64.deb pigsty 1.7.0 729.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/a/age/postgresql-17-age_1.7.0-1PGSTY~noble_amd64.deb
@ u24.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg24.04+2_amd64.deb pgdg 1.7.0 680.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg24.04+1_amd64.deb pgdg 1.7.0 680.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0-1PGSTY~noble_arm64.deb pigsty 1.7.0 717.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/a/age/postgresql-17-age_1.7.0-1PGSTY~noble_arm64.deb
@ u24.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg24.04+2_arm64.deb pgdg 1.7.0 661.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg24.04+1_arm64.deb pgdg 1.7.0 660.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0-1PGSTY~resolute_amd64.deb pigsty 1.7.0 722.7KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/a/age/postgresql-17-age_1.7.0-1PGSTY~resolute_amd64.deb
@ u26.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg26.04+2_amd64.deb pgdg 1.7.0 680.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg26.04+1_amd64.deb pgdg 1.7.0 679.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0-1PGSTY~resolute_arm64.deb pigsty 1.7.0 710.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/a/age/postgresql-17-age_1.7.0-1PGSTY~resolute_arm64.deb
@ u26.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg26.04+2_arm64.deb pgdg 1.7.0 656.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-age postgresql-17-age_1.7.0~rc0-1.pgdg26.04+1_arm64.deb pgdg 1.7.0 655.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-17-age/postgresql-17-age_1.7.0~rc0-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 age_16 age_16-1.6.0-2PIGSTY.el8.x86_64.rpm pigsty 1.6.0 246.7KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/age_16-1.6.0-2PIGSTY.el8.x86_64.rpm
@ el8.x86_64 16 age_16 age_16-1.6.0-rc0_1PGDG.rhel8.10.x86_64.rpm pgdg 1.6.0 225.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/age_16-1.6.0-rc0_1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 16 age_16 age_16-1.6.0-2PIGSTY.el8.aarch64.rpm pigsty 1.6.0 229.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/age_16-1.6.0-2PIGSTY.el8.aarch64.rpm
@ el8.aarch64 16 age_16 age_16-1.6.0-rc0_1PGDG.rhel8.10.aarch64.rpm pgdg 1.6.0 208.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/age_16-1.6.0-rc0_1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 16 age_16 age_16-1.6.0-2PIGSTY.el9.x86_64.rpm pigsty 1.6.0 227.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/age_16-1.6.0-2PIGSTY.el9.x86_64.rpm
@ el9.x86_64 16 age_16 age_16-1.6.0-rc0_1PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 223.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/age_16-1.6.0-rc0_1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 age_16 age_16-1.6.0-rc0_1PGDG.rhel9.6.x86_64.rpm pgdg 1.6.0 223.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/age_16-1.6.0-rc0_1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 16 age_16 age_16-1.6.0-2PIGSTY.el9.aarch64.rpm pigsty 1.6.0 219.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/age_16-1.6.0-2PIGSTY.el9.aarch64.rpm
@ el9.aarch64 16 age_16 age_16-1.6.0-rc0_1PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 213.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/age_16-1.6.0-rc0_1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 age_16 age_16-1.6.0-rc0_1PGDG.rhel9.6.aarch64.rpm pgdg 1.6.0 213.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/age_16-1.6.0-rc0_1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 16 age_16 age_16-1.6.0-2PIGSTY.el10.x86_64.rpm pigsty 1.6.0 230.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/age_16-1.6.0-2PIGSTY.el10.x86_64.rpm
@ el10.x86_64 16 age_16 age_16-1.6.0-rc0_1PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 226.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/age_16-1.6.0-rc0_1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 age_16 age_16-1.6.0-rc0_1PGDG.rhel10.0.x86_64.rpm pgdg 1.6.0 226.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/age_16-1.6.0-rc0_1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 16 age_16 age_16-1.6.0-2PIGSTY.el10.aarch64.rpm pigsty 1.6.0 219.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/age_16-1.6.0-2PIGSTY.el10.aarch64.rpm
@ el10.aarch64 16 age_16 age_16-1.6.0-rc0_1PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 215.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/age_16-1.6.0-rc0_1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 age_16 age_16-1.6.0-rc0_1PGDG.rhel10.0.aarch64.rpm pgdg 1.6.0 215.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/age_16-1.6.0-rc0_1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg12+2_amd64.deb pgdg 1.6.0 678.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg12+1_amd64.deb pgdg 1.6.0 680.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg12+2_arm64.deb pgdg 1.6.0 658.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg12+1_arm64.deb pgdg 1.6.0 657.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg13+2_amd64.deb pgdg 1.6.0 679.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg13+1_amd64.deb pgdg 1.6.0 678.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg13+2_arm64.deb pgdg 1.6.0 659.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg13+1_arm64.deb pgdg 1.6.0 658.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg22.04+2_amd64.deb pgdg 1.6.0 790.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg22.04+1_amd64.deb pgdg 1.6.0 789.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg22.04+2_arm64.deb pgdg 1.6.0 768.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg22.04+1_arm64.deb pgdg 1.6.0 769.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg24.04+2_amd64.deb pgdg 1.6.0 677.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg24.04+1_amd64.deb pgdg 1.6.0 677.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg24.04+2_arm64.deb pgdg 1.6.0 657.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg24.04+1_arm64.deb pgdg 1.6.0 656.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg26.04+2_amd64.deb pgdg 1.6.0 676.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg26.04+1_amd64.deb pgdg 1.6.0 674.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg26.04+2_arm64.deb pgdg 1.6.0 653.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-age postgresql-16-age_1.6.0~rc0-2.pgdg26.04+1_arm64.deb pgdg 1.6.0 654.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-16-age/postgresql-16-age_1.6.0~rc0-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 age_15 age_15-1.6.0-2PIGSTY.el8.x86_64.rpm pigsty 1.6.0 251.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/age_15-1.6.0-2PIGSTY.el8.x86_64.rpm
@ el8.x86_64 15 age_15 age_15-1.6.0-rc0_1PGDG.rhel8.10.x86_64.rpm pgdg 1.6.0 229.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/age_15-1.6.0-rc0_1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 15 age_15 age_15-1.6.0-2PIGSTY.el8.aarch64.rpm pigsty 1.6.0 233.2KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/age_15-1.6.0-2PIGSTY.el8.aarch64.rpm
@ el8.aarch64 15 age_15 age_15-1.6.0-rc0_1PGDG.rhel8.10.aarch64.rpm pgdg 1.6.0 211.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/age_15-1.6.0-rc0_1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 15 age_15 age_15-1.6.0-2PIGSTY.el9.x86_64.rpm pigsty 1.6.0 233.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/age_15-1.6.0-2PIGSTY.el9.x86_64.rpm
@ el9.x86_64 15 age_15 age_15-1.6.0-rc0_1PGDG.rhel9.7.x86_64.rpm pgdg 1.6.0 228.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/age_15-1.6.0-rc0_1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 age_15 age_15-1.6.0-rc0_1PGDG.rhel9.6.x86_64.rpm pgdg 1.6.0 228.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/age_15-1.6.0-rc0_1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 15 age_15 age_15-1.6.0-2PIGSTY.el9.aarch64.rpm pigsty 1.6.0 224.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/age_15-1.6.0-2PIGSTY.el9.aarch64.rpm
@ el9.aarch64 15 age_15 age_15-1.6.0-rc0_1PGDG.rhel9.7.aarch64.rpm pgdg 1.6.0 218.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/age_15-1.6.0-rc0_1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 age_15 age_15-1.6.0-rc0_1PGDG.rhel9.6.aarch64.rpm pgdg 1.6.0 218.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/age_15-1.6.0-rc0_1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 15 age_15 age_15-1.6.0-2PIGSTY.el10.x86_64.rpm pigsty 1.6.0 236.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/age_15-1.6.0-2PIGSTY.el10.x86_64.rpm
@ el10.x86_64 15 age_15 age_15-1.6.0-rc0_1PGDG.rhel10.1.x86_64.rpm pgdg 1.6.0 231.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/age_15-1.6.0-rc0_1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 age_15 age_15-1.6.0-rc0_1PGDG.rhel10.0.x86_64.rpm pgdg 1.6.0 231.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/age_15-1.6.0-rc0_1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 15 age_15 age_15-1.6.0-2PIGSTY.el10.aarch64.rpm pigsty 1.6.0 227.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/age_15-1.6.0-2PIGSTY.el10.aarch64.rpm
@ el10.aarch64 15 age_15 age_15-1.6.0-rc0_1PGDG.rhel10.1.aarch64.rpm pgdg 1.6.0 221.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/age_15-1.6.0-rc0_1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 age_15 age_15-1.6.0-rc0_1PGDG.rhel10.0.aarch64.rpm pgdg 1.6.0 221.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/age_15-1.6.0-rc0_1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg12+2_amd64.deb pgdg 1.8.0 804.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg12+1_amd64.deb pgdg 1.8.0 807.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-age postgresql-15-age_1.6.0~rc0-1.pgdg12+1_amd64.deb pgdg 1.6.0 680.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.6.0~rc0-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg12+2_arm64.deb pgdg 1.8.0 780.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg12+1_arm64.deb pgdg 1.8.0 781.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-age postgresql-15-age_1.6.0~rc0-1.pgdg12+1_arm64.deb pgdg 1.6.0 660.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.6.0~rc0-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg13+2_amd64.deb pgdg 1.8.0 804.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg13+1_amd64.deb pgdg 1.8.0 807.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-age postgresql-15-age_1.6.0~rc0-1.pgdg13+1_amd64.deb pgdg 1.6.0 681.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.6.0~rc0-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg13+2_arm64.deb pgdg 1.8.0 781.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg13+1_arm64.deb pgdg 1.8.0 783.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-age postgresql-15-age_1.6.0~rc0-1.pgdg13+1_arm64.deb pgdg 1.6.0 663.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.6.0~rc0-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg22.04+2_amd64.deb pgdg 1.8.0 935.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg22.04+1_amd64.deb pgdg 1.8.0 936.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-age postgresql-15-age_1.6.0~rc0-1.pgdg22.04+1_amd64.deb pgdg 1.6.0 792.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.6.0~rc0-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg22.04+2_arm64.deb pgdg 1.8.0 910.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg22.04+1_arm64.deb pgdg 1.8.0 911.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-age postgresql-15-age_1.6.0~rc0-1.pgdg22.04+1_arm64.deb pgdg 1.6.0 771.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.6.0~rc0-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg24.04+2_amd64.deb pgdg 1.8.0 803.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg24.04+1_amd64.deb pgdg 1.8.0 806.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-age postgresql-15-age_1.6.0~rc0-1.pgdg24.04+1_amd64.deb pgdg 1.6.0 679.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.6.0~rc0-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg24.04+2_arm64.deb pgdg 1.8.0 782.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg24.04+1_arm64.deb pgdg 1.8.0 784.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-age postgresql-15-age_1.6.0~rc0-1.pgdg24.04+1_arm64.deb pgdg 1.6.0 661.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.6.0~rc0-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg26.04+2_amd64.deb pgdg 1.8.0 803.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg26.04+1_amd64.deb pgdg 1.8.0 805.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-age postgresql-15-age_1.6.0~rc0-1.pgdg26.04+1_amd64.deb pgdg 1.6.0 679.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.6.0~rc0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg26.04+2_arm64.deb pgdg 1.8.0 780.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-age postgresql-15-age_1.8.0~rc0-1.pgdg26.04+1_arm64.deb pgdg 1.8.0 781.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.8.0~rc0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-age postgresql-15-age_1.6.0~rc0-1.pgdg26.04+1_arm64.deb pgdg 1.6.0 658.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-15-age/postgresql-15-age_1.6.0~rc0-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `age` 扩展的 RPM / DEB 包：

```bash
pig build pkg age         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `age` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install age
```

```bash {tab="pig" value="pig"}
pig ext install -y age -v 18  # PG 18
pig ext install -y age -v 17  # PG 17
pig ext install -y age -v 16  # PG 16
pig ext install -y age -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y age_18       # PG 18
dnf install -y age_17       # PG 17
dnf install -y age_16       # PG 16
dnf install -y age_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-18-age   # PG 18
apt install -y postgresql-17-age   # PG 17
apt install -y postgresql-16-age   # PG 16
apt install -y postgresql-15-age   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'age'
```


**创建扩展**：

```sql
CREATE EXTENSION "age";
```

## 用法

来源：

- [Apache AGE repository](https://github.com/apache/age)
- [Apache AGE downloads by PostgreSQL version](https://age.apache.org/download/)
- [PG17 v1.7.0 branch](https://github.com/apache/age/tree/PG17/v1.7.0-rc0)
- [PG18 v1.7.0 branch](https://github.com/apache/age/tree/PG18/v1.7.0-rc0)
- [Azure PostgreSQL 19 extension list](https://learn.microsoft.com/en-us/azure/postgresql/extensions/concepts-extensions-by-engine?pivots=postgresql-19)

Apache AGE 为 PostgreSQL 带来了图数据库能力，使用 openCypher 查询语言。它支持 SQL 与 Cypher 的混合查询、顶点和边上的属性索引，以及多图查询。

每个会话需要加载扩展：

```sql
CREATE EXTENSION age;
LOAD 'age';
SET search_path = ag_catalog, "$user", public;
```

### 图操作

创建图：

```sql
SELECT create_graph('my_graph');
```

创建顶点：

```sql
SELECT * FROM cypher('my_graph', $$
    CREATE (:Person {name: 'Alice', age: 30})
$$) AS (v agtype);

SELECT * FROM cypher('my_graph', $$
    CREATE (:Person {name: 'Bob', age: 25})
$$) AS (v agtype);
```

创建边：

```sql
SELECT * FROM cypher('my_graph', $$
    MATCH (a:Person), (b:Person)
    WHERE a.name = 'Alice' AND b.name = 'Bob'
    CREATE (a)-[e:KNOWS {since: 2020}]->(b)
    RETURN e
$$) AS (e agtype);
```

查询图：

```sql
SELECT * FROM cypher('my_graph', $$
    MATCH (v)-[r]-(v2)
    RETURN v, r, v2
$$) AS (v agtype, r agtype, v2 agtype);
```

### Cypher 查询功能

AGE 支持标准 Cypher 子句，包括 `MATCH`、`CREATE`、`SET`、`DELETE`、`RETURN`、`WITH`、`WHERE`、`ORDER BY`、`SKIP` 和 `LIMIT`。数据使用 `agtype` 数据类型存储，它扩展了 JSON，增加了顶点、边和路径等图特有类型。

可变长度路径模式匹配：

```sql
SELECT * FROM cypher('my_graph', $$
    MATCH (a:Person)-[:KNOWS*1..3]->(b:Person)
    RETURN a.name, b.name
$$) AS (source agtype, target agtype);
```

混合 SQL/Cypher 查询允许将图查询结果与关系表进行关联：

```sql
SELECT t.*, c.* FROM my_table t
JOIN cypher('my_graph', $$
    MATCH (n:Person) RETURN n.name, id(n)
$$) AS c(name agtype, id agtype)
ON t.graph_id = c.id;
```

### PostgreSQL 版本与云厂商支持

Apache 按 PostgreSQL 主版本分别发布 AGE，下载页列出了 PostgreSQL 11–18 的历史版本。不同主版本对应的 AGE 版本可能不同。PGSTY 和 PGDG 的软件包合计覆盖 PostgreSQL 15–18。

Azure 的 PostgreSQL 19 列表提供 `age` 1.8.1，并要求将其库加入 `shared_preload_libraries`。这证明的是 Azure 环境的 PostgreSQL 19 可用性，不代表该主版本已有上游或 Pigsty 软件包。Azure 环境应遵循厂商的扩展允许列表、预加载与重启流程；自建 PostgreSQL 则应选择匹配的上游分支和软件包，上述会话使用流程另行适用。
