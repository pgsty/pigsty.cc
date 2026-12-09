---
title: "numeral"
linkTitle: "numeral"
description: "数值类型扩展"
weight: 3730
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/df7cb/postgresql-numeral">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">df7cb/postgresql-numeral</div>
    <div class="ext-card__desc">https://github.com/df7cb/postgresql-numeral</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/postgresql-numeral-1.3.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">postgresql-numeral-1.3.tar.gz</div>
    <div class="ext-card__desc">postgresql-numeral-1.3.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`numeral`**](/ext/e/numeral) | `1.3` | <a class="ext-badge ext-badge--cate type" href="/ext/cate/type">TYPE</a> | <a class="ext-badge ext-badge--license gpl20" href="/ext/license#gpl20">GPL-2.0</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 3730  | [**`numeral`**](/ext/e/numeral) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`unit`](/ext/e/unit) [`pgmp`](/ext/e/pgmp) [`pg_rational`](/ext/e/pg_rational) [`uint`](/ext/e/uint) [`uint128`](/ext/e/uint128) [`seg`](/ext/e/seg) [`cube`](/ext/e/cube) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#type) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `1.3` | {{< pgvers "19,18,17,16,15" >}} | `numeral` | - |
| [**RPM**](/ext/rpm#type) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `1.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-numeral_$v` | - |
| [**DEB**](/ext/deb#type) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.3` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-numeral` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PIGSTY - 0 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 |
| el8.aarch64 | N/A PIGSTY - 0 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 |
| el9.x86_64 | AVAIL PGDG 1.3 4 | AVAIL PGDG 1.3 6 | AVAIL PGDG 1.3 6 | AVAIL PGDG 1.3 6 | AVAIL PGDG 1.3 6 |
| el9.aarch64 | AVAIL PGDG 1.3 4 | AVAIL PGDG 1.3 6 | AVAIL PGDG 1.3 6 | AVAIL PGDG 1.3 6 | AVAIL PGDG 1.3 6 |
| el10.x86_64 | AVAIL PGDG 1.3 4 | AVAIL PGDG 1.3 6 | AVAIL PGDG 1.3 6 | AVAIL PGDG 1.3 6 | AVAIL PGDG 1.3 6 |
| el10.aarch64 | AVAIL PGDG 1.3 4 | AVAIL PGDG 1.3 6 | AVAIL PGDG 1.3 6 | AVAIL PGDG 1.3 6 | AVAIL PGDG 1.3 6 |
| d12.x86_64 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 |
| d12.aarch64 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 |
| d13.x86_64 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 |
| d13.aarch64 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 |
| u22.x86_64 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 |
| u22.aarch64 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 |
| u24.x86_64 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 |
| u24.aarch64 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 |
| u26.x86_64 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 |
| u26.aarch64 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 | AVAIL PGDG 1.3 3 |
@ el9.x86_64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-9PGDG.rhel9.9.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgresql-numeral_19-1.3-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-9PGDG.rhel9.8.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgresql-numeral_19-1.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-9PGDG.rhel9.7.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/postgresql-numeral_19-1.3-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-7PGSTY.el9.x86_64.rpm pigsty 1.3 84.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/postgresql-numeral_19-1.3-7PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-9PGDG.rhel9.9.aarch64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgresql-numeral_19-1.3-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-9PGDG.rhel9.8.aarch64.rpm pgdg 1.3 32.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgresql-numeral_19-1.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-9PGDG.rhel9.7.aarch64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/postgresql-numeral_19-1.3-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-7PGSTY.el9.aarch64.rpm pigsty 1.3 85.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/postgresql-numeral_19-1.3-7PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-9PGDG.rhel10.3.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgresql-numeral_19-1.3-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-9PGDG.rhel10.2.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgresql-numeral_19-1.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-9PGDG.rhel10.1.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/postgresql-numeral_19-1.3-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-7PGSTY.el10.x86_64.rpm pigsty 1.3 85.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/postgresql-numeral_19-1.3-7PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-9PGDG.rhel10.3.aarch64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgresql-numeral_19-1.3-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-9PGDG.rhel10.2.aarch64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgresql-numeral_19-1.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-9PGDG.rhel10.1.aarch64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/postgresql-numeral_19-1.3-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 postgresql-numeral_19 postgresql-numeral_19-1.3-7PGSTY.el10.aarch64.rpm pigsty 1.3 85.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/postgresql-numeral_19-1.3-7PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-10.pgdg12+1_amd64.deb pgdg 1.3 74.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-10.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg12+2_amd64.deb pgdg 1.3 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg12+1_amd64.deb pgdg 1.3 74.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-10.pgdg12+1_arm64.deb pgdg 1.3 72.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-10.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg12+2_arm64.deb pgdg 1.3 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg12+1_arm64.deb pgdg 1.3 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-10.pgdg13+1_amd64.deb pgdg 1.3 75.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-10.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg13+2_amd64.deb pgdg 1.3 75.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg13+1_amd64.deb pgdg 1.3 74.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-10.pgdg13+1_arm64.deb pgdg 1.3 73.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-10.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg13+2_arm64.deb pgdg 1.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg13+1_arm64.deb pgdg 1.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-10.pgdg22.04+1_amd64.deb pgdg 1.3 74.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-10.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg22.04+2_amd64.deb pgdg 1.3 74.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg22.04+1_amd64.deb pgdg 1.3 74.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-10.pgdg22.04+1_arm64.deb pgdg 1.3 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-10.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg22.04+2_arm64.deb pgdg 1.3 74.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg22.04+1_arm64.deb pgdg 1.3 74.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-10.pgdg24.04+1_amd64.deb pgdg 1.3 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-10.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg24.04+2_amd64.deb pgdg 1.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg24.04+1_amd64.deb pgdg 1.3 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-10.pgdg24.04+1_arm64.deb pgdg 1.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-10.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg24.04+2_arm64.deb pgdg 1.3 73.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg24.04+1_arm64.deb pgdg 1.3 73.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-10.pgdg26.04+1_amd64.deb pgdg 1.3 73.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-10.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg26.04+2_amd64.deb pgdg 1.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg26.04+1_amd64.deb pgdg 1.3 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-10.pgdg26.04+1_arm64.deb pgdg 1.3 72.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-10.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg26.04+2_arm64.deb pgdg 1.3 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-numeral postgresql-19-numeral_1.3-9.pgdg26.04+1_arm64.deb pgdg 1.3 72.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-19-numeral_1.3-9.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel8.10.x86_64.rpm pgdg 1.3 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/postgresql-numeral_18-1.3-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-7PGSTY.el8.x86_64.rpm pigsty 1.3 83.9KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/postgresql-numeral_18-1.3-7PGSTY.el8.x86_64.rpm
@ el8.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-3PGDG.rhel8.x86_64.rpm pgdg 1.3 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/postgresql-numeral_18-1.3-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel8.10.aarch64.rpm pgdg 1.3 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/postgresql-numeral_18-1.3-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-7PGSTY.el8.aarch64.rpm pigsty 1.3 82.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/postgresql-numeral_18-1.3-7PGSTY.el8.aarch64.rpm
@ el8.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-3PGDG.rhel8.aarch64.rpm pgdg 1.3 29.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/postgresql-numeral_18-1.3-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel9.9.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql-numeral_18-1.3-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel9.8.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql-numeral_18-1.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel9.7.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql-numeral_18-1.3-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-7PGSTY.el9.x86_64.rpm pigsty 1.3 84.8KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/postgresql-numeral_18-1.3-7PGSTY.el9.x86_64.rpm
@ el9.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-5PGDG.rhel9.8.x86_64.rpm pgdg 1.3 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql-numeral_18-1.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-3PGDG.rhel9.x86_64.rpm pgdg 1.3 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/postgresql-numeral_18-1.3-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel9.9.aarch64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql-numeral_18-1.3-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel9.8.aarch64.rpm pgdg 1.3 32.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql-numeral_18-1.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel9.7.aarch64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql-numeral_18-1.3-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-7PGSTY.el9.aarch64.rpm pigsty 1.3 85.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/postgresql-numeral_18-1.3-7PGSTY.el9.aarch64.rpm
@ el9.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-5PGDG.rhel9.8.aarch64.rpm pgdg 1.3 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql-numeral_18-1.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-3PGDG.rhel9.aarch64.rpm pgdg 1.3 30.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/postgresql-numeral_18-1.3-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel10.3.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql-numeral_18-1.3-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel10.2.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql-numeral_18-1.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel10.1.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql-numeral_18-1.3-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-7PGSTY.el10.x86_64.rpm pigsty 1.3 85.6KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/postgresql-numeral_18-1.3-7PGSTY.el10.x86_64.rpm
@ el10.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-5PGDG.rhel10.2.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql-numeral_18-1.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-3PGDG.rhel10.x86_64.rpm pgdg 1.3 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/postgresql-numeral_18-1.3-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel10.3.aarch64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql-numeral_18-1.3-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel10.2.aarch64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql-numeral_18-1.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-9PGDG.rhel10.1.aarch64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql-numeral_18-1.3-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-7PGSTY.el10.aarch64.rpm pigsty 1.3 85.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/postgresql-numeral_18-1.3-7PGSTY.el10.aarch64.rpm
@ el10.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-5PGDG.rhel10.2.aarch64.rpm pgdg 1.3 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql-numeral_18-1.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 postgresql-numeral_18 postgresql-numeral_18-1.3-3PGDG.rhel10.aarch64.rpm pgdg 1.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/postgresql-numeral_18-1.3-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-10.pgdg12+1_amd64.deb pgdg 1.3 74.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-10.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg12+2_amd64.deb pgdg 1.3 74.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg12+1_amd64.deb pgdg 1.3 74.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-10.pgdg12+1_arm64.deb pgdg 1.3 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-10.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg12+2_arm64.deb pgdg 1.3 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg12+1_arm64.deb pgdg 1.3 72.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-10.pgdg13+1_amd64.deb pgdg 1.3 74.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-10.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg13+2_amd64.deb pgdg 1.3 75.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg13+1_amd64.deb pgdg 1.3 74.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-10.pgdg13+1_arm64.deb pgdg 1.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-10.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg13+2_arm64.deb pgdg 1.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg13+1_arm64.deb pgdg 1.3 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-10.pgdg22.04+1_amd64.deb pgdg 1.3 74.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-10.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg22.04+2_amd64.deb pgdg 1.3 74.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg22.04+1_amd64.deb pgdg 1.3 74.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-10.pgdg22.04+1_arm64.deb pgdg 1.3 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-10.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg22.04+2_arm64.deb pgdg 1.3 74.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg22.04+1_arm64.deb pgdg 1.3 74.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-10.pgdg24.04+1_amd64.deb pgdg 1.3 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-10.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg24.04+2_amd64.deb pgdg 1.3 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg24.04+1_amd64.deb pgdg 1.3 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-10.pgdg24.04+1_arm64.deb pgdg 1.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-10.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg24.04+2_arm64.deb pgdg 1.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg24.04+1_arm64.deb pgdg 1.3 73.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-10.pgdg26.04+1_amd64.deb pgdg 1.3 73.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-10.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg26.04+2_amd64.deb pgdg 1.3 73.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg26.04+1_amd64.deb pgdg 1.3 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-10.pgdg26.04+1_arm64.deb pgdg 1.3 72.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-10.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg26.04+2_arm64.deb pgdg 1.3 72.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-numeral postgresql-18-numeral_1.3-9.pgdg26.04+1_arm64.deb pgdg 1.3 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-18-numeral_1.3-9.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel8.10.x86_64.rpm pgdg 1.3 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/postgresql-numeral_17-1.3-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-7PGSTY.el8.x86_64.rpm pigsty 1.3 83.9KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/postgresql-numeral_17-1.3-7PGSTY.el8.x86_64.rpm
@ el8.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-1PGDG.rhel8.x86_64.rpm pgdg 1.3 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/postgresql-numeral_17-1.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel8.10.aarch64.rpm pgdg 1.3 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/postgresql-numeral_17-1.3-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-7PGSTY.el8.aarch64.rpm pigsty 1.3 82.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/postgresql-numeral_17-1.3-7PGSTY.el8.aarch64.rpm
@ el8.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-1PGDG.rhel8.aarch64.rpm pgdg 1.3 29.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/postgresql-numeral_17-1.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel9.9.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-numeral_17-1.3-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel9.8.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-numeral_17-1.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel9.7.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-numeral_17-1.3-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-7PGSTY.el9.x86_64.rpm pigsty 1.3 84.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/postgresql-numeral_17-1.3-7PGSTY.el9.x86_64.rpm
@ el9.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-5PGDG.rhel9.8.x86_64.rpm pgdg 1.3 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-numeral_17-1.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-1PGDG.rhel9.x86_64.rpm pgdg 1.3 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/postgresql-numeral_17-1.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel9.9.aarch64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-numeral_17-1.3-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel9.8.aarch64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-numeral_17-1.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel9.7.aarch64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-numeral_17-1.3-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-7PGSTY.el9.aarch64.rpm pigsty 1.3 85.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/postgresql-numeral_17-1.3-7PGSTY.el9.aarch64.rpm
@ el9.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-5PGDG.rhel9.8.aarch64.rpm pgdg 1.3 31.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-numeral_17-1.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-1PGDG.rhel9.aarch64.rpm pgdg 1.3 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/postgresql-numeral_17-1.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel10.3.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql-numeral_17-1.3-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel10.2.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql-numeral_17-1.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel10.1.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql-numeral_17-1.3-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-7PGSTY.el10.x86_64.rpm pigsty 1.3 85.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/postgresql-numeral_17-1.3-7PGSTY.el10.x86_64.rpm
@ el10.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-5PGDG.rhel10.2.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql-numeral_17-1.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-3PGDG.rhel10.x86_64.rpm pgdg 1.3 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/postgresql-numeral_17-1.3-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel10.3.aarch64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql-numeral_17-1.3-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel10.2.aarch64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql-numeral_17-1.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-9PGDG.rhel10.1.aarch64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql-numeral_17-1.3-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-7PGSTY.el10.aarch64.rpm pigsty 1.3 85.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/postgresql-numeral_17-1.3-7PGSTY.el10.aarch64.rpm
@ el10.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-5PGDG.rhel10.2.aarch64.rpm pgdg 1.3 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql-numeral_17-1.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 postgresql-numeral_17 postgresql-numeral_17-1.3-3PGDG.rhel10.aarch64.rpm pgdg 1.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/postgresql-numeral_17-1.3-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-10.pgdg12+1_amd64.deb pgdg 1.3 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-10.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg12+2_amd64.deb pgdg 1.3 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg12+1_amd64.deb pgdg 1.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-10.pgdg12+1_arm64.deb pgdg 1.3 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-10.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg12+2_arm64.deb pgdg 1.3 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg12+1_arm64.deb pgdg 1.3 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-10.pgdg13+1_amd64.deb pgdg 1.3 75.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-10.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg13+2_amd64.deb pgdg 1.3 75.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg13+1_amd64.deb pgdg 1.3 75.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-10.pgdg13+1_arm64.deb pgdg 1.3 73.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-10.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg13+2_arm64.deb pgdg 1.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg13+1_arm64.deb pgdg 1.3 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-10.pgdg22.04+1_amd64.deb pgdg 1.3 77.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-10.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg22.04+2_amd64.deb pgdg 1.3 77.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg22.04+1_amd64.deb pgdg 1.3 77.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-10.pgdg22.04+1_arm64.deb pgdg 1.3 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-10.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg22.04+2_arm64.deb pgdg 1.3 77.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg22.04+1_arm64.deb pgdg 1.3 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-10.pgdg24.04+1_amd64.deb pgdg 1.3 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-10.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg24.04+2_amd64.deb pgdg 1.3 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg24.04+1_amd64.deb pgdg 1.3 73.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-10.pgdg24.04+1_arm64.deb pgdg 1.3 73.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-10.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg24.04+2_arm64.deb pgdg 1.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg24.04+1_arm64.deb pgdg 1.3 73.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-10.pgdg26.04+1_amd64.deb pgdg 1.3 73.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-10.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg26.04+2_amd64.deb pgdg 1.3 73.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg26.04+1_amd64.deb pgdg 1.3 73.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-10.pgdg26.04+1_arm64.deb pgdg 1.3 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-10.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg26.04+2_arm64.deb pgdg 1.3 72.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-numeral postgresql-17-numeral_1.3-9.pgdg26.04+1_arm64.deb pgdg 1.3 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-17-numeral_1.3-9.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel8.10.x86_64.rpm pgdg 1.3 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/postgresql-numeral_16-1.3-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-7PGSTY.el8.x86_64.rpm pigsty 1.3 83.9KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/postgresql-numeral_16-1.3-7PGSTY.el8.x86_64.rpm
@ el8.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-1PGDG.rhel8.x86_64.rpm pgdg 1.3 30.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/postgresql-numeral_16-1.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel8.10.aarch64.rpm pgdg 1.3 30.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/postgresql-numeral_16-1.3-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-7PGSTY.el8.aarch64.rpm pigsty 1.3 82.6KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/postgresql-numeral_16-1.3-7PGSTY.el8.aarch64.rpm
@ el8.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-1PGDG.rhel8.aarch64.rpm pgdg 1.3 29.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/postgresql-numeral_16-1.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel9.9.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-numeral_16-1.3-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel9.8.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-numeral_16-1.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel9.7.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-numeral_16-1.3-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-7PGSTY.el9.x86_64.rpm pigsty 1.3 84.7KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/postgresql-numeral_16-1.3-7PGSTY.el9.x86_64.rpm
@ el9.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-5PGDG.rhel9.8.x86_64.rpm pgdg 1.3 30.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-numeral_16-1.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-1PGDG.rhel9.x86_64.rpm pgdg 1.3 30.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/postgresql-numeral_16-1.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel9.9.aarch64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-numeral_16-1.3-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel9.8.aarch64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-numeral_16-1.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel9.7.aarch64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-numeral_16-1.3-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-7PGSTY.el9.aarch64.rpm pigsty 1.3 85.6KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/postgresql-numeral_16-1.3-7PGSTY.el9.aarch64.rpm
@ el9.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-5PGDG.rhel9.8.aarch64.rpm pgdg 1.3 31.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-numeral_16-1.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-1PGDG.rhel9.aarch64.rpm pgdg 1.3 31.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/postgresql-numeral_16-1.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel10.3.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql-numeral_16-1.3-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel10.2.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql-numeral_16-1.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel10.1.x86_64.rpm pgdg 1.3 32.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql-numeral_16-1.3-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-7PGSTY.el10.x86_64.rpm pigsty 1.3 85.5KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/postgresql-numeral_16-1.3-7PGSTY.el10.x86_64.rpm
@ el10.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-5PGDG.rhel10.2.x86_64.rpm pgdg 1.3 31.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql-numeral_16-1.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-3PGDG.rhel10.x86_64.rpm pgdg 1.3 31.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/postgresql-numeral_16-1.3-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel10.3.aarch64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql-numeral_16-1.3-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel10.2.aarch64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql-numeral_16-1.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-9PGDG.rhel10.1.aarch64.rpm pgdg 1.3 33.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql-numeral_16-1.3-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-7PGSTY.el10.aarch64.rpm pigsty 1.3 85.5KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/postgresql-numeral_16-1.3-7PGSTY.el10.aarch64.rpm
@ el10.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-5PGDG.rhel10.2.aarch64.rpm pgdg 1.3 32.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql-numeral_16-1.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 postgresql-numeral_16 postgresql-numeral_16-1.3-3PGDG.rhel10.aarch64.rpm pgdg 1.3 32.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/postgresql-numeral_16-1.3-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-10.pgdg12+1_amd64.deb pgdg 1.3 74.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-10.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg12+2_amd64.deb pgdg 1.3 74.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg12+1_amd64.deb pgdg 1.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-10.pgdg12+1_arm64.deb pgdg 1.3 72.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-10.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg12+2_arm64.deb pgdg 1.3 72.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg12+1_arm64.deb pgdg 1.3 72.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-10.pgdg13+1_amd64.deb pgdg 1.3 75.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-10.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg13+2_amd64.deb pgdg 1.3 74.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg13+1_amd64.deb pgdg 1.3 74.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-10.pgdg13+1_arm64.deb pgdg 1.3 73.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-10.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg13+2_arm64.deb pgdg 1.3 73.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg13+1_arm64.deb pgdg 1.3 73.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-10.pgdg22.04+1_amd64.deb pgdg 1.3 77.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-10.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg22.04+2_amd64.deb pgdg 1.3 77.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg22.04+1_amd64.deb pgdg 1.3 77.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-10.pgdg22.04+1_arm64.deb pgdg 1.3 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-10.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg22.04+2_arm64.deb pgdg 1.3 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg22.04+1_arm64.deb pgdg 1.3 77.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-10.pgdg24.04+1_amd64.deb pgdg 1.3 73.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-10.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg24.04+2_amd64.deb pgdg 1.3 73.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg24.04+1_amd64.deb pgdg 1.3 73.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-10.pgdg24.04+1_arm64.deb pgdg 1.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-10.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg24.04+2_arm64.deb pgdg 1.3 73.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg24.04+1_arm64.deb pgdg 1.3 73.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-10.pgdg26.04+1_amd64.deb pgdg 1.3 73.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-10.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg26.04+2_amd64.deb pgdg 1.3 73.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg26.04+1_amd64.deb pgdg 1.3 73.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-10.pgdg26.04+1_arm64.deb pgdg 1.3 72.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-10.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg26.04+2_arm64.deb pgdg 1.3 72.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-numeral postgresql-16-numeral_1.3-9.pgdg26.04+1_arm64.deb pgdg 1.3 72.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-16-numeral_1.3-9.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel8.10.x86_64.rpm pgdg 1.3 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/postgresql-numeral_15-1.3-9PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-7PGSTY.el8.x86_64.rpm pigsty 1.3 85.9KiB https://repo.pigsty.cc/yum/pgsql/el8.x86_64/postgresql-numeral_15-1.3-7PGSTY.el8.x86_64.rpm
@ el8.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-1PGDG.rhel8.x86_64.rpm pgdg 1.3 32.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/postgresql-numeral_15-1.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel8.10.aarch64.rpm pgdg 1.3 32.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/postgresql-numeral_15-1.3-9PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-7PGSTY.el8.aarch64.rpm pigsty 1.3 84.3KiB https://repo.pigsty.cc/yum/pgsql/el8.aarch64/postgresql-numeral_15-1.3-7PGSTY.el8.aarch64.rpm
@ el8.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-1PGDG.rhel8.aarch64.rpm pgdg 1.3 30.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/postgresql-numeral_15-1.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel9.9.x86_64.rpm pgdg 1.3 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-numeral_15-1.3-9PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel9.8.x86_64.rpm pgdg 1.3 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-numeral_15-1.3-9PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel9.7.x86_64.rpm pgdg 1.3 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-numeral_15-1.3-9PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-7PGSTY.el9.x86_64.rpm pigsty 1.3 87.9KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/postgresql-numeral_15-1.3-7PGSTY.el9.x86_64.rpm
@ el9.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-5PGDG.rhel9.8.x86_64.rpm pgdg 1.3 34.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-numeral_15-1.3-5PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-1PGDG.rhel9.x86_64.rpm pgdg 1.3 33.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/postgresql-numeral_15-1.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel9.9.aarch64.rpm pgdg 1.3 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-numeral_15-1.3-9PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel9.8.aarch64.rpm pgdg 1.3 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-numeral_15-1.3-9PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel9.7.aarch64.rpm pgdg 1.3 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-numeral_15-1.3-9PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-7PGSTY.el9.aarch64.rpm pigsty 1.3 88.2KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/postgresql-numeral_15-1.3-7PGSTY.el9.aarch64.rpm
@ el9.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-5PGDG.rhel9.8.aarch64.rpm pgdg 1.3 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-numeral_15-1.3-5PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-1PGDG.rhel9.aarch64.rpm pgdg 1.3 33.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/postgresql-numeral_15-1.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel10.3.x86_64.rpm pgdg 1.3 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql-numeral_15-1.3-9PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel10.2.x86_64.rpm pgdg 1.3 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql-numeral_15-1.3-9PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel10.1.x86_64.rpm pgdg 1.3 36.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql-numeral_15-1.3-9PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-7PGSTY.el10.x86_64.rpm pigsty 1.3 88.8KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/postgresql-numeral_15-1.3-7PGSTY.el10.x86_64.rpm
@ el10.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-5PGDG.rhel10.2.x86_64.rpm pgdg 1.3 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql-numeral_15-1.3-5PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-3PGDG.rhel10.x86_64.rpm pgdg 1.3 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/postgresql-numeral_15-1.3-3PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel10.3.aarch64.rpm pgdg 1.3 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql-numeral_15-1.3-9PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel10.2.aarch64.rpm pgdg 1.3 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql-numeral_15-1.3-9PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-9PGDG.rhel10.1.aarch64.rpm pgdg 1.3 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql-numeral_15-1.3-9PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-7PGSTY.el10.aarch64.rpm pigsty 1.3 87.6KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/postgresql-numeral_15-1.3-7PGSTY.el10.aarch64.rpm
@ el10.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-5PGDG.rhel10.2.aarch64.rpm pgdg 1.3 34.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql-numeral_15-1.3-5PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 postgresql-numeral_15 postgresql-numeral_15-1.3-3PGDG.rhel10.aarch64.rpm pgdg 1.3 34.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/postgresql-numeral_15-1.3-3PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-10.pgdg12+1_amd64.deb pgdg 1.3 76.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-10.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg12+2_amd64.deb pgdg 1.3 76.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg12+1_amd64.deb pgdg 1.3 76.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-10.pgdg12+1_arm64.deb pgdg 1.3 74.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-10.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg12+2_arm64.deb pgdg 1.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg12+1_arm64.deb pgdg 1.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-10.pgdg13+1_amd64.deb pgdg 1.3 77.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-10.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg13+2_amd64.deb pgdg 1.3 77.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg13+1_amd64.deb pgdg 1.3 77.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-10.pgdg13+1_arm64.deb pgdg 1.3 75.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-10.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg13+2_arm64.deb pgdg 1.3 75.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg13+1_arm64.deb pgdg 1.3 75.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-10.pgdg22.04+1_amd64.deb pgdg 1.3 79.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-10.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg22.04+2_amd64.deb pgdg 1.3 79.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg22.04+1_amd64.deb pgdg 1.3 79.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-10.pgdg22.04+1_arm64.deb pgdg 1.3 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-10.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg22.04+2_arm64.deb pgdg 1.3 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg22.04+1_arm64.deb pgdg 1.3 78.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-10.pgdg24.04+1_amd64.deb pgdg 1.3 75.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-10.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg24.04+2_amd64.deb pgdg 1.3 75.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg24.04+1_amd64.deb pgdg 1.3 75.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-10.pgdg24.04+1_arm64.deb pgdg 1.3 74.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-10.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg24.04+2_arm64.deb pgdg 1.3 74.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg24.04+1_arm64.deb pgdg 1.3 74.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-10.pgdg26.04+1_amd64.deb pgdg 1.3 74.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-10.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg26.04+2_amd64.deb pgdg 1.3 74.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg26.04+1_amd64.deb pgdg 1.3 75.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-10.pgdg26.04+1_arm64.deb pgdg 1.3 74.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-10.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg26.04+2_arm64.deb pgdg 1.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-numeral postgresql-15-numeral_1.3-9.pgdg26.04+1_arm64.deb pgdg 1.3 74.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/postgresql-numeral/postgresql-15-numeral_1.3-9.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `numeral` 扩展的 RPM 包：

```bash
pig build pkg numeral         # 构建 RPM 包
```


## 安装

您可以直接安装 `numeral` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install numeral
```

```bash {tab="pig" value="pig"}
pig ext install -y numeral -v 19  # PG 19
pig ext install -y numeral -v 18  # PG 18
pig ext install -y numeral -v 17  # PG 17
pig ext install -y numeral -v 16  # PG 16
pig ext install -y numeral -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y postgresql-numeral_19       # PG 19
dnf install -y postgresql-numeral_18       # PG 18
dnf install -y postgresql-numeral_17       # PG 17
dnf install -y postgresql-numeral_16       # PG 16
dnf install -y postgresql-numeral_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-numeral   # PG 19
apt install -y postgresql-18-numeral   # PG 18
apt install -y postgresql-17-numeral   # PG 17
apt install -y postgresql-16-numeral   # PG 16
apt install -y postgresql-15-numeral   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "numeral";
```




## 用法

> [numeral: 文本数词数据类型（英语、德语、罗马数字）](https://github.com/df7cb/postgresql-numeral)

`numeral` 扩展提供了三种自定义数值数据类型，使用文本数词而非数字。

```sql
CREATE EXTENSION numeral;
```

### 数据类型

- **`numeral`**：英语数词，使用短级差制（10^9 = billion）
- **`zahl`**：德语数词，使用长级差制（10^9 = Milliarde）
- **`roman`**：罗马数字

三种类型在内部与 `bigint` 二进制兼容，并可隐式转换为 `bigint`。

### 示例

```sql
-- 英语数词
SELECT 'thirty'::numeral + 'twelve'::numeral;
-- forty-two

-- 德语数词
SELECT 'siebzehn'::zahl * 'dreiundzwanzig'::zahl;
-- dreihunderteinundneunzig

-- 罗马数字
SELECT 'MCMLV'::roman + 'II'::roman * 'XXX'::roman;
-- MMXV
```

### 运算符

标准算术运算符（`+`、`-`、`*`、`/`）通过隐式 `bigint` 转换实现。所有现有的 bigint 运算符和函数均可使用。
