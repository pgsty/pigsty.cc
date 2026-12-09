---
title: "plsh"
linkTitle: "plsh"
description: "PL/sh 程序语言"
weight: 3080
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/petere/plsh">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">petere/plsh</div>
    <div class="ext-card__desc">https://github.com/petere/plsh</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`plsh`**](/ext/e/plsh) | `1.20220917` | <a class="ext-badge ext-badge--cate lang" href="/ext/cate/lang">LANG</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3080  | [**`plsh`**](/ext/e/plsh) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`plxslt`](/ext/e/plxslt) [`pltcl`](/ext/e/pltcl) [`plperl`](/ext/e/plperl) [`pljava`](/ext/e/pljava) [`plr`](/ext/e/plr) [`plperlu`](/ext/e/plperlu) [`plpython3u`](/ext/e/plpython3u) [`plpgsql`](/ext/e/plpgsql) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.20220917` | {{< pgvers "19,18,17,16,15" >}} | `plsh` | - |
| [**RPM**](/ext/rpm#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.20220917` | {{< pgvers "19,18,17,16,15" >}} | `plsh_$v` | - |
| [**DEB**](/ext/deb#lang) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.20220917` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-plsh` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.20220917 2 | AVAIL PGDG 1.20220917 2 | AVAIL PGDG 1.20220917 2 | AVAIL PGDG 1.20220917 2 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.20220917 2 | AVAIL PGDG 1.20220917 2 | AVAIL PGDG 1.20220917 2 | AVAIL PGDG 1.20220917 2 |
| el9.x86_64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 5 | AVAIL PGDG 1.20220917 5 | AVAIL PGDG 1.20220917 5 | AVAIL PGDG 1.20220917 5 |
| el9.aarch64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 5 | AVAIL PGDG 1.20220917 5 | AVAIL PGDG 1.20220917 5 | AVAIL PGDG 1.20220917 5 |
| el10.x86_64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 5 | AVAIL PGDG 1.20220917 5 | AVAIL PGDG 1.20220917 5 | AVAIL PGDG 1.20220917 5 |
| el10.aarch64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 5 | AVAIL PGDG 1.20220917 5 | AVAIL PGDG 1.20220917 5 | AVAIL PGDG 1.20220917 5 |
| d12.x86_64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 |
| d12.aarch64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 |
| d13.x86_64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 |
| d13.aarch64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 |
| u22.x86_64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 |
| u22.aarch64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 |
| u24.x86_64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 |
| u24.aarch64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 |
| u26.x86_64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 |
| u26.aarch64 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 | AVAIL PGDG 1.20220917 3 |
@ el9.x86_64 19 plsh_19 plsh_19-1.20220917-13PGDG.rhel9.9.x86_64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/plsh_19-1.20220917-13PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 plsh_19 plsh_19-1.20220917-13PGDG.rhel9.8.x86_64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/plsh_19-1.20220917-13PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 plsh_19 plsh_19-1.20220917-13PGDG.rhel9.7.x86_64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/plsh_19-1.20220917-13PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 plsh_19 plsh_19-1.20220917-13PGDG.rhel9.9.aarch64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/plsh_19-1.20220917-13PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 plsh_19 plsh_19-1.20220917-13PGDG.rhel9.8.aarch64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/plsh_19-1.20220917-13PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 plsh_19 plsh_19-1.20220917-13PGDG.rhel9.7.aarch64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/plsh_19-1.20220917-13PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 plsh_19 plsh_19-1.20220917-13PGDG.rhel10.3.x86_64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/plsh_19-1.20220917-13PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 plsh_19 plsh_19-1.20220917-13PGDG.rhel10.2.x86_64.rpm pgdg 1.20220917 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/plsh_19-1.20220917-13PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 plsh_19 plsh_19-1.20220917-13PGDG.rhel10.1.x86_64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/plsh_19-1.20220917-13PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 plsh_19 plsh_19-1.20220917-13PGDG.rhel10.3.aarch64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/plsh_19-1.20220917-13PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 plsh_19 plsh_19-1.20220917-13PGDG.rhel10.2.aarch64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/plsh_19-1.20220917-13PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 plsh_19 plsh_19-1.20220917-13PGDG.rhel10.1.aarch64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/plsh_19-1.20220917-13PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-5.pgdg12+1_amd64.deb pgdg 1.20220917 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-5.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg12+3_amd64.deb pgdg 1.20220917 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg12+3_amd64.deb
@ d12.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg12+2_amd64.deb pgdg 1.20220917 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-5.pgdg12+1_arm64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-5.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg12+3_arm64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg12+3_arm64.deb
@ d12.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg12+2_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-5.pgdg13+1_amd64.deb pgdg 1.20220917 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-5.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg13+3_amd64.deb pgdg 1.20220917 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg13+3_amd64.deb
@ d13.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg13+2_amd64.deb pgdg 1.20220917 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-5.pgdg13+1_arm64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-5.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg13+3_arm64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg13+3_arm64.deb
@ d13.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg13+2_arm64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-5.pgdg22.04+1_amd64.deb pgdg 1.20220917 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg22.04+3_amd64.deb pgdg 1.20220917 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg22.04+3_amd64.deb
@ u22.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg22.04+2_amd64.deb pgdg 1.20220917 29.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-5.pgdg22.04+1_arm64.deb pgdg 1.20220917 28.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg22.04+3_arm64.deb pgdg 1.20220917 28.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg22.04+3_arm64.deb
@ u22.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg22.04+2_arm64.deb pgdg 1.20220917 28.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-5.pgdg24.04+1_amd64.deb pgdg 1.20220917 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg24.04+3_amd64.deb pgdg 1.20220917 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg24.04+3_amd64.deb
@ u24.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg24.04+2_amd64.deb pgdg 1.20220917 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-5.pgdg24.04+1_arm64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg24.04+3_arm64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg24.04+3_arm64.deb
@ u24.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg24.04+2_arm64.deb pgdg 1.20220917 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-5.pgdg26.04+1_amd64.deb pgdg 1.20220917 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg26.04+3_amd64.deb pgdg 1.20220917 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg26.04+3_amd64.deb
@ u26.x86_64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg26.04+2_amd64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-5.pgdg26.04+1_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg26.04+3_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg26.04+3_arm64.deb
@ u26.aarch64 19 postgresql-19-plsh postgresql-19-plsh_1.20220917-4.pgdg26.04+2_arm64.deb pgdg 1.20220917 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-19-plsh_1.20220917-4.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel8.10.x86_64.rpm pgdg 1.20220917 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/plsh_18-1.20220917-13PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 plsh_18 plsh_18-1.20220917-7PGDG.rhel8.x86_64.rpm pgdg 1.20220917 22.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/plsh_18-1.20220917-7PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel8.10.aarch64.rpm pgdg 1.20220917 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/plsh_18-1.20220917-13PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 plsh_18 plsh_18-1.20220917-7PGDG.rhel8.aarch64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/plsh_18-1.20220917-7PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel9.9.x86_64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/plsh_18-1.20220917-13PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel9.8.x86_64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/plsh_18-1.20220917-13PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel9.7.x86_64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/plsh_18-1.20220917-13PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 plsh_18 plsh_18-1.20220917-9PGDG.rhel9.8.x86_64.rpm pgdg 1.20220917 21.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/plsh_18-1.20220917-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 plsh_18 plsh_18-1.20220917-7PGDG.rhel9.x86_64.rpm pgdg 1.20220917 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/plsh_18-1.20220917-7PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel9.9.aarch64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/plsh_18-1.20220917-13PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel9.8.aarch64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/plsh_18-1.20220917-13PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel9.7.aarch64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/plsh_18-1.20220917-13PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 plsh_18 plsh_18-1.20220917-9PGDG.rhel9.8.aarch64.rpm pgdg 1.20220917 21.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/plsh_18-1.20220917-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 plsh_18 plsh_18-1.20220917-7PGDG.rhel9.aarch64.rpm pgdg 1.20220917 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/plsh_18-1.20220917-7PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel10.3.x86_64.rpm pgdg 1.20220917 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/plsh_18-1.20220917-13PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel10.2.x86_64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/plsh_18-1.20220917-13PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel10.1.x86_64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/plsh_18-1.20220917-13PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 plsh_18 plsh_18-1.20220917-9PGDG.rhel10.2.x86_64.rpm pgdg 1.20220917 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/plsh_18-1.20220917-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 plsh_18 plsh_18-1.20220917-7PGDG.rhel10.x86_64.rpm pgdg 1.20220917 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/plsh_18-1.20220917-7PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel10.3.aarch64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/plsh_18-1.20220917-13PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel10.2.aarch64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/plsh_18-1.20220917-13PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 plsh_18 plsh_18-1.20220917-13PGDG.rhel10.1.aarch64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/plsh_18-1.20220917-13PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 plsh_18 plsh_18-1.20220917-9PGDG.rhel10.2.aarch64.rpm pgdg 1.20220917 21.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/plsh_18-1.20220917-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 plsh_18 plsh_18-1.20220917-7PGDG.rhel10.aarch64.rpm pgdg 1.20220917 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/plsh_18-1.20220917-7PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-5.pgdg12+1_amd64.deb pgdg 1.20220917 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-5.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg12+3_amd64.deb pgdg 1.20220917 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg12+3_amd64.deb
@ d12.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg12+2_amd64.deb pgdg 1.20220917 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-5.pgdg12+1_arm64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-5.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg12+3_arm64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg12+3_arm64.deb
@ d12.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg12+2_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-5.pgdg13+1_amd64.deb pgdg 1.20220917 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-5.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg13+3_amd64.deb pgdg 1.20220917 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg13+3_amd64.deb
@ d13.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg13+2_amd64.deb pgdg 1.20220917 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-5.pgdg13+1_arm64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-5.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg13+3_arm64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg13+3_arm64.deb
@ d13.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg13+2_arm64.deb pgdg 1.20220917 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-5.pgdg22.04+1_amd64.deb pgdg 1.20220917 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg22.04+3_amd64.deb pgdg 1.20220917 29.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg22.04+3_amd64.deb
@ u22.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg22.04+2_amd64.deb pgdg 1.20220917 29.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-5.pgdg22.04+1_arm64.deb pgdg 1.20220917 28.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg22.04+3_arm64.deb pgdg 1.20220917 28.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg22.04+3_arm64.deb
@ u22.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg22.04+2_arm64.deb pgdg 1.20220917 28.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-5.pgdg24.04+1_amd64.deb pgdg 1.20220917 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg24.04+3_amd64.deb pgdg 1.20220917 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg24.04+3_amd64.deb
@ u24.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg24.04+2_amd64.deb pgdg 1.20220917 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-5.pgdg24.04+1_arm64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg24.04+3_arm64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg24.04+3_arm64.deb
@ u24.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg24.04+2_arm64.deb pgdg 1.20220917 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-5.pgdg26.04+1_amd64.deb pgdg 1.20220917 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg26.04+3_amd64.deb pgdg 1.20220917 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg26.04+3_amd64.deb
@ u26.x86_64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg26.04+2_amd64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-5.pgdg26.04+1_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg26.04+3_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg26.04+3_arm64.deb
@ u26.aarch64 18 postgresql-18-plsh postgresql-18-plsh_1.20220917-4.pgdg26.04+2_arm64.deb pgdg 1.20220917 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-18-plsh_1.20220917-4.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel8.10.x86_64.rpm pgdg 1.20220917 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/plsh_17-1.20220917-13PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 plsh_17 plsh_17-1.20220917-6PGDG.rhel8.x86_64.rpm pgdg 1.20220917 22.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/plsh_17-1.20220917-6PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel8.10.aarch64.rpm pgdg 1.20220917 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/plsh_17-1.20220917-13PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 plsh_17 plsh_17-1.20220917-6PGDG.rhel8.aarch64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/plsh_17-1.20220917-6PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel9.9.x86_64.rpm pgdg 1.20220917 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/plsh_17-1.20220917-13PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel9.8.x86_64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/plsh_17-1.20220917-13PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel9.7.x86_64.rpm pgdg 1.20220917 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/plsh_17-1.20220917-13PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 plsh_17 plsh_17-1.20220917-9PGDG.rhel9.8.x86_64.rpm pgdg 1.20220917 21.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/plsh_17-1.20220917-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 plsh_17 plsh_17-1.20220917-6PGDG.rhel9.x86_64.rpm pgdg 1.20220917 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/plsh_17-1.20220917-6PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel9.9.aarch64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/plsh_17-1.20220917-13PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel9.8.aarch64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/plsh_17-1.20220917-13PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel9.7.aarch64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/plsh_17-1.20220917-13PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 plsh_17 plsh_17-1.20220917-9PGDG.rhel9.8.aarch64.rpm pgdg 1.20220917 21.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/plsh_17-1.20220917-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 plsh_17 plsh_17-1.20220917-6PGDG.rhel9.aarch64.rpm pgdg 1.20220917 21.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/plsh_17-1.20220917-6PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel10.3.x86_64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/plsh_17-1.20220917-13PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel10.2.x86_64.rpm pgdg 1.20220917 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/plsh_17-1.20220917-13PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel10.1.x86_64.rpm pgdg 1.20220917 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/plsh_17-1.20220917-13PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 plsh_17 plsh_17-1.20220917-9PGDG.rhel10.2.x86_64.rpm pgdg 1.20220917 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/plsh_17-1.20220917-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 plsh_17 plsh_17-1.20220917-7PGDG.rhel10.x86_64.rpm pgdg 1.20220917 21.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/plsh_17-1.20220917-7PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel10.3.aarch64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/plsh_17-1.20220917-13PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel10.2.aarch64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/plsh_17-1.20220917-13PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 plsh_17 plsh_17-1.20220917-13PGDG.rhel10.1.aarch64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/plsh_17-1.20220917-13PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 plsh_17 plsh_17-1.20220917-9PGDG.rhel10.2.aarch64.rpm pgdg 1.20220917 21.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/plsh_17-1.20220917-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 plsh_17 plsh_17-1.20220917-7PGDG.rhel10.aarch64.rpm pgdg 1.20220917 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/plsh_17-1.20220917-7PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-5.pgdg12+1_amd64.deb pgdg 1.20220917 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-5.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg12+3_amd64.deb pgdg 1.20220917 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg12+3_amd64.deb
@ d12.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg12+2_amd64.deb pgdg 1.20220917 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-5.pgdg12+1_arm64.deb pgdg 1.20220917 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-5.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg12+3_arm64.deb pgdg 1.20220917 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg12+3_arm64.deb
@ d12.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg12+2_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-5.pgdg13+1_amd64.deb pgdg 1.20220917 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-5.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg13+3_amd64.deb pgdg 1.20220917 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg13+3_amd64.deb
@ d13.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg13+2_amd64.deb pgdg 1.20220917 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-5.pgdg13+1_arm64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-5.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg13+3_arm64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg13+3_arm64.deb
@ d13.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg13+2_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-5.pgdg22.04+1_amd64.deb pgdg 1.20220917 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg22.04+3_amd64.deb pgdg 1.20220917 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg22.04+3_amd64.deb
@ u22.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg22.04+2_amd64.deb pgdg 1.20220917 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-5.pgdg22.04+1_arm64.deb pgdg 1.20220917 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg22.04+3_arm64.deb pgdg 1.20220917 33.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg22.04+3_arm64.deb
@ u22.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg22.04+2_arm64.deb pgdg 1.20220917 33.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-5.pgdg24.04+1_amd64.deb pgdg 1.20220917 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg24.04+3_amd64.deb pgdg 1.20220917 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg24.04+3_amd64.deb
@ u24.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg24.04+2_amd64.deb pgdg 1.20220917 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-5.pgdg24.04+1_arm64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg24.04+3_arm64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg24.04+3_arm64.deb
@ u24.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg24.04+2_arm64.deb pgdg 1.20220917 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-5.pgdg26.04+1_amd64.deb pgdg 1.20220917 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg26.04+3_amd64.deb pgdg 1.20220917 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg26.04+3_amd64.deb
@ u26.x86_64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg26.04+2_amd64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-5.pgdg26.04+1_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg26.04+3_arm64.deb pgdg 1.20220917 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg26.04+3_arm64.deb
@ u26.aarch64 17 postgresql-17-plsh postgresql-17-plsh_1.20220917-4.pgdg26.04+2_arm64.deb pgdg 1.20220917 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-17-plsh_1.20220917-4.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel8.10.x86_64.rpm pgdg 1.20220917 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/plsh_16-1.20220917-13PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 plsh_16 plsh_16-1.20220917-4PGDG.rhel8.x86_64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/plsh_16-1.20220917-4PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel8.10.aarch64.rpm pgdg 1.20220917 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/plsh_16-1.20220917-13PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 plsh_16 plsh_16-1.20220917-4PGDG.rhel8.aarch64.rpm pgdg 1.20220917 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/plsh_16-1.20220917-4PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel9.9.x86_64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/plsh_16-1.20220917-13PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel9.8.x86_64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/plsh_16-1.20220917-13PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel9.7.x86_64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/plsh_16-1.20220917-13PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 plsh_16 plsh_16-1.20220917-9PGDG.rhel9.8.x86_64.rpm pgdg 1.20220917 21.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/plsh_16-1.20220917-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 plsh_16 plsh_16-1.20220917-4PGDG.rhel9.x86_64.rpm pgdg 1.20220917 21.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/plsh_16-1.20220917-4PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel9.9.aarch64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/plsh_16-1.20220917-13PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel9.8.aarch64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/plsh_16-1.20220917-13PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel9.7.aarch64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/plsh_16-1.20220917-13PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 plsh_16 plsh_16-1.20220917-9PGDG.rhel9.8.aarch64.rpm pgdg 1.20220917 21.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/plsh_16-1.20220917-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 plsh_16 plsh_16-1.20220917-4PGDG.rhel9.aarch64.rpm pgdg 1.20220917 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/plsh_16-1.20220917-4PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel10.3.x86_64.rpm pgdg 1.20220917 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/plsh_16-1.20220917-13PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel10.2.x86_64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/plsh_16-1.20220917-13PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel10.1.x86_64.rpm pgdg 1.20220917 22.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/plsh_16-1.20220917-13PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 plsh_16 plsh_16-1.20220917-9PGDG.rhel10.2.x86_64.rpm pgdg 1.20220917 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/plsh_16-1.20220917-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 plsh_16 plsh_16-1.20220917-7PGDG.rhel10.x86_64.rpm pgdg 1.20220917 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/plsh_16-1.20220917-7PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel10.3.aarch64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/plsh_16-1.20220917-13PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel10.2.aarch64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/plsh_16-1.20220917-13PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 plsh_16 plsh_16-1.20220917-13PGDG.rhel10.1.aarch64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/plsh_16-1.20220917-13PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 plsh_16 plsh_16-1.20220917-9PGDG.rhel10.2.aarch64.rpm pgdg 1.20220917 21.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/plsh_16-1.20220917-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 plsh_16 plsh_16-1.20220917-7PGDG.rhel10.aarch64.rpm pgdg 1.20220917 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/plsh_16-1.20220917-7PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-5.pgdg12+1_amd64.deb pgdg 1.20220917 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-5.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg12+3_amd64.deb pgdg 1.20220917 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg12+3_amd64.deb
@ d12.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg12+2_amd64.deb pgdg 1.20220917 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-5.pgdg12+1_arm64.deb pgdg 1.20220917 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-5.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg12+3_arm64.deb pgdg 1.20220917 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg12+3_arm64.deb
@ d12.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg12+2_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-5.pgdg13+1_amd64.deb pgdg 1.20220917 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-5.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg13+3_amd64.deb pgdg 1.20220917 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg13+3_amd64.deb
@ d13.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg13+2_amd64.deb pgdg 1.20220917 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-5.pgdg13+1_arm64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-5.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg13+3_arm64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg13+3_arm64.deb
@ d13.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg13+2_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-5.pgdg22.04+1_amd64.deb pgdg 1.20220917 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg22.04+3_amd64.deb pgdg 1.20220917 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg22.04+3_amd64.deb
@ u22.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg22.04+2_amd64.deb pgdg 1.20220917 33.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-5.pgdg22.04+1_arm64.deb pgdg 1.20220917 33.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg22.04+3_arm64.deb pgdg 1.20220917 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg22.04+3_arm64.deb
@ u22.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg22.04+2_arm64.deb pgdg 1.20220917 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-5.pgdg24.04+1_amd64.deb pgdg 1.20220917 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg24.04+3_amd64.deb pgdg 1.20220917 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg24.04+3_amd64.deb
@ u24.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg24.04+2_amd64.deb pgdg 1.20220917 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-5.pgdg24.04+1_arm64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg24.04+3_arm64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg24.04+3_arm64.deb
@ u24.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg24.04+2_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-5.pgdg26.04+1_amd64.deb pgdg 1.20220917 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg26.04+3_amd64.deb pgdg 1.20220917 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg26.04+3_amd64.deb
@ u26.x86_64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg26.04+2_amd64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-5.pgdg26.04+1_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg26.04+3_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg26.04+3_arm64.deb
@ u26.aarch64 16 postgresql-16-plsh postgresql-16-plsh_1.20220917-4.pgdg26.04+2_arm64.deb pgdg 1.20220917 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-16-plsh_1.20220917-4.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel8.10.x86_64.rpm pgdg 1.20220917 23.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/plsh_15-1.20220917-13PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 plsh_15 plsh_15-1.20220917-1.rhel8.x86_64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/plsh_15-1.20220917-1.rhel8.x86_64.rpm
@ el8.aarch64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel8.10.aarch64.rpm pgdg 1.20220917 23.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/plsh_15-1.20220917-13PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 plsh_15 plsh_15-1.20220917-1.rhel8.aarch64.rpm pgdg 1.20220917 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/plsh_15-1.20220917-1.rhel8.aarch64.rpm
@ el9.x86_64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel9.9.x86_64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/plsh_15-1.20220917-13PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel9.8.x86_64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/plsh_15-1.20220917-13PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel9.7.x86_64.rpm pgdg 1.20220917 22.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/plsh_15-1.20220917-13PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 plsh_15 plsh_15-1.20220917-9PGDG.rhel9.8.x86_64.rpm pgdg 1.20220917 21.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/plsh_15-1.20220917-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 plsh_15 plsh_15-1.20220917-1.rhel9.x86_64.rpm pgdg 1.20220917 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/plsh_15-1.20220917-1.rhel9.x86_64.rpm
@ el9.aarch64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel9.9.aarch64.rpm pgdg 1.20220917 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/plsh_15-1.20220917-13PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel9.8.aarch64.rpm pgdg 1.20220917 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/plsh_15-1.20220917-13PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel9.7.aarch64.rpm pgdg 1.20220917 21.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/plsh_15-1.20220917-13PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 plsh_15 plsh_15-1.20220917-9PGDG.rhel9.8.aarch64.rpm pgdg 1.20220917 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/plsh_15-1.20220917-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 plsh_15 plsh_15-1.20220917-1.rhel9.aarch64.rpm pgdg 1.20220917 20.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/plsh_15-1.20220917-1.rhel9.aarch64.rpm
@ el10.x86_64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel10.3.x86_64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/plsh_15-1.20220917-13PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel10.2.x86_64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/plsh_15-1.20220917-13PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel10.1.x86_64.rpm pgdg 1.20220917 22.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/plsh_15-1.20220917-13PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 plsh_15 plsh_15-1.20220917-9PGDG.rhel10.2.x86_64.rpm pgdg 1.20220917 21.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/plsh_15-1.20220917-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 plsh_15 plsh_15-1.20220917-7PGDG.rhel10.x86_64.rpm pgdg 1.20220917 21.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/plsh_15-1.20220917-7PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel10.3.aarch64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/plsh_15-1.20220917-13PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel10.2.aarch64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/plsh_15-1.20220917-13PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 plsh_15 plsh_15-1.20220917-13PGDG.rhel10.1.aarch64.rpm pgdg 1.20220917 22.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/plsh_15-1.20220917-13PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 plsh_15 plsh_15-1.20220917-9PGDG.rhel10.2.aarch64.rpm pgdg 1.20220917 21.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/plsh_15-1.20220917-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 plsh_15 plsh_15-1.20220917-7PGDG.rhel10.aarch64.rpm pgdg 1.20220917 21.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/plsh_15-1.20220917-7PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-5.pgdg12+1_amd64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-5.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg12+3_amd64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg12+3_amd64.deb
@ d12.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg12+2_amd64.deb pgdg 1.20220917 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-5.pgdg12+1_arm64.deb pgdg 1.20220917 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-5.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg12+3_arm64.deb pgdg 1.20220917 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg12+3_arm64.deb
@ d12.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg12+2_arm64.deb pgdg 1.20220917 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-5.pgdg13+1_amd64.deb pgdg 1.20220917 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-5.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg13+3_amd64.deb pgdg 1.20220917 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg13+3_amd64.deb
@ d13.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg13+2_amd64.deb pgdg 1.20220917 27.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-5.pgdg13+1_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-5.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg13+3_arm64.deb pgdg 1.20220917 27.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg13+3_arm64.deb
@ d13.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg13+2_arm64.deb pgdg 1.20220917 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-5.pgdg22.04+1_amd64.deb pgdg 1.20220917 33.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-5.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg22.04+3_amd64.deb pgdg 1.20220917 33.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg22.04+3_amd64.deb
@ u22.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg22.04+2_amd64.deb pgdg 1.20220917 33.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-5.pgdg22.04+1_arm64.deb pgdg 1.20220917 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-5.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg22.04+3_arm64.deb pgdg 1.20220917 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg22.04+3_arm64.deb
@ u22.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg22.04+2_arm64.deb pgdg 1.20220917 32.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-5.pgdg24.04+1_amd64.deb pgdg 1.20220917 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-5.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg24.04+3_amd64.deb pgdg 1.20220917 27.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg24.04+3_amd64.deb
@ u24.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg24.04+2_amd64.deb pgdg 1.20220917 27.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-5.pgdg24.04+1_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-5.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg24.04+3_arm64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg24.04+3_arm64.deb
@ u24.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg24.04+2_arm64.deb pgdg 1.20220917 26.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-5.pgdg26.04+1_amd64.deb pgdg 1.20220917 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-5.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg26.04+3_amd64.deb pgdg 1.20220917 27.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg26.04+3_amd64.deb
@ u26.x86_64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg26.04+2_amd64.deb pgdg 1.20220917 27.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-5.pgdg26.04+1_arm64.deb pgdg 1.20220917 26.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-5.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg26.04+3_arm64.deb pgdg 1.20220917 26.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg26.04+3_arm64.deb
@ u26.aarch64 15 postgresql-15-plsh postgresql-15-plsh_1.20220917-4.pgdg26.04+2_arm64.deb pgdg 1.20220917 26.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-plsh/postgresql-15-plsh_1.20220917-4.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `plsh` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install plsh
```

```bash {tab="pig" value="pig"}
pig ext install -y plsh -v 19  # PG 19
pig ext install -y plsh -v 18  # PG 18
pig ext install -y plsh -v 17  # PG 17
pig ext install -y plsh -v 16  # PG 16
pig ext install -y plsh -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y plsh_19       # PG 19
dnf install -y plsh_18       # PG 18
dnf install -y plsh_17       # PG 17
dnf install -y plsh_16       # PG 16
dnf install -y plsh_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-plsh   # PG 19
apt install -y postgresql-18-plsh   # PG 18
apt install -y postgresql-17-plsh   # PG 17
apt install -y postgresql-16-plsh   # PG 16
apt install -y postgresql-15-plsh   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "plsh";
```




## 用法

> [plsh: PL/sh Shell 过程语言](https://github.com/petere/plsh)

`plsh` 允许将 PostgreSQL 函数编写为 Shell 脚本。函数体必须以 shebang 行开头，指定解释器。

```sql
CREATE EXTENSION plsh;
```

### 创建 Shell 函数

```sql
CREATE FUNCTION concat(text, text) RETURNS text AS '
#!/bin/sh
echo "$1$2"
' LANGUAGE plsh;

SELECT concat('hello ', 'world');  -- 'hello world'
```

### 参数传递

函数参数作为位置 Shell 变量（`$1`、`$2` 等）传递：

```sql
CREATE FUNCTION file_line_count(filename text) RETURNS int AS '
#!/bin/sh
wc -l < "$1"
' LANGUAGE plsh;
```

### 返回值

- 标准输出成为返回值（尾部换行符被去除）
- 空输出返回 NULL
- 标准错误输出会导致函数中止，并将其作为错误消息
- 非零退出状态会触发错误

```sql
CREATE FUNCTION system_uptime() RETURNS text AS '
#!/bin/sh
uptime
' LANGUAGE plsh;
```

### 数据库访问

不支持直接 SPI 访问，但由于 libpq 环境变量已预配置，可以使用 `psql`：

```sql
CREATE FUNCTION query_db(x int) RETURNS text AS $$
#!/bin/sh
psql -At -c "SELECT name FROM users WHERE id = $1"
$$  LANGUAGE plsh;
```

### 触发器函数

触发器上下文通过环境变量提供：

| 变量 | 说明 |
|------|------|
| `PLSH_TG_NAME` | 触发器名称 |
| `PLSH_TG_WHEN` | `BEFORE`、`INSTEAD OF` 或 `AFTER` |
| `PLSH_TG_LEVEL` | `ROW` 或 `STATEMENT` |
| `PLSH_TG_OP` | `DELETE`、`INSERT`、`UPDATE` 或 `TRUNCATE` |
| `PLSH_TG_TABLE_NAME` | 目标表名 |
| `PLSH_TG_TABLE_SCHEMA` | 目标表所在模式 |

事件触发器变量：`PLSH_TG_EVENT`、`PLSH_TG_TAG`。

### 内联执行

```sql
DO E'#!/bin/sh\necho "running shell command"' LANGUAGE plsh;
```

### 安全性

`plsh` 不应声明为 `TRUSTED`，因为 Shell 脚本在 PostgreSQL 用户权限下具有完全的操作系统级访问权限。只有超级用户应创建 `plsh` 函数。
