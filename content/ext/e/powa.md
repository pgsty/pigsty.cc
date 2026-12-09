---
title: "powa"
linkTitle: "powa"
description: "PostgreSQL 工作负载分析器-核心"
weight: 6870
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/powa-team/powa-archivist">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">powa-team/powa-archivist</div>
    <div class="ext-card__desc">https://github.com/powa-team/powa-archivist</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/powa-5.3.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">powa-5.3.0.tar.gz</div>
    <div class="ext-card__desc">powa-5.3.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`powa`**](/ext/e/powa) | `5.3.0` | <a class="ext-badge ext-badge--cate stat" href="/ext/cate/stat">STAT</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang plpgsql" href="/ext/language#plpgsql">PLpgSQL</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 6870  | [**`powa`**](/ext/e/powa) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--no">否</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`plpgsql`](/ext/e/plpgsql) [`pg_stat_statements`](/ext/e/pg_stat_statements) [`btree_gist`](/ext/e/btree_gist) [`pg_stat_plans`](/ext/e/pg_stat_plans) [`pg_profile`](/ext/e/pg_profile) [`pg_stat_statements`](/ext/e/pg_stat_statements) [`pg_stat_monitor`](/ext/e/pg_stat_monitor) [`pg_store_plans`](/ext/e/pg_store_plans) [`pg_track_settings`](/ext/e/pg_track_settings) [`pg_track_optimizer`](/ext/e/pg_track_optimizer) [`auto_explain`](/ext/e/auto_explain) [`pg_show_plans`](/ext/e/pg_show_plans) [`pg_qualstats`](/ext/e/pg_qualstats) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Local: preload powa+pg_stat_statements and restart; remote: powa-collector.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `5.3.0` | {{< pgvers "19,18,17,16,15" >}} | `powa` | `plpgsql`, `pg_stat_statements`, `btree_gist` |
| [**RPM**](/ext/rpm#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `5.1.0` | {{< pgvers "19,18,17,16,15" >}} | `powa_$v` | - |
| [**DEB**](/ext/deb#stat) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `5.3.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-powa` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 5.1.0 3 | AVAIL PGDG 5.1.0 3 | AVAIL PGDG 5.1.0 6 | AVAIL PGDG 5.1.0 7 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 5.1.0 3 | AVAIL PGDG 5.1.0 3 | AVAIL PGDG 5.1.0 6 | AVAIL PGDG 5.1.0 7 |
| el9.x86_64 | AVAIL PGDG 5.1.0 3 | AVAIL PGDG 5.1.0 7 | AVAIL PGDG 5.1.0 7 | AVAIL PGDG 5.1.0 10 | AVAIL PGDG 5.1.0 11 |
| el9.aarch64 | AVAIL PGDG 5.1.0 3 | AVAIL PGDG 5.1.0 7 | AVAIL PGDG 5.1.0 7 | AVAIL PGDG 5.1.0 10 | AVAIL PGDG 5.1.0 11 |
| el10.x86_64 | AVAIL PGDG 5.1.0 3 | AVAIL PGDG 5.1.0 7 | AVAIL PGDG 5.1.0 6 | AVAIL PGDG 5.1.0 7 | AVAIL PGDG 5.1.0 7 |
| el10.aarch64 | AVAIL PGDG 5.1.0 3 | AVAIL PGDG 5.1.0 7 | AVAIL PGDG 5.1.0 6 | AVAIL PGDG 5.1.0 7 | AVAIL PGDG 5.1.0 7 |
| d12.x86_64 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 |
| d12.aarch64 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 |
| d13.x86_64 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 |
| d13.aarch64 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 |
| u22.x86_64 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 |
| u22.aarch64 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 |
| u24.x86_64 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 |
| u24.aarch64 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 |
| u26.x86_64 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 |
| u26.aarch64 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 | AVAIL PGDG 5.3.0 3 |
@ el9.x86_64 19 powa_19 powa_19-5.1.0-2PGDG.rhel9.9.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/powa_19-5.1.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 powa_19 powa_19-5.1.0-2PGDG.rhel9.8.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/powa_19-5.1.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 powa_19 powa_19-5.1.0-2PGDG.rhel9.7.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/powa_19-5.1.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 powa_19 powa_19-5.1.0-2PGDG.rhel9.9.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/powa_19-5.1.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 powa_19 powa_19-5.1.0-2PGDG.rhel9.8.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/powa_19-5.1.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 powa_19 powa_19-5.1.0-2PGDG.rhel9.7.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/powa_19-5.1.0-2PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 powa_19 powa_19-5.1.0-2PGDG.rhel10.3.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/powa_19-5.1.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 powa_19 powa_19-5.1.0-2PGDG.rhel10.2.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/powa_19-5.1.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 powa_19 powa_19-5.1.0-2PGDG.rhel10.1.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/powa_19-5.1.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 powa_19 powa_19-5.1.0-2PGDG.rhel10.3.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/powa_19-5.1.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 powa_19 powa_19-5.1.0-2PGDG.rhel10.2.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/powa_19-5.1.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 powa_19 powa_19-5.1.0-2PGDG.rhel10.1.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/powa_19-5.1.0-2PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-2.pgdg12+1_amd64.deb pgdg 5.3.0 67.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg12+3_amd64.deb pgdg 5.3.0 67.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg12+3_amd64.deb
@ d12.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg12+2_amd64.deb pgdg 5.3.0 67.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-2.pgdg12+1_arm64.deb pgdg 5.3.0 67.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg12+3_arm64.deb pgdg 5.3.0 67.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg12+3_arm64.deb
@ d12.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg12+2_arm64.deb pgdg 5.3.0 67.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-2.pgdg13+1_amd64.deb pgdg 5.3.0 67.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg13+3_amd64.deb pgdg 5.3.0 67.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg13+3_amd64.deb
@ d13.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg13+2_amd64.deb pgdg 5.3.0 67.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-2.pgdg13+1_arm64.deb pgdg 5.3.0 67.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg13+3_arm64.deb pgdg 5.3.0 67.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg13+3_arm64.deb
@ d13.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg13+2_arm64.deb pgdg 5.3.0 67.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-2.pgdg22.04+1_amd64.deb pgdg 5.3.0 63.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg22.04+3_amd64.deb pgdg 5.3.0 63.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg22.04+2_amd64.deb pgdg 5.3.0 63.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-2.pgdg22.04+1_arm64.deb pgdg 5.3.0 62.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg22.04+3_arm64.deb pgdg 5.3.0 62.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg22.04+2_arm64.deb pgdg 5.3.0 62.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-2.pgdg24.04+1_amd64.deb pgdg 5.3.0 63.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg24.04+3_amd64.deb pgdg 5.3.0 62.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg24.04+2_amd64.deb pgdg 5.3.0 62.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-2.pgdg24.04+1_arm64.deb pgdg 5.3.0 62.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg24.04+3_arm64.deb pgdg 5.3.0 62.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg24.04+2_arm64.deb pgdg 5.3.0 62.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-2.pgdg26.04+1_amd64.deb pgdg 5.3.0 62.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg26.04+3_amd64.deb pgdg 5.3.0 62.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg26.04+2_amd64.deb pgdg 5.3.0 62.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-2.pgdg26.04+1_arm64.deb pgdg 5.3.0 62.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg26.04+3_arm64.deb pgdg 5.3.0 61.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 19 postgresql-19-powa postgresql-19-powa_5.3.0-1.pgdg26.04+2_arm64.deb pgdg 5.3.0 61.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-19-powa_5.3.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 18 powa_18 powa_18-5.1.0-2PGDG.rhel8.10.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/powa_18-5.1.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 powa_18 powa_18-5.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/powa_18-5.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 powa_18 powa_18-5.0.1-1PGDG.rhel8.x86_64.rpm pgdg 5.0.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/powa_18-5.0.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 powa_18 powa_18-5.1.0-2PGDG.rhel8.10.aarch64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/powa_18-5.1.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 powa_18 powa_18-5.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/powa_18-5.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 powa_18 powa_18-5.0.1-1PGDG.rhel8.aarch64.rpm pgdg 5.0.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/powa_18-5.0.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 powa_18 powa_18-5.1.0-2PGDG.rhel9.9.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/powa_18-5.1.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 powa_18 powa_18-5.1.0-2PGDG.rhel9.8.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/powa_18-5.1.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 powa_18 powa_18-5.1.0-2PGDG.rhel9.7.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/powa_18-5.1.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 powa_18 powa_18-5.1.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/powa_18-5.1.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 powa_18 powa_18-5.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/powa_18-5.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 powa_18 powa_18-5.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/powa_18-5.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 18 powa_18 powa_18-5.0.1-1PGDG.rhel9.x86_64.rpm pgdg 5.0.1 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/powa_18-5.0.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 powa_18 powa_18-5.1.0-2PGDG.rhel9.9.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/powa_18-5.1.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 powa_18 powa_18-5.1.0-2PGDG.rhel9.8.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/powa_18-5.1.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 powa_18 powa_18-5.1.0-2PGDG.rhel9.7.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/powa_18-5.1.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 powa_18 powa_18-5.1.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/powa_18-5.1.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 powa_18 powa_18-5.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/powa_18-5.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 powa_18 powa_18-5.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/powa_18-5.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 18 powa_18 powa_18-5.0.1-1PGDG.rhel9.aarch64.rpm pgdg 5.0.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/powa_18-5.0.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 powa_18 powa_18-5.1.0-2PGDG.rhel10.3.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/powa_18-5.1.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 powa_18 powa_18-5.1.0-2PGDG.rhel10.2.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/powa_18-5.1.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 powa_18 powa_18-5.1.0-2PGDG.rhel10.1.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/powa_18-5.1.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 powa_18 powa_18-5.1.0-1PGDGrhel10.1.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/powa_18-5.1.0-1PGDGrhel10.1.x86_64.rpm
@ el10.x86_64 18 powa_18 powa_18-5.1.0-1PGDGrhel10.0.x86_64.rpm pgdg 5.1.0 7.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/powa_18-5.1.0-1PGDGrhel10.0.x86_64.rpm
@ el10.x86_64 18 powa_18 powa_18-5.1.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/powa_18-5.1.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 powa_18 powa_18-5.0.1-1PGDG.rhel10.x86_64.rpm pgdg 5.0.1 7.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/powa_18-5.0.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 powa_18 powa_18-5.1.0-2PGDG.rhel10.3.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/powa_18-5.1.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 powa_18 powa_18-5.1.0-2PGDG.rhel10.2.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/powa_18-5.1.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 powa_18 powa_18-5.1.0-2PGDG.rhel10.1.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/powa_18-5.1.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 powa_18 powa_18-5.1.0-1PGDGrhel10.1.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/powa_18-5.1.0-1PGDGrhel10.1.aarch64.rpm
@ el10.aarch64 18 powa_18 powa_18-5.1.0-1PGDGrhel10.0.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/powa_18-5.1.0-1PGDGrhel10.0.aarch64.rpm
@ el10.aarch64 18 powa_18 powa_18-5.1.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/powa_18-5.1.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 powa_18 powa_18-5.0.1-1PGDG.rhel10.aarch64.rpm pgdg 5.0.1 7.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/powa_18-5.0.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-2.pgdg12+1_amd64.deb pgdg 5.3.0 67.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg12+3_amd64.deb pgdg 5.3.0 67.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg12+3_amd64.deb
@ d12.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg12+2_amd64.deb pgdg 5.3.0 67.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-2.pgdg12+1_arm64.deb pgdg 5.3.0 67.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg12+3_arm64.deb pgdg 5.3.0 67.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg12+3_arm64.deb
@ d12.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg12+2_arm64.deb pgdg 5.3.0 67.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-2.pgdg13+1_amd64.deb pgdg 5.3.0 67.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg13+3_amd64.deb pgdg 5.3.0 67.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg13+3_amd64.deb
@ d13.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg13+2_amd64.deb pgdg 5.3.0 67.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-2.pgdg13+1_arm64.deb pgdg 5.3.0 67.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg13+3_arm64.deb pgdg 5.3.0 67.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg13+3_arm64.deb
@ d13.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg13+2_arm64.deb pgdg 5.3.0 67.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-2.pgdg22.04+1_amd64.deb pgdg 5.3.0 63.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg22.04+3_amd64.deb pgdg 5.3.0 63.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg22.04+2_amd64.deb pgdg 5.3.0 63.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-2.pgdg22.04+1_arm64.deb pgdg 5.3.0 62.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg22.04+3_arm64.deb pgdg 5.3.0 62.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg22.04+2_arm64.deb pgdg 5.3.0 62.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-2.pgdg24.04+1_amd64.deb pgdg 5.3.0 62.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg24.04+3_amd64.deb pgdg 5.3.0 62.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg24.04+2_amd64.deb pgdg 5.3.0 62.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-2.pgdg24.04+1_arm64.deb pgdg 5.3.0 62.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg24.04+3_arm64.deb pgdg 5.3.0 62.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg24.04+2_arm64.deb pgdg 5.3.0 62.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-2.pgdg26.04+1_amd64.deb pgdg 5.3.0 62.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg26.04+3_amd64.deb pgdg 5.3.0 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg26.04+2_amd64.deb pgdg 5.3.0 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-2.pgdg26.04+1_arm64.deb pgdg 5.3.0 62.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg26.04+3_arm64.deb pgdg 5.3.0 61.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 18 postgresql-18-powa postgresql-18-powa_5.3.0-1.pgdg26.04+2_arm64.deb pgdg 5.3.0 61.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-18-powa_5.3.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 17 powa_17 powa_17-5.1.0-2PGDG.rhel8.10.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/powa_17-5.1.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 powa_17 powa_17-5.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/powa_17-5.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 powa_17 powa_17-5.0.1-1PGDG.rhel8.x86_64.rpm pgdg 5.0.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/powa_17-5.0.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 powa_17 powa_17-5.1.0-2PGDG.rhel8.10.aarch64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/powa_17-5.1.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 powa_17 powa_17-5.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/powa_17-5.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 powa_17 powa_17-5.0.1-1PGDG.rhel8.aarch64.rpm pgdg 5.0.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/powa_17-5.0.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 powa_17 powa_17-5.1.0-2PGDG.rhel9.9.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/powa_17-5.1.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 powa_17 powa_17-5.1.0-2PGDG.rhel9.8.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/powa_17-5.1.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 powa_17 powa_17-5.1.0-2PGDG.rhel9.7.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/powa_17-5.1.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 powa_17 powa_17-5.1.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/powa_17-5.1.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 powa_17 powa_17-5.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/powa_17-5.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 powa_17 powa_17-5.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/powa_17-5.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 17 powa_17 powa_17-5.0.1-1PGDG.rhel9.x86_64.rpm pgdg 5.0.1 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/powa_17-5.0.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 powa_17 powa_17-5.1.0-2PGDG.rhel9.9.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/powa_17-5.1.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 powa_17 powa_17-5.1.0-2PGDG.rhel9.8.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/powa_17-5.1.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 powa_17 powa_17-5.1.0-2PGDG.rhel9.7.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/powa_17-5.1.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 powa_17 powa_17-5.1.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/powa_17-5.1.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 powa_17 powa_17-5.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/powa_17-5.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 powa_17 powa_17-5.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/powa_17-5.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 17 powa_17 powa_17-5.0.1-1PGDG.rhel9.aarch64.rpm pgdg 5.0.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/powa_17-5.0.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 powa_17 powa_17-5.1.0-2PGDG.rhel10.3.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/powa_17-5.1.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 powa_17 powa_17-5.1.0-2PGDG.rhel10.2.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/powa_17-5.1.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 powa_17 powa_17-5.1.0-2PGDG.rhel10.1.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/powa_17-5.1.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 powa_17 powa_17-5.1.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/powa_17-5.1.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 powa_17 powa_17-5.1.0-1PGDG.rhel10.1.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/powa_17-5.1.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 powa_17 powa_17-5.1.0-1PGDG.rhel10.0.x86_64.rpm pgdg 5.1.0 7.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/powa_17-5.1.0-1PGDG.rhel10.0.x86_64.rpm
@ el10.aarch64 17 powa_17 powa_17-5.1.0-2PGDG.rhel10.3.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/powa_17-5.1.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 powa_17 powa_17-5.1.0-2PGDG.rhel10.2.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/powa_17-5.1.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 powa_17 powa_17-5.1.0-2PGDG.rhel10.1.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/powa_17-5.1.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 powa_17 powa_17-5.1.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/powa_17-5.1.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 powa_17 powa_17-5.1.0-1PGDG.rhel10.1.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/powa_17-5.1.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 powa_17 powa_17-5.1.0-1PGDG.rhel10.0.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/powa_17-5.1.0-1PGDG.rhel10.0.aarch64.rpm
@ d12.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-2.pgdg12+1_amd64.deb pgdg 5.3.0 67.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg12+3_amd64.deb pgdg 5.3.0 67.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg12+3_amd64.deb
@ d12.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg12+2_amd64.deb pgdg 5.3.0 67.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-2.pgdg12+1_arm64.deb pgdg 5.3.0 67.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg12+3_arm64.deb pgdg 5.3.0 67.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg12+3_arm64.deb
@ d12.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg12+2_arm64.deb pgdg 5.3.0 67.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-2.pgdg13+1_amd64.deb pgdg 5.3.0 67.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg13+3_amd64.deb pgdg 5.3.0 67.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg13+3_amd64.deb
@ d13.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg13+2_amd64.deb pgdg 5.3.0 67.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-2.pgdg13+1_arm64.deb pgdg 5.3.0 67.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg13+3_arm64.deb pgdg 5.3.0 67.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg13+3_arm64.deb
@ d13.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg13+2_arm64.deb pgdg 5.3.0 67.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-2.pgdg22.04+1_amd64.deb pgdg 5.3.0 67.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg22.04+3_amd64.deb pgdg 5.3.0 67.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg22.04+2_amd64.deb pgdg 5.3.0 67.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-2.pgdg22.04+1_arm64.deb pgdg 5.3.0 67.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg22.04+3_arm64.deb pgdg 5.3.0 67.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg22.04+2_arm64.deb pgdg 5.3.0 67.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-2.pgdg24.04+1_amd64.deb pgdg 5.3.0 62.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg24.04+3_amd64.deb pgdg 5.3.0 62.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg24.04+2_amd64.deb pgdg 5.3.0 62.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-2.pgdg24.04+1_arm64.deb pgdg 5.3.0 62.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg24.04+3_arm64.deb pgdg 5.3.0 62.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg24.04+2_arm64.deb pgdg 5.3.0 62.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-2.pgdg26.04+1_amd64.deb pgdg 5.3.0 62.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg26.04+3_amd64.deb pgdg 5.3.0 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg26.04+2_amd64.deb pgdg 5.3.0 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-2.pgdg26.04+1_arm64.deb pgdg 5.3.0 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg26.04+3_arm64.deb pgdg 5.3.0 61.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 17 postgresql-17-powa postgresql-17-powa_5.3.0-1.pgdg26.04+2_arm64.deb pgdg 5.3.0 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-17-powa_5.3.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 16 powa_16 powa_16-5.1.0-2PGDG.rhel8.10.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/powa_16-5.1.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 powa_16 powa_16-5.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/powa_16-5.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 powa_16 powa_16-5.0.1-1PGDG.rhel8.x86_64.rpm pgdg 5.0.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/powa_16-5.0.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 powa_16 powa_16-4.2.2-1PGDG.rhel8.x86_64.rpm pgdg 4.2.2 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/powa_16-4.2.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 powa_16 powa_16-4.2.1-1PGDG.rhel8.x86_64.rpm pgdg 4.2.1 6.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/powa_16-4.2.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 powa_16 powa_16-4.2.0-1PGDG.rhel8.x86_64.rpm pgdg 4.2.0 6.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/powa_16-4.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 powa_16 powa_16-5.1.0-2PGDG.rhel8.10.aarch64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/powa_16-5.1.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 powa_16 powa_16-5.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/powa_16-5.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 powa_16 powa_16-5.0.1-1PGDG.rhel8.aarch64.rpm pgdg 5.0.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/powa_16-5.0.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 powa_16 powa_16-4.2.2-1PGDG.rhel8.aarch64.rpm pgdg 4.2.2 6.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/powa_16-4.2.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 powa_16 powa_16-4.2.1-1PGDG.rhel8.aarch64.rpm pgdg 4.2.1 6.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/powa_16-4.2.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 powa_16 powa_16-4.2.0-1PGDG.rhel8.aarch64.rpm pgdg 4.2.0 6.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/powa_16-4.2.0-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 powa_16 powa_16-5.1.0-2PGDG.rhel9.9.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/powa_16-5.1.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 powa_16 powa_16-5.1.0-2PGDG.rhel9.8.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/powa_16-5.1.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 powa_16 powa_16-5.1.0-2PGDG.rhel9.7.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/powa_16-5.1.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 powa_16 powa_16-5.1.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/powa_16-5.1.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 powa_16 powa_16-5.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/powa_16-5.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 powa_16 powa_16-5.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/powa_16-5.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 16 powa_16 powa_16-5.0.1-1PGDG.rhel9.x86_64.rpm pgdg 5.0.1 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/powa_16-5.0.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 powa_16 powa_16-4.2.2-1PGDG.rhel9.x86_64.rpm pgdg 4.2.2 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/powa_16-4.2.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 powa_16 powa_16-4.2.1-1PGDG.rhel9.x86_64.rpm pgdg 4.2.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/powa_16-4.2.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 powa_16 powa_16-4.2.0-1PGDG.rhel9.x86_64.rpm pgdg 4.2.0 6.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/powa_16-4.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 powa_16 powa_16-5.1.0-2PGDG.rhel9.9.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/powa_16-5.1.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 powa_16 powa_16-5.1.0-2PGDG.rhel9.8.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/powa_16-5.1.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 powa_16 powa_16-5.1.0-2PGDG.rhel9.7.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/powa_16-5.1.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 powa_16 powa_16-5.1.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/powa_16-5.1.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 powa_16 powa_16-5.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/powa_16-5.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 powa_16 powa_16-5.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/powa_16-5.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 16 powa_16 powa_16-5.0.1-1PGDG.rhel9.aarch64.rpm pgdg 5.0.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/powa_16-5.0.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 powa_16 powa_16-4.2.2-1PGDG.rhel9.aarch64.rpm pgdg 4.2.2 6.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/powa_16-4.2.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 powa_16 powa_16-4.2.1-1PGDG.rhel9.aarch64.rpm pgdg 4.2.1 6.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/powa_16-4.2.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 powa_16 powa_16-4.2.0-1PGDG.rhel9.aarch64.rpm pgdg 4.2.0 6.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/powa_16-4.2.0-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 powa_16 powa_16-5.1.0-2PGDG.rhel10.3.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/powa_16-5.1.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 powa_16 powa_16-5.1.0-2PGDG.rhel10.2.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/powa_16-5.1.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 powa_16 powa_16-5.1.0-2PGDG.rhel10.1.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/powa_16-5.1.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 powa_16 powa_16-5.1.0-1PGDGrhel10.1.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/powa_16-5.1.0-1PGDGrhel10.1.x86_64.rpm
@ el10.x86_64 16 powa_16 powa_16-5.1.0-1PGDGrhel10.0.x86_64.rpm pgdg 5.1.0 7.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/powa_16-5.1.0-1PGDGrhel10.0.x86_64.rpm
@ el10.x86_64 16 powa_16 powa_16-5.1.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/powa_16-5.1.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 powa_16 powa_16-5.0.1-1PGDG.rhel10.x86_64.rpm pgdg 5.0.1 7.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/powa_16-5.0.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 powa_16 powa_16-5.1.0-2PGDG.rhel10.3.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/powa_16-5.1.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 powa_16 powa_16-5.1.0-2PGDG.rhel10.2.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/powa_16-5.1.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 powa_16 powa_16-5.1.0-2PGDG.rhel10.1.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/powa_16-5.1.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 powa_16 powa_16-5.1.0-1PGDGrhel10.1.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/powa_16-5.1.0-1PGDGrhel10.1.aarch64.rpm
@ el10.aarch64 16 powa_16 powa_16-5.1.0-1PGDGrhel10.0.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/powa_16-5.1.0-1PGDGrhel10.0.aarch64.rpm
@ el10.aarch64 16 powa_16 powa_16-5.1.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/powa_16-5.1.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 powa_16 powa_16-5.0.1-1PGDG.rhel10.aarch64.rpm pgdg 5.0.1 7.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/powa_16-5.0.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-2.pgdg12+1_amd64.deb pgdg 5.3.0 67.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg12+3_amd64.deb pgdg 5.3.0 67.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg12+3_amd64.deb
@ d12.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg12+2_amd64.deb pgdg 5.3.0 67.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-2.pgdg12+1_arm64.deb pgdg 5.3.0 67.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg12+3_arm64.deb pgdg 5.3.0 67.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg12+3_arm64.deb
@ d12.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg12+2_arm64.deb pgdg 5.3.0 67.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-2.pgdg13+1_amd64.deb pgdg 5.3.0 67.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg13+3_amd64.deb pgdg 5.3.0 67.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg13+3_amd64.deb
@ d13.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg13+2_amd64.deb pgdg 5.3.0 67.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-2.pgdg13+1_arm64.deb pgdg 5.3.0 67.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg13+3_arm64.deb pgdg 5.3.0 67.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg13+3_arm64.deb
@ d13.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg13+2_arm64.deb pgdg 5.3.0 67.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-2.pgdg22.04+1_amd64.deb pgdg 5.3.0 66.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg22.04+3_amd64.deb pgdg 5.3.0 66.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg22.04+2_amd64.deb pgdg 5.3.0 66.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-2.pgdg22.04+1_arm64.deb pgdg 5.3.0 66.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg22.04+3_arm64.deb pgdg 5.3.0 66.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg22.04+2_arm64.deb pgdg 5.3.0 66.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-2.pgdg24.04+1_amd64.deb pgdg 5.3.0 62.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg24.04+3_amd64.deb pgdg 5.3.0 62.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg24.04+2_amd64.deb pgdg 5.3.0 62.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-2.pgdg24.04+1_arm64.deb pgdg 5.3.0 62.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg24.04+3_arm64.deb pgdg 5.3.0 62.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg24.04+2_arm64.deb pgdg 5.3.0 62.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-2.pgdg26.04+1_amd64.deb pgdg 5.3.0 62.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg26.04+3_amd64.deb pgdg 5.3.0 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg26.04+2_amd64.deb pgdg 5.3.0 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-2.pgdg26.04+1_arm64.deb pgdg 5.3.0 62.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg26.04+3_arm64.deb pgdg 5.3.0 61.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 16 postgresql-16-powa postgresql-16-powa_5.3.0-1.pgdg26.04+2_arm64.deb pgdg 5.3.0 61.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-16-powa_5.3.0-1.pgdg26.04+2_arm64.deb
@ el8.x86_64 15 powa_15 powa_15-5.1.0-2PGDG.rhel8.10.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/powa_15-5.1.0-2PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 powa_15 powa_15-5.1.0-1PGDG.rhel8.10.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/powa_15-5.1.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 powa_15 powa_15-5.0.1-1PGDG.rhel8.x86_64.rpm pgdg 5.0.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/powa_15-5.0.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 powa_15 powa_15-4.2.2-1PGDG.rhel8.x86_64.rpm pgdg 4.2.2 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/powa_15-4.2.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 powa_15 powa_15-4.2.1-1PGDG.rhel8.x86_64.rpm pgdg 4.2.1 6.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/powa_15-4.2.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 powa_15 powa_15-4.2.0-1PGDG.rhel8.x86_64.rpm pgdg 4.2.0 6.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/powa_15-4.2.0-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 powa_15 powa_15-4.1.4-1.rhel8.x86_64.rpm pgdg 4.1.4 66.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/powa_15-4.1.4-1.rhel8.x86_64.rpm
@ el8.aarch64 15 powa_15 powa_15-5.1.0-2PGDG.rhel8.10.aarch64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/powa_15-5.1.0-2PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 powa_15 powa_15-5.1.0-1PGDG.rhel8.10.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/powa_15-5.1.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 powa_15 powa_15-5.0.1-1PGDG.rhel8.aarch64.rpm pgdg 5.0.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/powa_15-5.0.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 powa_15 powa_15-4.2.2-1PGDG.rhel8.aarch64.rpm pgdg 4.2.2 6.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/powa_15-4.2.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 powa_15 powa_15-4.2.1-1PGDG.rhel8.aarch64.rpm pgdg 4.2.1 6.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/powa_15-4.2.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 powa_15 powa_15-4.2.0-1PGDG.rhel8.aarch64.rpm pgdg 4.2.0 6.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/powa_15-4.2.0-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 powa_15 powa_15-4.1.4-1.rhel8.aarch64.rpm pgdg 4.1.4 66.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/powa_15-4.1.4-1.rhel8.aarch64.rpm
@ el9.x86_64 15 powa_15 powa_15-5.1.0-2PGDG.rhel9.9.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/powa_15-5.1.0-2PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 powa_15 powa_15-5.1.0-2PGDG.rhel9.8.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/powa_15-5.1.0-2PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 powa_15 powa_15-5.1.0-2PGDG.rhel9.7.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/powa_15-5.1.0-2PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 powa_15 powa_15-5.1.0-1PGDG.rhel9.8.x86_64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/powa_15-5.1.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 powa_15 powa_15-5.1.0-1PGDG.rhel9.7.x86_64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/powa_15-5.1.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 powa_15 powa_15-5.1.0-1PGDG.rhel9.6.x86_64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/powa_15-5.1.0-1PGDG.rhel9.6.x86_64.rpm
@ el9.x86_64 15 powa_15 powa_15-5.0.1-1PGDG.rhel9.x86_64.rpm pgdg 5.0.1 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/powa_15-5.0.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 powa_15 powa_15-4.2.2-1PGDG.rhel9.x86_64.rpm pgdg 4.2.2 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/powa_15-4.2.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 powa_15 powa_15-4.2.1-1PGDG.rhel9.x86_64.rpm pgdg 4.2.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/powa_15-4.2.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 powa_15 powa_15-4.2.0-1PGDG.rhel9.x86_64.rpm pgdg 4.2.0 6.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/powa_15-4.2.0-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 powa_15 powa_15-4.1.4-1.rhel9.x86_64.rpm pgdg 4.1.4 61.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/powa_15-4.1.4-1.rhel9.x86_64.rpm
@ el9.aarch64 15 powa_15 powa_15-5.1.0-2PGDG.rhel9.9.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/powa_15-5.1.0-2PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 powa_15 powa_15-5.1.0-2PGDG.rhel9.8.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/powa_15-5.1.0-2PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 powa_15 powa_15-5.1.0-2PGDG.rhel9.7.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/powa_15-5.1.0-2PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 powa_15 powa_15-5.1.0-1PGDG.rhel9.8.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/powa_15-5.1.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 powa_15 powa_15-5.1.0-1PGDG.rhel9.7.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/powa_15-5.1.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 powa_15 powa_15-5.1.0-1PGDG.rhel9.6.aarch64.rpm pgdg 5.1.0 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/powa_15-5.1.0-1PGDG.rhel9.6.aarch64.rpm
@ el9.aarch64 15 powa_15 powa_15-5.0.1-1PGDG.rhel9.aarch64.rpm pgdg 5.0.1 6.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/powa_15-5.0.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 powa_15 powa_15-4.2.2-1PGDG.rhel9.aarch64.rpm pgdg 4.2.2 6.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/powa_15-4.2.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 powa_15 powa_15-4.2.1-1PGDG.rhel9.aarch64.rpm pgdg 4.2.1 6.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/powa_15-4.2.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 powa_15 powa_15-4.2.0-1PGDG.rhel9.aarch64.rpm pgdg 4.2.0 6.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/powa_15-4.2.0-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 powa_15 powa_15-4.1.4-1.rhel9.aarch64.rpm pgdg 4.1.4 61.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/powa_15-4.1.4-1.rhel9.aarch64.rpm
@ el10.x86_64 15 powa_15 powa_15-5.1.0-2PGDG.rhel10.3.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/powa_15-5.1.0-2PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 powa_15 powa_15-5.1.0-2PGDG.rhel10.2.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/powa_15-5.1.0-2PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 powa_15 powa_15-5.1.0-2PGDG.rhel10.1.x86_64.rpm pgdg 5.1.0 6.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/powa_15-5.1.0-2PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 powa_15 powa_15-5.1.0-1PGDGrhel10.1.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/powa_15-5.1.0-1PGDGrhel10.1.x86_64.rpm
@ el10.x86_64 15 powa_15 powa_15-5.1.0-1PGDGrhel10.0.x86_64.rpm pgdg 5.1.0 7.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/powa_15-5.1.0-1PGDGrhel10.0.x86_64.rpm
@ el10.x86_64 15 powa_15 powa_15-5.1.0-1PGDG.rhel10.2.x86_64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/powa_15-5.1.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 powa_15 powa_15-5.0.1-1PGDG.rhel10.x86_64.rpm pgdg 5.0.1 7.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/powa_15-5.0.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 powa_15 powa_15-5.1.0-2PGDG.rhel10.3.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/powa_15-5.1.0-2PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 powa_15 powa_15-5.1.0-2PGDG.rhel10.2.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/powa_15-5.1.0-2PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 powa_15 powa_15-5.1.0-2PGDG.rhel10.1.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/powa_15-5.1.0-2PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 powa_15 powa_15-5.1.0-1PGDGrhel10.1.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/powa_15-5.1.0-1PGDGrhel10.1.aarch64.rpm
@ el10.aarch64 15 powa_15 powa_15-5.1.0-1PGDGrhel10.0.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/powa_15-5.1.0-1PGDGrhel10.0.aarch64.rpm
@ el10.aarch64 15 powa_15 powa_15-5.1.0-1PGDG.rhel10.2.aarch64.rpm pgdg 5.1.0 6.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/powa_15-5.1.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 powa_15 powa_15-5.0.1-1PGDG.rhel10.aarch64.rpm pgdg 5.0.1 7.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/powa_15-5.0.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-2.pgdg12+1_amd64.deb pgdg 5.3.0 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg12+3_amd64.deb pgdg 5.3.0 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg12+3_amd64.deb
@ d12.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg12+2_amd64.deb pgdg 5.3.0 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg12+2_amd64.deb
@ d12.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-2.pgdg12+1_arm64.deb pgdg 5.3.0 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg12+3_arm64.deb pgdg 5.3.0 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg12+3_arm64.deb
@ d12.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg12+2_arm64.deb pgdg 5.3.0 67.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg12+2_arm64.deb
@ d13.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-2.pgdg13+1_amd64.deb pgdg 5.3.0 67.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg13+3_amd64.deb pgdg 5.3.0 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg13+3_amd64.deb
@ d13.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg13+2_amd64.deb pgdg 5.3.0 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg13+2_amd64.deb
@ d13.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-2.pgdg13+1_arm64.deb pgdg 5.3.0 67.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg13+3_arm64.deb pgdg 5.3.0 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg13+3_arm64.deb
@ d13.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg13+2_arm64.deb pgdg 5.3.0 67.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg13+2_arm64.deb
@ u22.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-2.pgdg22.04+1_amd64.deb pgdg 5.3.0 67.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg22.04+3_amd64.deb pgdg 5.3.0 67.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg22.04+3_amd64.deb
@ u22.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg22.04+2_amd64.deb pgdg 5.3.0 67.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg22.04+2_amd64.deb
@ u22.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-2.pgdg22.04+1_arm64.deb pgdg 5.3.0 66.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg22.04+3_arm64.deb pgdg 5.3.0 66.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg22.04+3_arm64.deb
@ u22.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg22.04+2_arm64.deb pgdg 5.3.0 66.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg22.04+2_arm64.deb
@ u24.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-2.pgdg24.04+1_amd64.deb pgdg 5.3.0 62.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg24.04+3_amd64.deb pgdg 5.3.0 62.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg24.04+3_amd64.deb
@ u24.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg24.04+2_amd64.deb pgdg 5.3.0 62.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg24.04+2_amd64.deb
@ u24.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-2.pgdg24.04+1_arm64.deb pgdg 5.3.0 62.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg24.04+3_arm64.deb pgdg 5.3.0 62.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg24.04+3_arm64.deb
@ u24.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg24.04+2_arm64.deb pgdg 5.3.0 62.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg24.04+2_arm64.deb
@ u26.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-2.pgdg26.04+1_amd64.deb pgdg 5.3.0 62.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg26.04+3_amd64.deb pgdg 5.3.0 62.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg26.04+3_amd64.deb
@ u26.x86_64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg26.04+2_amd64.deb pgdg 5.3.0 62.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg26.04+2_amd64.deb
@ u26.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-2.pgdg26.04+1_arm64.deb pgdg 5.3.0 62.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg26.04+3_arm64.deb pgdg 5.3.0 62.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg26.04+3_arm64.deb
@ u26.aarch64 15 postgresql-15-powa postgresql-15-powa_5.3.0-1.pgdg26.04+2_arm64.deb pgdg 5.3.0 62.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/powa-archivist/postgresql-15-powa_5.3.0-1.pgdg26.04+2_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `powa` 扩展的 RPM / DEB 包：

```bash
pig build pkg powa         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `powa` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install powa
```

```bash {tab="pig" value="pig"}
pig ext install -y powa -v 19  # PG 19
pig ext install -y powa -v 18  # PG 18
pig ext install -y powa -v 17  # PG 17
pig ext install -y powa -v 16  # PG 16
pig ext install -y powa -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y powa_19       # PG 19
dnf install -y powa_18       # PG 18
dnf install -y powa_17       # PG 17
dnf install -y powa_16       # PG 16
dnf install -y powa_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-powa   # PG 19
apt install -y postgresql-18-powa   # PG 18
apt install -y postgresql-17-powa   # PG 17
apt install -y postgresql-16-powa   # PG 16
apt install -y postgresql-15-powa   # PG 15
```


**预加载配置**：

```ini
shared_preload_libraries = 'pg_stat_statements, powa'
```


**创建扩展**：

```sql
CREATE EXTENSION "powa" CASCADE;  -- 依赖: plpgsql, pg_stat_statements, btree_gist
```

## 用法

来源：

- [PoWA Archivist 5.2.0 README](https://github.com/powa-team/powa-archivist/blob/REL_5_2_0/README.md)
- [PoWA Archivist 5.2.0 control file](https://github.com/powa-team/powa-archivist/blob/REL_5_2_0/powa.control)
- [PoWA Archivist 5.2.0 release](https://github.com/powa-team/powa-archivist/releases/tag/REL_5_2_0)
- [PoWA documentation](https://powa.readthedocs.io/en/latest/components/powa-archivist/index.html)

PoWA 是一个工作负载分析框架，用于收集性能统计数据并通过 Web UI 提供实时图表。核心扩展 (`powa-archivist`) 会从多个统计扩展中快照统计信息。

### 架构

PoWA 包含以下几个组件：

- **powa-archivist**：PostgreSQL 扩展，用于收集和存储统计信息
- **powa-web**：一个 Web UI，用于可视化性能数据
- **pg_stat_statements**：必需的扩展，提供查询统计信息
- **pg_qualstats**（可选）：提供谓词统计信息和索引建议
- **pg_stat_kcache**（可选）：提供操作系统级指标（CPU、I/O）
- **pg_wait_sampling**（可选）：提供等待事件采样

在仓库数据库中启用该扩展。其控制文件需要 PL/pgSQL，`pg_stat_statements` 和 `btree_gist`：

```sql
CREATE EXTENSION pg_stat_statements;
CREATE EXTENSION btree_gist;
CREATE EXTENSION powa CASCADE;
```

`pg_stat_statements` 本身必须在 PostgreSQL 启动前配置在 `shared_preload_libraries` 中。

### 快照

PoWA 定期从所有注册的扩展中快照统计信息：

```sql
-- Manual snapshot
SELECT powa_take_snapshot();

-- Check snapshot status
SELECT * FROM powa_snapshot_metas;
```

### 配置

```sql
-- Register stat extensions (done automatically on CREATE EXTENSION)
SELECT powa_register_server(hostname => 'localhost', port => 5432);

-- Configure snapshot interval and retention
ALTER EXTENSION powa UPDATE;
```

### 关键表和视图

```sql
-- View collected query statistics
SELECT * FROM powa_statements;

-- View snapshot history
SELECT * FROM powa_snapshot_metas;
```

### Web UI

PoWA 的 Web 界面（单独安装）提供以下功能：

- 实时查询性能仪表板
- 查询钻取，带有计划详细信息
- 基于 `pg_qualstats` 的索引建议
- 等待事件分析
- 系统资源使用情况图表

文档：[powa.readthedocs.io](https://powa.readthedocs.io/)

### 版本和部署注意事项

- PoWA Archivist 5.2.0 添加了对 PostgreSQL 19 的支持，包括新的 `pg_stat_recovery` 和 `pg_stat_lock` 统计视图的收集器。核心快照工作流程与 5.1 系列保持兼容。
- `powa` 是数据库扩展；`powa-web` 是一个单独的可视化服务，而 `powa-collector` 用于远程收集架构。仅安装扩展不会部署 UI。
- 保留策略和快照频率直接影响仓库的增长。监控 PoWA 仓库数据库并调整保留策略以适应所需的数据库数量、查询次数以及启用的可选模块的数量。
