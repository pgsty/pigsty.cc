---
title: "semver"
linkTitle: "semver"
description: "语义版本号数据类型"
weight: 3510
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/theory/pg-semver">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">theory/pg-semver</div>
    <div class="ext-card__desc">https://github.com/theory/pg-semver</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg-semver-0.43.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg-semver-0.43.0.tar.gz</div>
    <div class="ext-card__desc">pg-semver-0.43.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_semver`**](/ext/e/semver) | `0.43.0` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3510  | [**`semver`**](/ext/e/semver) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`pg_text_semver`](/ext/e/pg_text_semver) [`debversion`](/ext/e/debversion) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> 0.42.0 changes hashing; REINDEX all semver hash indexes.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.43.0` | {{< pgvers "19,18,17,16,15" >}} | `pg_semver` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.43.0` | {{< pgvers "19,18,17,16,15" >}} | `semver_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `0.43.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-semver` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 0.43.0 6 | AVAIL PGDG 0.43.0 6 | AVAIL PGDG 0.43.0 6 | AVAIL PGDG 0.43.0 8 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 0.43.0 6 | AVAIL PGDG 0.43.0 6 | AVAIL PGDG 0.43.0 6 | AVAIL PGDG 0.43.0 7 |
| el9.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 14 |
| el9.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 13 |
| el10.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 | AVAIL PGDG 0.43.0 12 |
| el10.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 11 | AVAIL PGDG 0.43.0 11 | AVAIL PGDG 0.43.0 11 | AVAIL PGDG 0.43.0 11 |
| d12.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| d12.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| d13.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| d13.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| u22.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| u22.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| u24.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| u24.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| u26.x86_64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
| u26.aarch64 | AVAIL PGDG 0.43.0 3 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 | AVAIL PGDG 0.43.0 4 |
@ el9.x86_64 19 semver_19 semver_19-0.43.0-1PGDG.rhel9.9.x86_64.rpm pgdg 0.43.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/semver_19-0.43.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 semver_19 semver_19-0.43.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.43.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/semver_19-0.43.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 semver_19 semver_19-0.43.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.43.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/semver_19-0.43.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 semver_19 semver_19-0.43.0-1PGDG.rhel9.9.aarch64.rpm pgdg 0.43.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/semver_19-0.43.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 semver_19 semver_19-0.43.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.43.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/semver_19-0.43.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 semver_19 semver_19-0.43.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.43.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/semver_19-0.43.0-1PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 semver_19 semver_19-0.43.0-1PGDG.rhel10.3.x86_64.rpm pgdg 0.43.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/semver_19-0.43.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 semver_19 semver_19-0.43.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.43.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/semver_19-0.43.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 semver_19 semver_19-0.43.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.43.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/semver_19-0.43.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 semver_19 semver_19-0.43.0-1PGDG.rhel10.3.aarch64.rpm pgdg 0.43.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/semver_19-0.43.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 semver_19 semver_19-0.43.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.43.0 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/semver_19-0.43.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 semver_19 semver_19-0.43.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.43.0 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/semver_19-0.43.0-1PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg12+1_amd64.deb pgdg 0.43.0 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg12+1_amd64.deb pgdg 0.43.0 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg12+2_amd64.deb pgdg 0.42.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg12+1_arm64.deb pgdg 0.43.0 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg12+1_arm64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg12+2_arm64.deb pgdg 0.42.0 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg13+1_amd64.deb pgdg 0.43.0 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg13+1_amd64.deb pgdg 0.43.0 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg13+2_amd64.deb pgdg 0.42.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg13+1_arm64.deb pgdg 0.43.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg13+1_arm64.deb pgdg 0.43.0 43.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg13+2_arm64.deb pgdg 0.42.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg22.04+2_amd64.deb pgdg 0.42.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg22.04+1_arm64.deb pgdg 0.43.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg22.04+1_arm64.deb pgdg 0.43.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg22.04+2_arm64.deb pgdg 0.42.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg24.04+2_amd64.deb pgdg 0.42.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg24.04+2_arm64.deb pgdg 0.42.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg26.04+2_amd64.deb pgdg 0.42.0 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-2.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-semver postgresql-19-semver_0.43.0-1.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.43.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-semver postgresql-19-semver_0.42.0-1.pgdg26.04+2_arm64.deb pgdg 0.42.0 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-19-semver_0.42.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.43.0 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/semver_18-0.43.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 semver_18 semver_18-0.42.0-2PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/semver_18-0.42.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 semver_18 semver_18-0.42.0-1PGSTY.el8.x86_64.rpm pigsty 0.42.0 45.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/semver_18-0.42.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 semver_18 semver_18-0.42.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/semver_18-0.42.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.41.0 28.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/semver_18-0.41.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 semver_18 semver_18-0.40.0-1PGDG.rhel8.x86_64.rpm pgdg 0.40.0 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/semver_18-0.40.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.43.0 30.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/semver_18-0.43.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 semver_18 semver_18-0.42.0-2PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/semver_18-0.42.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 semver_18 semver_18-0.42.0-1PGSTY.el8.aarch64.rpm pigsty 0.42.0 44.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/semver_18-0.42.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 semver_18 semver_18-0.42.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/semver_18-0.42.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.41.0 28.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/semver_18-0.41.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 semver_18 semver_18-0.40.0-1PGDG.rhel8.aarch64.rpm pgdg 0.40.0 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/semver_18-0.40.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel9.9.x86_64.rpm pgdg 0.43.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.43.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.43.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.43.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.43.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.43.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.42.0-2PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.42.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.42.0-2PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.42.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.42.0-1PGSTY.el9.x86_64.rpm pigsty 0.42.0 45.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/semver_18-0.42.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.42.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.42.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.42.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.42.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.41.0 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.41.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.41.0 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.41.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel9.6.x86_64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.41.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 semver_18 semver_18-0.40.0-1PGDG.rhel9.x86_64.rpm pgdg 0.40.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/semver_18-0.40.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel9.9.aarch64.rpm pgdg 0.43.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.43.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.43.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.43.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.43.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.43.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.42.0-2PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.42.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.42.0-2PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.42.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.42.0-1PGSTY.el9.aarch64.rpm pigsty 0.42.0 44.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/semver_18-0.42.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.42.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.42.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.42.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.42.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.41.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.41.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.41.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.41.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel9.6.aarch64.rpm pgdg 0.41.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.41.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 semver_18 semver_18-0.40.0-1PGDG.rhel9.aarch64.rpm pgdg 0.40.0 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/semver_18-0.40.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel10.3.x86_64.rpm pgdg 0.43.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.43.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.43.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.43.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.43.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.43.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.43.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.42.0-2PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 29.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.42.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.42.0-2PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.42.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.42.0-1PGSTY.el10.x86_64.rpm pigsty 0.42.0 45.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/semver_18-0.42.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.42.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.42.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.42.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.42.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.41.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.41.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.41.0-1PGDG.rhel10.0.x86_64.rpm pgdg 0.41.0 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.41.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 18 semver_18 semver_18-0.40.0-1PGDG.rhel10.x86_64.rpm pgdg 0.40.0 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/semver_18-0.40.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel10.3.aarch64.rpm pgdg 0.43.0 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.43.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.43.0 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.43.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.43.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.43.0 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.43.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.42.0-2PGDG.rhel10.2.aarch64.rpm pgdg 0.42.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.42.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.42.0-2PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.42.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.42.0-1PGSTY.el10.aarch64.rpm pigsty 0.42.0 45.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/semver_18-0.42.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.42.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.42.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.41.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.41.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.41.0-1PGDG.rhel10.0.aarch64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.41.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 18 semver_18 semver_18-0.40.0-1PGDG.rhel10.aarch64.rpm pgdg 0.40.0 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/semver_18-0.40.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg12+1_amd64.deb pgdg 0.43.0 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg12+1_amd64.deb pgdg 0.43.0 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg12+2_amd64.deb pgdg 0.42.0 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~bookworm_amd64.deb pigsty 0.42.0 40.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg12+1_arm64.deb pgdg 0.43.0 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg12+1_arm64.deb pgdg 0.43.0 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg12+2_arm64.deb pgdg 0.42.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~bookworm_arm64.deb pigsty 0.42.0 40.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg13+1_amd64.deb pgdg 0.43.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg13+1_amd64.deb pgdg 0.43.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg13+2_amd64.deb pgdg 0.42.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~trixie_amd64.deb pigsty 0.42.0 40.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg13+1_arm64.deb pgdg 0.43.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg13+1_arm64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg13+2_arm64.deb pgdg 0.42.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~trixie_arm64.deb pigsty 0.42.0 40.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg22.04+2_amd64.deb pgdg 0.42.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~jammy_amd64.deb pigsty 0.42.0 36.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg22.04+1_arm64.deb pgdg 0.43.0 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg22.04+1_arm64.deb pgdg 0.43.0 42.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg22.04+2_arm64.deb pgdg 0.42.0 42.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~jammy_arm64.deb pigsty 0.42.0 36.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg24.04+2_amd64.deb pgdg 0.42.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~noble_amd64.deb pigsty 0.42.0 36.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg24.04+2_arm64.deb pgdg 0.42.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~noble_arm64.deb pigsty 0.42.0 36.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg26.04+2_amd64.deb pgdg 0.42.0 41.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~resolute_amd64.deb pigsty 0.42.0 35.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-2.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-semver postgresql-18-semver_0.43.0-1.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.43.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1.pgdg26.04+2_arm64.deb pgdg 0.42.0 41.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-semver postgresql-18-semver_0.42.0-1PGSTY~resolute_arm64.deb pigsty 0.42.0 35.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-18-semver_0.42.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.43.0 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/semver_17-0.43.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 semver_17 semver_17-0.42.0-2PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/semver_17-0.42.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 semver_17 semver_17-0.42.0-1PGSTY.el8.x86_64.rpm pigsty 0.42.0 44.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/semver_17-0.42.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 semver_17 semver_17-0.42.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/semver_17-0.42.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.41.0 28.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/semver_17-0.41.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 semver_17 semver_17-0.32.1-1PGDG.rhel8.x86_64.rpm pgdg 0.32.1 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/semver_17-0.32.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.43.0 30.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/semver_17-0.43.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 semver_17 semver_17-0.42.0-2PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/semver_17-0.42.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 semver_17 semver_17-0.42.0-1PGSTY.el8.aarch64.rpm pigsty 0.42.0 43.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/semver_17-0.42.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 semver_17 semver_17-0.42.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/semver_17-0.42.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.41.0 28.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/semver_17-0.41.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 semver_17 semver_17-0.32.1-1PGDG.rhel8.aarch64.rpm pgdg 0.32.1 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/semver_17-0.32.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel9.9.x86_64.rpm pgdg 0.43.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.43.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.43.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.43.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.43.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.43.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.42.0-2PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.42.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.42.0-2PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.42.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.42.0-1PGSTY.el9.x86_64.rpm pigsty 0.42.0 45.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/semver_17-0.42.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.42.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.42.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.42.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.42.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.41.0 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.41.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.41.0 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.41.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel9.6.x86_64.rpm pgdg 0.41.0 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.41.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 semver_17 semver_17-0.32.1-1PGDG.rhel9.x86_64.rpm pgdg 0.32.1 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/semver_17-0.32.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel9.9.aarch64.rpm pgdg 0.43.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.43.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.43.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.43.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.43.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.43.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.42.0-2PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.42.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.42.0-2PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.42.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.42.0-1PGSTY.el9.aarch64.rpm pigsty 0.42.0 44.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/semver_17-0.42.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.42.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.42.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.42.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.42.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.41.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.41.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.41.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.41.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel9.6.aarch64.rpm pgdg 0.41.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.41.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 semver_17 semver_17-0.32.1-1PGDG.rhel9.aarch64.rpm pgdg 0.32.1 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/semver_17-0.32.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel10.3.x86_64.rpm pgdg 0.43.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.43.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.43.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.43.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.43.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.43.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.43.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.42.0-2PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.42.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.42.0-2PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.42.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.42.0-1PGSTY.el10.x86_64.rpm pigsty 0.42.0 45.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/semver_17-0.42.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.42.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.42.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.42.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.42.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.41.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.41.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.41.0-1PGDG.rhel10.0.x86_64.rpm pgdg 0.41.0 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.41.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 17 semver_17 semver_17-0.40.0-1PGDG.rhel10.x86_64.rpm pgdg 0.40.0 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/semver_17-0.40.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel10.3.aarch64.rpm pgdg 0.43.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.43.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.43.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.43.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.43.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.43.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.43.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.42.0-2PGDG.rhel10.2.aarch64.rpm pgdg 0.42.0 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.42.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.42.0-2PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.42.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.42.0-1PGSTY.el10.aarch64.rpm pigsty 0.42.0 44.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/semver_17-0.42.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.42.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.42.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.41.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.41.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.41.0-1PGDG.rhel10.0.aarch64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.41.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 17 semver_17 semver_17-0.40.0-1PGDG.rhel10.aarch64.rpm pgdg 0.40.0 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/semver_17-0.40.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg12+1_amd64.deb pgdg 0.43.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg12+1_amd64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg12+2_amd64.deb pgdg 0.42.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~bookworm_amd64.deb pigsty 0.42.0 40.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg12+1_arm64.deb pgdg 0.43.0 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg12+1_arm64.deb pgdg 0.43.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg12+2_arm64.deb pgdg 0.42.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~bookworm_arm64.deb pigsty 0.42.0 40.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg13+1_amd64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg13+1_amd64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg13+2_amd64.deb pgdg 0.42.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~trixie_amd64.deb pigsty 0.42.0 40.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg13+1_arm64.deb pgdg 0.43.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg13+1_arm64.deb pgdg 0.43.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg13+2_arm64.deb pgdg 0.42.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~trixie_arm64.deb pigsty 0.42.0 40.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg22.04+2_amd64.deb pgdg 0.42.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~jammy_amd64.deb pigsty 0.42.0 37.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg22.04+1_arm64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg22.04+1_arm64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg22.04+2_arm64.deb pgdg 0.42.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~jammy_arm64.deb pigsty 0.42.0 36.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg24.04+2_amd64.deb pgdg 0.42.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~noble_amd64.deb pigsty 0.42.0 35.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg24.04+1_arm64.deb pgdg 0.43.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg24.04+2_arm64.deb pgdg 0.42.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~noble_arm64.deb pigsty 0.42.0 35.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg26.04+2_amd64.deb pgdg 0.42.0 41.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~resolute_amd64.deb pigsty 0.42.0 35.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-2.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-semver postgresql-17-semver_0.43.0-1.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.43.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1.pgdg26.04+2_arm64.deb pgdg 0.42.0 41.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-semver postgresql-17-semver_0.42.0-1PGSTY~resolute_arm64.deb pigsty 0.42.0 35.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-17-semver_0.42.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.43.0 31.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/semver_16-0.43.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 semver_16 semver_16-0.42.0-2PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/semver_16-0.42.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 semver_16 semver_16-0.42.0-1PGSTY.el8.x86_64.rpm pigsty 0.42.0 44.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/semver_16-0.42.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 semver_16 semver_16-0.42.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/semver_16-0.42.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.41.0 28.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/semver_16-0.41.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 semver_16 semver_16-0.32.1-1PGDG.rhel8.x86_64.rpm pgdg 0.32.1 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/semver_16-0.32.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.43.0 30.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/semver_16-0.43.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 semver_16 semver_16-0.42.0-2PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/semver_16-0.42.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 semver_16 semver_16-0.42.0-1PGSTY.el8.aarch64.rpm pigsty 0.42.0 43.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/semver_16-0.42.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 semver_16 semver_16-0.42.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/semver_16-0.42.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.41.0 28.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/semver_16-0.41.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 semver_16 semver_16-0.32.1-1PGDG.rhel8.aarch64.rpm pgdg 0.32.1 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/semver_16-0.32.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel9.9.x86_64.rpm pgdg 0.43.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.43.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.43.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.43.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.43.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.43.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.42.0-2PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.42.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.42.0-2PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.42.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.42.0-1PGSTY.el9.x86_64.rpm pigsty 0.42.0 45.2KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/semver_16-0.42.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.42.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.42.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.42.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.42.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.41.0 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.41.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.41.0 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.41.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel9.6.x86_64.rpm pgdg 0.41.0 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.41.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 semver_16 semver_16-0.32.1-1PGDG.rhel9.x86_64.rpm pgdg 0.32.1 26.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/semver_16-0.32.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel9.9.aarch64.rpm pgdg 0.43.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.43.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.43.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.43.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.43.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.43.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.42.0-2PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.42.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.42.0-2PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.42.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.42.0-1PGSTY.el9.aarch64.rpm pigsty 0.42.0 44.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/semver_16-0.42.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.42.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.42.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.42.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.42.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.41.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.41.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.41.0 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.41.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel9.6.aarch64.rpm pgdg 0.41.0 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.41.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 semver_16 semver_16-0.32.1-1PGDG.rhel9.aarch64.rpm pgdg 0.32.1 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/semver_16-0.32.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel10.3.x86_64.rpm pgdg 0.43.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.43.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.43.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.43.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.43.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.43.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.43.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.42.0-2PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.42.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.42.0-2PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.42.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.42.0-1PGSTY.el10.x86_64.rpm pigsty 0.42.0 45.4KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/semver_16-0.42.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.42.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 29.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.42.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.42.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 29.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.42.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.41.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.41.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.41.0-1PGDG.rhel10.0.x86_64.rpm pgdg 0.41.0 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.41.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 16 semver_16 semver_16-0.40.0-1PGDG.rhel10.x86_64.rpm pgdg 0.40.0 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/semver_16-0.40.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel10.3.aarch64.rpm pgdg 0.43.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.43.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.43.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.43.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.43.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.43.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.43.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.42.0-2PGDG.rhel10.2.aarch64.rpm pgdg 0.42.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.42.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.42.0-2PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.42.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.42.0-1PGSTY.el10.aarch64.rpm pigsty 0.42.0 44.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/semver_16-0.42.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.42.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.42.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.41.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.41.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.41.0-1PGDG.rhel10.0.aarch64.rpm pgdg 0.41.0 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.41.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 16 semver_16 semver_16-0.40.0-1PGDG.rhel10.aarch64.rpm pgdg 0.40.0 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/semver_16-0.40.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg12+1_amd64.deb pgdg 0.43.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg12+1_amd64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg12+2_amd64.deb pgdg 0.42.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~bookworm_amd64.deb pigsty 0.42.0 40.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg12+1_arm64.deb pgdg 0.43.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg12+1_arm64.deb pgdg 0.43.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg12+2_arm64.deb pgdg 0.42.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~bookworm_arm64.deb pigsty 0.42.0 40.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg13+1_amd64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg13+1_amd64.deb pgdg 0.43.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg13+2_amd64.deb pgdg 0.42.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~trixie_amd64.deb pigsty 0.42.0 40.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg13+1_arm64.deb pgdg 0.43.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg13+1_arm64.deb pgdg 0.43.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg13+2_arm64.deb pgdg 0.42.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~trixie_arm64.deb pigsty 0.42.0 40.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg22.04+2_amd64.deb pgdg 0.42.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~jammy_amd64.deb pigsty 0.42.0 37.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg22.04+1_arm64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg22.04+1_arm64.deb pgdg 0.43.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg22.04+2_arm64.deb pgdg 0.42.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~jammy_arm64.deb pigsty 0.42.0 36.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg24.04+2_amd64.deb pgdg 0.42.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~noble_amd64.deb pigsty 0.42.0 35.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg24.04+1_arm64.deb pgdg 0.43.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg24.04+1_arm64.deb pgdg 0.43.0 42.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg24.04+2_arm64.deb pgdg 0.42.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~noble_arm64.deb pigsty 0.42.0 35.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg26.04+2_amd64.deb pgdg 0.42.0 41.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~resolute_amd64.deb pigsty 0.42.0 35.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-2.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-semver postgresql-16-semver_0.43.0-1.pgdg26.04+1_arm64.deb pgdg 0.43.0 41.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.43.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1.pgdg26.04+2_arm64.deb pgdg 0.42.0 41.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-semver postgresql-16-semver_0.42.0-1PGSTY~resolute_arm64.deb pigsty 0.42.0 35.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-16-semver_0.42.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.43.0 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.43.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.42.0-2PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.42.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.42.0-1PGSTY.el8.x86_64.rpm pigsty 0.42.0 45.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/semver_15-0.42.0-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.42.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.42.0 30.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.42.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel8.10.x86_64.rpm pgdg 0.41.0 28.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.41.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.32.1-1PGDG.rhel8.x86_64.rpm pgdg 0.32.1 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.32.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.32.0-1.rhel8.x86_64.rpm pgdg 0.32.0 41.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.32.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 semver_15 semver_15-0.31.2-1.rhel8.x86_64.rpm pgdg 0.31.2 40.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/semver_15-0.31.2-1.rhel8.x86_64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.43.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/semver_15-0.43.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.42.0-2PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/semver_15-0.42.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.42.0-1PGSTY.el8.aarch64.rpm pigsty 0.42.0 44.0KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/semver_15-0.42.0-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.42.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.42.0 30.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/semver_15-0.42.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel8.10.aarch64.rpm pgdg 0.41.0 28.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/semver_15-0.41.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.32.1-1PGDG.rhel8.aarch64.rpm pgdg 0.32.1 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/semver_15-0.32.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 semver_15 semver_15-0.32.0-1.rhel8.aarch64.rpm pgdg 0.32.0 41.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/semver_15-0.32.0-1.rhel8.aarch64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel9.9.x86_64.rpm pgdg 0.43.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.43.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.43.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.43.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.43.0 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.43.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.42.0-2PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.42.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.42.0-2PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.42.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.42.0-1PGSTY.el9.x86_64.rpm pigsty 0.42.0 45.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/semver_15-0.42.0-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.42.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.42.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.42.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.42.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.42.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.42.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel9.8.x86_64.rpm pgdg 0.41.0 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.41.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel9.7.x86_64.rpm pgdg 0.41.0 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.41.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel9.6.x86_64.rpm pgdg 0.41.0 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.41.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.32.1-1PGDG.rhel9.x86_64.rpm pgdg 0.32.1 26.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.32.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.32.0-1.rhel9.x86_64.rpm pgdg 0.32.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.32.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 semver_15 semver_15-0.31.2-1.rhel9.x86_64.rpm pgdg 0.31.2 40.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/semver_15-0.31.2-1.rhel9.x86_64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel9.9.aarch64.rpm pgdg 0.43.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.43.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.43.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.43.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.43.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.43.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.42.0-2PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.42.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.42.0-2PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.42.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.42.0-1PGSTY.el9.aarch64.rpm pigsty 0.42.0 44.5KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/semver_15-0.42.0-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.42.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.42.0 29.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.42.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.42.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.42.0 29.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.42.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel9.8.aarch64.rpm pgdg 0.41.0 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.41.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel9.7.aarch64.rpm pgdg 0.41.0 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.41.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel9.6.aarch64.rpm pgdg 0.41.0 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.41.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.32.1-1PGDG.rhel9.aarch64.rpm pgdg 0.32.1 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.32.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 semver_15 semver_15-0.32.0-1.rhel9.aarch64.rpm pgdg 0.32.0 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/semver_15-0.32.0-1.rhel9.aarch64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel10.3.x86_64.rpm pgdg 0.43.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.43.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.43.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.43.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.43.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.43.0 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.43.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.42.0-2PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.42.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.42.0-2PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 30.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.42.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.42.0-1PGSTY.el10.x86_64.rpm pigsty 0.42.0 46.0KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/semver_15-0.42.0-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.42.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.42.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.42.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.42.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.42.0 30.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.42.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel10.2.x86_64.rpm pgdg 0.41.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.41.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel10.1.x86_64.rpm pgdg 0.41.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.41.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.41.0-1PGDG.rhel10.0.x86_64.rpm pgdg 0.41.0 28.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.41.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.x86_64 15 semver_15 semver_15-0.40.0-1PGDG.rhel10.x86_64.rpm pgdg 0.40.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/semver_15-0.40.0-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel10.3.aarch64.rpm pgdg 0.43.0 30.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.43.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.43.0 30.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.43.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.43.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.43.0 30.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.43.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.42.0-2PGDG.rhel10.2.aarch64.rpm pgdg 0.42.0 30.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.42.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.42.0-2PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 30.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.42.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.42.0-1PGSTY.el10.aarch64.rpm pigsty 0.42.0 45.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/semver_15-0.42.0-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.42.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.42.0 29.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.42.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel10.2.aarch64.rpm pgdg 0.41.0 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.41.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel10.1.aarch64.rpm pgdg 0.41.0 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.41.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.41.0-1PGDG.rhel10.0.aarch64.rpm pgdg 0.41.0 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.41.0-1PGDG.rhel10.0.aarch64.rpm
@ el10.aarch64 15 semver_15 semver_15-0.40.0-1PGDG.rhel10.aarch64.rpm pgdg 0.40.0 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/semver_15-0.40.0-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg12+1_amd64.deb pgdg 0.43.0 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg12+1_amd64.deb pgdg 0.43.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg12+2_amd64.deb pgdg 0.42.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~bookworm_amd64.deb pigsty 0.42.0 40.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg12+1_arm64.deb pgdg 0.43.0 43.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg12+1_arm64.deb pgdg 0.43.0 43.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg12+2_arm64.deb pgdg 0.42.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~bookworm_arm64.deb pigsty 0.42.0 41.2KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg13+1_amd64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg13+1_amd64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg13+2_amd64.deb pgdg 0.42.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~trixie_amd64.deb pigsty 0.42.0 40.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg13+1_arm64.deb pgdg 0.43.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg13+1_arm64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg13+2_arm64.deb pgdg 0.42.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~trixie_arm64.deb pigsty 0.42.0 40.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg22.04+1_amd64.deb pgdg 0.43.0 43.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg22.04+2_amd64.deb pgdg 0.42.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~jammy_amd64.deb pigsty 0.42.0 37.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg22.04+1_arm64.deb pgdg 0.43.0 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg22.04+1_arm64.deb pgdg 0.43.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg22.04+2_arm64.deb pgdg 0.42.0 42.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~jammy_arm64.deb pigsty 0.42.0 36.9KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg24.04+1_amd64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg24.04+2_amd64.deb pgdg 0.42.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~noble_amd64.deb pigsty 0.42.0 36.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg24.04+1_arm64.deb pgdg 0.43.0 43.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg24.04+2_arm64.deb pgdg 0.42.0 42.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~noble_arm64.deb pigsty 0.42.0 36.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg26.04+1_amd64.deb pgdg 0.43.0 42.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg26.04+2_amd64.deb pgdg 0.42.0 41.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~resolute_amd64.deb pigsty 0.42.0 35.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-2.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-semver postgresql-15-semver_0.43.0-1.pgdg26.04+1_arm64.deb pgdg 0.43.0 42.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.43.0-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1.pgdg26.04+2_arm64.deb pgdg 0.42.0 41.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-semver postgresql-15-semver_0.42.0-1PGSTY~resolute_arm64.deb pigsty 0.42.0 35.9KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/postgresql-semver/postgresql-15-semver_0.42.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_semver` 扩展的 RPM / DEB 包：

```bash
pig build pkg pg_semver         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pg_semver` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_semver
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_semver -v 19  # PG 19
pig ext install -y pg_semver -v 18  # PG 18
pig ext install -y pg_semver -v 17  # PG 17
pig ext install -y pg_semver -v 16  # PG 16
pig ext install -y pg_semver -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y semver_19       # PG 19
dnf install -y semver_18       # PG 18
dnf install -y semver_17       # PG 17
dnf install -y semver_16       # PG 16
dnf install -y semver_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-semver   # PG 19
apt install -y postgresql-18-semver   # PG 18
apt install -y postgresql-17-semver   # PG 17
apt install -y postgresql-16-semver   # PG 16
apt install -y postgresql-15-semver   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "semver";
```

## 用法

来源：

- [doc/semver.md](https://api.pgxn.org/src/semver/semver-0.43.0/doc/semver.md)
- [Changes](https://api.pgxn.org/src/semver/semver-0.43.0/Changes)
- [semver.control](https://api.pgxn.org/src/semver/semver-0.43.0/semver.control)
- [sql/semver.sql](https://api.pgxn.org/src/semver/semver-0.43.0/sql/semver.sql)

`semver` 提供符合语义版本 2.0.0 的数据类型、比较运算符及 `semverrange` 范围类型。0.43.0 保留 0.42.0 引入的哈希行为；使用更早哈希语义创建的索引仍需按历史要求执行 REINDEX。

### 核心用法

```sql
CREATE EXTENSION semver;
SELECT '1.2.0'::semver > '1.2.0-b1'::semver;
SELECT '1.2.0'::semver = '1.2.0+build1'::semver;
SELECT to_semver('1.0'), is_semver('1.2.0');
SELECT get_semver_major('4.2.0'::semver);
SELECT '1.0.5'::semver <@ '[1.0.0,2.0.0)'::semverrange;
```

### 运行边界

`semver(text)` 及从 `text` 进行的类型转换要求合法的语义版本，`to_semver(text)` 提供较宽松的转换，`is_semver(text)` 检查格式有效性。`get_semver_major`、`get_semver_minor` 和 `get_semver_patch` 返回整数形式的版本部分，`get_semver_prerelease` 返回预发布文本。也支持从 `numeric`、`real`、`double precision`、`integer`、`bigint` 和 `smallint` 转换。0.43.0 保留 0.42.0 对 Infinity 和 NaN 的拒绝行为，而不再产生格式错误的版本。

比较运算符 `=`、`<>`、`<`、`<=`、`>`、`>=` 以及 `MIN(semver)` 和 `MAX(semver)` 遵循语义版本顺序。预发布版排在对应正式版之前，构建元数据不影响优先级。支持 Btree 和哈希索引，`semverrange` 支持标准范围操作。

此原生扩展不受信任，需要管理员安装。安装 0.43.0 后，执行 `ALTER EXTENSION semver UPDATE`，并对所有包含 semver 键的已有哈希索引执行 REINDEX。仅更新扩展的 SQL 定义不会修复哈希变化带来的索引不兼容。本版还修正了以数字开头的字母数字预发布标识符排序，以及含多个加号的字符串校验。从较老版本升级时，还需检查上游兼容性说明，处理旧版曾接受的非法值。
