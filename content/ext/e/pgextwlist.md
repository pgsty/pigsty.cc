---
title: "pgextwlist"
linkTitle: "pgextwlist"
description: "PostgreSQL扩展白名单功能"
weight: 7390
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/dimitri/pgextwlist">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">dimitri/pgextwlist</div>
    <div class="ext-card__desc">https://github.com/dimitri/pgextwlist</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgextwlist-1.20.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgextwlist-1.20.tar.gz</div>
    <div class="ext-card__desc">pgextwlist-1.20.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgextwlist`**](/ext/e/pgextwlist) | `1.20` | <a class="ext-badge ext-badge--cate sec" href="/ext/cate/sec">SEC</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 7390  | [**`pgextwlist`**](/ext/e/pgextwlist) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_command_fw`](/ext/e/pg_command_fw) [`supautils`](/ext/e/supautils) [`block_copy_command`](/ext/e/block_copy_command) [`pg_kpart`](/ext/e/pg_kpart) [`noset`](/ext/e/noset) [`sepgsql`](/ext/e/sepgsql) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#sec) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.20` | {{< pgvers "19,18,17,16,15" >}} | `pgextwlist` | - |
| [**RPM**](/ext/rpm#sec) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.20` | {{< pgvers "19,18,17,16,15" >}} | `pgextwlist_$v` | - |
| [**DEB**](/ext/deb#sec) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.20` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pgextwlist` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 |
| el9.x86_64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 8 | AVAIL PGDG 1.20 8 | AVAIL PGDG 1.20 8 | AVAIL PGDG 1.20 8 |
| el9.aarch64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 8 | AVAIL PGDG 1.20 8 | AVAIL PGDG 1.20 8 | AVAIL PGDG 1.20 8 |
| el10.x86_64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 8 | AVAIL PGDG 1.20 8 | AVAIL PGDG 1.20 8 | AVAIL PGDG 1.20 8 |
| el10.aarch64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 8 | AVAIL PGDG 1.20 8 | AVAIL PGDG 1.20 8 | AVAIL PGDG 1.20 8 |
| d12.x86_64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 |
| d12.aarch64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 |
| d13.x86_64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 |
| d13.aarch64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 |
| u22.x86_64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 |
| u22.aarch64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 |
| u24.x86_64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 |
| u24.aarch64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 |
| u26.x86_64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 |
| u26.aarch64 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 | AVAIL PGDG 1.20 3 |
@ el9.x86_64 19 pgextwlist_19 pgextwlist_19-1.20-5PGDG.rhel9.9.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgextwlist_19-1.20-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pgextwlist_19 pgextwlist_19-1.20-5PGDG.rhel9.8.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgextwlist_19-1.20-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pgextwlist_19 pgextwlist_19-1.20-5PGDG.rhel9.7.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pgextwlist_19-1.20-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pgextwlist_19 pgextwlist_19-1.20-5PGDG.rhel9.9.aarch64.rpm pgdg 1.20 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgextwlist_19-1.20-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pgextwlist_19 pgextwlist_19-1.20-5PGDG.rhel9.8.aarch64.rpm pgdg 1.20 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgextwlist_19-1.20-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pgextwlist_19 pgextwlist_19-1.20-5PGDG.rhel9.7.aarch64.rpm pgdg 1.20 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pgextwlist_19-1.20-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pgextwlist_19 pgextwlist_19-1.20-5PGDG.rhel10.3.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgextwlist_19-1.20-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pgextwlist_19 pgextwlist_19-1.20-5PGDG.rhel10.2.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgextwlist_19-1.20-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pgextwlist_19 pgextwlist_19-1.20-5PGDG.rhel10.1.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pgextwlist_19-1.20-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pgextwlist_19 pgextwlist_19-1.20-5PGDG.rhel10.3.aarch64.rpm pgdg 1.20 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgextwlist_19-1.20-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pgextwlist_19 pgextwlist_19-1.20-5PGDG.rhel10.2.aarch64.rpm pgdg 1.20 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgextwlist_19-1.20-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pgextwlist_19 pgextwlist_19-1.20-5PGDG.rhel10.1.aarch64.rpm pgdg 1.20 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pgextwlist_19-1.20-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-2.pgdg12+1_amd64.deb pgdg 1.20 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg12+3_amd64.deb pgdg 1.20 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg12+3_amd64.deb
@ d12.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg12+2_amd64.deb pgdg 1.20 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-2.pgdg12+1_arm64.deb pgdg 1.20 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg12+3_arm64.deb pgdg 1.20 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg12+3_arm64.deb
@ d12.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg12+2_arm64.deb pgdg 1.20 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-2.pgdg13+1_amd64.deb pgdg 1.20 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg13+3_amd64.deb pgdg 1.20 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg13+3_amd64.deb
@ d13.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg13+2_amd64.deb pgdg 1.20 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-2.pgdg13+1_arm64.deb pgdg 1.20 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg13+3_arm64.deb pgdg 1.20 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg13+3_arm64.deb
@ d13.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg13+2_arm64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-2.pgdg22.04+1_amd64.deb pgdg 1.20 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg22.04+3_amd64.deb pgdg 1.20 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg22.04+2_amd64.deb pgdg 1.20 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-2.pgdg22.04+1_arm64.deb pgdg 1.20 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg22.04+3_arm64.deb pgdg 1.20 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg22.04+2_arm64.deb pgdg 1.20 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-2.pgdg24.04+1_amd64.deb pgdg 1.20 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg24.04+3_amd64.deb pgdg 1.20 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg24.04+2_amd64.deb pgdg 1.20 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-2.pgdg24.04+1_arm64.deb pgdg 1.20 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg24.04+3_arm64.deb pgdg 1.20 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg24.04+2_arm64.deb pgdg 1.20 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-2.pgdg26.04+1_amd64.deb pgdg 1.20 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg26.04+3_amd64.deb pgdg 1.20 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg26.04+2_amd64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-2.pgdg26.04+1_arm64.deb pgdg 1.20 33.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg26.04+3_arm64.deb pgdg 1.20 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 19 postgresql-19-pgextwlist postgresql-19-pgextwlist_1.20-1.pgdg26.04+2_arm64.deb pgdg 1.20 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-19-pgextwlist_1.20-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel8.10.x86_64.rpm pgdg 1.20 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgextwlist_18-1.20-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgextwlist_18 pgextwlist_18-1.20-1PGDG.rhel8.10.x86_64.rpm pgdg 1.20 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgextwlist_18-1.20-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel8.10.x86_64.rpm pgdg 1.19 20.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pgextwlist_18-1.19-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel8.10.aarch64.rpm pgdg 1.20 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgextwlist_18-1.20-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgextwlist_18 pgextwlist_18-1.20-1PGDG.rhel8.10.aarch64.rpm pgdg 1.20 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgextwlist_18-1.20-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel8.10.aarch64.rpm pgdg 1.19 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pgextwlist_18-1.19-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel9.9.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgextwlist_18-1.20-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel9.8.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgextwlist_18-1.20-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel9.7.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgextwlist_18-1.20-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgextwlist_18 pgextwlist_18-1.20-1PGDG.rhel9.8.x86_64.rpm pgdg 1.20 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgextwlist_18-1.20-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgextwlist_18 pgextwlist_18-1.20-1PGDG.rhel9.7.x86_64.rpm pgdg 1.20 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgextwlist_18-1.20-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel9.8.x86_64.rpm pgdg 1.19 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgextwlist_18-1.19-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel9.7.x86_64.rpm pgdg 1.19 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgextwlist_18-1.19-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel9.6.x86_64.rpm pgdg 1.19 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pgextwlist_18-1.19-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel9.9.aarch64.rpm pgdg 1.20 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgextwlist_18-1.20-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel9.8.aarch64.rpm pgdg 1.20 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgextwlist_18-1.20-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel9.7.aarch64.rpm pgdg 1.20 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgextwlist_18-1.20-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgextwlist_18 pgextwlist_18-1.20-1PGDG.rhel9.8.aarch64.rpm pgdg 1.20 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgextwlist_18-1.20-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgextwlist_18 pgextwlist_18-1.20-1PGDG.rhel9.7.aarch64.rpm pgdg 1.20 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgextwlist_18-1.20-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel9.8.aarch64.rpm pgdg 1.19 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgextwlist_18-1.19-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel9.7.aarch64.rpm pgdg 1.19 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgextwlist_18-1.19-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel9.6.aarch64.rpm pgdg 1.19 20.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pgextwlist_18-1.19-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel10.3.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgextwlist_18-1.20-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel10.2.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgextwlist_18-1.20-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel10.1.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgextwlist_18-1.20-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgextwlist_18 pgextwlist_18-1.20-1PGDG.rhel10.2.x86_64.rpm pgdg 1.20 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgextwlist_18-1.20-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgextwlist_18 pgextwlist_18-1.20-1PGDG.rhel10.1.x86_64.rpm pgdg 1.20 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgextwlist_18-1.20-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel10.2.x86_64.rpm pgdg 1.19 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgextwlist_18-1.19-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel10.1.x86_64.rpm pgdg 1.19 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgextwlist_18-1.19-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel10.0.x86_64.rpm pgdg 1.19 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pgextwlist_18-1.19-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel10.3.aarch64.rpm pgdg 1.20 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgextwlist_18-1.20-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel10.2.aarch64.rpm pgdg 1.20 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgextwlist_18-1.20-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgextwlist_18 pgextwlist_18-1.20-5PGDG.rhel10.1.aarch64.rpm pgdg 1.20 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgextwlist_18-1.20-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgextwlist_18 pgextwlist_18-1.20-1PGDG.rhel10.2.aarch64.rpm pgdg 1.20 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgextwlist_18-1.20-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgextwlist_18 pgextwlist_18-1.20-1PGDG.rhel10.1.aarch64.rpm pgdg 1.20 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgextwlist_18-1.20-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel10.2.aarch64.rpm pgdg 1.19 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgextwlist_18-1.19-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel10.1.aarch64.rpm pgdg 1.19 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgextwlist_18-1.19-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pgextwlist_18 pgextwlist_18-1.19-1PGDG.rhel10.0.aarch64.rpm pgdg 1.19 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pgextwlist_18-1.19-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-2.pgdg12+1_amd64.deb pgdg 1.20 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg12+3_amd64.deb pgdg 1.20 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg12+3_amd64.deb
@ d12.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg12+2_amd64.deb pgdg 1.20 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-2.pgdg12+1_arm64.deb pgdg 1.20 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg12+3_arm64.deb pgdg 1.20 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg12+3_arm64.deb
@ d12.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg12+2_arm64.deb pgdg 1.20 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-2.pgdg13+1_amd64.deb pgdg 1.20 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg13+3_amd64.deb pgdg 1.20 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg13+3_amd64.deb
@ d13.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg13+2_amd64.deb pgdg 1.20 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-2.pgdg13+1_arm64.deb pgdg 1.20 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg13+3_arm64.deb pgdg 1.20 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg13+3_arm64.deb
@ d13.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg13+2_arm64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-2.pgdg22.04+1_amd64.deb pgdg 1.20 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg22.04+3_amd64.deb pgdg 1.20 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg22.04+2_amd64.deb pgdg 1.20 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-2.pgdg22.04+1_arm64.deb pgdg 1.20 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg22.04+3_arm64.deb pgdg 1.20 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg22.04+2_arm64.deb pgdg 1.20 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-2.pgdg24.04+1_amd64.deb pgdg 1.20 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg24.04+3_amd64.deb pgdg 1.20 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg24.04+2_amd64.deb pgdg 1.20 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-2.pgdg24.04+1_arm64.deb pgdg 1.20 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg24.04+3_arm64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg24.04+2_arm64.deb pgdg 1.20 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-2.pgdg26.04+1_amd64.deb pgdg 1.20 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg26.04+3_amd64.deb pgdg 1.20 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg26.04+2_amd64.deb pgdg 1.20 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-2.pgdg26.04+1_arm64.deb pgdg 1.20 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg26.04+3_arm64.deb pgdg 1.20 33.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 18 postgresql-18-pgextwlist postgresql-18-pgextwlist_1.20-1.pgdg26.04+2_arm64.deb pgdg 1.20 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-18-pgextwlist_1.20-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel8.10.x86_64.rpm pgdg 1.20 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgextwlist_17-1.20-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgextwlist_17 pgextwlist_17-1.20-1PGDG.rhel8.10.x86_64.rpm pgdg 1.20 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgextwlist_17-1.20-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel8.10.x86_64.rpm pgdg 1.19 20.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pgextwlist_17-1.19-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel8.10.aarch64.rpm pgdg 1.20 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgextwlist_17-1.20-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgextwlist_17 pgextwlist_17-1.20-1PGDG.rhel8.10.aarch64.rpm pgdg 1.20 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgextwlist_17-1.20-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel8.10.aarch64.rpm pgdg 1.19 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pgextwlist_17-1.19-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel9.9.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgextwlist_17-1.20-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel9.8.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgextwlist_17-1.20-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel9.7.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgextwlist_17-1.20-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgextwlist_17 pgextwlist_17-1.20-1PGDG.rhel9.8.x86_64.rpm pgdg 1.20 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgextwlist_17-1.20-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgextwlist_17 pgextwlist_17-1.20-1PGDG.rhel9.7.x86_64.rpm pgdg 1.20 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgextwlist_17-1.20-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel9.8.x86_64.rpm pgdg 1.19 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgextwlist_17-1.19-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel9.7.x86_64.rpm pgdg 1.19 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgextwlist_17-1.19-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel9.6.x86_64.rpm pgdg 1.19 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pgextwlist_17-1.19-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel9.9.aarch64.rpm pgdg 1.20 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgextwlist_17-1.20-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel9.8.aarch64.rpm pgdg 1.20 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgextwlist_17-1.20-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel9.7.aarch64.rpm pgdg 1.20 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgextwlist_17-1.20-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgextwlist_17 pgextwlist_17-1.20-1PGDG.rhel9.8.aarch64.rpm pgdg 1.20 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgextwlist_17-1.20-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgextwlist_17 pgextwlist_17-1.20-1PGDG.rhel9.7.aarch64.rpm pgdg 1.20 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgextwlist_17-1.20-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel9.8.aarch64.rpm pgdg 1.19 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgextwlist_17-1.19-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel9.7.aarch64.rpm pgdg 1.19 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgextwlist_17-1.19-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel9.6.aarch64.rpm pgdg 1.19 20.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pgextwlist_17-1.19-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel10.3.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgextwlist_17-1.20-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel10.2.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgextwlist_17-1.20-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel10.1.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgextwlist_17-1.20-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgextwlist_17 pgextwlist_17-1.20-1PGDG.rhel10.2.x86_64.rpm pgdg 1.20 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgextwlist_17-1.20-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgextwlist_17 pgextwlist_17-1.20-1PGDG.rhel10.1.x86_64.rpm pgdg 1.20 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgextwlist_17-1.20-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel10.2.x86_64.rpm pgdg 1.19 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgextwlist_17-1.19-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel10.1.x86_64.rpm pgdg 1.19 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgextwlist_17-1.19-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel10.0.x86_64.rpm pgdg 1.19 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pgextwlist_17-1.19-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel10.3.aarch64.rpm pgdg 1.20 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgextwlist_17-1.20-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel10.2.aarch64.rpm pgdg 1.20 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgextwlist_17-1.20-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgextwlist_17 pgextwlist_17-1.20-5PGDG.rhel10.1.aarch64.rpm pgdg 1.20 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgextwlist_17-1.20-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgextwlist_17 pgextwlist_17-1.20-1PGDG.rhel10.2.aarch64.rpm pgdg 1.20 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgextwlist_17-1.20-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgextwlist_17 pgextwlist_17-1.20-1PGDG.rhel10.1.aarch64.rpm pgdg 1.20 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgextwlist_17-1.20-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel10.2.aarch64.rpm pgdg 1.19 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgextwlist_17-1.19-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel10.1.aarch64.rpm pgdg 1.19 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgextwlist_17-1.19-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pgextwlist_17 pgextwlist_17-1.19-1PGDG.rhel10.0.aarch64.rpm pgdg 1.19 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pgextwlist_17-1.19-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-2.pgdg12+1_amd64.deb pgdg 1.20 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg12+3_amd64.deb pgdg 1.20 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg12+3_amd64.deb
@ d12.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg12+2_amd64.deb pgdg 1.20 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-2.pgdg12+1_arm64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg12+3_arm64.deb pgdg 1.20 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg12+3_arm64.deb
@ d12.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg12+2_arm64.deb pgdg 1.20 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-2.pgdg13+1_amd64.deb pgdg 1.20 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg13+3_amd64.deb pgdg 1.20 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg13+3_amd64.deb
@ d13.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg13+2_amd64.deb pgdg 1.20 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-2.pgdg13+1_arm64.deb pgdg 1.20 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg13+3_arm64.deb pgdg 1.20 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg13+3_arm64.deb
@ d13.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg13+2_arm64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-2.pgdg22.04+1_amd64.deb pgdg 1.20 44.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg22.04+3_amd64.deb pgdg 1.20 44.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg22.04+2_amd64.deb pgdg 1.20 44.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-2.pgdg22.04+1_arm64.deb pgdg 1.20 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg22.04+3_arm64.deb pgdg 1.20 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg22.04+2_arm64.deb pgdg 1.20 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-2.pgdg24.04+1_amd64.deb pgdg 1.20 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg24.04+3_amd64.deb pgdg 1.20 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg24.04+2_amd64.deb pgdg 1.20 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-2.pgdg24.04+1_arm64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg24.04+3_arm64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg24.04+2_arm64.deb pgdg 1.20 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-2.pgdg26.04+1_amd64.deb pgdg 1.20 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg26.04+3_amd64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg26.04+2_amd64.deb pgdg 1.20 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-2.pgdg26.04+1_arm64.deb pgdg 1.20 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg26.04+3_arm64.deb pgdg 1.20 33.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 17 postgresql-17-pgextwlist postgresql-17-pgextwlist_1.20-1.pgdg26.04+2_arm64.deb pgdg 1.20 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-17-pgextwlist_1.20-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel8.10.x86_64.rpm pgdg 1.20 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgextwlist_16-1.20-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgextwlist_16 pgextwlist_16-1.20-1PGDG.rhel8.10.x86_64.rpm pgdg 1.20 22.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgextwlist_16-1.20-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel8.10.x86_64.rpm pgdg 1.19 20.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pgextwlist_16-1.19-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel8.10.aarch64.rpm pgdg 1.20 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgextwlist_16-1.20-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgextwlist_16 pgextwlist_16-1.20-1PGDG.rhel8.10.aarch64.rpm pgdg 1.20 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgextwlist_16-1.20-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel8.10.aarch64.rpm pgdg 1.19 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pgextwlist_16-1.19-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel9.9.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgextwlist_16-1.20-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel9.8.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgextwlist_16-1.20-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel9.7.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgextwlist_16-1.20-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgextwlist_16 pgextwlist_16-1.20-1PGDG.rhel9.8.x86_64.rpm pgdg 1.20 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgextwlist_16-1.20-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgextwlist_16 pgextwlist_16-1.20-1PGDG.rhel9.7.x86_64.rpm pgdg 1.20 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgextwlist_16-1.20-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel9.8.x86_64.rpm pgdg 1.19 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgextwlist_16-1.19-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel9.7.x86_64.rpm pgdg 1.19 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgextwlist_16-1.19-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel9.6.x86_64.rpm pgdg 1.19 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pgextwlist_16-1.19-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel9.9.aarch64.rpm pgdg 1.20 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgextwlist_16-1.20-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel9.8.aarch64.rpm pgdg 1.20 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgextwlist_16-1.20-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel9.7.aarch64.rpm pgdg 1.20 22.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgextwlist_16-1.20-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgextwlist_16 pgextwlist_16-1.20-1PGDG.rhel9.8.aarch64.rpm pgdg 1.20 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgextwlist_16-1.20-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgextwlist_16 pgextwlist_16-1.20-1PGDG.rhel9.7.aarch64.rpm pgdg 1.20 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgextwlist_16-1.20-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel9.8.aarch64.rpm pgdg 1.19 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgextwlist_16-1.19-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel9.7.aarch64.rpm pgdg 1.19 20.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgextwlist_16-1.19-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel9.6.aarch64.rpm pgdg 1.19 20.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pgextwlist_16-1.19-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel10.3.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgextwlist_16-1.20-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel10.2.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgextwlist_16-1.20-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel10.1.x86_64.rpm pgdg 1.20 23.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgextwlist_16-1.20-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgextwlist_16 pgextwlist_16-1.20-1PGDG.rhel10.2.x86_64.rpm pgdg 1.20 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgextwlist_16-1.20-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgextwlist_16 pgextwlist_16-1.20-1PGDG.rhel10.1.x86_64.rpm pgdg 1.20 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgextwlist_16-1.20-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel10.2.x86_64.rpm pgdg 1.19 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgextwlist_16-1.19-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel10.1.x86_64.rpm pgdg 1.19 20.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgextwlist_16-1.19-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel10.0.x86_64.rpm pgdg 1.19 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pgextwlist_16-1.19-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel10.3.aarch64.rpm pgdg 1.20 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgextwlist_16-1.20-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel10.2.aarch64.rpm pgdg 1.20 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgextwlist_16-1.20-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgextwlist_16 pgextwlist_16-1.20-5PGDG.rhel10.1.aarch64.rpm pgdg 1.20 23.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgextwlist_16-1.20-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgextwlist_16 pgextwlist_16-1.20-1PGDG.rhel10.2.aarch64.rpm pgdg 1.20 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgextwlist_16-1.20-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgextwlist_16 pgextwlist_16-1.20-1PGDG.rhel10.1.aarch64.rpm pgdg 1.20 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgextwlist_16-1.20-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel10.2.aarch64.rpm pgdg 1.19 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgextwlist_16-1.19-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel10.1.aarch64.rpm pgdg 1.19 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgextwlist_16-1.19-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pgextwlist_16 pgextwlist_16-1.19-1PGDG.rhel10.0.aarch64.rpm pgdg 1.19 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pgextwlist_16-1.19-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-2.pgdg12+1_amd64.deb pgdg 1.20 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg12+3_amd64.deb pgdg 1.20 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg12+3_amd64.deb
@ d12.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg12+2_amd64.deb pgdg 1.20 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-2.pgdg12+1_arm64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg12+3_arm64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg12+3_arm64.deb
@ d12.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg12+2_arm64.deb pgdg 1.20 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-2.pgdg13+1_amd64.deb pgdg 1.20 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg13+3_amd64.deb pgdg 1.20 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg13+3_amd64.deb
@ d13.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg13+2_amd64.deb pgdg 1.20 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-2.pgdg13+1_arm64.deb pgdg 1.20 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg13+3_arm64.deb pgdg 1.20 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg13+3_arm64.deb
@ d13.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg13+2_arm64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-2.pgdg22.04+1_amd64.deb pgdg 1.20 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg22.04+3_amd64.deb pgdg 1.20 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg22.04+2_amd64.deb pgdg 1.20 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-2.pgdg22.04+1_arm64.deb pgdg 1.20 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg22.04+3_arm64.deb pgdg 1.20 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg22.04+2_arm64.deb pgdg 1.20 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-2.pgdg24.04+1_amd64.deb pgdg 1.20 34.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg24.04+3_amd64.deb pgdg 1.20 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg24.04+2_amd64.deb pgdg 1.20 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-2.pgdg24.04+1_arm64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg24.04+3_arm64.deb pgdg 1.20 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg24.04+2_arm64.deb pgdg 1.20 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-2.pgdg26.04+1_amd64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg26.04+3_amd64.deb pgdg 1.20 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg26.04+2_amd64.deb pgdg 1.20 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-2.pgdg26.04+1_arm64.deb pgdg 1.20 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg26.04+3_arm64.deb pgdg 1.20 33.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 16 postgresql-16-pgextwlist postgresql-16-pgextwlist_1.20-1.pgdg26.04+2_arm64.deb pgdg 1.20 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-16-pgextwlist_1.20-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel8.10.x86_64.rpm pgdg 1.20 23.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgextwlist_15-1.20-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgextwlist_15 pgextwlist_15-1.20-1PGDG.rhel8.10.x86_64.rpm pgdg 1.20 22.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgextwlist_15-1.20-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel8.10.x86_64.rpm pgdg 1.19 20.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pgextwlist_15-1.19-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel8.10.aarch64.rpm pgdg 1.20 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgextwlist_15-1.20-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgextwlist_15 pgextwlist_15-1.20-1PGDG.rhel8.10.aarch64.rpm pgdg 1.20 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgextwlist_15-1.20-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel8.10.aarch64.rpm pgdg 1.19 20.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pgextwlist_15-1.19-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel9.9.x86_64.rpm pgdg 1.20 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgextwlist_15-1.20-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel9.8.x86_64.rpm pgdg 1.20 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgextwlist_15-1.20-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel9.7.x86_64.rpm pgdg 1.20 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgextwlist_15-1.20-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgextwlist_15 pgextwlist_15-1.20-1PGDG.rhel9.8.x86_64.rpm pgdg 1.20 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgextwlist_15-1.20-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgextwlist_15 pgextwlist_15-1.20-1PGDG.rhel9.7.x86_64.rpm pgdg 1.20 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgextwlist_15-1.20-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel9.8.x86_64.rpm pgdg 1.19 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgextwlist_15-1.19-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel9.7.x86_64.rpm pgdg 1.19 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgextwlist_15-1.19-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel9.6.x86_64.rpm pgdg 1.19 21.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pgextwlist_15-1.19-1PGDG.rhel9.6.x86_64.rpm
@ el9.aarch64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel9.9.aarch64.rpm pgdg 1.20 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgextwlist_15-1.20-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel9.8.aarch64.rpm pgdg 1.20 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgextwlist_15-1.20-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel9.7.aarch64.rpm pgdg 1.20 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgextwlist_15-1.20-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgextwlist_15 pgextwlist_15-1.20-1PGDG.rhel9.8.aarch64.rpm pgdg 1.20 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgextwlist_15-1.20-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgextwlist_15 pgextwlist_15-1.20-1PGDG.rhel9.7.aarch64.rpm pgdg 1.20 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgextwlist_15-1.20-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel9.8.aarch64.rpm pgdg 1.19 20.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgextwlist_15-1.19-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel9.7.aarch64.rpm pgdg 1.19 20.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgextwlist_15-1.19-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel9.6.aarch64.rpm pgdg 1.19 20.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pgextwlist_15-1.19-1PGDG.rhel9.6.aarch64.rpm
@ el10.x86_64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel10.3.x86_64.rpm pgdg 1.20 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgextwlist_15-1.20-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel10.2.x86_64.rpm pgdg 1.20 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgextwlist_15-1.20-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel10.1.x86_64.rpm pgdg 1.20 24.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgextwlist_15-1.20-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgextwlist_15 pgextwlist_15-1.20-1PGDG.rhel10.2.x86_64.rpm pgdg 1.20 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgextwlist_15-1.20-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgextwlist_15 pgextwlist_15-1.20-1PGDG.rhel10.1.x86_64.rpm pgdg 1.20 23.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgextwlist_15-1.20-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel10.2.x86_64.rpm pgdg 1.19 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgextwlist_15-1.19-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel10.1.x86_64.rpm pgdg 1.19 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgextwlist_15-1.19-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel10.0.x86_64.rpm pgdg 1.19 21.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pgextwlist_15-1.19-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel10.3.aarch64.rpm pgdg 1.20 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgextwlist_15-1.20-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel10.2.aarch64.rpm pgdg 1.20 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgextwlist_15-1.20-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgextwlist_15 pgextwlist_15-1.20-5PGDG.rhel10.1.aarch64.rpm pgdg 1.20 23.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgextwlist_15-1.20-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgextwlist_15 pgextwlist_15-1.20-1PGDG.rhel10.2.aarch64.rpm pgdg 1.20 22.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgextwlist_15-1.20-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgextwlist_15 pgextwlist_15-1.20-1PGDG.rhel10.1.aarch64.rpm pgdg 1.20 22.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgextwlist_15-1.20-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel10.2.aarch64.rpm pgdg 1.19 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgextwlist_15-1.19-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel10.1.aarch64.rpm pgdg 1.19 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgextwlist_15-1.19-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pgextwlist_15 pgextwlist_15-1.19-1PGDG.rhel10.0.aarch64.rpm pgdg 1.19 20.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pgextwlist_15-1.19-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-2.pgdg12+1_amd64.deb pgdg 1.20 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg12+3_amd64.deb pgdg 1.20 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg12+3_amd64.deb
@ d12.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg12+2_amd64.deb pgdg 1.20 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-2.pgdg12+1_arm64.deb pgdg 1.20 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg12+3_arm64.deb pgdg 1.20 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg12+3_arm64.deb
@ d12.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg12+2_arm64.deb pgdg 1.20 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-2.pgdg13+1_amd64.deb pgdg 1.20 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg13+3_amd64.deb pgdg 1.20 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg13+3_amd64.deb
@ d13.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg13+2_amd64.deb pgdg 1.20 34.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-2.pgdg13+1_arm64.deb pgdg 1.20 34.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg13+3_arm64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg13+3_arm64.deb
@ d13.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg13+2_arm64.deb pgdg 1.20 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-2.pgdg22.04+1_amd64.deb pgdg 1.20 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg22.04+3_amd64.deb pgdg 1.20 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg22.04+2_amd64.deb pgdg 1.20 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-2.pgdg22.04+1_arm64.deb pgdg 1.20 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg22.04+3_arm64.deb pgdg 1.20 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg22.04+2_arm64.deb pgdg 1.20 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-2.pgdg24.04+1_amd64.deb pgdg 1.20 34.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg24.04+3_amd64.deb pgdg 1.20 34.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg24.04+2_amd64.deb pgdg 1.20 34.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-2.pgdg24.04+1_arm64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg24.04+3_arm64.deb pgdg 1.20 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg24.04+2_arm64.deb pgdg 1.20 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-2.pgdg26.04+1_amd64.deb pgdg 1.20 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg26.04+3_amd64.deb pgdg 1.20 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg26.04+2_amd64.deb pgdg 1.20 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-2.pgdg26.04+1_arm64.deb pgdg 1.20 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg26.04+3_arm64.deb pgdg 1.20 33.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 15 postgresql-15-pgextwlist postgresql-15-pgextwlist_1.20-1.pgdg26.04+2_arm64.deb pgdg 1.20 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgextwlist/postgresql-15-pgextwlist_1.20-1.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgextwlist` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgextwlist         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgextwlist` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgextwlist
```

```bash {tab="pig" value="pig"}
pig ext install -y pgextwlist -v 19  # PG 19
pig ext install -y pgextwlist -v 18  # PG 18
pig ext install -y pgextwlist -v 17  # PG 17
pig ext install -y pgextwlist -v 16  # PG 16
pig ext install -y pgextwlist -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pgextwlist_19       # PG 19
dnf install -y pgextwlist_18       # PG 18
dnf install -y pgextwlist_17       # PG 17
dnf install -y pgextwlist_16       # PG 16
dnf install -y pgextwlist_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pgextwlist   # PG 19
apt install -y postgresql-18-pgextwlist   # PG 18
apt install -y postgresql-17-pgextwlist   # PG 17
apt install -y postgresql-16-pgextwlist   # PG 16
apt install -y postgresql-15-pgextwlist   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pgextwlist'
```


## 用法

来源：

- [pgextwlist v1.20 README](https://github.com/dimitri/pgextwlist/blob/v1.20/README.md)
- [Changes from v1.19 to v1.20](https://github.com/dimitri/pgextwlist/compare/v1.19...v1.20)

pgextwlist 允许选定的非超级用户在明确的允许列表范围内运行扩展生命周期命令。这些命令会临时以启动超级用户的权限执行，因此允许列表和任何自定义脚本是数据库安全边界的组成部分。

该模块预加载且不需要使用 CREATE EXTENSION 命令。

### 配置允许列表

为每个后端加载模块：

    local_preload_libraries = 'pgextwlist'
    extwlist.extensions = 'hstore,cube,pg_stat_statements'

也可以按角色分配此列表：

    ALTER ROLE extension_admin
      SET extwlist.extensions = 'hstore,pg_stat_statements';

更改 local_preload_libraries 后需要重新连接。允许的用户可以运行以下命令：

    CREATE EXTENSION hstore;
    ALTER EXTENSION hstore UPDATE;
    COMMENT ON EXTENSION hstore IS 'approved utility';
    DROP EXTENSION hstore;

不在 extwlist.extensions 中的扩展按 PostgreSQL 原有权限规则处理。可信扩展保留正常安装路径；允许列表控制的是提权路径。

### 限制数据库所有权

版本 1.20 添加了：

    extwlist.restrict_to_database_owner = on

启用后，调用者还必须拥有当前数据库。默认情况下此功能关闭以保持兼容性。当需要防止扩展管理跨越数据库所有权边界时，请启用它。

### 自定义生命周期脚本

设置 extwlist.custom_path 为一个可读目录。版本 1.20 如果路径不存在或不可读则会引发错误，而不是静默跳过。

对于扩展 extname，可以在 extname/ 目录下包含以下脚本：

- before--1.0.sql 和 after--1.0.sql 在特定版本创建时使用。
- before-create.sql 和 after-create.sql 作为创建的备用方案。
- before-update.sql 和 after-update.sql 在更新时使用。
- before-drop.sql 和 after-drop.sql 在删除时使用。

模板可以使用 @extschema@, @current_user@ 和 @database_owner@。只有受信任的管理员才能编写此目录，因为脚本以提升权限执行。

### 配置索引

- local_preload_libraries: 将 pgextwlist 加载到新会话中。
- extwlist.extensions: 逗号分隔的允许列表。
- extwlist.custom_path: 生命周期脚本的基础目录。
- extwlist.restrict_to_database_owner: 还需要求数据库所有权。

### 安全性和兼容性注意事项

- 版本 1.20 拒绝包含引号、美元符号、撇号或反斜杠字符的替换名称，解决了 CVE-2023-39417 跟踪的命令注入类问题。
- 支持 CREATE EXTENSION, DROP EXTENSION, ALTER EXTENSION UPDATE 和 COMMENT ON EXTENSION。不支持 ALTER EXTENSION ADD 和 DROP。
- 通过提升路径创建的对象的所有权根据扩展/启动超级用户的行为确定，不一定由请求的角色拥有。
- 在添加名称之前，请审查扩展 SQL 和自定义脚本。将扩展列入白名单会赋予调用者其安装和更新脚本所体现的权力。
