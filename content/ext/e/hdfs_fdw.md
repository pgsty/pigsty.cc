---
title: "hdfs_fdw"
linkTitle: "hdfs_fdw"
description: "hdfs 外部数据包装器"
weight: 8740
---

<div class="ext-cards">
  <a class="ext-card ext-card--repo" href="https://github.com/EnterpriseDB/hdfs_fdw">
    <div class="ext-card__kicker">仓库</div>
    <div class="ext-card__title">EnterpriseDB/hdfs_fdw</div>
    <div class="ext-card__desc">https://github.com/EnterpriseDB/hdfs_fdw</div>
  </a>
  <a class="ext-card ext-card--source" href="https://repo.pigsty.cc/ext/src/hdfs_fdw-2.4.0.tar.gz">
    <div class="ext-card__kicker">源码</div>
    <div class="ext-card__title">hdfs_fdw-2.4.0.tar.gz</div>
    <div class="ext-card__desc">hdfs_fdw-2.4.0.tar.gz</div>
  </a>
</div>


---------

## 概览

| **扩展包名** | **版本** | **分类** | **许可证** | **语言** |
|:---------------------------------------------------:|:-------:|:--------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|
| [**`hdfs_fdw`**](/ext/e/hdfs_fdw) | `2.0.5` | <a class="ext-badge ext-badge--cate fdw" href="/ext/cate/fdw">FDW</a> | <a class="ext-badge ext-badge--license postgresql" href="/ext/license#postgresql">PostgreSQL</a> | <a class="ext-badge ext-badge--lang c" href="/ext/language#c">C</a> |
{.ext-table .wide .expand}

|  ID   | **扩展名** | **Bin** | **Lib** | **Load** | **Create** | **Trust** | **Reloc** | **模式** |
|:-----:|:-------------------------------------------------------------------------|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:---------------------------------------------:|:--------------------------------------------:|:--------------------------------------------:|:----------|
| 8740  | [**`hdfs_fdw`**](/ext/e/hdfs_fdw) | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | <span class="ext-flag ext-flag--no">否</span> | <span class="ext-flag ext-flag--yes">是</span> | - |
{.ext-table .wide .expand}

| **相关扩展** | [`aws_s3`](/ext/e/aws_s3) [`duckdb_fdw`](/ext/e/duckdb_fdw) [`kafka_fdw`](/ext/e/kafka_fdw) [`pg_clickhouse`](/ext/e/pg_clickhouse) [`pg_parquet`](/ext/e/pg_parquet) [`file_fdw`](/ext/e/file_fdw) [`pg_lake`](/ext/e/pg_lake) [`pg_bulkload`](/ext/e/pg_bulkload) [`pg_duckdb`](/ext/e/pg_duckdb) [`pg_ducklake`](/ext/e/pg_ducklake) |
|:--------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
{.ext-table .ext-table--rel}


> Requires a compatible JDBC driver and a reachable HiveServer2 or Spark SQL service.


## 版本

| 类型 | 仓库 | 版本 | PG 大版本 | 包名 | 依赖 |
|:----:|:----:|:----:|:------:|:--------:|:----:|
| [**EXT**](/ext/list#fdw) | <a class="ext-badge ext-badge--repo mixed" href="/ext/repo#mixed">MIXED</a> | `2.0.5` | {{< pgvers "19,18,17,16,15" >}} | `hdfs_fdw` | - |
| [**RPM**](/ext/rpm#fdw) | <a class="ext-badge ext-badge--repo pgdg" href="/ext/repo#pgdg">PGDG</a> | `2.4.0` | {{< pgvers "19,18,17,16,15" >}} | `hdfs_fdw_$v` | - |
| [**DEB**](/ext/deb#fdw) | <a class="ext-badge ext-badge--repo pigsty" href="/ext/repo#pigsty">PIGSTY</a> | `2.4.0` | {{< pgvers "19,18,17,16,15" >}} | `postgresql-$v-hdfs-fdw` | `default-jre-headless` |
{.ext-table .wide .expand}

{{< pgext_matrix >}}
| **OS / PG** | **PG19** | **PG18** | **PG17** | **PG16** | **PG15** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| el8.x86_64 | N/A PGDG - 0 | AVAIL PGDG 2.4.0 3 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 7 |
| el8.aarch64 | N/A PGDG - 0 | AVAIL PGDG 2.4.0 3 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 6 |
| el9.x86_64 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 8 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 12 |
| el9.aarch64 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 8 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 12 |
| el10.x86_64 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 8 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 9 |
| el10.aarch64 | AVAIL PGDG 2.4.0 4 | AVAIL PGDG 2.4.0 8 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 9 | AVAIL PGDG 2.4.0 9 |
| d12.x86_64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| d12.aarch64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| d13.x86_64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| d13.aarch64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| u22.x86_64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| u22.aarch64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| u24.x86_64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| u24.aarch64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| u26.x86_64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
| u26.aarch64 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 | AVAIL PIGSTY 2.4.0 1 |
@ el9.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 118.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/hdfs_fdw_19-2.4.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 118.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/hdfs_fdw_19-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 119.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-x86_64/hdfs_fdw_19-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.3.3-1PGSTY.el9.x86_64.rpm pigsty 2.3.3 114.3KiB https://repo.pigsty.cc/yum/pgsql/el9.x86_64/hdfs_fdw_19-2.3.3-1PGSTY.el9.x86_64.rpm
@ el9.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 116.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/hdfs_fdw_19-2.4.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 117.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/hdfs_fdw_19-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 117.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-9-aarch64/hdfs_fdw_19-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.3.3-1PGSTY.el9.aarch64.rpm pigsty 2.3.3 112.7KiB https://repo.pigsty.cc/yum/pgsql/el9.aarch64/hdfs_fdw_19-2.3.3-1PGSTY.el9.aarch64.rpm
@ el10.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 118.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/hdfs_fdw_19-2.4.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 118.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/hdfs_fdw_19-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 120.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-x86_64/hdfs_fdw_19-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 19 hdfs_fdw_19 hdfs_fdw_19-2.3.3-1PGSTY.el10.x86_64.rpm pigsty 2.3.3 115.3KiB https://repo.pigsty.cc/yum/pgsql/el10.x86_64/hdfs_fdw_19-2.3.3-1PGSTY.el10.x86_64.rpm
@ el10.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 117.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/hdfs_fdw_19-2.4.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 117.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/hdfs_fdw_19-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 118.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/19/redhat/rhel-10-aarch64/hdfs_fdw_19-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 19 hdfs_fdw_19 hdfs_fdw_19-2.3.3-1PGSTY.el10.aarch64.rpm pigsty 2.3.3 113.4KiB https://repo.pigsty.cc/yum/pgsql/el10.aarch64/hdfs_fdw_19-2.3.3-1PGSTY.el10.aarch64.rpm
@ d12.x86_64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb pigsty 2.4.0 102.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb pigsty 2.4.0 99.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb pigsty 2.4.0 102.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb pigsty 2.4.0 100.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb pigsty 2.4.0 111.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb pigsty 2.4.0 110.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb pigsty 2.4.0 106.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb pigsty 2.4.0 105.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb pigsty 2.4.0 105.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 19 postgresql-19-hdfs-fdw postgresql-19-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb pigsty 2.4.0 104.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-19-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 118.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel8.10.x86_64.rpm pgdg 2.3.3 116.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-1PGDG.rhel8.x86_64.rpm pgdg 2.3.3 116.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-x86_64/hdfs_fdw_18-2.3.3-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 116.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel8.10.aarch64.rpm pgdg 2.3.3 114.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-1PGDG.rhel8.aarch64.rpm pgdg 2.3.3 113.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-8-aarch64/hdfs_fdw_18-2.3.3-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 118.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 118.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 119.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel9.9.x86_64.rpm pgdg 2.3.3 116.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 116.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel9.7.x86_64.rpm pgdg 2.3.3 117.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 115.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.3.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-1PGDG.rhel9.x86_64.rpm pgdg 2.3.3 116.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-x86_64/hdfs_fdw_18-2.3.3-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 116.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 117.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 117.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel9.9.aarch64.rpm pgdg 2.3.3 114.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 114.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel9.7.aarch64.rpm pgdg 2.3.3 115.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 113.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.3.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-1PGDG.rhel9.aarch64.rpm pgdg 2.3.3 114.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-9-aarch64/hdfs_fdw_18-2.3.3-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 118.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 118.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 120.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel10.3.x86_64.rpm pgdg 2.3.3 116.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 116.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel10.1.x86_64.rpm pgdg 2.3.3 117.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.3.3-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 115.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.3.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-1PGDG.rhel10.x86_64.rpm pgdg 2.3.3 116.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-x86_64/hdfs_fdw_18-2.3.3-1PGDG.rhel10.x86_64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 117.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 117.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 118.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel10.3.aarch64.rpm pgdg 2.3.3 115.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 115.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-8PGDG.rhel10.1.aarch64.rpm pgdg 2.3.3 116.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.3.3-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 114.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.3.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 18 hdfs_fdw_18 hdfs_fdw_18-2.3.3-1PGDG.rhel10.aarch64.rpm pgdg 2.3.3 115.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/18/redhat/rhel-10-aarch64/hdfs_fdw_18-2.3.3-1PGDG.rhel10.aarch64.rpm
@ d12.x86_64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb pigsty 2.4.0 102.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb pigsty 2.4.0 99.7KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb pigsty 2.4.0 102.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb pigsty 2.4.0 100.1KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb pigsty 2.4.0 111.6KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb pigsty 2.4.0 110.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb pigsty 2.4.0 106.3KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb pigsty 2.4.0 105.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb pigsty 2.4.0 105.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 18 postgresql-18-hdfs-fdw postgresql-18-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb pigsty 2.4.0 104.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-18-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 118.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel8.10.x86_64.rpm pgdg 2.3.3 116.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-1PGDG.rhel8.x86_64.rpm pgdg 2.3.3 116.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/hdfs_fdw_17-2.3.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.2-3PGDG.rhel8.x86_64.rpm pgdg 2.3.2 117.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-x86_64/hdfs_fdw_17-2.3.2-3PGDG.rhel8.x86_64.rpm
@ el8.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 115.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel8.10.aarch64.rpm pgdg 2.3.3 113.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-1PGDG.rhel8.aarch64.rpm pgdg 2.3.3 113.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/hdfs_fdw_17-2.3.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.2-3PGDG.rhel8.aarch64.rpm pgdg 2.3.2 115.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-8-aarch64/hdfs_fdw_17-2.3.2-3PGDG.rhel8.aarch64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 118.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 118.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 119.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel9.9.x86_64.rpm pgdg 2.3.3 116.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 116.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel9.7.x86_64.rpm pgdg 2.3.3 117.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 115.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.3.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-1PGDG.rhel9.x86_64.rpm pgdg 2.3.3 116.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.3.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.2-3PGDG.rhel9.x86_64.rpm pgdg 2.3.2 118.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-x86_64/hdfs_fdw_17-2.3.2-3PGDG.rhel9.x86_64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 116.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 116.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 117.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel9.9.aarch64.rpm pgdg 2.3.3 114.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 114.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel9.7.aarch64.rpm pgdg 2.3.3 114.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 112.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.3.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-1PGDG.rhel9.aarch64.rpm pgdg 2.3.3 113.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.3.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.2-3PGDG.rhel9.aarch64.rpm pgdg 2.3.2 116.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-9-aarch64/hdfs_fdw_17-2.3.2-3PGDG.rhel9.aarch64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 118.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 118.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 119.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel10.3.x86_64.rpm pgdg 2.3.3 116.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 116.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel10.1.x86_64.rpm pgdg 2.3.3 117.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.3.3-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 115.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.3.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-1PGDG.rhel10.x86_64.rpm pgdg 2.3.3 116.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.3.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.2-5PGDG.rhel10.x86_64.rpm pgdg 2.3.2 116.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-x86_64/hdfs_fdw_17-2.3.2-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 117.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 117.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel10.3.aarch64.rpm pgdg 2.3.3 115.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 115.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-8PGDG.rhel10.1.aarch64.rpm pgdg 2.3.3 115.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.3.3-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 114.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.3.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.3-1PGDG.rhel10.aarch64.rpm pgdg 2.3.3 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.3.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 17 hdfs_fdw_17 hdfs_fdw_17-2.3.2-5PGDG.rhel10.aarch64.rpm pgdg 2.3.2 114.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/17/redhat/rhel-10-aarch64/hdfs_fdw_17-2.3.2-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb pigsty 2.4.0 102.3KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb pigsty 2.4.0 99.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb pigsty 2.4.0 102.7KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb pigsty 2.4.0 99.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb pigsty 2.4.0 125.0KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb pigsty 2.4.0 123.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb pigsty 2.4.0 106.1KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb pigsty 2.4.0 105.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb pigsty 2.4.0 105.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 17 postgresql-17-hdfs-fdw postgresql-17-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb pigsty 2.4.0 104.4KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-17-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 118.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel8.10.x86_64.rpm pgdg 2.3.3 116.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-1PGDG.rhel8.x86_64.rpm pgdg 2.3.3 116.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/hdfs_fdw_16-2.3.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.1-1PGDG.rhel8.x86_64.rpm pgdg 2.3.1 129.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-x86_64/hdfs_fdw_16-2.3.1-1PGDG.rhel8.x86_64.rpm
@ el8.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 115.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel8.10.aarch64.rpm pgdg 2.3.3 113.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-1PGDG.rhel8.aarch64.rpm pgdg 2.3.3 113.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/hdfs_fdw_16-2.3.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.1-1PGDG.rhel8.aarch64.rpm pgdg 2.3.1 126.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-8-aarch64/hdfs_fdw_16-2.3.1-1PGDG.rhel8.aarch64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 118.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 118.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 119.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel9.9.x86_64.rpm pgdg 2.3.3 116.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 116.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel9.7.x86_64.rpm pgdg 2.3.3 117.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 115.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.3.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-1PGDG.rhel9.x86_64.rpm pgdg 2.3.3 116.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.3.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.1-1PGDG.rhel9.x86_64.rpm pgdg 2.3.1 130.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-x86_64/hdfs_fdw_16-2.3.1-1PGDG.rhel9.x86_64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 116.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 116.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 116.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel9.9.aarch64.rpm pgdg 2.3.3 114.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 114.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel9.7.aarch64.rpm pgdg 2.3.3 115.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 113.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.3.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-1PGDG.rhel9.aarch64.rpm pgdg 2.3.3 114.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.3.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.1-1PGDG.rhel9.aarch64.rpm pgdg 2.3.1 128.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-9-aarch64/hdfs_fdw_16-2.3.1-1PGDG.rhel9.aarch64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 119.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 119.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 119.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel10.3.x86_64.rpm pgdg 2.3.3 116.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 116.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel10.1.x86_64.rpm pgdg 2.3.3 117.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.3.3-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 115.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.3.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-1PGDG.rhel10.x86_64.rpm pgdg 2.3.3 116.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.3.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.2-5PGDG.rhel10.x86_64.rpm pgdg 2.3.2 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-x86_64/hdfs_fdw_16-2.3.2-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 117.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 117.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 118.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel10.3.aarch64.rpm pgdg 2.3.3 115.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 115.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-8PGDG.rhel10.1.aarch64.rpm pgdg 2.3.3 115.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.3.3-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 114.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.3.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.3-1PGDG.rhel10.aarch64.rpm pgdg 2.3.3 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.3.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 16 hdfs_fdw_16 hdfs_fdw_16-2.3.2-5PGDG.rhel10.aarch64.rpm pgdg 2.3.2 114.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/16/redhat/rhel-10-aarch64/hdfs_fdw_16-2.3.2-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb pigsty 2.4.0 102.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb pigsty 2.4.0 99.6KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb pigsty 2.4.0 103.0KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb pigsty 2.4.0 99.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb pigsty 2.4.0 124.3KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb pigsty 2.4.0 122.7KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb pigsty 2.4.0 106.0KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb pigsty 2.4.0 104.9KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb pigsty 2.4.0 105.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 16 postgresql-16-hdfs-fdw postgresql-16-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb pigsty 2.4.0 104.3KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-16-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel8.10.x86_64.rpm pgdg 2.4.0 118.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel8.10.x86_64.rpm pgdg 2.3.3 116.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel8.10.x86_64.rpm
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-1PGDG.rhel8.x86_64.rpm pgdg 2.3.3 115.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.3.3-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.2-1PGDG.rhel8.x86_64.rpm pgdg 2.3.2 117.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.3.2-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.1-1PGDG.rhel8.x86_64.rpm pgdg 2.3.1 129.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.3.1-1PGDG.rhel8.x86_64.rpm
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.0-1.rhel8.x86_64.rpm pgdg 2.3.0 127.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.3.0-1.rhel8.x86_64.rpm
@ el8.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.2.0-1.rhel8.x86_64.rpm pgdg 2.2.0 117.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-x86_64/hdfs_fdw_15-2.2.0-1.rhel8.x86_64.rpm
@ el8.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel8.10.aarch64.rpm pgdg 2.4.0 115.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel8.10.aarch64.rpm pgdg 2.3.3 113.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel8.10.aarch64.rpm
@ el8.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-1PGDG.rhel8.aarch64.rpm pgdg 2.3.3 112.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hdfs_fdw_15-2.3.3-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.2-1PGDG.rhel8.aarch64.rpm pgdg 2.3.2 114.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hdfs_fdw_15-2.3.2-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.1-1PGDG.rhel8.aarch64.rpm pgdg 2.3.1 113.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hdfs_fdw_15-2.3.1-1PGDG.rhel8.aarch64.rpm
@ el8.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.0-1.rhel8.aarch64.rpm pgdg 2.3.0 124.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-8-aarch64/hdfs_fdw_15-2.3.0-1.rhel8.aarch64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel9.9.x86_64.rpm pgdg 2.4.0 118.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel9.8.x86_64.rpm pgdg 2.4.0 119.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel9.7.x86_64.rpm pgdg 2.4.0 119.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel9.9.x86_64.rpm pgdg 2.3.3 116.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel9.9.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 116.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel9.7.x86_64.rpm pgdg 2.3.3 117.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel9.7.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-3PGDG.rhel9.8.x86_64.rpm pgdg 2.3.3 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.3-3PGDG.rhel9.8.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-1PGDG.rhel9.x86_64.rpm pgdg 2.3.3 116.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.3-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.2-1PGDG.rhel9.x86_64.rpm pgdg 2.3.2 119.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.2-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.1-1PGDG.rhel9.x86_64.rpm pgdg 2.3.1 130.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.1-1PGDG.rhel9.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.0-1.rhel9.x86_64.rpm pgdg 2.3.0 130.0KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.3.0-1.rhel9.x86_64.rpm
@ el9.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.2.0-1.rhel9.x86_64.rpm pgdg 2.2.0 119.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-x86_64/hdfs_fdw_15-2.2.0-1.rhel9.x86_64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel9.9.aarch64.rpm pgdg 2.4.0 116.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel9.8.aarch64.rpm pgdg 2.4.0 116.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel9.7.aarch64.rpm pgdg 2.4.0 117.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel9.9.aarch64.rpm pgdg 2.3.3 114.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel9.9.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 114.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel9.7.aarch64.rpm pgdg 2.3.3 115.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel9.7.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-3PGDG.rhel9.8.aarch64.rpm pgdg 2.3.3 113.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.3-3PGDG.rhel9.8.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-1PGDG.rhel9.aarch64.rpm pgdg 2.3.3 114.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.3-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.2-1PGDG.rhel9.aarch64.rpm pgdg 2.3.2 116.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.2-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.1-1PGDG.rhel9.aarch64.rpm pgdg 2.3.1 115.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.1-1PGDG.rhel9.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.0-1.rhel9.aarch64.rpm pgdg 2.3.0 127.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.3.0-1.rhel9.aarch64.rpm
@ el9.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.2.0-1.rhel9.aarch64.rpm pgdg 2.2.0 117.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-9-aarch64/hdfs_fdw_15-2.2.0-1.rhel9.aarch64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel10.3.x86_64.rpm pgdg 2.4.0 118.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel10.2.x86_64.rpm pgdg 2.4.0 119.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel10.1.x86_64.rpm pgdg 2.4.0 119.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.4.0-1PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel10.3.x86_64.rpm pgdg 2.3.3 116.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel10.3.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 116.8KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel10.1.x86_64.rpm pgdg 2.3.3 117.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.3.3-8PGDG.rhel10.1.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-3PGDG.rhel10.2.x86_64.rpm pgdg 2.3.3 115.5KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.3.3-3PGDG.rhel10.2.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-1PGDG.rhel10.x86_64.rpm pgdg 2.3.3 117.2KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.3.3-1PGDG.rhel10.x86_64.rpm
@ el10.x86_64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.2-5PGDG.rhel10.x86_64.rpm pgdg 2.3.2 115.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-x86_64/hdfs_fdw_15-2.3.2-5PGDG.rhel10.x86_64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel10.3.aarch64.rpm pgdg 2.4.0 117.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel10.2.aarch64.rpm pgdg 2.4.0 117.6KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.4.0-1PGDG.rhel10.1.aarch64.rpm pgdg 2.4.0 117.9KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.4.0-1PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel10.3.aarch64.rpm pgdg 2.3.3 115.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel10.3.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 115.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-8PGDG.rhel10.1.aarch64.rpm pgdg 2.3.3 115.7KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.3.3-8PGDG.rhel10.1.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-3PGDG.rhel10.2.aarch64.rpm pgdg 2.3.3 114.1KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.3.3-3PGDG.rhel10.2.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.3-1PGDG.rhel10.aarch64.rpm pgdg 2.3.3 115.4KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.3.3-1PGDG.rhel10.aarch64.rpm
@ el10.aarch64 15 hdfs_fdw_15 hdfs_fdw_15-2.3.2-5PGDG.rhel10.aarch64.rpm pgdg 2.3.2 114.3KiB https://mirrors.cloud.tencent.com/postgresql/repos/yum/15/redhat/rhel-10-aarch64/hdfs_fdw_15-2.3.2-5PGDG.rhel10.aarch64.rpm
@ d12.x86_64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb pigsty 2.4.0 102.4KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~bookworm_amd64.deb
@ d12.aarch64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb pigsty 2.4.0 99.5KiB https://repo.pigsty.cc/apt/pgsql/bookworm/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~bookworm_arm64.deb
@ d13.x86_64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb pigsty 2.4.0 102.9KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~trixie_amd64.deb
@ d13.aarch64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb pigsty 2.4.0 99.8KiB https://repo.pigsty.cc/apt/pgsql/trixie/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~trixie_arm64.deb
@ u22.x86_64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb pigsty 2.4.0 124.5KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~jammy_amd64.deb
@ u22.aarch64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb pigsty 2.4.0 122.8KiB https://repo.pigsty.cc/apt/pgsql/jammy/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~jammy_arm64.deb
@ u24.x86_64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb pigsty 2.4.0 106.4KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~noble_amd64.deb
@ u24.aarch64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb pigsty 2.4.0 105.2KiB https://repo.pigsty.cc/apt/pgsql/noble/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~noble_arm64.deb
@ u26.x86_64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb pigsty 2.4.0 105.5KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~resolute_amd64.deb
@ u26.aarch64 15 postgresql-15-hdfs-fdw postgresql-15-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb pigsty 2.4.0 104.6KiB https://repo.pigsty.cc/apt/pgsql/resolute/pool/main/h/hdfs-fdw/postgresql-15-hdfs-fdw_2.4.0-1PGSTY~resolute_arm64.deb
{{< /pgext_matrix >}}

## 构建

您可以使用 `pig build` 命令构建 `hdfs_fdw` 扩展的 RPM / DEB 包：

```bash
pig build pkg hdfs_fdw         # 构建 RPM / DEB 包
```


## 安装

您可以直接安装 `hdfs_fdw` 扩展包的预置二进制包，首先确保 [**PGDG**](/docs/repo/pgdg) 和 [**PIGSTY**](/docs/repo/pgsql) 仓库已经添加并启用：

```bash
pig repo add pgsql -u          # 添加仓库并更新缓存
```

使用 [**pig**](https://pig.pgsty.com/zh) 或者是 `apt/yum/dnf` 安装扩展：

```bash {tab="安装" group="extension-install" value="install"}
pig install hdfs_fdw
```

```bash {tab="pig" value="pig"}
pig ext install -y hdfs_fdw -v 19  # PG 19
pig ext install -y hdfs_fdw -v 18  # PG 18
pig ext install -y hdfs_fdw -v 17  # PG 17
pig ext install -y hdfs_fdw -v 16  # PG 16
pig ext install -y hdfs_fdw -v 15  # PG 15
```

```bash {tab="dnf" value="dnf"}
dnf install -y hdfs_fdw_19       # PG 19
dnf install -y hdfs_fdw_18       # PG 18
dnf install -y hdfs_fdw_17       # PG 17
dnf install -y hdfs_fdw_16       # PG 16
dnf install -y hdfs_fdw_15       # PG 15
```

```bash {tab="apt" value="apt"}
apt install -y postgresql-19-hdfs-fdw   # PG 19
apt install -y postgresql-18-hdfs-fdw   # PG 18
apt install -y postgresql-17-hdfs-fdw   # PG 17
apt install -y postgresql-16-hdfs-fdw   # PG 16
apt install -y postgresql-15-hdfs-fdw   # PG 15
```


**创建扩展**：

```sql
CREATE EXTENSION "hdfs_fdw";
```

## 用法

来源：

- [Official source](https://github.com/EnterpriseDB/hdfs_fdw/blob/v2.4.0/README.md)
- [Official source](https://github.com/EnterpriseDB/hdfs_fdw/blob/v2.4.0/hdfs_fdw.control)
- [Official source](https://github.com/EnterpriseDB/hdfs_fdw/blob/v2.4.0/hdfs_fdw--2.0.5.sql)
- [Official source](https://github.com/EnterpriseDB/hdfs_fdw/releases/tag/v2.4.0)

`hdfs_fdw` 将 PostgreSQL 连接到 HiveServer2 或 Spark SQL 服务。发行版 2.4.0 支持 PostgreSQL 14–19，保留 SQL/control 版本 2.0.5。它需要兼容的 JVM/JDBC 客户端和可访问的远端服务；仅安装扩展不会提供 HDFS 或 Hive。

### 连接与查询

使用超级用户安装，无需共享预加载。准备好远端表后，替换示例端点和映射凭据：

```sql
CREATE EXTENSION hdfs_fdw;
CREATE SERVER hive_server FOREIGN DATA WRAPPER hdfs_fdw
  OPTIONS (host '127.0.0.1', port '10000', client_type 'hiveserver2');
CREATE USER MAPPING FOR CURRENT_USER SERVER hive_server
  OPTIONS (username 'hive_user', password 'replace_with_remote_password');
CREATE FOREIGN TABLE hive_events (event_id bigint, event_type text)
  SERVER hive_server OPTIONS (dbname 'default', table_name 'events');
SELECT event_type, count(*) FROM hive_events GROUP BY event_type;
```

用户映射必须提供 JDBC 认证路径所需的用户名。应根据远端服务明确选择 `auth_type`，不能依赖虚拟凭据。仅向预期角色授予服务器使用权和外部表访问权。远端凭据保存在用户映射中，需要限制访问。

### 选项与执行计划

`client_type` 选择 `hiveserver2` 或 `spark`。服务器设置包括 `connect_timeout`、`fetch_size`、`use_remote_estimate` 和 `log_remote_sql`。表选项 `dbname`、`table_name` 指定远端对象。2.4.0 仅允许这两个名称包含字母、数字和下划线，升级前需重命名不兼容的对象。

连接、聚合、排序和行数限制下推可以减少远端工作。通过 `EXPLAIN` 以及 `hdfs_fdw.enable_join_pushdown`、`hdfs_fdw.enable_aggregate_pushdown`、`hdfs_fdw.enable_order_by_pushdown`、`hdfs_fdw.enable_limit_pushdown` 检查计划。远端 SQL 语义、网络延迟和认证要求仍然适用。

### 升级边界

该版本修复 HiveQL 字符串字面量注入及 JVM 加载错误处理。安装新的库与 JDBC 组件后，让使用旧库的进程重新连接。已有 SQL 版本 2.0.5 保持不变。`log_remote_sql` 会将字面量写入服务器日志，必须限制日志访问。此次凭据遮蔽改进不意味着 SQL 日志适合承载秘密。
