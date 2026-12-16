---
title: "pljs"
linkTitle: "pljs"
description: "PL/JS 可信过程程序语言"
weight: 3011
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/plv8/pljs">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">plv8/pljs</div>
    <div class="ext-card__desc">https://github.com/plv8/pljs</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pljs-1.0.7.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pljs-1.0.7.tar.gz</div>
    <div class="ext-card__desc">pljs-1.0.7.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pljs`**](/ext/e/pljs) | `1.0.7` | <a class="ext-badge ext-badge--cate lang" href="/ext/cate/lang">LANG</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3011  | [**`pljs`**](/ext/e/pljs) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | `pg_catalog` |
{.ext-table .wide .expand}

| **相关扩展** | [`plv8`](/ext/e/plv8) [`pllua`](/ext/e/pllua) [`pgwasm`](/ext/e/pgwasm) [`pg_tle`](/ext/e/pg_tle) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.7` | {{< pgvers "19,18,17,16,15" >}} | `pljs` | - |
| [**RPM**](/ext/rpm#lang) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.0.7` | {{< pgvers "19,18,17,16,15" >}} | `pljs_$v` | - |
| [**DEB**](/ext/deb#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.7` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pljs` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 3 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 3 |
| el9.x86_64 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 |
| el9.aarch64 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 |
| el10.x86_64 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 |
| el10.aarch64 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 | AVAIL PIGSTY 1.0.7 3 |
| d12.x86_64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| d12.aarch64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| d13.x86_64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| d13.aarch64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| u22.x86_64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| u22.aarch64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| u24.x86_64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| u24.aarch64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| u26.x86_64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
| u26.aarch64 | AVAIL PGDG 1.0.7 3 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 | AVAIL PGDG 1.0.7 4 |
@ el9.x86_64 19 pljs_19 pljs_19-1.0.7-1PGSTY.el9.x86_64.rpm pigsty 1.0.7 519.5KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pljs_19-1.0.7-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 19 pljs_19 pljs_19-1.0.7-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.7 408.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pljs_19-1.0.7-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pljs_19 pljs_19-1.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 407.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pljs_19-1.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 19 pljs_19 pljs_19-1.0.7-1PGSTY.el9.aarch64.rpm pigsty 1.0.7 504.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pljs_19-1.0.7-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 19 pljs_19 pljs_19-1.0.7-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.7 394.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pljs_19-1.0.7-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pljs_19 pljs_19-1.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 394.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pljs_19-1.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 19 pljs_19 pljs_19-1.0.7-1PGSTY.el10.x86_64.rpm pigsty 1.0.7 550.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pljs_19-1.0.7-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 19 pljs_19 pljs_19-1.0.7-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.7 439.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pljs_19-1.0.7-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pljs_19 pljs_19-1.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 438.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pljs_19-1.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 19 pljs_19 pljs_19-1.0.7-1PGSTY.el10.aarch64.rpm pigsty 1.0.7 518.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pljs_19-1.0.7-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 19 pljs_19 pljs_19-1.0.7-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.7 408.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pljs_19-1.0.7-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pljs_19 pljs_19-1.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 408.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pljs_19-1.0.6-1PGDG.rhel10.3.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg12+1_amd64.deb pgdg 1.0.7 495.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg12+1_amd64.deb pgdg 1.0.6 495.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~bookworm_amd64.deb pigsty 1.0.6 494.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg12+1_arm64.deb pgdg 1.0.7 457.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg12+1_arm64.deb pgdg 1.0.6 457.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~bookworm_arm64.deb pigsty 1.0.6 456.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg13+1_amd64.deb pgdg 1.0.7 515.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg13+1_amd64.deb pgdg 1.0.6 515.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~trixie_amd64.deb pigsty 1.0.6 514.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg13+1_arm64.deb pgdg 1.0.7 462.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg13+1_arm64.deb pgdg 1.0.6 463.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~trixie_arm64.deb pigsty 1.0.6 461.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg22.04+1_amd64.deb pgdg 1.0.7 477.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg22.04+1_amd64.deb pgdg 1.0.6 476.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~jammy_amd64.deb pigsty 1.0.6 509.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg22.04+1_arm64.deb pgdg 1.0.7 440.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg22.04+1_arm64.deb pgdg 1.0.6 440.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~jammy_arm64.deb pigsty 1.0.6 496.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg24.04+1_amd64.deb pgdg 1.0.7 478.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg24.04+1_amd64.deb pgdg 1.0.6 478.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~noble_amd64.deb pigsty 1.0.6 506.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg24.04+1_arm64.deb pgdg 1.0.7 442.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg24.04+1_arm64.deb pgdg 1.0.6 443.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~noble_arm64.deb pigsty 1.0.6 495.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg26.04+1_amd64.deb pgdg 1.0.7 500.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg26.04+1_amd64.deb pgdg 1.0.6 499.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~resolute_amd64.deb pigsty 1.0.6 527.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.7-1.pgdg26.04+1_arm64.deb pgdg 1.0.7 446.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.7-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-3.pgdg26.04+1_arm64.deb pgdg 1.0.6 446.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-19-pljs_1.0.6-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pljs postgresql-19-pljs_1.0.6-1PGSTY~resolute_arm64.deb pigsty 1.0.6 499.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pljs/postgresql-19-pljs_1.0.6-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 pljs_18 pljs_18-1.0.7-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.7 413.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pljs_18-1.0.7-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pljs_18 pljs_18-1.0.6-1PGSTY.el8.x86_64.rpm pigsty 1.0.6 525.2KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pljs_18-1.0.6-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 pljs_18 pljs_18-1.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 413.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pljs_18-1.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 18 pljs_18 pljs_18-1.0.7-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.7 379.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pljs_18-1.0.7-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pljs_18 pljs_18-1.0.6-1PGSTY.el8.aarch64.rpm pigsty 1.0.6 489.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pljs_18-1.0.6-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 pljs_18 pljs_18-1.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 379.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pljs_18-1.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 18 pljs_18 pljs_18-1.0.7-1PGSTY.el9.x86_64.rpm pigsty 1.0.7 519.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pljs_18-1.0.7-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 pljs_18 pljs_18-1.0.7-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.7 408.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pljs_18-1.0.7-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pljs_18 pljs_18-1.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 407.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pljs_18-1.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 18 pljs_18 pljs_18-1.0.7-1PGSTY.el9.aarch64.rpm pigsty 1.0.7 504.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pljs_18-1.0.7-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 pljs_18 pljs_18-1.0.7-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.7 394.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pljs_18-1.0.7-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pljs_18 pljs_18-1.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 394.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pljs_18-1.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 18 pljs_18 pljs_18-1.0.7-1PGSTY.el10.x86_64.rpm pigsty 1.0.7 550.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pljs_18-1.0.7-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 pljs_18 pljs_18-1.0.7-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.7 439.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pljs_18-1.0.7-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pljs_18 pljs_18-1.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 438.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pljs_18-1.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 18 pljs_18 pljs_18-1.0.7-1PGSTY.el10.aarch64.rpm pigsty 1.0.7 518.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pljs_18-1.0.7-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 pljs_18 pljs_18-1.0.7-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.7 408.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pljs_18-1.0.7-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pljs_18 pljs_18-1.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 408.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pljs_18-1.0.6-1PGDG.rhel10.3.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg12+1_amd64.deb pgdg 1.0.7 496.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg12+1_amd64.deb pgdg 1.0.6 495.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg12+2_amd64.deb pgdg 1.0.5 410.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb pigsty 1.0.5 409.1KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg12+1_arm64.deb pgdg 1.0.7 456.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg12+1_arm64.deb pgdg 1.0.6 456.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg12+2_arm64.deb pgdg 1.0.5 375.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb pigsty 1.0.5 374.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg13+1_amd64.deb pgdg 1.0.7 515.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg13+1_amd64.deb pgdg 1.0.6 515.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg13+2_amd64.deb pgdg 1.0.5 429.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~trixie_amd64.deb pigsty 1.0.5 428.3KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg13+1_arm64.deb pgdg 1.0.7 463.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg13+1_arm64.deb pgdg 1.0.6 462.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg13+2_arm64.deb pgdg 1.0.5 381.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~trixie_arm64.deb pigsty 1.0.5 380.5KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg22.04+1_amd64.deb pgdg 1.0.7 476.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg22.04+1_amd64.deb pgdg 1.0.6 476.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg22.04+2_amd64.deb pgdg 1.0.5 407.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~jammy_amd64.deb pigsty 1.0.5 434.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg22.04+1_arm64.deb pgdg 1.0.7 440.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg22.04+1_arm64.deb pgdg 1.0.6 439.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg22.04+2_arm64.deb pgdg 1.0.5 373.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~jammy_arm64.deb pigsty 1.0.5 424.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg24.04+1_amd64.deb pgdg 1.0.7 478.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg24.04+1_amd64.deb pgdg 1.0.6 478.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg24.04+2_amd64.deb pgdg 1.0.5 408.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~noble_amd64.deb pigsty 1.0.5 432.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg24.04+1_arm64.deb pgdg 1.0.7 442.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg24.04+1_arm64.deb pgdg 1.0.6 442.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg24.04+2_arm64.deb pgdg 1.0.5 375.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~noble_arm64.deb pigsty 1.0.5 422.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg26.04+1_amd64.deb pgdg 1.0.7 499.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg26.04+1_amd64.deb pgdg 1.0.6 499.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg26.04+2_amd64.deb pgdg 1.0.5 429.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~resolute_amd64.deb pigsty 1.0.5 453.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.7-1.pgdg26.04+1_arm64.deb pgdg 1.0.7 445.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.7-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.6-3.pgdg26.04+1_arm64.deb pgdg 1.0.6 445.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.6-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1.pgdg26.04+2_arm64.deb pgdg 1.0.5 381.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pljs postgresql-18-pljs_1.0.5-1PIGSTY~resolute_arm64.deb pigsty 1.0.5 429.2KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pljs/postgresql-18-pljs_1.0.5-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 17 pljs_17 pljs_17-1.0.7-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.7 413.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pljs_17-1.0.7-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pljs_17 pljs_17-1.0.6-1PGSTY.el8.x86_64.rpm pigsty 1.0.6 524.6KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pljs_17-1.0.6-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 pljs_17 pljs_17-1.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 413.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pljs_17-1.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 17 pljs_17 pljs_17-1.0.7-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.7 379.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pljs_17-1.0.7-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pljs_17 pljs_17-1.0.6-1PGSTY.el8.aarch64.rpm pigsty 1.0.6 489.4KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pljs_17-1.0.6-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 pljs_17 pljs_17-1.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 379.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pljs_17-1.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 17 pljs_17 pljs_17-1.0.7-1PGSTY.el9.x86_64.rpm pigsty 1.0.7 519.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pljs_17-1.0.7-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 pljs_17 pljs_17-1.0.7-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.7 408.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pljs_17-1.0.7-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pljs_17 pljs_17-1.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 407.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pljs_17-1.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 17 pljs_17 pljs_17-1.0.7-1PGSTY.el9.aarch64.rpm pigsty 1.0.7 504.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pljs_17-1.0.7-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 pljs_17 pljs_17-1.0.7-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.7 394.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pljs_17-1.0.7-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pljs_17 pljs_17-1.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 394.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pljs_17-1.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 17 pljs_17 pljs_17-1.0.7-1PGSTY.el10.x86_64.rpm pigsty 1.0.7 549.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pljs_17-1.0.7-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 pljs_17 pljs_17-1.0.7-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.7 438.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pljs_17-1.0.7-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pljs_17 pljs_17-1.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 438.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pljs_17-1.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 17 pljs_17 pljs_17-1.0.7-1PGSTY.el10.aarch64.rpm pigsty 1.0.7 518.0KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pljs_17-1.0.7-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 pljs_17 pljs_17-1.0.7-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.7 408.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pljs_17-1.0.7-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pljs_17 pljs_17-1.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 408.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pljs_17-1.0.6-1PGDG.rhel10.3.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg12+1_amd64.deb pgdg 1.0.7 495.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg12+1_amd64.deb pgdg 1.0.6 495.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg12+2_amd64.deb pgdg 1.0.5 410.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb pigsty 1.0.5 408.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg12+1_arm64.deb pgdg 1.0.7 457.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg12+1_arm64.deb pgdg 1.0.6 456.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg12+2_arm64.deb pgdg 1.0.5 375.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb pigsty 1.0.5 373.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg13+1_amd64.deb pgdg 1.0.7 515.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg13+1_amd64.deb pgdg 1.0.6 515.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg13+2_amd64.deb pgdg 1.0.5 429.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~trixie_amd64.deb pigsty 1.0.5 427.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg13+1_arm64.deb pgdg 1.0.7 462.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg13+1_arm64.deb pgdg 1.0.6 462.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg13+2_arm64.deb pgdg 1.0.5 382.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~trixie_arm64.deb pigsty 1.0.5 380.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg22.04+1_amd64.deb pgdg 1.0.7 500.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg22.04+1_amd64.deb pgdg 1.0.6 500.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg22.04+2_amd64.deb pgdg 1.0.5 423.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~jammy_amd64.deb pigsty 1.0.5 450.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg22.04+1_arm64.deb pgdg 1.0.7 463.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg22.04+1_arm64.deb pgdg 1.0.6 463.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg22.04+2_arm64.deb pgdg 1.0.5 389.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~jammy_arm64.deb pigsty 1.0.5 440.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg24.04+1_amd64.deb pgdg 1.0.7 478.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg24.04+1_amd64.deb pgdg 1.0.6 478.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg24.04+2_amd64.deb pgdg 1.0.5 408.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~noble_amd64.deb pigsty 1.0.5 431.6KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg24.04+1_arm64.deb pgdg 1.0.7 442.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg24.04+1_arm64.deb pgdg 1.0.6 442.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg24.04+2_arm64.deb pgdg 1.0.5 375.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~noble_arm64.deb pigsty 1.0.5 422.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg26.04+1_amd64.deb pgdg 1.0.7 499.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg26.04+1_amd64.deb pgdg 1.0.6 499.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg26.04+2_amd64.deb pgdg 1.0.5 429.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~resolute_amd64.deb pigsty 1.0.5 453.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.7-1.pgdg26.04+1_arm64.deb pgdg 1.0.7 445.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.7-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.6-3.pgdg26.04+1_arm64.deb pgdg 1.0.6 445.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.6-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1.pgdg26.04+2_arm64.deb pgdg 1.0.5 381.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pljs postgresql-17-pljs_1.0.5-1PIGSTY~resolute_arm64.deb pigsty 1.0.5 429.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pljs/postgresql-17-pljs_1.0.5-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 16 pljs_16 pljs_16-1.0.7-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.7 413.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pljs_16-1.0.7-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pljs_16 pljs_16-1.0.6-1PGSTY.el8.x86_64.rpm pigsty 1.0.6 524.7KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pljs_16-1.0.6-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 pljs_16 pljs_16-1.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 413.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pljs_16-1.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 16 pljs_16 pljs_16-1.0.7-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.7 379.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pljs_16-1.0.7-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pljs_16 pljs_16-1.0.6-1PGSTY.el8.aarch64.rpm pigsty 1.0.6 489.5KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pljs_16-1.0.6-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 pljs_16 pljs_16-1.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 379.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pljs_16-1.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 16 pljs_16 pljs_16-1.0.7-1PGSTY.el9.x86_64.rpm pigsty 1.0.7 519.1KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pljs_16-1.0.7-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 pljs_16 pljs_16-1.0.7-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.7 407.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pljs_16-1.0.7-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pljs_16 pljs_16-1.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 407.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pljs_16-1.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 16 pljs_16 pljs_16-1.0.7-1PGSTY.el9.aarch64.rpm pigsty 1.0.7 504.3KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pljs_16-1.0.7-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 pljs_16 pljs_16-1.0.7-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.7 394.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pljs_16-1.0.7-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pljs_16 pljs_16-1.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 394.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pljs_16-1.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 16 pljs_16 pljs_16-1.0.7-1PGSTY.el10.x86_64.rpm pigsty 1.0.7 549.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pljs_16-1.0.7-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 pljs_16 pljs_16-1.0.7-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.7 438.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pljs_16-1.0.7-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pljs_16 pljs_16-1.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 438.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pljs_16-1.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 16 pljs_16 pljs_16-1.0.7-1PGSTY.el10.aarch64.rpm pigsty 1.0.7 517.8KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pljs_16-1.0.7-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 pljs_16 pljs_16-1.0.7-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.7 408.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pljs_16-1.0.7-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pljs_16 pljs_16-1.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 407.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pljs_16-1.0.6-1PGDG.rhel10.3.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg12+1_amd64.deb pgdg 1.0.7 495.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg12+1_amd64.deb pgdg 1.0.6 495.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg12+2_amd64.deb pgdg 1.0.5 410.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb pigsty 1.0.5 408.8KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg12+1_arm64.deb pgdg 1.0.7 456.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg12+1_arm64.deb pgdg 1.0.6 456.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg12+2_arm64.deb pgdg 1.0.5 375.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb pigsty 1.0.5 374.9KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg13+1_amd64.deb pgdg 1.0.7 514.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg13+1_amd64.deb pgdg 1.0.6 514.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg13+2_amd64.deb pgdg 1.0.5 429.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~trixie_amd64.deb pigsty 1.0.5 427.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg13+1_arm64.deb pgdg 1.0.7 462.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg13+1_arm64.deb pgdg 1.0.6 462.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg13+2_arm64.deb pgdg 1.0.5 382.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~trixie_arm64.deb pigsty 1.0.5 380.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg22.04+1_amd64.deb pgdg 1.0.7 498.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg22.04+1_amd64.deb pgdg 1.0.6 498.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg22.04+2_amd64.deb pgdg 1.0.5 421.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~jammy_amd64.deb pigsty 1.0.5 449.2KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg22.04+1_arm64.deb pgdg 1.0.7 461.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg22.04+1_arm64.deb pgdg 1.0.6 461.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg22.04+2_arm64.deb pgdg 1.0.5 388.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~jammy_arm64.deb pigsty 1.0.5 439.1KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg24.04+1_amd64.deb pgdg 1.0.7 477.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg24.04+1_amd64.deb pgdg 1.0.6 477.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg24.04+2_amd64.deb pgdg 1.0.5 408.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~noble_amd64.deb pigsty 1.0.5 431.7KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg24.04+1_arm64.deb pgdg 1.0.7 442.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg24.04+1_arm64.deb pgdg 1.0.6 442.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg24.04+2_arm64.deb pgdg 1.0.5 375.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~noble_arm64.deb pigsty 1.0.5 422.5KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg26.04+1_amd64.deb pgdg 1.0.7 499.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg26.04+1_amd64.deb pgdg 1.0.6 499.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg26.04+2_amd64.deb pgdg 1.0.5 429.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~resolute_amd64.deb pigsty 1.0.5 453.0KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.7-1.pgdg26.04+1_arm64.deb pgdg 1.0.7 445.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.7-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.6-3.pgdg26.04+1_arm64.deb pgdg 1.0.6 445.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.6-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1.pgdg26.04+2_arm64.deb pgdg 1.0.5 381.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pljs postgresql-16-pljs_1.0.5-1PIGSTY~resolute_arm64.deb pigsty 1.0.5 429.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pljs/postgresql-16-pljs_1.0.5-1PIGSTY~resolute_arm64.deb
@ el8.x86_64 15 pljs_15 pljs_15-1.0.7-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.7 414.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pljs_15-1.0.7-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pljs_15 pljs_15-1.0.6-1PGSTY.el8.x86_64.rpm pigsty 1.0.6 525.3KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/pljs_15-1.0.6-1PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 pljs_15 pljs_15-1.0.6-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.6 414.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pljs_15-1.0.6-1PGDG.rhel8.10.x86_64.rpm
@ el8.aarch64 15 pljs_15 pljs_15-1.0.7-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.7 380.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pljs_15-1.0.7-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pljs_15 pljs_15-1.0.6-1PGSTY.el8.aarch64.rpm pigsty 1.0.6 489.9KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/pljs_15-1.0.6-1PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 pljs_15 pljs_15-1.0.6-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.6 380.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pljs_15-1.0.6-1PGDG.rhel8.10.aarch64.rpm
@ el9.x86_64 15 pljs_15 pljs_15-1.0.7-1PGSTY.el9.x86_64.rpm pigsty 1.0.7 520.6KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/pljs_15-1.0.7-1PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 pljs_15 pljs_15-1.0.7-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.7 410.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pljs_15-1.0.7-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pljs_15 pljs_15-1.0.6-1PGDG.rhel9.9.x86_64.rpm pgdg 1.0.6 409.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pljs_15-1.0.6-1PGDG.rhel9.9.x86_64.rpm
@ el9.aarch64 15 pljs_15 pljs_15-1.0.7-1PGSTY.el9.aarch64.rpm pigsty 1.0.7 505.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/pljs_15-1.0.7-1PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 pljs_15 pljs_15-1.0.7-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.7 396.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pljs_15-1.0.7-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pljs_15 pljs_15-1.0.6-1PGDG.rhel9.9.aarch64.rpm pgdg 1.0.6 396.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pljs_15-1.0.6-1PGDG.rhel9.9.aarch64.rpm
@ el10.x86_64 15 pljs_15 pljs_15-1.0.7-1PGSTY.el10.x86_64.rpm pigsty 1.0.7 551.1KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/pljs_15-1.0.7-1PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 pljs_15 pljs_15-1.0.7-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.7 441.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pljs_15-1.0.7-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pljs_15 pljs_15-1.0.6-1PGDG.rhel10.3.x86_64.rpm pgdg 1.0.6 440.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pljs_15-1.0.6-1PGDG.rhel10.3.x86_64.rpm
@ el10.aarch64 15 pljs_15 pljs_15-1.0.7-1PGSTY.el10.aarch64.rpm pigsty 1.0.7 519.2KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/pljs_15-1.0.7-1PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 pljs_15 pljs_15-1.0.7-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.7 410.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pljs_15-1.0.7-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pljs_15 pljs_15-1.0.6-1PGDG.rhel10.3.aarch64.rpm pgdg 1.0.6 409.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pljs_15-1.0.6-1PGDG.rhel10.3.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg12+1_amd64.deb pgdg 1.0.7 496.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg12+1_amd64.deb pgdg 1.0.6 496.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg12+2_amd64.deb pgdg 1.0.5 410.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb pigsty 1.0.5 408.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg12+1_arm64.deb pgdg 1.0.7 457.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg12+1_arm64.deb pgdg 1.0.6 457.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg12+2_arm64.deb pgdg 1.0.5 375.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb pigsty 1.0.5 374.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg13+1_amd64.deb pgdg 1.0.7 515.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg13+1_amd64.deb pgdg 1.0.6 515.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg13+2_amd64.deb pgdg 1.0.5 429.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~trixie_amd64.deb pigsty 1.0.5 428.6KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg13+1_arm64.deb pgdg 1.0.7 462.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg13+1_arm64.deb pgdg 1.0.6 462.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg13+2_arm64.deb pgdg 1.0.5 382.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~trixie_arm64.deb pigsty 1.0.5 380.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg22.04+1_amd64.deb pgdg 1.0.7 499.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg22.04+1_amd64.deb pgdg 1.0.6 499.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg22.04+2_amd64.deb pgdg 1.0.5 421.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~jammy_amd64.deb pigsty 1.0.5 449.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg22.04+1_arm64.deb pgdg 1.0.7 462.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg22.04+1_arm64.deb pgdg 1.0.6 463.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg22.04+2_arm64.deb pgdg 1.0.5 388.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~jammy_arm64.deb pigsty 1.0.5 439.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg24.04+1_amd64.deb pgdg 1.0.7 479.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg24.04+1_amd64.deb pgdg 1.0.6 479.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg24.04+2_amd64.deb pgdg 1.0.5 408.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~noble_amd64.deb pigsty 1.0.5 432.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg24.04+1_arm64.deb pgdg 1.0.7 444.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg24.04+1_arm64.deb pgdg 1.0.6 444.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg24.04+2_arm64.deb pgdg 1.0.5 377.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~noble_arm64.deb pigsty 1.0.5 423.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg26.04+1_amd64.deb pgdg 1.0.7 500.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg26.04+1_amd64.deb pgdg 1.0.6 500.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg26.04+2_amd64.deb pgdg 1.0.5 429.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~resolute_amd64.deb pigsty 1.0.5 453.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.7-1.pgdg26.04+1_arm64.deb pgdg 1.0.7 446.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.7-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.6-3.pgdg26.04+1_arm64.deb pgdg 1.0.6 446.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.6-3.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1.pgdg26.04+2_arm64.deb pgdg 1.0.5 382.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pljs postgresql-15-pljs_1.0.5-1PIGSTY~resolute_arm64.deb pigsty 1.0.5 430.8KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/p/pljs/postgresql-15-pljs_1.0.5-1PIGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pljs` 扩展的 RPM / DEB 包：

```bash
pig build pkg pljs         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pljs` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pljs
```

```bash {tab="pig" value="pig"}
pig ext install -y pljs -v 19  # PG 19
pig ext install -y pljs -v 18  # PG 18
pig ext install -y pljs -v 17  # PG 17
pig ext install -y pljs -v 16  # PG 16
pig ext install -y pljs -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pljs_19       # PG 19
dnf install -y pljs_18       # PG 18
dnf install -y pljs_17       # PG 17
dnf install -y pljs_16       # PG 16
dnf install -y pljs_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pljs   # PG 19
apt install -y postgresql-18-pljs   # PG 18
apt install -y postgresql-17-pljs   # PG 17
apt install -y postgresql-16-pljs   # PG 16
apt install -y postgresql-15-pljs   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pljs";
```

## 用法

来源：

- [README.md](https://api.pgxn.org/src/pljs/pljs-1.0.7/README.md)
- [pljs.control](https://api.pgxn.org/src/pljs/pljs-1.0.7/pljs.control)
- [pljs.sql](https://api.pgxn.org/src/pljs/pljs-1.0.7/pljs.sql)
- [Makefile](https://api.pgxn.org/src/pljs/pljs-1.0.7/Makefile)
- [FUNCTIONS.md](https://api.pgxn.org/src/pljs/pljs-1.0.7/docs/FUNCTIONS.md)
- [TYPES.md](https://api.pgxn.org/src/pljs/pljs-1.0.7/docs/TYPES.md)
- [CHANGELOG.md](https://api.pgxn.org/src/pljs/pljs-1.0.7/docs/CHANGELOG.md)
- [pljs.c](https://api.pgxn.org/src/pljs/pljs-1.0.7/src/pljs.c)

`pljs` 1.0.7 使用 QuickJS JavaScript 引擎运行 PostgreSQL 函数。上游 README 描述支持 PostgreSQL 14 及以后版本；1.0.6 新增 PostgreSQL 19 支持，1.0.7 将测试矩阵扩展至 14、15。升级已有函数前应检查下文的类型转换变化。

### 创建函数

由超级用户将扩展安装到 `pg_catalog`。它创建可信过程语言，但安装扩展本身仍需超级用户，且不允许重定位。不要求共享预加载。

```sql
CREATE EXTENSION pljs;
CREATE FUNCTION js_add(a integer, b integer) RETURNS integer
LANGUAGE pljs AS $$ return a + b; $$;
SELECT js_add(1, 2);
DO $$ pljs.elog(NOTICE, "Hello, World!"); $$ LANGUAGE pljs;
SELECT pljs_version();
```

函数遵循 PostgreSQL 的常规权限。`pljs_info()` 返回运行时内存信息，但安装 SQL 撤销了其 PUBLIC 权限，应按实际需要授权。

### SQL 访问与资源

`pljs.execute(sql, args)` 使用位置参数执行 SQL，返回结果行或受影响行数。`pljs.prepare(sql, types)` 创建可复用计划，用完后应调用 `plan.free()`。计划还支持 `plan.cursor(args)`，游标提供 `fetch()`、`move()` 和 `close()`。

```sql
CREATE FUNCTION js_lookup(value integer) RETURNS integer
LANGUAGE pljs AS $$
    var plan = pljs.prepare('SELECT $1::integer + 1 AS result', ['integer']);
    try {
        return plan.execute([value])[0].result;
    } finally {
        plan.free();
    }
$$;
SELECT js_lookup(41);
```

`pljs.subtransaction(callback)` 在子事务中运行回调，使 JavaScript 能捕获其中的 PostgreSQL 错误。1.0.6 中，捕获的 PostgreSQL 错误通过 `e.sqlstate` 提供 SQLSTATE，重新抛出该对象会保留原 SQLSTATE。游标错误和 `pljs.return_next()` 的错误可被捕获，不会悄悄破坏外层 SPI 连接。

### 其他接口

`pljs.return_next(row)` 为集合返回函数输出行，返回对象必须匹配声明的结果列。`pljs.find_function(name)` 在执行权限检查后解析另一个 PLJS 函数。`pljs.elog(level, message)` 输出 PostgreSQL 消息。触发器函数接收触发器上下文，并可在 1.0.6 中执行 SQL。窗口函数通过 `pljs.get_window_object()` 访问分区位置、行数、同级行比较、参数和分区本地状态。

### 配置

版本化实现将 `pljs.execution_timeout` 定义为按秒计的用户级设置，默认 300，范围 1–65536。`pljs.memory_limit` 是按 MB 计的超级用户设置，默认 512，范围 64–3096；修改后会更新已初始化的运行时。`pljs.start_proc` 指定用户 JavaScript 上下文初始化时调用的函数，并检查执行权限。这些设置作用于会话或服务器配置，内存限制应按每个后端规划，不能视为集群总预算。

### 1.0.6 升级边界

本版修复游标和内存安全故障、Linux 上 `localeCompare()` 与 `normalize()` 导致的崩溃、复合集合返回结果、触发器 SQL 访问及可变参数传递。安装新版本后应替换仍使用旧库的会话，用 `pljs_version()` 核实加载版本；源码 Makefile 生成的是全新安装 SQL，不能假定它提供任意版本间的 SQL 升级路径。

应检查已有 JavaScript 是否依赖以下旧行为：

- `bytea` 现在以 `Uint8Array` 传入，保留任意字节；原先将其当作 UTF-8 文本处理的代码需要显式转换。
- `int8` 以 `BigInt` 传入；返回 JSON 前应显式转换，因为普通 JSON 序列化拒绝 `BigInt`。
- 没有专用转换器的类型使用自身文本输入输出。枚举、`money` 和 OID 别名现在可能以字符串传入；需要数值 OID 时，在 SQL 中将 OID 别名转换为 `oid`。
- 域遵循基础类型的转换并检查约束。JSON 域现在传入已解析值，布尔域传入布尔值；返回复合值或触发器列时也检查类型修饰符。

替换旧安装前应测试受影响的函数及存储数据转换；修复转换器不会自动修复此前被错误转换的数据。


### 1.0.7 版本

1.0.7 修复 1.0.6 发行版的问题，改善大端平台处理，并将 PostgreSQL 14/15 加入测试矩阵。重新测试受影响的类型转换，部署匹配的库和 SQL 文件，替换仍使用旧库的会话。发行包生成新安装 SQL；应检查实际提供的更新路径，不能假定存在任意 ALTER EXTENSION 升级链。
