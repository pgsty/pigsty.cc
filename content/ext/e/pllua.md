---
title: "pllua"
linkTitle: "pllua"
description: "Lua 程序语言"
weight: 3020
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/pllua/pllua">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">pllua/pllua</div>
    <div class="ext-card__desc">https://github.com/pllua/pllua</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pllua-2.0.12.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pllua-2.0.12.tar.gz</div>
    <div class="ext-card__desc">pllua-2.0.12.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pllua`**](/ext/e/pllua) | `2.0` | <a class="ext-badge ext-badge--cate lang" href="/ext/cate/lang">LANG</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3020  | [**`pllua`**](/ext/e/pllua) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pg_catalog` |
| 3021  | [**`hstore_pllua`**](/ext/e/hstore_pllua) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
| 3030  | [**`plluau`**](/ext/e/plluau) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pg_catalog` |
| 3031  | [**`hstore_plluau`**](/ext/e/hstore_plluau) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`plv8`](/ext/e/plv8) [`pljs`](/ext/e/pljs) [`plperl`](/ext/e/plperl) [`plperlu`](/ext/e/plperlu) [`pgwasm`](/ext/e/pgwasm) [`plpython3u`](/ext/e/plpython3u) [`pltcl`](/ext/e/pltcl) [`pg_tle`](/ext/e/pg_tle) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **下游依赖** | [`hstore_pllua`](/ext/e/hstore_pllua) |
{.ext-table .ext-table--rel}


> pkg 2.0.12; SQL 2.0.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `pllua` | - |
| [**RPM**](/ext/rpm#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.0.12` | {{< pgvers "19,18,17,16,15" >}} | `pllua_$v` | - |
| [**DEB**](/ext/deb#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0.12` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pllua` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.0.12 1 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 4 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PIGSTY 2.0.12 1 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 2 |
| el9.x86_64 | AVAIL PIGSTY 2.0.12 1 | AVAIL PIGSTY 2.0.12 1 | AVAIL PGDG 2.0.12 6 | AVAIL PGDG 2.0.12 6 | AVAIL PGDG 2.0.12 7 |
| el9.aarch64 | AVAIL PIGSTY 2.0.12 1 | AVAIL PIGSTY 2.0.12 1 | AVAIL PGDG 2.0.12 6 | AVAIL PGDG 2.0.12 6 | AVAIL PGDG 2.0.12 5 |
| el10.x86_64 | AVAIL PIGSTY 2.0.12 1 | AVAIL PIGSTY 2.0.12 1 | AVAIL PGDG 2.0.12 6 | AVAIL PGDG 2.0.12 6 | AVAIL PGDG 2.0.12 6 |
| el10.aarch64 | AVAIL PIGSTY 2.0.12 1 | AVAIL PIGSTY 2.0.12 1 | AVAIL PGDG 2.0.12 6 | AVAIL PGDG 2.0.12 6 | AVAIL PGDG 2.0.12 6 |
| d12.x86_64 | AVAIL PGDG 2.0.12 1 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 |
| d12.aarch64 | AVAIL PGDG 2.0.12 1 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 |
| d13.x86_64 | AVAIL PGDG 2.0.12 1 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 |
| d13.aarch64 | AVAIL PGDG 2.0.12 1 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 |
| u22.x86_64 | AVAIL PGDG 2.0.12 1 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 |
| u22.aarch64 | AVAIL PGDG 2.0.12 1 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 |
| u24.x86_64 | AVAIL PGDG 2.0.12 1 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 |
| u24.aarch64 | AVAIL PGDG 2.0.12 1 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 |
| u26.x86_64 | AVAIL PGDG 2.0.12 1 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 |
| u26.aarch64 | AVAIL PGDG 2.0.12 1 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 | AVAIL PGDG 2.0.12 3 |
@ el9.x86_64 19 pllua_19 pllua_19-2.0.12-1PGSTY.el9.x86_64.rpm pigsty 2.0.12 367.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pllua_19-2.0.12-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 pllua_19 pllua_19-2.0.12-1PGSTY.el9.aarch64.rpm pigsty 2.0.12 361.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pllua_19-2.0.12-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 pllua_19 pllua_19-2.0.12-1PGSTY.el10.x86_64.rpm pigsty 2.0.12 370.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pllua_19-2.0.12-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 pllua_19 pllua_19-2.0.12-1PGSTY.el10.aarch64.rpm pigsty 2.0.12 363.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pllua_19-2.0.12-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pllua postgresql-19-pllua_2.0.12-9.pgdg12+1_amd64.deb pgdg 2.0.12 349.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-19-pllua_2.0.12-9.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-pllua postgresql-19-pllua_2.0.12-9.pgdg12+1_arm64.deb pgdg 2.0.12 338.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-19-pllua_2.0.12-9.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-pllua postgresql-19-pllua_2.0.12-9.pgdg13+1_amd64.deb pgdg 2.0.12 350.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-19-pllua_2.0.12-9.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-pllua postgresql-19-pllua_2.0.12-9.pgdg13+1_arm64.deb pgdg 2.0.12 338.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-19-pllua_2.0.12-9.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-pllua postgresql-19-pllua_2.0.12-9.pgdg22.04+1_amd64.deb pgdg 2.0.12 356.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-19-pllua_2.0.12-9.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-pllua postgresql-19-pllua_2.0.12-9.pgdg22.04+1_arm64.deb pgdg 2.0.12 343.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-19-pllua_2.0.12-9.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-pllua postgresql-19-pllua_2.0.12-9.pgdg24.04+1_amd64.deb pgdg 2.0.12 349.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-19-pllua_2.0.12-9.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-pllua postgresql-19-pllua_2.0.12-9.pgdg24.04+1_arm64.deb pgdg 2.0.12 337.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-19-pllua_2.0.12-9.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-pllua postgresql-19-pllua_2.0.12-9.pgdg26.04+1_amd64.deb pgdg 2.0.12 346.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-19-pllua_2.0.12-9.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-pllua postgresql-19-pllua_2.0.12-9.pgdg26.04+1_arm64.deb pgdg 2.0.12 334.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-19-pllua_2.0.12-9.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pllua_18 pllua_18-2.0.12-1PGSTY.el8.x86_64.rpm pigsty 2.0.12 362.5KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pllua_18-2.0.12-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 18 pllua_18 pllua_18-2.0.12-1PGSTY.el8.aarch64.rpm pigsty 2.0.12 351.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pllua_18-2.0.12-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 18 pllua_18 pllua_18-2.0.12-1PGSTY.el9.x86_64.rpm pigsty 2.0.12 366.0KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pllua_18-2.0.12-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 18 pllua_18 pllua_18-2.0.12-1PGSTY.el9.aarch64.rpm pigsty 2.0.12 359.9KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pllua_18-2.0.12-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 18 pllua_18 pllua_18-2.0.12-1PGSTY.el10.x86_64.rpm pigsty 2.0.12 369.7KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pllua_18-2.0.12-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 18 pllua_18 pllua_18-2.0.12-1PGSTY.el10.aarch64.rpm pigsty 2.0.12 363.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pllua_18-2.0.12-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-9.pgdg12+1_amd64.deb pgdg 2.0.12 349.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-9.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-8.pgdg12+1_amd64.deb pgdg 2.0.12 348.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-8.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-7.pgdg12+1_amd64.deb pgdg 2.0.12 347.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-7.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-9.pgdg12+1_arm64.deb pgdg 2.0.12 337.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-9.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-8.pgdg12+1_arm64.deb pgdg 2.0.12 337.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-8.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-7.pgdg12+1_arm64.deb pgdg 2.0.12 336.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-7.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-9.pgdg13+1_amd64.deb pgdg 2.0.12 350.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-9.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-8.pgdg13+1_amd64.deb pgdg 2.0.12 349.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-8.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-7.pgdg13+1_amd64.deb pgdg 2.0.12 348.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-7.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-9.pgdg13+1_arm64.deb pgdg 2.0.12 337.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-9.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-8.pgdg13+1_arm64.deb pgdg 2.0.12 337.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-8.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-7.pgdg13+1_arm64.deb pgdg 2.0.12 336.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-7.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-9.pgdg22.04+1_amd64.deb pgdg 2.0.12 356.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-9.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-8.pgdg22.04+1_amd64.deb pgdg 2.0.12 356.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-8.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-7.pgdg22.04+1_amd64.deb pgdg 2.0.12 354.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-7.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-9.pgdg22.04+1_arm64.deb pgdg 2.0.12 343.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-9.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-8.pgdg22.04+1_arm64.deb pgdg 2.0.12 343.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-8.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-7.pgdg22.04+1_arm64.deb pgdg 2.0.12 341.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-7.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-9.pgdg24.04+1_amd64.deb pgdg 2.0.12 349.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-9.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-8.pgdg24.04+1_amd64.deb pgdg 2.0.12 348.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-8.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-7.pgdg24.04+1_amd64.deb pgdg 2.0.12 347.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-7.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-9.pgdg24.04+1_arm64.deb pgdg 2.0.12 337.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-9.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-8.pgdg24.04+1_arm64.deb pgdg 2.0.12 336.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-8.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-7.pgdg24.04+1_arm64.deb pgdg 2.0.12 335.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-7.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-9.pgdg26.04+1_amd64.deb pgdg 2.0.12 346.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-9.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-8.pgdg26.04+1_amd64.deb pgdg 2.0.12 346.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-8.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-7.pgdg26.04+1_amd64.deb pgdg 2.0.12 345.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-7.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-9.pgdg26.04+1_arm64.deb pgdg 2.0.12 333.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-9.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-8.pgdg26.04+1_arm64.deb pgdg 2.0.12 333.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-8.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pllua postgresql-18-pllua_2.0.12-7.pgdg26.04+1_arm64.deb pgdg 2.0.12 332.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-18-pllua_2.0.12-7.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel8.10.x86_64.rpm pgdg 2.0.12 121.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pllua_17-2.0.12-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pllua_17 pllua_17-2.0.12-3PGDG.rhel8.x86_64.rpm pgdg 2.0.12 119.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pllua_17-2.0.12-3PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 pllua_17 pllua_17-2.0.12-1PGSTY.el8.x86_64.rpm pigsty 2.0.12 362.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pllua_17-2.0.12-1PGSTY.el8.x86_64.rpm
@ el8.aarch64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel8.10.aarch64.rpm pgdg 2.0.12 112.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pllua_17-2.0.12-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pllua_17 pllua_17-2.0.12-3PGDG.rhel8.aarch64.rpm pgdg 2.0.12 110.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pllua_17-2.0.12-3PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 pllua_17 pllua_17-2.0.12-1PGSTY.el8.aarch64.rpm pigsty 2.0.12 351.3KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pllua_17-2.0.12-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel9.9.x86_64.rpm pgdg 2.0.12 121.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pllua_17-2.0.12-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel9.8.x86_64.rpm pgdg 2.0.12 121.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pllua_17-2.0.12-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel9.7.x86_64.rpm pgdg 2.0.12 121.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pllua_17-2.0.12-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pllua_17 pllua_17-2.0.12-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0.12 120.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pllua_17-2.0.12-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pllua_17 pllua_17-2.0.12-3PGDG.rhel9.x86_64.rpm pgdg 2.0.12 120.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pllua_17-2.0.12-3PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 pllua_17 pllua_17-2.0.12-1PGSTY.el9.x86_64.rpm pigsty 2.0.12 365.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pllua_17-2.0.12-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel9.9.aarch64.rpm pgdg 2.0.12 116.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pllua_17-2.0.12-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel9.8.aarch64.rpm pgdg 2.0.12 116.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pllua_17-2.0.12-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel9.7.aarch64.rpm pgdg 2.0.12 116.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pllua_17-2.0.12-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pllua_17 pllua_17-2.0.12-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0.12 115.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pllua_17-2.0.12-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pllua_17 pllua_17-2.0.12-3PGDG.rhel9.aarch64.rpm pgdg 2.0.12 115.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pllua_17-2.0.12-3PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 pllua_17 pllua_17-2.0.12-1PGSTY.el9.aarch64.rpm pigsty 2.0.12 359.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pllua_17-2.0.12-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel10.3.x86_64.rpm pgdg 2.0.12 123.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pllua_17-2.0.12-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel10.2.x86_64.rpm pgdg 2.0.12 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pllua_17-2.0.12-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel10.1.x86_64.rpm pgdg 2.0.12 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pllua_17-2.0.12-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pllua_17 pllua_17-2.0.12-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0.12 122.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pllua_17-2.0.12-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pllua_17 pllua_17-2.0.12-4PGDG.rhel10.x86_64.rpm pgdg 2.0.12 122.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pllua_17-2.0.12-4PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 pllua_17 pllua_17-2.0.12-1PGSTY.el10.x86_64.rpm pigsty 2.0.12 369.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pllua_17-2.0.12-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel10.3.aarch64.rpm pgdg 2.0.12 118.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pllua_17-2.0.12-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel10.2.aarch64.rpm pgdg 2.0.12 118.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pllua_17-2.0.12-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pllua_17 pllua_17-2.0.12-10PGDG.rhel10.1.aarch64.rpm pgdg 2.0.12 118.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pllua_17-2.0.12-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pllua_17 pllua_17-2.0.12-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0.12 117.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pllua_17-2.0.12-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pllua_17 pllua_17-2.0.12-4PGDG.rhel10.aarch64.rpm pgdg 2.0.12 117.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pllua_17-2.0.12-4PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 pllua_17 pllua_17-2.0.12-1PGSTY.el10.aarch64.rpm pigsty 2.0.12 363.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pllua_17-2.0.12-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-9.pgdg12+1_amd64.deb pgdg 2.0.12 348.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-9.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-8.pgdg12+1_amd64.deb pgdg 2.0.12 348.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-8.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-7.pgdg12+1_amd64.deb pgdg 2.0.12 347.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-7.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-9.pgdg12+1_arm64.deb pgdg 2.0.12 337.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-9.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-8.pgdg12+1_arm64.deb pgdg 2.0.12 336.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-8.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-7.pgdg12+1_arm64.deb pgdg 2.0.12 335.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-7.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-9.pgdg13+1_amd64.deb pgdg 2.0.12 349.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-9.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-8.pgdg13+1_amd64.deb pgdg 2.0.12 348.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-8.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-7.pgdg13+1_amd64.deb pgdg 2.0.12 347.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-7.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-9.pgdg13+1_arm64.deb pgdg 2.0.12 337.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-9.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-8.pgdg13+1_arm64.deb pgdg 2.0.12 336.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-8.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-7.pgdg13+1_arm64.deb pgdg 2.0.12 336.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-7.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-9.pgdg22.04+1_amd64.deb pgdg 2.0.12 395.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-9.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-8.pgdg22.04+1_amd64.deb pgdg 2.0.12 395.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-8.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-7.pgdg22.04+1_amd64.deb pgdg 2.0.12 391.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-7.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-9.pgdg22.04+1_arm64.deb pgdg 2.0.12 383.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-9.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-8.pgdg22.04+1_arm64.deb pgdg 2.0.12 382.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-8.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-7.pgdg22.04+1_arm64.deb pgdg 2.0.12 379.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-7.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-9.pgdg24.04+1_amd64.deb pgdg 2.0.12 348.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-9.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-8.pgdg24.04+1_amd64.deb pgdg 2.0.12 348.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-8.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-7.pgdg24.04+1_amd64.deb pgdg 2.0.12 347.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-7.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-9.pgdg24.04+1_arm64.deb pgdg 2.0.12 336.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-9.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-8.pgdg24.04+1_arm64.deb pgdg 2.0.12 335.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-8.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-7.pgdg24.04+1_arm64.deb pgdg 2.0.12 335.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-7.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-9.pgdg26.04+1_amd64.deb pgdg 2.0.12 345.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-9.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-8.pgdg26.04+1_amd64.deb pgdg 2.0.12 345.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-8.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-7.pgdg26.04+1_amd64.deb pgdg 2.0.12 344.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-7.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-9.pgdg26.04+1_arm64.deb pgdg 2.0.12 332.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-9.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-8.pgdg26.04+1_arm64.deb pgdg 2.0.12 331.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-8.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pllua postgresql-17-pllua_2.0.12-7.pgdg26.04+1_arm64.deb pgdg 2.0.12 331.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-17-pllua_2.0.12-7.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel8.10.x86_64.rpm pgdg 2.0.12 121.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pllua_16-2.0.12-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pllua_16 pllua_16-2.0.12-1PGSTY.el8.x86_64.rpm pigsty 2.0.12 362.0KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pllua_16-2.0.12-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pllua_16 pllua_16-2.0.12-1PGDG.rhel8.x86_64.rpm pgdg 2.0.12 119.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pllua_16-2.0.12-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel8.10.aarch64.rpm pgdg 2.0.12 112.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pllua_16-2.0.12-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pllua_16 pllua_16-2.0.12-1PGSTY.el8.aarch64.rpm pigsty 2.0.12 351.3KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pllua_16-2.0.12-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pllua_16 pllua_16-2.0.12-1PGDG.rhel8.aarch64.rpm pgdg 2.0.12 110.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pllua_16-2.0.12-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel9.9.x86_64.rpm pgdg 2.0.12 121.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pllua_16-2.0.12-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel9.8.x86_64.rpm pgdg 2.0.12 121.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pllua_16-2.0.12-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel9.7.x86_64.rpm pgdg 2.0.12 121.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pllua_16-2.0.12-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pllua_16 pllua_16-2.0.12-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0.12 120.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pllua_16-2.0.12-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pllua_16 pllua_16-2.0.12-1PGSTY.el9.x86_64.rpm pigsty 2.0.12 365.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pllua_16-2.0.12-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pllua_16 pllua_16-2.0.12-1PGDG.rhel9.x86_64.rpm pgdg 2.0.12 120.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pllua_16-2.0.12-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel9.9.aarch64.rpm pgdg 2.0.12 116.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pllua_16-2.0.12-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel9.8.aarch64.rpm pgdg 2.0.12 116.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pllua_16-2.0.12-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel9.7.aarch64.rpm pgdg 2.0.12 116.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pllua_16-2.0.12-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pllua_16 pllua_16-2.0.12-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0.12 115.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pllua_16-2.0.12-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pllua_16 pllua_16-2.0.12-1PGSTY.el9.aarch64.rpm pigsty 2.0.12 359.4KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pllua_16-2.0.12-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pllua_16 pllua_16-2.0.12-1PGDG.rhel9.aarch64.rpm pgdg 2.0.12 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pllua_16-2.0.12-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel10.3.x86_64.rpm pgdg 2.0.12 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pllua_16-2.0.12-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel10.2.x86_64.rpm pgdg 2.0.12 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pllua_16-2.0.12-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel10.1.x86_64.rpm pgdg 2.0.12 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pllua_16-2.0.12-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pllua_16 pllua_16-2.0.12-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0.12 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pllua_16-2.0.12-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pllua_16 pllua_16-2.0.12-4PGDG.rhel10.x86_64.rpm pgdg 2.0.12 122.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pllua_16-2.0.12-4PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 pllua_16 pllua_16-2.0.12-1PGSTY.el10.x86_64.rpm pigsty 2.0.12 369.2KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pllua_16-2.0.12-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel10.3.aarch64.rpm pgdg 2.0.12 118.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pllua_16-2.0.12-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel10.2.aarch64.rpm pgdg 2.0.12 118.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pllua_16-2.0.12-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pllua_16 pllua_16-2.0.12-10PGDG.rhel10.1.aarch64.rpm pgdg 2.0.12 118.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pllua_16-2.0.12-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pllua_16 pllua_16-2.0.12-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0.12 117.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pllua_16-2.0.12-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pllua_16 pllua_16-2.0.12-4PGDG.rhel10.aarch64.rpm pgdg 2.0.12 117.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pllua_16-2.0.12-4PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 pllua_16 pllua_16-2.0.12-1PGSTY.el10.aarch64.rpm pigsty 2.0.12 363.3KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pllua_16-2.0.12-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-9.pgdg12+1_amd64.deb pgdg 2.0.12 348.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-9.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-8.pgdg12+1_amd64.deb pgdg 2.0.12 347.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-8.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-7.pgdg12+1_amd64.deb pgdg 2.0.12 346.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-7.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-9.pgdg12+1_arm64.deb pgdg 2.0.12 336.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-9.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-8.pgdg12+1_arm64.deb pgdg 2.0.12 336.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-8.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-7.pgdg12+1_arm64.deb pgdg 2.0.12 335.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-7.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-9.pgdg13+1_amd64.deb pgdg 2.0.12 349.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-9.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-8.pgdg13+1_amd64.deb pgdg 2.0.12 348.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-8.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-7.pgdg13+1_amd64.deb pgdg 2.0.12 347.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-7.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-9.pgdg13+1_arm64.deb pgdg 2.0.12 337.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-9.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-8.pgdg13+1_arm64.deb pgdg 2.0.12 336.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-8.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-7.pgdg13+1_arm64.deb pgdg 2.0.12 335.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-7.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-9.pgdg22.04+1_amd64.deb pgdg 2.0.12 393.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-9.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-8.pgdg22.04+1_amd64.deb pgdg 2.0.12 393.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-8.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-7.pgdg22.04+1_amd64.deb pgdg 2.0.12 389.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-7.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-9.pgdg22.04+1_arm64.deb pgdg 2.0.12 381.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-9.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-8.pgdg22.04+1_arm64.deb pgdg 2.0.12 381.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-8.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-7.pgdg22.04+1_arm64.deb pgdg 2.0.12 377.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-7.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-9.pgdg24.04+1_amd64.deb pgdg 2.0.12 349.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-9.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-8.pgdg24.04+1_amd64.deb pgdg 2.0.12 348.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-8.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-7.pgdg24.04+1_amd64.deb pgdg 2.0.12 347.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-7.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-9.pgdg24.04+1_arm64.deb pgdg 2.0.12 336.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-9.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-8.pgdg24.04+1_arm64.deb pgdg 2.0.12 335.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-8.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-7.pgdg24.04+1_arm64.deb pgdg 2.0.12 335.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-7.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-9.pgdg26.04+1_amd64.deb pgdg 2.0.12 345.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-9.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-8.pgdg26.04+1_amd64.deb pgdg 2.0.12 344.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-8.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-7.pgdg26.04+1_amd64.deb pgdg 2.0.12 344.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-7.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-9.pgdg26.04+1_arm64.deb pgdg 2.0.12 332.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-9.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-8.pgdg26.04+1_arm64.deb pgdg 2.0.12 332.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-8.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pllua postgresql-16-pllua_2.0.12-7.pgdg26.04+1_arm64.deb pgdg 2.0.12 331.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-16-pllua_2.0.12-7.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel8.10.x86_64.rpm pgdg 2.0.12 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pllua_15-2.0.12-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pllua_15 pllua_15-2.0.12-1PGSTY.el8.x86_64.rpm pigsty 2.0.12 363.8KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pllua_15-2.0.12-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pllua_15 pllua_15-2.0.11-1.rhel8.x86_64.rpm pgdg 2.0.11 120.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pllua_15-2.0.11-1.rhel8.x86_64.rpm
@ el8.x86_64 15 pllua_15 pllua_15-2.0.10-1.rhel8.x86_64.rpm pgdg 2.0.10 120.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pllua_15-2.0.10-1.rhel8.x86_64.rpm
@ el8.aarch64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel8.10.aarch64.rpm pgdg 2.0.12 114.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pllua_15-2.0.12-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pllua_15 pllua_15-2.0.12-1PGSTY.el8.aarch64.rpm pigsty 2.0.12 352.5KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pllua_15-2.0.12-1PGSTY.el8.aarch64.rpm
@ el9.x86_64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel9.9.x86_64.rpm pgdg 2.0.12 125.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pllua_15-2.0.12-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel9.8.x86_64.rpm pgdg 2.0.12 125.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pllua_15-2.0.12-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel9.7.x86_64.rpm pgdg 2.0.12 125.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pllua_15-2.0.12-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pllua_15 pllua_15-2.0.12-6PGDG.rhel9.8.x86_64.rpm pgdg 2.0.12 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pllua_15-2.0.12-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pllua_15 pllua_15-2.0.12-1PGSTY.el9.x86_64.rpm pigsty 2.0.12 368.4KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pllua_15-2.0.12-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pllua_15 pllua_15-2.0.11-1.rhel9.x86_64.rpm pgdg 2.0.11 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pllua_15-2.0.11-1.rhel9.x86_64.rpm
@ el9.x86_64 15 pllua_15 pllua_15-2.0.10-1.rhel9.x86_64.rpm pgdg 2.0.10 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pllua_15-2.0.10-1.rhel9.x86_64.rpm
@ el9.aarch64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel9.9.aarch64.rpm pgdg 2.0.12 119.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pllua_15-2.0.12-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel9.8.aarch64.rpm pgdg 2.0.12 119.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pllua_15-2.0.12-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel9.7.aarch64.rpm pgdg 2.0.12 119.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pllua_15-2.0.12-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pllua_15 pllua_15-2.0.12-6PGDG.rhel9.8.aarch64.rpm pgdg 2.0.12 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pllua_15-2.0.12-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pllua_15 pllua_15-2.0.12-1PGSTY.el9.aarch64.rpm pigsty 2.0.12 361.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pllua_15-2.0.12-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel10.3.x86_64.rpm pgdg 2.0.12 127.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pllua_15-2.0.12-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel10.2.x86_64.rpm pgdg 2.0.12 127.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pllua_15-2.0.12-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel10.1.x86_64.rpm pgdg 2.0.12 127.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pllua_15-2.0.12-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pllua_15 pllua_15-2.0.12-6PGDG.rhel10.2.x86_64.rpm pgdg 2.0.12 125.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pllua_15-2.0.12-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pllua_15 pllua_15-2.0.12-4PGDG.rhel10.x86_64.rpm pgdg 2.0.12 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pllua_15-2.0.12-4PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 pllua_15 pllua_15-2.0.12-1PGSTY.el10.x86_64.rpm pigsty 2.0.12 371.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pllua_15-2.0.12-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel10.3.aarch64.rpm pgdg 2.0.12 121.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pllua_15-2.0.12-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel10.2.aarch64.rpm pgdg 2.0.12 121.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pllua_15-2.0.12-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pllua_15 pllua_15-2.0.12-10PGDG.rhel10.1.aarch64.rpm pgdg 2.0.12 121.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pllua_15-2.0.12-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pllua_15 pllua_15-2.0.12-6PGDG.rhel10.2.aarch64.rpm pgdg 2.0.12 120.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pllua_15-2.0.12-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pllua_15 pllua_15-2.0.12-4PGDG.rhel10.aarch64.rpm pgdg 2.0.12 120.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pllua_15-2.0.12-4PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 pllua_15 pllua_15-2.0.12-1PGSTY.el10.aarch64.rpm pigsty 2.0.12 365.1KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pllua_15-2.0.12-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-9.pgdg12+1_amd64.deb pgdg 2.0.12 350.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-9.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-8.pgdg12+1_amd64.deb pgdg 2.0.12 349.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-8.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-7.pgdg12+1_amd64.deb pgdg 2.0.12 348.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-7.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-9.pgdg12+1_arm64.deb pgdg 2.0.12 338.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-9.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-8.pgdg12+1_arm64.deb pgdg 2.0.12 337.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-8.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-7.pgdg12+1_arm64.deb pgdg 2.0.12 337.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-7.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-9.pgdg13+1_amd64.deb pgdg 2.0.12 351.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-9.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-8.pgdg13+1_amd64.deb pgdg 2.0.12 350.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-8.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-7.pgdg13+1_amd64.deb pgdg 2.0.12 349.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-7.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-9.pgdg13+1_arm64.deb pgdg 2.0.12 338.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-9.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-8.pgdg13+1_arm64.deb pgdg 2.0.12 338.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-8.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-7.pgdg13+1_arm64.deb pgdg 2.0.12 337.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-7.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-9.pgdg22.04+1_amd64.deb pgdg 2.0.12 396.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-9.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-8.pgdg22.04+1_amd64.deb pgdg 2.0.12 396.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-8.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-7.pgdg22.04+1_amd64.deb pgdg 2.0.12 392.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-7.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-9.pgdg22.04+1_arm64.deb pgdg 2.0.12 384.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-9.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-8.pgdg22.04+1_arm64.deb pgdg 2.0.12 383.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-8.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-7.pgdg22.04+1_arm64.deb pgdg 2.0.12 380.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-7.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-9.pgdg24.04+1_amd64.deb pgdg 2.0.12 350.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-9.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-8.pgdg24.04+1_amd64.deb pgdg 2.0.12 349.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-8.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-7.pgdg24.04+1_amd64.deb pgdg 2.0.12 348.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-7.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-9.pgdg24.04+1_arm64.deb pgdg 2.0.12 339.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-9.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-8.pgdg24.04+1_arm64.deb pgdg 2.0.12 338.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-8.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-7.pgdg24.04+1_arm64.deb pgdg 2.0.12 337.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-7.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-9.pgdg26.04+1_amd64.deb pgdg 2.0.12 347.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-9.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-8.pgdg26.04+1_amd64.deb pgdg 2.0.12 347.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-8.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-7.pgdg26.04+1_amd64.deb pgdg 2.0.12 346.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-7.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-9.pgdg26.04+1_arm64.deb pgdg 2.0.12 335.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-9.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-8.pgdg26.04+1_arm64.deb pgdg 2.0.12 334.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-8.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pllua postgresql-15-pllua_2.0.12-7.pgdg26.04+1_arm64.deb pgdg 2.0.12 333.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-pllua/postgresql-15-pllua_2.0.12-7.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pllua` 扩展的 RPM 包：

```bash
pig build pkg pllua         # 构建 RPM 包
```


## 安装

您可以直接安装 `pllua` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pllua
```

```bash {tab="pig" value="pig"}
pig ext install -y pllua -v 19  # PG 19
pig ext install -y pllua -v 18  # PG 18
pig ext install -y pllua -v 17  # PG 17
pig ext install -y pllua -v 16  # PG 16
pig ext install -y pllua -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pllua_19       # PG 19
dnf install -y pllua_18       # PG 18
dnf install -y pllua_17       # PG 17
dnf install -y pllua_16       # PG 16
dnf install -y pllua_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pllua   # PG 19
apt install -y postgresql-18-pllua   # PG 18
apt install -y postgresql-17-pllua   # PG 17
apt install -y postgresql-16-pllua   # PG 16
apt install -y postgresql-15-pllua   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pllua";
```




## 用法

> [pllua: Lua 过程语言](https://github.com/pllua/pllua)

`pllua` 允许在 PostgreSQL 中使用 Lua（5.3、5.4 或 LuaJIT 2.1）编写函数。

```sql
CREATE EXTENSION pllua;
```

### 创建函数

```sql
CREATE FUNCTION lua_max(a integer, b integer) RETURNS integer LANGUAGE pllua AS $$
  if a > b then return a else return b end
$$;

CREATE FUNCTION hello(name text) RETURNS text LANGUAGE pllua AS $$
  return "Hello, " .. name .. "!"
$$;
```

### 数据类型处理

参数会自动转换：整数/浮点数转为 Lua 数字，text/varchar 转为字符串，布尔值转为 Lua 布尔值，NULL 转为 nil。其他类型保持为 datum 对象。

使用 `pgtype` 构造类型化的值：

```lua
pgtype.numeric(1234)
pgtype.date('2017-12-01')
pgtype.array.integer(1, 2, 3, 4)
pgtype.numrange(1, 2)
```

### 复合类型（行）

```lua
row.columnname     -- 按名称访问
row[3]             -- 按属性编号访问
for colname, value, attnum in pairs(row) do ... end
```

### 集合返回函数

```sql
CREATE FUNCTION generate_n(n integer) RETURNS SETOF integer LANGUAGE pllua AS $$
  for i = 1, n do
    coroutine.yield(i)
  end
$$;
```

### SPI 数据库访问

```lua
-- 简单查询
local rows = spi.execute("SELECT * FROM mytable WHERE id = $1", 42)

-- 行迭代器
for row in spi.rows("SELECT * FROM mytable") do
  print(row.name)
end

-- 预备语句
local stmt = spi.prepare("SELECT * FROM users WHERE id = $1", {'integer'})
local result = stmt:execute(42)
for row in stmt:rows(42) do ... end
```

### 游标

```lua
local cursor = spi.newcursor()
cursor:open("SELECT * FROM items")
local rows = cursor:fetch(10)
cursor:move(5)
cursor:close()
```

### 触发器函数

```sql
CREATE FUNCTION my_trigger() RETURNS trigger LANGUAGE pllua AS $$
  function(trigger, old, new)
    trigger.row = new
    return trigger.row
  end
$$;
```

触发器字段：`trigger.event`（INSERT/UPDATE/DELETE）、`trigger.when`（BEFORE/AFTER）、`trigger.level`（ROW/STATEMENT）、`trigger.new`、`trigger.old`、`trigger.row`。

### 错误处理

```lua
spi.error('division_by_zero', 'Cannot divide by zero')
spi.notice('informational message')
spi.warning('warning message')

-- 使用 pcall 进行子事务
local ok, err = pcall(function()
  spi.execute("INSERT INTO mytable VALUES ($1)", val)
end)
```

### 日志记录

```lua
print("info message")
spi.debug("debug")
spi.notice("notice")
spi.warning("warning")
spi.error("error")
```
