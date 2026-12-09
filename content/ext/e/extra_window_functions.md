---
title: "extra_window_functions"
linkTitle: "extra_window_functions"
description: "额外的窗口函数"
weight: 4730
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/xocolatl/extra_window_functions">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">xocolatl/extra_window_functions</div>
    <div class="ext-card__desc">https://github.com/xocolatl/extra_window_functions</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`extra_window_functions`**](/ext/e/extra_window_functions) | `2.0` | <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4730  | [**`extra_window_functions`**](/ext/e/extra_window_functions) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`tablefunc`](/ext/e/tablefunc) [`first_last_agg`](/ext/e/first_last_agg) [`pg_duckdb`](/ext/e/pg_duckdb) [`argm`](/ext/e/argm) [`pg_lake`](/ext/e/pg_lake) [`duckdb_fdw`](/ext/e/duckdb_fdw) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `extra_window_functions` | - |
| [**RPM**](/ext/rpm#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `extra_window_functions_$v` | - |
| [**DEB**](/ext/deb#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-extra-window-functions` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| el9.x86_64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 |
| el9.aarch64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 |
| el10.x86_64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 |
| el10.aarch64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 | AVAIL PGDG 2.0 7 |
| d12.x86_64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| d12.aarch64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| d13.x86_64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| d13.aarch64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| u22.x86_64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| u22.aarch64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| u24.x86_64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| u24.aarch64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| u26.x86_64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
| u26.aarch64 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 | AVAIL PGDG 2.0 3 |
@ el9.x86_64 19 extra_window_functions_19 extra_window_functions_19-2.0-3PGDG.rhel9.9.x86_64.rpm pgdg 2.0 38.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/extra_window_functions_19-2.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 extra_window_functions_19 extra_window_functions_19-2.0-3PGDG.rhel9.8.x86_64.rpm pgdg 2.0 38.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/extra_window_functions_19-2.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 extra_window_functions_19 extra_window_functions_19-2.0-3PGDG.rhel9.7.x86_64.rpm pgdg 2.0 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/extra_window_functions_19-2.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 extra_window_functions_19 extra_window_functions_19-2.0-3PGDG.rhel9.9.aarch64.rpm pgdg 2.0 37.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/extra_window_functions_19-2.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 extra_window_functions_19 extra_window_functions_19-2.0-3PGDG.rhel9.8.aarch64.rpm pgdg 2.0 37.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/extra_window_functions_19-2.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 extra_window_functions_19 extra_window_functions_19-2.0-3PGDG.rhel9.7.aarch64.rpm pgdg 2.0 37.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/extra_window_functions_19-2.0-3PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 extra_window_functions_19 extra_window_functions_19-2.0-3PGDG.rhel10.3.x86_64.rpm pgdg 2.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/extra_window_functions_19-2.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 extra_window_functions_19 extra_window_functions_19-2.0-3PGDG.rhel10.2.x86_64.rpm pgdg 2.0 38.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/extra_window_functions_19-2.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 extra_window_functions_19 extra_window_functions_19-2.0-3PGDG.rhel10.1.x86_64.rpm pgdg 2.0 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/extra_window_functions_19-2.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 extra_window_functions_19 extra_window_functions_19-2.0-3PGDG.rhel10.3.aarch64.rpm pgdg 2.0 37.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/extra_window_functions_19-2.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 extra_window_functions_19 extra_window_functions_19-2.0-3PGDG.rhel10.2.aarch64.rpm pgdg 2.0 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/extra_window_functions_19-2.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 extra_window_functions_19 extra_window_functions_19-2.0-3PGDG.rhel10.1.aarch64.rpm pgdg 2.0 38.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/extra_window_functions_19-2.0-3PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-2.pgdg12+1_amd64.deb pgdg 2.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg12+2_amd64.deb pgdg 2.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg12+1_amd64.deb pgdg 2.0 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-2.pgdg12+1_arm64.deb pgdg 2.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg12+2_arm64.deb pgdg 2.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg12+1_arm64.deb pgdg 2.0 27.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-2.pgdg13+1_amd64.deb pgdg 2.0 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg13+2_amd64.deb pgdg 2.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg13+1_amd64.deb pgdg 2.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-2.pgdg13+1_arm64.deb pgdg 2.0 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg13+2_arm64.deb pgdg 2.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg13+1_arm64.deb pgdg 2.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-2.pgdg22.04+1_amd64.deb pgdg 2.0 28.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg22.04+2_amd64.deb pgdg 2.0 28.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg22.04+1_amd64.deb pgdg 2.0 28.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-2.pgdg22.04+1_arm64.deb pgdg 2.0 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg22.04+2_arm64.deb pgdg 2.0 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg22.04+1_arm64.deb pgdg 2.0 27.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-2.pgdg24.04+1_amd64.deb pgdg 2.0 28.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg24.04+2_amd64.deb pgdg 2.0 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg24.04+1_amd64.deb pgdg 2.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-2.pgdg24.04+1_arm64.deb pgdg 2.0 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg24.04+2_arm64.deb pgdg 2.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg24.04+1_arm64.deb pgdg 2.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-2.pgdg26.04+1_amd64.deb pgdg 2.0 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg26.04+2_amd64.deb pgdg 2.0 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg26.04+1_amd64.deb pgdg 2.0 27.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-2.pgdg26.04+1_arm64.deb pgdg 2.0 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg26.04+2_arm64.deb pgdg 2.0 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-extra-window-functions postgresql-19-extra-window-functions_2.0-1.pgdg26.04+1_arm64.deb pgdg 2.0 27.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-19-extra-window-functions_2.0-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel8.10.x86_64.rpm pgdg 2.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/extra_window_functions_18-2.0-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 extra_window_functions_18 extra_window_functions_18-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/extra_window_functions_18-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 extra_window_functions_18 extra_window_functions_18-1.0-6PGDG.rhel8.x86_64.rpm pgdg 1.0 24.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/extra_window_functions_18-1.0-6PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel8.10.aarch64.rpm pgdg 2.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/extra_window_functions_18-2.0-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 extra_window_functions_18 extra_window_functions_18-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/extra_window_functions_18-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 extra_window_functions_18 extra_window_functions_18-1.0-6PGDG.rhel8.aarch64.rpm pgdg 1.0 24.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/extra_window_functions_18-1.0-6PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel9.9.x86_64.rpm pgdg 2.0 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/extra_window_functions_18-2.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel9.8.x86_64.rpm pgdg 2.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/extra_window_functions_18-2.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel9.7.x86_64.rpm pgdg 2.0 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/extra_window_functions_18-2.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 extra_window_functions_18 extra_window_functions_18-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/extra_window_functions_18-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 extra_window_functions_18 extra_window_functions_18-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/extra_window_functions_18-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 extra_window_functions_18 extra_window_functions_18-1.0-8PGDG.rhel9.8.x86_64.rpm pgdg 1.0 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/extra_window_functions_18-1.0-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 extra_window_functions_18 extra_window_functions_18-1.0-6PGDG.rhel9.x86_64.rpm pgdg 1.0 24.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/extra_window_functions_18-1.0-6PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel9.9.aarch64.rpm pgdg 2.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/extra_window_functions_18-2.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel9.8.aarch64.rpm pgdg 2.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/extra_window_functions_18-2.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel9.7.aarch64.rpm pgdg 2.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/extra_window_functions_18-2.0-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 extra_window_functions_18 extra_window_functions_18-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/extra_window_functions_18-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 extra_window_functions_18 extra_window_functions_18-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/extra_window_functions_18-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 extra_window_functions_18 extra_window_functions_18-1.0-8PGDG.rhel9.8.aarch64.rpm pgdg 1.0 24.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/extra_window_functions_18-1.0-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 extra_window_functions_18 extra_window_functions_18-1.0-6PGDG.rhel9.aarch64.rpm pgdg 1.0 24.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/extra_window_functions_18-1.0-6PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel10.3.x86_64.rpm pgdg 2.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/extra_window_functions_18-2.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel10.2.x86_64.rpm pgdg 2.0 36.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/extra_window_functions_18-2.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel10.1.x86_64.rpm pgdg 2.0 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/extra_window_functions_18-2.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 extra_window_functions_18 extra_window_functions_18-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/extra_window_functions_18-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 extra_window_functions_18 extra_window_functions_18-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/extra_window_functions_18-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 extra_window_functions_18 extra_window_functions_18-1.0-8PGDG.rhel10.2.x86_64.rpm pgdg 1.0 24.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/extra_window_functions_18-1.0-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 extra_window_functions_18 extra_window_functions_18-1.0-6PGDG.rhel10.x86_64.rpm pgdg 1.0 25.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/extra_window_functions_18-1.0-6PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel10.3.aarch64.rpm pgdg 2.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/extra_window_functions_18-2.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel10.2.aarch64.rpm pgdg 2.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/extra_window_functions_18-2.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 extra_window_functions_18 extra_window_functions_18-2.0-3PGDG.rhel10.1.aarch64.rpm pgdg 2.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/extra_window_functions_18-2.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 extra_window_functions_18 extra_window_functions_18-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/extra_window_functions_18-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 extra_window_functions_18 extra_window_functions_18-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/extra_window_functions_18-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 extra_window_functions_18 extra_window_functions_18-1.0-8PGDG.rhel10.2.aarch64.rpm pgdg 1.0 24.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/extra_window_functions_18-1.0-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 extra_window_functions_18 extra_window_functions_18-1.0-6PGDG.rhel10.aarch64.rpm pgdg 1.0 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/extra_window_functions_18-1.0-6PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-2.pgdg12+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg12+2_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg12+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-2.pgdg12+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg12+2_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg12+1_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-2.pgdg13+1_amd64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg13+2_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg13+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-2.pgdg13+1_arm64.deb pgdg 2.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg13+2_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg13+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-2.pgdg22.04+1_amd64.deb pgdg 2.0 25.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg22.04+2_amd64.deb pgdg 2.0 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg22.04+1_amd64.deb pgdg 2.0 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-2.pgdg22.04+1_arm64.deb pgdg 2.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg22.04+2_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg22.04+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-2.pgdg24.04+1_amd64.deb pgdg 2.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg24.04+2_amd64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg24.04+1_amd64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-2.pgdg24.04+1_arm64.deb pgdg 2.0 25.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg24.04+2_arm64.deb pgdg 2.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg24.04+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-2.pgdg26.04+1_amd64.deb pgdg 2.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg26.04+2_amd64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg26.04+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-2.pgdg26.04+1_arm64.deb pgdg 2.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg26.04+2_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-extra-window-functions postgresql-18-extra-window-functions_2.0-1.pgdg26.04+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-18-extra-window-functions_2.0-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel8.10.x86_64.rpm pgdg 2.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/extra_window_functions_17-2.0-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 extra_window_functions_17 extra_window_functions_17-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/extra_window_functions_17-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 extra_window_functions_17 extra_window_functions_17-1.0-5PGDG.rhel8.x86_64.rpm pgdg 1.0 24.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/extra_window_functions_17-1.0-5PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel8.10.aarch64.rpm pgdg 2.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/extra_window_functions_17-2.0-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 extra_window_functions_17 extra_window_functions_17-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/extra_window_functions_17-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 extra_window_functions_17 extra_window_functions_17-1.0-5PGDG.rhel8.aarch64.rpm pgdg 1.0 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/extra_window_functions_17-1.0-5PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel9.9.x86_64.rpm pgdg 2.0 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/extra_window_functions_17-2.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel9.8.x86_64.rpm pgdg 2.0 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/extra_window_functions_17-2.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel9.7.x86_64.rpm pgdg 2.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/extra_window_functions_17-2.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 extra_window_functions_17 extra_window_functions_17-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/extra_window_functions_17-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 extra_window_functions_17 extra_window_functions_17-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/extra_window_functions_17-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 extra_window_functions_17 extra_window_functions_17-1.0-8PGDG.rhel9.8.x86_64.rpm pgdg 1.0 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/extra_window_functions_17-1.0-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 extra_window_functions_17 extra_window_functions_17-1.0-5PGDG.rhel9.x86_64.rpm pgdg 1.0 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/extra_window_functions_17-1.0-5PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel9.9.aarch64.rpm pgdg 2.0 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/extra_window_functions_17-2.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel9.8.aarch64.rpm pgdg 2.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/extra_window_functions_17-2.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel9.7.aarch64.rpm pgdg 2.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/extra_window_functions_17-2.0-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 extra_window_functions_17 extra_window_functions_17-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/extra_window_functions_17-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 extra_window_functions_17 extra_window_functions_17-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/extra_window_functions_17-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 extra_window_functions_17 extra_window_functions_17-1.0-8PGDG.rhel9.8.aarch64.rpm pgdg 1.0 24.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/extra_window_functions_17-1.0-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 extra_window_functions_17 extra_window_functions_17-1.0-5PGDG.rhel9.aarch64.rpm pgdg 1.0 24.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/extra_window_functions_17-1.0-5PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel10.3.x86_64.rpm pgdg 2.0 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/extra_window_functions_17-2.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel10.2.x86_64.rpm pgdg 2.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/extra_window_functions_17-2.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel10.1.x86_64.rpm pgdg 2.0 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/extra_window_functions_17-2.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 extra_window_functions_17 extra_window_functions_17-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/extra_window_functions_17-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 extra_window_functions_17 extra_window_functions_17-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/extra_window_functions_17-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 extra_window_functions_17 extra_window_functions_17-1.0-8PGDG.rhel10.2.x86_64.rpm pgdg 1.0 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/extra_window_functions_17-1.0-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 extra_window_functions_17 extra_window_functions_17-1.0-6PGDG.rhel10.x86_64.rpm pgdg 1.0 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/extra_window_functions_17-1.0-6PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel10.3.aarch64.rpm pgdg 2.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/extra_window_functions_17-2.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel10.2.aarch64.rpm pgdg 2.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/extra_window_functions_17-2.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 extra_window_functions_17 extra_window_functions_17-2.0-3PGDG.rhel10.1.aarch64.rpm pgdg 2.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/extra_window_functions_17-2.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 extra_window_functions_17 extra_window_functions_17-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/extra_window_functions_17-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 extra_window_functions_17 extra_window_functions_17-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/extra_window_functions_17-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 extra_window_functions_17 extra_window_functions_17-1.0-8PGDG.rhel10.2.aarch64.rpm pgdg 1.0 24.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/extra_window_functions_17-1.0-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 extra_window_functions_17 extra_window_functions_17-1.0-6PGDG.rhel10.aarch64.rpm pgdg 1.0 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/extra_window_functions_17-1.0-6PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-2.pgdg12+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg12+2_amd64.deb pgdg 2.0 25.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg12+1_amd64.deb pgdg 2.0 25.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-2.pgdg12+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg12+2_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg12+1_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-2.pgdg13+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg13+2_amd64.deb pgdg 2.0 25.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg13+1_amd64.deb pgdg 2.0 25.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-2.pgdg13+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg13+2_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg13+1_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-2.pgdg22.04+1_amd64.deb pgdg 2.0 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg22.04+2_amd64.deb pgdg 2.0 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg22.04+1_amd64.deb pgdg 2.0 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-2.pgdg22.04+1_arm64.deb pgdg 2.0 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg22.04+2_arm64.deb pgdg 2.0 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg22.04+1_arm64.deb pgdg 2.0 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-2.pgdg24.04+1_amd64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg24.04+2_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg24.04+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-2.pgdg24.04+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg24.04+2_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg24.04+1_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-2.pgdg26.04+1_amd64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg26.04+2_amd64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg26.04+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-2.pgdg26.04+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg26.04+2_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-extra-window-functions postgresql-17-extra-window-functions_2.0-1.pgdg26.04+1_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-17-extra-window-functions_2.0-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel8.10.x86_64.rpm pgdg 2.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/extra_window_functions_16-2.0-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 extra_window_functions_16 extra_window_functions_16-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 35.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/extra_window_functions_16-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 extra_window_functions_16 extra_window_functions_16-1.0-3.rhel8.1.x86_64.rpm pgdg 1.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/extra_window_functions_16-1.0-3.rhel8.1.x86_64.rpm
@ el8.aarch64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel8.10.aarch64.rpm pgdg 2.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/extra_window_functions_16-2.0-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 extra_window_functions_16 extra_window_functions_16-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/extra_window_functions_16-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 extra_window_functions_16 extra_window_functions_16-1.0-3.rhel8.1.aarch64.rpm pgdg 1.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/extra_window_functions_16-1.0-3.rhel8.1.aarch64.rpm
@ el9.x86_64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel9.9.x86_64.rpm pgdg 2.0 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/extra_window_functions_16-2.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel9.8.x86_64.rpm pgdg 2.0 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/extra_window_functions_16-2.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel9.7.x86_64.rpm pgdg 2.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/extra_window_functions_16-2.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 extra_window_functions_16 extra_window_functions_16-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/extra_window_functions_16-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 extra_window_functions_16 extra_window_functions_16-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/extra_window_functions_16-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 extra_window_functions_16 extra_window_functions_16-1.0-8PGDG.rhel9.8.x86_64.rpm pgdg 1.0 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/extra_window_functions_16-1.0-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 extra_window_functions_16 extra_window_functions_16-1.0-3.rhel9.1.x86_64.rpm pgdg 1.0 24.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/extra_window_functions_16-1.0-3.rhel9.1.x86_64.rpm
@ el9.aarch64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel9.9.aarch64.rpm pgdg 2.0 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/extra_window_functions_16-2.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel9.8.aarch64.rpm pgdg 2.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/extra_window_functions_16-2.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel9.7.aarch64.rpm pgdg 2.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/extra_window_functions_16-2.0-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 extra_window_functions_16 extra_window_functions_16-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/extra_window_functions_16-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 extra_window_functions_16 extra_window_functions_16-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/extra_window_functions_16-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 extra_window_functions_16 extra_window_functions_16-1.0-8PGDG.rhel9.8.aarch64.rpm pgdg 1.0 24.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/extra_window_functions_16-1.0-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 extra_window_functions_16 extra_window_functions_16-1.0-3.rhel9.1.aarch64.rpm pgdg 1.0 24.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/extra_window_functions_16-1.0-3.rhel9.1.aarch64.rpm
@ el10.x86_64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel10.3.x86_64.rpm pgdg 2.0 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/extra_window_functions_16-2.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel10.2.x86_64.rpm pgdg 2.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/extra_window_functions_16-2.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel10.1.x86_64.rpm pgdg 2.0 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/extra_window_functions_16-2.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 extra_window_functions_16 extra_window_functions_16-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/extra_window_functions_16-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 extra_window_functions_16 extra_window_functions_16-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/extra_window_functions_16-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 extra_window_functions_16 extra_window_functions_16-1.0-8PGDG.rhel10.2.x86_64.rpm pgdg 1.0 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/extra_window_functions_16-1.0-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 extra_window_functions_16 extra_window_functions_16-1.0-6PGDG.rhel10.x86_64.rpm pgdg 1.0 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/extra_window_functions_16-1.0-6PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel10.3.aarch64.rpm pgdg 2.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/extra_window_functions_16-2.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel10.2.aarch64.rpm pgdg 2.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/extra_window_functions_16-2.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 extra_window_functions_16 extra_window_functions_16-2.0-3PGDG.rhel10.1.aarch64.rpm pgdg 2.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/extra_window_functions_16-2.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 extra_window_functions_16 extra_window_functions_16-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/extra_window_functions_16-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 extra_window_functions_16 extra_window_functions_16-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/extra_window_functions_16-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 extra_window_functions_16 extra_window_functions_16-1.0-8PGDG.rhel10.2.aarch64.rpm pgdg 1.0 24.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/extra_window_functions_16-1.0-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 extra_window_functions_16 extra_window_functions_16-1.0-6PGDG.rhel10.aarch64.rpm pgdg 1.0 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/extra_window_functions_16-1.0-6PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-2.pgdg12+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg12+2_amd64.deb pgdg 2.0 25.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg12+1_amd64.deb pgdg 2.0 25.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-2.pgdg12+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg12+2_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg12+1_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-2.pgdg13+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg13+2_amd64.deb pgdg 2.0 25.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg13+1_amd64.deb pgdg 2.0 25.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-2.pgdg13+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg13+2_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg13+1_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-2.pgdg22.04+1_amd64.deb pgdg 2.0 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg22.04+2_amd64.deb pgdg 2.0 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg22.04+1_amd64.deb pgdg 2.0 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-2.pgdg22.04+1_arm64.deb pgdg 2.0 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg22.04+2_arm64.deb pgdg 2.0 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg22.04+1_arm64.deb pgdg 2.0 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-2.pgdg24.04+1_amd64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg24.04+2_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg24.04+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-2.pgdg24.04+1_arm64.deb pgdg 2.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg24.04+2_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg24.04+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-2.pgdg26.04+1_amd64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg26.04+2_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg26.04+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-2.pgdg26.04+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg26.04+2_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-extra-window-functions postgresql-16-extra-window-functions_2.0-1.pgdg26.04+1_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-16-extra-window-functions_2.0-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel8.10.x86_64.rpm pgdg 2.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/extra_window_functions_15-2.0-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 extra_window_functions_15 extra_window_functions_15-2.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/extra_window_functions_15-2.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 extra_window_functions_15 extra_window_functions_15-1.0-2.rhel8.x86_64.rpm pgdg 1.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/extra_window_functions_15-1.0-2.rhel8.x86_64.rpm
@ el8.aarch64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel8.10.aarch64.rpm pgdg 2.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/extra_window_functions_15-2.0-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 extra_window_functions_15 extra_window_functions_15-2.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.0 34.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/extra_window_functions_15-2.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 extra_window_functions_15 extra_window_functions_15-1.0-2.rhel8.aarch64.rpm pgdg 1.0 24.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/extra_window_functions_15-1.0-2.rhel8.aarch64.rpm
@ el9.x86_64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel9.9.x86_64.rpm pgdg 2.0 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/extra_window_functions_15-2.0-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel9.8.x86_64.rpm pgdg 2.0 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/extra_window_functions_15-2.0-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel9.7.x86_64.rpm pgdg 2.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/extra_window_functions_15-2.0-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 extra_window_functions_15 extra_window_functions_15-2.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.0 35.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/extra_window_functions_15-2.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 extra_window_functions_15 extra_window_functions_15-2.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/extra_window_functions_15-2.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 extra_window_functions_15 extra_window_functions_15-1.0-8PGDG.rhel9.8.x86_64.rpm pgdg 1.0 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/extra_window_functions_15-1.0-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 extra_window_functions_15 extra_window_functions_15-1.0-2.rhel9.x86_64.rpm pgdg 1.0 24.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/extra_window_functions_15-1.0-2.rhel9.x86_64.rpm
@ el9.aarch64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel9.9.aarch64.rpm pgdg 2.0 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/extra_window_functions_15-2.0-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel9.8.aarch64.rpm pgdg 2.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/extra_window_functions_15-2.0-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel9.7.aarch64.rpm pgdg 2.0 35.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/extra_window_functions_15-2.0-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 extra_window_functions_15 extra_window_functions_15-2.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/extra_window_functions_15-2.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 extra_window_functions_15 extra_window_functions_15-2.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.0 35.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/extra_window_functions_15-2.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 extra_window_functions_15 extra_window_functions_15-1.0-8PGDG.rhel9.8.aarch64.rpm pgdg 1.0 24.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/extra_window_functions_15-1.0-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 extra_window_functions_15 extra_window_functions_15-1.0-2.rhel9.aarch64.rpm pgdg 1.0 24.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/extra_window_functions_15-1.0-2.rhel9.aarch64.rpm
@ el10.x86_64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel10.3.x86_64.rpm pgdg 2.0 35.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/extra_window_functions_15-2.0-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel10.2.x86_64.rpm pgdg 2.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/extra_window_functions_15-2.0-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel10.1.x86_64.rpm pgdg 2.0 35.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/extra_window_functions_15-2.0-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 extra_window_functions_15 extra_window_functions_15-2.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/extra_window_functions_15-2.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 extra_window_functions_15 extra_window_functions_15-2.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.0 35.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/extra_window_functions_15-2.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 extra_window_functions_15 extra_window_functions_15-1.0-8PGDG.rhel10.2.x86_64.rpm pgdg 1.0 24.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/extra_window_functions_15-1.0-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 extra_window_functions_15 extra_window_functions_15-1.0-6PGDG.rhel10.x86_64.rpm pgdg 1.0 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/extra_window_functions_15-1.0-6PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel10.3.aarch64.rpm pgdg 2.0 35.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/extra_window_functions_15-2.0-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel10.2.aarch64.rpm pgdg 2.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/extra_window_functions_15-2.0-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 extra_window_functions_15 extra_window_functions_15-2.0-3PGDG.rhel10.1.aarch64.rpm pgdg 2.0 35.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/extra_window_functions_15-2.0-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 extra_window_functions_15 extra_window_functions_15-2.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/extra_window_functions_15-2.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 extra_window_functions_15 extra_window_functions_15-2.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.0 35.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/extra_window_functions_15-2.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 extra_window_functions_15 extra_window_functions_15-1.0-8PGDG.rhel10.2.aarch64.rpm pgdg 1.0 24.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/extra_window_functions_15-1.0-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 extra_window_functions_15 extra_window_functions_15-1.0-6PGDG.rhel10.aarch64.rpm pgdg 1.0 25.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/extra_window_functions_15-1.0-6PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-2.pgdg12+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg12+2_amd64.deb pgdg 2.0 25.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg12+1_amd64.deb pgdg 2.0 25.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-2.pgdg12+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg12+2_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg12+1_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-2.pgdg13+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg13+2_amd64.deb pgdg 2.0 25.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg13+1_amd64.deb pgdg 2.0 25.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-2.pgdg13+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg13+2_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg13+1_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-2.pgdg22.04+1_amd64.deb pgdg 2.0 26.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg22.04+2_amd64.deb pgdg 2.0 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg22.04+1_amd64.deb pgdg 2.0 26.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-2.pgdg22.04+1_arm64.deb pgdg 2.0 26.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg22.04+2_arm64.deb pgdg 2.0 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg22.04+1_arm64.deb pgdg 2.0 26.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-2.pgdg24.04+1_amd64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg24.04+2_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg24.04+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-2.pgdg24.04+1_arm64.deb pgdg 2.0 25.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg24.04+2_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg24.04+1_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-2.pgdg26.04+1_amd64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg26.04+2_amd64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg26.04+1_amd64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-2.pgdg26.04+1_arm64.deb pgdg 2.0 25.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg26.04+2_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-extra-window-functions postgresql-15-extra-window-functions_2.0-1.pgdg26.04+1_arm64.deb pgdg 2.0 25.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/e/extra-window-functions/postgresql-15-extra-window-functions_2.0-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}


## 安装

您可以直接安装 `extra_window_functions` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install extra_window_functions
```

```bash {tab="pig" value="pig"}
pig ext install -y extra_window_functions -v 19  # PG 19
pig ext install -y extra_window_functions -v 18  # PG 18
pig ext install -y extra_window_functions -v 17  # PG 17
pig ext install -y extra_window_functions -v 16  # PG 16
pig ext install -y extra_window_functions -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y extra_window_functions_19       # PG 19
dnf install -y extra_window_functions_18       # PG 18
dnf install -y extra_window_functions_17       # PG 17
dnf install -y extra_window_functions_16       # PG 16
dnf install -y extra_window_functions_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-extra-window-functions   # PG 19
apt install -y postgresql-18-extra-window-functions   # PG 18
apt install -y postgresql-17-extra-window-functions   # PG 17
apt install -y postgresql-16-extra-window-functions   # PG 16
apt install -y postgresql-15-extra-window-functions   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "extra_window_functions";
```

## 用法

来源：

- [v2.0 README](https://github.com/xocolatl/extra_window_functions/blob/v2.0/README.md)
- [Version 2.0 SQL](https://github.com/xocolatl/extra_window_functions/blob/v2.0/extra_window_functions--2.0.sql)
- [1.0-to-2.0 upgrade SQL](https://github.com/xocolatl/extra_window_functions/blob/v2.0/extra_window_functions--1.0--2.0.sql)

提供模拟 SQL 标准中 PostgreSQL 语法尚不支持的窗口函数，以及 `flip_flop` 等新颖函数。

```sql
CREATE EXTENSION extra_window_functions;
```

### 模拟 SQL 标准的函数

| 函数 | 说明 |
|---|---|
| `lag_ignore_nulls(expr [, offset [, default]])` | 跳过 NULL 值的 LAG |
| `lead_ignore_nulls(expr [, offset [, default]])` | 跳过 NULL 值的 LEAD |
| `first_value_ignore_nulls(expr)` | 跳过 NULL 的 FIRST_VALUE |
| `last_value_ignore_nulls(expr)` | 跳过 NULL 的 LAST_VALUE |
| `nth_value_from_last(expr, offset)` | 从窗口帧末尾计数的 NTH_VALUE |
| `nth_value_ignore_nulls(expr, offset)` | 跳过 NULL 的 NTH_VALUE |
| `nth_value_from_last_ignore_nulls(expr, offset)` | 从末尾计数且跳过 NULL 的 NTH_VALUE |

### 扩展 SQL 标准的函数（带默认值）

| 函数 | 说明 |
|---|---|
| `first_value_ignore_nulls(expr, default)` | 超出窗口帧时返回默认值的 FIRST_VALUE |
| `last_value_ignore_nulls(expr, default)` | 超出窗口帧时返回默认值的 LAST_VALUE |
| `nth_value_from_last(expr, offset, default)` | 带默认值的从末尾计数 NTH_VALUE |
| `nth_value_ignore_nulls(expr, offset, default)` | 跳过 NULL 且带默认值的 NTH_VALUE |
| `nth_value_from_last_ignore_nulls(expr, offset, default)` | 组合从末尾计数、跳过 NULL、带默认值 |

### 非标准函数

| 函数 | 说明 |
|---|---|
| `flip_flop(expr [, expr])` | 触发器运算符：在第一个表达式为真之前返回 false，之后返回 true 直到第二个表达式匹配 |

### 示例

```sql
-- Equivalent to SQL Standard: NTH_VALUE(x, 3) FROM LAST IGNORE NULLS OVER w
SELECT nth_value_from_last_ignore_nulls(x, 3) OVER w FROM t WINDOW w AS (ORDER BY id);

-- Fill forward: carry last non-null value
SELECT lag_ignore_nulls(val, 1) OVER (ORDER BY ts) FROM measurements;
```

### 2.0 版本与窗口框架

2.0 新增 `count_ties()`、`avg_rank()`、`avg_percent_rank()`、`group_number(boolean)`、`run_length(anyelement)`、`run_position(anyelement)`、`ema(double precision, double precision)`、`interpolate(double precision)` 和 `most_common(anyelement)`，用于同值分组、连续区间、平滑和插值。这些函数的排序与窗口框架规则各不相同；应明确选择 ORDER BY 和框架，并查阅官方函数说明，不能把它们全部当成聚合函数。

lag 示例读取前一个非空值；如果还需要保留当前非空值，应在以当前行结尾的框架上使用 `last_value_ignore_nulls`。已有安装可执行 `ALTER EXTENSION extra_window_functions UPDATE TO '2.0'`。这个可重定位的 C 扩展无需预加载，安装通常需要超级用户。上游支持 PostgreSQL 9.6–19；PostgreSQL 19 为部分函数提供标准 IGNORE NULLS，而 FROM LAST 和新增的 2.0 函数仍有独立用途。
