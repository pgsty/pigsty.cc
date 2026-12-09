---
title: "plproxy"
linkTitle: "plproxy"
description: "作为过程语言实现的数据库分区"
weight: 2520
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/plproxy/plproxy">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">plproxy/plproxy</div>
    <div class="ext-card__desc">https://github.com/plproxy/plproxy</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/plproxy-2.12.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">plproxy-2.12.0.tar.gz</div>
    <div class="ext-card__desc">plproxy-2.12.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`plproxy`**](/ext/e/plproxy) | `2.12.0` | <a class="ext-badge ext-badge--cate olap" href="/ext/cate/olap">OLAP</a> | <a class="ext-badge ext-badge--license isc" href="/ext/license#isc">ISC</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 2520  | [**`plproxy`**](/ext/e/plproxy) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`postgres_fdw`](/ext/e/postgres_fdw) [`pgspider_ext`](/ext/e/pgspider_ext) [`pgactive`](/ext/e/pgactive) [`citus`](/ext/e/citus) [`spock`](/ext/e/spock) [`db_migrator`](/ext/e/db_migrator) [`dblink`](/ext/e/dblink) [`pglogical`](/ext/e/pglogical) [`mimeo`](/ext/e/mimeo) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PGDG RPM and DEB packages are aligned at 2.12.0. Upstream COPYRIGHT text matches ISC.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#olap) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.12.0` | {{< pgvers "19,18,17,16,15" >}} | `plproxy` | - |
| [**RPM**](/ext/rpm#olap) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.12.0` | {{< pgvers "19,18,17,16,15" >}} | `plproxy_$v` | - |
| [**DEB**](/ext/deb#olap) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.12.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-plproxy` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 2 | AVAIL PGDG 2.12.0 4 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 2 | AVAIL PGDG 2.12.0 4 |
| el9.x86_64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 7 | AVAIL PGDG 2.12.0 7 | AVAIL PGDG 2.12.0 6 | AVAIL PGDG 2.12.0 8 |
| el9.aarch64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 7 | AVAIL PGDG 2.12.0 7 | AVAIL PGDG 2.12.0 6 | AVAIL PGDG 2.12.0 8 |
| el10.x86_64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 7 | AVAIL PGDG 2.12.0 7 | AVAIL PGDG 2.12.0 7 | AVAIL PGDG 2.12.0 7 |
| el10.aarch64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 7 | AVAIL PGDG 2.12.0 7 | AVAIL PGDG 2.12.0 7 | AVAIL PGDG 2.12.0 7 |
| d12.x86_64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 |
| d12.aarch64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 |
| d13.x86_64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 |
| d13.aarch64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 |
| u22.x86_64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 |
| u22.aarch64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 |
| u24.x86_64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 |
| u24.aarch64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 |
| u26.x86_64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 |
| u26.aarch64 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 | AVAIL PGDG 2.12.0 3 |
@ el9.x86_64 19 plproxy_19 plproxy_19-2.12.0-5PGDG.rhel9.9.x86_64.rpm pgdg 2.12.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/plproxy_19-2.12.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 plproxy_19 plproxy_19-2.12.0-5PGDG.rhel9.8.x86_64.rpm pgdg 2.12.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/plproxy_19-2.12.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 plproxy_19 plproxy_19-2.12.0-5PGDG.rhel9.7.x86_64.rpm pgdg 2.12.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/plproxy_19-2.12.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 plproxy_19 plproxy_19-2.12.0-5PGDG.rhel9.9.aarch64.rpm pgdg 2.12.0 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/plproxy_19-2.12.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 plproxy_19 plproxy_19-2.12.0-5PGDG.rhel9.8.aarch64.rpm pgdg 2.12.0 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/plproxy_19-2.12.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 plproxy_19 plproxy_19-2.12.0-5PGDG.rhel9.7.aarch64.rpm pgdg 2.12.0 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/plproxy_19-2.12.0-5PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 plproxy_19 plproxy_19-2.12.0-5PGDG.rhel10.3.x86_64.rpm pgdg 2.12.0 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/plproxy_19-2.12.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 plproxy_19 plproxy_19-2.12.0-5PGDG.rhel10.2.x86_64.rpm pgdg 2.12.0 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/plproxy_19-2.12.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 plproxy_19 plproxy_19-2.12.0-5PGDG.rhel10.1.x86_64.rpm pgdg 2.12.0 47.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/plproxy_19-2.12.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 plproxy_19 plproxy_19-2.12.0-5PGDG.rhel10.3.aarch64.rpm pgdg 2.12.0 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/plproxy_19-2.12.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 plproxy_19 plproxy_19-2.12.0-5PGDG.rhel10.2.aarch64.rpm pgdg 2.12.0 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/plproxy_19-2.12.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 plproxy_19 plproxy_19-2.12.0-5PGDG.rhel10.1.aarch64.rpm pgdg 2.12.0 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/plproxy_19-2.12.0-5PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-2.pgdg12+1_amd64.deb pgdg 2.12.0 134.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg12+3_amd64.deb pgdg 2.12.0 134.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg12+3_amd64.deb
@ d12.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg12+2_amd64.deb pgdg 2.12.0 134.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-2.pgdg12+1_arm64.deb pgdg 2.12.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg12+3_arm64.deb pgdg 2.12.0 130.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg12+3_arm64.deb
@ d12.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg12+2_arm64.deb pgdg 2.12.0 130.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-2.pgdg13+1_amd64.deb pgdg 2.12.0 134.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg13+3_amd64.deb pgdg 2.12.0 134.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg13+3_amd64.deb
@ d13.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg13+2_amd64.deb pgdg 2.12.0 134.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-2.pgdg13+1_arm64.deb pgdg 2.12.0 130.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg13+3_arm64.deb pgdg 2.12.0 130.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg13+3_arm64.deb
@ d13.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg13+2_arm64.deb pgdg 2.12.0 130.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-2.pgdg22.04+1_amd64.deb pgdg 2.12.0 138.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg22.04+3_amd64.deb pgdg 2.12.0 138.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg22.04+2_amd64.deb pgdg 2.12.0 138.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-2.pgdg22.04+1_arm64.deb pgdg 2.12.0 134.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg22.04+3_arm64.deb pgdg 2.12.0 134.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg22.04+2_arm64.deb pgdg 2.12.0 134.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-2.pgdg24.04+1_amd64.deb pgdg 2.12.0 132.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg24.04+3_amd64.deb pgdg 2.12.0 132.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg24.04+2_amd64.deb pgdg 2.12.0 132.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-2.pgdg24.04+1_arm64.deb pgdg 2.12.0 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg24.04+3_arm64.deb pgdg 2.12.0 129.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg24.04+2_arm64.deb pgdg 2.12.0 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-2.pgdg26.04+1_amd64.deb pgdg 2.12.0 130.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg26.04+3_amd64.deb pgdg 2.12.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg26.04+2_amd64.deb pgdg 2.12.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-2.pgdg26.04+1_arm64.deb pgdg 2.12.0 127.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg26.04+3_arm64.deb pgdg 2.12.0 127.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 19 postgresql-19-plproxy postgresql-19-plproxy_2.12.0-1.pgdg26.04+2_arm64.deb pgdg 2.12.0 127.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-19-plproxy_2.12.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel8.10.x86_64.rpm pgdg 2.12.0 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/plproxy_18-2.12.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 plproxy_18 plproxy_18-2.12.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.12.0 48.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/plproxy_18-2.12.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 plproxy_18 plproxy_18-2.11.0-4PGDG.rhel8.x86_64.rpm pgdg 2.11.0 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/plproxy_18-2.11.0-4PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel8.10.aarch64.rpm pgdg 2.12.0 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/plproxy_18-2.12.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 plproxy_18 plproxy_18-2.12.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.12.0 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/plproxy_18-2.12.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 plproxy_18 plproxy_18-2.11.0-4PGDG.rhel8.aarch64.rpm pgdg 2.11.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/plproxy_18-2.11.0-4PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel9.9.x86_64.rpm pgdg 2.12.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/plproxy_18-2.12.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel9.8.x86_64.rpm pgdg 2.12.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/plproxy_18-2.12.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel9.7.x86_64.rpm pgdg 2.12.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/plproxy_18-2.12.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 plproxy_18 plproxy_18-2.12.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.12.0 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/plproxy_18-2.12.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 plproxy_18 plproxy_18-2.12.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.12.0 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/plproxy_18-2.12.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 plproxy_18 plproxy_18-2.11.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.11.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/plproxy_18-2.11.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 plproxy_18 plproxy_18-2.11.0-4PGDG.rhel9.x86_64.rpm pgdg 2.11.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/plproxy_18-2.11.0-4PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel9.9.aarch64.rpm pgdg 2.12.0 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/plproxy_18-2.12.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel9.8.aarch64.rpm pgdg 2.12.0 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/plproxy_18-2.12.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel9.7.aarch64.rpm pgdg 2.12.0 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/plproxy_18-2.12.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 plproxy_18 plproxy_18-2.12.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.12.0 43.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/plproxy_18-2.12.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 plproxy_18 plproxy_18-2.12.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.12.0 43.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/plproxy_18-2.12.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 plproxy_18 plproxy_18-2.11.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.11.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/plproxy_18-2.11.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 plproxy_18 plproxy_18-2.11.0-4PGDG.rhel9.aarch64.rpm pgdg 2.11.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/plproxy_18-2.11.0-4PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel10.3.x86_64.rpm pgdg 2.12.0 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/plproxy_18-2.12.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel10.2.x86_64.rpm pgdg 2.12.0 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/plproxy_18-2.12.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel10.1.x86_64.rpm pgdg 2.12.0 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/plproxy_18-2.12.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 plproxy_18 plproxy_18-2.12.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.12.0 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/plproxy_18-2.12.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 plproxy_18 plproxy_18-2.12.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.12.0 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/plproxy_18-2.12.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 plproxy_18 plproxy_18-2.11.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.11.0 46.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/plproxy_18-2.11.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 plproxy_18 plproxy_18-2.11.0-4PGDG.rhel10.x86_64.rpm pgdg 2.11.0 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/plproxy_18-2.11.0-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel10.3.aarch64.rpm pgdg 2.12.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/plproxy_18-2.12.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel10.2.aarch64.rpm pgdg 2.12.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/plproxy_18-2.12.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 plproxy_18 plproxy_18-2.12.0-5PGDG.rhel10.1.aarch64.rpm pgdg 2.12.0 45.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/plproxy_18-2.12.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 plproxy_18 plproxy_18-2.12.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.12.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/plproxy_18-2.12.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 plproxy_18 plproxy_18-2.12.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.12.0 45.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/plproxy_18-2.12.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 plproxy_18 plproxy_18-2.11.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.11.0 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/plproxy_18-2.11.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 plproxy_18 plproxy_18-2.11.0-4PGDG.rhel10.aarch64.rpm pgdg 2.11.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/plproxy_18-2.11.0-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-2.pgdg12+1_amd64.deb pgdg 2.12.0 134.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg12+3_amd64.deb pgdg 2.12.0 134.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg12+3_amd64.deb
@ d12.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg12+2_amd64.deb pgdg 2.12.0 134.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-2.pgdg12+1_arm64.deb pgdg 2.12.0 130.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg12+3_arm64.deb pgdg 2.12.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg12+3_arm64.deb
@ d12.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg12+2_arm64.deb pgdg 2.12.0 130.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-2.pgdg13+1_amd64.deb pgdg 2.12.0 134.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg13+3_amd64.deb pgdg 2.12.0 134.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg13+3_amd64.deb
@ d13.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg13+2_amd64.deb pgdg 2.12.0 134.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-2.pgdg13+1_arm64.deb pgdg 2.12.0 131.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg13+3_arm64.deb pgdg 2.12.0 130.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg13+3_arm64.deb
@ d13.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg13+2_arm64.deb pgdg 2.12.0 130.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-2.pgdg22.04+1_amd64.deb pgdg 2.12.0 138.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg22.04+3_amd64.deb pgdg 2.12.0 138.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg22.04+2_amd64.deb pgdg 2.12.0 138.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-2.pgdg22.04+1_arm64.deb pgdg 2.12.0 134.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg22.04+3_arm64.deb pgdg 2.12.0 134.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg22.04+2_arm64.deb pgdg 2.12.0 134.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-2.pgdg24.04+1_amd64.deb pgdg 2.12.0 132.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg24.04+3_amd64.deb pgdg 2.12.0 132.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg24.04+2_amd64.deb pgdg 2.12.0 132.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-2.pgdg24.04+1_arm64.deb pgdg 2.12.0 129.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg24.04+3_arm64.deb pgdg 2.12.0 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg24.04+2_arm64.deb pgdg 2.12.0 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-2.pgdg26.04+1_amd64.deb pgdg 2.12.0 130.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg26.04+3_amd64.deb pgdg 2.12.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg26.04+2_amd64.deb pgdg 2.12.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-2.pgdg26.04+1_arm64.deb pgdg 2.12.0 127.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg26.04+3_arm64.deb pgdg 2.12.0 127.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 18 postgresql-18-plproxy postgresql-18-plproxy_2.12.0-1.pgdg26.04+2_arm64.deb pgdg 2.12.0 127.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-18-plproxy_2.12.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel8.10.x86_64.rpm pgdg 2.12.0 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/plproxy_17-2.12.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 plproxy_17 plproxy_17-2.12.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.12.0 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/plproxy_17-2.12.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 plproxy_17 plproxy_17-2.11.0-2PGDG.rhel8.x86_64.rpm pgdg 2.11.0 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/plproxy_17-2.11.0-2PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel8.10.aarch64.rpm pgdg 2.12.0 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/plproxy_17-2.12.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 plproxy_17 plproxy_17-2.12.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.12.0 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/plproxy_17-2.12.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 plproxy_17 plproxy_17-2.11.0-2PGDG.rhel8.aarch64.rpm pgdg 2.11.0 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/plproxy_17-2.11.0-2PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel9.9.x86_64.rpm pgdg 2.12.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/plproxy_17-2.12.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel9.8.x86_64.rpm pgdg 2.12.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/plproxy_17-2.12.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel9.7.x86_64.rpm pgdg 2.12.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/plproxy_17-2.12.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 plproxy_17 plproxy_17-2.12.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.12.0 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/plproxy_17-2.12.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 plproxy_17 plproxy_17-2.12.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.12.0 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/plproxy_17-2.12.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 plproxy_17 plproxy_17-2.11.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.11.0 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/plproxy_17-2.11.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 plproxy_17 plproxy_17-2.11.0-2PGDG.rhel9.x86_64.rpm pgdg 2.11.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/plproxy_17-2.11.0-2PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel9.9.aarch64.rpm pgdg 2.12.0 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/plproxy_17-2.12.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel9.8.aarch64.rpm pgdg 2.12.0 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/plproxy_17-2.12.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel9.7.aarch64.rpm pgdg 2.12.0 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/plproxy_17-2.12.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 plproxy_17 plproxy_17-2.12.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.12.0 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/plproxy_17-2.12.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 plproxy_17 plproxy_17-2.12.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.12.0 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/plproxy_17-2.12.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 plproxy_17 plproxy_17-2.11.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.11.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/plproxy_17-2.11.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 plproxy_17 plproxy_17-2.11.0-2PGDG.rhel9.aarch64.rpm pgdg 2.11.0 43.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/plproxy_17-2.11.0-2PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel10.3.x86_64.rpm pgdg 2.12.0 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/plproxy_17-2.12.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel10.2.x86_64.rpm pgdg 2.12.0 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/plproxy_17-2.12.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel10.1.x86_64.rpm pgdg 2.12.0 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/plproxy_17-2.12.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 plproxy_17 plproxy_17-2.12.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.12.0 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/plproxy_17-2.12.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 plproxy_17 plproxy_17-2.12.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.12.0 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/plproxy_17-2.12.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 plproxy_17 plproxy_17-2.11.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.11.0 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/plproxy_17-2.11.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 plproxy_17 plproxy_17-2.11.0-4PGDG.rhel10.x86_64.rpm pgdg 2.11.0 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/plproxy_17-2.11.0-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel10.3.aarch64.rpm pgdg 2.12.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/plproxy_17-2.12.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel10.2.aarch64.rpm pgdg 2.12.0 45.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/plproxy_17-2.12.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 plproxy_17 plproxy_17-2.12.0-5PGDG.rhel10.1.aarch64.rpm pgdg 2.12.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/plproxy_17-2.12.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 plproxy_17 plproxy_17-2.12.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.12.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/plproxy_17-2.12.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 plproxy_17 plproxy_17-2.12.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.12.0 44.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/plproxy_17-2.12.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 plproxy_17 plproxy_17-2.11.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.11.0 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/plproxy_17-2.11.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 plproxy_17 plproxy_17-2.11.0-4PGDG.rhel10.aarch64.rpm pgdg 2.11.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/plproxy_17-2.11.0-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-2.pgdg12+1_amd64.deb pgdg 2.12.0 134.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg12+3_amd64.deb pgdg 2.12.0 134.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg12+3_amd64.deb
@ d12.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg12+2_amd64.deb pgdg 2.12.0 133.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-2.pgdg12+1_arm64.deb pgdg 2.12.0 130.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg12+3_arm64.deb pgdg 2.12.0 130.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg12+3_arm64.deb
@ d12.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg12+2_arm64.deb pgdg 2.12.0 130.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-2.pgdg13+1_amd64.deb pgdg 2.12.0 134.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg13+3_amd64.deb pgdg 2.12.0 134.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg13+3_amd64.deb
@ d13.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg13+2_amd64.deb pgdg 2.12.0 134.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-2.pgdg13+1_arm64.deb pgdg 2.12.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg13+3_arm64.deb pgdg 2.12.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg13+3_arm64.deb
@ d13.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg13+2_arm64.deb pgdg 2.12.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-2.pgdg22.04+1_amd64.deb pgdg 2.12.0 152.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg22.04+3_amd64.deb pgdg 2.12.0 152.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg22.04+2_amd64.deb pgdg 2.12.0 152.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-2.pgdg22.04+1_arm64.deb pgdg 2.12.0 148.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg22.04+3_arm64.deb pgdg 2.12.0 148.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg22.04+2_arm64.deb pgdg 2.12.0 148.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-2.pgdg24.04+1_amd64.deb pgdg 2.12.0 132.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg24.04+3_amd64.deb pgdg 2.12.0 132.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg24.04+2_amd64.deb pgdg 2.12.0 132.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-2.pgdg24.04+1_arm64.deb pgdg 2.12.0 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg24.04+3_arm64.deb pgdg 2.12.0 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg24.04+2_arm64.deb pgdg 2.12.0 128.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-2.pgdg26.04+1_amd64.deb pgdg 2.12.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg26.04+3_amd64.deb pgdg 2.12.0 130.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg26.04+2_amd64.deb pgdg 2.12.0 130.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-2.pgdg26.04+1_arm64.deb pgdg 2.12.0 126.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg26.04+3_arm64.deb pgdg 2.12.0 127.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 17 postgresql-17-plproxy postgresql-17-plproxy_2.12.0-1.pgdg26.04+2_arm64.deb pgdg 2.12.0 126.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-17-plproxy_2.12.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel8.10.x86_64.rpm pgdg 2.12.0 49.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/plproxy_16-2.12.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 plproxy_16 plproxy_16-2.12.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.12.0 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/plproxy_16-2.12.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel8.10.aarch64.rpm pgdg 2.12.0 47.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/plproxy_16-2.12.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 plproxy_16 plproxy_16-2.12.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.12.0 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/plproxy_16-2.12.0-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel9.9.x86_64.rpm pgdg 2.12.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/plproxy_16-2.12.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel9.8.x86_64.rpm pgdg 2.12.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/plproxy_16-2.12.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel9.7.x86_64.rpm pgdg 2.12.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/plproxy_16-2.12.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 plproxy_16 plproxy_16-2.12.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.12.0 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/plproxy_16-2.12.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 plproxy_16 plproxy_16-2.12.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.12.0 46.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/plproxy_16-2.12.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 plproxy_16 plproxy_16-2.11.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.11.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/plproxy_16-2.11.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.aarch64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel9.9.aarch64.rpm pgdg 2.12.0 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/plproxy_16-2.12.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel9.8.aarch64.rpm pgdg 2.12.0 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/plproxy_16-2.12.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel9.7.aarch64.rpm pgdg 2.12.0 44.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/plproxy_16-2.12.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 plproxy_16 plproxy_16-2.12.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.12.0 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/plproxy_16-2.12.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 plproxy_16 plproxy_16-2.12.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.12.0 43.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/plproxy_16-2.12.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 plproxy_16 plproxy_16-2.11.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.11.0 43.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/plproxy_16-2.11.0-6PGDG.rhel9.8.aarch64.rpm
@ el10.x86_64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel10.3.x86_64.rpm pgdg 2.12.0 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/plproxy_16-2.12.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel10.2.x86_64.rpm pgdg 2.12.0 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/plproxy_16-2.12.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel10.1.x86_64.rpm pgdg 2.12.0 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/plproxy_16-2.12.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 plproxy_16 plproxy_16-2.12.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.12.0 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/plproxy_16-2.12.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 plproxy_16 plproxy_16-2.12.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.12.0 46.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/plproxy_16-2.12.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 plproxy_16 plproxy_16-2.11.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.11.0 46.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/plproxy_16-2.11.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 plproxy_16 plproxy_16-2.11.0-4PGDG.rhel10.x86_64.rpm pgdg 2.11.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/plproxy_16-2.11.0-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel10.3.aarch64.rpm pgdg 2.12.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/plproxy_16-2.12.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel10.2.aarch64.rpm pgdg 2.12.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/plproxy_16-2.12.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 plproxy_16 plproxy_16-2.12.0-5PGDG.rhel10.1.aarch64.rpm pgdg 2.12.0 45.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/plproxy_16-2.12.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 plproxy_16 plproxy_16-2.12.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.12.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/plproxy_16-2.12.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 plproxy_16 plproxy_16-2.12.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.12.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/plproxy_16-2.12.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 plproxy_16 plproxy_16-2.11.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.11.0 44.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/plproxy_16-2.11.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 plproxy_16 plproxy_16-2.11.0-4PGDG.rhel10.aarch64.rpm pgdg 2.11.0 44.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/plproxy_16-2.11.0-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-2.pgdg12+1_amd64.deb pgdg 2.12.0 134.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg12+3_amd64.deb pgdg 2.12.0 134.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg12+3_amd64.deb
@ d12.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg12+2_amd64.deb pgdg 2.12.0 134.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-2.pgdg12+1_arm64.deb pgdg 2.12.0 130.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg12+3_arm64.deb pgdg 2.12.0 130.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg12+3_arm64.deb
@ d12.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg12+2_arm64.deb pgdg 2.12.0 130.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-2.pgdg13+1_amd64.deb pgdg 2.12.0 134.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg13+3_amd64.deb pgdg 2.12.0 134.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg13+3_amd64.deb
@ d13.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg13+2_amd64.deb pgdg 2.12.0 134.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-2.pgdg13+1_arm64.deb pgdg 2.12.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg13+3_arm64.deb pgdg 2.12.0 130.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg13+3_arm64.deb
@ d13.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg13+2_arm64.deb pgdg 2.12.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-2.pgdg22.04+1_amd64.deb pgdg 2.12.0 152.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg22.04+3_amd64.deb pgdg 2.12.0 152.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg22.04+2_amd64.deb pgdg 2.12.0 152.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-2.pgdg22.04+1_arm64.deb pgdg 2.12.0 148.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg22.04+3_arm64.deb pgdg 2.12.0 148.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg22.04+2_arm64.deb pgdg 2.12.0 148.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-2.pgdg24.04+1_amd64.deb pgdg 2.12.0 132.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg24.04+3_amd64.deb pgdg 2.12.0 132.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg24.04+2_amd64.deb pgdg 2.12.0 132.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-2.pgdg24.04+1_arm64.deb pgdg 2.12.0 128.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg24.04+3_arm64.deb pgdg 2.12.0 128.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg24.04+2_arm64.deb pgdg 2.12.0 128.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-2.pgdg26.04+1_amd64.deb pgdg 2.12.0 130.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg26.04+3_amd64.deb pgdg 2.12.0 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg26.04+2_amd64.deb pgdg 2.12.0 130.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-2.pgdg26.04+1_arm64.deb pgdg 2.12.0 127.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg26.04+3_arm64.deb pgdg 2.12.0 127.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 16 postgresql-16-plproxy postgresql-16-plproxy_2.12.0-1.pgdg26.04+2_arm64.deb pgdg 2.12.0 127.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-16-plproxy_2.12.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel8.10.x86_64.rpm pgdg 2.12.0 50.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/plproxy_15-2.12.0-5PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 plproxy_15 plproxy_15-2.12.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.12.0 50.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/plproxy_15-2.12.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 plproxy_15 plproxy_15-2.11.0-1PGDG.rhel8.x86_64.rpm pgdg 2.11.0 49.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/plproxy_15-2.11.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 plproxy_15 plproxy_15-2.10.0-3.rhel8.x86_64.rpm pgdg 2.10.0 145.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/plproxy_15-2.10.0-3.rhel8.x86_64.rpm
@ el8.aarch64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel8.10.aarch64.rpm pgdg 2.12.0 48.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/plproxy_15-2.12.0-5PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 plproxy_15 plproxy_15-2.12.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.12.0 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/plproxy_15-2.12.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 plproxy_15 plproxy_15-2.11.0-1PGDG.rhel8.aarch64.rpm pgdg 2.11.0 46.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/plproxy_15-2.11.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 plproxy_15 plproxy_15-2.10.0-3.rhel8.aarch64.rpm pgdg 2.10.0 142.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/plproxy_15-2.10.0-3.rhel8.aarch64.rpm
@ el9.x86_64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel9.9.x86_64.rpm pgdg 2.12.0 50.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/plproxy_15-2.12.0-5PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel9.8.x86_64.rpm pgdg 2.12.0 50.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/plproxy_15-2.12.0-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel9.7.x86_64.rpm pgdg 2.12.0 50.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/plproxy_15-2.12.0-5PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 plproxy_15 plproxy_15-2.12.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.12.0 49.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/plproxy_15-2.12.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 plproxy_15 plproxy_15-2.12.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.12.0 49.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/plproxy_15-2.12.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 plproxy_15 plproxy_15-2.11.0-6PGDG.rhel9.8.x86_64.rpm pgdg 2.11.0 49.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/plproxy_15-2.11.0-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 plproxy_15 plproxy_15-2.11.0-1PGDG.rhel9.x86_64.rpm pgdg 2.11.0 49.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/plproxy_15-2.11.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 plproxy_15 plproxy_15-2.10.0-3.rhel9.x86_64.rpm pgdg 2.10.0 146.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/plproxy_15-2.10.0-3.rhel9.x86_64.rpm
@ el9.aarch64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel9.9.aarch64.rpm pgdg 2.12.0 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/plproxy_15-2.12.0-5PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel9.8.aarch64.rpm pgdg 2.12.0 48.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/plproxy_15-2.12.0-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel9.7.aarch64.rpm pgdg 2.12.0 48.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/plproxy_15-2.12.0-5PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 plproxy_15 plproxy_15-2.12.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.12.0 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/plproxy_15-2.12.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 plproxy_15 plproxy_15-2.12.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.12.0 47.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/plproxy_15-2.12.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 plproxy_15 plproxy_15-2.11.0-6PGDG.rhel9.8.aarch64.rpm pgdg 2.11.0 47.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/plproxy_15-2.11.0-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 plproxy_15 plproxy_15-2.11.0-1PGDG.rhel9.aarch64.rpm pgdg 2.11.0 46.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/plproxy_15-2.11.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 plproxy_15 plproxy_15-2.10.0-3.rhel9.aarch64.rpm pgdg 2.10.0 144.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/plproxy_15-2.10.0-3.rhel9.aarch64.rpm
@ el10.x86_64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel10.3.x86_64.rpm pgdg 2.12.0 50.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/plproxy_15-2.12.0-5PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel10.2.x86_64.rpm pgdg 2.12.0 50.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/plproxy_15-2.12.0-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel10.1.x86_64.rpm pgdg 2.12.0 50.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/plproxy_15-2.12.0-5PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 plproxy_15 plproxy_15-2.12.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.12.0 49.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/plproxy_15-2.12.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 plproxy_15 plproxy_15-2.12.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.12.0 49.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/plproxy_15-2.12.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 plproxy_15 plproxy_15-2.11.0-6PGDG.rhel10.2.x86_64.rpm pgdg 2.11.0 49.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/plproxy_15-2.11.0-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 plproxy_15 plproxy_15-2.11.0-4PGDG.rhel10.x86_64.rpm pgdg 2.11.0 49.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/plproxy_15-2.11.0-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel10.3.aarch64.rpm pgdg 2.12.0 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/plproxy_15-2.12.0-5PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel10.2.aarch64.rpm pgdg 2.12.0 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/plproxy_15-2.12.0-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 plproxy_15 plproxy_15-2.12.0-5PGDG.rhel10.1.aarch64.rpm pgdg 2.12.0 48.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/plproxy_15-2.12.0-5PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 plproxy_15 plproxy_15-2.12.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.12.0 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/plproxy_15-2.12.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 plproxy_15 plproxy_15-2.12.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.12.0 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/plproxy_15-2.12.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 plproxy_15 plproxy_15-2.11.0-6PGDG.rhel10.2.aarch64.rpm pgdg 2.11.0 47.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/plproxy_15-2.11.0-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 plproxy_15 plproxy_15-2.11.0-4PGDG.rhel10.aarch64.rpm pgdg 2.11.0 48.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/plproxy_15-2.11.0-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-2.pgdg12+1_amd64.deb pgdg 2.12.0 135.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg12+3_amd64.deb pgdg 2.12.0 135.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg12+3_amd64.deb
@ d12.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg12+2_amd64.deb pgdg 2.12.0 135.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-2.pgdg12+1_arm64.deb pgdg 2.12.0 131.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg12+3_arm64.deb pgdg 2.12.0 131.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg12+3_arm64.deb
@ d12.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg12+2_arm64.deb pgdg 2.12.0 131.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-2.pgdg13+1_amd64.deb pgdg 2.12.0 135.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg13+3_amd64.deb pgdg 2.12.0 135.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg13+3_amd64.deb
@ d13.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg13+2_amd64.deb pgdg 2.12.0 135.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-2.pgdg13+1_arm64.deb pgdg 2.12.0 131.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg13+3_arm64.deb pgdg 2.12.0 131.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg13+3_arm64.deb
@ d13.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg13+2_arm64.deb pgdg 2.12.0 131.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-2.pgdg22.04+1_amd64.deb pgdg 2.12.0 154.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg22.04+3_amd64.deb pgdg 2.12.0 154.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg22.04+2_amd64.deb pgdg 2.12.0 154.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-2.pgdg22.04+1_arm64.deb pgdg 2.12.0 151.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg22.04+3_arm64.deb pgdg 2.12.0 151.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg22.04+2_arm64.deb pgdg 2.12.0 150.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-2.pgdg24.04+1_amd64.deb pgdg 2.12.0 134.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg24.04+3_amd64.deb pgdg 2.12.0 134.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg24.04+2_amd64.deb pgdg 2.12.0 134.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-2.pgdg24.04+1_arm64.deb pgdg 2.12.0 131.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg24.04+3_arm64.deb pgdg 2.12.0 131.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg24.04+2_arm64.deb pgdg 2.12.0 131.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-2.pgdg26.04+1_amd64.deb pgdg 2.12.0 133.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg26.04+3_amd64.deb pgdg 2.12.0 133.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg26.04+2_amd64.deb pgdg 2.12.0 133.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-2.pgdg26.04+1_arm64.deb pgdg 2.12.0 129.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg26.04+3_arm64.deb pgdg 2.12.0 129.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 15 postgresql-15-plproxy postgresql-15-plproxy_2.12.0-1.pgdg26.04+2_arm64.deb pgdg 2.12.0 129.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plproxy/postgresql-15-plproxy_2.12.0-1.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `plproxy` 扩展的 RPM / DEB 包：

```bash
pig build pkg plproxy         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `plproxy` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install plproxy
```

```bash {tab="pig" value="pig"}
pig ext install -y plproxy -v 19  # PG 19
pig ext install -y plproxy -v 18  # PG 18
pig ext install -y plproxy -v 17  # PG 17
pig ext install -y plproxy -v 16  # PG 16
pig ext install -y plproxy -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y plproxy_19       # PG 19
dnf install -y plproxy_18       # PG 18
dnf install -y plproxy_17       # PG 17
dnf install -y plproxy_16       # PG 16
dnf install -y plproxy_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-plproxy   # PG 19
apt install -y postgresql-18-plproxy   # PG 18
apt install -y postgresql-17-plproxy   # PG 17
apt install -y postgresql-16-plproxy   # PG 16
apt install -y postgresql-15-plproxy   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "plproxy";
```

## 用法

来源：

- [PL/Proxy 2.12.0 README](https://github.com/plproxy/plproxy/blob/v2.12.0/README.md)
- [PL/Proxy语言语法](https://github.com/plproxy/plproxy/blob/v2.12.0/doc/syntax.md)
- [PL/Proxy集群配置](https://github.com/plproxy/plproxy/blob/v2.12.0/doc/config.md)
- [PL/Proxy 2.12.0 发行版](https://github.com/plproxy/plproxy/releases/tag/v2.12.0)

PL/Proxy 是一个 PostgreSQL 的过程语言处理程序，它允许在不同的 PostgreSQL 数据库之间进行远程过程调用，并可选地实现分片。

### 创建扩展

```sql
CREATE EXTENSION plproxy;
```

### 语言语句

PL/Proxy 函数使用四种类型的语句：

**集群选择** —— 连接到一个预配置的集群：

```sql
CREATE FUNCTION get_user(i_id int) RETURNS SETOF users AS $$
    CLUSTER 'mycluster';
    RUN ON i_id;
$$ LANGUAGE plproxy;
```

**直接连接** —— 使用连接字符串：

```sql
CREATE FUNCTION get_config(key text) RETURNS text AS $$
    CONNECT 'host=remotehost dbname=config';
    SELECT val FROM config WHERE key = $1;
$$ LANGUAGE plproxy;
```

### 执行模式

**RUN ON hash** —— 基于哈希值路由到特定分区：

```sql
CREATE FUNCTION get_user_settings(i_username text) RETURNS SETOF user_settings AS $$
    RUN ON namehash(i_username);
$$ LANGUAGE plproxy;
```

**RUN ON ALL** —— 并行执行在所有数据库上：

```sql
CREATE FUNCTION get_all_counts() RETURNS SETOF record AS $$
    RUN ON ALL;
    SELECT count(*) FROM users;
$$ LANGUAGE plproxy;
```

**RUN ON ANY** —— 随机选择一个服务器：

```sql
CREATE FUNCTION get_random_quote() RETURNS text AS $$
    RUN ON ANY;
    SELECT quote FROM quotes ORDER BY random() LIMIT 1;
$$ LANGUAGE plproxy;
```

### 集群配置

集群通过 SQL/MED（外部数据管理）进行配置：

```sql
CREATE SERVER mycluster FOREIGN DATA WRAPPER plproxy
    OPTIONS (
        connection_lifetime '1800',
        p0 'host=node0 dbname=mydb',
        p1 'host=node1 dbname=mydb',
        p2 'host=node2 dbname=mydb',
        p3 'host=node3 dbname=mydb'
    );

CREATE USER MAPPING FOR CURRENT_USER
    SERVER mycluster
    OPTIONS (user 'proxy_user', password 'secret');
```

### 注意事项

- PL/Proxy 路由函数调用，而不是任意的跨数据库事务。设计远程函数时要确保其具有重试安全性，并明确事务边界。
- 集群定义和用户映射可能会暴露连接细节；保护系统目录访问并优先使用受限的远程角色。
- 2.12.0 版本修复了 `SELECT` 中引用标识符解析问题、`plproxy_fdw_validator` 中的空指针问题、Windows 构建问题以及与 PostgreSQL 19 的兼容性。现有 SQL 对象不需要新的使用模式，但从旧版本扩展升级的数据应运行相应的 `ALTER EXTENSION plproxy UPDATE` 路径。
