---
title: "asn1oid"
linkTitle: "asn1oid"
description: "ASN1OID数据类型支持"
weight: 3620
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/df7cb/pgsql-asn1oid">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">df7cb/pgsql-asn1oid</div>
    <div class="ext-card__desc">https://github.com/df7cb/pgsql-asn1oid</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pgsql-asn1oid-1.6.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pgsql-asn1oid-1.6.tar.gz</div>
    <div class="ext-card__desc">pgsql-asn1oid-1.6.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`asn1oid`**](/ext/e/asn1oid) | `1.6` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license gpl30" href="/ext/license#gpl30">GPL-3.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3620  | [**`asn1oid`**](/ext/e/asn1oid) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`isn`](/ext/e/isn) [`uri`](/ext/e/uri) [`country`](/ext/e/country) [`emailaddr`](/ext/e/emailaddr) [`pg_html5_email_address`](/ext/e/pg_html5_email_address) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `1.6` | {{< pgvers "19,18,17,16,15" >}} | `asn1oid` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.6` | {{< pgvers "19,18,17,16,15" >}} | `asn1oid_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.6` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-asn1oid` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 |
| el9.x86_64 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 |
| el9.aarch64 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 |
| el10.x86_64 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 |
| el10.aarch64 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 | AVAIL PIGSTY 1.6 1 |
| d12.x86_64 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 |
| d12.aarch64 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 |
| d13.x86_64 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 |
| d13.aarch64 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 |
| u22.x86_64 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 |
| u22.aarch64 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 |
| u24.x86_64 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 |
| u24.aarch64 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 |
| u26.x86_64 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 |
| u26.aarch64 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 | AVAIL PGDG 1.6 3 |
@ el9.x86_64 19 asn1oid_19 asn1oid_19-1.6-3PGSTY.el9.x86_64.rpm pigsty 1.6 21.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/asn1oid_19-1.6-3PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 asn1oid_19 asn1oid_19-1.6-3PGSTY.el9.aarch64.rpm pigsty 1.6 21.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/asn1oid_19-1.6-3PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 asn1oid_19 asn1oid_19-1.6-3PGSTY.el10.x86_64.rpm pigsty 1.6 20.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/asn1oid_19-1.6-3PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 asn1oid_19 asn1oid_19-1.6-3PGSTY.el10.aarch64.rpm pigsty 1.6 20.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/asn1oid_19-1.6-3PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-4.pgdg12+1_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-4.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg12+2_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg12+1_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-4.pgdg12+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-4.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg12+2_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg12+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-4.pgdg13+1_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-4.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg13+2_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg13+1_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-4.pgdg13+1_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-4.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg13+2_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg13+1_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-4.pgdg22.04+1_amd64.deb pgdg 1.6 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg22.04+2_amd64.deb pgdg 1.6 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg22.04+1_amd64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-4.pgdg22.04+1_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg22.04+2_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg22.04+1_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-4.pgdg24.04+1_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg24.04+2_amd64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg24.04+1_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-4.pgdg24.04+1_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg24.04+2_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg24.04+1_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-4.pgdg26.04+1_amd64.deb pgdg 1.6 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg26.04+2_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg26.04+1_amd64.deb pgdg 1.6 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-4.pgdg26.04+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg26.04+2_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-asn1oid postgresql-19-asn1oid_1.6-3.pgdg26.04+1_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-19-asn1oid_1.6-3.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 asn1oid_18 asn1oid_18-1.6-3PGSTY.el8.x86_64.rpm pigsty 1.6 20.6KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/asn1oid_18-1.6-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 asn1oid_18 asn1oid_18-1.6-3PGSTY.el8.aarch64.rpm pigsty 1.6 20.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/asn1oid_18-1.6-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 asn1oid_18 asn1oid_18-1.6-3PGSTY.el9.x86_64.rpm pigsty 1.6 21.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/asn1oid_18-1.6-3PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 asn1oid_18 asn1oid_18-1.6-3PGSTY.el9.aarch64.rpm pigsty 1.6 21.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/asn1oid_18-1.6-3PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 asn1oid_18 asn1oid_18-1.6-3PGSTY.el10.x86_64.rpm pigsty 1.6 20.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/asn1oid_18-1.6-3PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 asn1oid_18 asn1oid_18-1.6-3PGSTY.el10.aarch64.rpm pigsty 1.6 20.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/asn1oid_18-1.6-3PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-4.pgdg12+1_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-4.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg12+2_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg12+1_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-4.pgdg12+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-4.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg12+2_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg12+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-4.pgdg13+1_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-4.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg13+2_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg13+1_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-4.pgdg13+1_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-4.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg13+2_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg13+1_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-4.pgdg22.04+1_amd64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg22.04+2_amd64.deb pgdg 1.6 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg22.04+1_amd64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-4.pgdg22.04+1_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg22.04+2_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg22.04+1_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-4.pgdg24.04+1_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg24.04+2_amd64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg24.04+1_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-4.pgdg24.04+1_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg24.04+2_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg24.04+1_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-4.pgdg26.04+1_amd64.deb pgdg 1.6 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg26.04+2_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg26.04+1_amd64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-4.pgdg26.04+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg26.04+2_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-asn1oid postgresql-18-asn1oid_1.6-3.pgdg26.04+1_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-18-asn1oid_1.6-3.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 asn1oid_17 asn1oid_17-1.6-3PGSTY.el8.x86_64.rpm pigsty 1.6 20.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/asn1oid_17-1.6-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 asn1oid_17 asn1oid_17-1.6-3PGSTY.el8.aarch64.rpm pigsty 1.6 20.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/asn1oid_17-1.6-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 asn1oid_17 asn1oid_17-1.6-3PGSTY.el9.x86_64.rpm pigsty 1.6 21.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/asn1oid_17-1.6-3PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 asn1oid_17 asn1oid_17-1.6-3PGSTY.el9.aarch64.rpm pigsty 1.6 21.1KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/asn1oid_17-1.6-3PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 asn1oid_17 asn1oid_17-1.6-3PGSTY.el10.x86_64.rpm pigsty 1.6 20.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/asn1oid_17-1.6-3PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 asn1oid_17 asn1oid_17-1.6-3PGSTY.el10.aarch64.rpm pigsty 1.6 20.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/asn1oid_17-1.6-3PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-4.pgdg12+1_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-4.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg12+2_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg12+1_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-4.pgdg12+1_arm64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-4.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg12+2_arm64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg12+1_arm64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-4.pgdg13+1_amd64.deb pgdg 1.6 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-4.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg13+2_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg13+1_amd64.deb pgdg 1.6 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-4.pgdg13+1_arm64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-4.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg13+2_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg13+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-4.pgdg22.04+1_amd64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg22.04+2_amd64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg22.04+1_amd64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-4.pgdg22.04+1_arm64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg22.04+2_arm64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg22.04+1_arm64.deb pgdg 1.6 13.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-4.pgdg24.04+1_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg24.04+2_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg24.04+1_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-4.pgdg24.04+1_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg24.04+2_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg24.04+1_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-4.pgdg26.04+1_amd64.deb pgdg 1.6 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg26.04+2_amd64.deb pgdg 1.6 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg26.04+1_amd64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-4.pgdg26.04+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg26.04+2_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-asn1oid postgresql-17-asn1oid_1.6-3.pgdg26.04+1_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-17-asn1oid_1.6-3.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 asn1oid_16 asn1oid_16-1.6-3PGSTY.el8.x86_64.rpm pigsty 1.6 20.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/asn1oid_16-1.6-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 16 asn1oid_16 asn1oid_16-1.6-3PGSTY.el8.aarch64.rpm pigsty 1.6 20.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/asn1oid_16-1.6-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 16 asn1oid_16 asn1oid_16-1.6-3PGSTY.el9.x86_64.rpm pigsty 1.6 21.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/asn1oid_16-1.6-3PGSTY.el9.x86_64.rpm
@ el9.aarch64 16 asn1oid_16 asn1oid_16-1.6-3PGSTY.el9.aarch64.rpm pigsty 1.6 21.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/asn1oid_16-1.6-3PGSTY.el9.aarch64.rpm
@ el10.x86_64 16 asn1oid_16 asn1oid_16-1.6-3PGSTY.el10.x86_64.rpm pigsty 1.6 20.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/asn1oid_16-1.6-3PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 asn1oid_16 asn1oid_16-1.6-3PGSTY.el10.aarch64.rpm pigsty 1.6 20.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/asn1oid_16-1.6-3PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-4.pgdg12+1_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-4.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg12+2_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg12+1_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-4.pgdg12+1_arm64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-4.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg12+2_arm64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg12+1_arm64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-4.pgdg13+1_amd64.deb pgdg 1.6 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-4.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg13+2_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg13+1_amd64.deb pgdg 1.6 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-4.pgdg13+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-4.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg13+2_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg13+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-4.pgdg22.04+1_amd64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg22.04+2_amd64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg22.04+1_amd64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-4.pgdg22.04+1_arm64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg22.04+2_arm64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg22.04+1_arm64.deb pgdg 1.6 13.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-4.pgdg24.04+1_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg24.04+2_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg24.04+1_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-4.pgdg24.04+1_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg24.04+2_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg24.04+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-4.pgdg26.04+1_amd64.deb pgdg 1.6 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg26.04+2_amd64.deb pgdg 1.6 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg26.04+1_amd64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-4.pgdg26.04+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg26.04+2_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-asn1oid postgresql-16-asn1oid_1.6-3.pgdg26.04+1_arm64.deb pgdg 1.6 13.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-16-asn1oid_1.6-3.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 asn1oid_15 asn1oid_15-1.6-3PGSTY.el8.x86_64.rpm pigsty 1.6 20.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/asn1oid_15-1.6-3PGSTY.el8.x86_64.rpm
@ el8.aarch64 15 asn1oid_15 asn1oid_15-1.6-3PGSTY.el8.aarch64.rpm pigsty 1.6 20.8KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/asn1oid_15-1.6-3PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 asn1oid_15 asn1oid_15-1.6-3PGSTY.el9.x86_64.rpm pigsty 1.6 21.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/asn1oid_15-1.6-3PGSTY.el9.x86_64.rpm
@ el9.aarch64 15 asn1oid_15 asn1oid_15-1.6-3PGSTY.el9.aarch64.rpm pigsty 1.6 21.0KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/asn1oid_15-1.6-3PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 asn1oid_15 asn1oid_15-1.6-3PGSTY.el10.x86_64.rpm pigsty 1.6 20.9KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/asn1oid_15-1.6-3PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 asn1oid_15 asn1oid_15-1.6-3PGSTY.el10.aarch64.rpm pigsty 1.6 20.9KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/asn1oid_15-1.6-3PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-4.pgdg12+1_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-4.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg12+2_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg12+1_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-4.pgdg12+1_arm64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-4.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg12+2_arm64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg12+1_arm64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-4.pgdg13+1_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-4.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg13+2_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg13+1_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-4.pgdg13+1_arm64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-4.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg13+2_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg13+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-4.pgdg22.04+1_amd64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-4.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg22.04+2_amd64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg22.04+1_amd64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-4.pgdg22.04+1_arm64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-4.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg22.04+2_arm64.deb pgdg 1.6 13.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg22.04+1_arm64.deb pgdg 1.6 13.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-4.pgdg24.04+1_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-4.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg24.04+2_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg24.04+1_amd64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-4.pgdg24.04+1_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-4.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg24.04+2_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg24.04+1_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-4.pgdg26.04+1_amd64.deb pgdg 1.6 12.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-4.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg26.04+2_amd64.deb pgdg 1.6 12.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg26.04+1_amd64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-4.pgdg26.04+1_arm64.deb pgdg 1.6 12.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-4.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg26.04+2_arm64.deb pgdg 1.6 13.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-asn1oid postgresql-15-asn1oid_1.6-3.pgdg26.04+1_arm64.deb pgdg 1.6 13.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pgsql-asn1oid/postgresql-15-asn1oid_1.6-3.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `asn1oid` 扩展的 RPM 包：

```bash
pig build pkg asn1oid         # 构建 RPM 包
```


## 安装

您可以直接安装 `asn1oid` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install asn1oid
```

```bash {tab="pig" value="pig"}
pig ext install -y asn1oid -v 19  # PG 19
pig ext install -y asn1oid -v 18  # PG 18
pig ext install -y asn1oid -v 17  # PG 17
pig ext install -y asn1oid -v 16  # PG 16
pig ext install -y asn1oid -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y asn1oid_19       # PG 19
dnf install -y asn1oid_18       # PG 18
dnf install -y asn1oid_17       # PG 17
dnf install -y asn1oid_16       # PG 16
dnf install -y asn1oid_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-asn1oid   # PG 19
apt install -y postgresql-18-asn1oid   # PG 18
apt install -y postgresql-17-asn1oid   # PG 17
apt install -y postgresql-16-asn1oid   # PG 16
apt install -y postgresql-15-asn1oid   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "asn1oid";
```




## 用法

> [asn1oid: PostgreSQL 的 ASN.1 OID 数据类型](https://github.com/df7cb/pgsql-asn1oid)

`asn1oid` 扩展提供了用于存储和比较 ASN.1 对象标识符（OID）的数据类型。

```sql
CREATE EXTENSION asn1oid;

SELECT '1.3.6.1.4.1'::asn1oid;
   asn1oid
─────────────
 1.3.6.1.4.1
```

### 数据类型

`asn1oid` 类型以点分十进制表示法存储 ASN.1 OID 值（例如 `1.3.6.1.4.1.311`）。这些是 SNMP、LDAP、X.509 证书和其他标准中使用的层级标识符。

### 运算符

支持标准比较运算符用于排序和相等判断：`=`、`<>`、`<`、`>`、`<=`、`>=`。

### 类型转换

该类型支持与 `text` 类型之间的相互转换。
