---
title: "pg_csv"
linkTitle: "pg_csv"
description: "灵活的CSV聚合处理函数"
weight: 4770
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/PostgREST/pg_csv">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">PostgREST/pg_csv</div>
    <div class="ext-card__desc">https://github.com/PostgREST/pg_csv</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/pg_csv-1.0.2.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">pg_csv-1.0.2.tar.gz</div>
    <div class="ext-card__desc">pg_csv-1.0.2.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`pg_csv`**](/ext/e/pg_csv) | `1.0.2` | <a class="ext-badge ext-badge--cate func" href="/ext/cate/func">FUNC</a> | <a class="ext-badge ext-badge--license mit" href="/ext/license#mit">MIT</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 4770  | [**`pg_csv`**](/ext/e/pg_csv) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`file_fdw`](/ext/e/file_fdw) [`pg_bulkload`](/ext/e/pg_bulkload) [`omni_csv`](/ext/e/omni_csv) [`aws_s3`](/ext/e/aws_s3) [`pg_parquet`](/ext/e/pg_parquet) [`log_fdw`](/ext/e/log_fdw) [`pg_lake`](/ext/e/pg_lake) [`pg_sqlog`](/ext/e/pg_sqlog) [`pg_fact_loader`](/ext/e/pg_fact_loader) [`pg_ducklake`](/ext/e/pg_ducklake) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> PGDG RPM and DEB package version 1.0.2 cover PostgreSQL 14-18; SQL/control version is 1.0.1 and the extension is not trusted.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.2` | {{< pgvers "19,18,17,16,15" >}} | `pg_csv` | - |
| [**RPM**](/ext/rpm#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.2` | {{< pgvers "19,18,17,16,15" >}} | `pg_csv_$v` | - |
| [**DEB**](/ext/deb#func) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `1.0.2` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-pg-csv` | - |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 |
| el9.x86_64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 7 | AVAIL PGDG 1.0.2 7 | AVAIL PGDG 1.0.2 7 | AVAIL PGDG 1.0.2 7 |
| el9.aarch64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 7 | AVAIL PGDG 1.0.2 7 | AVAIL PGDG 1.0.2 7 | AVAIL PGDG 1.0.2 7 |
| el10.x86_64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 7 | AVAIL PGDG 1.0.2 7 | AVAIL PGDG 1.0.2 7 | AVAIL PGDG 1.0.2 7 |
| el10.aarch64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 7 | AVAIL PGDG 1.0.2 7 | AVAIL PGDG 1.0.2 7 | AVAIL PGDG 1.0.2 7 |
| d12.x86_64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 |
| d12.aarch64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 |
| d13.x86_64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 |
| d13.aarch64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 |
| u22.x86_64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 |
| u22.aarch64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 |
| u24.x86_64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 |
| u24.aarch64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 |
| u26.x86_64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 |
| u26.aarch64 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 | AVAIL PGDG 1.0.2 3 |
@ el9.x86_64 19 pg_csv_19 pg_csv_19-1.0.2-3PGDG.rhel9.9.x86_64.rpm pgdg 1.0.2 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_csv_19-1.0.2-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 pg_csv_19 pg_csv_19-1.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.2 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_csv_19-1.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 pg_csv_19 pg_csv_19-1.0.2-3PGDG.rhel9.7.x86_64.rpm pgdg 1.0.2 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/pg_csv_19-1.0.2-3PGDG.rhel9.7.x86_64.rpm
@ el9.aarch64 19 pg_csv_19 pg_csv_19-1.0.2-3PGDG.rhel9.9.aarch64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_csv_19-1.0.2-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 pg_csv_19 pg_csv_19-1.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_csv_19-1.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 pg_csv_19 pg_csv_19-1.0.2-3PGDG.rhel9.7.aarch64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/pg_csv_19-1.0.2-3PGDG.rhel9.7.aarch64.rpm
@ el10.x86_64 19 pg_csv_19 pg_csv_19-1.0.2-3PGDG.rhel10.3.x86_64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_csv_19-1.0.2-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 pg_csv_19 pg_csv_19-1.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_csv_19-1.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 pg_csv_19 pg_csv_19-1.0.2-3PGDG.rhel10.1.x86_64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/pg_csv_19-1.0.2-3PGDG.rhel10.1.x86_64.rpm
@ el10.aarch64 19 pg_csv_19 pg_csv_19-1.0.2-3PGDG.rhel10.3.aarch64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_csv_19-1.0.2-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 pg_csv_19 pg_csv_19-1.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_csv_19-1.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 pg_csv_19 pg_csv_19-1.0.2-3PGDG.rhel10.1.aarch64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/pg_csv_19-1.0.2-3PGDG.rhel10.1.aarch64.rpm
@ d12.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-2.pgdg12+1_amd64.deb pgdg 1.0.2 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg12+2_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg12+1_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-2.pgdg12+1_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg12+2_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg12+1_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-2.pgdg13+1_amd64.deb pgdg 1.0.2 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg13+2_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg13+1_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-2.pgdg13+1_arm64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg13+2_arm64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg13+1_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-2.pgdg22.04+1_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg22.04+2_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg22.04+1_amd64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-2.pgdg22.04+1_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg22.04+2_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg22.04+1_arm64.deb pgdg 1.0.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-2.pgdg24.04+1_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg24.04+2_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg24.04+1_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-2.pgdg24.04+1_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg24.04+2_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg24.04+1_arm64.deb pgdg 1.0.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-2.pgdg26.04+1_amd64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg26.04+2_amd64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg26.04+1_amd64.deb pgdg 1.0.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-2.pgdg26.04+1_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg26.04+2_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 19 postgresql-19-pg-csv postgresql-19-pg-csv_1.0.2-1.pgdg26.04+1_arm64.deb pgdg 1.0.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-19-pg-csv_1.0.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel8.10.x86_64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_csv_18-1.0.2-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_csv_18 pg_csv_18-1.0.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.2 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_csv_18-1.0.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 pg_csv_18 pg_csv_18-1.0.1-1PGDG.rhel8.x86_64.rpm pgdg 1.0.1 14.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/pg_csv_18-1.0.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel8.10.aarch64.rpm pgdg 1.0.2 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_csv_18-1.0.2-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_csv_18 pg_csv_18-1.0.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.2 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_csv_18-1.0.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 pg_csv_18 pg_csv_18-1.0.1-1PGDG.rhel8.aarch64.rpm pgdg 1.0.1 14.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/pg_csv_18-1.0.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel9.9.x86_64.rpm pgdg 1.0.2 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_csv_18-1.0.2-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.2 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_csv_18-1.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel9.7.x86_64.rpm pgdg 1.0.2 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_csv_18-1.0.2-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_csv_18 pg_csv_18-1.0.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.2 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_csv_18-1.0.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_csv_18 pg_csv_18-1.0.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.2 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_csv_18-1.0.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 pg_csv_18 pg_csv_18-1.0.1-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 14.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_csv_18-1.0.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 pg_csv_18 pg_csv_18-1.0.1-1PGDG.rhel9.x86_64.rpm pgdg 1.0.1 14.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/pg_csv_18-1.0.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel9.9.aarch64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_csv_18-1.0.2-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_csv_18-1.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel9.7.aarch64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_csv_18-1.0.2-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_csv_18 pg_csv_18-1.0.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.2 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_csv_18-1.0.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_csv_18 pg_csv_18-1.0.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.2 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_csv_18-1.0.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 pg_csv_18 pg_csv_18-1.0.1-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 14.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_csv_18-1.0.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 pg_csv_18 pg_csv_18-1.0.1-1PGDG.rhel9.aarch64.rpm pgdg 1.0.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/pg_csv_18-1.0.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel10.3.x86_64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_csv_18-1.0.2-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_csv_18-1.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel10.1.x86_64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_csv_18-1.0.2-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_csv_18 pg_csv_18-1.0.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.2 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_csv_18-1.0.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_csv_18 pg_csv_18-1.0.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.2 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_csv_18-1.0.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 pg_csv_18 pg_csv_18-1.0.1-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 14.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_csv_18-1.0.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 pg_csv_18 pg_csv_18-1.0.1-1PGDG.rhel10.x86_64.rpm pgdg 1.0.1 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/pg_csv_18-1.0.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel10.3.aarch64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_csv_18-1.0.2-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_csv_18-1.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_csv_18 pg_csv_18-1.0.2-3PGDG.rhel10.1.aarch64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_csv_18-1.0.2-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_csv_18 pg_csv_18-1.0.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.2 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_csv_18-1.0.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_csv_18 pg_csv_18-1.0.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.2 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_csv_18-1.0.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 pg_csv_18 pg_csv_18-1.0.1-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 14.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_csv_18-1.0.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 pg_csv_18 pg_csv_18-1.0.1-1PGDG.rhel10.aarch64.rpm pgdg 1.0.1 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/pg_csv_18-1.0.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-2.pgdg12+1_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg12+2_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg12+1_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-2.pgdg12+1_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg12+2_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg12+1_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-2.pgdg13+1_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg13+2_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg13+1_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-2.pgdg13+1_arm64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg13+2_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg13+1_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-2.pgdg22.04+1_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg22.04+2_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg22.04+1_amd64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-2.pgdg22.04+1_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg22.04+2_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg22.04+1_arm64.deb pgdg 1.0.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-2.pgdg24.04+1_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg24.04+2_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg24.04+1_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-2.pgdg24.04+1_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg24.04+2_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg24.04+1_arm64.deb pgdg 1.0.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-2.pgdg26.04+1_amd64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg26.04+2_amd64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg26.04+1_amd64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-2.pgdg26.04+1_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg26.04+2_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 18 postgresql-18-pg-csv postgresql-18-pg-csv_1.0.2-1.pgdg26.04+1_arm64.deb pgdg 1.0.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-18-pg-csv_1.0.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel8.10.x86_64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_csv_17-1.0.2-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_csv_17 pg_csv_17-1.0.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.2 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_csv_17-1.0.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 pg_csv_17 pg_csv_17-1.0.1-1PGDG.rhel8.x86_64.rpm pgdg 1.0.1 14.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/pg_csv_17-1.0.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel8.10.aarch64.rpm pgdg 1.0.2 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_csv_17-1.0.2-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_csv_17 pg_csv_17-1.0.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.2 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_csv_17-1.0.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 pg_csv_17 pg_csv_17-1.0.1-1PGDG.rhel8.aarch64.rpm pgdg 1.0.1 14.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/pg_csv_17-1.0.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel9.9.x86_64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_csv_17-1.0.2-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_csv_17-1.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel9.7.x86_64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_csv_17-1.0.2-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_csv_17 pg_csv_17-1.0.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.2 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_csv_17-1.0.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_csv_17 pg_csv_17-1.0.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.2 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_csv_17-1.0.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 pg_csv_17 pg_csv_17-1.0.1-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 14.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_csv_17-1.0.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 pg_csv_17 pg_csv_17-1.0.1-1PGDG.rhel9.x86_64.rpm pgdg 1.0.1 14.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/pg_csv_17-1.0.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel9.9.aarch64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_csv_17-1.0.2-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_csv_17-1.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel9.7.aarch64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_csv_17-1.0.2-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_csv_17 pg_csv_17-1.0.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.2 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_csv_17-1.0.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_csv_17 pg_csv_17-1.0.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.2 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_csv_17-1.0.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 pg_csv_17 pg_csv_17-1.0.1-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 14.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_csv_17-1.0.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 pg_csv_17 pg_csv_17-1.0.1-1PGDG.rhel9.aarch64.rpm pgdg 1.0.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/pg_csv_17-1.0.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel10.3.x86_64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_csv_17-1.0.2-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_csv_17-1.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel10.1.x86_64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_csv_17-1.0.2-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_csv_17 pg_csv_17-1.0.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.2 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_csv_17-1.0.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_csv_17 pg_csv_17-1.0.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.2 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_csv_17-1.0.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 pg_csv_17 pg_csv_17-1.0.1-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 14.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_csv_17-1.0.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 pg_csv_17 pg_csv_17-1.0.1-1PGDG.rhel10.x86_64.rpm pgdg 1.0.1 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/pg_csv_17-1.0.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel10.3.aarch64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_csv_17-1.0.2-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_csv_17-1.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_csv_17 pg_csv_17-1.0.2-3PGDG.rhel10.1.aarch64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_csv_17-1.0.2-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_csv_17 pg_csv_17-1.0.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.2 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_csv_17-1.0.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_csv_17 pg_csv_17-1.0.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.2 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_csv_17-1.0.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 pg_csv_17 pg_csv_17-1.0.1-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 14.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_csv_17-1.0.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 pg_csv_17 pg_csv_17-1.0.1-1PGDG.rhel10.aarch64.rpm pgdg 1.0.1 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/pg_csv_17-1.0.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-2.pgdg12+1_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg12+2_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg12+1_amd64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-2.pgdg12+1_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg12+2_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg12+1_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-2.pgdg13+1_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg13+2_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg13+1_amd64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-2.pgdg13+1_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg13+2_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg13+1_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-2.pgdg22.04+1_amd64.deb pgdg 1.0.2 18.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg22.04+2_amd64.deb pgdg 1.0.2 18.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg22.04+1_amd64.deb pgdg 1.0.2 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-2.pgdg22.04+1_arm64.deb pgdg 1.0.2 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg22.04+2_arm64.deb pgdg 1.0.2 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg22.04+1_arm64.deb pgdg 1.0.2 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-2.pgdg24.04+1_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg24.04+2_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg24.04+1_amd64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-2.pgdg24.04+1_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg24.04+2_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg24.04+1_arm64.deb pgdg 1.0.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-2.pgdg26.04+1_amd64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg26.04+2_amd64.deb pgdg 1.0.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg26.04+1_amd64.deb pgdg 1.0.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-2.pgdg26.04+1_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg26.04+2_arm64.deb pgdg 1.0.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 17 postgresql-17-pg-csv postgresql-17-pg-csv_1.0.2-1.pgdg26.04+1_arm64.deb pgdg 1.0.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-17-pg-csv_1.0.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel8.10.x86_64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_csv_16-1.0.2-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_csv_16 pg_csv_16-1.0.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.2 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_csv_16-1.0.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 pg_csv_16 pg_csv_16-1.0.1-1PGDG.rhel8.x86_64.rpm pgdg 1.0.1 14.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/pg_csv_16-1.0.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel8.10.aarch64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_csv_16-1.0.2-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_csv_16 pg_csv_16-1.0.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.2 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_csv_16-1.0.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 pg_csv_16 pg_csv_16-1.0.1-1PGDG.rhel8.aarch64.rpm pgdg 1.0.1 14.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/pg_csv_16-1.0.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel9.9.x86_64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_csv_16-1.0.2-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_csv_16-1.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel9.7.x86_64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_csv_16-1.0.2-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_csv_16 pg_csv_16-1.0.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.2 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_csv_16-1.0.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_csv_16 pg_csv_16-1.0.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.2 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_csv_16-1.0.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 pg_csv_16 pg_csv_16-1.0.1-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 14.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_csv_16-1.0.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 pg_csv_16 pg_csv_16-1.0.1-1PGDG.rhel9.x86_64.rpm pgdg 1.0.1 14.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/pg_csv_16-1.0.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel9.9.aarch64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_csv_16-1.0.2-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_csv_16-1.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel9.7.aarch64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_csv_16-1.0.2-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_csv_16 pg_csv_16-1.0.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.2 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_csv_16-1.0.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_csv_16 pg_csv_16-1.0.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.2 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_csv_16-1.0.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 pg_csv_16 pg_csv_16-1.0.1-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 14.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_csv_16-1.0.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 pg_csv_16 pg_csv_16-1.0.1-1PGDG.rhel9.aarch64.rpm pgdg 1.0.1 13.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/pg_csv_16-1.0.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel10.3.x86_64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_csv_16-1.0.2-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_csv_16-1.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel10.1.x86_64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_csv_16-1.0.2-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_csv_16 pg_csv_16-1.0.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.2 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_csv_16-1.0.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_csv_16 pg_csv_16-1.0.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.2 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_csv_16-1.0.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 pg_csv_16 pg_csv_16-1.0.1-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 14.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_csv_16-1.0.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 pg_csv_16 pg_csv_16-1.0.1-1PGDG.rhel10.x86_64.rpm pgdg 1.0.1 14.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/pg_csv_16-1.0.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel10.3.aarch64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_csv_16-1.0.2-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_csv_16-1.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_csv_16 pg_csv_16-1.0.2-3PGDG.rhel10.1.aarch64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_csv_16-1.0.2-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_csv_16 pg_csv_16-1.0.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.2 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_csv_16-1.0.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_csv_16 pg_csv_16-1.0.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.2 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_csv_16-1.0.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 pg_csv_16 pg_csv_16-1.0.1-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 14.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_csv_16-1.0.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 pg_csv_16 pg_csv_16-1.0.1-1PGDG.rhel10.aarch64.rpm pgdg 1.0.1 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/pg_csv_16-1.0.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-2.pgdg12+1_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg12+2_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg12+1_amd64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-2.pgdg12+1_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg12+2_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg12+1_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-2.pgdg13+1_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg13+2_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg13+1_amd64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-2.pgdg13+1_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg13+2_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg13+1_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-2.pgdg22.04+1_amd64.deb pgdg 1.0.2 18.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg22.04+2_amd64.deb pgdg 1.0.2 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg22.04+1_amd64.deb pgdg 1.0.2 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-2.pgdg22.04+1_arm64.deb pgdg 1.0.2 18.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg22.04+2_arm64.deb pgdg 1.0.2 17.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg22.04+1_arm64.deb pgdg 1.0.2 17.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-2.pgdg24.04+1_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg24.04+2_amd64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg24.04+1_amd64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-2.pgdg24.04+1_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg24.04+2_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg24.04+1_arm64.deb pgdg 1.0.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-2.pgdg26.04+1_amd64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg26.04+2_amd64.deb pgdg 1.0.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg26.04+1_amd64.deb pgdg 1.0.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-2.pgdg26.04+1_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg26.04+2_arm64.deb pgdg 1.0.2 16.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 16 postgresql-16-pg-csv postgresql-16-pg-csv_1.0.2-1.pgdg26.04+1_arm64.deb pgdg 1.0.2 16.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-16-pg-csv_1.0.2-1.pgdg26.04+1_arm64.deb
@ el8.x86_64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel8.10.x86_64.rpm pgdg 1.0.2 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_csv_15-1.0.2-3PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_csv_15 pg_csv_15-1.0.2-1PGDG.rhel8.10.x86_64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_csv_15-1.0.2-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 pg_csv_15 pg_csv_15-1.0.1-1PGDG.rhel8.x86_64.rpm pgdg 1.0.1 14.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/pg_csv_15-1.0.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel8.10.aarch64.rpm pgdg 1.0.2 15.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_csv_15-1.0.2-3PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_csv_15 pg_csv_15-1.0.2-1PGDG.rhel8.10.aarch64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_csv_15-1.0.2-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 pg_csv_15 pg_csv_15-1.0.1-1PGDG.rhel8.aarch64.rpm pgdg 1.0.1 14.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/pg_csv_15-1.0.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel9.9.x86_64.rpm pgdg 1.0.2 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_csv_15-1.0.2-3PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.2 15.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_csv_15-1.0.2-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel9.7.x86_64.rpm pgdg 1.0.2 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_csv_15-1.0.2-3PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_csv_15 pg_csv_15-1.0.2-1PGDG.rhel9.8.x86_64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_csv_15-1.0.2-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_csv_15 pg_csv_15-1.0.2-1PGDG.rhel9.7.x86_64.rpm pgdg 1.0.2 15.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_csv_15-1.0.2-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 pg_csv_15 pg_csv_15-1.0.1-3PGDG.rhel9.8.x86_64.rpm pgdg 1.0.1 14.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_csv_15-1.0.1-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 pg_csv_15 pg_csv_15-1.0.1-1PGDG.rhel9.x86_64.rpm pgdg 1.0.1 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/pg_csv_15-1.0.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel9.9.aarch64.rpm pgdg 1.0.2 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_csv_15-1.0.2-3PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.2 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_csv_15-1.0.2-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel9.7.aarch64.rpm pgdg 1.0.2 15.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_csv_15-1.0.2-3PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_csv_15 pg_csv_15-1.0.2-1PGDG.rhel9.8.aarch64.rpm pgdg 1.0.2 15.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_csv_15-1.0.2-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_csv_15 pg_csv_15-1.0.2-1PGDG.rhel9.7.aarch64.rpm pgdg 1.0.2 15.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_csv_15-1.0.2-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 pg_csv_15 pg_csv_15-1.0.1-3PGDG.rhel9.8.aarch64.rpm pgdg 1.0.1 14.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_csv_15-1.0.1-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 pg_csv_15 pg_csv_15-1.0.1-1PGDG.rhel9.aarch64.rpm pgdg 1.0.1 14.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/pg_csv_15-1.0.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel10.3.x86_64.rpm pgdg 1.0.2 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_csv_15-1.0.2-3PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.2 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_csv_15-1.0.2-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel10.1.x86_64.rpm pgdg 1.0.2 15.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_csv_15-1.0.2-3PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_csv_15 pg_csv_15-1.0.2-1PGDG.rhel10.2.x86_64.rpm pgdg 1.0.2 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_csv_15-1.0.2-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_csv_15 pg_csv_15-1.0.2-1PGDG.rhel10.1.x86_64.rpm pgdg 1.0.2 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_csv_15-1.0.2-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 pg_csv_15 pg_csv_15-1.0.1-3PGDG.rhel10.2.x86_64.rpm pgdg 1.0.1 14.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_csv_15-1.0.1-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 pg_csv_15 pg_csv_15-1.0.1-1PGDG.rhel10.x86_64.rpm pgdg 1.0.1 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/pg_csv_15-1.0.1-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel10.3.aarch64.rpm pgdg 1.0.2 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_csv_15-1.0.2-3PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.2 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_csv_15-1.0.2-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_csv_15 pg_csv_15-1.0.2-3PGDG.rhel10.1.aarch64.rpm pgdg 1.0.2 16.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_csv_15-1.0.2-3PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_csv_15 pg_csv_15-1.0.2-1PGDG.rhel10.2.aarch64.rpm pgdg 1.0.2 15.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_csv_15-1.0.2-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_csv_15 pg_csv_15-1.0.2-1PGDG.rhel10.1.aarch64.rpm pgdg 1.0.2 15.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_csv_15-1.0.2-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 pg_csv_15 pg_csv_15-1.0.1-3PGDG.rhel10.2.aarch64.rpm pgdg 1.0.1 14.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_csv_15-1.0.1-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 pg_csv_15 pg_csv_15-1.0.1-1PGDG.rhel10.aarch64.rpm pgdg 1.0.1 15.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/pg_csv_15-1.0.1-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-2.pgdg12+1_amd64.deb pgdg 1.0.2 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-2.pgdg12+1_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg12+2_amd64.deb pgdg 1.0.2 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg12+2_amd64.deb
@ d12.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg12+1_amd64.deb pgdg 1.0.2 17.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg12+1_amd64.deb
@ d12.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-2.pgdg12+1_arm64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-2.pgdg12+1_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg12+2_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg12+2_arm64.deb
@ d12.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg12+1_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg12+1_arm64.deb
@ d13.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-2.pgdg13+1_amd64.deb pgdg 1.0.2 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-2.pgdg13+1_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg13+2_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg13+2_amd64.deb
@ d13.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg13+1_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg13+1_amd64.deb
@ d13.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-2.pgdg13+1_arm64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-2.pgdg13+1_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg13+2_arm64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg13+2_arm64.deb
@ d13.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg13+1_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg13+1_arm64.deb
@ u22.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-2.pgdg22.04+1_amd64.deb pgdg 1.0.2 18.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-2.pgdg22.04+1_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg22.04+2_amd64.deb pgdg 1.0.2 18.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg22.04+2_amd64.deb
@ u22.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg22.04+1_amd64.deb pgdg 1.0.2 18.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg22.04+1_amd64.deb
@ u22.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-2.pgdg22.04+1_arm64.deb pgdg 1.0.2 18.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-2.pgdg22.04+1_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg22.04+2_arm64.deb pgdg 1.0.2 18.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg22.04+2_arm64.deb
@ u22.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg22.04+1_arm64.deb pgdg 1.0.2 18.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg22.04+1_arm64.deb
@ u24.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-2.pgdg24.04+1_amd64.deb pgdg 1.0.2 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-2.pgdg24.04+1_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg24.04+2_amd64.deb pgdg 1.0.2 17.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg24.04+2_amd64.deb
@ u24.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg24.04+1_amd64.deb pgdg 1.0.2 17.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg24.04+1_amd64.deb
@ u24.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-2.pgdg24.04+1_arm64.deb pgdg 1.0.2 17.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-2.pgdg24.04+1_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg24.04+2_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg24.04+2_arm64.deb
@ u24.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg24.04+1_arm64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg24.04+1_arm64.deb
@ u26.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-2.pgdg26.04+1_amd64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-2.pgdg26.04+1_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg26.04+2_amd64.deb pgdg 1.0.2 17.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg26.04+2_amd64.deb
@ u26.x86_64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg26.04+1_amd64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg26.04+1_amd64.deb
@ u26.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-2.pgdg26.04+1_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-2.pgdg26.04+1_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg26.04+2_arm64.deb pgdg 1.0.2 17.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg26.04+2_arm64.deb
@ u26.aarch64 15 postgresql-15-pg-csv postgresql-15-pg-csv_1.0.2-1.pgdg26.04+1_arm64.deb pgdg 1.0.2 17.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/apt/pool/main/p/pg-csv/postgresql-15-pg-csv_1.0.2-1.pgdg26.04+1_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `pg_csv` 扩展的 RPM 包：

```bash
pig build pkg pg_csv         # 构建 RPM 包
```


## 安装

您可以直接安装 `pg_csv` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 仓库已经添加并启用：

```bash
pig repo add pgdg -u          # 添加 PGDG 仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install pg_csv
```

```bash {tab="pig" value="pig"}
pig ext install -y pg_csv -v 19  # PG 19
pig ext install -y pg_csv -v 18  # PG 18
pig ext install -y pg_csv -v 17  # PG 17
pig ext install -y pg_csv -v 16  # PG 16
pig ext install -y pg_csv -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y pg_csv_19       # PG 19
dnf install -y pg_csv_18       # PG 18
dnf install -y pg_csv_17       # PG 17
dnf install -y pg_csv_16       # PG 16
dnf install -y pg_csv_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-pg-csv   # PG 19
apt install -y postgresql-18-pg-csv   # PG 18
apt install -y postgresql-17-pg-csv   # PG 17
apt install -y postgresql-16-pg-csv   # PG 16
apt install -y postgresql-15-pg-csv   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "pg_csv";
```




## 用法

> [pg_csv: 灵活的 CSV 处理聚合函数](https://github.com/PostgREST/pg_csv)

提供 CSV 聚合函数，可与 SQL 表达式组合使用，不同于需要特殊协议的 COPY 命令。符合 RFC 4180 标准，正确处理引号。

```sql
CREATE EXTENSION pg_csv;
```

### 函数

| 函数 | 说明 |
|---|---|
| `csv_agg(record)` | 将行聚合为带表头的 CSV 文本 |
| `csv_agg(record, csv_options(...))` | 使用自定义选项进行聚合 |
| `csv_options(delimiter, bom, header, nullstr)` | 配置 CSV 输出选项 |

### 示例

```sql
CREATE TABLE projects AS SELECT * FROM (VALUES
  (1, 'Death Star OS', 1),
  (2, 'Windows 95 Rebooted', 1),
  (3, 'Project "Comma,Please"', 2)
) AS _(id, name, client_id);

-- 基本 CSV 输出
SELECT csv_agg(x) FROM projects x;
-- id,name,client_id
-- 1,Death Star OS,1
-- 2,Windows 95 Rebooted,1
-- 3,"Project ""Comma,Please""",2

-- 管道符分隔
SELECT csv_agg(x, csv_options(delimiter := '|')) FROM projects x;

-- 制表符分隔
SELECT csv_agg(x, csv_options(delimiter := E'\t')) FROM projects x;

-- 添加 BOM 以兼容 Excel
SELECT csv_agg(x, csv_options(bom := true)) FROM projects x;
```
