---
title: "unit"
linkTitle: "unit"
description: "SI 国标单位扩展"
weight: 3550
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/df7cb/postgresql-unit">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">df7cb/postgresql-unit</div>
    <div class="ext-card__desc">https://github.com/df7cb/postgresql-unit</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/postgresql-unit-7.10.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">postgresql-unit-7.10.tar.gz</div>
    <div class="ext-card__desc">postgresql-unit-7.10.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pgunit`**](/ext/e/unit) | `7.11` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license gpl30orlater" href="/ext/license#gpl30orlater">GPL-3.0-or-later</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3550  | [**`unit`**](/ext/e/unit) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`plpgsql`](/ext/e/plpgsql) [`pgmp`](/ext/e/pgmp) [`numeral`](/ext/e/numeral) [`pg_rational`](/ext/e/pg_rational) [`uint`](/ext/e/uint) [`uint128`](/ext/e/uint128) [`seg`](/ext/e/seg) [`cube`](/ext/e/cube) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `7.11` | {{< pgvers "19,18,17,16,15" >}} | `pgunit` | `plpgsql` |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `7.11` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-unit_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `7.11` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-unit` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 4 | AVAIL PGDG 7.11 4 | AVAIL PGDG 7.11 5 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 4 | AVAIL PGDG 7.11 4 | AVAIL PGDG 7.11 5 |
| el9.x86_64 | AVAIL PGDG 7.11 6 | AVAIL PGDG 7.11 8 | AVAIL PGDG 7.11 9 | AVAIL PGDG 7.11 9 | AVAIL PGDG 7.11 10 |
| el9.aarch64 | AVAIL PGDG 7.11 6 | AVAIL PGDG 7.11 8 | AVAIL PGDG 7.11 9 | AVAIL PGDG 7.11 9 | AVAIL PGDG 7.11 10 |
| el10.x86_64 | AVAIL PGDG 7.11 6 | AVAIL PGDG 7.11 8 | AVAIL PGDG 7.11 8 | AVAIL PGDG 7.11 8 | AVAIL PGDG 7.11 8 |
| el10.aarch64 | AVAIL PGDG 7.11 6 | AVAIL PGDG 7.11 8 | AVAIL PGDG 7.11 8 | AVAIL PGDG 7.11 8 | AVAIL PGDG 7.11 8 |
| d12.x86_64 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 |
| d12.aarch64 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 |
| d13.x86_64 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 |
| d13.aarch64 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 |
| u22.x86_64 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 |
| u22.aarch64 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 |
| u24.x86_64 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 |
| u24.aarch64 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 |
| u26.x86_64 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 |
| u26.aarch64 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 | AVAIL PGDG 7.11 3 |
@ el9.x86_64 19 postgresql-unit_19 postgresql-unit_19-7.11-1PGDG.rhel9.9.x86_64.rpm pgdg 7.11 124.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgresql-unit_19-7.11-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 postgresql-unit_19 postgresql-unit_19-7.11-1PGDG.rhel9.8.x86_64.rpm pgdg 7.11 124.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgresql-unit_19-7.11-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 postgresql-unit_19 postgresql-unit_19-7.11-1PGDG.rhel9.7.x86_64.rpm pgdg 7.11 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgresql-unit_19-7.11-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 postgresql-unit_19 postgresql-unit_19-7.10-10PGDG.rhel9.9.x86_64.rpm pgdg 7.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgresql-unit_19-7.10-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 postgresql-unit_19 postgresql-unit_19-7.10-10PGDG.rhel9.8.x86_64.rpm pgdg 7.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgresql-unit_19-7.10-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 postgresql-unit_19 postgresql-unit_19-7.10-10PGDG.rhel9.7.x86_64.rpm pgdg 7.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgresql-unit_19-7.10-10PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 postgresql-unit_19 postgresql-unit_19-7.11-1PGDG.rhel9.9.aarch64.rpm pgdg 7.11 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgresql-unit_19-7.11-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 postgresql-unit_19 postgresql-unit_19-7.11-1PGDG.rhel9.8.aarch64.rpm pgdg 7.11 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgresql-unit_19-7.11-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 postgresql-unit_19 postgresql-unit_19-7.11-1PGDG.rhel9.7.aarch64.rpm pgdg 7.11 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgresql-unit_19-7.11-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 postgresql-unit_19 postgresql-unit_19-7.10-10PGDG.rhel9.9.aarch64.rpm pgdg 7.10 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgresql-unit_19-7.10-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 postgresql-unit_19 postgresql-unit_19-7.10-10PGDG.rhel9.8.aarch64.rpm pgdg 7.10 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgresql-unit_19-7.10-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 postgresql-unit_19 postgresql-unit_19-7.10-10PGDG.rhel9.7.aarch64.rpm pgdg 7.10 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgresql-unit_19-7.10-10PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 postgresql-unit_19 postgresql-unit_19-7.11-1PGDG.rhel10.3.x86_64.rpm pgdg 7.11 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgresql-unit_19-7.11-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 postgresql-unit_19 postgresql-unit_19-7.11-1PGDG.rhel10.2.x86_64.rpm pgdg 7.11 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgresql-unit_19-7.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 postgresql-unit_19 postgresql-unit_19-7.11-1PGDG.rhel10.1.x86_64.rpm pgdg 7.11 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgresql-unit_19-7.11-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 postgresql-unit_19 postgresql-unit_19-7.10-10PGDG.rhel10.3.x86_64.rpm pgdg 7.10 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgresql-unit_19-7.10-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 postgresql-unit_19 postgresql-unit_19-7.10-10PGDG.rhel10.2.x86_64.rpm pgdg 7.10 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgresql-unit_19-7.10-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 postgresql-unit_19 postgresql-unit_19-7.10-10PGDG.rhel10.1.x86_64.rpm pgdg 7.10 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgresql-unit_19-7.10-10PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 postgresql-unit_19 postgresql-unit_19-7.11-1PGDG.rhel10.3.aarch64.rpm pgdg 7.11 124.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgresql-unit_19-7.11-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 postgresql-unit_19 postgresql-unit_19-7.11-1PGDG.rhel10.2.aarch64.rpm pgdg 7.11 124.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgresql-unit_19-7.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 postgresql-unit_19 postgresql-unit_19-7.11-1PGDG.rhel10.1.aarch64.rpm pgdg 7.11 124.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgresql-unit_19-7.11-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 postgresql-unit_19 postgresql-unit_19-7.10-10PGDG.rhel10.3.aarch64.rpm pgdg 7.10 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgresql-unit_19-7.10-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 postgresql-unit_19 postgresql-unit_19-7.10-10PGDG.rhel10.2.aarch64.rpm pgdg 7.10 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgresql-unit_19-7.10-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 postgresql-unit_19 postgresql-unit_19-7.10-10PGDG.rhel10.1.aarch64.rpm pgdg 7.10 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgresql-unit_19-7.10-10PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-unit postgresql-19-unit_7.11-1.pgdg12+1_amd64.deb pgdg 7.11 159.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.11-1.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg12+2_amd64.deb pgdg 7.10 158.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg12+1_amd64.deb pgdg 7.10 158.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-unit postgresql-19-unit_7.11-1.pgdg12+1_arm64.deb pgdg 7.11 158.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.11-1.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg12+2_arm64.deb pgdg 7.10 157.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg12+1_arm64.deb pgdg 7.10 157.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-unit postgresql-19-unit_7.11-1.pgdg13+1_amd64.deb pgdg 7.11 159.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.11-1.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg13+2_amd64.deb pgdg 7.10 158.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg13+1_amd64.deb pgdg 7.10 158.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-unit postgresql-19-unit_7.11-1.pgdg13+1_arm64.deb pgdg 7.11 158.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.11-1.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg13+2_arm64.deb pgdg 7.10 157.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg13+1_arm64.deb pgdg 7.10 157.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-unit postgresql-19-unit_7.11-1.pgdg22.04+1_amd64.deb pgdg 7.11 161.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.11-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg22.04+2_amd64.deb pgdg 7.10 160.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg22.04+1_amd64.deb pgdg 7.10 160.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-unit postgresql-19-unit_7.11-1.pgdg22.04+1_arm64.deb pgdg 7.11 159.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.11-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg22.04+2_arm64.deb pgdg 7.10 158.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg22.04+1_arm64.deb pgdg 7.10 158.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-unit postgresql-19-unit_7.11-1.pgdg24.04+1_amd64.deb pgdg 7.11 159.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.11-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg24.04+2_amd64.deb pgdg 7.10 158.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg24.04+1_amd64.deb pgdg 7.10 158.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-unit postgresql-19-unit_7.11-1.pgdg24.04+1_arm64.deb pgdg 7.11 158.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.11-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg24.04+2_arm64.deb pgdg 7.10 157.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg24.04+1_arm64.deb pgdg 7.10 157.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-unit postgresql-19-unit_7.11-1.pgdg26.04+1_amd64.deb pgdg 7.11 157.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.11-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg26.04+2_amd64.deb pgdg 7.10 156.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg26.04+1_amd64.deb pgdg 7.10 156.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-unit postgresql-19-unit_7.11-1.pgdg26.04+1_arm64.deb pgdg 7.11 156.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.11-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg26.04+2_arm64.deb pgdg 7.10 155.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-unit postgresql-19-unit_7.10-2.pgdg26.04+1_arm64.deb pgdg 7.10 155.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-19-unit_7.10-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel8.10.x86_64.rpm pgdg 7.11 129.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/postgresql-unit_18-7.11-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel8.10.x86_64.rpm pgdg 7.10 129.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/postgresql-unit_18-7.10-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.10-4PGDG.rhel8.x86_64.rpm pgdg 7.10 128.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/postgresql-unit_18-7.10-4PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel8.10.aarch64.rpm pgdg 7.11 128.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/postgresql-unit_18-7.11-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel8.10.aarch64.rpm pgdg 7.10 128.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/postgresql-unit_18-7.10-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.10-4PGDG.rhel8.aarch64.rpm pgdg 7.10 127.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/postgresql-unit_18-7.10-4PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel9.9.x86_64.rpm pgdg 7.11 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql-unit_18-7.11-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel9.8.x86_64.rpm pgdg 7.11 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql-unit_18-7.11-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel9.7.x86_64.rpm pgdg 7.11 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql-unit_18-7.11-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel9.9.x86_64.rpm pgdg 7.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql-unit_18-7.10-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel9.8.x86_64.rpm pgdg 7.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql-unit_18-7.10-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel9.7.x86_64.rpm pgdg 7.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql-unit_18-7.10-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.10-6PGDG.rhel9.8.x86_64.rpm pgdg 7.10 123.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql-unit_18-7.10-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.10-4PGDG.rhel9.x86_64.rpm pgdg 7.10 123.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql-unit_18-7.10-4PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel9.9.aarch64.rpm pgdg 7.11 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql-unit_18-7.11-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel9.8.aarch64.rpm pgdg 7.11 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql-unit_18-7.11-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel9.7.aarch64.rpm pgdg 7.11 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql-unit_18-7.11-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel9.9.aarch64.rpm pgdg 7.10 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql-unit_18-7.10-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel9.8.aarch64.rpm pgdg 7.10 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql-unit_18-7.10-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel9.7.aarch64.rpm pgdg 7.10 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql-unit_18-7.10-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.10-6PGDG.rhel9.8.aarch64.rpm pgdg 7.10 122.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql-unit_18-7.10-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.10-4PGDG.rhel9.aarch64.rpm pgdg 7.10 122.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql-unit_18-7.10-4PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel10.3.x86_64.rpm pgdg 7.11 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql-unit_18-7.11-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel10.2.x86_64.rpm pgdg 7.11 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql-unit_18-7.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel10.1.x86_64.rpm pgdg 7.11 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql-unit_18-7.11-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel10.3.x86_64.rpm pgdg 7.10 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql-unit_18-7.10-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel10.2.x86_64.rpm pgdg 7.10 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql-unit_18-7.10-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel10.1.x86_64.rpm pgdg 7.10 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql-unit_18-7.10-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.10-6PGDG.rhel10.2.x86_64.rpm pgdg 7.10 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql-unit_18-7.10-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgresql-unit_18 postgresql-unit_18-7.10-4PGDG.rhel10.x86_64.rpm pgdg 7.10 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql-unit_18-7.10-4PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel10.3.aarch64.rpm pgdg 7.11 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql-unit_18-7.11-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel10.2.aarch64.rpm pgdg 7.11 124.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql-unit_18-7.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.11-1PGDG.rhel10.1.aarch64.rpm pgdg 7.11 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql-unit_18-7.11-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel10.3.aarch64.rpm pgdg 7.10 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql-unit_18-7.10-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel10.2.aarch64.rpm pgdg 7.10 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql-unit_18-7.10-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.10-10PGDG.rhel10.1.aarch64.rpm pgdg 7.10 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql-unit_18-7.10-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.10-6PGDG.rhel10.2.aarch64.rpm pgdg 7.10 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql-unit_18-7.10-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgresql-unit_18 postgresql-unit_18-7.10-4PGDG.rhel10.aarch64.rpm pgdg 7.10 123.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql-unit_18-7.10-4PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-unit postgresql-18-unit_7.11-1.pgdg12+1_amd64.deb pgdg 7.11 159.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.11-1.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg12+2_amd64.deb pgdg 7.10 158.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg12+1_amd64.deb pgdg 7.10 158.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-unit postgresql-18-unit_7.11-1.pgdg12+1_arm64.deb pgdg 7.11 157.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.11-1.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg12+2_arm64.deb pgdg 7.10 157.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg12+1_arm64.deb pgdg 7.10 157.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-unit postgresql-18-unit_7.11-1.pgdg13+1_amd64.deb pgdg 7.11 159.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.11-1.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg13+2_amd64.deb pgdg 7.10 158.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg13+1_amd64.deb pgdg 7.10 158.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-unit postgresql-18-unit_7.11-1.pgdg13+1_arm64.deb pgdg 7.11 158.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.11-1.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg13+2_arm64.deb pgdg 7.10 157.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg13+1_arm64.deb pgdg 7.10 157.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-unit postgresql-18-unit_7.11-1.pgdg22.04+1_amd64.deb pgdg 7.11 161.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.11-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg22.04+2_amd64.deb pgdg 7.10 160.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg22.04+1_amd64.deb pgdg 7.10 160.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-unit postgresql-18-unit_7.11-1.pgdg22.04+1_arm64.deb pgdg 7.11 159.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.11-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg22.04+2_arm64.deb pgdg 7.10 158.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg22.04+1_arm64.deb pgdg 7.10 158.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-unit postgresql-18-unit_7.11-1.pgdg24.04+1_amd64.deb pgdg 7.11 159.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.11-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg24.04+2_amd64.deb pgdg 7.10 159.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg24.04+1_amd64.deb pgdg 7.10 158.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-unit postgresql-18-unit_7.11-1.pgdg24.04+1_arm64.deb pgdg 7.11 158.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.11-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg24.04+2_arm64.deb pgdg 7.10 157.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg24.04+1_arm64.deb pgdg 7.10 157.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-unit postgresql-18-unit_7.11-1.pgdg26.04+1_amd64.deb pgdg 7.11 157.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.11-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg26.04+2_amd64.deb pgdg 7.10 156.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg26.04+1_amd64.deb pgdg 7.10 157.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-unit postgresql-18-unit_7.11-1.pgdg26.04+1_arm64.deb pgdg 7.11 156.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.11-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg26.04+2_arm64.deb pgdg 7.10 155.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-unit postgresql-18-unit_7.10-2.pgdg26.04+1_arm64.deb pgdg 7.10 156.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-18-unit_7.10-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel8.10.x86_64.rpm pgdg 7.11 129.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/postgresql-unit_17-7.11-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel8.10.x86_64.rpm pgdg 7.10 129.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/postgresql-unit_17-7.10-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.10-1PGDG.rhel8.x86_64.rpm pgdg 7.10 128.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/postgresql-unit_17-7.10-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.9-1PGDG.rhel8.x86_64.rpm pgdg 7.9 90.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/postgresql-unit_17-7.9-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel8.10.aarch64.rpm pgdg 7.11 128.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/postgresql-unit_17-7.11-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel8.10.aarch64.rpm pgdg 7.10 128.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/postgresql-unit_17-7.10-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.10-1PGDG.rhel8.aarch64.rpm pgdg 7.10 127.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/postgresql-unit_17-7.10-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.9-1PGDG.rhel8.aarch64.rpm pgdg 7.9 89.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/postgresql-unit_17-7.9-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel9.9.x86_64.rpm pgdg 7.11 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-unit_17-7.11-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel9.8.x86_64.rpm pgdg 7.11 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-unit_17-7.11-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel9.7.x86_64.rpm pgdg 7.11 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-unit_17-7.11-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel9.9.x86_64.rpm pgdg 7.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-unit_17-7.10-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel9.8.x86_64.rpm pgdg 7.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-unit_17-7.10-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel9.7.x86_64.rpm pgdg 7.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-unit_17-7.10-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.10-6PGDG.rhel9.8.x86_64.rpm pgdg 7.10 123.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-unit_17-7.10-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.10-1PGDG.rhel9.x86_64.rpm pgdg 7.10 123.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-unit_17-7.10-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.9-1PGDG.rhel9.x86_64.rpm pgdg 7.9 88.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-unit_17-7.9-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel9.9.aarch64.rpm pgdg 7.11 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-unit_17-7.11-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel9.8.aarch64.rpm pgdg 7.11 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-unit_17-7.11-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel9.7.aarch64.rpm pgdg 7.11 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-unit_17-7.11-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel9.9.aarch64.rpm pgdg 7.10 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-unit_17-7.10-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel9.8.aarch64.rpm pgdg 7.10 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-unit_17-7.10-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel9.7.aarch64.rpm pgdg 7.10 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-unit_17-7.10-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.10-6PGDG.rhel9.8.aarch64.rpm pgdg 7.10 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-unit_17-7.10-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.10-1PGDG.rhel9.aarch64.rpm pgdg 7.10 122.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-unit_17-7.10-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.9-1PGDG.rhel9.aarch64.rpm pgdg 7.9 87.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-unit_17-7.9-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel10.3.x86_64.rpm pgdg 7.11 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql-unit_17-7.11-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel10.2.x86_64.rpm pgdg 7.11 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql-unit_17-7.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel10.1.x86_64.rpm pgdg 7.11 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql-unit_17-7.11-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel10.3.x86_64.rpm pgdg 7.10 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql-unit_17-7.10-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel10.2.x86_64.rpm pgdg 7.10 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql-unit_17-7.10-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel10.1.x86_64.rpm pgdg 7.10 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql-unit_17-7.10-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.10-6PGDG.rhel10.2.x86_64.rpm pgdg 7.10 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql-unit_17-7.10-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgresql-unit_17 postgresql-unit_17-7.10-3PGDG.rhel10.x86_64.rpm pgdg 7.10 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql-unit_17-7.10-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel10.3.aarch64.rpm pgdg 7.11 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql-unit_17-7.11-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel10.2.aarch64.rpm pgdg 7.11 124.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql-unit_17-7.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.11-1PGDG.rhel10.1.aarch64.rpm pgdg 7.11 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql-unit_17-7.11-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel10.3.aarch64.rpm pgdg 7.10 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql-unit_17-7.10-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel10.2.aarch64.rpm pgdg 7.10 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql-unit_17-7.10-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.10-10PGDG.rhel10.1.aarch64.rpm pgdg 7.10 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql-unit_17-7.10-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.10-6PGDG.rhel10.2.aarch64.rpm pgdg 7.10 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql-unit_17-7.10-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgresql-unit_17 postgresql-unit_17-7.10-3PGDG.rhel10.aarch64.rpm pgdg 7.10 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql-unit_17-7.10-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-unit postgresql-17-unit_7.11-1.pgdg12+1_amd64.deb pgdg 7.11 159.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.11-1.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg12+2_amd64.deb pgdg 7.10 158.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg12+1_amd64.deb pgdg 7.10 158.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-unit postgresql-17-unit_7.11-1.pgdg12+1_arm64.deb pgdg 7.11 157.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.11-1.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg12+2_arm64.deb pgdg 7.10 157.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg12+1_arm64.deb pgdg 7.10 157.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-unit postgresql-17-unit_7.11-1.pgdg13+1_amd64.deb pgdg 7.11 159.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.11-1.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg13+2_amd64.deb pgdg 7.10 158.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg13+1_amd64.deb pgdg 7.10 158.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-unit postgresql-17-unit_7.11-1.pgdg13+1_arm64.deb pgdg 7.11 158.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.11-1.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg13+2_arm64.deb pgdg 7.10 157.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg13+1_arm64.deb pgdg 7.10 157.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-unit postgresql-17-unit_7.11-1.pgdg22.04+1_amd64.deb pgdg 7.11 165.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.11-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg22.04+2_amd64.deb pgdg 7.10 164.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg22.04+1_amd64.deb pgdg 7.10 164.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-unit postgresql-17-unit_7.11-1.pgdg22.04+1_arm64.deb pgdg 7.11 163.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.11-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg22.04+2_arm64.deb pgdg 7.10 162.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg22.04+1_arm64.deb pgdg 7.10 162.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-unit postgresql-17-unit_7.11-1.pgdg24.04+1_amd64.deb pgdg 7.11 159.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.11-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg24.04+2_amd64.deb pgdg 7.10 158.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg24.04+1_amd64.deb pgdg 7.10 158.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-unit postgresql-17-unit_7.11-1.pgdg24.04+1_arm64.deb pgdg 7.11 158.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.11-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg24.04+2_arm64.deb pgdg 7.10 157.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg24.04+1_arm64.deb pgdg 7.10 157.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-unit postgresql-17-unit_7.11-1.pgdg26.04+1_amd64.deb pgdg 7.11 157.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.11-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg26.04+2_amd64.deb pgdg 7.10 156.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg26.04+1_amd64.deb pgdg 7.10 158.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-unit postgresql-17-unit_7.11-1.pgdg26.04+1_arm64.deb pgdg 7.11 156.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.11-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg26.04+2_arm64.deb pgdg 7.10 155.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-unit postgresql-17-unit_7.10-2.pgdg26.04+1_arm64.deb pgdg 7.10 156.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-17-unit_7.10-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel8.10.x86_64.rpm pgdg 7.11 129.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/postgresql-unit_16-7.11-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel8.10.x86_64.rpm pgdg 7.10 129.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/postgresql-unit_16-7.10-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.10-1PGDG.rhel8.x86_64.rpm pgdg 7.10 128.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/postgresql-unit_16-7.10-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.9-1PGDG.rhel8.x86_64.rpm pgdg 7.9 90.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/postgresql-unit_16-7.9-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel8.10.aarch64.rpm pgdg 7.11 128.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/postgresql-unit_16-7.11-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel8.10.aarch64.rpm pgdg 7.10 128.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/postgresql-unit_16-7.10-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.10-1PGDG.rhel8.aarch64.rpm pgdg 7.10 127.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/postgresql-unit_16-7.10-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.9-1PGDG.rhel8.aarch64.rpm pgdg 7.9 89.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/postgresql-unit_16-7.9-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel9.9.x86_64.rpm pgdg 7.11 124.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-unit_16-7.11-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel9.8.x86_64.rpm pgdg 7.11 124.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-unit_16-7.11-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel9.7.x86_64.rpm pgdg 7.11 124.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-unit_16-7.11-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel9.9.x86_64.rpm pgdg 7.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-unit_16-7.10-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel9.8.x86_64.rpm pgdg 7.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-unit_16-7.10-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel9.7.x86_64.rpm pgdg 7.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-unit_16-7.10-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.10-6PGDG.rhel9.8.x86_64.rpm pgdg 7.10 123.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-unit_16-7.10-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.10-1PGDG.rhel9.x86_64.rpm pgdg 7.10 123.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-unit_16-7.10-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.9-1PGDG.rhel9.x86_64.rpm pgdg 7.9 88.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-unit_16-7.9-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel9.9.aarch64.rpm pgdg 7.11 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-unit_16-7.11-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel9.8.aarch64.rpm pgdg 7.11 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-unit_16-7.11-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel9.7.aarch64.rpm pgdg 7.11 123.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-unit_16-7.11-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel9.9.aarch64.rpm pgdg 7.10 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-unit_16-7.10-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel9.8.aarch64.rpm pgdg 7.10 123.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-unit_16-7.10-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel9.7.aarch64.rpm pgdg 7.10 123.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-unit_16-7.10-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.10-6PGDG.rhel9.8.aarch64.rpm pgdg 7.10 122.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-unit_16-7.10-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.10-1PGDG.rhel9.aarch64.rpm pgdg 7.10 122.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-unit_16-7.10-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.9-1PGDG.rhel9.aarch64.rpm pgdg 7.9 87.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-unit_16-7.9-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel10.3.x86_64.rpm pgdg 7.11 124.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql-unit_16-7.11-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel10.2.x86_64.rpm pgdg 7.11 124.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql-unit_16-7.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel10.1.x86_64.rpm pgdg 7.11 124.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql-unit_16-7.11-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel10.3.x86_64.rpm pgdg 7.10 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql-unit_16-7.10-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel10.2.x86_64.rpm pgdg 7.10 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql-unit_16-7.10-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel10.1.x86_64.rpm pgdg 7.10 124.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql-unit_16-7.10-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.10-6PGDG.rhel10.2.x86_64.rpm pgdg 7.10 123.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql-unit_16-7.10-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgresql-unit_16 postgresql-unit_16-7.10-3PGDG.rhel10.x86_64.rpm pgdg 7.10 123.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql-unit_16-7.10-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel10.3.aarch64.rpm pgdg 7.11 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql-unit_16-7.11-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel10.2.aarch64.rpm pgdg 7.11 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql-unit_16-7.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.11-1PGDG.rhel10.1.aarch64.rpm pgdg 7.11 124.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql-unit_16-7.11-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel10.3.aarch64.rpm pgdg 7.10 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql-unit_16-7.10-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel10.2.aarch64.rpm pgdg 7.10 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql-unit_16-7.10-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.10-10PGDG.rhel10.1.aarch64.rpm pgdg 7.10 123.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql-unit_16-7.10-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.10-6PGDG.rhel10.2.aarch64.rpm pgdg 7.10 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql-unit_16-7.10-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgresql-unit_16 postgresql-unit_16-7.10-3PGDG.rhel10.aarch64.rpm pgdg 7.10 123.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql-unit_16-7.10-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-unit postgresql-16-unit_7.11-1.pgdg12+1_amd64.deb pgdg 7.11 159.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.11-1.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg12+2_amd64.deb pgdg 7.10 158.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg12+1_amd64.deb pgdg 7.10 158.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-unit postgresql-16-unit_7.11-1.pgdg12+1_arm64.deb pgdg 7.11 157.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.11-1.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg12+2_arm64.deb pgdg 7.10 157.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg12+1_arm64.deb pgdg 7.10 157.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-unit postgresql-16-unit_7.11-1.pgdg13+1_amd64.deb pgdg 7.11 159.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.11-1.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg13+2_amd64.deb pgdg 7.10 158.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg13+1_amd64.deb pgdg 7.10 158.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-unit postgresql-16-unit_7.11-1.pgdg13+1_arm64.deb pgdg 7.11 158.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.11-1.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg13+2_arm64.deb pgdg 7.10 157.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg13+1_arm64.deb pgdg 7.10 157.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-unit postgresql-16-unit_7.11-1.pgdg22.04+1_amd64.deb pgdg 7.11 165.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.11-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg22.04+2_amd64.deb pgdg 7.10 164.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg22.04+1_amd64.deb pgdg 7.10 164.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-unit postgresql-16-unit_7.11-1.pgdg22.04+1_arm64.deb pgdg 7.11 163.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.11-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg22.04+2_arm64.deb pgdg 7.10 162.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg22.04+1_arm64.deb pgdg 7.10 162.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-unit postgresql-16-unit_7.11-1.pgdg24.04+1_amd64.deb pgdg 7.11 159.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.11-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg24.04+2_amd64.deb pgdg 7.10 158.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg24.04+1_amd64.deb pgdg 7.10 158.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-unit postgresql-16-unit_7.11-1.pgdg24.04+1_arm64.deb pgdg 7.11 158.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.11-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg24.04+2_arm64.deb pgdg 7.10 157.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg24.04+1_arm64.deb pgdg 7.10 157.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-unit postgresql-16-unit_7.11-1.pgdg26.04+1_amd64.deb pgdg 7.11 157.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.11-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg26.04+2_amd64.deb pgdg 7.10 156.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg26.04+1_amd64.deb pgdg 7.10 157.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-unit postgresql-16-unit_7.11-1.pgdg26.04+1_arm64.deb pgdg 7.11 156.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.11-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg26.04+2_arm64.deb pgdg 7.10 155.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-unit postgresql-16-unit_7.10-2.pgdg26.04+1_arm64.deb pgdg 7.10 156.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-16-unit_7.10-2.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel8.10.x86_64.rpm pgdg 7.11 130.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/postgresql-unit_15-7.11-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel8.10.x86_64.rpm pgdg 7.10 130.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/postgresql-unit_15-7.10-10PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.10-1PGDG.rhel8.x86_64.rpm pgdg 7.10 129.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/postgresql-unit_15-7.10-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.9-1PGDG.rhel8.x86_64.rpm pgdg 7.9 91.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/postgresql-unit_15-7.9-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.4-1.rhel8.x86_64.rpm pgdg 7.4 134.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/postgresql-unit_15-7.4-1.rhel8.x86_64.rpm
@ el8.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel8.10.aarch64.rpm pgdg 7.11 129.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/postgresql-unit_15-7.11-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel8.10.aarch64.rpm pgdg 7.10 128.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/postgresql-unit_15-7.10-10PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.10-1PGDG.rhel8.aarch64.rpm pgdg 7.10 127.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/postgresql-unit_15-7.10-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.9-1PGDG.rhel8.aarch64.rpm pgdg 7.9 89.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/postgresql-unit_15-7.9-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.4-1.rhel8.aarch64.rpm pgdg 7.4 133.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/postgresql-unit_15-7.4-1.rhel8.aarch64.rpm
@ el9.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel9.9.x86_64.rpm pgdg 7.11 126.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-unit_15-7.11-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel9.8.x86_64.rpm pgdg 7.11 126.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-unit_15-7.11-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel9.7.x86_64.rpm pgdg 7.11 126.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-unit_15-7.11-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel9.9.x86_64.rpm pgdg 7.10 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-unit_15-7.10-10PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel9.8.x86_64.rpm pgdg 7.10 125.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-unit_15-7.10-10PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel9.7.x86_64.rpm pgdg 7.10 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-unit_15-7.10-10PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.10-6PGDG.rhel9.8.x86_64.rpm pgdg 7.10 125.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-unit_15-7.10-6PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.10-1PGDG.rhel9.x86_64.rpm pgdg 7.10 125.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-unit_15-7.10-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.9-1PGDG.rhel9.x86_64.rpm pgdg 7.9 90.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-unit_15-7.9-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.4-1.rhel9.x86_64.rpm pgdg 7.4 136.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-unit_15-7.4-1.rhel9.x86_64.rpm
@ el9.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel9.9.aarch64.rpm pgdg 7.11 125.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-unit_15-7.11-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel9.8.aarch64.rpm pgdg 7.11 125.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-unit_15-7.11-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel9.7.aarch64.rpm pgdg 7.11 125.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-unit_15-7.11-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel9.9.aarch64.rpm pgdg 7.10 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-unit_15-7.10-10PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel9.8.aarch64.rpm pgdg 7.10 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-unit_15-7.10-10PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel9.7.aarch64.rpm pgdg 7.10 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-unit_15-7.10-10PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.10-6PGDG.rhel9.8.aarch64.rpm pgdg 7.10 124.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-unit_15-7.10-6PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.10-1PGDG.rhel9.aarch64.rpm pgdg 7.10 124.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-unit_15-7.10-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.9-1PGDG.rhel9.aarch64.rpm pgdg 7.9 89.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-unit_15-7.9-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.4-1.rhel9.aarch64.rpm pgdg 7.4 134.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-unit_15-7.4-1.rhel9.aarch64.rpm
@ el10.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel10.3.x86_64.rpm pgdg 7.11 126.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql-unit_15-7.11-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel10.2.x86_64.rpm pgdg 7.11 126.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql-unit_15-7.11-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel10.1.x86_64.rpm pgdg 7.11 126.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql-unit_15-7.11-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel10.3.x86_64.rpm pgdg 7.10 126.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql-unit_15-7.10-10PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel10.2.x86_64.rpm pgdg 7.10 126.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql-unit_15-7.10-10PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel10.1.x86_64.rpm pgdg 7.10 126.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql-unit_15-7.10-10PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.10-6PGDG.rhel10.2.x86_64.rpm pgdg 7.10 125.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql-unit_15-7.10-6PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgresql-unit_15 postgresql-unit_15-7.10-3PGDG.rhel10.x86_64.rpm pgdg 7.10 125.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql-unit_15-7.10-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel10.3.aarch64.rpm pgdg 7.11 125.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql-unit_15-7.11-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel10.2.aarch64.rpm pgdg 7.11 125.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql-unit_15-7.11-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.11-1PGDG.rhel10.1.aarch64.rpm pgdg 7.11 125.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql-unit_15-7.11-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel10.3.aarch64.rpm pgdg 7.10 125.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql-unit_15-7.10-10PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel10.2.aarch64.rpm pgdg 7.10 125.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql-unit_15-7.10-10PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.10-10PGDG.rhel10.1.aarch64.rpm pgdg 7.10 125.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql-unit_15-7.10-10PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.10-6PGDG.rhel10.2.aarch64.rpm pgdg 7.10 124.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql-unit_15-7.10-6PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgresql-unit_15 postgresql-unit_15-7.10-3PGDG.rhel10.aarch64.rpm pgdg 7.10 124.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql-unit_15-7.10-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-unit postgresql-15-unit_7.11-1.pgdg12+1_amd64.deb pgdg 7.11 160.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.11-1.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg12+2_amd64.deb pgdg 7.10 159.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg12+1_amd64.deb pgdg 7.10 159.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-unit postgresql-15-unit_7.11-1.pgdg12+1_arm64.deb pgdg 7.11 158.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.11-1.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg12+2_arm64.deb pgdg 7.10 157.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg12+1_arm64.deb pgdg 7.10 157.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-unit postgresql-15-unit_7.11-1.pgdg13+1_amd64.deb pgdg 7.11 160.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.11-1.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg13+2_amd64.deb pgdg 7.10 159.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg13+1_amd64.deb pgdg 7.10 159.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-unit postgresql-15-unit_7.11-1.pgdg13+1_arm64.deb pgdg 7.11 158.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.11-1.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg13+2_arm64.deb pgdg 7.10 158.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg13+1_arm64.deb pgdg 7.10 157.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-unit postgresql-15-unit_7.11-1.pgdg22.04+1_amd64.deb pgdg 7.11 166.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.11-1.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg22.04+2_amd64.deb pgdg 7.10 165.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg22.04+1_amd64.deb pgdg 7.10 165.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-unit postgresql-15-unit_7.11-1.pgdg22.04+1_arm64.deb pgdg 7.11 164.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.11-1.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg22.04+2_arm64.deb pgdg 7.10 163.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg22.04+1_arm64.deb pgdg 7.10 163.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-unit postgresql-15-unit_7.11-1.pgdg24.04+1_amd64.deb pgdg 7.11 160.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.11-1.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg24.04+2_amd64.deb pgdg 7.10 160.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg24.04+1_amd64.deb pgdg 7.10 159.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-unit postgresql-15-unit_7.11-1.pgdg24.04+1_arm64.deb pgdg 7.11 159.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.11-1.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg24.04+2_arm64.deb pgdg 7.10 158.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg24.04+1_arm64.deb pgdg 7.10 158.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-unit postgresql-15-unit_7.11-1.pgdg26.04+1_amd64.deb pgdg 7.11 159.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.11-1.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg26.04+2_amd64.deb pgdg 7.10 158.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg26.04+1_amd64.deb pgdg 7.10 159.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-unit postgresql-15-unit_7.11-1.pgdg26.04+1_arm64.deb pgdg 7.11 157.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.11-1.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg26.04+2_arm64.deb pgdg 7.10 156.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-unit postgresql-15-unit_7.10-2.pgdg26.04+1_arm64.deb pgdg 7.10 157.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-unit/postgresql-15-unit_7.10-2.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pgunit` 扩展的 RPM / DEB 包：

```bash
pig build pkg pgunit         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `pgunit` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pgunit
```

```bash {tab="pig" value="pig"}
pig ext install -y pgunit -v 19  # PG 19
pig ext install -y pgunit -v 18  # PG 18
pig ext install -y pgunit -v 17  # PG 17
pig ext install -y pgunit -v 16  # PG 16
pig ext install -y pgunit -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y postgresql-unit_19       # PG 19
dnf install -y postgresql-unit_18       # PG 18
dnf install -y postgresql-unit_17       # PG 17
dnf install -y postgresql-unit_16       # PG 16
dnf install -y postgresql-unit_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-unit   # PG 19
apt install -y postgresql-18-unit   # PG 18
apt install -y postgresql-17-unit   # PG 17
apt install -y postgresql-16-unit   # PG 16
apt install -y postgresql-15-unit   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "unit" CASCADE;  -- 依赖: plpgsql
```

## 用法

来源：

- [Official source](https://github.com/df7cb/postgresql-unit/blob/7.11/README.md)
- [Official source](https://github.com/df7cb/postgresql-unit/blob/7.11/unit.control)
- [Official source](https://github.com/df7cb/postgresql-unit/blob/7.11/Makefile)
- [Official source](https://github.com/df7cb/postgresql-unit/releases/tag/7.11)

`unit` 7.11 提供具有量纲运算和转换能力的物理量类型。软件包发行版保留 SQL/control 版本 7，依赖 `plpgsql`。它包含编译代码并安装单位定义表，需要管理权限安装，无需共享预加载。

### 物理量与转换

```sql
CREATE EXTENSION unit;
SELECT '9.81 m/s^2'::unit;
SELECT '120 km/h'::unit @ 'm/s';
SELECT '1 km'::unit @@ 'm';
SELECT '5 kg'::unit * '9.81 m/s^2'::unit;
```

`@` 返回以目标单位表示的文本，`@@` 返回双精度数值。加减要求量纲兼容，乘除及整数幂会组合量纲。八个基本维度包含七个 SI 维度及字节。物理量以浮点数保存，并非任意精度十进制运算。

### 解析与输出

输入支持分数、时间记法、前缀及 Unicode 指数。7.11 新增数值字面量中的下划线支持，并将内置 GNU 单位定义更新到 3.26。对精确常量或温度偏移有要求时，应验证转换结果。

`unit.byte_output_iec` 选择二进制字节前缀，`unit.output_base_units`、`unit.time_output_custom`、`unit.output_superscript` 控制显示。扩展提供数学函数、聚合和 `unitrange`，使用时需保证量纲兼容。

### 维护

`unit_prefixes` 和 `unit_units` 表可以安装到选定模式，但安装后扩展不可重定位。升级时保留本地自定义单位。安装匹配的库和数据文件，并重连使用旧库的会话；选择可用升级路径前检查当前 SQL 版本。7.11 发行版本身仍使用 SQL 版本 7。
